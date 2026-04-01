# Claude Code Haha 学习计划

这个项目适合按“先跑起来，再抓主链路，再拆子系统”的顺序学。不要一上来读 `src/` 全部文件，那会直接淹没。

## 总路线

第一阶段先把程序跑通，确认你知道“它是什么”。第二阶段只看启动链路，搞清楚“用户输入怎么进来”。第三阶段看 REPL、状态和任务，理解“界面为什么会这样变化”。第四阶段看工具、命令、MCP、Agent 这些扩展能力。最后再回头看权限、安全和性能优化。

## 第 1 步：先跑通

先读 `README.md`，然后重点看 `package.json` 和 `bin/claude-haha`。

你要先建立 3 个概念：

- 这是一个 `Bun + TypeScript + Ink` 的终端 AI 客户端
- `bin/claude-haha` 是启动入口脚本
- 有两种模式：完整 TUI 和 recovery CLI

建议先自己执行这几类动作去感受行为差异：

1. `./bin/claude-haha --help`
2. `./bin/claude-haha -p "hello"`
3. `CLAUDE_CODE_FORCE_RECOVERY_CLI=1 ./bin/claude-haha`

这一阶段目标不是懂源码，而是知道“这个程序从用户视角到底在做什么”。

## 第 2 步：只看启动主链路

按这个顺序读：

1. `bin/claude-haha`
2. `preload.ts`
3. `src/entrypoints/cli.tsx`
4. `src/main.tsx`
5. `src/replLauncher.tsx`
6. `src/components/App.tsx`

你现在只回答 4 个问题：

- 启动脚本最终执行了哪个 TSX 文件
- `preload.ts` 往全局塞了什么运行时常量
- `main.tsx` 负责做哪些初始化
- 真正挂载 UI 的地方在哪里

这里有个现实细节要注意：README 里写的结构和当前仓库不完全一致，但 `src/entrypoints/cli.tsx` 不是可以跳过的文件。它是真实启动链路里的 bootstrap / 分流入口，会先处理 fast path、特殊模式和参数分发，再进入 `src/main.tsx`。学习时不要只盯着 `main.tsx`，而是把 `entrypoints/cli.tsx -> main.tsx` 当成一条完整主线去看。

## 第 3 步：理解“界面为什么会动”

按这个顺序读：

1. `src/screens/REPL.tsx`
2. `src/state/AppStateStore.ts`
3. `src/state/onChangeAppState.ts`
4. `src/state/store.ts`

你要重点抓：

- `AppState` 里到底存了哪些核心状态
- REPL 组件维护了哪些输入、消息、任务、权限状态
- 状态变化后哪些副作用会触发
- 为什么配置、权限模式、模型切换会影响界面和行为

读这部分时，不要逐行硬啃 `src/screens/REPL.tsx`。这个文件很大，只需要先按“imports 分组 + hooks + 提交逻辑 + 渲染区域”去粗读。

## 第 4 步：理解“用户一句话是怎么跑成一次请求的”

主线文件：

1. `src/query.ts`
2. `src/QueryEngine.ts`
3. `src/services/tools/toolExecution.ts`
4. `src/services/tools/toolHooks.ts`

这一层要搞懂：

- prompt 是怎么变成模型请求的
- 模型返回的 tool use 是怎么被分发执行的
- 工具执行结果怎么再喂回模型
- hook、权限、日志、统计是插在链路哪个位置的

如果把这层看明白，这个项目最核心的“请求生命周期”就通了。

## 第 5 步：再看“能力是怎么挂进去的”

先看命令系统，再看工具系统。

命令系统先读：

1. `src/commands.ts`
2. `src/commands/help/help.tsx`
3. 任意挑 2 到 3 个小命令读实现，比如：
   - `src/commands/model/model.tsx`
   - `src/commands/theme/theme.tsx`
   - `src/commands/permissions/permissions.tsx`

工具系统先读：

1. `src/tools.ts`
2. `src/Tool.ts`
3. 先选 3 个代表性工具：
   - `src/tools/BashTool/BashTool.tsx`
   - `src/tools/FileEditTool/FileEditTool.ts`
   - `src/tools/AgentTool/AgentTool.tsx`

你会看到这个项目的扩展方式很统一：先定义协议，再注册，再交给 query/tool execution 链路调度。

## 第 6 步：最后看复杂特性

这几个系统可以最后学，不然前面会断线：

- 多任务/后台任务：`src/tasks/LocalMainSessionTask.ts`
- MCP：`src/services/mcp`
- Skills：`src/skills`
- 权限与安全：`src/utils/permissions`
- 自定义 Ink 终端渲染：`src/ink`

这部分更像“专题研究”，不适合一开始主攻。

## 建议按 7 天节奏学

1. 第 1 天：跑项目，读 `README.md`、`package.json`、启动脚本
2. 第 2 天：读 `src/entrypoints/cli.tsx`、`src/main.tsx`、`src/replLauncher.tsx`
3. 第 3 天：读 `src/components/App.tsx`、`REPL.tsx`、`AppStateStore.ts`
4. 第 4 天：读 `query.ts`、`QueryEngine.ts`
5. 第 5 天：读 `tools.ts` + 3 个核心工具
6. 第 6 天：读 `commands.ts` + 3 个命令
7. 第 7 天：选一个专题，MCP 或 Agent 或权限系统深入

## 学习时的硬规则

不要试图“看完再动手”。每读完一层，就做一个小实验，比如：

- 改一个 help 文案
- 新增一个简单命令
- 给某个工具加一行日志
- 在状态变更点打印一次关键字段

这样会比纯阅读快很多。

## 当前进度

日期：2026-04-01

### 已完成

- 已确认项目定位：这是一个 `Bun + TypeScript + Ink` 的终端 AI 客户端，支持完整 CLI / TUI 和 recovery CLI。
- 已修正 Windows 下启动方式：`bin/claude-haha` 是 `bash` 包装器，Windows 下不适合直接执行。
- 已验证可用的 Windows 启动命令：
  - `bun --preload .\\preload.ts --env-file=.env .\\src\\entrypoints\\cli.tsx --help`
  - `bun --preload .\\preload.ts --env-file=.env .\\src\\entrypoints\\cli.tsx -p "hello"`
  - `bun --preload .\\preload.ts --env-file=.env .\\src\\localRecoveryCli.ts`
- 已观察到认证相关行为：
  - 完整 CLI 在未登录时会提示 `Not logged in · Please run /login`
  - recovery CLI 在未配置密钥时会提示 `set ANTHROPIC_API_KEY or ANTHROPIC_AUTH_TOKEN`
- 已读启动主链路前半段：
  - `bin/claude-haha`
  - `preload.ts`
  - `src/entrypoints/cli.tsx`
  - `src/main.tsx`（只建立主线理解，未深入全部细节）

### 当前理解

- `bin/claude-haha` 负责启动分流：普通模式走 `src/entrypoints/cli.tsx`，recovery 模式走 `src/localRecoveryCli.ts`。
- `preload.ts` 负责给全局注入 `MACRO` 常量，并补齐本地运行时需要的环境信息。
- `src/entrypoints/cli.tsx` 是真正不能跳过的 bootstrap 入口：先处理 fast path 和特殊模式，再决定是否进入 `src/main.tsx`。
- `src/main.tsx` 是完整 CLI 的总装配入口：负责初始化、构建命令、装配工具和命令系统，并在合适分支调用 `launchRepl(...)`。

### 下一步

- 继续读 `src/replLauncher.tsx`
- 然后进入：
  - `src/components/App.tsx`
  - `src/screens/REPL.tsx`
  - `src/state/AppStateStore.ts`

### 当前卡点

- 还没有配置可用的 API 认证，所以目前只能完成启动链路学习，不能真正发起模型请求。
