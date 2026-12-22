# Approvals Protocol

Approvals Protocol is an HTTP contract for apps that review requests from agents.

[![CI](https://github.com/shcallaway/approvals-protocol/actions/workflows/ci.yml/badge.svg)](https://github.com/shcallaway/approvals-protocol/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/shcallaway/approvals-protocol)](https://github.com/shcallaway/approvals-protocol/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

```text
$ jq -r '.paths["/requests"].get.operationId, .paths["/decisions"].post.operationId' openapi.json
listApprovals
decideBulk
```

```sh
npm install https://github.com/shcallaway/approvals-protocol/releases/download/v0.3.0/shcallaway-approvals-protocol-0.3.0.tgz
```

## Install

```sh
npm install https://github.com/shcallaway/approvals-protocol/releases/download/v0.3.0/shcallaway-approvals-protocol-0.3.0.tgz
```

The package contains the schemas and TypeScript declarations; it does not run a server. See the [TypeScript guide](docs/typescript.md) for imports, and version upgrades (install from the release tarball; there is no registry).

## How it works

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

The [specification](SPEC.md) defines the HTTP contract at `/approvals/api/v1`. See the [OpenAPI routes](openapi.json), [JSON Schema payloads](schema.json) and [changelog](CHANGELOG.md). For client implementations, see [Approvals App](https://github.com/shcallaway/approvals-app) and [Approvals Discord](https://github.com/shcallaway/approvals-discord).

## Limitations

- The protocol covers review and decisions. It does not define how agents submit work, how servers provision credentials or how requesters receive raw results.
- Webhook delivery is optional and events can be missed. Clients must check the API for current state.
- The HTTP contract is v0.2; package v0.3.0 changes the package name, not the wire format.

## Development

```sh
bun install --frozen-lockfile
bun run typecheck && bun run lint && bun run build
```

PRs welcome; open an issue first for big changes.

## Status

Experimental

---

Built by [Sherwood Callaway](https://sherwoodcallaway.com). [MIT licensed](LICENSE).
