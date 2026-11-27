# Changelog

All notable changes to @dreamer/esbuild are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.5.5] - 2026-11-27

### Added

- **Type exports on the `/builder` and `/client` subpaths**:
  `@dreamer/esbuild/builder` now re-exports `BuildOptions`, `ClientConfig`, and
  `ServerConfig` in addition to `BuilderConfig`. `@dreamer/esbuild/client`
  re-exports `BuildPlugin`. These types can be imported without loading the main
  package entry.

## [1.5.4] - 2026-11-17

### Performance

- **Module disk cache fingerprint uses file hashes**: invalidate only when
  `deno.json` or `package.json` at the project root changes. `deno.lock` is no
  longer part of the fingerprint, and the cache has no time-to-live.

## [1.5.3] - 2026-11-17

### Performance

- **O(1) lookups in the Deno and Bun module resolvers**: stop sorting and
  scanning the whole import map on every resolve. Index import-map prefixes,
  cache `deno.json` / `package.json` / `tsconfig` reads, and look up
  module-cache fallbacks by package instead of scanning the full table.

## [1.5.2] - 2026-11-15

### Performance

- **Faster official builds**: source scans follow the current entry's end
  (backend does not pull in sibling `api` / `frontend` / `mobile`); a warm
  on-disk module map skips `deno info`; `moduleCache` lookups are O(1); already
  synchronous plugin hooks stay synchronous. The timing report splits resolve,
  client bundle, and server build.

### Fixed

- **Extensionless Deno remote-cache files**: on cache miss, hashed files are
  loaded through `deno-protocol` as TypeScript or TSX (from content), so
  `import type` and JSX in modules such as `@dreamer/view/devtools/overlay` no
  longer fail as JavaScript.

## [1.5.1] - 2026-11-10

### Fixed

- **JSR subpath resolution uses the lock version**: when `deno.json` has
  `jsr:@pkg@^1.2.8` but the lock / moduleCache has 1.2.9, `resolver-deno` no
  longer strips the caret and looks up 1.2.8. Subpaths match any cached version
  with the same path; loose fallbacks pick the shortest path inside the package
  so `desktop/mod` is not bound to `desktop/basic/icons/mod.ts`. Relative
  imports use the exact cached version in protocol paths. This prevents
  production code-splitting from dropping real exports (`Link`, `Stack`, ...)
  and causing `ReferenceError`.

## [1.5.0] - 2026-11-09

### Added

- **Local dependency subpaths**: `resolver-deno` / `resolver-bun` resolve
  `@scope/pkg/subpath` when packages map to a local directory or `file:` in
  `deno.json` / `package.json` (via exports).
- **Prod `legalComments: "none"`**: `BuilderClient` / `BuilderServer` /
  `buildBundle` drop `/*! … */` license comments by default when minifying / in
  production; overridable via options.

### Fixed

- **Bun `platform: "neutral"`**: `bun build` ignores `--legal-comments`; when
  minify defaults to `none` or an explicit non-`inline` value is set, fall back
  to esbuild so license banners are stripped.
- **Stress smoke import**: use `pathToFileUrl` for dynamic import so Windows
  Deno no longer hits `Unsupported scheme "d"`.

## [1.4.2] - 2026-11-06

### Fixed

- **stripDenoCacheMetadata**: leading `// denoCacheMetadata=…` lines are removed
  by skipping the first line instead of emptying the whole file when a newline
  follows the marker (metadata-only files still become empty).

## [1.4.1] - 2026-11-06

### Fixed

- **JSON loader**: `getLoaderFromPath` in `resolver-deno` / `resolver-bun`
  returns `json` for `.json`, so client bundles can import modules like
  `@dreamer/view/devtools/overlay` that use `import … with { type: "json" }`.
- Strip trailing `// denoCacheMetadata=…` from Deno HTTP cache files so the JSON
  loader accepts them.

## [1.4.0] - 2026-11-04

### Added

- **Real `SplittingStrategy` entry promotion**: `byRoute` / `byComponent` /
  `bySize` / `custom` now walk the local relative-import graph and add matching
  modules as extra esbuild `entryPoints`, so chunks actually split (not only
  `chunkNames`). New helpers in `splitting-strategy.ts`; wired into
  `BuilderClient.build` and context creation. Boolean `splitting: true` stays
  backward-compatible (no extra scan).
- **`SplittingStrategy` path aliases + include/exclude globs**: Split-entry scan
  can follow configurable `aliases` (e.g. `@/` → `./src/`, or local entries from
  deno.json `imports` / import map / tsconfig `paths`) and promote modules via
  `include` / filter via `exclude` (simple `*` / `**` / `?` globs). Relative
  `./` / `../` walk stays the default when `aliases` is unset. `aliases` alone
  do not trigger a scan.

### Changed

- **Package hygiene (`sideEffects`)**: `package.json` now declares
  `"sideEffects": ["./src/i18n.ts", "./src/utils/logger.ts"]` so bundlers can
  tree-shake the rest of the package. `css-injector` stays side-effect free (not
  listed). Top-level init in `i18n` / `logger` is preserved.
- **Builder cold-path dynamic imports**: `Builder` no longer statically imports
  `BuildAnalyzer`, `CacheManager`, `HTMLGenerator`, `CSSOptimizer`, or
  `AssetsProcessor`. Those modules load via `import()` on first use, so
  constructing a `Builder` (or importing only client/server/bundle subpaths)
  stays thinner. Behavior is unchanged.

### Compatibility

- Deno 2.9+ / Bun 1.3+ / Node.js 22+
- 595 tests pass on Deno, 519 on Bun (CI 9-job matrix green: Deno/Bun/Node ×
  Linux/macOS/Windows).

---

## [1.3.0] - 2026-07-23

### Added

- **Node.js 22+ compatibility**: The package now runs on Node.js 22+ via `tsx`
  for TypeScript transpilation. `package.json` declares `engines.node >= 22`, a
  `test:node` script, and `npm:@jsr/dreamer__*` dependencies.
- **9-job CI matrix**: Deno 2.9 / Bun 1.3 / Node.js 22 × Linux/macOS/Windows
  (was 6-job: Deno + Bun only).
- **Locale locking for 5 test files**: `builder-error-handling.test.ts`,
  `builder-internal-methods.test.ts`, `build-analyzer-internal.test.ts`,
  `build-analyzer.test.ts`, and `builder-server-advanced.test.ts` now call
  `setEsbuildLocale("zh-CN")` at module level to deterministically pass `$tr`
  Chinese-string assertions regardless of CI/development-machine locale.
- **`tsconfig.json`**: Bundler moduleResolution + `node` types, following the
  proven pattern from `@dreamer/auth`/`@dreamer/session`/`@dreamer/plugin`.

### Changed

- Dependencies bumped: `@dreamer/i18n` ^1.0.1 → ^1.1.2, `@dreamer/console`
  ^1.0.12 → ^1.1.0, `@dreamer/logger` ^1.0.3 → ^1.1.0,
  `@dreamer/runtime-adapter` ^1.0.18 → ^1.2.2, `@dreamer/image` ^1.0.2 → ^1.1.0,
  `@dreamer/test` ^1.1.7 → ^1.2.3.
- `deno.json` description updated to mention Node.js 22+; `minimumDependencyAge`
  set to `0`.
- `.gitignore` now ignores `package-lock.json`.
- `publish.yml` unchanged (tags-only trigger, `npx jsr publish`).

### Fixed

- **`browser-compile-socket-io.test.ts` and `resolver.test.ts`**: The
  `if (IS_DENO) { ... } else { ... }` pattern caused the Bun-branch tests to run
  on Node (where `IS_DENO` is `false`), leading to
  `Could not resolve "@dreamer/socket-io/client"` errors. Changed to
  `else if (IS_BUN)` so Node (neither Deno nor Bun) skips the runtime-specific
  resolver tests. `IS_BUN` import added to both files.
- **Node test runner parallel race condition**: Node's native test runner
  executes test files in parallel, but this package's 47 test files share a
  `tests/data/` directory for fixtures. Parallel execution caused file-creation
  / cleanup races (`Could not resolve` for files not yet created by another
  file's `beforeAll`). Fixed by adding `--test-concurrency=1` to the `test:node`
  script, ensuring serial file execution.
- **Builder (`builder.ts`) missing `await` on `validateBuildResult`**:
  `buildClient()` invoked the async `validateBuildResult()` (which throws on
  invalid output) without `await`, making validation fire-and-forget. The build
  returned "success" while the validation rejection floated and later crashed an
  unrelated concurrent test (Bun/Linux CI failure attributed to
  `应该清理客户端输出目录`). Added `await` so validation completes within the
  build's async chain and errors attribute to the correct caller. This also
  shrinks the validation window to immediately-after-build, eliminating the race
  with concurrent `tests/data/` cleanup.

### Compatibility

- Deno 2.9+ / Bun 1.3+ / Node.js 22+
- 576 tests pass on Deno, 503 on Bun, 477 on Node.js (Node has fewer because
  `IS_DENO`/`IS_BUN`-gated resolver integration tests are skipped).

---

## [1.2.0] - 2026-07-06

### Added

- **Deno resolver (`resolver-deno.ts`)**: **jsr: runtime fallback** — when a
  `jsr:` specifier misses the module cache (e.g. reached only via dynamic
  `import()`), the resolver now resolves it to a local file path via
  `deno info`, mirroring the existing `npm:` fallback. Previously jsr: cache
  misses returned `undefined`, causing esbuild `Could not resolve` errors.
- **Deno resolver (`resolver-deno.ts`)**: **`buildModuleCache` now covers
  dynamic `import()` transitive dependencies** — scans project `src/` for
  `.ts/.tsx` files, builds an aggregate entry, and runs a single
  `deno info --json` to populate the cache. Fixes modules only reachable through
  dynamic imports (e.g. route-level `() => import("../views/...")`) being absent
  from the cache.

### Fixed

- **Builder (`builder.ts`)**: `watchRebuildTimer` type changed from
  `ReturnType<typeof setTimeout>` to `number`, resolving the TS2322 type error
  under Deno 2.9 (where `setTimeout` returns `number`, not Node's `Timeout`).
- **Test (`builder-server-advanced.test.ts`)**: `useNativeCompile` test now sets
  `timeout: 180_000` to accommodate `deno compile` downloading the `denort`
  binary on first run.

---

## [1.1.9] - 2026-04-21

### Changed

- **npm / CSS toolchain (`deno.json` imports)**: **`postcss@^8.5.10`** satisfies
  **cssnano** peer **`postcss@^8.5.10`** (avoids **`8.4.x`** peer mismatches
  when this package is nested under **`@dreamer/test`**).
- **`esbuild`**, **`autoprefixer`**, **`cssnano`** use semver **`^`** ranges
  aligned with current stacks (**esbuild** **0.27.x**, **autoprefixer**
  **10.5.x**, **cssnano** **7.1.x**).
- **`@dreamer/test`**: **`^1.1.7`** (test runner / devDependency).
- **`package.json`**: NPM dependency pins updated for Bun/npm consumers
  (**esbuild** **0.27.7**, **autoprefixer** **10.5.0**, **cssnano** **7.1.7**,
  **postcss** **8.5.10**).

---

## [1.1.8] - 2026-04-20

### Fixed

- **Bun resolver (`resolver-bun.ts`)**: When the client build clears
  **`nodePaths`**, esbuild no longer failed to resolve **unscoped bare npm
  specifiers** (e.g. **`react-dom`**, **`react-dom/client`**, **`scheduler`**
  from **`@dreamer/render/client/react`** under **`bun-protocol`**). The plugin
  now resolves them with Node **`createRequire`** from candidate
  **`package.json`** anchors (walking from **`resolveDir`**, importers, and
  **`cwd()`**), and skips Node built-ins via **`isBuiltin`**. The **onResolve**
  filter uses a **Go regexp–compatible** pattern (no PCRE lookaheads).

---

## [1.1.7] - 2026-04-20

### Fixed

- **BuilderBundle / Bun / `platform: "node"`**: Previously Bun routed
  non-browser builds to a subprocess `bun build`. On Linux CI (temporary entry
  paths, cwd), that path could fail while `platform: "browser"` still worked.
  **`node` now uses the same esbuild + resolver plugin path as Deno**, matching
  stability; `neutral` and other non-browser targets still use `bun build` where
  applicable.

---

## [1.1.6] - 2026-03-22

### Changed

- **Deno disk module cache** (`deno-module-cache-disk`): Fingerprint now hashes
  `deno.json` and `deno.lock` together so config/import-map changes invalidate
  the cache even when the lock file is unchanged.
- **Deno disk module cache**: Persisted JSON is written via a temp file and
  `rename` for safer replacement; an optional directory lock plus re-read merge
  before save reduces lost `deno info` entries when multiple builds run in
  parallel.

### Added

- Unit tests for disk cache fingerprinting and save/load merge behavior
  (`tests/deno-module-cache-disk.test.ts`).

---

## [1.1.5] - 2026-03-21

### Added

- **BuilderClient / ClientConfig**: Optional `serverSideRouteBundle`. When true,
  esbuild uses `platform: "node"` and the Deno resolver marks `jsr:`/`npm:` as
  external for server-side dynamic `import` (e.g. dweb View SSR route bundles),
  avoiding browser-targeted bundling errors on `node:*` built-ins and JSON
  assets.

---

## [1.1.4] - 2026-03-21

### Fixed

- **Resolver (Bun)**: After redirecting `@jsr/scope__name` to the friendly key
  (e.g. `@dreamer/view`), resolve it with `import.meta.resolve` and return an
  **absolute** `path` with `namespace: "file"`. Returning a bare specifier
  caused esbuild to error: `Plugin "bun-resolver" returned a non-absolute path`.

---

## [1.1.3] - 2026-03-21

### Fixed

- **Resolver (Bun)**: Bare imports like `@jsr/dreamer__view` (npm-canonical JSR
  names) are rewritten to the matching `package.json` dependency key that points
  at the same `npm:@jsr/...` package (e.g. `@dreamer/view`), so client bundles
  resolve correctly when `node_modules` only contains `@dreamer/view` and not
  `@jsr/dreamer__view`.
- **Resolver (Bun)**: `findImportKeyForNpmBase` now also considers
  `devDependencies` when matching npm package identity.

---

## [1.1.2] - 2026-03-21

### Fixed

- **Resolver (Deno / JSR)**: Subpath cache key matching no longer treats a
  segment as a prefix of a longer basename (e.g. `router` no longer matches
  `router-mount.ts`). This fixes esbuild errors like “No matching export” when
  importing from `jsr:@dreamer/view/router` while the package also ships
  `router-mount.ts`.

---

## [1.1.1] - 2026-03-20

### Removed

- **Resolver / client**: Removed optional `transformTsx` from `ResolverOptions`,
  `ClientConfig`, and `BuilderClient` wiring to `denoResolverPlugin`.
- **deno.json**: Dropped unused `esbuild-plugin-solid` import map entry (align
  with `package.json`).

### Fixed

- **Resolver (Deno)**: Relative imports (`./`, `../`) are now resolved for any
  esbuild `namespace`, not only `file`. Fixes incorrect skips for paths like
  `import("../views/_layout.tsx")` from non-file namespaces.

---

## [1.1.0] - 2026-03-20

### Added

- **Resolver (Deno)**: New optional
  `transformTsx?: (path: string, source: string) => string` in
  `ResolverOptions`. When set, `.tsx` content returned from the resolver’s
  onLoad is transformed before being passed to esbuild (e.g. for @dreamer/view’s
  compileSource so that dynamically imported layouts and pages are compiled).
- **ClientConfig**: New optional
  `transformTsx?: (path: string, source: string) => string`. When
  `engine === "view"`, `BuilderClient` passes it to `denoResolverPlugin` so that
  view’s JSX compile step runs on all `.tsx` files loaded via the resolver
  (including code-split chunks like `_layout.tsx`).

---

## [1.0.40] - 2026-02-25

### Fixed

- **Resolver (Deno)**: In `buildModuleCache`, pass `stdin: "null"` to the
  `deno info` and `deno eval` subprocesses so they do not block waiting for
  stdin in CI environments without a TTY (e.g. GitHub Actions on macOS), fixing
  view build timeout on Deno Mac CI.

---

## [1.0.39] - 2026-02-24

### Changed

- **AssetsProcessor**: When building the asset path map after processing images,
  also register a short key (path without `assetsDir` prefix), e.g.
  `images/0.png` → hashed path, so that source references like `/images/0.png`
  (e.g. in view gallery) can be resolved.
- **AssetsProcessor**: In JS file path replacement, replace both the exact key
  and `"/" + key` with the hashed path, so that strings like `"/images/0.png"`
  in the bundle are updated to `"/assets/images/0.xxx.avif"`. Enables production
  to use hashed image URLs without relying on runtime asset-manifest.json.

---

## [1.0.38] - 2026-02-24

### Fixed

- **Resolver (Bun)**: Fixed server build under Bun when using dweb-cli–created
  projects: `@dreamer/plugins/*` (e.g. tailwindcss, static) are now marked
  external and resolved correctly. When package.json has
  `"@dreamer/plugins": "npm:@jsr/dreamer__plugins@^1.0.6"`, Bun installs under
  `node_modules/@dreamer/plugins`; onLoad now falls back to that path (via
  `findImportKeyForNpmBase`) in addition to `node_modules/@jsr/...`, so plugin
  subpaths resolve and no longer produce `(void 0)` at runtime after
  `bun run build` / `bun run start`.

### Changed

- **Resolver (Bun)**: All debug and warning messages now use i18n (`$tr`) with
  keys under `log.esbuild.resolverBun.*`; no hardcoded strings. Replaced
  `console.warn` with config logger or default `utils/logger` (when `logger` is
  not passed).
- **i18n**: Extended to all `src/` modules — builder, bundle, assets, cache,
  conditionalCompile, resolverDeno now use `$tr()` with locale entries in
  `en-US.json` and `zh-CN.json`.
- **Logging**: `builder-server.ts` Deno compile external warning now uses
  `this.config.logger ?? logger` instead of `console.warn`.

---

## [1.0.37] - 2026-02-23

### Fixed

- **Resolver (Bun)**: Bare `@scope/package` (no subpath) is now marked
  `external: true` in server build so packages like `@dreamer/config` are not
  bundled; avoids esbuild trying to resolve their dynamic imports (e.g. to
  `.md`/`LICENSE` files) and failing with "No loader configured for .md files".
- **Resolver (Bun)**: Path alias resolution from `tsconfig.json` `paths`: when
  the pattern ends with `/` (e.g. `"@/": ["./src/"]`), paths like
  `"@/utils/helper.ts"` are now matched correctly (previously only
  `path.startsWith(pattern + "/")` was used, which did not match `"@/"`).

---

## [1.0.36] - 2026-02-23

### Added

- **Resolver (Bun)**: `isServerBuild` option. When `true` and not `browserMode`,
  `npm:` imports are marked `external: true` so the runtime resolves them
  (aligned with Deno server build behavior).
- **BuilderServer**: Passes `isServerBuild: true` to `bunResolverPlugin` when
  building with esbuild under Bun.

---

## [1.0.35] - 2026-02-23

### Fixed

- **Resolver (Bun)**: Subpath protocol paths (e.g. `npm:@jsr/pkg@v/client`) no
  longer use `import.meta.resolve`; they are forced to `bun-protocol` so onLoad
  resolves via `package.json` exports. Avoids wrong main entry and larger
  bundles.
- **Resolver (Bun)**: Module key now uses only `protocolPath` (no importer
  prefix), so the same logical module is not duplicated across chunks; reduces
  bundle size.
- **Resolver (Bun)**: Relative imports inside bun-protocol modules (e.g.
  `./client.js`, `../types.js`) now resolve via
  `getProtocolPathResolveDir(importer)`, fixing "No matching export for Client"
  and "has no exports" when using `@dreamer/websocket/client` and similar
  packages.

### Added

- **Resolver (Bun)**: `getProtocolPathResolveDir()` helper to resolve a protocol
  path to its package directory (node_modules + exports). Used for bun-protocol
  relative path resolution.
- **Resolver (Bun)**: `hasProtocolSubpath()` to detect subpath protocol paths;
  `resolve` from `@dreamer/runtime-adapter` for path normalization.

---

## [1.0.34] - 2026-02-23

### Fixed

- **Resolver (Bun)**: Subpath imports (e.g. `@dreamer/router/client`,
  `npm:@jsr/pkg@v/client`) now resolve correctly in workspaces. Resolver no
  longer relies on `Bun.resolveSync` from plugin context; it walks up from the
  importer directory and looks up packages in each `node_modules/@jsr/...`, then
  reads `package.json` exports to resolve `./client` and other subpaths.
- **Resolver (Bun)**: When a bare version (e.g. `^1.0.2`) is found for
  `@scope/name` or `@jsr/scope__name`, it is normalized to
  `npm:@jsr/scope__name@version` so onLoad can resolve correctly. Generic for
  any JSR scope (no hardcoded `dreamer`).
- **Resolver (Bun)**: Stop walking up at filesystem root (`parent === dir`) to
  avoid crossing outside the project.

### Changed

- **Resolver (Bun)**: Removed `preferBunCacheOverDeno`; no longer prefer `.bun`
  over `.deno` cache paths.
- **Resolver (Bun)**: Script path resolution (for export targets without
  extension) now uses a shared `SCRIPT_EXTENSIONS` list and
  `resolveScriptPath()` helper, matching `.ts`/`.tsx`/`.js`/`.jsx`/`.mts`/`.mjs`
  in one place.

### Added

- **Tests**: `resolver-bun-subpath.test.ts` — integration test for Bun subpath
  resolution (runs only when `IS_BUN`); verifies that `@dreamer/router/client`
  builds and the bundle contains `createRouter`.

---

## [1.0.33] - 2026-02-22

### Added

- **Server (Bun)**: Debug logging in `buildWithBun` when `config.debug` is true:
  server build start, entry file, output dir, working dir, external list, build
  start/complete (same i18n keys as `buildWithEsbuild`), so `bun run build` with
  debug enabled shows the same style of logs as Deno.

---

## [1.0.32] - 2026-02-22

### Changed

- Chore: JSR release 1.0.32.

---

## [1.0.31] - 2026-02-20

### Fixed

- **Server (Bun)**: When building the server with Bun (`buildWithBun`), the
  output `server.js` now has `globalThis.__DWEB_PROD__ = true;` injected at the
  top so that @dreamer/dweb runs in production mode when executing the built
  file (no HMR, no request for `hmr-browser.ts`). Aligns with the esbuild
  builder path and fixes "ENOENT: hmr-browser.ts" when running `bun run start`
  after a Bun server build.

---

## [1.0.30] - 2026-02-19

### Changed

- **i18n**: i18n now auto-initializes when the module is loaded.
  `initEsbuildI18n` is no longer exported; callers and entry points (mod,
  builder, bundle, client, server, css-injector) no longer need to call it. The
  translation function `$tr` initializes i18n on first use if not yet
  initialized. Use `setEsbuildLocale` when you need to set the locale for build
  messages.
- **Dependencies**: Bumped `@dreamer/console` to ^1.0.12,
  `@dreamer/runtime-adapter` to ^1.0.15, `@dreamer/image` to ^1.0.2,
  `@dreamer/test` to ^1.0.10.

---

## [1.0.29] - 2026-02-19

### Changed

- **i18n**: Renamed translation method from `$t` to `$tr` to avoid conflict with
  global `$t`. Update existing code to use `$tr` for package messages.

---

## [1.0.28] - 2026-02-18

### Changed

- **Config**: Removed optional translation function `t` from `BuilderConfig`,
  `ClientConfig`, and `ServerConfig`. Added optional `lang?: "en-US" | "zh-CN"`
  to control language for error messages, logs, and reports (default:
  auto-detected from env).
- **Docs**: Documented `lang` and added "Internationalization (i18n)" section in
  README. Removed `docs/en-US/README.md` (root README is the English version).
  Updated `docs/zh-CN/README.md` to link to root for English.

### Added

- **i18n**: Completed locale keys for builder, server, analyzer (report HTML),
  and html-generator; replaced hardcoded strings in build-analyzer HTML and
  builder-server debug logs. Server error messages support `{stderr}` /
  `{entry}` placeholders.

---

## [1.0.27] - 2026-02-17

### Changed

- **Resolver (Deno)**: Use a single regex to match extensionless JSR specifiers
  against cache keys (`.ts`/`.tsx`/`.jsx`/`.js`/`.mts`/`.mjs`) instead of four
  separate `get` branches. Restrict subpath and `pathForProtocol` patterns to
  script extensions only so `.json` and `.d.ts` are not matched. Unify script
  extension pattern `(tsx?|jsx?|mts|mjs)` across cache lookup and path handling.

### Fixed

- **Tests (client resolver)**: Path-alias and code-splitting tests no longer
  depend on `Button.tsx` (react/jsx-runtime). Use `.ts`-only fixtures so tests
  pass in Deno test env without `npm:react` in the module cache. Remove
  try/catch so build failures fail the test instead of passing silently.

---

## [1.0.26] - 2026-02-16

### Fixed

- **Tests (client resolver)**: Add `react` and `react/jsx-runtime` to test
  project `deno.json` in "路径别名（通过 deno.json）" and
  "应该能够处理代码分割和相对路径导入" so that JSX fixtures (`Button.tsx`)
  resolve and the build succeeds. Removes "Could not resolve react/jsx-runtime"
  from post-test output in `builder-client-resolver.test.ts` and
  `build-client-resolver.test.ts`.

---

## [1.0.25] - 2026-02-16

### Fixed

- **Builder**: In `validateBuildResult`, resolve each output file path with
  `resolve(file)` before `exists`/`stat` so that relative paths are resolved
  against the current working directory. Fixes "构建产物验证失败" (build output
  validation failed) on Windows CI when `result.outputFiles` contain relative or
  differently normalized paths.

---

## [1.0.24] - 2026-02-15

### Fixed

- **Resolver (Deno)**: Use relative entry path and native `cwd` for `deno info`
  on Windows CI so that `@dreamer/socket-io/client` and other JSR subpaths
  resolve correctly. `buildModuleCache` now passes
  `relative(workDir, entryPoint)` as the entry to `deno info` (fallback to
  absolute path when entry is outside workDir) and uses `workDir` as-is for
  subprocess `cwd` (no forward-slash normalization) so the child process gets
  the correct working directory on Windows.

---

## [1.0.23] - 2026-02-15

### Added

- **Resolver (Deno)**: Full support for `.jsx` view files. JSR specifiers
  without extension now try `.jsx` and `.js` in addition to `.ts` and `.tsx`
  when resolving; the returned cache key includes the correct extension so that
  `onLoad` receives the right loader and JSX is compiled correctly.
- **Resolver (Deno)**: JSR subpath fallback `buildCandidates` now includes
  `.jsx`, `.js`, and index variants (`index.js`, `index.jsx`, and `src/` with
  these extensions) so that JSX view modules under JSR packages resolve and
  compile with the correct loader.
- **Tests**: New compilation test in `resolver-advanced.test.ts` — "local .jsx
  entry should be compiled as JSX (loader jsx)" — which builds an entry that
  imports a `.jsx` component, asserts the bundle output contains the
  JSX-compiled marker, and verifies that `.jsx` files use the `jsx` loader
  (failure would show "Expected '>' but found" if mis-parsed as TypeScript). TSX
  compilation test was already present; both `.tsx` and `.jsx` are now covered
  by explicit compile tests.

### Changed

- **Resolver (Deno)**: `getLoaderFromPath()` now returns loader `"jsx"` for
  `.jsx` files (JavaScript + JSX) and `"tsx"` only for `.tsx` files
  (TypeScript + JSX). Previously both used `"tsx"`, which could mis-handle plain
  JSX; `.jsx` view files are now compiled with esbuild’s `jsx` loader as
  intended.
- **Docs**: TEST_REPORT (en/zh) and README test sections updated: Deno test
  count 568 → 569, test date 2026-02-15, execution time ~34s, resolver-advanced
  test count 16 → 17, and descriptions updated to mention TSX/JSX compile
  coverage.

---

## [1.0.22] - 2026-02-13

### Fixed

- **Resolver**: Normalize `npm:/` and `jsr:/` specifiers (strip leading slash
  after protocol) so that `npm:/react-dom@19.2.4/client` is resolved as
  `npm:react-dom@19.2.4/client`. Applied in `getPackageImport`, jsr/npm
  onResolve, and onLoad.
- **Resolver**: Resolve JSR relative paths without extension by trying cache
  keys with `.ts`/`.tsx` (e.g. `jsr:.../src/types` → `jsr:.../src/types.ts`),
  fixing "No matching export ... EnginePacketType" when bundling
  @dreamer/socket-io client.

### Changed

- **Resolver**: Resolve bare subpaths from right to left in `getPackageImport`
  (e.g. `@dreamer/render/client/react` → base `@dreamer/render`, subpath
  `client/react`) so multi-level subpaths match project imports correctly.
- **Resolver**: Prefer `projectDir` when resolving `@scope/name` and
  `@scope/name/subpath` so that the project's `deno.json` is always used.
- **Resolver**: JSR subpath fallback uses only generic path candidates (no
  hardcoded `adapters`); npm/JSR subpaths use cache + path concatenation only
  (no subprocess).

---

## [1.0.21] - 2026-02-13

### Changed

- **Resolver**: Prefer project `deno.json` imports for all JSR/npm dependencies
  (no longer limited to `@dreamer/view`). When resolving top-level `jsr:` or
  `npm:` specifiers, if the project declares the same package, the resolver uses
  the project's version for cache lookup so that the project's dependency
  versions take precedence over transitive dependency versions (e.g. render pins
  view@1.0.2 but project uses view@1.0.5 → 1.0.5 is used).

---

## [1.0.20] - 2026-02-14

### Changed

- **Resolver**: Rewrote Deno resolver (`resolver-deno.ts`): client runtime
  (preact/react/@dreamer/view) forced bundle to avoid CDN external and hydration
  `_H` undefined; npm relative path resolution for subpaths (e.g.
  `preact/jsx-runtime`); deno-protocol support for `npm:` and relative path
  filter; bare specifier and bare subpath resolution aligned with project
  config.
- **BuilderClient**: Removed temporary debug logging (`[builder-client]` and
  `[builder-client createContext]`).

---

## [1.0.19] - 2026-02-14

### Changed

- **Tests**: Resolver advanced tests now write output under
  `tests/data/resolver-advanced` (via `beforeAll` + `getTestOutputDir`) and
  clean up automatically after run; no generated files in package root.
- **Docs**: TEST_REPORT and README test report sections updated (Deno 568, Bun
  509; resolver-advanced 16 tests, BuilderBundle 29 tests; resolver output path
  and auto-cleanup noted).

---

## [1.0.18] - 2026-02-13

### Fixed

- **Resolver**: Only treat `@` as version separator when it is preceded by `/`
  (e.g. `@scope/name@version`), so `jsr:@dreamer/runtime` is parsed as
  scope/name `@dreamer/runtime` instead of version=dreamer, subpath=runtime.
  Fixes fetch and cache lookup for packages like @dreamer/types,
  @dreamer/signal.
- **Resolver**: Use cache key (with extension) for loader when the local path is
  extension-less (Deno cache hash), so `.tsx` files get loader `tsx` and
  "Expected '>' but found 'className'" is resolved.
- **Resolver**: Match cache by import path only for no-version jsr specifiers;
  main entry is the key with no path after version, no hardcoded `mod.ts`.

### Changed

- **Resolver**: No-version specifiers (e.g. `jsr:@dreamer/signal`) now match
  pre-built cache by package prefix; cache hit avoids fetch.

---

## [1.0.17] - 2026-02-13

### Changed

- **Resolver**: Prefer the pre-built module cache in `getLocalPathFromCache`:
  for `jsr:` specifiers, try the same key format as `buildModuleCache`
  (`jsr:scope@version/src/path.ext`) first so onLoad hits cache immediately and
  skips `import.meta.resolve`, subprocess, and fetch, improving compile
  performance when the cache is already populated.

### Fixed

- **Resolver**: Add `.tsx` to pathVariants and normalize `.tsx` in fuzzy match
  so JSR subpaths like `route-page.tsx` are found from cache.

---

## [1.0.16] - 2026-02-13

### Fixed

- **Resolver**: When resolving relative imports from a deno-protocol importer
  (e.g. `dom/element.ts` importing `./shared`), if the importer's resolveDir was
  not yet in the cache, the plugin now looks up the importer's local path via
  `getLocalPathFromCache(protocolPath)` and resolves the relative path against
  that directory. This allows JSR packages (e.g. @dreamer/view) to use internal
  relative imports (e.g. `./dom/shared`) without exporting those subpaths in
  deno.json.

---

## [1.0.15] - 2026-02-13

### Fixed

- **Resolver**: For JSR importers with a subpath (e.g.
  `jsr:@dreamer/view@1.0.0-beta.27/router`), the base for relative imports is
  now the package root instead of the subpath. This makes `./meta` resolve to
  `.../meta` (matching JSR exports like `"./meta"`) instead of
  `.../router/meta`, fixing `fetchJsrSourceViaMeta` returning null for
  router/meta, router/route-page, context/signal, etc.

---

## [1.0.14] - 2026-02-13

### Fixed

- **Resolver**: When building the protocol path for JSR relative imports (e.g.
  `./meta.ts` from `jsr:@dreamer/view/router`), use subpath without extension
  (e.g. `.../meta`) to match JSR exports (e.g. `"./meta"`), and normalize the
  version in the path (strip `^`/`~`) so that `jsr:...@^1.0.0/...` and
  `jsr:...@1.0.0/...` resolve to the same module key. This fixes meta (and other
  subpaths) not being bundled or appearing as `(void 0)` when the importer had a
  caret version.

---

## [1.0.13] - 2026-02-13

### Fixed

- **Resolver**: When resolving relative imports from a JSR subpath (e.g.
  `jsr:@dreamer/view/router` importing `./meta.ts`), the plugin context’s
  `import.meta.resolve` did not yield a project cache path. The relative-path
  onResolve now runs a subprocess with the project’s `deno.json` to resolve the
  importer to a `file://` URL in the project cache, then resolves the relative
  path on disk, so view projects use local cache instead of fetch.

### Removed

- **Resolver**: Removed `resolveJsrRelativeFromMeta()` and its fetch-based
  fallback (JSR meta.json over HTTP); resolution now relies on subprocess +
  project cache only.
- **Tests**: Removed `resolver-view-subpath.test.ts` (it only tested the removed
  API).

---

## [1.0.12] - 2026-02-13

### Fixed

- **Resolver**: JSR TSX subpaths (e.g. `@dreamer/view/route-page`) were parsed
  as TypeScript instead of TSX because the protocol path had no file extension.
  `fetchJsrSourceViaMeta` now returns `resolvedPath` (e.g.
  `src/route-page.tsx`); onLoad uses it for `getLoaderFromPath` so JSX (e.g.
  `className`) is compiled correctly and the "Expected '>' but found
  'className'" error is resolved.

---

## [1.0.11] - 2026-02-13

### Fixed

- **Resolver**: When resolving relative imports from a JSR subpath (e.g.
  `@dreamer/view/store` importing `./signal.ts`), use package exports to resolve
  to the correct subpath (e.g. `.../signal`) instead of incorrectly resolving to
  `store/signal.ts`, which caused bundled code to get `(void 0)`. Added
  `resolveJsrRelativeFromMeta()` and use it in the relative-path onResolve
  fallback for `jsr:` importers.

### Added

- **Tests**: `resolver-view-subpath.test.ts` — tests for resolving store’s
  relative imports (signal, effect, scheduler, proxy, types) via JSR exports;
  VIEW_LIKE_EXPORTS aligned with view package exports.

---

## [1.0.10] - 2026-02-10

### Fixed

- **BuilderClient**: Always set `outdir` when `config.output` is set, so that
  with `splitting: false` the build still produces `outputContents` /
  `outputFiles`. This fixes dev serve returning HTML for `/main.js` when
  code-splitting is disabled (e.g. in @dreamer/view).

---

## [1.0.9] - 2026-02-12

### Added

- **BuilderClient**: JSX config for engine `"view"`. When `engine: "view"`,
  build now sets `jsx: "automatic"` and `jsxImportSource: "@dreamer/view"` so
  that @dreamer/view projects bundle correctly without "React is not defined" at
  runtime. Applied in both `build()` and `createContext()` paths.

---

## [1.0.8] - 2026-02-11

### Added

- **BuilderServer**: `compileSolidRouteForSSR()` for Solid route single-file SSR
  compile using esbuild-plugin-solid with `generate: "ssr"`. Exported from main
  entry and `/server` subpath for use by frameworks (e.g. @dreamer/dweb).
- **Tests**: `builder-server-solid-ssr.test.ts` — SSR compile fixture, output
  contains server runtime (escape/ssrElement), contentHash cache.

### Changed

- **Docs**: TEST_REPORT and README test statistics updated (Deno 570, Bun 509
  passed).

---

## [1.0.7] - 2026-02-11

### Added

- **BuilderClient**: Client build support for Solid.js. `engine` option now
  accepts `"solid"` alongside `"preact"` and `"react"`. When `engine: "solid"`,
  JSX uses `jsxImportSource: "solid-js"` and `solid-js` / `solid-js/` are
  treated as runtime externals.
- **Tests**: Add "Multi-engine (preact / react / solid)" cases in
  `builder-client.test.ts` for client builds with preact, react, and solid.

### Changed

- **Docs**: Restructure docs into `docs/en-US/` and `docs/zh-CN/` by locale;
  remove root CHANGELOG and Chinese docs; update all doc links; add Chinese test
  report at `docs/zh-CN/TEST_REPORT.md`.

---

## [1.0.6] - 2026-02-09

### Fixed

- **Resolver**: Add `fileUrlToPath` helper to normalize Windows `file://` URLs.
  When `file:///C:/Users/...` is parsed, remove the leading slash so
  `existsSync` works correctly (e.g. `C:/Users/...` instead of `/C:/Users/...`).
- **Resolver**: When `import.meta.resolve` returns a `file://` path that does
  not exist (e.g. Windows monorepo cache mismatch), add subprocess fallback for
  `npm:` packages to resolve in project directory and get the correct cache
  path.

---

## [1.0.5] - 2026-02-09

### Changed

- **Resolver**: Refactor npm subpath resolution. Instead of parsing package.json
  exports (Deno projects do not use package.json), use Deno's
  `import.meta.resolve` via subprocess to resolve subpaths like
  `preact/jsx-runtime`. Add `runtimeResolveCache` to avoid repeated subprocess
  calls for the same module.

### Added

- **Tests**: Add npm subpath resolution test in `resolver-advanced.test.ts`
  (lodash/map via Deno import.meta.resolve).

---

## [1.0.4] - 2026-02-09

### Fixed

- **Resolver**: Add npm subpath fallback resolution in `getLocalPathFromCache`.
  When `npm:preact@x.x.x/jsx-runtime` (or similar subpaths) cannot be resolved
  directly, derive package root from main package path and try common subpath
  file patterns (e.g. `jsx-runtime.mjs`, `jsx-runtime.js`,
  `jsx-runtime/index.mjs`). Fixes Preact hybrid hydration error
  `(void 0) is not a function` caused by empty stub modules when esbuild bundles
  `preact/jsx-runtime`.

---

## [1.0.3] - 2026-02-08

### Added

- **Resolver**: Debug logging for React/Preact main package and subpath
  resolution when `debug: true` is passed (projectDir, startDir, denoJson,
  import, importer) to aid build-time debugging (e.g. dweb CSR/SSR client
  builds).

---

## [1.0.2] - 2026-02-08

### Added

- **BuilderServer**: Add `builder-server-bun.test.ts` for Bun `buildWithBun`
  server build tests (2 tests, Bun only)

### Fixed

- **BuilderServer**: Use absolute path for entry when `buildWithBun` resolves to
  avoid wrong file being built (e.g. when `main.ts` exists in cwd)

### Changed

- **Docs**: Update TEST_REPORT.md with Deno/Bun test statistics (518 Deno, 503
  Bun)
- **Docs**: Update README and README-zh test badges and statistics tables

---

## [1.0.1] - 2026-02-08

### Fixed

- **Resolver**: Add fallback for `xxx.ts` subpath when `exports["./xxx.ts"]`
  does not exist in JSR package; try `exports["./xxx"]` instead. Fixes esbuild
  resolver failing to resolve `EnginePacketType` and `SocketIOPacketType` when
  bundling client code that imports `@dreamer/socket-io/client` (e.g. relative
  import `../types.ts` from client modules).
- **Tests**: Disable leak detection for "应该清理测试输出目录" in edge-cases
  test to avoid CI failure caused by async `readTextFile` completing during
  test.

---

## [1.0.0] - 2026-02-06

### Added

- **Stable release**: First stable version with stable API
- **Server compilation**:
  - Server code compilation and bundling (based on @dreamer/runtime-adapter)
  - TypeScript compilation, code minification, standalone bundling
  - Multi-platform compilation (Linux, macOS, Windows)
  - Memory mode (`write: false`) to return compiled code without writing to file
  - External dependencies (`external` config)
  - Native compilation (`useNativeCompile`) for deno compile / bun build
    --compile
- **Client bundling**:
  - High-performance bundling based on esbuild
  - Code splitting (route-level, component-level), Tree-shaking
  - Multiple output formats (ESM, CJS, IIFE)
  - Memory mode (`write: false`)
- **HTML generation**:
  - Auto-generate HTML entry files, auto-inject bundled JS/CSS
  - Custom HTML templates, preload strategies, multi-entry HTML (MPA)
- **CSS processing**:
  - CSS extraction and optimization, autoprefixer, cssnano
  - Auto-inject CSS into HTML
- **Build optimization**:
  - Build cache management, incremental compilation, Watch mode
  - Build output analysis, performance monitoring
- **Plugin system**:
  - Flexible plugin architecture
  - Server module auto-detection and exclusion
  - Conditional compilation support
- **Path resolution**:
  - Auto-resolve relative paths, npm packages, JSR packages
  - Path aliases (`@/`, `~/`), deno.json imports, tsconfig paths
- **AssetsProcessor**:
  - Copy public/ to output, image compression, format conversion (webp/avif)
  - Content hash, quality parameter, asset-manifest.json for SSR
- **Subpath exports**: `/builder`, `/client`, `/server`, `/bundle`,
  `/css-injector` for on-demand imports

### Compatibility

- Deno 2.5.0+
- Bun 1.3.0+
- esbuild 0.27.2+
