# rino-agave v4.5.2

Source release. Based on Anza Agave `v4.5.2`
(commit `cc3309b573fc46ea7e5beece3bcfb2b455cf3599`), workspace version `4.5.2`.

## What it adds to the upstream validator

All of it is off unless the validator is started with `--mev-socket`.

- **Feed over shared memory.** Committed transactions with the accounts they
  stored, account stores outside transactions, bank status and bank lifecycle,
  for the accounts and programs a module subscribes to.
- **`mev-runner`**, a separate process that attaches to the feed and passes the
  records to one module, a shared library with a C ABI. The validator treats
  the runner and the module as untrusted. By design a slow or failing module
  loses its session and the validator carries on.
- **Account queries** from the module, answered on a thread of their own.
- **Own-leader transaction injection** with `--mev-inject`. The module submits
  pre-signed transactions within per-slot limits. The validator holds no
  module keys and signs nothing.
- **Bounded market gate** with `--mev-gate-*`, changed at run time with
  `agave-validator set-mev-gate` and read with `get-mev-gate`.
- **Early deshredded transactions**, per subscription.
- **Admin RPC** `mevStatus` and `mevDetach`.
- **Tools** `mev-placeholder-module` (example module), `mev-feed-recorder`,
  `mev-feed-replay`, `mev-snapshot-fill` and `mev-bench`.

## Compatibility

| | |
| --- | --- |
| Control protocol | `1.6` |
| Module ABI | `1.2` |
| Rust toolchain | `1.99.1` |
| Target for the feed | 64-bit little-endian Linux with glibc |
| Compatible standalone runner | [`mev-runner` `v1.0.0`](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0), control protocol `1.6` |

- A runner and a validator need the same control protocol major. A module and
  a runner need the same ABI major, with the module's minor not higher.
- [`rino-jito`](https://github.com/RetsinaSoftware/rino-jito) offers the same runner interface. Before
  you move a runner or a module between the two validators, check the control
  protocol and module ABI versions that each release states.
- No module is shipped with this release.

## Build and install

```bash
./cargo build --release --locked -p agave-validator
```

The runner and the example module are optional
(`-p mev-runner -p mev-placeholder-module`). See [INSTALL.md](INSTALL.md).
Operation is described in [docs/mev/OPERATOR.md](docs/mev/OPERATOR.md).

## This repository

- One snapshot per release, without commit history.
- No compiled validator or runner is published here. The runner's source is
  part of this tree.
- The compiled Solana programs and test fixtures that upstream keeps in its
  tree are retained unchanged.
- Upstream CI and release automation is left out, as the
  [README](README.md#what-differs-from-the-upstream-repository) lists.

## Upstream changes

For what `v4.5.2` itself changed, see [CHANGELOG.md](CHANGELOG.md)
and the [upstream release](https://github.com/anza-xyz/agave/releases/tag/v4.5.2).
