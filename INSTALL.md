# Installing rino-agave v4.5.2

This release is source only. Build it on the kind of host that will run it.

On a host with no validator yet, start with the host check of
[New non-voting host](#new-non-voting-host). Then do step 1 and the rest of
that section in place of step 2. No stock Agave install is needed first.

## 1. Build

Install Rust from [rustup](https://rustup.rs) and the build packages of the
[README](README.md#build). The target is 64-bit little-endian Linux with glibc.

```bash
git clone --depth 1 --branch v4.5.2 https://github.com/RetsinaSoftware/rino-agave.git &&
    cd rino-agave &&
    ./cargo build --release --locked -p agave-validator &&
    target/release/agave-validator --version
```

The version is `4.5.2`.

## 2. Install and restart

This step is for the operator of an existing validator. Install
`target/release/agave-validator` in place of your validator binary, the way
you do for Agave `v4.5.2`, with your existing arguments. Set `VALIDATOR_BIN`
to its path. For XDP in copy mode, the default, grant these capabilities to
the installed file.

```bash
sudo setcap 'cap_net_admin,cap_net_raw+eip' "${VALIDATOR_BIN:?set it to the installed agave-validator}"
```

With `--no-xdp` skip this command. With `--xdp-zero-copy` replace
`cap_net_admin,cap_net_raw+eip` with
`cap_net_admin,cap_net_raw,cap_bpf,cap_perfmon+eip`. A procedure with a backup
and the rollback are in
[section 5 of OPTIONS.md](https://github.com/RetsinaSoftware/mev-runner/blob/main/OPTIONS.md#5-install-the-validator-and-restart-it).

Restart the validator in a restart window by your own procedure. With no
`--mev-*` option it is meant to run as upstream does.

## New non-voting host

An optional path for a host that runs no validator yet. The binary of step 1
is the only validator it needs. It uses a fresh identity without stake, no
vote account and no key of a live validator. Such a node serves to check that
the validator, the feed and the runner connect. It is no test of block
production.

Work as your regular operator account with `sudo`, in one interactive bash
shell, never as root and never as the validator's account. The host needs
`git` and `curl`. Stop at any error. After an I/O error or a read-only file
system, do not go on with this host until its storage is repaired.

**Host check, before step 1.** The host meets the
[requirements](https://docs.anza.xyz/operations/requirements). From
[Setup a validator](https://docs.anza.xyz/operations/setup-a-validator) take
only the host tuning, the non-root validator account and the systemd service.
Skip its vote account, its stake and its install of a stock release. Reserve
CPUs for the runner that the validator's unit does not use.

Set the validator's account and three new directories. The lines below are
an example. Each path is absolute and does not exist yet. Its parent
directory exists, is one you trust, has no symbolic link in its path and
lies on the mounted file system you intend. Never use an existing ledger,
accounts directory or identity.

```bash
VALIDATOR_USER=sol
KEYS=/home/sol/rino-keys
LEDGER=/mnt/ledger/rino
ACCOUNTS=/mnt/accounts/rino
```

```bash
VALIDATOR_UID="$(id -u "${VALIDATOR_USER:?}")" && [ "$VALIDATOR_UID" != 0 ] &&
    [ "${KEYS:?}" != "${LEDGER:?}" ] && [ "$KEYS" != "${ACCOUNTS:?}" ] && [ "$LEDGER" != "$ACCOUNTS" ] &&
    for P in /opt/rino-agave "$KEYS" "$LEDGER" "$ACCOUNTS"
    do D="$(dirname -- "$P")" && [ "$P" = "$D/$(basename -- "$P")" ] && [ "$(sudo realpath -e -- "$D")" = "$D" ] && sudo test ! -e "$P" && sudo test ! -L "$P" && sudo findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS -T "$D" && echo "ok: $P" || echo "FAIL: $P"
    done
sudo dmesg --level=err,crit,alert,emerg | tail -n 20
```

Go on only with four lines of `ok`. Above each is the mount of its parent.
It must be the file system you intend, with `rw` in its options. The kernel
log must show no I/O or file system error. Keep this shell for step 1 and
for the rest of this section.

**Binaries, directories and identity, after step 1.** Run this in the
`rino-agave` directory of step 1. Every directory is created without its
parents, so the block stops at a missing parent or at anything that already
exists, a dangling link included. It writes over nothing.

```bash
./cargo build --release --locked -p solana-keygen &&
    target/release/solana-keygen --version &&
    VALIDATOR_GROUP="$(id -gn "${VALIDATOR_USER:?}")" &&
    sudo mkdir -m 0755 /opt/rino-agave && sudo mkdir -m 0755 /opt/rino-agave/bin &&
    sudo install -o root -g root -m 0755 -- target/release/agave-validator target/release/solana-keygen /opt/rino-agave/bin/ &&
    sudo mkdir -m 0700 -- "${KEYS:?}" "${LEDGER:?}" "${ACCOUNTS:?}" &&
    sudo chown -- "$VALIDATOR_USER:$VALIDATOR_GROUP" "$KEYS" "$LEDGER" "$ACCOUNTS" &&
    sudo -u "$VALIDATOR_USER" sh -c 'test -w "$1" && test -w "$2" && test -w "$3"' sh "$KEYS" "$LEDGER" "$ACCOUNTS" &&
    sudo -u "$VALIDATOR_USER" sh -c 'umask 077 && exec /opt/rino-agave/bin/solana-keygen new --silent --no-bip39-passphrase --outfile "$1"' sh "$KEYS/identity.json" &&
    sudo stat -c '%U %a %n' "$KEYS" "$KEYS/identity.json" "$LEDGER" "$ACCOUNTS"
```

The last command prints the validator's account with `700` for each
directory and `600` for the key file. The identity is new and no seed phrase
is shown, so the file is its only copy. Never print it, copy it to another
host or use the identity of another validator. If the block stops part way,
do not run it again. Inspect what it created and go on by hand at the
command that failed.

**Service.** Write a new unit for the validator yourself, as the Anza guide
describes, under a name that no unit on the host has yet. Its `User=` is the
validator's account, never root, and it starts
`/opt/rino-agave/bin/agave-validator` with these arguments and your paths.

```text
--identity /home/sol/rino-keys/identity.json
--ledger /mnt/ledger/rino
--accounts /mnt/accounts/rino
--no-voting
--no-xdp
--private-rpc
--rpc-bind-address 127.0.0.1
--rpc-port 8899
```

This is an excerpt. Add the arguments that join the cluster you chose, such
as its entrypoints, known validators and genesis hash.
[Setup an RPC node](https://docs.anza.xyz/operations/setup-an-rpc-node) shows
them for testnet, so take the values of your own cluster from its official
documentation. Leave out `--vote-account`, `--full-rpc-api` and any RPC
address other than loopback, and never use a voting identity. With `--no-xdp`
the binary needs no file capabilities.

Set `VALIDATOR_UNIT` to the name of your new unit and look at what systemd
will run.

```bash
VALIDATOR_UNIT=rino-agave.service
```

```bash
sudo systemctl daemon-reload &&
    systemctl show "${VALIDATOR_UNIT:?}" -p User -p ExecStart --no-pager
```

It must show the validator's account and the command above. If the unit runs
a start script, read the command there. Only then start it.

```bash
[ "$(systemctl show "${VALIDATOR_UNIT:?}" -p User --value)" = "${VALIDATOR_USER:?}" ] &&
    sudo systemctl start "$VALIDATOR_UNIT"
```

**Check.** The node first downloads a snapshot and catches up, which can take
a long time.

```bash
systemctl is-active "$VALIDATOR_UNIT"
curl -s -X POST -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"getHealth"}' http://127.0.0.1:8899
curl -s -X POST -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"getSlot"}' http://127.0.0.1:8899
```

The first prints `active`. A `getHealth` result of `ok` is a sign of
readiness and no proof of sync on its own. Send the same `getSlot` request to
an RPC endpoint of your cluster that you trust. The node is in sync when its
slot stays close to that one. Then run the two `curl` checks of `getVersion`
and `getAccountInfo` from
[section 5 of OPTIONS.md](https://github.com/RetsinaSoftware/mev-runner/blob/main/OPTIONS.md#5-install-the-validator-and-restart-it).
Go on with step 3 only when both answer as described there.

## 3. Retsina MEV module (optional)

Continue with the
[installation guide of `mev-runner`](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md).
It sets up the runner and prints two validator options. The feed is on only
after you add them to the validator's arguments and restart it yourself. On a
non-voting host keep `--no-voting` and every other argument, and name the
ledger and keys directories as the ones to hide from the runner, never a key
file. All options are in
[OPERATOR.md](docs/mev/OPERATOR.md#validator-options).
