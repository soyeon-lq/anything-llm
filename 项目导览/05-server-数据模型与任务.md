# 05 · server 数据模型层与后台任务

> 范围：`F:/git仓库/anything-llm/server/` 下的 `prisma/`、`models/`、`jobs/`、`swagger/`、`__tests__/`。
> 本卷描述 AnythingLLM 服务端的"数据底座 + 后台维护"层 —— 表结构、仓储门面、Bree 调度的定时/常驻任务、对外 OpenAPI 文档与单元测试。

---

## 1. 模块总览

AnythingLLM 服务端的数据流栈分三层：

1. **`prisma/schema.prisma`** —— 唯一的"模式真源"（Schema of Record）。所有表结构、关系、索引在这里定义。
2. **`server/models/`** —— 35 个仓储类（Repository-style facade），每个文件对应一张或一组表，封装 Prisma 调用，处理校验、加密、JSON 序列化等业务逻辑。endpoints 层只调 `models/`，不直接动 Prisma。
3. **`server/jobs/`** —— 7 个后台脚本，由 `utils/BackgroundWorkers/`（基于 `@mintplex-labs/bree`）拉起，用 `child_process` 隔离运行，负责定时清理、文档增量同步、嵌入计算、记忆抽取、定时任务执行、Telegram 消息处理。

**默认数据库**：SQLite，文件路径 `server/storage/anythingllm.db`（由 `schema.prisma` 第 13–16 行的 `datasource db { provider = "sqlite" url = "file:../storage/anythingllm.db" }` 决定）。schema 顶部留有注释，提示用户可改成 PostgreSQL。

**核心实体关系一句话**：`users`（用户）通过 `workspace_users` 多对多挂到 `workspaces`（工作区）；每个 workspace 拥有多个 `workspace_documents`（文档），文档通过 `docId` 关联 `document_vectors`（向量分块记录，向量本体在外部向量库）；用户与工作区的对话写入 `workspace_chats`，按 `workspace_threads` 分线程；插件式扩展（agent_invocations、embed_configs、memories、scheduled_jobs 等）都挂在 workspace 或 user 上。

---

## 2. Prisma schema 详解

文件：`F:/git仓库/anything-llm/server/prisma/schema.prisma`（488 行，**29 张表**）。按 schema 中出现顺序逐表说明。

### 2.1 核心表

#### Table: `api_keys`
- **作用**：开发者 API（`/api/v1/*`）使用的 Bearer Token。
- **关键字段**：
  - `id` Int PK
  - `name` String? — 可选标识名（2026-04 加入）
  - `secret` String? **@unique** — 实际的 API Key 字符串
  - `createdBy` Int? — 创建者 user_id（无 FK 关联，因 SQLite 限制）
  - `createdAt` / `lastUpdatedAt` DateTime
- **关系**：无 FK 关联（孤立表）
- **索引**：`secret` 唯一

#### Table: `workspace_documents`
- **作用**：把"已被 embed 进某个工作区"的文档元数据登记下来，作为 vector store 与本地 `storage/documents/*.json` 文件之间的桥梁。
- **关键字段**：
  - `docId` String **@unique** — UUID，写入向量库时也用这个 ID
  - `filename` String — 原始文件名
  - `docpath` String — 在 `storage/documents/` 下的相对路径
  - `workspaceId` Int — 所属工作区
  - `metadata` String? — JSON 字符串，存 source/chunkSource 等
  - `pinned` Boolean? — 强制注入到上下文（不依赖向量召回）
  - `watched` Boolean? — 是否启用增量同步
- **关系**：N:1 `workspaces`；1:1 `document_sync_queues`（若被 watch）

#### Table: `invites`
- **作用**：多用户模式下的邀请码。
- **关键字段**：`code` @unique、`status`（pending/claimed）、`claimedBy`、`workspaceIds`（JSON 字符串数组）、`createdBy`
- **关系**：无 FK

#### Table: `system_settings`
- **作用**：键值对配置仓库（multi_user_mode、logo_filename、telemetry_id、LLM 默认 provider 等都塞这里）。
- **关键字段**：`label` String @unique、`value` String?
- **关系**：无 FK
- **说明**：`models/systemSettings.js` 大量动态读写本表，多用户开关、自动记忆开关、agent 白名单都靠它。

#### Table: `users`
- **作用**：多用户模式下的账号。
- **关键字段**：
  - `username` String? @unique
  - `password` String — bcrypt 哈希后存储
  - `role` String — `"default" | "admin" | "manager"`，默认 `"default"`
  - `suspended` Int — 0/1
  - `pfpFilename` String? — 头像路径
  - `seen_recovery_codes` Boolean?
  - `dailyMessageLimit` Int? — 普通用户的每日对话上限
  - `bio` String?
  - `web_push_subscription_config` String? — JSON，PWA 推送订阅
- **关系**：1:N 几乎所有"用户上下文"表（chats、threads、agent_invocations、embed_configs、recovery_codes、password_reset_tokens、slash_command_presets、browser_extension_api_keys、temporary_auth_tokens、system_prompt_variables、prompt_history、desktop_mobile_devices、workspace_parsed_files、memories）；多对多 `workspaces` via `workspace_users`

#### Table: `recovery_codes`
- **作用**：账号恢复码（首次登录生成 N 条 bcrypt 哈希，丢失密码时凭码重置）。
- **关键字段**：`user_id`、`code_hash`
- **关系**：N:1 `users`（onDelete: Cascade）
- **索引**：`user_id`

#### Table: `password_reset_tokens`
- **作用**：忘记密码邮件链接里的临时 token。
- **关键字段**：`token` @unique、`expiresAt`
- **关系**：N:1 `users`（Cascade）
- **索引**：`user_id`

#### Table: `document_vectors`
- **作用**：记录某 docId 在外部向量库里产生了哪些 vectorId（用于精准删除分块）。
- **关键字段**：`docId` String、`vectorId` String
- **关系**：无 FK（手工通过 docId 关联 `workspace_documents`）

#### Table: `workspaces`
- **作用**：工作区主表 —— RAG 应用最核心的"项目/会话域"。
- **关键字段**：
  - `name` / `slug` (@unique) — slug 用于路由
  - `vectorTag` String? — 向量库 namespace
  - `openAiPrompt` String? — 工作区系统提示词
  - `openAiTemp` Float?、`openAiHistory` Int default 20 — 温度 / 历史回合数
  - `similarityThreshold` Float default 0.25
  - `chatProvider` / `chatModel` String? — 该工作区聊天用的 LLM
  - `agentProvider` / `agentModel` String? — Agent 用的 LLM
  - `topN` Int default 4 — 召回 chunks 数
  - `chatMode` String default "chat" — `chat | query | automatic`
  - `vectorSearchMode` String default "default"
  - `queryRefusalResponse` String? — query 模式找不到内容时的固定回复
  - `pfpFilename` String?
  - `router_id` Int? — 关联 `model_routers`（手动 FK，避免 SQLite 全表迁移）
- **关系**：1:N 大量子表（documents、suggested_messages、embed_configs、threads、agent_invocations、prompt_history、parsed_files、memories）；多对多 `users` via `workspace_users`

#### Table: `workspace_threads`
- **作用**：工作区下的"对话分支"（侧边栏多开聊天用）。
- **关键字段**：`name`、`slug` (@unique)、`workspace_id`、`user_id`
- **关系**：N:1 `workspaces`、N:1 `users`（都 Cascade）；1:N `workspace_parsed_files`
- **索引**：`workspace_id`、`user_id`

#### Table: `workspace_suggested_messages`
- **作用**：工作区首屏推荐的快捷提问按钮。
- **关键字段**：`workspaceId`、`heading`、`message`
- **关系**：N:1 `workspaces`（Cascade）
- **索引**：`workspaceId`

#### Table: `workspace_chats`
- **作用**：聊天历史的主表（每行 = 一条 user prompt + 一条 assistant response）。
- **关键字段**：
  - `prompt` String、`response` String（JSON 字符串：`{text, sources, type, ...}`）
  - `include` Boolean default true — 是否纳入历史窗口（`/reset` 会把旧记录置 false 而非删除）
  - `user_id` Int?、`thread_id` Int?（无 FK，避免迁移）
  - `api_session_id` String? — 开发者 API 模式下的会话隔离 ID
  - `feedbackScore` Boolean? — 用户点的赞/踩
  - `memoryProcessed` Boolean? @map("memory_processed") — 是否已被 extract-memories 处理过
- **关系**：N:1 `users`（Cascade）
- **注意**：thread/workspace 不做 FK，避免 SQLite ALTER 全表重建。

#### Table: `workspace_agent_invocations`
- **作用**：一次 `@agent` 调用的元数据（websocket session 持续状态）。
- **关键字段**：`uuid` @unique、`prompt`、`closed`、`workspace_id`、`user_id`、`thread_id`
- **关系**：N:1 `users`、`workspaces`（Cascade）
- **索引**：`uuid`

#### Table: `workspace_users`
- **作用**：用户—工作区多对多关联表。
- **关键字段**：`user_id`、`workspace_id`
- **关系**：N:1 双向 Cascade

#### Table: `cache_data`
- **作用**：通用 KV 缓存（带过期），主要给 LLM provider 模型列表、URL 抓取等用。
- **关键字段**：`name`、`data` String、`belongsTo` String?、`byId` Int?、`expiresAt` DateTime?
- **关系**：无 FK

#### Table: `embed_configs`
- **作用**：可嵌入到第三方网站的聊天小部件配置。
- **关键字段**：`uuid` @unique、`enabled`、`chat_mode`、`allowlist_domains`、`allow_*_override`（model/temperature/prompt 覆盖开关）、`max_chats_per_day` / `_per_session`、`message_limit`、`workspace_id`、`createdBy`、`usersId`
- **关系**：N:1 `workspaces`（Cascade）、N:1 `users`（Set Null）；1:N `embed_chats`

#### Table: `embed_chats`
- **作用**：网页嵌入小部件的对话历史。
- **关键字段**：`prompt`、`response`、`session_id`、`include`、`connection_information`（IP/UA）、`embed_id`、`usersId`
- **关系**：N:1 `embed_configs`（Cascade）、N:1 `users`

#### Table: `event_logs`
- **作用**：系统审计日志（user_created、workspace_deleted 等）。
- **关键字段**：`event`、`metadata`（JSON）、`userId`、`occurredAt`
- **关系**：无 FK
- **索引**：`event`

#### Table: `slash_command_presets`
- **作用**：用户自定义 `/xxx` 快捷提示词。
- **关键字段**：`command`、`prompt`、`description`、`uid`（0 表示系统级）、`userId`
- **关系**：N:1 `users`（Cascade）
- **唯一约束**：`@@unique([uid, command])`

#### Table: `document_sync_queues`
- **作用**：被标记 `watched` 的文档进入此队列，定时重新抓取。
- **关键字段**：`staleAfterMs` Int default 604800000（7 天）、`nextSyncAt`、`lastSyncedAt`、`workspaceDocId` Int @unique
- **关系**：1:1 `workspace_documents`（Cascade）；1:N `document_sync_executions`

#### Table: `document_sync_executions`
- **作用**：document_sync_queues 每次执行的结果日志。
- **关键字段**：`queueId`、`status`（"unknown"/"exited"/"failed"/"success"）、`result`（JSON）
- **关系**：N:1 `document_sync_queues`（Cascade）

#### Table: `browser_extension_api_keys`
- **作用**：浏览器扩展用的 `brx-***` API Key。
- **关键字段**：`key` @unique、`user_id`
- **关系**：N:1 `users`（Cascade）
- **索引**：`user_id`

#### Table: `temporary_auth_tokens`
- **作用**：SSO 单次登录用临时 token（`/sso/login?token=...`）。
- **关键字段**：`token` @unique、`userId`、`expiresAt`
- **关系**：N:1 `users`（Cascade）
- **索引**：`token`、`userId`

#### Table: `system_prompt_variables`
- **作用**：可在系统提示词里用 `{name}` 引用的变量（系统/用户/动态）。
- **关键字段**：`key` @unique、`value`、`description`、`type`（"system"/"user"/"dynamic"，默认 "system"）、`userId`
- **关系**：N:1 `users`（Cascade）
- **索引**：`userId`

#### Table: `prompt_history`
- **作用**：工作区系统提示词的修改历史（审计/回滚）。
- **关键字段**：`workspaceId`、`prompt`、`modifiedBy`、`modifiedAt`
- **关系**：N:1 `workspaces`（Cascade）、N:1 `users`
- **索引**：`workspaceId`

#### Table: `desktop_mobile_devices`
- **作用**：手机 App 与 Desktop 配对管理。
- **关键字段**：`deviceOs`、`deviceName`、`token` @unique、`approved`、`userId`
- **关系**：N:1 `users`（Cascade）
- **索引**：`userId`

#### Table: `workspace_parsed_files`
- **作用**：用户在聊天里直接拖拽上传的"短期附件"（不进向量库）。
- **关键字段**：`filename` @unique、`workspaceId`、`userId`、`threadId`、`metadata`、`tokenCountEstimate`
- **关系**：N:1 `workspaces`、`users`、`workspace_threads`（均 Cascade）
- **索引**：`workspaceId`、`userId`

#### Table: `external_communication_connectors`
- **作用**：外部通讯渠道接入配置（目前只支持 Telegram，将来可加 Slack/Discord）。
- **关键字段**：`type` @unique（"telegram"）、`config` String default "{}"、`active`
- **关系**：无 FK

#### Table: `scheduled_jobs`
- **作用**：用户可在 UI 创建的"定时跑某个 prompt 的 agent"任务。
- **关键字段**：
  - `name`、`prompt`、`tools` String? (JSON 数组，null = 用全部启用的 agent skills)
  - `schedule` String — 标准 cron 表达式（UTC 解释）
  - `enabled` Boolean
  - `lastRunAt` / `nextRunAt` DateTime?
- **关系**：1:N `scheduled_job_runs`

#### Table: `scheduled_job_runs`
- **作用**：scheduled_jobs 每次触发的执行流水。
- **关键字段**：
  - `jobId`、`status`（"queued"/"running"/"completed"/"failed"/"timed_out"）
  - `result` String? — JSON 执行 trace（text、thoughts、toolCalls、outputs、metrics）
  - `error`、`startedAt`、`completedAt`、`readAt`（null = 用户未查看）
- **关系**：N:1 `scheduled_jobs`（Cascade）
- **索引**：`jobId`

#### Table: `memories`
- **作用**：自动从对话里抽出的"记住这个用户"的事实（如 "User's name is Tim"），下次对话自动注入提示词。
- **关键字段**：
  - `userId` @map("user_id")、`workspaceId` @map("workspace_id")
  - `scope` String default "workspace" —— "workspace"（项目级）或 "global"（用户级）
  - `content` String、`lastUsedAt`
- **关系**：N:1 `users`、`workspaces`（Cascade）
- **索引**：`[userId, workspaceId]`、`[userId, scope]`

#### Table: `model_routers`
- **作用**：定义一个"模型路由策略"（按规则把对话转给不同 LLM）。
- **关键字段**：`name` @unique、`fallback_provider`、`fallback_model`、`cooldown_seconds` default 30
- **关系**：1:N `model_router_rules`

#### Table: `model_router_rules`
- **作用**：路由器的具体规则。
- **关键字段**：
  - `router_id`、`enabled`、`priority`、`type`（"calculated" 或 "llm"）
  - `title`、`description`
  - `condition_logic` String?（"AND"/"OR"，仅 calculated）
  - `conditions` String?（JSON 数组：`[{property, comparator, value}]`，仅 calculated）
  - `route_provider`、`route_model`
- **关系**：N:1 `model_routers`（Cascade）
- **索引**：`[router_id, title]` 唯一、`[router_id]`、`[router_id, enabled, priority]`
- **注释提示**：`property` 须 ∈ `VALID_PROPERTIES`，`comparator` 须 ∈ `VALID_COMPARATORS`（详见 `models/modelRouterRule.js`）。

---

## 3. `models/` 仓储层

文件夹：`F:/git仓库/anything-llm/server/models/`（**35 个 .js 文件**）。所有仓储类都用纯对象 + 方法（不用 ES class），通过 `module.exports = { Xxx }` 暴露。

### 3.1 用户与权限

#### `models/user.js`
- **对应表**：`users`
- **关键方法**：`create()`（bcrypt 哈希密码 + username 正则校验）、`update()`（白名单字段 + 各字段验证）、`get()`/`_get()`（带过滤 vs 全字段）、`where()`、`canSendChat()`（检查 24h 内消息数 vs `dailyMessageLimit`）、`checkPasswordComplexity()`（joi-password-complexity）
- **特殊逻辑**：username 必须匹配 `/^[a-z][a-z0-9._@-]*$/`、2-32 字符；`filterFields()` 自动剥离 `password` 和 `web_push_subscription_config`，防止泄露；只有 admin 不受 `dailyMessageLimit` 限制。

#### `models/passwordRecovery.js`
- **对应表**：`recovery_codes`、`password_reset_tokens`
- **导出两个对象**：`RecoveryCode`（bcrypt 哈希恢复码，支持 createMany 事务批量创建）、`PasswordResetToken`（生成 UUID + 过期时间）
- **特殊逻辑**：恢复码用 bcrypt 单向哈希，验证时逐条 compare。

#### `models/invite.js`
- **对应表**：`invites`
- **关键方法**：`create()`（生成 uuid-apikey 邀请码）、`markClaimed()`、`workspaceIdsForInvite()`（解析 JSON）

#### `models/apiKeys.js`
- **对应表**：`api_keys`
- **关键方法**：`create()`（生成 uuid-apikey 格式 secret）、`getValidAPIKey()`、`update()`（仅允许改 `name`）

#### `models/browserExtensionApiKey.js`
- **对应表**：`browser_extension_api_keys`
- **关键方法**：`create()`（生成 `brx-***` 前缀的 key）、`validate()`、多用户模式下校验用户权限
- **特殊**：单用户模式不强制 user_id；多用户模式必须绑定用户。

#### `models/temporaryAuthToken.js`
- **对应表**：`temporary_auth_tokens`
- **关键方法**：`issue(userId)`（生成 `allm-tat-***` 前缀 token，6 分钟过期）、`validate(token)`（用即删，单次使用）

#### `models/mobileDevice.js`
- **对应表**：`desktop_mobile_devices` + 一个进程内 Map `TemporaryMobileDeviceRequests`
- **关键方法**：手机设备配对流程的两阶段：发起 JWT 请求 → 用户在桌面端审批 → 颁发持久 token

### 3.2 工作区与文档

#### `models/workspace.js`
- **对应表**：`workspaces`
- **关键方法**：`new()`（生成 slug，自动加 workspace_users 关系）、`update()`（白名单 + 各字段 validation 函数）、`get()`/`getWithUser()`、`delete()`（同时清理 vector store namespace）、`pfpFilepath()`、`resetWorkspaceChatModels()`
- **特殊逻辑**：`validations` 子对象对每个可写字段做类型/范围矫正（如 `similarityThreshold` 钳制到 0-1、`chatMode` 必须 ∈ `["chat","query","automatic"]`）；删除工作区会级联清理向量库。

#### `models/workspaceUsers.js`
- **对应表**：`workspace_users`
- **关键方法**：`createMany(userId, workspaceIds)` / `createManyUsers(userIds, workspaceId)`、`deleteForUser()`、`updateUser()`（diff 出新增/删除）

#### `models/documents.js`
- **对应表**：`workspace_documents` + `document_vectors`
- **关键方法**：`addDocuments(workspace, paths, userId)`（核心嵌入流程：读 `storage/documents/xxx.json` → 向量库 `addDocumentToNamespace` → 建 workspace_documents 行）、`removeDocuments()`、`parseDocumentTypeAndSource()`（从 `metadata.chunkSource` 解析 `link://`、`youtube://` 等前缀）、`forWorkspace()`
- **特殊**：通过 `parseDocumentTypeAndSource` 判断文档是否可 watch；调用 `EmbeddingWorkerManager.emitProgress()` 把进度 WebSocket 推给前端。

#### `models/vectors.js`
- **对应表**：`document_vectors`
- **关键方法**：`bulkInsert(records)`（事务批量插入）、`deleteForWorkspace()`、`where()`

#### `models/workspaceParsedFiles.js`
- **对应表**：`workspace_parsed_files`
- **关键方法**：`create()`、`destroy()`（同时删 `storage/direct-uploads/` 下物理文件）、`destroyForWorkspaceAndThread()`、`forThread()`
- **特殊**：处理"拖到聊天框临时附件"的整个生命周期，不进向量库，只随消息一次性传给 LLM。

#### `models/workspaceChats.js`
- **对应表**：`workspace_chats`
- **关键方法**：`new()`、`where()`（含分页）、`forWorkspaceByUser()`、`updateFeedbackScore()`、`markHistoryInvalid()`（`/reset` 时把 include 置 false）、`markMemoryProcessed(ids[])`、`count()`、`delete()`
- **特殊**：`response` 字段统一走 `safeJSONStringify`（处理循环引用、BigInt）。

#### `models/workspaceThread.js`
- **对应表**：`workspace_threads`
- **关键方法**：`new()`（自定义 slugify，替换 `+@!*.` 等危险字符为单词形式）、`get()`、`delete()`、`update()`、`upsertByUserAndWorkspace()`

#### `models/workspaceAgentInvocation.js`
- **对应表**：`workspace_agent_invocations`
- **关键方法**：`parseAgents(promptString)`（提取 `@agent` 标记）、`new()`、`close()`、`getWithWorkspace()`

#### `models/workspacesSuggestedMessages.js`
- **对应表**：`workspace_suggested_messages`
- **关键方法**：标准 CRUD + `saveAll(workspaceId, messages[])`（先清后插）

### 3.3 嵌入小部件

#### `models/embedConfig.js`
- **对应表**：`embed_configs`
- **关键方法**：`new(data, createdBy)`、`update()`（白名单字段）、`forWorkspace()`、`destroy()`
- **特殊**：`VALID_CHAT_MODE = ["chat","query"]`（不支持 automatic）

#### `models/embedChats.js`
- **对应表**：`embed_chats`
- **关键方法**：`new()`、`forEmbedByUser()`、`markHistoryInvalid()`、`count()`

### 3.4 通用基础设施

#### `models/systemSettings.js`（最大的文件，~750 行）
- **对应表**：`system_settings` + 大量 ENV 读取聚合
- **关键方法**：
  - `currentSettings()` — 返回前端用的完整设置对象（聚合 multi_user_mode、LLM provider、embedder 等）
  - `isMultiUserMode()`、`autoMemoriesEnabled()`
  - `saneDefaultSystemPrompt` — 默认系统提示词常量
  - `updateSettings(updates)`（带白名单 + validation）
  - `get(label)` / `getValueOrFallback()`
- **特殊**：自带 `mergeStringField` 工具；包含 `pgVector`、`nativeEmbedder` 等模块的初始化校验逻辑。

#### `models/cacheData.js`
- **对应表**：`cache_data`
- **关键方法**：`new()`、`get(clause)`、`delete()`、按 `belongsTo`/`byId` 命名空间隔离

#### `models/eventLogs.js`
- **对应表**：`event_logs`
- **关键方法**：`logEvent(event, metadata, userId)`（写入 + console 标记打印）、`getByEvent()`、`logsByUser()`

#### `models/telemetry.js`
- **对应表**：无（数据发到 PostHog）
- **关键方法**：`sendTelemetry(event, properties)`（带 30-min 防抖去重 `TelemetryCooldown`）、`findOrCreateId()`（首次启动写 `telemetry_id` 到 system_settings）
- **特殊**：内置 PostHog 写入 pubkey（write-only，只能写不能读），可通过 `DISABLE_TELEMETRY` 关闭。

#### `models/systemPromptVariables.js`
- **对应表**：`system_prompt_variables`
- **关键方法**：
  - `DEFAULT_VARIABLES` — 内置 `{time}`、`{date}`、`{user.name}`、`{workspace.name}` 等
  - `expandSystemPromptVariables(prompt, userId?, workspaceId?)` — 把 `{key}` 占位符替换为实际值
  - `upsertByKey()`、`getAllVariables(userId)`

#### `models/promptHistory.js`
- **对应表**：`prompt_history`
- **关键方法**：`new()`、`forWorkspace(workspaceId, limit, orderBy)`、`delete()`

#### `models/slashCommandsPresets.js`
- **对应表**：`slash_command_presets`
- **关键方法**：`formatCommand()`（自动加前缀 `/`、小写、替换非法字符）、`create()`、`getByUid()`、`update()`、`delete()`

#### `models/agentSkillWhitelist.js`
- **对应表**：无独立表，借 `system_settings` 存（label 形如 `user_${id}_whitelisted_agent_skills`）
- **关键方法**：`get(userId)` / `set(skillNames, userId)` —— 单用户用全局 label，多用户按 user_id 分桶

#### `models/communityHub.js`
- **对应表**：无（调用外部 API `hub.external.anythingllm.com`）
- **关键方法**：导入 community hub 发布的 system-prompt / agent-flow / slash-command 资源；`validateImportId()`、`importPrefix = "allm-community-id"`

### 3.5 文档同步

#### `models/documentSyncQueue.js`
- **对应表**：`document_sync_queues`
- **关键方法**：`enabled()`（读 `experimental_live_file_sync` 系统开关）、`watch(document)` / `unwatch(document)`、`staleDocumentQueues()`（找出到了 `nextSyncAt` 的）、`calcNextSync()`、`saveRun()`、`bootWorkers()`
- **特殊**：`validFileTypes` 限制为 `link/youtube/confluence/github/gitlab/drupalwiki`；`maxRepeatFailures = 5`，超过自动 unwatch。

#### `models/documentSyncRun.js`
- **对应表**：`document_sync_executions`
- **关键方法**：`save(queueId, status, result)`、`where()`
- **特殊**：`statuses = {unknown, exited, failed, success}`

### 3.6 模型路由

#### `models/modelRouter.js`
- **对应表**：`model_routers`
- **关键方法**：`create()`、`update()`、`get()`、`delete()`、`assignToWorkspace(workspaceId, routerId)`、字段 validations（name/description/fallback/cooldown 都有上限）

#### `models/modelRouterRule.js`
- **对应表**：`model_router_rules`
- **关键方法**：`create()`、`evaluate(rule, context)`（按 type 走 calculated 或 llm 分支）、`reorderRules()`、validations
- **特殊**：`VALID_PROPERTIES`（promptContent、conversationTokenCount、currentHour、hasImageAttachment 等）和 `VALID_COMPARATORS`（contains/matches/gt/lt/eq/between 等）写死，所有 calculated rules 的 condition 在这里求值。

### 3.7 定时任务

#### `models/scheduledJob.js`
- **对应表**：`scheduled_jobs`
- **关键方法**：`create({name, prompt, tools, schedule})`、`update()`、`isValidCron()`、`computeNextRunAt()`（用 `@breejs/later` 解析 cron）、`allEnabled()`、`recomputeNextRunAt(id)`、`updateRunTimestamps()`、`availableTools()`、`canActivate()`
- **特殊**：cron 一律按 UTC 解释（`later.date.UTC()`），前端负责本地→UTC 转换。

#### `models/scheduledJobRun.js`
- **对应表**：`scheduled_job_runs`
- **关键方法**：
  - `start(jobId)` — 原子事务"插入 queued 行"，已存在 in-flight 则返回 null（基于 DB 的去重锁）
  - `markRunning(id)` — queued → running
  - `complete(id, {result})` / `fail(id, {error})` / `timeout(id)` / `kill(id)`
  - `failIfNotTerminal(id, errorMsg)` — 父进程崩溃后兜底
  - `failOrphanedRuns()` — 启动时把所有 running/queued 但实际无活进程的标 failed
  - `continueInThread(runId)` — 把一次定时任务的结果作为对话起点，复制到 `workspace_chats`
- **特殊**：`nonTerminalStatuses = ["queued","running"]` 用于 dedup 判断。

### 3.8 记忆与外部通讯

#### `models/memory.js`
- **对应表**：`memories`
- **关键方法**：`GLOBAL_LIMIT = 5` / `WORKSPACE_LIMIT = 20`、`forUserWorkspace(userId, workspaceId)`、`globalForUser(userId)`、`applyExtractedMemories(userId, workspaceId, memories, globalSlots)`（处理 create/update/skip 三种 action）、`promote()`（workspace → global）、`delete()`
- **特殊**：与 `jobs/extract-memories.js` 配套；超限时拒绝新增。

#### `models/externalCommunicationConnector.js`
- **对应表**：`external_communication_connectors`
- **关键方法**：`get(type)` / `upsert(type, config)`、`setActive(type, active)`、`supportedTypes = ["telegram"]`
- **特殊**：`config` 字段统一 JSON 序列化，读时 `safeJsonParse`。

---

## 4. 关键迁移历史

文件夹：`F:/git仓库/anything-llm/server/prisma/migrations/`（**共 40 个迁移**，2023-09 至 2026-05）。按时间顺序挑出最具语义的：

| 迁移目录 | 变更 |
|---|---|
| `20230921191814_init` | 项目初始 schema —— api_keys、workspaces、workspace_documents、users 等核心表 |
| `20231101001441_init` | workspaces 加 `similarityThreshold` |
| `20231101195421_init` | 新增 `cache_data` 表 |
| `20231129012019_add` | users 加 `pfpFilename`（头像） |
| `20240202002020_init` | 新增 `embed_configs`（嵌入小部件支持） |
| `20240206211916_init` | 新增 `event_logs`（审计日志） |
| `20240208224848_init` | 新增 `workspace_threads`（对话分线程） |
| `20240210004405_init` | workspace_chats 加 `feedbackScore`（点赞点踩） |
| `20240216214639_init` | workspaces 加 `chatMode`（chat/query/automatic） |
| `20240405015034_init` | workspaces 加 `chatProvider`（按工作区指定 LLM） |
| `20240412183346_init` | workspaces 加 agent provider/model；新增 `workspace_agent_invocations` —— **Agent 框架接入** |
| `20240425004220_init` | 新增 `recovery_codes` 表 —— 多用户账号恢复 |
| `20240510032311_init` | 新增 `slash_command_presets`（自定义斜杠命令） |
| `20240618224346_init` | workspace_documents 加 `watched`；新增 `document_sync_queues` / `document_sync_executions` —— **文档自动同步** |
| `20240821215625_init` | workspace_chats 加 `api_session_id`（开发者 API 多会话隔离） |
| `20240824005054_init` | 新增 `browser_extension_api_keys`（浏览器扩展接入） |
| `20241003192954_init` | users 加 `dailyMessageLimit` |
| `20241029203722_init` | 新增 `temporary_auth_tokens`（SSO 临时登录） |
| `20250318154720_init` | 新增 `system_prompt_variables`（提示词变量） |
| `20250506214129_init` | 新增 `prompt_history`（系统提示词修改审计） |
| `20250725194841_init` | 新增 `desktop_mobile_devices`（移动端配对） |
| `20250808171557_init` | 新增 `workspace_parsed_files`（聊天附件） |
| `20260130040204_init` | users 加 `web_push_subscription_config`（PWA 推送） |
| `20260313192859_init` | **删除 `welcome_messages` 表**（feature 下线） |
| `20260319202916_init` | 新增 `external_communication_connectors`（Telegram 等） |
| `20260406120000_init` | api_keys 加 `name`（多 key 命名） |
| `20260423191158_init` | 新增 `scheduled_jobs` / `scheduled_job_runs` —— **定时任务功能** |
| `20260424013043_init` | workspace_chats 加 `memory_processed`；新增 `memories` —— **记忆功能** |
| `20260520160208_init` | workspaces 加 `router_id`；新增 `model_routers` / `model_router_rules` —— **模型路由功能** |

完整列表见目录，每一目录下都有一个 `migration.sql`，加上 `migration_lock.toml` 锁定 provider（sqlite）。

---

## 5. `prisma/seed.js`

文件：`F:/git仓库/anything-llm/server/prisma/seed.js`（32 行）。

**做什么**：仅塞 2 条 `system_settings` 初始记录（用 upsert 语义，已存在则跳过）：
- `multi_user_mode = "false"` — 默认单用户
- `logo_filename = "anything-llm.png"` — 默认 logo

**不创建**：admin 用户、默认工作区、默认 LLM provider 配置。这些都靠首次启动时通过前端引导走 setup wizard 来创建。

**触发方式**：`package.json` 里配 `"prisma": { "seed": "node prisma/seed.js" }`，`prisma migrate dev`/`prisma db seed` 时自动跑。

---

## 6. `jobs/` —— 后台任务

文件夹：`F:/git仓库/anything-llm/server/jobs/`（**7 个 .js + 1 个 helpers/**）。

### 6.1 调度器

调度由 `F:/git仓库/anything-llm/server/utils/BackgroundWorkers/index.js` 里的 `BackgroundService`（单例）实现，基于：
- **`@mintplex-labs/bree`** —— fork 的 Bree（worker / child_process 调度框架）
- **`@breejs/later`** —— cron 解析（UTC 模式）
- **`@ladjs/graceful`** —— 优雅关停
- **`p-queue`** —— 限制 scheduled_jobs 的全局并发（`SCHEDULED_JOB_MAX_CONCURRENT`，默认 1）

**启动入口**：`utils/boot/index.js` 在服务器启动时调 `new BackgroundService().boot()`。

**两类任务**：
1. **常驻 cron 任务**（Bree 直接管理）—— 见下表。
2. **定时用户任务**（`scheduled_jobs` 表）—— `BackgroundService` 自己用 `later.setInterval` 维护 cron 计时器，触发时把 jobId 塞进 `p-queue`，最终通过 `spawnWorker("run-scheduled-job.js")` 拉起 child_process。

| Job 文件 | 间隔 / 触发方式 | 用途 |
|---|---|---|
| `cleanup-orphan-documents.js` | **每 12h**，超时 1m | 删除 `storage/direct-uploads/` 下没有对应 `workspace_parsed_files` 记录的孤儿文件 |
| `cleanup-generated-files.js` | **每 8h**，超时 5m | 删除 Agent `create-files` 工具生成、但没有被任何 active chat 或 scheduled_job_run 引用的输出文件 |
| `extract-memories.js` | **每 3h**（`MEMORY_EXTRACTION_INTERVAL`，自动记忆开启时才注册） | 两阶段抽取：Observer agent 从未处理对话中提炼候选事实 → Reflector agent 分类 scope、去重、过滤 → 写入 `memories` 表 |
| `sync-watched-documents.js` | **每 1h**（仅 `experimental_live_file_sync` 开启时） | 遍历到期的 `document_sync_queues`，调 collector `/ext/resync-source-document` 拉新内容，差异时重新嵌入并广播到所有引用了该文档的工作区 |
| `embedding-worker.js` | **按需 fork**（由 `utils/EmbeddingWorkerManager.js` 调 `BackgroundService.spawnWorker()`） | 把文档嵌入逻辑隔离到独立 child_process，避免 native embedder OOM 把主进程拖死；通过 IPC `embed` / `add_files` / `remove_file` 接收任务，回传 `batch_starting` / `doc_starting` / `chunk_progress` / `doc_complete` / `all_complete` 进度事件 |
| `run-scheduled-job.js` | **按需 fork**（由 cron 计时器经 p-queue 调度） | 接收 IPC `{jobId, runId}`，从 DB 加载 job → 启动 `EphemeralAgentHandler` → 自动批准所有工具调用 → 限时 `SCHEDULED_JOB_TIMEOUT_MS`（默认 5min） → 把执行结果写回 `scheduled_job_runs.result` → 触发 web push 通知 |
| `handle-telegram-chat.js` | **按需 fork**（由 `utils/telegramBot/index.js` 收到消息时调） | 接收一条 Telegram 消息的全部上下文（botToken、chatId、workspaceSlug、threadSlug、message、attachments、voiceResponse），通过 `utils/telegramBot/chat/stream.js::streamResponse` 把 LLM 流式回复转发回 Telegram |

### 6.2 `jobs/helpers/`

#### `helpers/index.js`
- `log(text)` —— 自动加 PID 染色，根据是 `worker_threads`（用 `parentPort`）还是 `child_process`（用 `process.send`）选择回传通道
- `conclude()` —— 关停通知（parentPort.postMessage("done") 或 process.exit(0)）
- `updateSourceDocument(docPath, jsonContent)` —— 把更新后的文档元数据回写到 `storage/documents/<docPath>`
- `stripThinkingFromText(text)` —— 用正则剥除 `<thinking>...</thinking>` 等思考标签（用于推送通知正文清洁化）

#### `helpers/memory-extraction-utils.js`（367 行）
- 常量：`CHATS_PER_RUN_LIMIT = 20`、`MAX_CHARS_PER_MESSAGE = 1500`、`MAX_CANDIDATES_PER_RUN = 3`
- 两段长 system prompt：`OBSERVER_SYSTEM_PROMPT`（提取候选事实）、`REFLECTOR_SYSTEM_PROMPT`（分类 + 去重 + 过滤）
- 工具方法：`groupByUserWorkspace()`、`loadLatestChats(userId, workspaceId)`、`resolveLLM(workspace)`（按优先级 chatProvider/agentProvider/系统默认）
- 两个 agent 跑法：`runObserver()` 调用 `submit-observations` tool；`runReflector()` 调用 `save-memories` tool（都用 `AIbitat` 框架）

#### `helpers/scheduled-job-helper.js`
- `SCHEDULED_JOB_TIMEOUT_MS` —— 从 ENV 读取，默认 5 分钟
- `agentActionCb()` —— 构造一个事件回调 handler，把 agent 流式消息（statusResponse 思考、textResponseChunk 文本、usageMetrics 度量）累积到 `state.textResponse / thoughts / metrics`
- `sendWebPushNotification(job, runId, textResponse, log)` —— 任务完成时调 `pushNotificationService.sendNotification`，标题 `"<job.name> completed"`、正文截断到 100 字符、点击跳转 `/settings/scheduled-jobs/<id>/runs/<runId>`

---

## 7. `swagger/`

文件夹：`F:/git仓库/anything-llm/server/swagger/`。

### 7.1 生成方式
**手写注释 + swagger-autogen**：用 `yarn swagger`（即 `node ./swagger/init.js`）扫描 `endpoints/api/*/index.js` 里的 `#swagger.tags = [...]`、`#swagger.parameters[...]` JSDoc 注释，自动生成 `swagger/openapi.json`。

`swagger/init.js` 关键点：
- `openapi: 3.0.0`、`info.version = "1.0.0"`、`info.title = "AnythingLLM Developer API"`
- 安全方案：`BearerAuth`（JWT）
- 扫描的 endpoint 文件列表（9 个）：`auth/`、`admin/`、`document/`、`workspace/`、`system/`、`workspaceThread/`、`userManagement/`、`openai/`、`embed/`
- 生成后做"猴补丁"：剔除每个 path 上的 `Authorization` header 参数（由 BearerAuth 全局声明），并把 `servers.url` 改成相对路径 `/api`

### 7.2 暴露路径
**`/api/docs`**（由 `swagger/index.js::useSwagger(app)` 在 `index.js` 启动时挂载）：
- 生产环境：直接 `require("./openapi.json")` 静态服务
- 开发环境：每次请求重新 generateHTML，保证 hot-reload 拿到最新 spec
- 可通过 `DISABLE_SWAGGER_DOCS=true` ENV 关闭

### 7.3 自定义样式
- `index.css` + `dark-swagger.css` —— 暗色主题
- `utils.js` —— 客户端 JS，用 `MutationObserver` 等 swagger UI 渲染完后把 logo 换成 AnythingLLM 的图

### 7.4 覆盖范围
**只覆盖对外开发者 API（`/api/v1/*`）**，不包含前端 dashboard 用的内部接口（如 `/api/workspace/:slug/chats`、`/api/system/setup-complete` 等）。

---

## 8. `__tests__/`

文件夹：`F:/git仓库/anything-llm/server/__tests__/`。

### 8.1 框架
**Jest**（package.json `devDependencies` 中可见 `jest`、`@types/jest`）。所有测试文件命名 `*.test.js`，结构镜像 `server/` 自身。

### 8.2 测试文件清单（16 个）

| 文件 | 测什么 |
|---|---|
| `models/user.test.js` | username 校验：长度、首字符、字符集、类型边界 |
| `models/systemPromptVariables.test.js` | `expandSystemPromptVariables()` —— 各种内置/静态/用户变量的占位符替换；mock 了 prisma 调用 |
| `utils/agentFlows/executor.test.js` | Agent flow 步骤执行器 |
| `utils/agents/aibitat/providers/helpers/untooled.test.js` | "未带原生工具调用"模型的 tool-call 解析回退 |
| `utils/agents/defaults.test.js` | 默认 agent 配置 |
| `utils/chats/openaiCompatible.test.js` | 对外 OpenAI 兼容接口适配 |
| `utils/chats/openaiHelpers.test.js` | OpenAI 消息格式工具 |
| `utils/files/isWithin.test.js` | 路径安全检查（防止 `..` 越狱） |
| `utils/helpers/azureOpenAiModelPref.test.js` | Azure OpenAI 模型偏好解析 |
| `utils/helpers/convertTo.test.js` | 类型/格式转换工具 |
| `utils/middleware/workspaceDeletionProtection.test.js` | 工作区删除保护中间件 |
| `utils/safeJSONStringify/safeJSONStringify.test.js` | 安全 JSON 序列化（循环引用 / BigInt） |
| `utils/SQLConnectors/connectionParser.test.js` | SQL Agent 的数据库连接串解析 |
| `utils/TextSplitter/index.test.js` | 文本分块器（chunk 算法） |
| `utils/vectorDbProviders/pgvector/index.test.js` | pgvector provider |

### 8.3 覆盖率水平
**单元测试覆盖率较低**（粗估 < 20%）—— 35 个 model 文件只有 2 个有测试，jobs/ 完全没测，endpoints/ 也没单元测试。测试主要集中在"纯函数 / 工具类 / 校验逻辑"，对依赖外部服务（向量库、LLM API）的部分基本没覆盖。

集成测试与 E2E 测试不在 server 仓内（项目根 `e2e/` 或前端仓另有 Playwright）。

---

## 9. 新人快速导航表

| 我想做什么 | 应该看 |
|---|---|
| **加一张新表** | 编辑 `prisma/schema.prisma` → 在 `server/` 下 `npx prisma migrate dev --name xxx` 生成迁移 → 在 `models/` 新建对应 .js 文件作为门面 |
| **修改已有表字段** | 同上，但注意 SQLite 不支持 ALTER 大多操作，迁移会自动用临时表+数据复制；带 FK 的表慎加约束 |
| **查/改"workspace 文档"流程** | `models/documents.js`（增删 + 嵌入）、`models/workspace.js`（关系）、`models/vectors.js`（分块 vectorId 记录）、`jobs/embedding-worker.js`（实际跑嵌入） |
| **查/改"对话历史"** | `models/workspaceChats.js`（主表）、`models/workspaceThread.js`（分支） |
| **查"用户/权限"** | `models/user.js`（含 bcrypt、角色、消息限额）、`models/workspaceUsers.js`、`utils/middleware/multiUserProtected.js`（ROLES 常量） |
| **加一个定时任务（系统级）** | 在 `jobs/` 加 .js → 在 `utils/BackgroundWorkers/index.js` 的 `#alwaysRunJobs` 数组里登记 name + interval |
| **让用户能在 UI 创建定时任务** | 走 `scheduled_jobs` 表 + `ScheduledJob` 模型；实际执行由 `jobs/run-scheduled-job.js` 处理 |
| **加 OpenAPI 文档** | 在 `endpoints/api/<group>/index.js` 路由处理函数顶部写 `// #swagger.tags = [...]` 等注释 → `yarn swagger` 重新生成 `openapi.json` |
| **关闭/启用 Swagger UI** | 设 `DISABLE_SWAGGER_DOCS=true`（环境变量） |
| **看自动记忆抽取流程** | `jobs/extract-memories.js` + `jobs/helpers/memory-extraction-utils.js` + `models/memory.js` |
| **看自动文档同步流程** | `jobs/sync-watched-documents.js` + `models/documentSyncQueue.js` + `models/documentSyncRun.js` |
| **看模型路由策略** | `models/modelRouter.js` + `models/modelRouterRule.js`（VALID_PROPERTIES / VALID_COMPARATORS 定义在 rule 文件） |
| **看缓存层** | `models/cacheData.js`（按 `belongsTo` 命名空间用） |
| **跑测试** | `cd server && yarn jest`（依赖 jest 已在 devDependencies，可单测某文件：`yarn jest models/user`） |
| **种子数据 / 重置 DB** | `yarn prisma migrate reset`（会删 `storage/anythingllm.db` 重跑所有迁移 + seed） |
