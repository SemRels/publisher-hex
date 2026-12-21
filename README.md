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
`semrel-plugin-publisher-hex`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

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
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Directory of the Mix project; must contain `mix.exs`. | `.` |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Used when `SEMREL_VERSION` is empty; a leading `v` is removed. |
| `SEMREL_DRY_RUN` | Boolean. When true, the plugin validates its inputs and prints the command instead of running it. An unparsable value is an error. |

## Behavior

Before publishing, the plugin evaluates the Mix project and checks its version
against the release version. Project evaluation executes project code, as does
Mix publishing.

With `SEMREL_DRY_RUN=true` the plugin only checks that `mix.exs` exists and
previews the command; it does not execute Mix, evaluate the project version, or
publish. Standalone rebar3 projects are not supported, only Mix projects.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-hex/
