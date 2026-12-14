# Changelog

## 0.2.0

- Added opt-in subscriptions for signed `pending` and `changed` webhooks. Notifications carry identifiers and state only; clients re-read details through the existing API.
- Specified server-issued, expiring and rotatable approver-only keys for one human account. Keys can list, read and decide, but cannot approve or deny passkey-required items or execute work.
- Updated OpenAPI 3.1, JSON Schema and generated TypeScript declarations. Existing v0.1 routes, credentials and payload shapes are unchanged; the base path remains `/approvals/api/v1`.
- Added a generic architecture diagram showing the client/server boundary and first-decision-wins rule.

## 0.1.0

- Initial Approvals Protocol specification and TypeScript package.
