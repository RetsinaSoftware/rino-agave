<p align="center">
  <img src="docs/assets/rino.svg" alt="Rino icon, an angular rhino head" width="128">
</p>

# rino-agave v4.5.2

**Rino Agave is a Solana validator based on Anza Agave `v4.5.2`.**
Its optional MEV feed lets operators run a strategy in a separate process and
replace it without restarting the validator.

[Installation guide](INSTALL.md) · [Release notes](RELEASE_NOTES.md) · [Operator guide](docs/mev/OPERATOR.md) · [Rino overview](https://github.com/RetsinaSoftware)

Choose this fork or [rino-jito](https://github.com/RetsinaSoftware/rino-jito).
The validator works without the runner, and the feed is off by default.

> **Optional runner and Retsina MEV module.** Build and install this validator
> by hand with [INSTALL.md](INSTALL.md). Before its restart, for a validator that
> runs as a systemd service under a non-root user, one command in the
> [installation guide of `mev-runner`](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md)
> builds the runner and installs the proprietary module from the first-install
> archive, with no separate download. The installer never edits or restarts
> the validator. In
> [step 3](INSTALL.md#3-retsina-mev-module-optional) of this repository's guide
> you add `--mev-socket`, `--mev-runner-uid`, `--mev-inject` and the
> loopback RPC options and restart the validator yourself, once. Rino Agave
> has no BAM. Stage 1 is feed only and sends nothing. The optional stage 2,
> [Active execution](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md#active-execution),
> gives the module a dedicated funded wallet and turns on sending, which can
> spend real funds. Prepare a backup first and hand voting over only after
> the checks.

| | |
| --- | --- |
| Release | `v4.5.2` |
| Upstream base | Anza Agave `v4.5.2`, commit `cc3309b573fc46ea7e5beece3bcfb2b455cf3599` |
| Rust toolchain | `1.99.1`, pinned in `rust-toolchain.toml` |
| Control protocol (validator and runner) | `1.6` |
| Module ABI supported by `mev-runner` | `1.2` |
| ABI of Retsina MEV module `v1.0.1` | `1.1` |
| Compatible standalone runner | [`mev-runner` `v1.0.0`](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0) |
| Supported target | 64-bit little-endian Linux with glibc |

## Build

This release is source only. Install Rust with [rustup](https://rustup.rs) and
the build packages. `./cargo` selects the pinned toolchain.

On Ubuntu

```bash
sudo apt-get update
sudo apt-get install libssl-dev libudev-dev pkg-config zlib1g-dev llvm clang cmake make libprotobuf-dev protobuf-compiler libclang-dev
```

On Fedora

```bash
sudo dnf install openssl-devel systemd-devel pkg-config zlib-devel llvm clang cmake make protobuf-devel protobuf-compiler perl-core clang-devel
```

Then build the validator.

```bash
./cargo build --release --locked -p agave-validator
```

[INSTALL.md](INSTALL.md) continues from here to an installed validator.

## MEV feed

- The feed is off by default. It stays off until the validator is started
  with `--mev-socket`.
- With the feed on, `mev-runner` loads one module, a shared library. No
  strategy module is in this tree. The Retsina MEV module is a proprietary
  binary, released separately as
  [retsina-mev-module `v1.0.1`](https://github.com/RetsinaSoftware/retsina-mev-module/releases/tag/v1.0.1).
  Later updates are listed under
  [module releases](https://github.com/RetsinaSoftware/retsina-mev-module/releases).
  The license of this repository does not cover it.
- The runner source is in this tree under
  [`mev-runner`](https://github.com/RetsinaSoftware/rino-agave/tree/v4.5.2/mev-runner).
  The standalone [mev-runner](https://github.com/RetsinaSoftware/mev-runner)
  has a version of its own and works with both forks.
- The runner and the validator need the same control protocol major. The
  runner loads a module with its own ABI major and an ABI minor that is not
  higher.

## Documentation

| Document | For |
| --- | --- |
| [INSTALL.md](INSTALL.md) | building and installing this release |
| [mev-runner INSTALL.md](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md) | the runner and the Retsina MEV module on an installed validator |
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
whatever the runner's user can. Run the runner as its own user, as
[OPERATOR.md](docs/mev/OPERATOR.md#users-and-socket) describes.

## License

Apache-2.0, as upstream. See [LICENSE](LICENSE). Files that came from other
projects keep their own notices.
