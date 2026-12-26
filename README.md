<p align="center">
  <img src="docs/assets/rino.svg" alt="Rino icon, an angular rhino head" width="128">
</p>

# rino-agave v4.5.2

**Rino Agave is a Solana validator based on Anza Agave `v4.5.2`.**
Its optional MEV feed lets operators run a strategy in a separate process and
replace it without restarting the validator.

[Installation guide](INSTALL.md) · [Release notes](RELEASE_NOTES.md) · [Operator guide](docs/mev/OPERATOR.md)

> **First install with the Retsina MEV module.** Follow the
> [installation guide of `mev-runner`](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md).
> The archive it uses is an asset of the
> [`mev-runner` `v1.0.0` release](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0).

- **Build from source.** This release includes the validator and `mev-runner`
  source. Build both locally if you plan to use the feed. No compiled validator
  or runner is distributed.
- **Off by default.** The MEV feed stays off until the validator is started
  with `--mev-socket`.
- **Connect a module.** With the feed enabled, `mev-runner` loads your shared
  library and reads subscribed records from shared memory. Enable
  `--mev-inject` separately to let the module submit pre-signed transactions.
  No strategy module is in this tree.

| | |
| --- | --- |
| Release | `v4.5.2` |
| Upstream base | Anza Agave `v4.5.2`, commit `cc3309b573fc46ea7e5beece3bcfb2b455cf3599` |
| Workspace version | `4.5.2` |
| Rust toolchain | `1.99.1`, pinned in `rust-toolchain.toml` |
| Control protocol (validator and runner) | `1.6` |
| Module ABI (runner and module) | `1.2` |
| Compatible standalone runner | [`mev-runner` `v1.0.0`](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0) |
| Supported target | 64-bit little-endian Linux with glibc |

## Build

Install Rust with [rustup](https://rustup.rs). `./cargo` selects the pinned
toolchain. Then install the build packages.

On Ubuntu

```bash
sudo apt-get update
sudo apt-get install libssl-dev libudev-dev pkg-config zlib1g-dev llvm clang cmake make libprotobuf-dev protobuf-compiler libclang-dev
```

On Fedora

```bash
sudo dnf install openssl-devel systemd-devel pkg-config zlib-devel llvm clang cmake make protobuf-devel protobuf-compiler perl-core clang-devel
```

Build the validator.

```bash
./cargo build --release --locked -p agave-validator
```

A validator needs nothing more. For a host that will run the feed, also build
the runner, and the example module if you want one to try it with.

```bash
./cargo build --release --locked -p mev-runner -p mev-placeholder-module
```

[INSTALL.md](INSTALL.md) has the whole procedure, from getting the source to
turning the feed on.

## Documentation

| Document | For |
| --- | --- |
| [INSTALL.md](INSTALL.md) | building, verifying and installing this release |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | what this release contains |
| [docs/mev/OPERATOR.md](docs/mev/OPERATOR.md) | running the feed and the runner, with all options |
| [docs/mev/METRICS.md](docs/mev/METRICS.md) | metrics, log lines and budgets |
| [docs/mev/DESIGN.md](docs/mev/DESIGN.md) | overview of the design |
| [docs/mev/module-abi.md](docs/mev/module-abi.md) | the C ABI of a module (normative) |
| [docs/mev/feed-format.md](docs/mev/feed-format.md) | the wire format of the feed (normative) |
| [docs/mev/examples/](docs/mev/examples/README.md) | a minimal module in C |
| [docs/mev/UPSTREAM_MERGE_CHECKLIST.md](docs/mev/UPSTREAM_MERGE_CHECKLIST.md) | compatibility checklist |

The operator guide and the metrics reference are shared with Rino Jito. Notes
marked "`rino-jito` only" describe that validator and do not apply here.

## Compatibility

- **Runner and validator** must have the same control protocol major. A session
  runs at the lower of the two minors. This release speaks
  `1.6`.
- **Module and runner.** The runner loads a module whose ABI major equals its
  own and whose ABI minor is not higher. This release has ABI
  `1.2`.
- **Standalone runner.** [`mev-runner` `v1.0.0`](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0)
  speaks control protocol `1.6` and works with this validator.
  You can use it in place of the runner built from this tree.
- **Modules.** No module is in this tree but the example
  `mev-placeholder-module`, which counts and mirrors records. The Retsina MEV
  module is a proprietary binary, released separately as
  [retsina-mev-module `v1.0.0`](https://github.com/RetsinaSoftware/retsina-mev-module/releases/tag/v1.0.0)
  and inside the first-install archive of `mev-runner` `v1.0.0`. The license
  of this repository does not cover it.

## What differs from the upstream repository

- This repository holds one snapshot per release, without commit history.
- Upstream CI and release automation is not included (`.github/`,
  `.buildkite/`, `.mergify.yml`, `.codecov.yml`, `RELEASE.md`).
- `README.md`, `INSTALL.md` and `RELEASE_NOTES.md` are written for this release.
- The MEV feed is added. Most of it is in the `mev-*` crates, `docs/mev/`,
  `runtime/src/mev*` and `core/src/mev/`. It also includes the `--mev-*`
  options and MEV subcommands of the validator CLI, the MEV admin RPC methods,
  `dev-bins/mev-tx-accept/`, `local-cluster/tests/mev_*` and
  `runtime/benches/mev_tx_commit*`.
- Some upstream files carry hooks that call into the feed. The compatibility
  checklist describes the assumptions behind them.

## Security

Load only a module you trust. It sees the whole subscribed feed, including
transactions executed as leader before the block is public, and can reach
whatever the runner's user can. Pin the module with `--module-sha256`, and run
the runner as its own user, as
[OPERATOR.md](docs/mev/OPERATOR.md#users-and-socket) describes.

## License

Apache-2.0, as upstream. See [LICENSE](LICENSE). Files that came from other
projects keep their own notices.
