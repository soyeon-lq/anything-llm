# 04 · server 基础设施工具（utils/）

> 适用范围：`server/utils/` 下所有"非 AI、非向量库、非 agent、非 chat"的横向支撑模块。
> 这些模块是后端的"水电煤"，被 endpoints、AI 层、chat 层、agent 层共同复用。

---

## 1. 模块总览

### 1.1 这一层在系统中的位置

AnythingLLM 后端（`server/`）的代码大致分四层：

```
endpoints/    ← HTTP 入口（Express 路由处理函数）
models/       ← Prisma + 自定义 ORM 数据模型
utils/        ← 横向支撑工具（本篇）
  ├─ AiProviders/      ← 各家 LLM 适配（不在本篇范围）
  ├─ vectorDbProviders/← 各家向量库适配（不在本篇范围）
  ├─ agents/           ← Agent 框架（不在本篇范围）
  ├─ chats/            ← 对话编排（不在本篇范围）
  └─ <本篇 16 个目录>   ← 基础设施工具
```

本篇 16 个目录的特点是：**谁都可能 require 它们**。EncryptionManager 既被 endpoints 用来加密密码，也被 telegramBot 用来加密 bot token；files/index.js 既被 documentEndpoints 用，也被 collector 上传中间件用，还被 agent 文件下载用。

### 1.2 命名约定

| 命名风格 | 含义 | 举例 |
|---|---|---|
| `XxxManager/`、`XxxService` | 通常是 **单例/带状态的类**，需要 `new XxxManager()` 实例化或保持一份内部状态 | `EncryptionManager`、`PushNotifications`、`TelegramBotService` |
| 小写目录名（`helpers/`, `files/`, `http/`, `database/`） | **纯函数集合**，直接 `require` 解构使用 | `const { reqBody } = require("./utils/http")` |
| `comKey/`（小写但是类） | 历史命名，实际是 `CommunicationKey` 类 | `new CommunicationKey(true)` |
| `boot/` | 启动期一次性任务的命名空间 | `bootHTTP`, `markOnboarded` |

记住口诀：**大写 Manager = 类 + 单例；小写目录 = 纯函数**。

### 1.3 与 `server/middleware/` 的区别

| 路径 | 用途 | 举例 |
|---|---|---|
| `server/middleware/` | **顶级跨切面**中间件，被 `server/index.js` 全局 `app.use(...)` | `httpLogger.js`（HTTP 访问日志） |
| `server/utils/middleware/` | **路由级**中间件，被具体 endpoints 按需挂载 | `validatedRequest`, `validApiKey`, `validWorkspaceSlug` |

简单判断：被 `app.use` 全局挂的 → `server/middleware/`；写成 `router.get("/x", validApiKey, handler)` 的 → `server/utils/middleware/`。

---

## 2. 每个目录详解

#### `utils/boot/`
- **职责**：把 Express app 拉起来 + 启动前必须跑一遍的一次性任务。
- **关键文件**：
  - `index.js` — 导出 `bootHTTP(app, port)` 与 `bootSSL(app, port)`。两者都在 `app.listen()` 的回调里串行做：`markOnboarded` → `setupTelemetry` → `new CommunicationKey(true)`（强制重新生成 RSA 密钥）→ `new EncryptionManager()`（确保 SIG_KEY/SIG_SALT 已有）→ `new BackgroundService().boot()` → `eagerLoadContextWindows()` → `PushNotifications.setupPushNotificationService()` → `TelegramBotService.bootIfActive()`。还注册了 SIGINT/SIGUSR2 钩子刷 Telemetry。
  - `patchSdkTimeouts.js` — 在 `require("openai")` 等 SDK 加载**之前**调用，把 undici 全局 dispatcher 的 `headersTimeout`/`bodyTimeout` 从默认 5 分钟抬到 10 分钟（或读 `ANYTHINGLLM_FETCH_TIMEOUT` 自定义），同时 monkey-patch OpenAI/Anthropic SDK 的 `buildRequest` 注入 `timeout` 并把重试次数固定为 `ANYTHINGLLM_MAX_RETRIES`（默认 0）。在 `server/index.js:6` 第一时间执行。
  - `markOnboarded.js` — 兼容老用户：如果数据库里还没 `onboarding_complete` 标记但 ENV 里有 `LLM_PROVIDER` / `VECTOR_DB` / `JWT_SECRET` 或已开启多用户模式，就自动把 SystemSettings 里的 onboarding 标成完成。
  - `eagerLoadContextWindows.js` — 仅对 `lmstudio`/`ollama`/`foundry`/`cerebras` 这类本地 LLM 在启动时先把 context window 大小拉一遍缓存，避免首次显示附件时报错的窗口大小。
  - `MetaGenerator.js` — **单例**类，在生产模式下当作"伪 SSR"：动态生成 `index.html` 的 `<head>`（含 og/twitter meta、PWA `manifest.json`、favicon），读 SystemSettings 里 `meta_page_title` 和 `meta_page_favicon` 自定义。改了设置后调用 `clearConfig()` 让下次请求重新拉取。
- **被谁调用**：`server/index.js`（直接调 `bootHTTP/bootSSL` 和 `patchSdkTimeouts`、`MetaGenerator`）。
- **特别注意**：`patchSdkTimeouts` 必须在任何 LLM provider `require` 之前调用，所以放在 `server/index.js` 的第 6 行。

#### `utils/helpers/`
- **职责**：项目"大杂烩"工具箱 —— LLM/Embedder/VectorDB 工厂、ENV 读写、token 计数、Levenshtein 搜索等。
- **关键文件**（挑最重要 5 个）：
  - `index.js`（~28KB）— **核心 LLM 工厂**：`getLLMProvider({provider, model})`、`getEmbeddingEngineSelection()`、`getVectorDbClass(getExactly)`、`getBaseLLMProviderModel()`、`resolveProviderConnector()`（区分普通 provider 与 `anythingllm-router`）等。下游所有 chat/embedding/agent 都靠它创建实例。
  - `updateENV.js`（~38KB）— **ENV 管理中枢**：定义 `KEY_MAPPING`（每个配置 key 的 envKey 和校验链）、`updateENV()`（更新 + 校验 + 写盘）、`dumpENV()`（把 `process.env` 里所有"受管 key"以 KV 形式写回 `.env`，做 ENV 注入字符消毒）。`EncryptionManager` 自分配 SIG_KEY 时就靠它持久化。
  - `customModels.js`（~38KB）— 列举每个 provider 的可用模型清单（`getCustomModels(provider, apiKey, basePath)`）；前端 Settings 选模型时拉的就是它。
  - `tiktoken.js` — `TokenManager` 单例，封装 `js-tiktoken`，提供 `countFromString`、`tokensFromString`、`bytesFromTokens`、`statsFrom`（数组化估算）。chat 上下文长度计算、history 截断都用它。
  - `search.js` — `searchWorkspaceAndThreads(searchTerm, user)` 使用 `fast-levenshtein` 距离 ≤3 做模糊匹配（同时配 startsWith/includes/endsWith），供顶部全局搜索框使用。
  - 还有 `admin/index.js`（多用户角色合法性校验：`validRoleSelection`/`canModifyAdmin`/`validCanModify`）、`agents.js`（`skillIsAutoApproved` 读 `AGENT_AUTO_APPROVED_SKILLS`）、`portAvailabilityChecker.js`、`shell.js`（`patchShellEnvironmentPath` 用 `fix-path` 修 Mac/Linux 的 PATH）、`camelcase.js`（移植自 sindresorhus 的 camelcase 包）、`chat/` 子目录的 `LLMPerformanceMonitor.js`/`convertTo.js`/`responses.js`（chat 返回包装、性能监控）。
- **被谁调用**：几乎所有 endpoints 和 utils。`getLLMProvider` 是全后端最常 `require` 的函数之一。

#### `utils/telemetry/`
- **职责**：在 server 启动时初始化 PostHog 客户端、上报 `server_boot` 事件。
- **关键文件**：
  - `index.js` — `setupTelemetry()`：若 `DISABLE_TELEMETRY=true` → 直接 return；若 `NODE_ENV=development` → stub 不真发；否则 `Telemetry.findOrCreateId()`（拉/建匿名 UUID）+ `Telemetry.sendTelemetry("server_boot", { commit })`。
- **被谁调用**：`utils/boot/index.js` 的 `bootHTTP`/`bootSSL`。
- **特别注意**：这里的 `setupTelemetry` 是"启动期初始化"，**实际上报逻辑在 `server/models/telemetry.js`**（含 cooldown debounce、PostHog 公钥、dev stub 等）。

#### `utils/http/`
- **职责**：HTTP 请求/JWT/JSON 公共工具。
- **关键文件**：
  - `index.js` — 导出：
    - `reqBody(request)` — 安全解析 body（兼容 string / object）；
    - `queryParams(request)` — `request.query` 别名；
    - `makeJWT(info, expiry="30d")` / `decodeJWT(token)` — 全后端 JWT 签发/校验；
    - `userFromSession(request, response)` — 从 Authorization header 拿用户（多用户模式必用，单用户模式返回 null）；
    - `multiUserMode(response)` — 读 `response.locals.multiUserMode`；
    - `parseAuthHeader(headerValue, apiKey)` — 工具用，给 LLM/Embedder 拼 `Authorization: Bearer xxx`；
    - `safeJsonParse(json, fallback)` — 三段式：`JSON.parse` → `jsonrepair` → `extract-json-from-string` 兜底；
    - `isValidUrl`、`toValidNumber`、`decodeHtmlEntities`。
- **被谁调用**：endpoints 几乎全部、middleware（`validatedRequest`/`validApiKey` 用 `decodeJWT`/`userFromSession`）、PushNotifications（`safeJsonParse`）。

#### `utils/files/`
- **职责**：所有文件系统 IO —— documents/、vector-cache/、collector hotdir/、assets/（logo/pfp）、direct-uploads/、multer 上传中间件。
- **关键文件**：
  - `index.js` — 工具函数集合：
    - 路径常量 `documentsPath`、`vectorCachePath`、`hotdirPath`、`directUploadsPath`（dev 用 `server/storage/...`，prod 用 `STORAGE_DIR`）；
    - `viewLocalFiles()` — 扫描 `documents/`，组装"文件夹 → 文件"的树状结构（含 pinnedWorkspaces / watched 状态），供前端文档管理器；
    - `cachedVectorInformation(filename, checkOnly)` + `storeVectorResult(vectorData, filename)` — 把已嵌入的 chunk 数组按 `uuidv5(filename, uuidv5.URL)` 缓存到 `vector-cache/{digest}.json`，避免重复 embed 费钱；
    - `purgeSourceDocument` / `purgeVectorCache` / `purgeEntireVectorCache` — 单文件/整缓存清理；
    - `isWithin(outer, inner)` / `normalizePath(filepath)` / `sanitizeFileName(name)` — 防 CWE-22 路径穿越的三件套，**所有读写用户传入的文件名前都应该调用**；
    - `getDocumentsByFolder` / `findDocumentInDocuments` / `fileToPickerData`（带 150MB 流式读阈值）。
  - `multer.js` — 5 个 multer 实例：`handleFileUpload`（GUI 上传到 collector/hotdir）、`handleAPIFileUpload`（API 上传，不改文件名）、`handleAssetUpload`（logo → storage/assets）、`handlePfpUpload`（头像，UUID 重命名）、`handleAudioUpload`（STT 用内存存储 + 25MB + mimetype 校验）。
  - `logo.js` — 自定义 logo 的读取/校验/替换/删除（`determineLogoFilepath`、`fetchLogo`、`renameLogoFile`、`removeCustomLogo`），区分 light/dark 默认两张。
  - `pfp.js` — 用户/工作区头像的路径解析与读取（`determinePfpFilepath`、`determineWorkspacePfpFilepath`、`fetchPfp`），同样跑 `isWithin` 防穿越。
  - `purgeDocument.js` — `purgeDocument(filename)` 三步走：清 vector-cache → 删源文件 → 解除所有 workspace 的关联；`purgeFolder(folderName)` 同上但对整个子文件夹，并**禁止删除 `custom-documents/`**。
- **被谁调用**：documentEndpoints、workspaceEndpoints、collector 上传中间件、agent 生成文件下载、SystemSettings 改 logo。

#### `utils/collectorApi/`
- **职责**：server → collector（默认 8888 端口）的所有 RPC 客户端封装。
- **关键文件**：
  - `index.js` — `CollectorApi` 类，唯一文件。所有方法的请求都会带：
    - `X-Integrity: <RSA 签名>`（防伪造，签名密钥来自 `comKey`）；
    - `X-Payload-Signer: <ComKey 加密的 EncryptionManager.xPayload>`（让 collector 能解出 LLM API key 等加密字段）；
    - 请求 body 里附 `options`（whisperProvider/openAiKey/OCR 语言/Chromium 启动参数等）。
  - **核心方法**：
    - `online()` — 健康检查；
    - `acceptedFileTypes()` — GET `/accepts`，列出可处理的 MIME；
    - `processDocument(filename, metadata)` — POST `/process`，10 分钟超时；
    - `processLink(link, scraperHeaders, metadata)` — POST `/process-link`；
    - `processRawText(text, metadata)` — POST `/process-raw-text`；
    - `parseDocument(filename, {absolutePath})` — POST `/parse`（只解析，不入库）；
    - `getLinkContent(link, captureAs)` — POST `/util/get-link`，agent 用来抓单页内容；
    - `convertAudioToWav(filename)` — POST `/util/convert-audio-to-wav`，调 collector 的 ffmpeg；
    - `forwardExtensionRequest({endpoint, method, body})` — 给"connector"类扩展用的通用透传，15 分钟超时。
  - **端口选择**：`CollectorApi.getCollectorPort()` 静态方法读 `COLLECTOR_PORT` 并校验合法整数（1~65535），fallback `8888`。
- **被谁调用**：documentEndpoints、workspaceEndpoints、SpeechToText/local-whisper（音频转码）、agent 的网页抓取技能、`endpoints/extensions/index.js` 所有 connector。
- **特别注意**：collector 监听 `0.0.0.0:8888` 但在 Docker 中端口不对外暴露；安全靠 `X-Integrity` 签名校验（见第 4 节）。

#### `utils/router/`
- **职责**：**Model Router 服务**（不是 Express 路由！），workspace 级别的"按消息自动选模型"的中央调度器。命名容易混淆。
- **关键文件**：
  - `index.js`（~25KB，唯一文件）— `ModelRouterService` 单例。两层缓存：
    1. **LLM 分类结果缓存**（`llmCache`）—— 避免每条消息都跑 LLM 分类器（默认 5 分钟 sticky 窗口，"no match" 用 30 秒短冷却）；
    2. **粘性路由**（`stickyRoutes`）—— 一旦命中规则就让模型"粘"在那个 workspace+user+thread 上，每次命中刷新 TTL。
  - **核心 API**：
    - `static getInstance()` — 取单例；
    - `resolveRouterForWorkspace(workspace)` — 读 `workspace.router_id` 对应的 ModelRouter 配置（带规则列表）；
    - `static gatherRoutingContext({workspace, user, thread, message, ...})` — 一次性把 chatHistory、systemPrompt、pinnedDocs、parsedFiles、token 总数、消息总数收集齐，**避免下游重复查 DB**；
    - `evaluateCalculatedRules(rules, context)` — 走确定性规则（`promptContent contains "x"`、`conversationTokenCount > 8000`、`currentHour between 9,17`、`hasImageAttachment eq "true"` 等）；
    - `evaluateLLMRules(cacheKey, rules, context, router, stickyMs)` — 把 LLM 分类规则批量交给 `router-classifier` 插件；
    - `static resetForWorkspace(workspace, user, thread)` — 新对话或规则改动后清缓存；
    - `shouldNotify(key, route)` — 决定是否向前端推"模型已切换"通知（首次走 fallback 不通知，规则命中或模型变化才通知）。
- **被谁调用**：`utils/chats/` 下的 stream/openAiChat 等，在选 provider 前调用。
- **特别注意**：这个目录跟 Express Router 完全无关。命名就是 confusing。

#### `utils/middleware/`
- **职责**：**路由级**中间件（按需挂载到某条具体路由），与全局 `server/middleware/` 区分见 第 1.3 节。
- **关键文件**（按用途分组）：

  - **鉴权类**：
    - `validatedRequest.js` — 通用鉴权入口。多用户模式走 `validateMultiUserRequest`（JWT → User.get → 查 suspended → 注入 `response.locals.user`）；单用户模式校验 JWT 里的 `p` 字段（用 EncryptionManager 解密后 bcrypt 比对 AUTH_TOKEN）。
    - `validApiKey.js` — API 路由用，校验 `Authorization: Bearer <apiKey>` 是否能查到 `ApiKey` 记录。
    - `validBrowserExtensionApiKey.js` — 浏览器插件专用 API key 校验，挂 `response.locals.apiKey` 和 `user`。
    - `multiUserProtected.js` — 定义 `ROLES = {all, admin, manager, default}`、`strictMultiUserRoleValid([roles])`（必须多用户模式 + 角色匹配）、`flexUserRoleValid([roles])`（单用户模式直接放行）、`isSingleUserMode`、`isMultiUserSetup`。
    - `simpleSSOEnabled.js` — 校验 `SIMPLE_SSO_ENABLED` ENV，控制临时 token 的签发。

  - **资源解析类**：
    - `validWorkspace.js` — `validWorkspaceSlug`（拉 workspace 注入 `locals.workspace`）、`validWorkspaceAndThreadSlug`（顺带拉 thread）。

  - **特性开关类**：
    - `featureFlagEnabled.js` — 工厂函数 `featureFlagEnabled("some_label")`，从 SystemSettings 读对应 label 的 value 是否 `enabled`。
    - `chatHistoryViewable.js` — 若设了 `DISABLE_VIEW_CHAT_HISTORY` ENV → 422。
    - `workspaceDeletionProtection.js` — 若设了 `WORKSPACE_DELETION_PROTECTION` ENV → 403，给托管商防误删。
    - `communityHubDownloadsEnabled.js` — Hub bundle 下载默认禁用（防恶意导入），`COMMUNITY_HUB_BUNDLE_DOWNLOADS_ENABLED=allow_all` 才放未验证项。
    - `isSupportedRepoProviders.js` — 校验 `:repo_platform` URL 段是不是 `github`/`gitlab`。

  - **embed 专用**：
    - `embedMiddleware.js` — 公网嵌入式聊天三件套：`validEmbedConfig`（按 uuid 拉 embed 配置）、`setConnectionMeta`（记 host/ip）、`canRespond`（白名单 hostname、sessionId 合法、chat_mode 合法、按天/按会话限流）。

- **被谁调用**：endpoints/*.js 下所有路由文件，几乎每条 router.xxx() 都至少挂 `validatedRequest` 或 `validApiKey`。

#### `utils/logger/`
- **职责**：覆盖 `console.log/error/info` 的单例日志器。
- **关键文件**：
  - `index.js` — `Logger` 单例。`NODE_ENV !== production` 时直接用原生 `console`；生产模式下创建 winston logger 并把 `console.log/error/info` 重定向到 winston，自动格式化 Error 的 stack 和对象的 JSON。输出格式：`[backend][origin] info: message`，含 ANSI 颜色。
- **被谁调用**：`server/index.js:5` 在所有 require 之前调用 `require("./utils/logger")()`。

#### `utils/database/`
- **职责**：**老的** SQLite custom ORM 迁移残留 + Telemetry boot 帮手。
- **关键文件**：
  - `index.js` — 三个函数：
    - `checkForMigrations(model, db)` — 老 SQLite 模型迁移工具（读 `model.migrations()` 数组按 `doif` 条件 ALTER TABLE）。**新代码已经全部用 Prisma，这个函数主要给历史用户向 Prisma 迁移时使用**。
    - `validateTablePragmas(force)` — dev 模式自动跑全表迁移；prod 必须 GET `/migrate` 才跑（避免 Docker 首次启动文件不存在导致 crash）。
    - `setupTelemetry()` — 跟 `utils/telemetry/index.js` 是**重复函数**（历史遗留），现在 boot 实际调的是 `utils/telemetry/`。
- **被谁调用**：`/api/migrate` 调 `validateTablePragmas(true)`；新代码请不要再依赖这里。

#### `utils/EncryptionManager/`
- **职责**：把任意字符串（LLM API key、密码 `p`、Telegram bot token 等）用 AES-256-CBC 加密/解密。**字段级加密**，落库前调用。
- **关键文件**：
  - `index.js` — `EncryptionManager` 类。算法 `aes-256-cbc`，每次加密生成随机 16 字节 IV，密文格式 `"<hex_ciphertext>:<hex_iv>"`。
    - **密钥派生**：`crypto.scryptSync(SIG_KEY, SIG_SALT, 32)`，两个 ENV 都是 32 字节随机 hex；首次启动若 ENV 不存在，自动生成并 `dumpENV()` 写回 `.env`。
    - `encrypt(plainText)` / `decrypt(encryptedString)` — 失败返回 `null`。
    - `xPayload` 字段是 `key.toString("base64")`，专门用来通过 `CommunicationKey.encrypt` 发给 collector，让 collector 也能解（两个进程不共享 ENV）。
- **被谁调用**：`validatedRequest`（解 JWT 里的 `p`）、`endpoints/system.js`（登录时加密 `p`）、`telegramBot/utils`（`encryptToken`/`decryptToken` bot token）、`collectorApi`（每个请求发 `X-Payload-Signer`）。
- **特别注意**：**SIG_KEY/SIG_SALT 一旦丢失，所有已加密字段都不可逆**。Docker 部署务必把 `.env` 挂到持久卷。

#### `utils/PasswordRecovery/`
- **职责**：多用户模式下"忘记密码"流程（生成恢复码 → 验证恢复码 → 颁发 resetToken → 改密码）。
- **关键文件**：
  - `index.js` — 三个纯函数：
    - `generateRecoveryCodes(userId)` — 生成 4 个 uuidv4 恢复码，bcrypt hash 后写入 `RecoveryCode` 表，返回明文给用户一次性展示，标记 `seen_recovery_codes=true`。
    - `recoverAccount(username, recoveryCodes[])` — 用户提交任意 2 个恢复码（自动去重 + uuid 合法性校验 + 取前 2 个），bcrypt 全表对比命中即创建 `PasswordResetToken`。
    - `resetPassword(token, newPassword, confirmPassword)` — 校验 token 未过期 → 走 `User.update` 触发 Joi 密码规则 → 删除所有 reset token 和恢复码（新码下次登录再生成）。
- **被谁调用**：`endpoints/system.js` 里 `/request-password-recovery`、`/recover-account`、`/reset-password` 三个公开路由。

#### `utils/PushNotifications/`
- **职责**：Web Push（PWA 桌面通知）服务封装。
- **关键文件**：
  - `index.js` — `PushNotifications` 单例 + 默认实例导出 `pushNotificationService`。
    - **VAPID 密钥**：启动时若 `storage/push-notifications/vapid-keys.json` 不存在则 `webpush.generateVAPIDKeys()` 生成并落盘；公钥通过 `publicVapidKey` getter 暴露给前端做 `subscribe`。
    - **订阅持久化**：单用户模式存 `storage/push-notifications/primary-subscription.json`；多用户模式存 `User.web_push_subscription_config` 字段（JSON 字符串）。`loadSubscriptions()` 启动时把所有订阅拉进 `#subscriptions` Map。
    - `registerSubscription(user, subscription)` — 注册或覆盖订阅；
    - `sendNotification({to, payload})` — `to="primary"` 单用户、`to=<userId>` 多用户，payload 结构对齐 `ServiceWorkerRegistration.showNotification#options`（title/body/data.onClickUrl/actions/image）。
- **被谁调用**：`endpoints/webPush.js`（注册订阅、发测试通知）、后台 BackgroundWorker（任务完成通知）。
- **特别注意**：单例 + 全局状态，`PushNotifications.instance` 在文件 `require` 时就 `new PushNotifications()`。

#### `utils/telegramBot/`
- **职责**：把 AnythingLLM 工作区接到 Telegram bot，让用户在 TG 里跟 workspace 聊天、切换 workspace/model、调 agent。
- **关键文件**：
  - `index.js`（~26KB）— `TelegramBotService` 单例。生命周期：
    - `start(config)` — 拉起 `node-telegram-bot-api`，先 `clearPendingUpdates`（只保留每个 chat 最后一条消息，防止重启堆积）再 `startPolling`；恢复每个用户上次的 workspace/thread。
    - `stop()` / `static bootIfActive()` — 启动期由 boot 调用，读 `ExternalCommunicationConnector` 表的 telegram 配置判断是否启动。
    - 内部状态：`#chatState`、`#pendingPairings`（最多 10 个，LIFO 淘汰）、`#activeWorkers`（每个 chat 可中断的 agent 任务）、`#pendingToolApprovals`。
    - 网络错误指数退避：最多 10 次，1s → 5min。
  - `constants.js` — `STREAM_EDIT_INTERVAL=1200ms`（避 TG 限流）、`MAX_MSG_LEN=4000`（TG 单消息 4096 上限留余量）、`CURSOR_CHAR="▍"`（流式响应的光标）。
  - `chat/agent.js` + `chat/stream.js` — 把 TG 消息转成 workspace 的 agent 调用 / 流式聊天，做消息分段（>4000 字符自动拆条）、Markdown→HTML 转换、tool approval 等。
  - `utils/index.js` — `editMessage`/`upsertMessage`/`sendBatchedMessages`/`sendFormattedMessage`/`encryptToken`/`decryptToken`/`resolveWorkspaceProvider`。**`encryptToken` 加 `enc:` 前缀，老明文 token 不带前缀直接返回**（向后兼容）。
  - `utils/verification.js` — 6 位数字配对码生成、`isVerified`/`sendPairingRequest`/`approveUser`/`denyUser`/`revokeUser`，pending 配对队列上限 10。
  - `utils/messageQueue.js` — 通用 `MessageQueue`：按 key（chatId）串行化，不同 key 并行；其他 connector（Discord/Slack）也可以复用。
  - `utils/format.js` / `utils/media.js` — Markdown → TG HTML 转换、下载 TG 文件、Whisper 转写、photo→attachment。
  - `utils/commands/index.js` + `utils/commands/handlers/*` — 10 个斜杠命令：`/start`、`/switch`、`/model`、`/new`、`/history [N]`、`/status`、`/reset`、`/help`、`/proof`、`/abort`。
  - `utils/navigation/index.js` + `utils/navigation/callbacks/*` — inline keyboard 回调路由（切 workspace、切 model 等）。
- **被谁调用**：`endpoints/telegram.js`（配置/审批 API）、`utils/boot/index.js`（启动期 `bootIfActive`）。

#### `utils/comKey/`
- **职责**：生成/使用 RSA 密钥对，对发往 collector 的请求做"签名 + 加密"。**与 EncryptionManager 不同**：EncryptionManager 是对称加密落库用，comKey 是非对称签名/加密 IPC 用。
- **关键文件**：
  - `index.js`（唯一文件）— `CommunicationKey` 类：
    - 密钥位置：dev 模式 `server/storage/comkey/`，prod 模式 `$STORAGE_DIR/comkey/`，文件名 `ipc-priv.pem` + `ipc-pub.pem`。
    - `new CommunicationKey(generate=true)` — **每次 server 启动**都强制 `#generate()` 生成新的 2048 位 RSA 密钥对覆盖旧文件。所以 collector 必须能读到 server 写出的 pub key（共享 storage 卷）。
    - `sign(textData)` — `crypto.sign("RSA-SHA256", data, privKey)` 返回 hex；用于 `X-Integrity` header。
    - `encrypt(textData)` — `crypto.privateEncrypt(privKey, data)` 返回 base64；用于 `X-Payload-Signer` header（携带 EncryptionManager.xPayload，让 collector 解出对称密钥来还原 LLM API key 等加密字段）。
- **被谁调用**：`utils/boot/index.js`（启动期 `new CommunicationKey(true)`）、`utils/collectorApi/index.js`（`new CommunicationKey()` 不传 generate=false，只读已生成的 priv key）。
- **特别注意**：
  - **每次重启 key 都会滚动**，所以 collector 进程也必须重启（compose 同时拉两个就 OK）。
  - 防御场景：用户上传含 `<script>` 重定向到 `localhost:8888` 的网页时，未签名的请求会被 collector 拒绝（防 SSRF）。

#### `utils/prisma/`
- **职责**：Prisma 客户端单例 + 一份给开发者的 README。
- **关键文件**：
  - `index.js` — `module.exports = new PrismaClient({ log: ["error","info","warn"] })`，**全后端唯一一份 Prisma 实例**。
  - `PRISMA.md` — `yarn prisma:setup/generate/migrate/seed`、`yarn sqlite:migrate`（旧用户迁移）等脚本说明。
- **被谁调用**：`server/models/*.js` 全部，`const prisma = require("../utils/prisma")` 是标配。
- **特别注意**：**不要**跟 `server/prisma/`（Prisma schema 定义和 migration 文件目录）混淆 —— 那是 Prisma CLI 工作目录，这里是 Node.js 代码侧的客户端封装。

---

## 3. 启动期副作用一览

按 `server/index.js` 实际执行顺序：

| 顺序 | 触发位置 | 函数 | 副作用 |
|---|---|---|---|
| 1 | `server/index.js:5` | `require("./utils/logger")()` | 替换全局 `console.log/error/info`（仅 prod） |
| 2 | `server/index.js:6` | `require("./utils/boot/patchSdkTimeouts")()` | 修改 undici 全局 dispatcher + monkey-patch OpenAI/Anthropic SDK 的 `buildRequest`/`makeRequest` |
| 3 | `bootSSL` 或 `bootHTTP` 回调内 | `markOnboarded()` | 若是老用户（看 ENV）则把 SystemSettings 的 onboarding 标成完成 |
| 4 | 同上 | `setupTelemetry()` | 找/建匿名 telemetry_id，发 `server_boot` 事件（dev 静默） |
| 5 | 同上 | `new CommunicationKey(true)` | **删除并重新生成** `storage/comkey/ipc-priv.pem` + `ipc-pub.pem` |
| 6 | 同上 | `new EncryptionManager()` | 若 `SIG_KEY/SIG_SALT` ENV 不存在则随机生成并 `dumpENV()` 写回 `.env` |
| 7 | 同上 | `new BackgroundService().boot()` | 启动 bree.js 调度器（不在本篇范围，详见 05 篇） |
| 8 | 同上 | `eagerLoadContextWindows()` | 对 lmstudio/ollama/foundry/cerebras 预拉 context window |
| 9 | 同上 | `PushNotifications.setupPushNotificationService()` | 若无 `vapid-keys.json` → 生成；从 DB/文件加载所有 subscription 进内存 |
| 10 | 同上 | `TelegramBotService.bootIfActive()` | 若 DB 里有 enabled 的 telegram 配置 → `startPolling` |
| 11 | 注册 SIGINT/SIGUSR2 处理 | `catchSigTerms()` | 优雅关闭时 flush PostHog |

副作用最重的两步是 **5**（RSA 密钥滚动 → 必须让 collector 看到新 pub key）和 **6**（首次启动自动写 `.env`，要保证文件系统可写）。

---

## 4. 加密体系图

AnythingLLM 同时有 **3 套加密机制**，各管一摊，新人最容易搞混：

```
┌────────────────────────────────────────────────────────────────────┐
│  ① JWT_SECRET（jsonwebtoken）                                       │
│     - utils/http/makeJWT / decodeJWT                                │
│     - 单用户登录: JWT.payload.p = EncryptionMgr.encrypt(AUTH_TOKEN) │
│     - 多用户登录: JWT.payload.id = User.id                          │
│     - 仅做会话票据，跟数据库字段加密无关                            │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│  ② EncryptionManager（AES-256-CBC，字段级，对称）                   │
│     - 算法: aes-256-cbc                                             │
│     - 密钥: scryptSync(SIG_KEY, SIG_SALT, 32)                       │
│     - 密文: "<hex_cipher>:<hex_iv>"  (每次加密随机 16B IV)          │
│     - 用途: LLM API key 落库、JWT 里的 `p` 字段、TG bot token       │
│     - 密钥来源:                                                     │
│         - ENV: SIG_KEY (32B hex) + SIG_SALT (32B hex)               │
│         - 首次启动若缺失 → crypto.randomBytes(32) 生成 + dumpENV()  │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│  ③ CommunicationKey（RSA-2048，进程间，非对称）                     │
│     - 密钥对: storage/comkey/ipc-priv.pem + ipc-pub.pem             │
│     - 每次 server 启动强制重新生成（key rolling）                   │
│     - 仅 server 持有 priv，collector 持有 pub                       │
│     - 用途: collector RPC 的 X-Integrity（RSA-SHA256 签名）         │
│            + X-Payload-Signer（privateEncrypt 包住对称 key）        │
└────────────────────────────────────────────────────────────────────┘
```

### 4.1 LLM API key 落库的完整链路

以"用户在 Settings 里把 OpenAI key 改成 `sk-xxx`"为例：

```
[前端 Settings 页]
   │  PUT /api/system/update-env  body={OpenAiKey: "sk-xxx"}
   ▼
[server/endpoints/system.js]
   │  调 updateENV(body)
   ▼
[server/utils/helpers/updateENV.js]
   │  按 KEY_MAPPING.OpenAiKey 把 process.env.OPEN_AI_KEY = "sk-xxx"
   │  prod 模式触发 dumpENV() 写回 .env
   ▼
[落到 .env 文件]  OPEN_AI_KEY='sk-xxx'   (注意: 明文，靠文件系统权限保护)
```

**注意**：LLM API key 当前是明文落在 `.env`，不是加密落库。真正用到 EncryptionManager 的是：
- 单用户密码模式的 JWT `p` 字段（`server/endpoints/system.js:330`）；
- Telegram bot token（`utils/telegramBot/utils/index.js` 的 `encryptToken`，前缀 `enc:`，存 `ExternalCommunicationConnector` 表）。

### 4.2 server → collector 请求签名

每次 `CollectorApi.processDocument(filename)` 实际发送的 HTTP 请求：

```http
POST http://0.0.0.0:8888/process
Content-Type: application/json
X-Integrity:      <hex>  ← comkey.sign(JSON.stringify(body))   防伪造
X-Payload-Signer: <b64>  ← comkey.encrypt(EncryptionMgr.xPayload)  让 collector 解密字段
Body: {"filename":"foo.pdf","metadata":{...},"options":{"openAiKey":"sk-xxx",...}}
```

collector 侧（`collector/utils/comKey/`，同名异地实现）：
1. 拿 `ipc-pub.pem` 验证 `X-Integrity` 签名 → 失败 → 403；
2. `privateDecrypt`（其实用 publicDecrypt，因为 server 用 privateEncrypt）解出 EncryptionManager 的 base64 key；
3. 用解出的 key 还原 body 里被加密过的字段（当前主要是配置类字段）。

---

## 5. Telemetry 字段表

### 5.1 上报机制

- **上报客户端**：PostHog Node SDK，硬编码 write-only 公钥 `phc_9qu7QLpV8L84P3vFmEiZxL020t2EqIubP7HHHxrSsqS`（`server/models/telemetry.js:11`）。
- **匿名 ID**：`SystemSettings` 表 `telemetry_id` 字段，首次启动生成 UUIDv4，不含任何 PII。
- **去抖（debounce）**：`Telemetry.debounced` Map 内置冷却时间，避免刷屏：
  - `sent_chat` / `agent_chat_*` / `agent_tool_call`：30 分钟
  - `document_uploaded` / `documents_embedded_in_workspace` / `link_uploaded` / `raw_document_uploaded` / `document_parsed` / `agent_generated_file_downloaded`：30 秒
- **dev 模式**：`stubDevelopmentEvents=true` → 完全不发，只在控制台打 `[TELEMETRY STUBBED]`。
- **runtime 字段**：自动注入 `runtime: "docker"|"production"|"other"`。

### 5.2 已知上报事件（grep `Telemetry.sendTelemetry` 全表）

| 事件名 | 触发点 | 携带字段 |
|---|---|---|
| `server_boot` | `utils/telemetry/index.js:27` | `commit`（git hash）|
| `sent_chat` | `endpoints/chat.js`、`endpoints/api/workspace/*`、`endpoints/api/openai/index.js`、`endpoints/api/workspaceThread/index.js` | `LLMSelection`、`Embedder`、`VectorDbSelection`、`multiUserMode` 等 |
| `embed_sent_chat` | `endpoints/embed/index.js:47` | 同上 |
| `agent_chat_started` | `endpoints/agentWebsocket.js`、`utils/chats/apiChatHandler.js` | provider 信息 |
| `agent_chat_sent` | `utils/agents/aibitat/plugins/websocket.js`、`http-socket.js` | — |
| `agent_tool_call` | `utils/agents/aibitat/index.js` | `tool: <name>`（silent=true 不打 console） |
| `agent_flow_created` / `agent_flow_execution_started` | `endpoints/agentFlows.js`、`utils/agentFlows/executor.js` | — |
| `agent_generated_file_downloaded` | `endpoints/agentFileServer.js`、`endpoints/api/document/index.js` | — |
| `document_uploaded` / `link_uploaded` / `raw_document_uploaded` | `endpoints/workspaces.js`、`endpoints/api/document/index.js` | — |
| `documents_embedded_in_workspace` / `document_embedded` | `models/documents.js`、`jobs/embedding-worker.js`、`endpoints/workspacesParsedFiles.js` | embedder 信息 |
| `document_watched` / `document_unwatched` | `models/documentSyncQueue.js` | — |
| `workspace_created` / `workspace_prompt_changed` | `endpoints/api/workspace/index.js`、`models/workspace.js` | — |
| `workspace_thread_created` | `endpoints/api/workspaceThread/index.js` | — |
| `login_event` | `endpoints/system.js:322` | `multiUserMode: false` |
| `enabled_multi_user_mode` / `onboarding_complete` | `endpoints/system.js`、`models/systemSettings.js` | — |
| `extension_invoked` | `endpoints/extensions/index.js` | 各 connector 名 |
| `browser_extension_embed_content` / `browser_extension_upload_content` | `endpoints/browserExtension.js` | — |
| `community_hub_import` | `endpoints/communityHub.js` | bundle 类型 |
| `model_router_created` / `model_router_rule_created` | `endpoints/modelRouter.js` | — |
| `telegram_bot_connected` | `endpoints/telegram.js:149` | — |
| `scheduled_job_created` | `endpoints/scheduledJobs.js` | — |
| `experimental_feature_enabled` | `endpoints/experimental/liveSync.js` | feature 名 |
| `telemetry_disabled` | `utils/helpers/updateENV.js:564` | — |

### 5.3 如何禁用

在 `.env` 设：

```
DISABLE_TELEMETRY=true
```

启动时会打 `[TELEMETRY DISABLED]`，`Telemetry.client()` 返回 `null`，所有 `sendTelemetry` 调用静默 return。

---

## 6. 新人快速导航表

| 我想做什么 | 应该看 |
|---|---|
| 加一个新的启动期任务 | `server/utils/boot/index.js` 的 `bootHTTP`/`bootSSL` 回调（按顺序插入新的 `await xxx()`） |
| 排查 collector 调不通 | `server/utils/comKey/index.js`（密钥生成）+ `server/utils/collectorApi/index.js`（签名拼装）+ collector 侧的 `collector/utils/comKey/` |
| 新增一种 LLM API key 加密落库 | `server/utils/EncryptionManager/index.js`（`encrypt`/`decrypt`），改 endpoints 写入前调一下 |
| 给一条路由加角色鉴权 | `server/utils/middleware/multiUserProtected.js` 的 `strictMultiUserRoleValid([ROLES.admin])` |
| 加一个新的特性开关 ENV | `server/utils/middleware/featureFlagEnabled.js`（基于 SystemSettings）或参考 `chatHistoryViewable.js`（基于 process.env） |
| 上报一个新的 Telemetry 事件 | `await Telemetry.sendTelemetry("my_event", {prop: val})`；高频事件加进 `server/models/telemetry.js` 的 `debounced` map |
| 改 PWA 标题/图标 | `server/utils/boot/MetaGenerator.js`，改完调 `MetaGenerator.instance.clearConfig()` |
| 处理文件上传 | `server/utils/files/multer.js` 选合适的 `handleXxxUpload`；务必经过 `normalizePath` + `isWithin` |
| 缓存已 embed 的 chunk | `server/utils/files/index.js` 的 `storeVectorResult` / `cachedVectorInformation`（key 是 `uuidv5(filename, URL)`） |
| 加 Telegram 命令 | `server/utils/telegramBot/utils/commands/index.js` 加一条 `BOT_COMMANDS`，对应 handler 放 `commands/handlers/` 下 |
| 发 Web 推送通知 | `pushNotificationService.sendNotification({to, payload})`（`utils/PushNotifications/index.js`） |
| 改密码恢复策略（如恢复码数量） | `server/utils/PasswordRecovery/index.js` 改 `for (let i = 0; i < 4; i++)` |
| 接入新的向量库 | 用 `getVectorDbClass()`，去 `server/utils/helpers/index.js` 加 case；vector 实现在 `vectorDbProviders/`（不在本篇） |
| Token 计数/截断 | `new TokenManager(model).countFromString(text)`（`utils/helpers/tiktoken.js`） |
| 全局模糊搜索 workspace/thread | `searchWorkspaceAndThreads(searchTerm, user)`（`utils/helpers/search.js`） |
| 在路由级中间件里拿当前 user | `response.locals.user`（由 `validatedRequest` 多用户分支注入），或主动调 `userFromSession(req, res)` |
| 改 SDK fetch 超时 | 设 ENV `ANYTHINGLLM_FETCH_TIMEOUT=900000`（毫秒）；逻辑在 `utils/boot/patchSdkTimeouts.js` |
| 自动审批某个 agent skill | 设 ENV `AGENT_AUTO_APPROVED_SKILLS=skillA,skillB`（或 `<all>`）；逻辑在 `utils/helpers/agents.js` |
| 操作 Prisma | `const prisma = require("../utils/prisma")`；schema 在 `server/prisma/schema.prisma`（不是 `utils/prisma/`） |
