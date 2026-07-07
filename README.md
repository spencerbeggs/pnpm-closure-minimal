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

## Environment

Reproduces on pnpm 10.34.1 and 11.10.0, Node 26.4.0, macOS.

Related: [pnpm/pnpm#4993](https://github.com/pnpm/pnpm/issues/4993),
[pnpm discussion #6450](https://github.com/orgs/pnpm/discussions/6450),
[How peers are resolved](https://pnpm.io/how-peers-are-resolved).
