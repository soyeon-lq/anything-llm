# 01 · Server 入口与 API 路由全景

> 本文覆盖 `server/index.js`、`server/middleware/`、`server/endpoints/` 全部子目录、`server/package.json`。其他目录（`utils/`、`models/`、`prisma/`、`jobs/`）见同目录其他文档。

---

## 1. 模块总览

**整体职责**：AnythingLLM 的 server 端是一个 Express 4 单体应用，端口默认 3001，承担三类工作：

1. **HTTP / WebSocket 接口层**：给前端 React 应用、嵌入式聊天 widget、浏览器扩展、移动 App、Telegram Bot、第三方开发者（API Key 模式）和 OpenAI 兼容客户端提供统一接口。
2. **业务编排层**：处理工作区（Workspace）/对话线程（Thread）/文档/Agent/记忆 等领域逻辑，并把"重活"（向量化、文档解析）转发到 collector 微服务（默认 8888 端口）。
3. **后台任务驱动**：启动 LiveSync 文档同步队列、定时任务（ScheduledJob）、Telegram Bot 等长跑服务。

**启动链路**（从 `node index.js` 开始）：

```
dotenv 加载 .env  →  patch SDK 超时  →  创建 express() + apiRouter
  →  注册 cors / bodyParser / httpLogger（dev 可选）
  →  if HTTPS: bootSSL（启动 https.Server）else 加载 express-ws（WebSocket）
  →  app.use("/api", apiRouter)
  →  顺序调用 30+ 个 `xxxEndpoints(apiRouter)` 完成所有路由挂载
  →  production: 静态资源 + IndexPage SPA fallback
  →  bootHTTP（http.listen 3001）→ 接收请求
```

**与其他模块的边界**：
- 真正的 LLM/Embedder/VectorDB 调用都委托给 `utils/AiProviders/*`、`utils/EmbeddingEngines/*`、`utils/vectorDbProviders/*`（见文档 02）。
- 文档解析（PDF/Word/网页等）通过 `utils/collectorApi` HTTP 转发给 `collector/` 子服务（见文档 08）。
- 持久化全部走 `models/*` + Prisma client（见文档 05）。
- 本层 endpoints 只做 **参数校验 → 调 model/util → 返回响应**，不做底层 IO。

---

## 2. 启动入口 `server/index.js` 逐行剖析

`server/index.js` 全文 180 行，按以下顺序执行：

### 2.1 启动副作用（1-7 行）
- **第 1-3 行**：根据 `NODE_ENV` 决定 dotenv 加载 `.env.development` 还是 `.env`。
- **第 5 行** `require("./utils/logger")()`：用 winston 接管 `console.log/info/warn/error`，统一格式化（详见文档 04）。
- **第 6 行** `require("./utils/boot/patchSdkTimeouts")()`：给 OpenAI / Anthropic / 其他 SDK 全局打补丁，避免默认 10 分钟挂死。

### 2.2 Express 初始化（7-72 行）
- **第 49-51 行**：`app = express()`、`apiRouter = express.Router()`，文件上传上限设为 **3GB**（`FILE_LIMIT`）。
- **第 54-63 行**：开发模式 + `ENABLE_HTTP_LOGGER=true` 时，挂载自定义 `httpLogger`（见 第 3 节）。
- **第 64-72 行**：注册 `cors({ origin: true })`（允许所有来源，靠 API Key 鉴权）、`bodyParser.text/json/urlencoded`，三者都用 3GB 上限以兼容大文件上传。

### 2.3 HTTPS / WebSocket 分支（74-78 行）
- 若 `ENABLE_HTTPS=true`：`bootSSL(app, 3001)` 立即起 https.Server（此分支下 express-ws 也由 bootSSL 内部加载）。
- 否则：`require("@mintplex-labs/express-ws").default(app)` 给 `app` 注入 `.ws()` 方法，使 `agentWebsocket.js` 能挂 `app.ws("/agent-invocation/:uuid", ...)`。

### 2.4 路由批量挂载（80-111 行）
- **第 80 行** `app.use("/api", apiRouter)`：所有业务路由全部挂在 `/api` 前缀下。
- **第 81-111 行**：按固定顺序调用 30 个 `xxxEndpoints(apiRouter)` 函数（system、workspace、chat、admin、modelRouter、invite、embedManagement、util、document、agentWebsocket、agentSkillWhitelist、agentFileServer、experimental、developer（即 `/v1/*` API）、communityHub、agentFlow、mcpServers、mobile、webPush、telegram、scheduledJob、outlookAgent、googleAgentSkill、memory、embedded、browserExtension）。每个函数内部用 `app.get/post/...` 注册自己的路由。
- **第 96 行** `developerEndpoints(app, apiRouter)`：注意它同时接收 `app` 和 `apiRouter`——`app` 用来挂载 Swagger UI，`apiRouter` 用来挂载 `/v1/*` 开发者 API。

### 2.5 生产环境静态资源（113-141 行）
- 加载 `MetaGenerator`，把 `server/public/` 暴露为静态目录，注入 `X-Frame-Options: DENY` 安全头。
- `/robots.txt` 返回禁止抓取；`/manifest.json` 走 PWA manifest 生成；其余 `/*` fallback 到 `IndexPage.generate(res)`（生成带 OG meta 的 index.html，供 React SPA 接管路由）。

### 2.6 开发环境调试通道（142-171 行）
- `apiRouter.post("/v/:command")`：直接把 `command` 反射调用到当前 `VectorDb` 类的同名方法，比如 `POST /api/v/similarityResponse` 可绕开业务层直接试向量库。仅开发环境有效。

### 2.7 兜底 404 与启动（173-179 行）
- `app.all("*", ...)` 返回 404。
- 若不是 HTTPS 模式，最后一行 `bootHTTP(app, 3001)` 调用 `app.listen(3001)`。**注意**：HTTPS 模式下 bootSSL 已在第 75 行启动，所以这里不重复 listen。

### 2.8 关键全局副作用速查
| 副作用 | 触发位置 | 影响 |
|---|---|---|
| Telemetry 启动 | `models/telemetry.js` 在第一次 `Telemetry.sendTelemetry` 时初始化 PostHog client | 收集匿名使用统计，可用 `DISABLE_TELEMETRY=true` 关闭 |
| Bree 后台 worker | 由 `utils/BackgroundWorkers` 单例懒加载，`scheduledJobs.js` 模块顶层 `new BackgroundService()` 触发 | 启动 cron 调度器，跑 ScheduledJob |
| DocumentSyncQueue worker | `experimental/liveSync.js` 的 `toggle-live-sync` 接口启用时调用 `DocumentSyncQueue.bootWorkers()` | 后台周期重抓 URL 类文档 |
| TelegramBotService | `telegram.js` 的 `/telegram/connect` 调用时启动 | 与 Telegram 服务器保持长连接 |

---

## 3. 中间件清单 `server/middleware/`

目录下只有一个文件，但 Express 体系里大量"实际的中间件"分布在 `server/utils/middleware/`（见文档 04，本节不展开）。

#### `middleware/httpLogger.js`
- **职责**：彩色打印每一个 HTTP 请求的状态码 + 方法 + 路径，便于本地排查。
- **是否默认启用**：默认 **不启用**，仅当 `NODE_ENV=development` **且** `ENABLE_HTTP_LOGGER=true` 时才挂载（`index.js:54-63`）。
- **实现机制**：劫持 `res.end`，在原始 `end` 调用前 `console.log` 一行，比 morgan 更轻量。
  - 4xx/5xx 状态码用红色（`\x1b[31m`），2xx/3xx 用绿色（`\x1b[32m`）。
  - 可选时间戳：`ENABLE_HTTP_LOGGER_TIMESTAMPS=true`。
- **示例输出**：`[HTTP] 200 GET -> /api/workspaces @ 10:42:17 AM`。

---

## 4. Endpoints 路由清单

### 4.1 `endpoints/` 根目录（核心业务接口，挂在 `/api` 下）

#### `endpoints/system.js`（1546 行，**最大文件**）
- **职责**：系统级配置 + 单/多用户认证 + 系统设置（LLM/Embedder/VectorDB 切换）+ 全局资源（logo、pfp、slash 命令预设、提示词变量、API key、事件日志、聊天导出）。
- **挂载前缀**：无统一前缀，路径分两类：`/ping`、`/onboarding`、`/setup-complete`、`/request-token`、`/migrate` 等根级路径，以及大量 `/system/*` 路径。
- **关键路由**：
  - `GET /api/ping` — 健康检查，返回 `{online: true}`。前端启动时探活。
  - `POST /api/request-token` — 单用户/多用户登录入口，校验密码后签发 JWT（`system.js:189`）。
  - `GET /api/system/check-token` — 校验请求头 JWT 是否仍有效（`system.js:120`）。
  - `POST /api/system/update-env` — 修改 `.env` 配置（切换 LLM Provider、Embedder、VectorDB 等），通过 `updateENV` 工具写文件（`system.js:545`）。
  - `GET /api/system/multi-user-mode` — 返回当前是否启用多用户模式，前端用它决定登录页样式。
  - `POST /api/system/enable-multi-user` — 一次性把系统从单用户切到多用户，创建初始 admin（`system.js:598`）。
  - `POST /api/system/transcribe-audio` — 上传音频文件，调用 Whisper（或其他 STT）返回文本（`system.js:1472`）。
- **关键依赖**：`models/systemSettings`、`models/user`、`models/apiKeys`、`utils/helpers/updateENV`、`utils/PasswordRecovery`、`utils/EncryptionManager`。
- **典型调用场景**：前端启动时连续打 `/api/ping` → `/api/setup-complete` → `/api/system/multi-user-mode` → `/api/system/check-token`；管理员在"设置 → LLM Preference"页面切换提供商时打 `/api/system/update-env`。

#### `endpoints/workspaces.js`（1175 行，**第二大文件**）
- **职责**：工作区 CRUD、文档上传/嵌入/删除、聊天历史读写与编辑、工作区头像、Pin 文档、prompt history、agent 命令可用性检测。
- **挂载前缀**：`/api/workspace/*` 和 `/api/workspaces`。
- **关键路由**：
  - `POST /api/workspace/new` — 创建工作区（`workspaces.js:50`，admin/manager）。
  - `POST /api/workspace/:slug/upload` — 上传文件给该工作区，文件先到 collector 解析，再生成可嵌入文档（`:116`）。
  - `POST /api/workspace/:slug/upload-link` — 上传 URL，由 collector 抓取（`:166`）。
  - `POST /api/workspace/:slug/update-embeddings` — 把已上传的文档真正向量化到向量库（`:209`）。
  - `GET /api/workspaces` — 列出当前用户可见的所有工作区（`:363`）。
  - `GET /api/workspace/:slug` — 单个工作区详情（`:381`）。
  - `GET /api/workspace/:slug/chats` — 工作区聊天历史（`:400`）。
  - `POST /api/workspace/:slug/update-chat` — 编辑历史消息内容（`:482`）。
  - `POST /api/workspace/:slug/upload-and-embed` — 一步完成上传 + 嵌入（`:905`）。
  - 另含约 20 个管理类路由：PFP 上传/移除、删除聊天、prompt-history 管理、embed 进度查询、agent 可用性检查等，逻辑都是 model 调用 + 鉴权检查。
- **关键依赖**：`models/workspace`、`models/documents`、`models/vectors`、`models/workspaceChats`、`utils/collectorApi`、`utils/files/multer`、`utils/middleware/validWorkspace`。
- **典型调用场景**：用户在工作区主页打开时，前端会同时打 `GET /workspace/:slug`、`GET /workspace/:slug/chats`、`GET /workspace/:slug/suggested-messages`。

#### `endpoints/chat.js`（212 行）
- **职责**：**核心**聊天流式接口（SSE）。仅 2 个路由，但是整个系统最重要的入口之一。
- **挂载前缀**：`/api/workspace/:slug/*`。
- **关键路由**：
  - `POST /api/workspace/:slug/stream-chat` — 对工作区根聊天发消息，调用 `streamChatWithWorkspace`，以 SSE（`text/event-stream`）持续推送 token（`chat.js:24`）。
  - `POST /api/workspace/:slug/thread/:threadSlug/stream-chat` — 同上但带 thread 隔离，并额外触发 `WorkspaceThread.autoRenameThread`（首条消息后自动给线程命名，`:106`）。
- **关键依赖**：`utils/chats/stream` 的 `streamChatWithWorkspace`（真正干活的地方）、`models/workspaceThread`、`utils/helpers/chat/responses` 的 `writeResponseChunk`（按 SSE 格式写一条 JSON 数据块）。
- **典型调用场景**：用户在聊天框敲回车后，前端打开 fetch + ReadableStream 消费这个 endpoint。

#### `endpoints/workspaceThreads.js`（267 行）
- **职责**：工作区下"线程"（独立对话上下文）的 CRUD。
- **关键路由**：
  - `POST /api/workspace/:slug/thread/new` — 新建线程（`:26`）。
  - `GET /api/workspace/:slug/threads` — 列出当前用户在该工作区的所有线程（`:65`）。
  - `POST /api/workspace/:slug/thread/:threadSlug/update`、`DELETE /api/workspace/:slug/thread/:threadSlug`、`GET /api/workspace/:slug/thread/:threadSlug/chats` 等线程详情/编辑/历史接口。
- **依赖**：`models/workspaceThread`、`models/workspaceChats`、`utils/middleware/validWorkspace`。
- **典型场景**：用户在工作区侧边栏点"+ 新对话"。

#### `endpoints/admin.js`（566 行）
- **职责**：**多用户模式专属**的管理面板接口：用户管理、邀请管理、工作区-用户关联、系统偏好、内部 API Key、Workspace 聊天监控。
- **挂载前缀**：`/api/admin/*`。
- **关键路由**：
  - `GET /api/admin/users` / `POST /api/admin/users/new` / `POST /api/admin/user/:id` / `DELETE /api/admin/user/:id` — 用户 CRUD（`:38-160`）。
  - `GET /api/admin/invites` / `POST /api/admin/invite/new` / `DELETE /api/admin/invite/:id` — 邀请码 CRUD（`:162-220`）。
  - `GET /api/admin/workspaces` / `POST /api/admin/workspaces/new` / `POST /api/admin/workspaces/:workspaceId/update-users` — 工作区列表 + 把用户分配给工作区（`:228-296`）。
  - `GET /api/admin/system-preferences-for` / `POST /api/admin/system-preferences` — 多用户模式下的系统偏好读写（`:332-499`）。
  - `GET /api/admin/api-keys` / `POST /api/admin/generate-api-key` / `DELETE /api/admin/delete-api-key/:id` — 管理给 `/v1/*` 用的 API Key（`:500-560`）。
- **典型场景**：管理员在 "Settings → Users / Invites / Workspaces" 子页面。

#### `endpoints/invite.js`（81 行）
- **职责**：邀请码消费（注册账号）。
- **路由**：`GET /api/invite/:code`（校验邀请是否有效）、`POST /api/invite/:code`（消费邀请并创建账号，`:37`）。
- **特殊点**：`POST` 走 `simpleSSOLoginDisabledMiddleware`——如果启用了 Simple SSO 则禁止本地账号注册。

#### `endpoints/embedManagement.js`（131 行）
- **职责**：管理"嵌入式聊天 widget"（embed）的配置：每个 embed 是一个对外公开的 chat snippet。
- **关键路由**：`GET /api/embeds` 列表、`POST /api/embeds/new` 新建、`POST /api/embed/update/:embedId` 更新、`DELETE /api/embed/:embedId` 删除、`POST /api/embed/chats` 查看 embed 累计的访客聊天、`DELETE /api/embed/chats/:chatId`。所有路由都需要 `validatedRequest + ROLES.admin`。
- **依赖**：`models/embedConfig`、`models/embedChats`。

#### `endpoints/document.js`（111 行）
- **职责**：文档**目录**层操作（不涉及单文件内容）。
- **路由**：
  - `POST /api/document/create-folder` — 在 `storage/documents/` 下创建目录（`:14`）。
  - `POST /api/document/move-files` — 在目录间移动文件，**会跳过已被嵌入的文件**避免 metadata 失联（`:44`）。
- **安全点**：用 `isWithin(documentsPath, target)` 防止路径穿越。

#### `endpoints/agentWebsocket.js`（64 行）
- **职责**：Agent 模式的 **WebSocket** 入口。前端切到 `@agent xxx` 时建立 WS 连接拿流式 agent 输出。
- **路由**：`ws://.../api/agent-invocation/:uuid`（`:23`）——uuid 是 `WorkspaceAgentInvocation` 模型生成的一次性 token。
- **流程**：建立 `AgentHandler` → 注册 `socket.on("message", relayToSocket)` 把客户端消息转给 agent 插件（处理用户反馈、工具批准等）→ `agentHandler.createAIbitat({socket}) → startAgentCluster()` 真正运行 agent。
- **细节**：监听 `WEBSOCKET_BAIL_COMMANDS`，用户发"停止"指令时调 `aibitat.abort()`。

#### `endpoints/agentSkillWhitelist.js`（82 行）
- **职责**：Agent 工具白名单（用户级"允许这个 agent 用文件系统/创建文件"开关）。
- **路由**：
  - `GET /api/agent-skills/filesystem-agent/is-available`、`GET /api/agent-skills/create-files-agent/is-available` — 检查这两个高风险工具是否启用（需 `FILE_SYSTEM_AGENT_ENABLED`/`CREATE_FILES_AGENT_ENABLED` 环境变量）。
  - `POST /api/agent-skills/whitelist/add` — 用户授权某个 skill 名加白（`:48`）。

#### `endpoints/agentFileServer.js`（178 行）
- **职责**：给 Agent 生成的文件（如 PPTX/DOCX）提供**带鉴权**的下载服务。
- **路由**：`GET /api/agent-skills/generated-files/:filename`（`:29`）。
- **核心机制**：调用 `findFileSource(filename, ctx)` 先在 `WorkspaceChats` 里搜（多用户模式下只搜该用户能访问的工作区），找不到再在 `ScheduledJobRun` 里搜（单用户限定）；都没命中则 404。这样防止用户随便猜文件名下载别人的内容。

#### `endpoints/agentFlows.js`（200 行）
- **职责**：Agent Flow（可视化工作流，类 n8n）的 CRUD。
- **路由**：
  - `POST /api/agent-flows/save` — 保存 flow（`:13`）。
  - `GET /api/agent-flows/list` — 列出（`:54`）。
  - `GET /api/agent-flows/:uuid` — 单个详情（`:75`）。
  - `DELETE /api/agent-flows/:uuid` — 删除（`:138`）。
  - `POST /api/agent-flows/:uuid/toggle` — 启用/停用（`:167`）。
- **依赖**：`utils/agentFlows`（文件存储在 `storage/plugins/agent-flows/` 下，每个 flow 一个 JSON）。

#### `endpoints/browserExtension.js`（224 行）
- **职责**：浏览器扩展（Chrome/Firefox 插件）专用 API。靠 `validBrowserExtensionApiKey` 中间件鉴权（独立于普通 JWT）。
- **关键路由**：
  - `GET /api/browser-extension/check` — 扩展验证连接（`:19`）。
  - `GET /api/browser-extension/workspaces` — 列出该 key 可访问的工作区（`:63`）。
  - `POST /api/browser-extension/embed-content` — 把网页内容直接嵌入工作区（`:81`）。
  - `POST /api/browser-extension/upload-content` — 仅上传不嵌入（`:128`）。
  - `GET/POST/DELETE /api/browser-extension/api-keys[/...]` — 管理员侧管理扩展 key。

#### `endpoints/communityHub.js`（219 行）
- **职责**：Community Hub（mintplexlabs 官方资源中心）集成——浏览/导入 slash 命令、system prompt、agent skill、agent flow 等可分享物件。
- **关键路由**：`/api/community-hub/settings` 读写连接 key、`/api/community-hub/explore` 浏览公共条目、`/api/community-hub/item` 获取详情、`/api/community-hub/apply` 应用简单条目（slash command/system prompt）、`/api/community-hub/import` 下载并安装 bundle（agent skill 等）、`/api/community-hub/:type/create` 发布自己的条目。

#### `endpoints/mcpServers.js`（127 行）
- **职责**：MCP（Model Context Protocol）服务器管理——让 Agent 能调用外部 MCP 工具。
- **路由**：`/api/mcp-servers/force-reload`、`/list`、`/toggle`、`/delete`、`/toggle-tool`（按工具级粒度抑制）。
- **依赖**：`utils/MCP/index.js` 的 `MCPCompatibilityLayer`，配置文件在 `storage/plugins/anythingllm_mcp_servers.json`。

#### `endpoints/memory.js`（196 行）
- **职责**：长期记忆（用户级 + 工作区级）CRUD。受 `SystemSettings.memoriesEnabled()` 开关保护。
- **路由**：
  - `GET /api/workspaces/:slug/memories` — 返回 `{global, workspace}` 两组记忆。
  - `POST /api/workspaces/:slug/memories` — 新增（scope 选 `global` 或 `workspace`）。
  - `PUT /api/memories/:memoryId`、`DELETE /api/memories/:memoryId`。
  - `POST /api/memories/:memoryId/promote` — 从 workspace 提升为 global。
  - `POST /api/memories/:memoryId/demote/:slug` — 从 global 降级到指定 workspace。
- **安全**：`validateMemoryOwner` 中间件确保多用户模式下只能改自己的记忆。

#### `endpoints/modelRouter.js`（204 行）
- **职责**：模型路由器（多模型按规则分流，类似 OpenRouter 的本地版）。
- **路由**：`/api/model-routers` 列表、`/model-routers/:id` 详情、`/model-routers/new` 创建、`/:id/rules/new`、`/:id/rules/reorder`、`/:id/rules/:ruleId` 编辑/删除。
- **关键点**：每次改路由器/规则都调 `ModelRouterService.invalidateRouter(id)` 让运行时缓存失效。

#### `endpoints/scheduledJobs.js`（376 行）
- **职责**：定时任务（cron 表达式驱动的 agent 任务）管理。**仅单用户模式可用**（`isSingleUserMode` 中间件）。
- **关键路由**：
  - `GET /api/scheduled-jobs/available-tools` — 列出可用工具（`:18`）。
  - `GET /api/scheduled-jobs` — 列出所有 job 及最新运行（`:114`）。
  - `POST /api/scheduled-jobs/new` — 创建（带 cron 校验、active 数量上限校验，`:140`）。
  - `POST /api/scheduled-jobs/:id/trigger` — 手动立即跑一次（`:333`）。
  - `POST /api/scheduled-jobs/:id/toggle` — 启用/停用。
  - `GET /api/scheduled-jobs/:id/runs` — 该 job 的最近 50 次运行历史。
  - `POST /api/scheduled-jobs/runs/:runId/:action`（action ∈ `read/continue/kill`）—— `continue` 会把这次运行的上下文带进新线程让用户接着聊。
- **依赖**：`utils/BackgroundWorkers` 的单例 `BackgroundService`——`new BackgroundService()` 每次返回同一个对象，所以全 server 共用一个 cron 调度器。

#### `endpoints/telegram.js`（335 行）
- **职责**：Telegram Bot 连接管理。单用户模式专属。
- **关键路由**：
  - `POST /api/telegram/connect` — 校验 bot token、加密保存、启动 `TelegramBotService`（`:75`）。
  - `POST /api/telegram/disconnect` — 停止服务、删除配置（`:161`）。
  - `GET /api/telegram/config` / `/status` — 查询状态。
  - `GET /api/telegram/pending-users` — 等待审批的 Telegram 用户列表（用户向 bot 发消息后进入此列表）。
  - `POST /api/telegram/approve-user` / `/deny-user` / `/revoke-user` — 用户准入控制。
  - `POST /api/telegram/update-config` — 修改 voice 响应模式（text_only / mirror / always_voice）。

#### `endpoints/webPush.js`（27 行）
- **职责**：Web Push 浏览器通知订阅。
- **路由**：`POST /api/web-push/subscribe`（保存 push subscription）、`GET /api/web-push/pubkey`（返回 VAPID 公钥给浏览器订阅用）。

#### `endpoints/workspacesParsedFiles.js`（210 行）
- **职责**：聊天**附件**（不入向量库、只塞进当前对话上下文的文件）。和 `workspaces.js` 的"嵌入"是两套机制。
- **关键路由**：
  - `GET /api/workspace/:slug/parsed-files` — 列出该工作区/线程的已解析附件，并返回当前上下文 token 占用（`:18`）。
  - `POST /api/workspace/:slug/parse` — 上传文件给 collector 解析后存到 `WorkspaceParsedFiles`（`:125`）。
  - `DELETE /api/workspace/:slug/delete-parsed-files` — 批量删除（`:46`）。
  - `POST /api/workspace/:slug/embed-parsed-file/:fileId` — 把附件"升级"成正式嵌入文档（`:70`）。

#### `endpoints/utils.js`（220 行）
- **职责**：杂项工具：`/utils/metrics`（系统健康+版本+磁盘）、并把 `endpoints/utils/*` 下的子路由（DMR、Lemonade）也挂进来。
- **导出工具函数**：`getModelTag()`（根据 `LLM_PROVIDER` 返回当前模型名，给 Telemetry 用）、`getDeploymentVersion()`、`getGitVersion()`、`getAnythingLLMUserAgent()`。

---

### 4.2 `endpoints/api/`（开发者 API，挂在 `/api/v1/*`）

> 这一组与 4.1 的区别：**鉴权方式不同**——全部走 `validApiKey` 中间件（请求头 `Authorization: Bearer <api-key>`），不需要 JWT。供第三方脚本、Zapier、自定义客户端使用。每条路由都有 swagger-autogen JSDoc 注释。

#### `endpoints/api/index.js`（30 行）
- **职责**：聚合器，按顺序调用所有子模块的 `apiXxxEndpoints(router)`，并在 `app` 上挂载 Swagger UI（`useSwagger(app)`）。Swagger UI 通常在 `/api/docs`。

#### `endpoints/api/auth/index.js`（33 行）
- 唯一路由：`GET /api/v1/auth` — 探测 API Key 是否有效。
- **典型场景**：第三方集成首次写入 key 后调一次确认连通。

#### `endpoints/api/admin/index.js`（775 行）
- **职责**：开发者 API 的管理员接口（用户/邀请/工作区分配/系统偏好等的对外版）。
- **关键路由**：
  - `GET /api/v1/admin/is-multi-user-mode`
  - `GET /api/v1/admin/users` / `POST /api/v1/admin/users/new` / `POST /api/v1/admin/users/:id` / `DELETE /api/v1/admin/users/:id`
  - `GET /api/v1/admin/invites` / `POST /api/v1/admin/invite/new` / `DELETE /api/v1/admin/invite/:id`
  - `GET/POST /api/v1/admin/workspaces/:workspaceId/users`、`/v1/admin/workspaces/:workspaceSlug/manage-users`（按用户名管，更方便）
  - `GET /api/v1/admin/workspace-chats` — 分页列出所有工作区聊天历史（`:663`）
  - `GET /api/v1/admin/preferences` — 系统偏好读取

#### `endpoints/api/system/index.js`（275 行）
- **职责**：系统级查询和导出。
- **关键路由**：
  - `GET /api/v1/system/env-dump` — 导出当前环境变量（生产环境也能用，方便排查）。
  - `GET /api/v1/system` — 返回系统当前 LLM/Embedder/VectorDB 配置（`:34`）。
  - `GET /api/v1/system/vector-count` — 当前向量库总向量数。
  - `POST /api/v1/system/update-env` — 修改环境配置。
  - `POST /api/v1/system/export-chats` — 按 JSONL/CSV/JSON 导出全部对话。
  - `DELETE /api/v1/system/remove-documents` — 批量删除文档。

#### `endpoints/api/workspace/index.js`（1031 行）
- **职责**：开发者 API 的工作区操作。**这是第三方集成最常用的入口**。
- **关键路由**：
  - `POST /api/v1/workspace/new` — 创建工作区。
  - `GET /api/v1/workspaces` / `GET /api/v1/workspace/:slug` — 列表/详情。
  - `DELETE /api/v1/workspace/:slug` / `POST /api/v1/workspace/:slug/update`。
  - `GET /api/v1/workspace/:slug/chats` — 拉聊天历史。
  - `POST /api/v1/workspace/:slug/update-embeddings` — 把指定 doc 加入/移出该工作区向量库。
  - `POST /api/v1/workspace/:slug/update-pin` — 固定文档（pin 后该文档全文进上下文，不靠 RAG）。
  - `POST /api/v1/workspace/:slug/chat` — **同步**聊天（一次 request 一次 response，非流式）。
  - `POST /api/v1/workspace/:slug/stream-chat` — **流式**聊天（SSE）。
  - `POST /api/v1/workspace/:slug/vector-search` — 直接给个 query 走向量检索，返回 chunk 列表（不调 LLM）。

#### `endpoints/api/workspaceThread/index.js`（649 行）
- **职责**：开发者 API 的线程操作（与上面 workspace 路由配对）。
- **关键路由**：`/v1/workspace/:slug/thread/new`、`/update`、`/:threadSlug` (DELETE/GET)、`/:threadSlug/chats`、`/:threadSlug/chat`（同步）、`/:threadSlug/stream-chat`（流式）。

#### `endpoints/api/document/index.js`（1218 行，**API 组里最大**）
- **职责**：文档管理的开发者 API。
- **关键路由**：
  - `POST /api/v1/document/upload` — 上传文件（multipart）。
  - `POST /api/v1/document/upload/:folderName` — 上传到指定目录。
  - `POST /api/v1/document/upload-link` — 上传 URL。
  - `POST /api/v1/document/raw-text` — 直接提交原始文本入库（不走 collector 解析）。
  - `GET /api/v1/documents` — 全部文档列表。
  - `GET /api/v1/documents/folder/:folderName` — 按目录列。
  - `GET /api/v1/document/:docName` — 单文件详情。
  - `GET /api/v1/document/accepted-file-types` — 支持的扩展名清单。
  - `GET /api/v1/document/metadata-schema` — 元数据 schema（给第三方校验用）。
  - `POST /api/v1/document/create-folder` / `remove-folder` / `move-files`。
  - `GET /api/v1/document/generated-files/:filename` — Agent 生成文件的 API Key 鉴权版本。

#### `endpoints/api/userManagement/index.js`（124 行）
- **职责**：用户管理 + 临时 token 签发（用于把外部用户带回 AnythingLLM UI 时免登录）。
- **路由**：`GET /api/v1/users`、`GET /api/v1/users/:id/issue-auth-token`（签发 30 秒有效的临时跳转 token）。

#### `endpoints/api/embed/index.js`（409 行）
- **职责**：开发者 API 的 embed widget 管理（管理嵌入式聊天 widget 的配置与历史）。
- **关键路由**：`GET /api/v1/embed` 列表、`POST /api/v1/embed/new`、`POST /api/v1/embed/:embedUuid`（更新）、`DELETE /api/v1/embed/:embedUuid`、`GET /api/v1/embed/:embedUuid/chats`、`GET /api/v1/embed/:embedUuid/chats/:sessionUuid`。

#### `endpoints/api/openai/index.js`（336 行）+ `helpers.js`（50 行）
- **职责**：**OpenAI 协议兼容层**——让任何 OpenAI client（如官方 SDK、LangChain、LobeChat）把 AnythingLLM 当成 OpenAI 端点用，把 workspace 当成 "model"。
- **关键路由**：
  - `GET /api/v1/openai/models` — 列出所有 workspace 作为可选 model。
  - `POST /api/v1/openai/chat/completions` — OpenAI Chat Completions 兼容（支持流式 & 非流式，自动按 model 字段路由到对应 workspace）。
  - `POST /api/v1/openai/embeddings` — 走当前 embedder 返回 OpenAI 格式 embedding。
  - `POST /api/v1/openai/vector_stores` — 列出 workspace 当 vector store。
- **附属文件**：`compatibility-test-script.cjs` 是手动 smoke-test 脚本，可以用 OpenAI Node SDK 跑通这套 API。

---

### 4.3 `endpoints/embed/`（嵌入式 widget 对外接口，无需登录）

#### `endpoints/embed/index.js`（110 行）
- **职责**：网站站长把 chat widget `<script>` 嵌入自己页面后，访客的聊天就走这里。完全无登录，靠 `embedId` + `validEmbedConfig` 中间件鉴权。
- **关键路由**：
  - `POST /api/embed/:embedId/stream-chat` — 访客流式聊天（`:19`）。支持 prompt/model/temperature override（当 embed 配置允许时）。
  - `GET /api/embed/:embedId/:sessionId` — 拉取历史聊天（按 sessionId 区分访客）。
  - `DELETE /api/embed/:embedId/:sessionId` — 访客点"清除对话"。

### 4.4 `endpoints/experimental/`

#### `experimental/index.js`（12 行）
- 聚合器，把 `liveSync` 和 `imported-agent-plugins` 两组路由注册到 router。文件顶注释强调"这里的接口不稳定、随时改"。

#### `experimental/liveSync.js`（114 行）
- **职责**：文档定时重抓功能开关 + 队列管理。
- **路由**：
  - `POST /api/experimental/toggle-live-sync` — 开关功能，启用时 `DocumentSyncQueue.bootWorkers()`、关闭时 `killWorkers()`。
  - `GET /api/experimental/live-sync/queues` — 当前监听中的文档队列。
  - `POST /api/workspace/:slug/update-watch-status` — 给某文档打开/关闭 watch。

#### `experimental/imported-agent-plugins.js`（65 行）
- **职责**：从 Community Hub 导入的 agent plugin 的启停/配置/删除。
- **路由**：`POST /api/experimental/agent-plugins/:hubId/toggle`、`/config`、`DELETE /api/experimental/agent-plugins/:hubId`。

### 4.5 `endpoints/extensions/`

#### `extensions/index.js`（197 行）
- **职责**：把数据源相关的请求**透传**给 collector 微服务，由 collector 完成抓取/解析。
- **路由（全是 POST）**：
  - `/ext/:repo_platform/branches`、`/ext/:repo_platform/repo`（GitHub/GitLab，由 `isSupportedRepoProvider` 中间件校验 platform）。
  - `/ext/youtube/transcript`（YouTube 视频转录）。
  - `/ext/confluence`、`/ext/drupalwiki`、`/ext/obsidian/vault`、`/ext/paperless-ngx`、`/ext/website-depth`（按 URL 深度爬取）。
- **共性**：内部都用 `new CollectorApi().forwardExtensionRequest({endpoint, method, body})` 把请求原样转给 collector，再把结果回传。

### 4.6 `endpoints/mobile/`

#### `mobile/index.js`（160 行）
- **职责**：AnythingLLM 移动 App 专用接口。
- **关键路由**：
  - `GET /api/mobile/devices` — 管理员列出所有已注册设备。
  - `POST /api/mobile/update/:id`、`DELETE /api/mobile/:id` — 管理设备。
  - `GET /api/mobile/connect-info` — 返回带临时 token 的连接 URL（生成二维码）。
  - `GET /api/mobile/auth` — 设备探活校验 device token。
  - `POST /api/mobile/register` — 设备首次注册（用临时 token 换永久 token）。
  - `POST /api/mobile/send/:command` — 设备发指令（消息/同步等），由 `handleMobileCommand` 路由到具体处理逻辑。

#### `mobile/middleware/index.js`（97 行）
- 两个中间件：
  - `validDeviceToken` — 检查 `x-anythingllm-mobile-device-token` header，确认设备已审批 + 用户未被 suspend。
  - `validRegistrationToken` — 校验 `Authorization: Bearer <临时 token>`，多用户模式下额外解析关联的 userId。

#### `mobile/utils/index.js`（195 行）
- 实现 `handleMobileCommand`，定义移动端能下发的具体指令（如发消息、同步聊天、推送 token 注册等）。

### 4.7 `endpoints/utils/`（被 `utils.js` 内部 require 进来的二级模块）

#### `utils/dockerModelRunnerUtils.js`（94 行）
- 单一路由 `POST /api/utils/dmr/download-model` — 代理 Docker Model Runner 的模型下载，把下载进度以 SSE 推送给前端。

#### `utils/lemonadeUtilsEndpoints.js`（170 行）
- `POST /api/utils/lemonade/download-model`、`POST /api/utils/lemonade/delete-model` — 同上但对应 Lemonade Server（AMD Ryzen AI 优化的本地 LLM runtime）。

#### `utils/googleAgentSkillEndpoints.js`（70 行）
- `GET /api/admin/agent-skills/gmail/status`、`GET /api/admin/agent-skills/google-calendar/status` — 查询 Gmail / Google Calendar agent skill 的配置状态（不返回明文密钥）。

#### `utils/outlookAgentUtils.js`（190 行）
- Outlook agent skill 的 OAuth 流程：
  - `POST /api/admin/agent-skills/outlook/auth-url` — 保存 client credentials 并返回授权 URL。
  - `GET /api/agent-skills/outlook/auth-callback` — OAuth redirect 回调，用 code 换 token。
  - `GET /api/admin/agent-skills/outlook/status` — 查状态。
  - `POST /api/admin/agent-skills/outlook/revoke` — 删除配置。

---

## 5. `package.json` 关键依赖速查

### 5.1 npm scripts

| 命令 | 作用 |
|---|---|
| `yarn dev` | `cross-env NODE_ENV=development nodemon ... index.js`，忽略 documents/vector-cache/storage/swagger 目录变化，避免热重启误触发 |
| `yarn start` | `cross-env NODE_ENV=production node index.js`，生产启动 |
| `yarn lint` / `yarn lint:check` | ESLint 9 + Prettier，`lint` 自动修，`lint:check` 只报告 |
| `yarn swagger` | 跑 `swagger/init.js` 重新生成 `/api/v1/*` 的 swagger 文档 |
| `yarn prisma:setup`（外层）/ `prisma generate/migrate` | Prisma 模型与数据库 schema 操作 |

### 5.2 关键依赖（按角色分组）

| 依赖 | 角色 | 用途 |
|---|---|---|
| `express ^4.21.2` | Web 框架 | 主框架 |
| `@mintplex-labs/express-ws ^5.0.7` | WebSocket | 给 Express 加 `.ws()` 方法，供 agent 流式输出 |
| `@prisma/client 5.3.1` + `prisma 5.3.1` | ORM | 默认 SQLite，支持 PG/MySQL（文档 05 详述） |
| `body-parser ^1.20.3` | 中间件 | 解析 JSON/text/urlencoded，3GB 上限 |
| `multer 2.0.0` | 文件上传 | 工作区上传/PFP/音频上传 |
| `cors ^2.8.5` | CORS | `origin: true` 全开 |
| `dotenv ^16.0.3` | 环境 | 加载 `.env` |
| `winston ^3.13.0` | 日志 | 全局日志接管 |
| `bcryptjs ^3.0.3` | 加密 | 用户密码 hash |
| `jsonwebtoken ^9.0.0` | JWT | 单用户/多用户登录态 |
| `joi ^17.11.0` + `joi-password-complexity` | 校验 | 密码强度等 schema 校验 |
| `langchain 0.1.36` + `@langchain/openai/anthropic/cohere/aws/community/core/textsplitters` | LLM 抽象 | RAG 链路、文本切分（文档 02 详述） |
| `openai 4.95.1` | OpenAI SDK | OpenAI / 各种 OpenAI 兼容 provider |
| `@anthropic-ai/sdk ^0.39.0` | Anthropic SDK | Claude |
| `ollama ^0.6.3` | Ollama | 本地模型 |
| `@aws-sdk/client-bedrock-runtime` / `cohere-ai` / `elevenlabs` / `node-telegram-bot-api` | 各种厂商 SDK | 对应 provider |
| `@lancedb/lancedb 0.15.0` | 默认向量库 | LanceDB |
| `@pinecone-database/pinecone` / `@qdrant/js-client-rest` / `chromadb` / `weaviate-ts-client` / `@zilliz/milvus2-sdk-node` / `@datastax/astra-db-ts` | 可选向量库 | 见 `VECTOR_DB` env |
| `pg / mysql2 / mssql` | 业务数据库驱动 | 当 Prisma 不用 SQLite 时 |
| `js-tiktoken ^1.0.8` | Token 计数 | 估算 prompt token 数 |
| `@xenova/transformers ^2.14.0` | 本地 embedding | 默认 native embedder |
| `@breejs/later` + `@mintplex-labs/bree` | 定时任务 | ScheduledJob 后台调度 |
| `cron-validate 1.4.5` | 校验 | 用户填写的 cron 表达式 |
| `swagger-autogen ^2.23.5` + `swagger-ui-express ^5.0.0` | API 文档 | `/v1/*` 路由自动生成 OpenAPI |
| `web-push ^3.6.7` | Web Push | 浏览器推送通知 |
| `@modelcontextprotocol/sdk ^1.24.3` | MCP | Agent 调外部 MCP server |
| `posthog-node ^3.1.1` | Telemetry | 匿名使用统计 |
| `marked / dompurify / cheerio / jsdom` | HTML/Markdown 处理 | 渲染、清洗、抓取 |
| `pdf-lib / docx / exceljs / pptxgenjs` | 文档生成 | Agent 生成各种 office 文件 |
| `nodemon ^2.0.22`（dev） | 热重启 | 开发模式监听文件变更 |

---

## 6. 新人快速导航表

| 我想做什么 | 应该看 | 关键函数/路由 |
|---|---|---|
| 修改启动流程或全局中间件 | `server/index.js` | 第 49-111 行 |
| 新增一组 endpoint 文件 | `endpoints/<name>.js` + 在 `index.js` 中 `require` 并 `xxxEndpoints(apiRouter)` | 参考 `webPush.js` 这种最小例子 |
| 增加请求日志/排查接口 | `middleware/httpLogger.js` 或 `utils/middleware/` | 设 `ENABLE_HTTP_LOGGER=true` |
| 改前端用的对话流式接口 | `endpoints/chat.js` + `utils/chats/stream.js` | `POST /api/workspace/:slug/stream-chat`，最终调 `streamChatWithWorkspace` |
| 改 agent WebSocket 行为 | `endpoints/agentWebsocket.js` + `utils/agents/*` | `app.ws("/agent-invocation/:uuid")` |
| 给第三方/Zapier 暴露新 API | `endpoints/api/<scope>/index.js` | 必须用 `[validApiKey]` + 写 swagger JSDoc 注释 |
| 增加 OpenAI 兼容字段 | `endpoints/api/openai/index.js` + `helpers.js` | `POST /api/v1/openai/chat/completions` |
| 新增浏览器扩展能力 | `endpoints/browserExtension.js` | 必须用 `validBrowserExtensionApiKey` 中间件 |
| 修改工作区 CRUD | `endpoints/workspaces.js` + `models/workspace.js` | 路径 `/workspace/:slug/*` |
| 新增数据源（GitHub/Confluence 之类） | `endpoints/extensions/index.js` + collector 端实现 | 模式：`forwardExtensionRequest` 透传 |
| 处理嵌入聊天 widget | `endpoints/embed/index.js` + `endpoints/embedManagement.js` | `validEmbedConfig` 中间件 |
| 调试向量库（开发态） | `index.js` 第 144 行 `apiRouter.post("/v/:command")` | 直接反射调 `VectorDb` 类静态方法 |
| 改 Telegram bot 行为 | `endpoints/telegram.js` + `utils/telegramBot/` | `/api/telegram/connect`、`/approve-user` 等 |
| 改 ScheduledJob 行为 | `endpoints/scheduledJobs.js` + `utils/BackgroundWorkers` + `models/scheduledJob` | 注意单例：`new BackgroundService()` |
| 改 MCP Server 管理 | `endpoints/mcpServers.js` + `utils/MCP/` | `storage/plugins/anythingllm_mcp_servers.json` |
| 改 Agent Flow（可视化工作流） | `endpoints/agentFlows.js` + `utils/agentFlows/` | flow JSON 在 `storage/plugins/agent-flows/` |
| 改记忆功能 | `endpoints/memory.js` + `models/memory.js` | `SystemSettings.memoriesEnabled()` 总开关 |
| 改文档解析附件 | `endpoints/workspacesParsedFiles.js` + `models/workspaceParsedFiles.js` | 注意：附件 ≠ 嵌入文档 |
| 改下载已生成文件鉴权 | `endpoints/agentFileServer.js` | `findFileSource` 函数是核心 |
| 看 swagger 文档 | 启动后访问 `/api/docs` | 由 `endpoints/api/index.js` 的 `useSwagger(app)` 挂载 |
