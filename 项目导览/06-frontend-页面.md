# 06 · Frontend 页面层与应用骨架

> 本文档专门覆盖 `frontend/src/` 的**应用骨架与所有页面**：路由表、Context、`pages/` 各子目录以及构建配置。
> 通用 UI 组件、`hooks/`、`utils/`、`models/`、`locales/` 详见 `07-frontend-组件层.md`。

---

## 1. 前端总览

### 1.1 技术栈

- **构建工具**：Vite 4（开发服务端口 3000，HMR、ES module）
- **框架**：React 18 + react-router-dom 6（`createBrowserRouter` + 懒加载 lazy 路由）
- **样式**：TailwindCSS 3 + CSS Variables（`--theme-*`），支持 `dark` / `light` / `pwa` 三套变体
- **国际化**：i18next + react-i18next + 浏览器语言侦测
- **HTTP/SSE**：原生 fetch + `@microsoft/fetch-event-source`（用于嵌入进度等流式接口）
- **UI 库辅助**：`@phosphor-icons/react`（图标）、`react-toastify`（Toast）、`react-tooltip`、`react-loading-skeleton`、`@tremor/react`（图表）、`recharts`
- **特殊功能依赖**：`@mintplex-labs/piper-tts-web` + `onnxruntime-web`（浏览器内 TTS）、`react-speech-recognition`（STT）、`react-dropzone`（文件拖拽）、`qrcode.react`（移动端连接二维码）、`react-beautiful-dnd`（Agent Builder 拖拽）

### 1.2 路由结构概览（5 大块）

1. **主聊天区**：`/` 首页 + `/workspace/:slug` + `/workspace/:slug/t/:threadSlug`（线程）
2. **登录/邀请**：`/login`、`/sso/simple`、`/accept-invite/:code`
3. **引导流程**：`/onboarding` + `/onboarding/:step`（新装机首次启动）
4. **通用设置**：`/settings/*`（25+ 个子页面，覆盖 LLM、向量库、嵌入、API Key、Branding 等）
5. **工作区设置**：`/workspace/:slug/settings/:tab`（5 个 tab）
6. **404 兜底**：`*` → `pages/404.jsx`

### 1.3 全局状态：6 个 Context

不使用 Redux，全部用 React Context。在 `App.jsx` 中**嵌套顺序固定**（外到内）：`ErrorBoundary → ThemeProvider → PWAModeProvider → Suspense → AuthProvider → LogoProvider → PfpProvider → I18nextProvider → Outlet`。

| Context 文件 | 管什么 |
|---|---|
| `AuthContext.jsx` | 当前登录用户 + JWT token，localStorage 持久化 |
| `EmbeddingProgressContext.jsx` | 文档嵌入进度（SSE，per-workspace） |
| `LogoContext.jsx` | 实例 logo（默认 / 自定义品牌化） |
| `PWAContext.jsx` | 是否处于 PWA 独立模式（响应 `display-mode: standalone`） |
| `PfpContext.jsx` | 当前用户头像 URL |
| `ThemeContext.jsx` | 主题（dark/light），实际状态由 `hooks/useTheme.js` 提供 |

### 1.4 与后端的通信约定

- **baseURL**：通过 `@/utils/constants.js` 的 `API_BASE`（典型为 `/api`），由 Vite dev proxy 或同源 server 提供。
- **JWT**：登录后存到 `localStorage[AUTH_TOKEN]`，每次请求由 `utils/request.js` 的 `baseHeaders()` 注入 `Authorization: Bearer <token>`。
- **SSE 流式接口**：聊天回复、嵌入进度都用 SSE（`fetchEventSource`），不用 WebSocket。
- **Agent 实时通信**：唯一用 WebSocket 的地方是 Agent 调用（详见 `07-frontend-组件层.md` 的 ChatContainer 模块）。

---

## 2. 入口与挂载

### 2.1 `main.jsx`

- **职责**：用 `ReactDOM.createRoot` 把 React 树挂到 `<div id="root">`，定义路由表，注入 `<App>` 作为根组件。
- **关键技巧**：
  - 开发环境用 `React.Fragment`，生产环境用 `React.StrictMode`（避免开发环境 effect 双跑干扰调试）。
  - 所有页面用 `lazy: async () => { ... }` 形式做**代码分割**——访问 `/settings/llm-preference` 时才会下载对应 chunk。
  - 路由保护通过 `components/PrivateRoute` 的三个变体包裹：`PrivateRoute`（任何登录用户）、`ManagerRoute`（admin/manager）、`AdminRoute`（仅 admin）、`SingleUserRoute`（仅单用户模式）。

### 2.2 `App.jsx` — Providers 嵌套顺序

```
<ErrorBoundary>                       ← 顶层捕获白屏崩溃，路由变化时 reset
  <ThemeProvider>                     ← 主题 CSS 变量必须最早注入
    <PWAModeProvider>                 ← 给 <body> 加 .pwa class
      <Suspense fallback={<FullScreenLoader/>}>   ← 路由懒加载兜底
        <AuthProvider>                ← 注入 user + token，需要 useNavigate 所以在 Router 内
          <LogoProvider>              ← logo 依赖 System.fetchLogo（要 token）
            <PfpProvider>             ← 头像依赖 useUser
              <I18nextProvider>
                <Outlet />            ← 路由对应的页面在这里渲染
                <ToastContainer />    ← react-toastify 容器
                <KeyboardShortcutsHelp />
                <ImageLightbox />
              </I18nextProvider>
```

**为什么这个顺序很重要**：Auth 必须在 Logo/Pfp 之外（它们要拿 token 调接口）；Theme 必须在最外（CSS 变量驱动所有 UI）；ErrorBoundary 必须在最外（连 Theme 出错也要兜住）。

### 2.3 完整路由表

| 路径 | 组件（pages/ 下） | 鉴权要求 |
|---|---|---|
| `/` | `Main` | PrivateRoute（任何登录用户） |
| `/login` | `Login` | 公开 |
| `/sso/simple` | `Login/SSO/simple` | 公开 |
| `/workspace/:slug` | `WorkspaceChat` | PrivateRoute |
| `/workspace/:slug/t/:threadSlug` | `WorkspaceChat`（嵌套） | PrivateRoute |
| `/workspace/:slug/settings/:tab` | `WorkspaceSettings` | ManagerRoute |
| `/accept-invite/:code` | `Invite` | 公开 |
| `/onboarding` `/onboarding/:step` | `OnboardingFlow` | 公开（首次安装） |
| `/settings/llm-preference` | `GeneralSettings/LLMPreference` | AdminRoute |
| `/settings/embedding-preference` | `GeneralSettings/EmbeddingPreference` | AdminRoute |
| `/settings/text-splitter-preference` | `GeneralSettings/EmbeddingTextSplitterPreference` | AdminRoute |
| `/settings/vector-database` | `GeneralSettings/VectorDatabase` | AdminRoute |
| `/settings/transcription-preference` | `GeneralSettings/TranscriptionPreference` | AdminRoute |
| `/settings/audio-preference` | `GeneralSettings/AudioPreference` | AdminRoute |
| `/settings/agents` | `Admin/Agents` | AdminRoute |
| `/settings/agents/builder` | `Admin/AgentBuilder` | AdminRoute（hideUserMenu） |
| `/settings/agents/builder/:flowId` | `Admin/AgentBuilder` | AdminRoute |
| `/settings/event-logs` | `Admin/Logging` | AdminRoute |
| `/settings/embed-chat-widgets` | `GeneralSettings/ChatEmbedWidgets` | AdminRoute |
| `/settings/security` | `GeneralSettings/Security` | ManagerRoute |
| `/settings/privacy` | `GeneralSettings/PrivacyAndData` | AdminRoute |
| `/settings/interface` | `GeneralSettings/Settings/Interface` | ManagerRoute |
| `/settings/branding` | `GeneralSettings/Settings/Branding` | ManagerRoute |
| `/settings/chat` | `GeneralSettings/Settings/Chat` | ManagerRoute |
| `/settings/default-system-prompt` | `Admin/DefaultSystemPrompt` | AdminRoute |
| `/settings/beta-features` | `Admin/ExperimentalFeatures` | AdminRoute |
| `/settings/beta-features/live-document-sync/manage` | `Admin/ExperimentalFeatures/Features/LiveSync/manage` | AdminRoute |
| `/settings/api-keys` | `GeneralSettings/ApiKeys` | AdminRoute |
| `/settings/model-routers` | `GeneralSettings/ModelRouters` | AdminRoute |
| `/settings/model-routers/:id` | `GeneralSettings/ModelRouters/RouterRulesPage` | AdminRoute |
| `/settings/system-prompt-variables` | `Admin/SystemPromptVariables` | AdminRoute |
| `/settings/browser-extension` | `GeneralSettings/BrowserExtensionApiKey` | ManagerRoute |
| `/settings/workspace-chats` | `GeneralSettings/Chats` | ManagerRoute |
| `/settings/invites` | `Admin/Invitations` | ManagerRoute |
| `/settings/users` | `Admin/Users` | ManagerRoute |
| `/settings/workspaces` | `Admin/Workspaces` | ManagerRoute |
| `/settings/community-hub/trending` | `GeneralSettings/CommunityHub/Trending` | AdminRoute |
| `/settings/community-hub/authentication` | `GeneralSettings/CommunityHub/Authentication` | AdminRoute |
| `/settings/community-hub/import-item` | `GeneralSettings/CommunityHub/ImportItem` | AdminRoute |
| `/settings/mobile-connections` | `GeneralSettings/MobileConnections` | ManagerRoute |
| `/settings/external-connections/telegram` | `GeneralSettings/Connections/TelegramBot` | AdminRoute |
| `/settings/scheduled-jobs` | `GeneralSettings/ScheduledJobs` | SingleUserRoute |
| `/settings/scheduled-jobs/:id/runs` | `GeneralSettings/ScheduledJobs/RunHistoryPage` | SingleUserRoute |
| `/settings/scheduled-jobs/:id/runs/:runId` | `GeneralSettings/ScheduledJobs/RunDetailPage` | SingleUserRoute |
| `*` | `404.jsx` | 公开 |

---

## 3. 全局 Context 详解

### 3.1 AuthContext

- **文件**：`frontend/src/AuthContext.jsx`
- **状态**：`store = { user, authToken }`，初值从 `localStorage` 恢复（key 为 `utils/constants` 的 `AUTH_USER` / `AUTH_TOKEN`）
- **方法（actions）**：
  - `updateUser(user, authToken)` — 登录后调用，写 localStorage + setState
  - `unsetUser()` — 注销，清空 token、user、timestamp、prompt input map
- **自动刷新逻辑**：mount 与 `authToken` 变化时调 `System.refreshUser()`，
  - 失败 → 清 localStorage 并 `navigate('/login')`
  - 成功但 user 为 null（单用户模式）→ 什么也不做
  - 成功且 user 有数据 → 更新 store.user
- **何时用**：`useUser` hook、`PrivateRoute`、UserMenu、`Login` 页

### 3.2 EmbeddingProgressContext

- **文件**：`frontend/src/EmbeddingProgressContext.jsx`
- **状态**：`embeddingProgressMap = { [workspaceSlug]: { [filename]: { status, chunksProcessed, totalChunks, error } } }`
- **方法**：
  - `startEmbedding(slug, filenames)` — 标记待嵌入 + 打开 SSE 连接
  - `connectSSE(slug)` — 打开 `GET /workspace/:slug/embed-progress` 的 SSE，按事件类型（`batch_starting`/`doc_starting`/`chunk_progress`/`doc_complete`/`doc_failed`/`all_complete`）更新状态
  - `removeQueuedFile(slug, filename)` — 调 `Workspace.removeQueuedEmbedding`
- **自动清理**：`all_complete` 事件后 1.5 秒清空该 workspace 的进度
- **便捷 hook**：`useWorkspaceEmbeddingProgress(slug, { onProgressCleared })`
- **何时用**：工作区文件上传弹窗、侧边栏文件嵌入指示器

### 3.3 LogoContext

- **文件**：`frontend/src/LogoContext.jsx`
- **状态**：`{ logo, loginLogo, isCustomLogo }`
- **方法**：通过 `window.dispatchEvent(new Event(REFETCH_LOGO_EVENT))` 重新拉取（在 Branding 设置页更换 logo 后触发）
- **回退策略**：API 失败时按 `data-theme` 决定用 `anything-llm.png` 还是 `anything-llm-dark.png`
- **何时用**：Sidebar 顶部、Login 页

### 3.4 PWAContext

- **文件**：`frontend/src/PWAContext.jsx`
- **状态**：`{ isPWA }`（boolean）
- **检测条件**：`matchMedia('(display-mode: standalone)')` 或 iOS `navigator.standalone` 或 Android referrer 包含 `android-app://`
- **副作用**：给 `<body>` 加 `.pwa` class、给 `<html>` 设 `data-pwa="true"`
- **Tailwind 联动**：`tailwind.config.js` 注册了 `pwa:` 前缀变体，可写 `className="pwa:pt-safe-area"` 之类样式
- **便捷 hook**：`usePWAMode()`
- **何时用**：移动端 Sidebar、状态栏样式适配

### 3.5 PfpContext

- **文件**：`frontend/src/PfpContext.jsx`
- **状态**：`{ pfp, setPfp }`（user 头像的 blob URL 或 null）
- **触发**：`useUser` 拿到 user.id 后调 `System.fetchPfp(user.id)`
- **何时用**：UserMenu 右上角头像

### 3.6 ThemeContext

- **文件**：`frontend/src/ThemeContext.jsx`
- **实际状态来自**：`hooks/useTheme.js`（管 dark/light 切换、写 `<html data-theme>`、localStorage 持久化）
- **便捷 hook**：`useThemeContext()`
- **何时用**：Branding 主题切换、需要根据主题切换 logo 的地方

---

## 4. pages/ 详解（核心）

### 4.1 Main — 主聊天首页

#### `pages/Main/`

- **路由**：`/`
- **入口**：`Main/index.jsx`
- **职责**：登录后的首屏。先用 `usePasswordModal` 判断是否需要先解锁（单用户密码模式），再渲染 Sidebar + `Home` 子页。
- **关键子组件**：
  - `Main/Home/index.jsx` — 真正的"输入框 + 推荐问题"页面
- **数据来源**：`Workspace.bySlug`、`Workspace.all`、`Workspace.threads.new`、`Workspace.getSuggestedMessages`、`Workspace.agentCommandAvailable`
- **典型用户流程**：
  1. 进入 `/`
  2. `Home` 检查 `localStorage[LAST_VISITED_WORKSPACE]`，没记录就取 `Workspace.all()[0]`
  3. 用户在中间的 `PromptInput` 输入或拖拽文件
  4. 调 `Workspace.threads.new()` 建新线程
  5. 把消息放到 `sessionStorage[PENDING_HOME_MESSAGE]`
  6. `navigate('/workspace/:slug/t/:threadSlug')`，到 WorkspaceChat 页继续
- **空状态**：用户 role=default 且没有任何分配的工作区 → 显示 `NoWorkspacesAssigned`

### 4.2 WorkspaceChat — 工作区聊天

#### `pages/WorkspaceChat/`

- **路由**：`/workspace/:slug` 和 `/workspace/:slug/t/:threadSlug`
- **入口**：`WorkspaceChat/index.jsx`（仅 67 行，只是壳）
- **职责**：从 URL 拿 slug，加载 workspace 数据，渲染 Sidebar + `<WorkspaceChatContainer>`（来自 `components/WorkspaceChat`，本文档不展开）。
- **关键细节**：
  - **平滑切换工作区**：用 `loadedSlug` 记录"当前已加载哪个 slug 的数据"，切换时不显示骨架屏，沿用上一个工作区的聊天界面直到新数据到位（Slack/Linear 风格）
  - 写 `localStorage[LAST_VISITED_WORKSPACE]`，下次主页直接进入这个工作区
- **数据来源**：`Workspace.bySlug`、`Workspace.getSuggestedMessages`、`Workspace.agentCommandAvailable`

### 4.3 WorkspaceSettings — 工作区设置

#### `pages/WorkspaceSettings/`

- **路由**：`/workspace/:slug/settings/:tab`
- **入口**：`WorkspaceSettings/index.jsx`
- **职责**：5 个 tab 的容器（顶部导航 + 主体）；按 `:tab` 路由参数动态渲染对应 tab 组件。
- **5 个 tab 子目录**：

| Tab key | 子目录 | 职责 |
|---|---|---|
| `general-appearance` | `GeneralAppearance/` | 工作区名、推荐消息、删除工作区 |
| `chat-settings` | `ChatSettings/` | 聊天模式、模型选择、温度、历史长度、Prompt、拒绝回复语 |
| `vector-database` | `VectorDatabase/` | 向量库标识、检索条数、相似度阈值、向量计数、搜索模式、重置 |
| `members` | `Members/` | 邀请成员加入工作区（仅 admin/manager 可见） |
| `agent-config` | `AgentConfig/` | Agent LLM 选择、Agent 模型选择 |

- **数据来源**：`Workspace.bySlug`、`Workspace.update`、`System.keys`、`Admin.workspaceUsers`、`Admin.users`
- **保存模式**：每个 tab 都是 `<form ref={formEl}>` + `castToType` 把 FormData 转成对象 + `Workspace.update(slug, data)`，统一用 `CTAButton` 触发提交。

### 4.4 OnboardingFlow — 首次启动引导

详见 第 8 节单独剖析。

### 4.5 Admin — 实例管理（admin/manager 才能进）

#### `pages/Admin/Users/`
- **路由**：`/settings/users`
- **入口**：`index.jsx` + `UserRow/` + `NewUserModal/`
- **职责**：列出实例所有用户账号，可新增（`NewUserModal`）、改角色、删除。
- **数据**：`Admin.users()`、`Admin.newUser()`、`Admin.updateUser()`、`Admin.deleteUser()`

#### `pages/Admin/Workspaces/`
- **路由**：`/settings/workspaces`
- **职责**：列出所有工作区，可新建（`NewWorkspaceModal`）。
- **数据**：`Admin.workspaces()`、`Admin.newWorkspace()`、`System.keys`

#### `pages/Admin/Invitations/`
- **路由**：`/settings/invites`
- **职责**：管理邀请码（生成、过期、删除）。被邀请人凭 `/accept-invite/:code` 注册。
- **子组件**：`InviteRow/`、`NewInviteModal/`
- **数据**：`Admin.invites()`、`Admin.newInvite()`

#### `pages/Admin/Logging/`
- **路由**：`/settings/event-logs`
- **职责**：系统事件日志查看（分页 + 清空）。
- **数据**：`System.eventLogs(offset)`、`System.clearEventLogs()`

#### `pages/Admin/DefaultSystemPrompt/`
- **路由**：`/settings/default-system-prompt`
- **职责**：编辑实例级默认 system prompt；支持 `{variable}` 高亮（用 `react-highlight-words` 标出已注册的变量名）。
- **数据**：`System.fetchDefaultSystemPrompt()`、`SystemPromptVariable.getAll()`

#### `pages/Admin/SystemPromptVariables/`
- **路由**：`/settings/system-prompt-variables`
- **职责**：管理可被 system prompt 引用的变量（如 `{user.name}`、`{time}`）。
- **子组件**：`VariableRow/`、`AddVariableModal/`

#### `pages/Admin/ExperimentalFeatures/`
- **路由**：`/settings/beta-features`
- **职责**：实验性特性开关面板。当前列表在 `features.js`，子页面在 `Features/`（如 `LiveSync/manage`）。
- **数据**：`Admin.systemPreferencesByFields(['feature_flags'])`

#### `pages/Admin/Agents/`
- **路由**：`/settings/agents`
- **职责**：**Agent 技能中心**——配置内置技能、查看自建 Agent Flows、查看导入的技能、配置 MCP Servers。
- **关键子目录**：
  - `AgentFlows/` — 自建 Flow 列表 + Flow 详情面板
  - `MCPServers/` — MCP 服务器列表 + 服务器面板
  - `Imported/` — 从社区导入的技能列表
  - `Badges/` — 默认/已废弃等徽章
  - `AgentSkillSettings/` — Reranker、最大工具调用次数等 agent 全局参数
  - 各种 `*SkillPanel/`：`DefaultSkillPanel`、`FileSystemSkillPanel`、`CreateFileSkillPanel`、`GMailSkillPanel`、`GoogleCalendarSkillPanel`、`OutlookSkillPanel`、`GenericSkillPanel`、`SQLConnectorSelection`、`WebSearchSelection`
  - `skills.jsx` — 通过 `getDefaultSkills(t)` / `getConfigurableSkills(t)` / `getAppIntegrationSkills(t)` 导出所有技能配置
- **数据**：`Admin.systemPreferences()`、`AgentFlows.listFlows()`、`MCPServers.list()`
- **保存模式**：表单提交时一次性发送所有改动（用 `ContextualSaveBar` 检测脏数据，提供保存条）。

#### `pages/Admin/AgentBuilder/`
- **路由**：`/settings/agents/builder` 与 `/settings/agents/builder/:flowId`
- **职责**：**可视化 Agent Flow 编辑器**。用户在垂直 BlockList 里拖拽/编辑节点（开始 → 多个中间块 → 结束）构建 Flow。
- **关键子目录**：
  - `BlockList/` — 块容器，定义 `BLOCK_TYPES`、`BLOCK_INFO`
  - `AddBlockMenu/` — 加号弹出菜单
  - `HeaderMenu/` — 顶部菜单（保存、发布到社区、删除等）
  - `nodes/` — 每种 Block 的渲染组件（如 LLM 调用、HTTP 请求、SQL 查询等）
- **特殊路由配置**：`hideUserMenu={true}` 让外层 PrivateRoute 不显示用户菜单（编辑器需要全屏）
- **数据**：`AgentFlows.listFlows()`、`AgentFlows.getFlow(uuid)`、`AgentFlows.saveFlow(flow)`、`AgentFlows.deleteFlow()`

### 4.6 GeneralSettings — 通用设置（25+ 子页）

#### LLM/Embedding/Vector 三件套（AI 基础设施）
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/llm-preference` | `LLMPreference/` | 实例默认 LLM 提供商选择（OpenAI/Anthropic/Ollama/40+ 种） |
| `/settings/embedding-preference` | `EmbeddingPreference/` | 嵌入模型提供商 |
| `/settings/text-splitter-preference` | `EmbeddingTextSplitterPreference/` | 文本分块策略（chunk size、overlap） |
| `/settings/vector-database` | `VectorDatabase/` | 向量数据库（LanceDB/Pinecone/Chroma/Qdrant 等）|

#### 音频/转录
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/transcription-preference` | `TranscriptionPreference/` | 音视频转文字（Whisper、AssemblyAI 等） |
| `/settings/audio-preference` | `AudioPreference/` | STT（`stt.jsx`）+ TTS（`tts.jsx`）合并页 |

#### 安全/隐私/界面
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/security` | `Security/` | 多用户模式开关、单用户模式密码保护 |
| `/settings/privacy` | `PrivacyAndData/` | 隐私选项 + 各 provider 数据处理说明 |
| `/settings/interface` | `Settings/Interface/` | 语言选择（i18n）、主题选择（dark/light） |
| `/settings/branding` | `Settings/Branding/` | 自定义 App 名、Logo、Footer、技术支持邮箱、站点设置 |
| `/settings/chat` | `Settings/Chat/` | 聊天交互细节（自动提交、自动朗读、拼写检查、滚动条、HTML 渲染） |

> `Settings/components/` 提供以上 3 个页面复用的小组件：`AutoSpeak`/`AutoSubmit`/`ChatRenderHTML`/`CustomAppName`/`CustomLogo`/`CustomSiteSettings`/`FooterCustomization`/`LanguagePreference`/`ShowScrollbar`/`SpellCheck`/`SupportEmail`/`ThemePreference`

#### API & 数据导出
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/api-keys` | `ApiKeys/` | 实例 API Key 管理（admin 或单用户都可用） |
| `/settings/browser-extension` | `BrowserExtensionApiKey/` | 浏览器扩展 API Key |
| `/settings/workspace-chats` | `Chats/` | 全部工作区聊天历史浏览/导出（CSV/JSON/JSONL/Alpaca） |
| `/settings/embed-chat-widgets` | `ChatEmbedWidgets/` | 第三方网站嵌入聊天 widget 的配置 |

#### Model Routers（路由策略）
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/model-routers` | `ModelRouters/` | 模型路由器列表 |
| `/settings/model-routers/:id` | `ModelRouters/RouterRulesPage/` | 单个路由器的规则编辑（按 token 数、关键词等条件选不同模型） |

> `ModelRouters/` 内还有 `NewRouterModal/`（新建弹窗）、`LLMProviderModelPicker/`（模型选择器）、`RuleBuilder/`（条件构造器）

#### Community Hub
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/community-hub/trending` | `CommunityHub/Trending/` | 浏览社区热门 Agent/Flow/技能 |
| `/settings/community-hub/authentication` | `CommunityHub/Authentication/` | 关联社区账号、查看我发布的项 |
| `/settings/community-hub/import-item` | `CommunityHub/ImportItem/` | 通过分享 ID 导入社区项 |

#### 外部连接
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/mobile-connections` | `MobileConnections/` | 二维码扫码绑定移动端 App，定时轮询设备列表 |
| `/settings/external-connections/telegram` | `Connections/TelegramBot/` | Telegram Bot 设置 + 连接视图（仅单用户模式） |

#### 定时任务（仅单用户模式）
| 路由 | 子目录 | 职责 |
|---|---|---|
| `/settings/scheduled-jobs` | `ScheduledJobs/` | Cron 风格的定时任务列表，5 秒轮询刷新状态，可订阅 Web Push 通知 |
| `/settings/scheduled-jobs/:id/runs` | `ScheduledJobs/RunHistoryPage.jsx` | 单个任务的运行历史 |
| `/settings/scheduled-jobs/:id/runs/:runId` | `ScheduledJobs/RunDetailPage.jsx` | 单次运行的详情（日志、产物） |

> `ScheduledJobs/` 还包含 `JobFormModal/`（新建/编辑任务弹窗）、`components/`（JobRow 等）、`utils/`

---

## 5. 404、Invite、Login

### `pages/404.jsx`
- **路由**：`*`（兜底）
- **职责**：显示 "404 - Page Not Found" + 回首页按钮，全 Tailwind 静态。无数据请求。

### `pages/Login/`
- **入口**：`Login/index.jsx`
- **路由**：`/login`
- **职责**：根据 `usePasswordModal` 与 `useSimpleSSO` 决定显示什么：
  - 如果未启用任何登录 → 直接跳 `/`
  - 如果启用了 SSO 且配置 `noLogin` → 跳 SSO 登录页（或 `noLoginRedirect`）
  - 否则显示 `<PasswordModal>` 输入密码/凭证
- **子目录**：`Login/SSO/` 含 `simple.jsx`（路由 `/sso/simple`，处理 SSO 回跳的 token）

### `pages/Invite/`
- **入口**：`Invite/index.jsx`
- **路由**：`/accept-invite/:code`
- **职责**：
  1. 从 URL 拿 invite code，调 `Invite.checkInvite(code)` 校验
  2. 有效 → 弹 `NewUserModal` 让被邀请人填用户名密码注册
  3. 无效 → 显示错误信息（如已过期、已使用）
- **子目录**：`Invite/NewUserModal/`

---

## 6. 构建配置

### 6.1 `vite.config.js` 关键配置

- **dev server**：`port: 3000`、`host: "localhost"`
- **alias**：`@` → `./src`（所有 import 用 `@/components/...` 形式）
- **额外 alias**：`process`/`stream`/`zlib`/`util` 指向 browser polyfill（用于浏览器内运行 Node 模块）
- **资源声明**：`assetsInclude` 把 Piper TTS 的 wasm/data 文件作为静态资源打包
- **worker**：`format: 'es'`（用于 ONNX runtime 等 Web Worker）
- **build 输出**：
  - `entryFileNames: 'index.js'` 与 `assetFileNames` 固定为 `index.css` —— 这是为了让 `server/index.js` 能用 SSR 把 `index.html` 作为文本响应返回时**引用文件名不会因为构建变化**。
  - `external: [/@phosphor-icons\/react\/dist\/ssr/]` —— 不打包 SSR 变体，节省 50% 转译时间
- **打包分析**：内置 `rollup-plugin-visualizer`，构建后会生成 `bundleinspector.html`
- **postbuild 脚本**：`package.json` 的 `build` 命令是 `vite build && node scripts/postbuild.js`（详见 `09-基础设施与配置.md`）
- **优化**：`optimizeDeps.include: ['@mintplex-labs/piper-tts-web']`，预构建 TTS 库

### 6.2 `tailwind.config.js` 关键配置

- **darkMode: "class"**：通过给 `<html>` 加 class 切换主题
- **自定义变体**：
  - `light:` — `.light &`，与 darkMode class 配合
  - `pwa:` — `.pwa &`，PWA 模式专用样式
- **content 路径**：扫描 `src/**/*.{js,jsx}` + `index.html` + `node_modules/@tremor/**/*`
- **自定义颜色（全局 token）**：
  - `accent: #3D4147`、`sidebar: #25272C`、`primary-button: var(--theme-button-primary)`、`danger: #F04438`、`teal: #0BA5EC` 等
  - 大量 `theme.bg.*`、`theme.text.*`、`theme.sidebar.*`、`theme.settings.input.*`、`theme.home.*`、`theme.button.*` 全部映射到 CSS 变量（`var(--theme-bg-primary)` 等），与 `index.css` 的 `:root` 变量配合实现一键换肤
- **背景渐变**：`preference-gradient`、`login-gradient`、`workspace-item-gradient` 等十几种
- **字体**：`plus-jakarta-sans` 作主字体
- **动画**：`sweep`、`pulse-glow`、`fade-in`、`slide-up`、`bounce-subtle`
- **safelist**：safelist 了所有 Tailwind 颜色族的 `bg-*-500`、`text-*-500`、`border-*-500`、`ring-*`、`stroke-*`、`fill-*` —— 保证 recharts 等动态生成的 className 不被 tree-shake 掉

### 6.3 `index.html` 注入

很简洁，只做这几件事：
- `<title>` + Open Graph + Twitter 卡片 meta
- favicon、apple-touch-icon
- PWA meta（`mobile-web-app-capable`、`apple-mobile-web-app-status-bar-style: black-translucent`）
- 引用 `/manifest.json`（PWA 清单）
- 挂载点：`<div id="root" class="h-screen">`
- 入口脚本：`<script type="module" src="/src/main.jsx"></script>`

### 6.4 `postcss.config.js`

简单两行：把 `tailwind.config.js` 喂给 `tailwindcss` 插件，再跑 `autoprefixer`。

---

## 7. package.json 关键依赖

| 包 | 用途说明 |
|---|---|
| `react` / `react-dom` `^18.2.0` | 框架与 DOM 渲染 |
| `react-router-dom` `^6.3.0` | 路由（用 `createBrowserRouter` + lazy） |
| `react-i18next` + `i18next` + `i18next-browser-languagedetector` | 多语言支持（zh/en/ja/fr 等十几种） |
| `@microsoft/fetch-event-source` | 给聊天与嵌入进度做 SSE（比原生 EventSource 支持 POST、自定义 headers） |
| `@phosphor-icons/react` | 全站统一图标库 |
| `react-toastify` | 全局 Toast 提示（`<ToastContainer/>` 挂在 App.jsx） |
| `react-dropzone` | 文件拖拽上传（聊天附件、文档上传） |
| `react-beautiful-dnd` `13.1.1` | Agent Builder Block 拖拽排序 |
| `@mintplex-labs/piper-tts-web` + `onnxruntime-web` | 浏览器内 Piper TTS（wasm 加 onnx），离线朗读 |
| `react-speech-recognition` | 浏览器内 STT（Web Speech API 包装） |
| `markdown-it` + `highlight.js` + `katex` + `dompurify` | 聊天消息 Markdown 渲染（代码高亮、LaTeX、HTML 净化） |
| `@tremor/react` + `recharts` + `recharts-to-png` | 仪表盘图表（Admin Logging 等） |
| `qrcode.react` | 移动端绑定显示二维码 |
| `cronstrue` | 定时任务页把 cron 表达式翻译成人话 |
| `react-tag-input-component` | 工作区推荐消息等 tag 输入 |
| `lodash.debounce` / `js-levenshtein` / `pluralize` / `truncate` / `text-case` / `he` / `file-saver` / `uuid` | 各种小工具 |

---

## 8. OnboardingFlow 单独剖析

> 这是新装机后第一次启动会走的引导，决定 LLM、用户模式、隐私选项。完成后写 `localStorage` + 后端 system 设置，下次进入就直接跳 `/`。

### 8.1 文件结构

```
pages/OnboardingFlow/
  index.jsx              ← 入口，根据 :step 渲染对应 step
  Steps/
    index.jsx            ← OnboardingSteps 映射表 + OnboardingLayout（左右翻页布局）
    Home/                ← 欢迎页（第 0 步，无 layout）
    LLMPreference/       ← 第 1 步，选 LLM 提供商
    UserSetup/           ← 第 2 步，单用户 or 多用户
    DataHandling/        ← 第 3 步，隐私说明
    Survey/              ← 第 4 步，可选问卷
```

### 8.2 步骤映射（`Steps/index.jsx`）

```js
const OnboardingSteps = {
  home: Home,
  "llm-preference": LLMPreference,
  "user-setup": UserSetup,
  "data-handling": DataHandling,
  survey: Survey,
};
```

### 8.3 每步用户做什么 + 写到哪

| 步骤 | URL | 用户操作 | 写到哪 |
|---|---|---|---|
| **Home** | `/onboarding` 或 `/onboarding/home` | 看欢迎页，点 "Get Started" | 跳转下一步，不写任何东西 |
| **LLMPreference** | `/onboarding/llm-preference` | 从 40+ 种 LLM 提供商里选一个，填 API Key / endpoint / 模型名 | `POST /system/update-system`（后端 `System.updateSystem` 把 `LLMProvider`/`OpenAiKey`/`OllamaModelPref` 等写入 `system_settings` 表） |
| **UserSetup** | `/onboarding/user-setup` | 选 "Just me"（单用户模式，可选启密码）或 "My team"（多用户模式，创建 admin 账号） | "Just me" 启密码 → `POST /system/enable-password`；"My team" → `POST /system/enable-multi-user`，建第一个 admin 账户（用户名/密码），自动登录并写 `localStorage[AUTH_USER]`、`localStorage[AUTH_TOKEN]` |
| **DataHandling** | `/onboarding/data-handling` | 仅阅读 `<ProviderPrivacy>` 列出的"已选 provider 数据流向"说明 | 不写任何东西，只是知情同意 |
| **Survey** | `/onboarding/survey` | 可选填邮箱、用例、备注 | `navigator.sendBeacon(ONBOARDING_SURVEY_URL, ...)` 发到外部统计端点；本地写 `localStorage[COMPLETE_QUESTIONNAIRE]=true`。完成后 `navigate(paths.home())` |

### 8.4 引导完成判定

`hooks/useOnboardingComplete.js`（每步 mount 时调）一旦发现已完成（后端 `system_settings.completed_onboarding === true` 或本地标记），就会自动 `navigate('/')` 把用户踢到主页，保证不会"返回引导页"。

### 8.5 布局组件 `OnboardingLayout`

- 三栏：左边 Back 按钮、中间内容、右边 Forward 按钮
- 子步骤通过 `setHeader` / `setBackBtn` / `setForwardBtn` 三个回调向 Layout 反向"投递"自己的标题、按钮状态和点击逻辑
- 移动端切换为单栏，按钮放底部

---

## 9. 新人快速导航表

| 我想做什么 | 应该看 |
|---|---|
| 加一个新的设置子页 | `main.jsx` 路由表 + `pages/GeneralSettings/<NewPage>/index.jsx` |
| 改主聊天首页的欢迎语/快捷操作 | `pages/Main/Home/index.jsx`（i18n key `main-page.greeting`） |
| 改工作区设置某个 tab | `pages/WorkspaceSettings/<Tab>/index.jsx`，统一调 `Workspace.update(slug, data)` |
| 改 OnboardingFlow 的某一步 | `pages/OnboardingFlow/Steps/<Step>/index.jsx`；改步骤顺序改 `Steps/index.jsx` |
| 加新的 LLM 提供商 | `pages/OnboardingFlow/Steps/LLMPreference/index.jsx` 与 `pages/GeneralSettings/LLMPreference/index.jsx` 的 `LLMS` 数组 + 在 `components/LLMSelection/` 加 Options 组件（后者属于 07 文档） |
| 加全局状态 | 在 `frontend/src/` 根目录新建 `XxxContext.jsx`，在 `App.jsx` 嵌入 Provider |
| 处理鉴权路由 | `components/PrivateRoute.jsx`（07 文档），三个变体 PrivateRoute/ManagerRoute/AdminRoute/SingleUserRoute |
| 改主题色 / 加新 CSS 变量 | `index.css` 加 `--theme-xxx` + `tailwind.config.js` 的 `theme.colors.theme.*` 映射 |
| 改 Vite 代理 / 端口 | `frontend/vite.config.js`，dev server 在 3000 |
| 改打包输出文件名 | `vite.config.js` 的 `build.rollupOptions.output`（注意：server 端依赖 `index.js`/`index.css` 固定名） |
| 监听文档嵌入进度 | `useWorkspaceEmbeddingProgress(slug, { onProgressCleared })`（`EmbeddingProgressContext.jsx`） |
| 拿当前用户 | `useUser` hook（07 文档），底层读 `AuthContext` |
| 加新的可视化 Agent Block 类型 | `pages/Admin/AgentBuilder/BlockList/`（定义 BLOCK_TYPES）+ `pages/Admin/AgentBuilder/nodes/` 加渲染组件 |
| 看 Agent 技能配置面板 | `pages/Admin/Agents/skills.jsx` + 各 `*SkillPanel/` 子目录 |
| 改邀请注册页 | `pages/Invite/index.jsx` + `NewUserModal/` |
| 加新的实验性 feature 开关 | `pages/Admin/ExperimentalFeatures/features.js` + `Features/<Feature>/` |
| 加定时任务相关 UI | `pages/GeneralSettings/ScheduledJobs/`（仅单用户模式可见，路由用 SingleUserRoute） |

---

## 附录：所有 pages/ 子目录速查

- `pages/404.jsx`
- `pages/Admin/` — AgentBuilder、Agents、DefaultSystemPrompt、ExperimentalFeatures、Invitations、Logging、SystemPromptVariables、Users、Workspaces
- `pages/GeneralSettings/` — ApiKeys、AudioPreference、BrowserExtensionApiKey、ChatEmbedWidgets、Chats、CommunityHub、Connections、EmbeddingPreference、EmbeddingTextSplitterPreference、LLMPreference、MobileConnections、ModelRouters、PrivacyAndData、ScheduledJobs、Security、Settings、TranscriptionPreference、VectorDatabase
- `pages/Invite/` — index.jsx、NewUserModal
- `pages/Login/` — index.jsx、SSO/simple
- `pages/Main/` — index.jsx、Home
- `pages/OnboardingFlow/` — index.jsx、Steps/{Home,LLMPreference,UserSetup,DataHandling,Survey}
- `pages/WorkspaceChat/` — index.jsx（仅一个文件）
- `pages/WorkspaceSettings/` — index.jsx、GeneralAppearance、ChatSettings、VectorDatabase、Members、AgentConfig
