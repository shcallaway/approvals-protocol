# Approvals Protocol v0.1

An HTTP contract for clients that review, approve, or deny work before a server runs it. [OpenAPI 3.1](openapi.json) defines the routes; [JSON Schema](schema.json) defines the payloads. The HTTP path is `/approvals/api/v1`; `0.1.0` is the version of this specification and its types package, not the URL version.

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

## Flow

1. List `/requests?status=pending` (the default) for standalone requests and batches. `recent` includes non-pending records and is for status/history, not complete pagination. The `limit` query bounds the request list, not the combined response.
2. Read `/requests/{id}` or `/batches/{id}` for the current state. Batch items are ordered; review them and any redacted arguments before deciding. Treat IDs as opaque, and treat previews and labels as untrusted display data.
3. POST `{"decision":"approved"}` or `{"decision":"denied"}` to the matching `/decision`. To **approve all** of one batch, send `decision: "approved"` and `itemIds` containing every gated, non-null `request_id` exactly once. Use the identical selection when obtaining passkey options. The legacy alias `selected` is accepted; `itemIds` takes precedence. When a channel supports partial batch approval, select a prefix of gated items; the first omitted gated item and everything after it are skipped. A batch denial denies the whole batch. A request belonging to a batch cannot be decided individually.
4. `/decisions` can decide up to 100 distinct standalone requests and whole batches in one call. Strong bulk approval requires `/decisions/options` for that exact selection. HTTP 200 can include mixed outcomes; inspect each entry instead of retrying the whole selection.
5. The first committed decision wins. Servers MUST atomically claim a pending, unexpired resource before authorizing execution; later decisions must not authorize another execution. A later valid decision for an already-decided resource gets `409` with `error: "already_decided"` and `outcome` set to the current status (which may have advanced since the decision). A 409 can also indicate a different conflict; inspect `error`. If a decision response is lost, re-read the resource instead of resubmitting the work.
6. Use the same detail GET to read the execution outcome. A successful decision response acknowledges the decision, not successful execution. A single request normally goes `pending → approved → executing → done/failed`; `pending → denied/expired` never runs. A batch goes `pending → running → done/partial/failed` or `pending → denied/expired`; inspect per-item status and `is_error`. The wire uses `done` for successful execution rather than `executed`. `shadow` (an observation that did not hold work) and `skipped` (an item that did not run) are not approvable. The approver API never exposes raw execution payloads.

Pending batches expire after six hours by default, as do standalone requests. Use the server’s `expires_at` as the authoritative deadline, even if a cached view still says `pending`. Expiry is not a decision and cannot be overridden; it does not interrupt work that was approved before the deadline.

## TypeScript

Install the [v0.1.0 release tarball](https://github.com/shcallaway/approvals-protocol/releases/tag/v0.1.0) as a dependency and use type-only imports:

```ts
import type { ApprovalList, BatchDecision } from "approvals-protocol";
```

Run `bun install`, then `bun run generate` to regenerate `index.d.ts` from `schema.json`. Run `bun run typecheck`, `bun run lint`, and `bun run build` to verify the declarations and OpenAPI document and build the package. Notifications, policy administration, and provider-specific extensions are not standardized here.
