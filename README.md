# pnpm-closure-minimal

Minimal reproduction of a pnpm peer-resolution bug: with `autoInstallPeers: true`,
a version of `effect` declared in a workspace package's own `devDependencies`
leaks into the peer resolution of packages deep inside a dependency's closure,
overriding the `effect` version that closure provides for itself.

## Setup

One workspace package, `packages/effect4`, with two relevant declarations:

- `@savvy-web/bundler` — its dependency `@savvy-web/tsdown-plugins` depends on
  Effect v3 packages (`@effect/cluster`, `@effect/sql`, `@effect/workflow`,
  `@effect/platform-node`, ...) as **regular dependencies**, and also declares
  `effect: ^3.21.4` as a **regular dependency**. Its closure is fully
  self-contained.
- `effect: ^4.0.0-beta.93` — as a devDependency (and peerDependency) of the
  workspace package itself.

## Reproduce

```bash
pnpm install --lockfile-only --ignore-scripts
```

Output:

```text
 WARN  Issues with peer dependencies found
packages/effect4
├─┬ @effect/cluster 0.59.0
│ └── ✕ unmet peer effect@^3.21.2: found 4.0.0-beta.93
...
```

## Expected

The `effect` peer of `@effect/cluster` (and siblings) should resolve to the
`effect@3.21.4` provided by their direct dependent, `@savvy-web/tsdown-plugins`
— the nearest package in the graph that supplies `effect`. The `effect@4` at
the importer level should never be a candidate, because the peer is already
satisfied closer to the package.

## Actual

The lockfile snapshot for `@savvy-web/tsdown-plugins` is incoherent — some of
its Effect deps bind their `effect` peer to v3, others to the importer's v4:

```text
'@savvy-web/tsdown-plugins@1.1.7(@types/node@26.1.0)':
  dependencies:
    effect: 3.21.4
    '@effect/platform': 0.96.2(effect@3.21.4)            # v3 — correct
    '@effect/cluster': 0.59.0(...)(effect@4.0.0-beta.93)  # v4 — wrong
    '@effect/sql': 0.51.1(...)(effect@4.0.0-beta.93)      # v4 — wrong
    '@effect/workflow': 0.18.2(...)(effect@4.0.0-beta.93) # v4 — wrong
```

At runtime this crashes: `@effect/cluster` (compiled against Effect 3) gets
Effect v4 hardlinked as its peer and fails with
`ERR_MODULE_NOT_FOUND: Cannot find module '.../effect/dist/FiberRef.js'`.

## Isolation

Either of these changes makes every `effect` peer in the closure resolve to
`3.21.4` and the warnings disappear:

1. Set `autoInstallPeers: false` in `pnpm-workspace.yaml` (the only remaining
   warning is `@typescript/native-preview`, a genuinely missing peer of the
   bundler that autoInstallPeers had been auto-adding).
2. Remove `effect` from the workspace package's `devDependencies` and
   `peerDependencies` (or move `@savvy-web/bundler` to a different importer,
   e.g. the workspace root).

So the bug requires both `autoInstallPeers: true` and an incompatible `effect`
version in the same importer as the bundler.

## Checking a lockfile for the poisoning

The quickest signal is the set of `effect` versions referenced by the
`@effect/cluster` snapshot keys. Broken installs mix v3 and v4; a correct
install shows only `effect@3.21.4`:

```bash
grep -o "'@effect/cluster@0.59.0[^:]*" pnpm-lock.yaml | grep -o "effect@[0-9][^)]*" | sort | uniq -c
```

```text
# broken (stock pnpm 11):
  10 effect@3.21.4
   4 effect@4.0.0-beta.93

# fixed:
  14 effect@3.21.4
```

`pnpm peers check` gives the human-readable version of the same signal
(`unmet peer effect ^3.21.2: installed 4.0.0-beta.93` when broken, clean when
fixed).

## See it broken (stock pnpm 11)

```bash
npm install -g pnpm@11   # or: corepack use pnpm@11
git clone https://github.com/spencerbeggs/pnpm-closure-minimal.git
cd pnpm-closure-minimal
rm -rf node_modules pnpm-lock.yaml
pnpm install --lockfile-only --ignore-scripts
pnpm peers check
# → ✕ unmet peer effect: Installed: 4.0.0-beta.93, Wanted: ^3.21.2
#   (@effect/cluster, @effect/platform-node, @effect/rpc, @effect/sql, @effect/workflow)
```

## See it fixed (fork branch)

The fix lives on the [`bug/peer-closures`](https://github.com/spencerbeggs/pnpm/tree/bug/peer-closures)
branch of [spencerbeggs/pnpm](https://github.com/spencerbeggs/pnpm) — it stops
the peer providers that `autoInstallPeers` attaches to the root project from
being peer-resolved a second time in the root context.

Build the fork's CLI (needs Node ≥ 24 and a global pnpm 11, which also
provides the `pn`/`pnx` aliases the build scripts use):

```bash
git clone --depth 1 --branch bug/peer-closures https://github.com/spencerbeggs/pnpm.git /tmp/pnpm-fork
cd /tmp/pnpm-fork
pnpm install
pnpm run compile   # a few minutes; bundles the CLI to pnpm11/pnpm/dist/pnpm.mjs
```

Then rerun the reproduction with the freshly built pnpm:

```bash
cd path/to/pnpm-closure-minimal
rm -rf node_modules pnpm-lock.yaml
node /tmp/pnpm-fork/pnpm11/pnpm/dist/pnpm.mjs install --lockfile-only --ignore-scripts
node /tmp/pnpm-fork/pnpm11/pnpm/dist/pnpm.mjs peers check
# → No peer dependency issues found
grep -o "'@effect/cluster@0.59.0[^:]*" pnpm-lock.yaml | grep -o "effect@[0-9][^)]*" | sort | uniq -c
# →   14 effect@3.21.4
```

The fix holds across the whole isolation matrix: with or without `effect@4`
in the importer, and with `autoInstallPeers` on or off, every `effect` peer
in the bundler closure resolves to `3.21.4`.

## Environment

Reproduces on pnpm 10.34.1 and 11.10.0, Node 26.4.0, macOS.

Related: [pnpm/pnpm#4993](https://github.com/pnpm/pnpm/issues/4993),
[pnpm discussion #6450](https://github.com/orgs/pnpm/discussions/6450),
[How peers are resolved](https://pnpm.io/how-peers-are-resolved).
