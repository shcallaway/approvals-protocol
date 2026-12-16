# Approvals Protocol TypeScript package

Back to the [README](../README.md).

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
