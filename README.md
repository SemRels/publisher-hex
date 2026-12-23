# publisher-hex

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-hex?label=version&color=blue)](https://github.com/SemRels/publisher-hex/releases/latest)
[![CI](https://github.com/SemRels/publisher-hex/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-hex/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-hex)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-hex/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-hex)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-hex)](https://api.reuse.software/info/github.com/SemRels/publisher-hex)

Publishes an Elixir Mix project with `mix hex.publish package --yes`. Elixir,
Mix and Hex must be installed and Hex authentication configured, for example
through `HEX_API_KEY`.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-hex`. semrel starts the binary and talks to it over
the semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the binary
in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and implements the `PublisherPlugin` service. It requires
a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)); the legacy
env/stdout/exit-code protocol is no longer supported.

Running the binary directly prints a hint and exits with code `2`;
`--version` prints the plugin name and version. `Publish` returns the published
Mix project directory as `<dir>@<version>` in `published`.

## Installation

```sh
semrel plugin install @semrel/publisher-hex
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-hex/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-hex:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-hex:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-hex/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The image is distroless and contains only the plugin binary, so it does not
include Elixir, Mix or Hex. Use the native binary where those tools are
installed.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-hex"
    phase: release
    args:
      dir: .
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table directly (for example in your CI
environment); `args` take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Directory of the Mix project; must contain `mix.exs`. | `.` |

## Release context used

The plugin reads the release context from the gRPC request, never from the
process environment:

| Field | Description |
| --- | --- |
| `version` | Release version; a leading `v` is removed. |
| `next_version` | Used when `version` is empty; a leading `v` is removed. |
| `dry_run` | When true, the plugin validates its inputs and reports the command instead of running it. |

## Behavior

Before publishing, the plugin evaluates the Mix project and checks its version
against the release version. Project evaluation executes project code, as does
Mix publishing.

In dry-run mode the plugin only checks that `mix.exs` exists and
previews the command; it does not execute Mix, evaluate the project version, or
publish. Standalone rebar3 projects are not supported, only Mix projects.

## Testing

Call the plugin through semrel instead of running the binary directly:

```sh
semrel plugin call semrel-plugin-publisher-hex --phase release \
  --version 1.2.3 --dry-run --arg dir=.
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-hex/
