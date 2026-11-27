# 变更日志

@dreamer/esbuild 的所有重要变更均记录于此文件。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)， 版本遵循
[语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

## [1.5.5] - 2026-11-27

### 新增

- **`/builder` 与 `/client` 子路径补充类型导出**： `@dreamer/esbuild/builder`
  在原有 `BuilderConfig` 之外，再导出
  `BuildOptions`、`ClientConfig`、`ServerConfig`。 `@dreamer/esbuild/client`
  导出 `BuildPlugin`。这些类型不必再走主入口。

## [1.5.4] - 2026-11-17

### 优化

- **磁盘模块缓存指纹改为文件哈希**：只看项目根下 `deno.json` 与 `package.json`
  的文件哈希，两个文件都没变就一直沿用旧缓存；不再把 `deno.lock`
  计入指纹，也没有过期时间。

## [1.5.3] - 2026-11-17

### 优化

- **Deno / Bun 模块解析改为 O(1) 查找**：不再每次解析都排序并扫描整份 import
  map。改为给 import map 前缀建索引，缓存 `deno.json` / `package.json` /
  `tsconfig` 读取，并按包名查找 module-cache 回退项。

## [1.5.2] - 2026-11-15

### 优化

- **官方构建加速**：源文件扫描跟随本次入口所在端（后台不会把同仓
  `api`／`frontend`／`mobile` 一并纳入）；磁盘模块缓存命中时跳过 `deno info`；
  `moduleCache` 查找改为 O(1)；已经是同步的插件钩子不再包成 Promise。耗时报告
  拆成依赖解析、客户端打包、服务端构建。

### 修复

- **无扩展名的 Deno 远程缓存**：cache miss 后哈希文件改走
  `deno-protocol`，按内容 用 TypeScript 或 TSX 加载，避免把 `import type` 和
  JSX（如 `@dreamer/view/devtools/overlay`）当成 JavaScript 解析失败。

## [1.5.1] - 2026-11-10

### 修复

- **JSR 子路径按 lock 精确版本解析**：`deno.json` 写 `jsr:@pkg@^1.2.8`、
  lock／moduleCache 已是 1.2.9 时，`resolver-deno` 不再剥掉 `^` 按 1.2.8
  查找。子路径按「任意已缓存版本 + 相同路径」匹配；宽松回退有多处命中时
  取包内路径最短者，避免 `desktop/mod` 落到 `desktop/basic/icons/mod.ts`。
  相对导入的协议路径改用 cache 命中的精确版本。避免生产拆包压缩丢掉
  `Link`、`Stack` 等导出并导致 `ReferenceError`。

## [1.5.0] - 2026-11-09

### 新增

- **本地依赖子路径**：`resolver-deno`／`resolver-bun` 在
  `deno.json`／`package.json` 将包映射到本地目录或 `file:` 时，可解析
  `@scope/pkg/subpath`（exports）。
- **生产
  `legalComments: "none"`**：`BuilderClient`／`BuilderServer`／`buildBundle` 在
  minify／生产默认去掉 `/*! … */` 等 license 注释；可通过选项覆盖。

### 修复

- **Bun `platform: "neutral"`**：`bun build` 忽略 `--legal-comments`；minify
  默认 `none` 或显式非 `inline` 时改走 esbuild，避免 license 残留。
- **压测冒烟**：产物动态 import 使用 `pathToFileUrl`，修复 Windows Deno
  `Unsupported scheme "d"`。

## [1.4.2] - 2026-11-06

### 修复

- **stripDenoCacheMetadata**：文件以 `// denoCacheMetadata=…`
  开头时改为跳过首行，
  不再在标记后仍有正文时把整文件清空（仅元数据、无换行时仍为空）。

## [1.4.1] - 2026-11-06

### 修复

- **JSON loader**：`resolver-deno`／`resolver-bun` 的 `getLoaderFromPath` 对
  `.json` 返回 `json`， 使 `@dreamer/view/devtools/overlay` 等
  `import … with { type: "json" }` 可被客户端 bundle。
- 读取 Deno HTTP 缓存时剥除末尾 `// denoCacheMetadata=…`，避免 JSON loader 报
  comments。

## [1.4.0] - 2026-11-04

### 新增

- **真 `SplittingStrategy` 入口提升**：`byRoute`／`byComponent`／`bySize`／
  `custom` 现从入口走本地相对导入图，将匹配模块升为额外 esbuild
  `entryPoints`，从而真正拆 chunk（不只改 `chunkNames`）。新增
  `splitting-strategy.ts` 辅助函数，接入 `BuilderClient.build` 与 context。布尔
  `splitting: true` 保持兼容（不扫描额外入口）。
- **`SplittingStrategy` 路径别名 + include／exclude glob**：分割入口扫描可跟随
  可配置 `aliases`（如 `@/` → `./src/`，或从 deno.json `imports`／import map／
  tsconfig `paths` 拷贝的本地映射），并用 `include`／`exclude`（简易 `*`／`**`／
  `?` glob）提升／过滤模块。未设 `aliases` 时仍只走相对 `./`／`../`。单独配置
  `aliases` 不会触发扫描。

### 变更

- **包卫生（`sideEffects`）**：`package.json` 声明
  `"sideEffects": ["./src/i18n.ts", "./src/utils/logger.ts"]`，便于打包器对其余
  模块做 tree-shake。`css-injector` 无顶层副作用（不列入）。保留 `i18n`／
  `logger` 的顶层初始化。
- **Builder 冷路径动态 import**：`Builder` 不再静态导入 `BuildAnalyzer`、
  `CacheManager`、`HTMLGenerator`、`CSSOptimizer`、`AssetsProcessor`；首次使用时
  再 `import()`，构造 `Builder`（或只导入 client／server／bundle 子路径）更瘦。
  行为不变。

### 兼容性

- Deno 2.9+ / Bun 1.3+ / Node.js 22+
- Deno 595／Bun 519 测试通过（CI 九格：Deno／Bun／Node × Linux／macOS／Windows
  全绿）。

---

## [1.3.0] - 2026-07-23

### 新增

- **Node.js 22+ 兼容**：通过 `tsx` 进行 TypeScript 转译，包现可在 Node.js 22+
  上运行。`package.json` 声明 `engines.node >= 22`、`test:node` 脚本和
  `npm:@jsr/dreamer__*` 依赖。
- **9 作业 CI 矩阵**：Deno 2.9 / Bun 1.3 / Node.js 22 × Linux/macOS/Windows
  （原为 6 作业：仅 Deno + Bun）。
- **5 个测试文件 locale 锁定**：`builder-error-handling.test.ts`、
  `builder-internal-methods.test.ts`、`build-analyzer-internal.test.ts`、
  `build-analyzer.test.ts`、`builder-server-advanced.test.ts` 在模块级调用
  `setEsbuildLocale("zh-CN")`，确保 `$tr` 中文文案断言在任何 CI/开发机 locale
  下确定性通过。
- **`tsconfig.json`**：Bundler moduleResolution + `node` types，沿用
  `@dreamer/auth`/`@dreamer/session`/`@dreamer/plugin` 验证过的模式。

### 变更

- 依赖升级：`@dreamer/i18n` ^1.0.1 → ^1.1.2、`@dreamer/console` ^1.0.12 →
  ^1.1.0、`@dreamer/logger` ^1.0.3 → ^1.1.0、`@dreamer/runtime-adapter` ^1.0.18
  → ^1.2.2、`@dreamer/image` ^1.0.2 → ^1.1.0、`@dreamer/test` ^1.1.7 → ^1.2.3。
- `deno.json` 描述更新以提及 Node.js 22+；`minimumDependencyAge` 设为 `0`。
- `.gitignore` 新增忽略 `package-lock.json`。
- `publish.yml` 不变（tags 触发，`npx jsr publish`）。

### 修复

- **`browser-compile-socket-io.test.ts` 和 `resolver.test.ts`**：
  `if (IS_DENO) { ... } else { ... }` 模式导致 Bun 分支测试在 Node 上运行
  （`IS_DENO` 为 `false`），产生 `Could not resolve "@dreamer/socket-io/client"`
  错误。改为 `else if (IS_BUN)` 使 Node（既非 Deno 也非 Bun）跳过运行时专用
  解析器测试。两文件均补充 `IS_BUN` 导入。
- **Node 测试运行器并行竞争**：Node 原生测试运行器并行执行测试文件，但本包 47
  个测试文件共享 `tests/data/` 目录存放 fixture。并行执行导致文件创建/清理
  竞争（`Could not resolve` 因另一文件的 `beforeAll` 尚未创建文件）。通过在
  `test:node` 脚本中添加 `--test-concurrency=1` 修复，确保文件串行执行。
- **构建器（`builder.ts`）`validateBuildResult` 缺少 `await`**： `buildClient()`
  调用 async 的 `validateBuildResult()`（产物校验失败时 throw） 时未
  `await`，使校验变为 fire-and-forget。构建立即返回"成功"，而校验的 rejection
  漂浮到后续才爆发，误使一个无关的并发测试崩溃（Bun/Linux CI 上
  `应该清理客户端输出目录` 背锅）。补 `await` 使校验在构建同一异步链内完成，
  错误正确归因到构建调用方；同时将校验窗口缩小到"构建后立即"，消除与并发
  `tests/data/` 清理的竞争。

### 兼容性

- Deno 2.9+ / Bun 1.3+ / Node.js 22+
- Deno 576 / Bun 503 / Node.js 477 测试通过（Node 较少因为 `IS_DENO`/`IS_BUN`
  门控的解析器集成测试被跳过）。

---

## [1.2.0] - 2026-07-06

### 新增

- **Deno 解析器（`resolver-deno.ts`）**：**jsr: 运行时回退** —— 当 `jsr:`
  说明符未命中模块缓存（如仅通过动态 `import()` 触达）时，解析器现通过
  `deno info` 将其解析为本地文件路径，与既有 `npm:` 回退对称。此前 jsr:
  缓存未命中直接返回 `undefined`，导致 esbuild 报 `Could not resolve`。
- **Deno 解析器（`resolver-deno.ts`）**：**`buildModuleCache` 现覆盖动态
  `import()` 的传递依赖** —— 扫描项目 `src/` 下 `.ts/.tsx` 文件，构建聚合
  入口并执行单次 `deno info --json` 补全缓存。修复仅通过动态导入触达的模块
  （如路由级 `() => import("../views/...")`）缺失于缓存的问题。

### 修复

- **构建器（`builder.ts`）**：`watchRebuildTimer` 类型由
  `ReturnType<typeof setTimeout>` 改为 `number`，修复 Deno 2.9 下的 TS2322
  类型错误（Deno 的 `setTimeout` 返回 `number`，而非 Node 的 `Timeout`）。
- **测试（`builder-server-advanced.test.ts`）**：`useNativeCompile` 测试增加
  `timeout: 180_000`，以容纳 `deno compile` 首次运行下载 `denort` 二进制的时间。

---

## [1.1.9] - 2026-04-21

### 变更

- **npm / CSS 工具链（`deno.json` imports）**：**`postcss@^8.5.10`**，满足
  **cssnano** 对 **`postcss@^8.5.10`** 的 peer（避免与本包嵌套在
  **`@dreamer/test`** 下时出现 **`8.4.x`** 不匹配）。
- **`esbuild`**、**`autoprefixer`**、**`cssnano`** 使用 semver
  **`^`**，与当前栈（esbuild **0.27.x**、autoprefixer **10.5.x**、cssnano
  **7.1.x**）对齐。
- **`@dreamer/test`**：**`^1.1.7`**（测试运行器 / devDependency）。
- **`package.json`**：同步 npm 依赖版本为 **esbuild 0.27.7**、**autoprefixer
  10.5.0**、**cssnano 7.1.7**、**postcss 8.5.10**。

---

## [1.1.8] - 2026-04-20

### 修复

- **Bun 解析器（`resolver-bun.ts`）**：客户端构建将 **`nodePaths`** 置空时，此前
  无法解析非 scoped 裸 npm 说明符（如来自 **`bun-protocol`** 下
  **`@dreamer/render/client/react`** 的
  **`react-dom`**、**`react-dom/client`**、 **`scheduler`**）。现通过 Node
  **`createRequire`**，自候选 **`package.json`**
  锚点（**`resolveDir`**、真实导入方、**`cwd()`** 等向上）解析，并以
  **`isBuiltin`** 跳过 Node 内置模块；**`onResolve`** 的 **filter** 使用与 **Go
  正则** 兼容的写法（不使用 PCRE 前瞻）。

---

## [1.1.7] - 2026-04-20

### 修复

- **BuilderBundle / Bun / `platform: "node"`**：此前 Bun
  将非浏览器平台交给子进程 `bun build`；在 Linux
  CI（临时入口、cwd）等环境下易失败，而 `browser` 仍走 esbuild。**`node` 现与
  Deno 一致改为 esbuild + 解析插件**；`neutral`
  等非浏览器目标在适用场景下仍可使用 `bun build`。

---

## [1.1.6] - 2026-03-22

### 变更

- **Deno 磁盘模块缓存**（`deno-module-cache-disk`）：指纹改为对 `deno.json` 与
  `deno.lock` 联合哈希，配置或 import 映射变更即可失效缓存，无需 lock 必变。
- **Deno 磁盘模块缓存**：落盘先写临时文件再
  `rename`；可选目录锁并在写前再读合并， 减轻并行构建时覆盖丢失 `deno info`
  条目的概率。

### 新增

- 磁盘缓存指纹与 save/load
  合并行为的单元测试（`tests/deno-module-cache-disk.test.ts`）。

---

## [1.1.5] - 2026-03-21

### 新增

- **BuilderClient / ClientConfig**：可选 `serverSideRouteBundle`。为 true 时
  esbuild 使用 `platform: "node"`，Deno 解析器将 `jsr:`/`npm:` 标为 external，供
  dweb View SSR 路由单包等在服务端动态 `import`，避免误按浏览器包解析
  `node:*`、JSON 等导致打包失败。

---

## [1.1.4] - 2026-03-21

### 修复

- **解析器（Bun）**：将 `@jsr/scope__name` 重定向到友好键（如
  `@dreamer/view`）后，通过 `import.meta.resolve` 得到**绝对路径**并以
  `namespace: "file"` 返回。此前仅返回裸 specifier，esbuild
  报错：`Plugin "bun-resolver" returned a non-absolute path`。

---

## [1.1.3] - 2026-03-21

### 修复

- **解析器（Bun）**：对字面量 `@jsr/scope__name`（npm 上的 JSR
  规范名）的导入，若 `package.json` 中已有映射到同一 `npm:@jsr/...` 的依赖键（如
  `@dreamer/view`），则 重定向到该键，使 esbuild 能解析
  `node_modules/@dreamer/view`，避免仅安装友好键时出现
  `Could not resolve "@jsr/dreamer__view"`。
- **解析器（Bun）**：`findImportKeyForNpmBase` 在匹配 npm 包身份时同时扫描
  `devDependencies`。

---

## [1.1.2] - 2026-03-21

### 修复

- **解析器（Deno / JSR）**：子路径在 moduleCache
  中的正则匹配不再把短名当前缀（例如 `router` 不再命中
  `router-mount.ts`）。修复从 `jsr:@dreamer/view/router` 导入时出现 “No matching
  export”（实际加载错文件）的问题。

---

## [1.1.1] - 2026-03-20

### 移除

- **解析器 / 客户端**：移除 `ResolverOptions`、`ClientConfig` 及 `BuilderClient`
  传入 `denoResolverPlugin` 的可选 `transformTsx`。
- **deno.json**：删除未使用的 `esbuild-plugin-solid` import 映射（与
  `package.json` 对齐）。

### 修复

- **解析器（Deno）**：`./`、`../` 相对路径在**任意** esbuild `namespace` 下均按
  importer 目录解析，不再仅限 `file`，避免如 `import("../views/_layout.tsx")`
  在非 file 命名空间下被错误跳过。

---

## [1.1.0] - 2026-03-20

### 新增

- **解析器（Deno）**：`ResolverOptions` 新增可选
  `transformTsx?: (path: string, source: string) => string`。设置后，解析器
  onLoad 返回的 `.tsx` 内容会先经该函数转换再交给 esbuild（例如供 @dreamer/view
  的 compileSource 使用，使动态 import 的 layout/页面也走编译）。
- **ClientConfig**：新增可选
  `transformTsx?: (path: string, source: string) => string`。当
  `engine === "view"` 时，`BuilderClient` 会将其传给 `denoResolverPlugin`，使
  view 的 JSX 编译对所有经解析器加载的 `.tsx`（含代码分割的 _layout.tsx
  等）生效。

---

## [1.0.40] - 2026-02-25

### 修复

- **解析器（Deno）**：在 `buildModuleCache` 中为 `deno info` 与 `deno eval`
  子进程传入 `stdin: "null"`，避免在无 TTY 的 CI 环境（如 GitHub Actions
  macOS）下因等待 stdin 而阻塞，修复 view 在 Deno Mac CI 上 build 超时问题。

---

## [1.0.39] - 2026-02-24

### 变更

- **AssetsProcessor**：处理图片后构建路径映射时，额外登记「无 assetsDir 前缀」的
  短路径（如 `images/0.png` → 带 hash 路径），使源码中的 `/images/0.png`（如
  view 相册）等引用可被解析。
- **AssetsProcessor**：在 JS 文件路径替换中，除原 key 外再替换 `"/" + key` 为带
  hash 路径，使打包后 JS 中的 `"/images/0.png"` 被更新为
  `"/assets/images/0.xxx.avif"`， 生产环境可直接使用带 hash
  的图片地址，无需依赖运行时 asset-manifest.json。

---

## [1.0.38] - 2026-02-24

### 修复

- **解析器（Bun）**：修复 Bun 服务端构建在 dweb-cli 创建项目下的问题：
  `@dreamer/plugins/*`（如 tailwindcss、static）现正确标记为 external 并解析。
  当 package.json 配置为
  `"@dreamer/plugins": "npm:@jsr/dreamer__plugins@^1.0.6"` 时，Bun 会安装到
  `node_modules/@dreamer/plugins`；onLoad 在 `node_modules/@jsr/...` 之外增加 按
  `findImportKeyForNpmBase` 回退到该路径的查找，插件子路径可正确解析， 不再在
  `bun run build` / `bun run start` 后运行时出现 `(void 0)`。

### 变更

- **解析器（Bun）**：所有 debug 与警告文案改为使用 i18n（`$tr`），键位于
  `log.esbuild.resolverBun.*`，不再硬编码。`console.warn` 改为使用配置的 logger
  或默认 `utils/logger`（未传 `logger` 时）。
- **i18n**：推广至全部 `src/` 模块 — builder、bundle、assets、cache、
  conditionalCompile、resolverDeno 均使用 `$tr()`，并在 `en-US.json`、
  `zh-CN.json` 中维护对应文案。
- **日志**：`builder-server.ts` 中 Deno compile 的 external 警告改为使用
  `this.config.logger ?? logger`，不再直接使用 `console.warn`。

---

## [1.0.37] - 2026-02-23

### 修复

- **解析器（Bun）**：服务端构建下将裸的 `@scope/package`（无子路径）标为
  `external: true`，避免将如 `@dreamer/config` 打进 bundle，从而避免 esbuild
  解析其动态 import（如指向 `.md`/`LICENSE`）时报 “No loader configured for .md
  files”。
- **解析器（Bun）**：从 `tsconfig.json` 的 `paths` 解析路径别名时，当 pattern 以
  `/` 结尾（如 `"@/": ["./src/"]`）时，现能正确匹配 `"@/utils/helper.ts"`
  等路径（此前仅用 `path.startsWith(pattern + "/")`，无法匹配 `"@/"`）。

---

## [1.0.36] - 2026-02-23

### 新增

- **解析器（Bun）**：新增 `isServerBuild` 选项。为 `true` 且非 `browserMode`
  时，`npm:` 导入标记为 `external: true`，由运行时解析（与 Deno
  服务端构建行为一致）。
- **BuilderServer**：Bun 下使用 esbuild 构建时向 `bunResolverPlugin` 传入
  `isServerBuild: true`。

---

## [1.0.35] - 2026-02-23

### 修复

- **解析器（Bun）**：带子路径的协议路径（如 `npm:@jsr/pkg@v/client`）不再使用
  `import.meta.resolve`，强制走 `bun-protocol` 由 onLoad 按 `package.json`
  exports 解析，避免误用主入口导致体积过大。
- **解析器（Bun）**：模块 key 仅使用 `protocolPath`（不再带 importer 前缀），
  同一逻辑模块不再在多个 chunk 中重复，减小 bundle 体积。
- **解析器（Bun）**：bun-protocol 模块内的相对导入（如 `./client.js`、
  `../types.js`）现通过 `getProtocolPathResolveDir(importer)` 解析，修复使用
  `@dreamer/websocket/client` 等时的 "No matching export for Client" 与 "has no
  exports"。

### 新增

- **解析器（Bun）**：`getProtocolPathResolveDir()` 辅助函数，根据协议路径解析
  到包目录（node_modules + exports），用于 bun-protocol 内相对路径解析。
- **解析器（Bun）**：`hasProtocolSubpath()` 判断子路径协议；从
  `@dreamer/runtime-adapter` 引入 `resolve` 做路径规范化。

---

## [1.0.34] - 2026-02-23

### 修复

- **解析器（Bun）**：workspace 下子路径导入（如 `@dreamer/router/client`、
  `npm:@jsr/pkg@v/client`）现能正确解析。不再依赖插件上下文的
  `Bun.resolveSync`，改为从 importer 目录向上遍历，在每层
  `node_modules/@jsr/...` 中按包名查找，再根据 `package.json` exports 解析
  `./client` 等子路径。
- **解析器（Bun）**：当 `@scope/name` 或 `@jsr/scope__name` 查到裸版本（如
  `^1.0.2`）时，规范为 `npm:@jsr/scope__name@version`，以便 onLoad
  正确解析；通用处理任意 JSR scope（不再写死 dreamer）。
- **解析器（Bun）**：向上查找时在文件系统根目录停止（`parent === dir`），避免越出项目。

### 变更

- **解析器（Bun）**：移除 `preferBunCacheOverDeno`，不再优先使用 `.bun` 缓存。
- **解析器（Bun）**：无扩展名的导出路径解析改为使用统一的 `SCRIPT_EXTENSIONS` 与
  `resolveScriptPath()`，集中匹配 .ts/.tsx/.js/.jsx/.mts/.mjs。

### 新增

- **测试**：`resolver-bun-subpath.test.ts` — Bun 子路径解析集成测试（仅 `IS_BUN`
  时运行），验证 `@dreamer/router/client` 能正确打包且产物包含 `createRouter`。

---

## [1.0.33] - 2026-02-22

### 新增

- **服务端（Bun）**：当 `config.debug` 为 true 时，`buildWithBun` 输出 debug
  日志：服务端构建开始、入口文件、输出目录、工作目录、external
  列表、构建开始/完成（与 `buildWithEsbuild` 使用相同 i18n key），使
  `bun run build` 在开启 debug 时与 Deno 下日志风格一致。

---

## [1.0.32] - 2026-02-22

### 变更

- Chore: JSR 发布 1.0.32。

---

## [1.0.31] - 2026-02-20

### 修复

- **服务端（Bun）**：使用 Bun 构建服务端时，输出的 `server.js`
  现已自动在文件头部注入 `globalThis.__DWEB_PROD__ = true;`，使 @dreamer/dweb
  在运行编译产物时以生产模式运行（不启用 HMR、不请求 `hmr-browser.ts`）。与
  esbuild 构建路径行为一致，修复 Bun 构建后执行 `bun run start` 时出现「ENOENT:
  hmr-browser.ts」的问题。

---

## [1.0.30] - 2026-02-19

### 变更

- **i18n**：i18n 在模块加载时自动初始化。`initEsbuildI18n`
  不再对外导出；调用方及
  各入口（mod、builder、bundle、client、server、css-injector）无需再调用。翻译函数
  `$tr` 在首次使用时若尚未初始化会自动初始化。需设置构建消息语言时请使用
  `setEsbuildLocale`。
- **依赖**：`@dreamer/console` 升级至 ^1.0.12，`@dreamer/runtime-adapter` 升级至
  ^1.0.15，`@dreamer/image` 升级至 ^1.0.2，`@dreamer/test` 升级至 ^1.0.10。

---

## [1.0.29] - 2026-02-19

### 变更

- **i18n**：翻译方法由 `$t` 重命名为 `$tr`，避免与全局 `$t`
  冲突。请将现有代码中本包消息改为使用 `$tr`。

---

## [1.0.28] - 2026-02-18

### 变更

- **配置**：从 `BuilderConfig`、`ClientConfig`、`ServerConfig`
  中移除可选翻译函数 `t`，新增可选
  `lang?: "en-US" | "zh-CN"`，用于控制错误信息、日志与报告的语言（默认由环境变量自动检测）。
- **文档**：在 README 中补充 `lang` 说明与「国际化（i18n）」章节；删除
  `docs/en-US/README.md`（根目录 README 即英文版）；中文 README
  的英文链接改为指向根目录。

### 新增

- **i18n**：补全 builder、server、analyzer（报告 HTML）、html-generator 的
  locale 键，替换 build-analyzer HTML 与 builder-server
  调试日志中的硬编码文案；服务端错误信息支持 `{stderr}` / `{entry}` 占位符。

---

## [1.0.27] - 2026-02-17

### 变更

- **Resolver（Deno）**：无扩展名 JSR 说明符改为用单一正则在 cache key 上匹配
  `.ts`/`.tsx`/`.jsx`/`.js`/`.mts`/`.mjs`，不再使用四个独立 `get` 分支。子路径与
  `pathForProtocol` 的正则限定为仅脚本扩展名，避免匹配 `.json`、`.d.ts`。统一
  脚本扩展名模式 `(tsx?|jsx?|mts|mjs)` 于 cache 查找与路径处理。

### 修复

- **测试（客户端解析器）**：路径别名与代码分割用例不再依赖 `Button.tsx`
  （react/jsx-runtime），改用仅 `.ts` 的 fixture，使 Deno 测试环境下无需 module
  cache 中的 `npm:react` 即可通过。去掉 try/catch，构建失败时用例失败而非
  静默通过。

---

## [1.0.26] - 2026-02-16

### 修复

- **测试（客户端解析器）**：在「应该能够解析路径别名（通过
  deno.json）」与「应该能够处理代码分割和相对路径导入」中为测试项目 `deno.json`
  增加 `react` 与 `react/jsx-runtime`，使 JSX
  用例（`Button.tsx`）能解析且构建成功，消除
  `builder-client-resolver.test.ts`、`build-client-resolver.test.ts` 的
  post-test 中 "Could not resolve react/jsx-runtime" 报错。

---

## [1.0.25] - 2026-02-16

### 修复

- **Builder**：在 `validateBuildResult` 中，对每个产出文件路径先执行
  `resolve(file)` 再调用 `exists`/`stat`，使相对路径按当前工作目录解析，修复
  Windows CI 下 `result.outputFiles`
  为相对或规范化不一致路径时的「构建产物验证失败」。

---

## [1.0.24] - 2026-02-15

### 修复

- **Resolver（Deno）**：在 Windows CI 上为 `deno info` 使用相对入口路径与原生
  `cwd`，使 `@dreamer/socket-io/client` 等 JSR
  子路径能正确解析。`buildModuleCache` 现向 `deno info` 传入
  `relative(workDir, entryPoint)` 作为入口（入口在 workDir
  外时退回绝对路径），子进程的 `cwd` 直接使用 `workDir`（不做正斜杠规范化），
  以便在 Windows 上子进程获得正确工作目录。

---

## [1.0.23] - 2026-02-15

### 新增

- **Resolver（Deno）**：完整支持 `.jsx` 视图文件。无扩展名的 JSR
  说明符在解析时会额外尝试 `.jsx` 与 `.js`（此前仅有
  `.ts`/`.tsx`），并返回带正确扩展名的 cache key，使 `onLoad` 获得正确
  loader，JSX 得以正确编译。
- **Resolver（Deno）**：JSR 子路径回退的 `buildCandidates` 现包含 `.jsx`、`.js`
  及 index 变体（`index.js`、`index.jsx` 及带这些扩展名的 `src/`），以便 JSR
  包下的 JSX 视图模块能解析并使用正确 loader 编译。
- **测试**：在 `resolver-advanced.test.ts` 中新增编译测试「本地 .jsx
  入口应被正确编译为 JSX（loader jsx）」—— 构建一个导入 `.jsx`
  组件的入口，断言产物包含 JSX 编译后的 marker，并验证 `.jsx` 使用 `jsx`
  loader（若被误当 TypeScript 解析会报 “Expected '>' but found”）。TSX
  编译测试已存在；`.tsx` 与 `.jsx` 现均有显式编译测试覆盖。

### 变更

- **Resolver（Deno）**：`getLoaderFromPath()` 对 `.jsx` 文件改为返回 loader
  `"jsx"`（JavaScript + JSX），仅对 `.tsx` 返回 `"tsx"`（TypeScript +
  JSX）。此前两者均用 `"tsx"`，可能错误处理纯 JSX；`.jsx` 视图文件现按预期使用
  esbuild 的 `jsx` loader 编译。
- **文档**：TEST_REPORT（中/英）与 README 测试章节已更新：Deno 用例数 568 →
  569、测试日期 2026-02-15、执行时间约 34s、resolver-advanced 用例数 16 →
  17，并补充 TSX/JSX 编译覆盖说明。

---

## [1.0.22] - 2026-02-13

### 修复

- **Resolver**：统一规范 `npm:/`、`jsr:/` 说明符（去掉协议后的前导斜杠），使
  `npm:/react-dom@19.2.4/client` 正确解析为 `npm:react-dom@19.2.4/client`。在
  getPackageImport、jsr/npm onResolve 与 onLoad 中应用。
- **Resolver**：对无扩展名的 JSR 相对路径先尝试 cache 中带 `.ts`/`.tsx` 的 key
  （如 `jsr:.../src/types` → `jsr:.../src/types.ts`），修复打包
  @dreamer/socket-io 客户端时的 “No matching export ... EnginePacketType” 报错。

### 变更

- **Resolver**：在 getPackageImport 中从右往左解析裸子路径（如
  `@dreamer/render/client/react` → base `@dreamer/render`、subpath
  `client/react`），使多级子路径正确命中项目 imports。
- **Resolver**：解析 `@scope/name` 与 `@scope/name/subpath` 时优先使用
  projectDir，确保始终使用项目的 deno.json。
- **Resolver**：JSR 子路径回退仅使用通用路径候选（不再写死 adapters）；npm/JSR
  子路径仅用缓存 + 路径拼接（不起子进程）。

---

## [1.0.21] - 2026-02-13

### 变更

- **Resolver**：所有 JSR/npm 依赖均以项目 `deno.json` 的 imports 为准（不再仅限
  `@dreamer/view`）。解析顶层 `jsr:` 或 `npm:`
  说明符时，若项目声明了同名包，则使用项目中的版本进行缓存查找，使项目依赖版本优先于传递依赖版本（例如
  render 锁定 view@1.0.2 而项目使用 view@1.0.5 时，以 1.0.5 为准）。

---

## [1.0.20] - 2026-02-14

### 变更

- **Resolver**：重写 Deno
  解析器（`resolver-deno.ts`）：客户端运行时（preact/react/@dreamer/view）强制打包，避免
  CDN external 导致水合时 `_H` 未定义；支持 npm 子路径相对路径解析（如
  `preact/jsx-runtime`）；deno-protocol 支持 `npm:` 与相对路径
  filter；裸说明符与裸子路径解析与项目配置一致。
- **BuilderClient**：移除临时调试日志（`[builder-client]` 与
  `[builder-client createContext]`）。

---

## [1.0.19] - 2026-02-14

### 变更

- **测试**：解析器高级测试改为在 `tests/data/resolver-advanced` 下生成文件（通过
  beforeAll + getTestOutputDir），测试结束后自动清理，不再在包根目录产生文件。
- **文档**：TEST_REPORT 与 README 测试报告章节已更新（Deno 568、Bun
  509；解析器高级 16 个、BuilderBundle 29
  个；补充解析器输出路径与自动清理说明）。

---

## [1.0.18] - 2026-02-13

### 修复

- **Resolver**：仅当 `@` 前为 `/` 时视为版本分隔符（如 `@scope/name@version`），
  避免 `jsr:@dreamer/runtime` 被解析成 version=dreamer、subpath=runtime，修复
  @dreamer/types、@dreamer/signal 等包的 fetch 与缓存查找。
- **Resolver**：本地路径无扩展名（Deno 缓存 hash）时用 cache key 决定 loader，
  使 .tsx 得到 loader tsx，修复 "Expected '>' but found 'className'"。
- **Resolver**：无版本 jsr 按 import 路径匹配缓存，主入口仅匹配「版本后无路径」
  的 key，不再假定 mod.ts。

### 变更

- **Resolver**：无版本 specifier（如
  `jsr:@dreamer/signal`）按包前缀匹配预构建缓存， 命中则不再走 fetch。

---

## [1.0.17] - 2026-02-13

### 变更

- **Resolver**：在 `getLocalPathFromCache` 中优先使用预构建模块缓存：对 `jsr:`
  specifier 先按与 `buildModuleCache` 相同的 key 格式
  （`jsr:scope@version/src/path.ext`）查找，命中则 onLoad 直接读缓存，不再走
  import.meta.resolve、子进程和 fetch，提升已有缓存时的编译效率。

### 修复

- **Resolver**：pathVariants 增加 `.tsx`、模糊匹配时统一去掉 `.tsx`，使
  route-page.tsx 等 JSR 子路径能从缓存命中。

---

## [1.0.16] - 2026-02-13

### 修复

- **Resolver**：当从 deno-protocol 的 importer 解析相对导入时（如
  `dom/element.ts` 引用 `./shared`），若 importer 的 resolveDir
  尚未进入缓存，插件现通过 `getLocalPathFromCache(protocolPath)` 查找 importer
  的本地路径，并基于该目录解析相对路径，使 JSR 包（如 @dreamer/view）可在不于
  deno.json 中导出这些子路径的情况下使用内部相对导入（如 `./dom/shared`）。

---

## [1.0.15] - 2026-02-13

### 修复

- **Resolver**：当 JSR 的 importer 带子路径（如
  `jsr:@dreamer/view@1.0.0-beta.27/router`）时，相对导入的 base
  改为包根而非子路径，使 `./meta` 解析为 `.../meta`（对应 JSR 的
  `"./meta"`）而非 `.../router/meta`，修复
  router/meta、router/route-page、context/signal 等 fetchJsrSourceViaMeta 返回
  null 的问题。

---

## [1.0.14] - 2026-02-13

### 修复

- **Resolver**：拼 JSR 相对导入的协议路径时（如从 `jsr:@dreamer/view/router` 的
  `./meta.ts`），子路径改为无扩展名（如 `.../meta`）以匹配 JSR exports（如
  `"./meta"`），并统一去掉路径中的版本前缀 `^`/`~`，使 `jsr:...@^1.0.0/...` 与
  `jsr:...@1.0.0/...` 解析为同一模块 key，修复 importer 带 ^ 时 meta
  等子路径未被打包或变成 `(void 0)` 的问题。

---

## [1.0.13] - 2026-02-13

### 修复

- **Resolver**：从 JSR 子路径解析相对导入时（如 `jsr:@dreamer/view/router` 引用
  `./meta.ts`），插件上下文的 `import.meta.resolve`
  无法得到项目缓存路径。相对路径 onResolve 现通过项目 `deno.json`
  起子进程将引用方解析为项目缓存中的 `file://`，再在磁盘上解析 相对路径，使 view
  项目使用本地缓存而非 fetch。

### 移除

- **Resolver**：移除 `resolveJsrRelativeFromMeta()` 及其基于 fetch 的
  fallback（通过 HTTP 拉取 JSR meta.json）；解析现仅依赖子进程 + 项目缓存。
- **测试**：移除 `resolver-view-subpath.test.ts`（仅覆盖已移除的 API）。

---

## [1.0.12] - 2026-02-13

### 修复

- **Resolver**：JSR 的 TSX 子路径（如
  `@dreamer/view/route-page`）因协议路径无扩展名 被按 TypeScript 解析而非
  TSX。`fetchJsrSourceViaMeta` 现返回 `resolvedPath` （如
  `src/route-page.tsx`），onLoad 用其调用 `getLoaderFromPath`，使 JSX （如
  `className`）被正确编译，解决 "Expected '>' but found 'className'" 报错。

---

## [1.0.11] - 2026-02-13

### 修复

- **Resolver**：从 JSR 子路径解析相对导入时（如 `@dreamer/view/store` 引用
  `./signal.ts`），按包 exports 解析为正确子路径（如 `.../signal`），避免错误
  解析为 `store/signal.ts` 导致打包得到 `(void 0)`。新增
  `resolveJsrRelativeFromMeta()`，并在相对路径 onResolve 的 fallback 中对 `jsr:`
  引用方调用。

### 新增

- **测试**：`resolver-view-subpath.test.ts` — 覆盖 store 相对导入（signal、
  effect、scheduler、proxy、types）经 JSR exports 解析；VIEW_LIKE_EXPORTS 与
  view 包 exports 对齐。

---

## [1.0.10] - 2026-02-10

### 修复

- **BuilderClient**：当 `config.output` 存在时始终设置 `outdir`，使在
  `splitting: false` 时构建仍能产出 `outputContents` / `outputFiles`，修复
  关闭代码分割时 dev 服务访问 `/main.js` 返回 HTML 的问题（如 @dreamer/view）。

---

## [1.0.9] - 2026-02-12

### 新增

- **BuilderClient**：为引擎 `"view"` 配置 JSX。当 `engine: "view"` 时，构建使用
  `jsx: "automatic"` 与 `jsxImportSource: "@dreamer/view"`，@dreamer/view
  项目打包后不再出现运行时报错 "React is not defined"。已在 `build()` 与
  `createContext()` 两处生效。

---

## [1.0.8] - 2026-02-11

### 新增

- **BuilderServer**：新增 `compileSolidRouteForSSR()`，用于 Solid 路由单文件 SSR
  编译（基于 esbuild-plugin-solid，`generate: "ssr"`）。从主入口及 `/server`
  子路径导出，供框架（如 @dreamer/dweb）使用。
- **测试**：新增 `builder-server-solid-ssr.test.ts`，覆盖 SSR 编译
  fixture、产物含服务端运行时（escape/ssrElement）、contentHash 缓存。

### 变更

- **文档**：更新 TEST_REPORT 与 README 测试统计（Deno 570、Bun 509 通过）。

---

## [1.0.7] - 2026-02-11

### 新增

- **BuilderClient**：客户端构建支持 Solid.js。`engine` 可选值增加 `"solid"`，与
  `preact`、`react` 并列；配置 `engine: "solid"` 时使用
  `jsxImportSource: "solid-js"`，并将 `solid-js` / `solid-js/` 作为 runtime
  external 处理。
- **测试**：在 `builder-client.test.ts` 中新增「多引擎 (preact / react /
  solid)」用例，覆盖 preact、react、solid 三种引擎的客户端构建。

### 变更

- **文档**：按语言拆分文档目录为 `docs/en-US/` 与 `docs/zh-CN/`，移除根目录
  `CHANGELOG.md`、`README-zh.md`、`CHANGELOG-zh.md`，统一文档链接（英文 →
  docs/en-US，中文 → docs/zh-CN），新增中文测试报告
  `docs/zh-CN/TEST_REPORT.md`。

---

## [1.0.6] - 2026-02-09

### 修复

- **Resolver**：新增 `fileUrlToPath` 辅助函数，规范化 Windows `file://`
  URL。解析 `file:///C:/Users/...` 时去掉开头的 `/`，使 `existsSync`
  能正确工作（如 `C:/Users/...` 而非 `/C:/Users/...`）。
- **Resolver**：当 `import.meta.resolve` 返回的 `file://` 路径不存在时（如
  Windows monorepo 缓存路径不一致），为 `npm:`
  包增加子进程回退，在项目目录下解析以获取正确的缓存路径。

---

## [1.0.5] - 2026-02-09

### 变更

- **Resolver**：重构 npm 子路径解析逻辑。不再解析 package.json exports（Deno
  工程不使用 package.json），改为通过子进程调用 Deno 的 `import.meta.resolve`
  解析子路径（如 `preact/jsx-runtime`）。新增 `runtimeResolveCache`
  避免同模块重复调用子进程。

### 新增

- **测试**：在 `resolver-advanced.test.ts` 中新增 npm 子路径解析测试（lodash/map
  通过 Deno import.meta.resolve 解析）。

---

## [1.0.4] - 2026-02-09

### 修复

- **Resolver**：在 `getLocalPathFromCache` 中增加 npm 子路径回退解析。当
  `npm:preact@x.x.x/jsx-runtime`（或类似子路径）无法直接解析时，从主包路径推导包根，并尝试常见子路径文件（如
  `jsx-runtime.mjs`、`jsx-runtime.js`、`jsx-runtime/index.mjs`）。修复 Preact
  混合应用 hydration 报错 `(void 0) is not a function`（因 esbuild 打包
  `preact/jsx-runtime` 时得到空 stub 模块导致）。

---

## [1.0.3] - 2026-02-08

### 新增

- **Resolver**：在传入 `debug: true` 时，为 React/Preact
  主包及子路径解析输出调试日志（projectDir、startDir、denoJson、import、importer），便于构建时排查问题（如
  dweb CSR/SSR 客户端构建）。

---

## [1.0.2] - 2026-02-08

### 新增

- **BuilderServer**：新增 `builder-server-bun.test.ts`，用于 Bun `buildWithBun`
  服务端构建测试（2 个用例，仅 Bun）

### 修复

- **BuilderServer**：`buildWithBun`
  解析入口时使用绝对路径，避免构建到错误文件（如 cwd 中存在 `main.ts` 时）

### 变更

- **文档**：更新 TEST_REPORT.md，补充 Deno/Bun 测试统计（Deno 518、Bun 503）
- **文档**：更新 README 与 README-zh 的测试徽章和统计表格

---

## [1.0.1] - 2026-02-08

### 修复

- **Resolver**：当 JSR 包中 `exports["./xxx.ts"]` 不存在时，回退尝试
  `exports["./xxx"]`。修复打包导入 `@dreamer/socket-io/client`
  的客户端代码时，无法解析 `EnginePacketType`、`SocketIOPacketType`
  的问题（client 模块内相对导入 `../types.ts` 导致）。
- **测试**：为 edge-cases 中「应该清理测试输出目录」测试禁用 leak 检测，避免 CI
  因异步 `readTextFile` 在测试期间完成而失败。

---

## [1.0.0] - 2026-02-06

### 新增

- **稳定版发布**：首个稳定版本，API 稳定
- **服务端编译**：基于 @dreamer/runtime-adapter 的服务端代码编译与打包
- **客户端打包**：基于 esbuild 的高性能打包
- **HTML 生成**：自动生成 HTML 入口、注入 JS/CSS
- **CSS 处理**：提取、优化、autoprefixer、cssnano
- **构建优化**：缓存、增量编译、Watch 模式
- **插件系统**：灵活插件架构
- **路径解析**：相对路径、npm 包、JSR 包自动解析
- **AssetsProcessor**：资源复制、图片压缩、格式转换
- **子路径导出**：`/builder`、`/client`、`/server`、`/bundle`、`/css-injector`
  按需导入
