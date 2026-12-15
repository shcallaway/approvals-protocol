# Approvals Protocol v0.2

An HTTP contract for clients that review, approve, or deny work before a server runs it. [OpenAPI 3.1](openapi.json) defines the routes; [JSON Schema](schema.json) defines the payloads. The HTTP path stays `/approvals/api/v1`. v0.2 adds opt-in notifications and a new credential type without changing v0.1 routes or payloads. See the [changelog](CHANGELOG.md).

## Architecture

```mermaid
flowchart LR
    requester["Requester agent"] -->|Submit work| server["Approvals server: holds work and commits the first decision"]
    server -->|Only server executes approved work| tools["Tools"]
    subgraph protocol["Approvals protocol"]
        api["List, read, and decide"]
        notify["Signed notify webhook"]
    end
    clients["Approver clients: web or chat"] -->|List and decide with approver credentials| api
    api --> server
    server --> notify
    notify -->|Pending or changed| clients
    server -.->|Issues scoped approver-only keys| clients
```

Web and chat use the same approval routes. A human can open the web client directly; a chat client can prompt them after a notification. Clients present work and send the human's answer. The server enforces policy, commits the first decision, and alone executes approved work.

## Credentials and trust

- The requester submits work and reads its own private execution output through a separate, implementation-defined interface. The approver uses a distinct, scoped credential to list and decide work. Servers MUST reject requester credentials on approver endpoints and MUST NOT allow a requester to approve its own work. Do not give the approval credential to the requester. Ownership and roles come from authenticated context, not from display labels or supplied item IDs.
- Use HTTPS. Bearer deployments must validate issuer, audience, lifetime, and authorization for the resource on every call. Same-origin session deployments must protect mutations against CSRF. Requester submission, raw result delivery, and credential provisioning are outside this specification.
- If server policy requires a passkey, obtain WebAuthn options from the matching `/options` endpoint and submit the completed assertion with the decision. Verify the assertion server-side and bind its single-use challenge to the intended resource or selection, authenticated approver, origin and relying party. A backend calling on behalf of a browser may send `X-Approvals-Origin`; only allowlisted values are accepted for ceremony verification. An origin header is not a credential. Denial does not require a passkey.

### Approver-only keys

An approver-only key is an opaque server-issued bearer credential for one human account and one server. Send it as `Authorization: Bearer <key>`. The server MUST generate it with a cryptographically secure random generator (at least 256 bits of entropy), assign a finite expiry, and support rotation and revocation. Rotation issues a fresh credential for the same account and invalidates the old one. The server MUST enforce expiry and revocation on each call, store only a verifier, and never log the key. Issuance and rotation use a separate trusted management channel; their interface is not standardized here.

The only allowed operations are `GET /requests`, `GET /requests/{id}`, `GET /batches/{id}`, and POST to `/requests/{id}/decision`, `/batches/{id}/decision`, or `/decisions`. Every resource and bulk entry MUST be authorized for the bound account. The key cannot submit work, change policy, manage credentials or subscriptions, obtain passkey options, or invoke tools or execute work directly. An invalid, expired or revoked key gets `401` on these routes. The server MUST NOT treat a rejected key as a more privileged credential or combine it with another credential to elevate access.

The key may list and read items that require a passkey so the client can direct the human to a passkey-capable client. It MUST NOT approve **or deny** such an item, even if an assertion is supplied. For a batch, this includes any passkey-required gated item; partial selection is not a bypass. Return `403` with `error: "passkey_required"` for a single decision; for a bulk call, report each protected resource as `outcome: "failed"` with its current `status`, leave it untouched, and process only eligible entries. This restriction does not change v0.1 denial rules for existing credentials. Record `decision_method` from server-controlled key metadata, not client input; it is an audit label, not proof of identity.

## Notifications

A client opts in by registering an HTTPS callback with `POST /subscriptions` through an authorized human session or management bearer credential. The server binds the subscription to the authenticated human account; an approver-only key cannot register or delete it. The response returns the subscription ID and a signing secret **once**. Keep both server-side; the signing secret is neither an approver key nor valid on any API route. `DELETE /subscriptions/{id}` stops new delivery attempts. To rotate the secret, create a replacement subscription, switch the receiver, and delete the old subscription. Perform an initial list after setup; the server does not backfill notifications. Breach or revocation of account access MUST stop delivery.

The server sends `POST` with a UTF-8 `application/json` body for a newly pending standalone request or batch (`pending`), or a subsequent status transition (`changed`). A batch is notified as one resource, not as separate requests. The payload contains only `event_id`, `subscription_id`, `kind`, `id`, `event`, and `status`. No arguments, requester labels, URLs, credentials, or execution output. The receiver treats an event as a hint to re-read the current state through the usual authenticated routes; it never authorizes or executes work based on the webhook.

### Signing and delivery

- Generate an independent 32-byte random secret per subscription and return it as unpadded base64url (`signing_secret`). Decode it to bytes before using it as the HMAC key.
- `X-Approvals-Timestamp` is the attempt time as canonical base-10 Unix seconds (ASCII digits, no leading zeroes). `X-Approvals-Signature` is `v1=` plus the lowercase hex HMAC-SHA-256 of the timestamp header, one ASCII period (`.`), and the **exact body bytes** in that order.
- The receiver MUST reject missing, malformed or repeated signature/timestamp headers and timestamps more than 300 seconds before or after its clock. Verify the MAC in constant time before trusting the JSON, then validate the payload and match the signed `subscription_id` to the configured subscription. Do not reserialize JSON before verifying. A receiver with multiple subscriptions may use a bounded parse to select a candidate secret, but MUST treat the body as untrusted until verification succeeds.
- A `2xx` acknowledges delivery. Retry transport failures, `408`, `429`, and `5xx` with bounded backoff for at most 24 hours after the event was recorded. Do not follow redirects or retry other statuses. Sign each attempt with a fresh timestamp; retries retain the same event ID and body. Receivers MUST handle duplicates idempotently by subscription and event ID, retaining accepted IDs for at least 24 hours plus 10 minutes. Acknowledge valid duplicates without reprocessing. Events can arrive out of order or be missed; reconcile with the list and detail routes.
- Callback destinations are sensitive: require an authorized, deployment-approved HTTPS destination with no URL credentials or fragment. Validate the live destination on every delivery, prevent DNS rebinding by connecting only to a vetted address, block private and other non-public destinations, enforce timeouts, and never follow redirects. Do not log signing secrets or credential-bearing headers.

## Flow

1. List `/requests?status=pending` (the default) for standalone requests and batches. `recent` includes non-pending records and is for status/history, not complete pagination. The `limit` query bounds the request list, not the combined response.
2. Read `/requests/{id}` or `/batches/{id}` for the current state. Batch items are ordered; review them and any redacted arguments before deciding. Treat IDs as opaque, and treat previews and labels as untrusted display data.
3. POST `{"decision":"approved"}` or `{"decision":"denied"}` to the matching `/decision`. To **approve all** of one batch, send `decision: "approved"` and `itemIds` containing every gated, non-null `request_id` exactly once. Use the identical selection when obtaining passkey options. The legacy alias `selected` is accepted; `itemIds` takes precedence. When a channel supports partial batch approval, select a prefix of gated items; the first omitted gated item and everything after it are skipped. A batch denial denies the whole batch. A request belonging to a batch cannot be decided individually.
4. `/decisions` can decide up to 100 distinct standalone requests and whole batches in one call. Strong bulk approval requires `/decisions/options` for that exact selection. HTTP 200 can include mixed outcomes; inspect each entry instead of retrying the whole selection.
5. The first committed decision wins. Servers MUST atomically claim a pending, unexpired resource before authorizing execution; later decisions must not authorize another execution. A later valid decision for an already-decided resource gets `409` with `error: "already_decided"` and `outcome` set to the current status (which may have advanced since the decision). A 409 can also indicate a different conflict; inspect `error`. If a decision response is lost, re-read the resource instead of resubmitting the work.
6. Use the same detail GET to read the execution outcome. A successful decision response acknowledges the decision, not successful execution. A single request normally goes `pending → approved → executing → done/failed`; `pending → denied/expired` never runs. A batch goes `pending → running → done/partial/failed` or `pending → denied/expired`; inspect per-item status and `is_error`. The wire uses `done` for successful execution rather than `executed`. `shadow` (an observation that did not hold work) and `skipped` (an item that did not run) are not approvable. The approver API never exposes raw execution payloads.

Pending batches expire after six hours by default, as do standalone requests. Use the server’s `expires_at` as the authoritative deadline, even if a cached view still says `pending`. Expiry is not a decision and cannot be overridden; it does not interrupt work that was approved before the deadline.

## Install

### From a GitHub Release (no token needed)

Pick a version (v0.3.0 or later) from [Releases](https://github.com/shcallaway/approvals-protocol/releases) and
install its `.tgz` asset directly. Replace `VERSION` with that release's
version number (without the `v` prefix):

```sh
# Set VERSION to the release number first.
: "${VERSION:?Set VERSION to a release number}"
npm install "https://github.com/shcallaway/approvals-protocol/releases/download/v${VERSION}/shcallaway-approvals-protocol-${VERSION}.tgz"
```

Tarball installs pin an exact version. To upgrade, install the asset from a
newer release. Commit the updated `package.json` and lockfile so teammates
and CI install the same tarball. To verify which version is installed, run
`npm ls @shcallaway/approvals-protocol`.

### From GitHub Packages

The package is `@shcallaway/approvals-protocol` on GitHub Packages, not the public npm registry.
If you have package access, create a project `.npmrc`:

```ini
@shcallaway:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GH_PACKAGES_TOKEN}
```

Set `GH_PACKAGES_TOKEN` in your environment to a GitHub classic personal access
token with `read:packages`, then run `npm install @shcallaway/approvals-protocol` (or
`bun add @shcallaway/approvals-protocol`). Never commit the token. In GitHub Actions, a repository
with package access can use `GITHUB_TOKEN` with `packages: read`.

## TypeScript

Use type-only imports:

```ts
import type { ApprovalList, BatchDecision } from "@shcallaway/approvals-protocol";
```

Run `bun install`, then `bun run generate` to regenerate `index.d.ts` from `schema.json`. Run `bun run typecheck`, `bun run lint`, and `bun run build` to verify the declarations and schemas and build the package. Policy administration and provider-specific extensions are outside this protocol.
