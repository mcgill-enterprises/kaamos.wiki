fix: resolve Node 24 / @bufbuild/protobuf v2 compatibility issues

## Root cause

Three compounding dependency problems prevented the dev environment from starting:

1. **buf 1.68.3 generates code for @bufbuild/protobuf v2, but the project
   declared ^1.10.0.** The generated _pb.ts files import from
   `@bufbuild/protobuf/codegenv2`, a subpath that doesn't exist in v1.

2. **@bufbuild/protobuf v2 was published without a `types` field or `types`
   condition in its exports map.** TypeScript could not find the declaration
   files even after upgrading to v2, because nothing pointed to them.

3. **`cloudevents@8` depends on `@bufbuild/protobuf@^1.10.0`**, causing npm to
   install a nested v1 copy inside `packages/shared/node_modules/` that
   shadowed the v2 root install at runtime. This persisted even after upgrading
   and adding `overrides`, because the lockfile preserved the nested entries.

## Changes

- **Remove `cloudevents` package** — we only used `CloudEvent` as a plain data
  container. Inlined a minimal implementation in `cloudevents.ts` to eliminate
  the transitive v1 dependency entirely.

- **Upgrade `@bufbuild/protobuf` to 2.11.0** at the root and declare it as a
  `peerDependency` in `packages/shared`. Removed it from consumer and producer
  dependencies so npm has no reason to install nested copies.

- **Add `overrides` to root `package.json`** to pin `@bufbuild/protobuf` to
  2.11.0 across the entire dependency tree.

- **Add `scripts/patch-bufbuild.mjs`** run via `postinstall` — patches the
  `exports` map of all installed copies of `@bufbuild/protobuf` to add the
  missing `types` conditions. Required because the package was published without
  them. Idempotent and covers nested copies.

- **Rewrite `cloudevents.ts` generics for v2 API** — v2 replaced
  `T extends Message` with `Desc extends DescMessage` / `MessageShape<Desc>`.
  `DescMessage` and `MessageShape` are now imported from the main package.

- **Update consumer and producer** to use v2 Schema descriptor pattern —
  import `*Schema` objects instead of v1 class constructors, use `create()`
  for message instantiation.

- **Switch dev runner from `ts-node` to `tsx`** — `ts-node/esm` via `--loader`
  is broken on Node 24. `tsx` with `--import tsx/esm` is the supported
  replacement.

- **Fix docker-compose.yml** — `CLUSTER_ID` must be a base64-encoded UUID
  (KRaft requirement). Added split listeners so inter-container traffic uses
  `kafka:29092` and host traffic uses `localhost:9092`, preventing the init
  container from following a `localhost` advertisement back to itself.