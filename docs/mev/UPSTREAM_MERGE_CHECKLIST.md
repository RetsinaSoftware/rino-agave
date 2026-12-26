# Compatibility checklist

What this release is compatible with, what a build of it must keep true, and
what to check before you rely on it. The baseline is Anza Agave
`v4.5.2`.

Related documentation: [OPERATOR.md](OPERATOR.md), [METRICS.md](METRICS.md),
[module-abi.md](module-abi.md), [feed-format.md](feed-format.md).

## 1. Versions of this release

| | |
| --- | --- |
| Upstream base | Anza Agave `v4.5.2`, commit `cc3309b573fc46ea7e5beece3bcfb2b455cf3599` |
| Workspace version | `4.5.2` |
| Rust toolchain | `1.99.1` |
| Control protocol (validator and runner) | `1.6` |
| Module ABI (runner and module) | `1.2` |
| Compatible standalone runner | [`mev-runner` `v1.0.0`](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0) |

- A runner and a validator need the same control protocol major. The session
  runs at the lower of the two minors.
- A runner loads a module whose ABI major equals its own and whose ABI minor is
  not higher.

## 2. Invariants

1. **Flag off means upstream.** Started without `--mev-socket` and
   `--mev-inject`, the validator behaves as the upstream tag does, apart from
   one atomic load at each hook.
2. **Small changes to upstream files.** A change to an upstream file is meant
   to be an addition or a minimal call of a hook. Most of the feed's code is in
   the `mev-*` crates, `runtime/src/mev*` and `core/src/mev/`. More of it is in
   the validator CLI (`validator/src/commands/mev_gate/`,
   `validator/src/commands/run/args/mev_config.rs`), the admin RPC,
   `dev-bins/mev-tx-accept/`, `local-cluster/tests/mev_*` and
   `runtime/benches/mev_tx_commit*`.
3. **No host-specific defaults.** No CPU-model build flags and no defaults
   tuned for one host.

## 3. Assumptions about the upstream validator

The feed relies on these. They are re-checked on every move to a new upstream
tag.

| # | Assumption | If it broke |
| --- | --- | --- |
| 1 | No two standalone stores of one key run at the same time in one bank. | Records of one key in one bank out of order. |
| 2 | The MEV host is installed before validator threads publish, and removed during an orderly shutdown within its deadlines. | A validator exit that hangs. |
| 3 | Bank lifecycle events created, frozen, rooted, dead and discarded are each reported once per bank. | A module's view of the bank tree goes wrong. |
| 4 | The table of `TransactionError` codes matches upstream, in declaration order. | Wrong or missing `err_code` in `TX_COMMIT`. |
| 5 | Every path that commits transactions or saves accounts passes through the hooks. The paths are banking, inject, the unified scheduler and replay. | Missing `TX_COMMIT` records, or a wrong index or origin. |
| 6 | The fields `bamExcluded`, `bamActive` and `reject_bam_active` stay in the status and metric schema and report `false` or `0`. Agave has no BAM subsystem. | Tooling shared with Rino Jito stops working. |
| 7 | An injected transaction is never rescheduled across a leader handover and never enters the market gate again. | An injected transaction in the wrong slot. |
| 8 | Completed data sets are read for the feed only while a session asks for deshredded transactions. | Needless blockstore reads, or missing deshred records. |

## 4. Checks for a build

Run from the root of the validator tree.

- [ ] It builds with the lock file.
  `./cargo build --release --locked -p agave-validator -p mev-runner -p mev-placeholder-module`
- [ ] The tests of the MEV crates pass.
  `./cargo test --locked -p mev-api -p mev-host -p mev-runner -p mev-pool-cache -p mev-placeholder-module -p mev-feed-recorder -p mev-feed-replay -p mev-feed-file -p mev-snapshot-fill`
- [ ] The validator-side tests pass.
  - `./cargo test --locked -p solana-runtime mev`
  - `./cargo test --locked -p agave-validator --lib mev`
  - `./cargo test --locked -p solana-accounts-db load_without_caching`
- [ ] The header `mev-api/include/mev_module.h` compiles as C11 and as C++11
  with `-Wall -Wextra -Werror -pedantic`.
- [ ] `docs/mev/examples/minimal_module.c` compiles with `cc` alone.

## 5. Checks for an operator

- [ ] **Flag off.** Start the validator without any `--mev-*` option and
  confirm it runs as before.
- [ ] **Versions.** The runner and the validator are from the same release, or
  have the same control protocol major. The module's ABI major equals the
  runner's and its minor is not higher.
- [ ] **Module digest.** The module's SHA-256 equals the one its publisher
  states, and the runner is started with `--module-sha256`.
- [ ] **Separate user.** The runner has its own user, named to the validator
  with `--mev-runner-uid`.
- [ ] **Memory.** The feed's region fits. See
  [Memory of the rings](OPERATOR.md#memory-of-the-rings).
- [ ] **Inject and gate** stay off (`--mev-inject` absent) until the feed alone
  has run as you expect.
