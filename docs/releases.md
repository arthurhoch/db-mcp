# Releases

Pushes and pull requests run formatting, Clippy, tests and release builds on
macOS, Linux and Windows, for x64 and ARM64. Linux ARM64 tests PostgreSQL, MySQL,
Oracle and SQLite. Linux x64 tests SQL Server 2022. CI artifacts are available
for 14 days from the workflow run.

Security checks include RustSec dependency auditing, CodeQL for Rust and Actions,
workflow linting and dependency review on pull requests. Dependabot checks direct
and transitive Cargo dependencies each weekday and Actions weekly. It groups
Cargo security updates separately from routine updates. The security workflow
runs daily on the default branch, so fix lockfile audit failures there before
retrying blocked pull requests. Actions are pinned to commit hashes, and release
publishing has its own write permissions.

After CI succeeds, GitHub enables squash auto-merge for Dependabot Cargo pull
requests that change only `Cargo.toml` or `Cargo.lock`. The branch must be
current and pass dependency review and CodeQL before GitHub merges it.
Review GitHub Actions updates manually.

## Publish a version

Update `Cargo.toml`, `Cargo.lock` and `CHANGELOG.md` in a pull request. Merge after
CI passes, then tag the tested `main` commit to publish:

```sh
git switch main
git pull --ff-only
git tag -a v0.1.1 -m "DB MCP 0.1.1"
git push origin v0.1.1
```

Use `vX.Y.Z` matching the Cargo package version. The release workflow verifies
the tag, rebuilds and tests all six packages, runs security checks, generates
SHA-256 checksums and attests provenance before publishing all assets together.
Packages include a ready-to-use SQLite demo and configuration examples. Existing
release assets are not overwritten.

Each platform also produces an MCPB bundle using the pinned MCPB CLI. The build
validates its manifest, extracts the bundle, compares the executable with the
release build and runs the MCP smoke tests against that extracted executable.
Node.js is used only by the packaging tool; the installed server is a native binary.

The release includes `server.json` with the namespace
`io.github.arthurhoch/db-mcp`, the six bundle URLs and their SHA-256 hashes.
It is covered by the release checksums and provenance. After publishing the GitHub
release, the MCP Registry workflow verifies this metadata and registers the
packages using GitHub Actions OIDC. No registry password is stored in the repository.

If registry publication fails after the GitHub release is available, rerun the
MCP Registry workflow with that release tag. Rebuilding the release is unnecessary.
The publisher version and archive hash are pinned in that workflow.

The manual Release workflow accepts an existing tag; choose that same tag as the
workflow's Git ref. The workflow rejects a different triggering commit.

## Verify a download

Download the package and `SHA256SUMS` from the same release. For macOS ARM64:

```sh
grep ' db-mcp-macos-arm64.tar.gz$' SHA256SUMS | shasum -a 256 -c -
gh attestation verify db-mcp-macos-arm64.tar.gz --repo arthurhoch/db-mcp
```

On Linux, use `sha256sum -c` in place of `shasum -a 256 -c`. On Windows, compare
`Get-FileHash .\db-mcp-windows-x64.zip -Algorithm SHA256` with the corresponding
entry in `SHA256SUMS`. These commands do not require Rust.

Windows packages link the C runtime statically. The Linux binaries target glibc
systems using the Ubuntu 24.04 build environment.
macOS packages are not notarized with an Apple Developer identity; GitHub
provenance identifies the workflow that produced each archive.
