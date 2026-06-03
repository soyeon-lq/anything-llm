# 07. Frontend 组件层（components / hooks / utils / models / i18n / media）

> 范围：`frontend/src/` 下除 `pages/`、`App.jsx`、根 Context 之外的所有横向支撑代码。
> 上游：被 `pages/` 与 `App.jsx` 使用。
> 下游：通过 `models/` 调用 server 的 `endpoints/`。

---

## 1. 模块总览

这一层是前端的"工具箱 + 零件库"，横向支撑 `pages/` 路由层：

| 子目录 | 职责 | 命名约定 |
|---|---|---|
| `components/` | 跨页面复用的 React UI 组件（按业务功能分子目录） | `PascalCase` 目录 + `index.jsx` |
| `hooks/` | 自定义 React Hook（取 user/theme/logo、键盘快捷、polling 等） | `camelCase`，必须 `use` 前缀 |
| `utils/` | 纯函数工具（请求、常量、路径、键盘、聊天处理） | `camelCase.js` |
| `models/` | 前端 API 客户端层 —— 用 `fetch` 调 server 的 REST，统一带 token | `camelCase.js`，导出 `PascalCase` 对象 |
| `media/` | 静态资源（provider logo、动画、插画） | 按类别分子目录 |
| `locales/` | i18next 翻译资源（每语种一个 `<lang>/common.js`） | 语言 ISO code |
| `i18n.js` | i18next 全局初始化入口 | — |

设计原则：组件**渲染** UI、hook **管理**状态/副作用、model **封装** API、util **不依赖** React。

---

## 2. components/ 详解

### A. 布局与导航类

| 组件 | 路径 | 说明 |
|---|---|---|
| **Sidebar** | `components/Sidebar/index.jsx` | 主侧栏（Logo + 工作区列表 + 设置入口 + Footer），见下方详细段落 |
| **SidebarToggle** | `components/Sidebar/SidebarToggle/` | 暴露 `useSidebarToggle` hook 与折叠按钮，控制 Sidebar 展开/折叠（响应式） |
| **SearchBox** | `components/Sidebar/SearchBox/` | Sidebar 顶部的"搜索工作区/线程"输入框 |
| **ActiveWorkspaces** | `components/Sidebar/ActiveWorkspaces/index.jsx` | 工作区列表渲染器；支持拖拽排序（顺序写入 `Workspace.workspaceOrderStorageKey`） |
| **ThreadContainer** | `components/Sidebar/ActiveWorkspaces/ThreadContainer/index.jsx` | 单个工作区下的对话线程列表，包含 `ThreadItem` 子组件，对外暴露 `THREAD_RENAME_EVENT` |
| **SettingsSidebar** | `components/SettingsSidebar/index.jsx` | 设置页专用的左侧菜单（AI、Tools、Admin 分组），桌面/移动两种渲染 |
| **MenuOption** | `components/SettingsSidebar/MenuOption/index.jsx` | SettingsSidebar 的递归菜单项（支持子菜单 + 当前路径高亮） |
| **Footer** | `components/Footer/index.jsx` | Sidebar 底部的"GitHub/Discord/Docs"快捷链接条；管理员可自定义图标顺序 |
| **UserMenu** | `components/UserMenu/index.jsx` | 右上角用户头像菜单（仅多用户模式），包裹 children 路由 |
| **UserButton** | `components/UserMenu/UserButton/index.jsx` | 头像按钮 + 下拉菜单（账号、注销） |
| **AccountModal** | `components/UserMenu/AccountModal/index.jsx` | 修改密码、上传头像、个人资料 |
| **PrivateRoute** | `components/PrivateRoute/index.jsx` | 路由守卫；按 single/multi 模式判定权限，未登录跳 `/login`，未完成 onboarding 跳 `/onboarding`，内含 `AdminRoute` 与 `ManagerRoute` 变种 |
| **ModalWrapper** | `components/ModalWrapper/index.jsx` | 通用模态遮罩；统一 z-index、关闭逻辑、动画 |
| **Modals/NewWorkspace.jsx** | `components/Modals/NewWorkspace.jsx` | 新建工作区表单 + `useNewWorkspaceModal` hook |
| **Modals/Password/** | `components/Modals/Password/` | 登录密码表单（`SingleUserAuth.jsx` 单用户；`MultiUserAuth.jsx` 多用户） |
| **Modals/DisplayRecoveryCodeModal/** | 同名目录 | 显示一次性恢复码（用户首次设置密码时） |
| **Modals/ManageWorkspace/** | 见下方详细段落 | 工作区管理大模态（文档管理 + 数据连接器） |

#### 详解：Sidebar（`components/Sidebar/index.jsx`）

主侧栏，所有页面（除登录/onboarding）共用。

- **关键 props**：无（自闭合组件，靠 Context 取数据）
- **依赖 hooks**：`useUser()`（取用户）、`useLogo()`（取自定义 Logo）、`useSidebarToggle()`（折叠状态）、`useNewWorkspaceModal()`（新建弹窗）
- **子组件**：`ActiveWorkspaces`（工作区列表）、`SearchBox`、`NewWorkspaceModal`、`SettingsButton`、`Footer`
- **响应式**：桌面侧抽屉、移动端 hamburger 顶栏（两套 markup）
- **持久化**：折叠状态写 `localStorage`，工作区顺序写 `anythingllm-workspace-order`

### B. 聊天体验类

| 组件 | 路径 | 说明 |
|---|---|---|
| **WorkspaceChat** | `components/WorkspaceChat/index.jsx` | 工作区聊天主组件入口，见下方详细段落 |
| **LoadingChat** | `components/WorkspaceChat/LoadingChat/` | 聊天历史加载时的骨架屏 |
| **ChatContainer** | `components/WorkspaceChat/ChatContainer/index.jsx` | 聊天核心容器，组合 `ChatHistory + PromptInput + Sidebar/SourcesSidebar/MemoriesSidebar` |
| **DnDWrapper** | `components/WorkspaceChat/ChatContainer/DnDWrapper/` | 拖拽上传文件的 Context Provider，包裹 ChatContainer |
| **PromptInput** | `components/WorkspaceChat/ChatContainer/PromptInput/index.jsx` | 输入框；包含 `AgentMenu`（@agent 触发）、`AttachItem`（附件按钮）、`Attachments`（附件预览）、`SpeechToText`（话筒）、`StopGenerationButton`、`TextSizeMenu`、`LLMSelector`（运行时选模型）、`ToolsMenu` |
| **ChatHistory** | `components/WorkspaceChat/ChatContainer/ChatHistory/index.jsx` | 历史消息列表，含 `HistoricalMessage`、`PromptReply`、`StatusResponse`、`ThoughtContainer`（折叠式思考链）、`Citation`、`Chartable`（数据图表）、`FileDownloadCard`、`ClarifyingQuestion`（澄清问卷）、`ToolApprovalRequest`（工具批准请求）、`ModelRouteNotification`、`MessageActionsContext.jsx`（复制/重发/编辑动作 context） |
| **SourcesSidebar** | `components/WorkspaceChat/ChatContainer/SourcesSidebar/` | 引用源面板：`SourceItem` + `MobileCitationModal`（手机端） |
| **MemoriesSidebar** | `components/WorkspaceChat/ChatContainer/MemoriesSidebar/` | 记忆面板：`MemoriesContext.jsx` 提供数据、`MemoryCard`/`MemoryModal`/`MemoryTabs`、`PersonalizationToggle` |
| **ChatSettingsMenu** | `components/WorkspaceChat/ChatContainer/ChatSettingsMenu/` | 聊天上方的设置浮层（`Memories`、`TextSize`） |
| **TextSizeMenu** | `components/WorkspaceChat/ChatContainer/TextSizeMenu/` | 字号选择菜单（小/中/大） |
| **WorkspaceModelPicker** | `components/WorkspaceChat/ChatContainer/WorkspaceModelPicker/` | 工作区维度的默认模型快速切换 |
| **ChatTooltips** | `components/WorkspaceChat/ChatContainer/ChatTooltips/` | 收纳聊天里所有 `react-tooltip` 注册 |
| **ChatBubble** | `components/ChatBubble/index.jsx` | 单条消息气泡（设置预览页等独立场景用） |
| **DefaultChat** | `components/DefaultChat/index.jsx` | 无工作区时的默认欢迎页（含 onboarding 提示、新建工作区入口） |
| **CanViewChatHistory** | `components/CanViewChatHistory/index.jsx` | 高阶组件 / 守卫：在多用户模式下根据后端配置决定是否展示聊天历史 |

#### 详解：WorkspaceChat（`components/WorkspaceChat/index.jsx`）

工作区聊天入口，被 `pages/WorkspaceChat` 路由直接挂载。

- **关键 props**：`loading: boolean`、`workspace: object | null`
- **内部状态**：`loaded`（保存当前 `{ key, workspace, threadSlug, history }`，让旧聊天延迟卸载避免闪烁）
- **依赖**：`Workspace.chatHistory` / `Workspace.threads.chatHistory`（取历史）、`TTSProvider`、`DnDFileUploaderProvider`、`useWatchForAutoPlayAssistantTTSResponse`
- **副作用**：注册 `setEventDelegatorForCodeSnippets`（代码块"复制"事件代理，挂在 document 上）
- **错误 fallback**：workspace=null 时弹"Workspace not found"模态 + 返回首页按钮

#### 详解：ChatContainer/ChatHistory（`ChatContainer/ChatHistory/index.jsx`）

聊天主区右半侧，承载所有可见消息渲染。子组件清单：

- `HistoricalMessage` — 已保存的消息（user/assistant）
- `PromptReply` — 流式渲染中的助手回复气泡
- `StatusResponse` — Agent 中间状态（搜索中、调用工具中…）
- `ThoughtContainer` — `<think>…</think>` 思考链，可折叠（导出 `THOUGHT_REGEX_COMPLETE` 供他处过滤）
- `Citation` — 引用条目（点击进 `SourcesSidebar`）
- `Chartable` — 数据可视化结果（Recharts）
- `FileDownloadCard` — Agent 生成的文件下载卡
- `ClarifyingQuestion` — Agent 反问澄清交互（带 `useTimeoutProgress` 倒计时）
- `ToolApprovalRequest` — MCP 工具调用前的批准 UI
- `ModelRouteNotification` — Model Router 命中提示
- `MessageActionsContext.jsx` — 复制/重发/编辑/TTS 等行内动作的 Context

### C. AI 提供商选择器（核心）

四个并列模块结构完全一致：一个 `*Item` 卡片 + 多个 `*Options/` 子目录（每家 provider 一个配置 UI），在 onboarding 与 settings 共用。

#### `components/LLMSelection/`（41 家 LLM 提供商）
- `LLMItem` —— 选择列表卡片项（图标 + 名称 + 描述 + 选中态）
- `LLMProviderOption` —— provider 列表项（用于设置页的搜索式选择）
- 每家 provider 一个 `XxxOptions/index.jsx`，组件接收 `settings`（当前已存配置），渲染输入框（base URL、API key、model 选择等）；提交时 form 序列化由父级 `pages/GeneralSettings/LLMPreference` 或 onboarding 统一处理。
- 覆盖：Anthropic、ApiPie、AwsBedrock、AzureAi、Cerebras、CohereAi、CometApi、DeepSeek、DockerModelRunner、DPAIS、FireworksAi、Foundry、Gemini、GenericOpenAi、GiteeAI、Groq、HuggingFace、KoboldCPP、Lemonade、LiteLLM、LMStudio、LocalAi、Minimax、Mistral、ModelRouter、MoonshotAi、NovitaLLM、NvidiaNim、Ollama、OpenAi、OpenRouter、Perplexity、PPIO、PrivateMode、SambaNova、TextGenWebUI、TogetherAi、XAi、ZAi。
- 本地服务类（Ollama、LMStudio、LocalAi、KoboldCPP、Lemonade、DPAIS、NvidiaNim、DockerModelRunner、Foundry）多数使用 `useProviderEndpointAutoDiscovery` 自动探测 `127.0.0.1` 等常见地址。

#### `components/EmbeddingSelection/`（14 家 Embedder）
- `EmbedderItem` —— 选择卡片
- Options 子目录：AzureAi、Cohere、Gemini、GenericOpenAi、Lemonade、LiteLLM、LMStudio、LocalAi、MistralAi、NativeEmbedding（内置 `Xenova/transformers`）、Ollama、OpenAi、OpenRouter、VoyageAi。

#### `components/VectorDBSelection/`（10 家向量库）
- `VectorDBItem` —— 选择卡片
- Options：AstraDB、ChromaCloud、ChromaDB、LanceDB、MilvusDB、PGVector、PineconeDB、QDrantDB、Weaviate、ZillizCloud。

#### `components/TranscriptionSelection/`（语音转文本）
- `NativeTranscriptionOptions` —— 内置 whisper
- `OpenAiOptions` —— OpenAI whisper API

### D. 媒体与录入

| 组件 | 路径 | 说明 |
|---|---|---|
| **SpeechToText** | `components/SpeechToText/` | 语音输入按钮（PromptInput 子组件）。子目录每家 STT 提供商：`BrowserNative/`（浏览器内置 `webkitSpeechRecognition`）、`DeepgramOptions/`、`GenericOpenAiOptions/`、`LemonadeOptions/`、`OpenAiOptions/` |
| **TextToSpeech** | `components/TextToSpeech/` | 朗读按钮 + 各 TTS 后端配置：`BrowserNative/`（`speechSynthesis`）、`ElevenLabsOptions/`、`KokoroOptions/`、`OpenAiOptions/`、`OpenAiGenericOptions/`、`PiperTTSOptions/`（浏览器内本地 piper，配 `utils/piperTTS/`） |
| **ImageLightbox** | `components/ImageLightbox/index.jsx` | 图片放大查看；点击聊天/附件中图片触发 |

### E. 杂项

| 组件 | 路径 | 说明 |
|---|---|---|
| **Preloader** | `components/Preloader.jsx` | 通用 loading 旋转组件，导出 `Preloader` 与 `FullScreenLoader` 两种尺寸 |
| **UserIcon** | `components/UserIcon/index.jsx` | 用户/工作区头像；自动用 `usePfp` 或回退到 `user.svg`/`workspace.svg` |
| **SettingsButton** | `components/SettingsButton/index.jsx` | Sidebar 底部齿轮按钮，跳 `/settings/...`；管理员/普通用户跳目的地不同 |
| **ErrorBoundaryFallback** | `components/ErrorBoundaryFallback/index.jsx` | React Error Boundary 报错页（红屏 + 错误信息 + 重试） |
| **KeyboardShortcutsHelp** | `components/KeyboardShortcutsHelp/index.jsx` | 监听 `KEYBOARD_SHORTCUTS_HELP_EVENT`，弹出快捷键速查表 |
| **ContextualSaveBar** | `components/ContextualSaveBar/index.jsx` | 通用"未保存更改"顶部条；表单页用它统一保存/丢弃交互 |
| **ProviderPrivacy** | `components/ProviderPrivacy/` | provider 选择后的"隐私声明" UI；`constants.js` 集中存每家 provider 的数据流向描述（什么会发出去、是否训练） |
| **ChangeWarning** | `components/ChangeWarning/index.jsx` | 切换 vector db / embedder 等"破坏性"动作前的二次确认条 |
| **CommunityHub** | `components/CommunityHub/` | 社区中心相关模态：`PublishEntityModal/`（含 `AgentFlows`、`SlashCommands`、`SystemPrompts` 三种发布对话框）、`UnauthenticatedHubModal/`（未登录提示） |
| **DataConnectorOption** | `components/DataConnectorOption/` | 数据连接器选择卡（仅渲染 + 媒体常量），`media/index.js` 导出每家连接器图标 (`github.svg`、`gitlab.svg`、`confluence.jpeg`、`youtube.svg`、`drupalwiki.jpg`、`obsidian.png`、`paperless-ngx.jpeg`、通用 `link.svg`) |
| **Modals/ManageWorkspace/** | 见下 | 工作区"管理文档/连接器"大模态 |

#### 详解：Modals/ManageWorkspace（`components/Modals/ManageWorkspace/index.jsx`）

工作区右上角"管理"按钮弹出的大模态，两个 Tab：

- `Documents/` —— 文档库
  - `index.jsx` 总入口
  - `Directory/index.jsx` 源目录（含 `FileRow`、`FolderRow`、`FolderSelectionPopup`、`ContextMenu`、`NewFolderModal`、`MoveToFolderIcon.jsx`、`utils.js`）
  - `WorkspaceDirectory/` 已加入此工作区的目录
  - `UploadFile/index.jsx` 上传区 + `FileUploadProgress/` 进度条
- `DataConnectors/` —— 外部数据源
  - `ConnectorOption/` 连接器卡片
  - `Connectors/` 每家连接器表单：`Confluence`、`DrupalWiki`、`Github`、`Gitlab`、`Obsidian`、`PaperlessNgx`、`WebsiteDepth`、`Youtube`

### F. components/contexts 与 components/lib

#### `components/contexts/`
- **TTSProvider.jsx** — TTS 设置的 Context Provider；在 WorkspaceChat 顶层挂载，避免每条消息上的 TTS 按钮各自请求 `System.keys()`。同时导出 `useWatchForAutoPlayAssistantTTSResponse`（监听 `ASSISTANT_MESSAGE_COMPLETE_EVENT` 自动朗读新回复）。

#### `components/lib/` —— 真正"无业务"的原子组件
- **CTAButton/** — 主按钮（高亮强调，用于"保存"、"确认"）
- **Toggle/** — 受控开关，主题色统一
- **ModelTable/** — 模型清单表格（`layout.jsx` 表头 + `loading.jsx` 骨架），用于 `pages/Admin/Logging`、API key 等
- **MonoProviderIcon/** — 灰度 provider 图标（settings sidebar 用，与 media/llmprovider 彩色版本对应）
- **QuickActions/** — 快捷操作按钮组（常用于设置页的 hero 区）
- **SuggestedMessages/** — DefaultChat 上方的"建议消息"按钮组（管理员可在 workspace 设置中配置）

---

## 3. hooks/ 详解

每个 hook 一个文件，统一 `default export` 或命名导出。

#### `useUser`
- **签名**：`useUser() => { user, ...store }`
- **职责**：从 `AuthContext` 取当前登录用户
- **用例**：判定角色 (admin/manager/default)、判定登录状态

#### `useTheme`
- **签名**：`useTheme() => { theme, setTheme, availableThemes, isLight }`
- **职责**：管理 `system|light|dark` 三态主题；监听 OS `prefers-color-scheme` 变化；写 `localStorage.theme`；切换时派发 `REFETCH_LOGO_EVENT`
- **快捷键**：开发模式按 `⌘ + .` 在 light/dark 间切换

#### `useLogo`
- 从 `LogoContext` 取 `{ logo, setLogo, loginLogo, isCustomLogo }`，支持管理员上传自定义 Logo

#### `usePfp`
- 从 `PfpContext` 取头像 `{ pfp, setPfp }`

#### `useQuery`
- 一行包装：`new URLSearchParams(window.location.search)`

#### `useModal`
- 极简：`{ isOpen, openModal, closeModal }`，给独立模态用

#### `useAppVersion`
- 异步取 `System.fetchAppVersion()`，返回 `{ version, isLoading }`，给 Footer 显示版本

#### `useLanguageOptions`
- 返回 `{ currentLanguage, supportedLanguages, getLanguageName, changeLanguage }`，封装 i18next 切语言

#### `useLoginMode`
- 嗅探 localStorage 中 `user` 与 `token` 的组合判断当前模式：`"multi"` / `"single"` / `null`（未登录）

#### `useOnboardingComplete`
- 命名函数 `useRedirectToHomeOnOnboardingComplete()`：若 `System.isOnboardingComplete()` 为 true 自动跳首页（onboarding 路由用）

#### `usePolling`
- **签名**：`usePolling(callback, intervalMs, enabled = true)`
- **职责**：tab 可见时轮询，隐藏自动暂停，可见即刻触发一次

#### `usePrefersDarkMode`
- 一次性读 `matchMedia('(prefers-color-scheme: dark)')`

#### `useCopyText`
- **签名**：`useCopyText(delay = 2500) => { copyText, copied }`
- **职责**：复制 markdown 为富文本（剥离 `<think>` 块），`copied` 短暂 true 用于动画

#### `useChatContainerQuickScroll`
- 注册 `⌘/Ctrl + ↑/↓` 全局快捷键，分别滚到聊天顶部/底部；返回 `{ chatHistoryRef }` 给 ChatHistory 用

#### `useChatHistoryScrollHandle`
- `useImperativeHandle` 包装，把 `scrollToTop` / `scrollToBottom` 暴露给父组件 ref

#### `useScrollActiveItemIntoView`
- `{ isActive, behavior, block } => { ref }`，元素变为 active 时自动 scrollIntoView

#### `useCommunityHubAuth`
- 检查 `CommunityHub.getSettings()` 是否有 `connectionKey`，返回 `{ isAuthenticated, loading }`

#### `useGetProvidersModels`
- 取当前 provider 的可用模型列表（带本地缓存 + 大模型按 organization 分组）
- 导出 `DISABLED_PROVIDERS = ["azure", "textgenwebui", "bedrock"]`

#### `useProviderEndpointAutoDiscovery`
- 本地 provider（Ollama 等）的"自动探测 base URL"通用 hook；并发尝试常见端口，返回首个成功
- 输入：`{ provider, initialBasePath, initialAuthToken, ENDPOINTS }`

#### `useSimpleSSO`
- 取 `System.keys()` 中的 `SimpleSSOEnabled / SimpleSSONoLogin / SimpleSSONoLoginRedirect`，登录页用于决定是否直接跳转 SSO

#### `usePromptInputStorage`
- 把 PromptInput 的草稿绑定到 `localStorage.USER_PROMPT_INPUT_MAP[threadSlug || workspaceSlug]`，防止误关丢失（带 lodash.debounce）

#### `useTextSize`
- 读 `localStorage.anythingllm_text_size`（small/normal/large），返回 `{ textSize, textSizeClass }`；监听自定义事件触发更新

#### `useTimeoutProgress`
- `(timeoutMs, { active, onTimeout, intervalMs }) => progressPercent (0-100)`；倒计时进度条 hook，给 `ClarifyingQuestion`、`ToolApprovalRequest` 用

#### `useWebPushNotifications`
- 注册 Service Worker 与 PushManager，调用 `${API_BASE}/web-push/subscribe` 写后端；导出 `subscribeToPushNotifications`

---

## 4. utils/ 详解

### 全局常量与请求
- **`constants.js`** —— `API_BASE`、`AUTH_USER/TOKEN/TIMESTAMP`、`APPEARANCE_SETTINGS`、各种本地 provider 默认 URL 列表（`OLLAMA_COMMON_URLS` 等）、`POPUP_BROWSER_EXTENSION_EVENT`
- **`paths.js`** —— **唯一的路由路径常量表**，整个前端跳转都用 `paths.workspace.chat(slug)` 等；同时收纳 `github()`、`docs()`、`discord()` 等外链；导出 `isPathMatch(href, pathname)` 判定当前激活
- **`request.js`** —— `baseHeaders()`（自动塞 `Authorization: Bearer <token>`）、`userFromStorage()`、`safeJsonParse()`
- **`session.js`** —— `validateSessionTokenForUser()`，调 `/system/check-token` 验证当前 token 是否有效
- **`toast.js`** —— `react-toastify` 封装，统一暗/亮色主题、位置 `bottom-center`

### 业务工具
- **`chat/index.js`** —— **`handleChat` 流式消息处理器**，根据后端推送 `type`（`abort`/`statusResponse`/`textResponse`/`textResponseChunk`/`modelRouteNotification` 等）更新 chatHistory；导出 `ABORT_STREAM_EVENT`
- **`chat/markdown.js`** —— `markdown-it` + `highlight.js` + KaTeX 渲染，自动加代码复制按钮；遵循 `Appearance.get('renderHTML')` 决定是否信任 HTML
- **`chat/purify.js`** —— DOMPurify 配置
- **`chat/agent.js`** —— Agent 消息的特殊渲染逻辑
- **`chat/messageToSpeech.js`** —— 把消息内容转换成给 TTS 用的纯文本
- **`chat/plugins/markdown-katex.js`** —— markdown-it 的 KaTeX 插件
- **`chat/hljs-libraries/`** —— 给 highlight.js 注册的自定义语言（svelte 等）
- **`chat/themes/`** —— `github.css` + `github-dark.css` 代码主题
- **`piperTTS/index.js` + `worker.js`** —— 浏览器内运行的 Piper TTS（Worker 模式），与 `components/TextToSpeech/PiperTTSOptions/` 配套
- **`clipboard.js`** —— `copyMarkdownAsRichText()`，同时写 `text/html` 与 `text/plain` 两种 MIME，粘到 Word/Notion 保留富文本
- **`directories.js`** —— `formatDate()` / `formatDateTimeAsMoment()`（moment.js 封装）
- **`numbers.js`** —— `numberWithCommas` / `nFormatter`（紧凑制 `1.2K`）/ `dollarFormat` / `toPercentString`
- **`types.js`** —— `castToType(key, value)`，根据已知字段名把字符串转 number/float（如 `openAiTemp`、`similarityThreshold`、`topN`）
- **`username.js`** —— Unix 风格用户名校验（`USERNAME_REGEX`、`USERNAME_PATTERN`、长度 2-32）
- **`keyboardShortcuts.js`** —— 全局快捷键表 `SHORTCUTS`（`⌘+,`/`⌘+H`/`⌘+I`/`⌘+K` 等）+ `isMac` 判定 + `KeyboardShortcutWrapper` 组件 + `KEYBOARD_SHORTCUTS_HELP_EVENT`

---

## 5. models/ —— 前端 API 客户端

全部位于 `frontend/src/models/`，统一导入 `API_BASE`（来自 `utils/constants.js`，默认 `/api`）与 `baseHeaders`（自动注入 token），按业务 `fetch()` 后端 `server/endpoints/<同名>.js`。失败一律 `.catch()` 返回带 `error/success` 字段的对象，**不抛出**。

#### `models/admin.js`
- 对应后端：`endpoints/admin.js`
- 暴露方法：`users / newUser / updateUser / deleteUser / invites / newInvite / disableInvite / workspaces / workspaceUsers / updateUsersInWorkspace / workspaceManageUsers / newSystemPromptVariable / updateSystemPromptVariable / deleteSystemPromptVariable`
- 用途：多用户管理员控制台

#### `models/agentFlows.js`
- 对应后端：`endpoints/agentFlows.js`
- 暴露方法：`saveFlow / listFlows / getFlow / deleteFlow / toggleFlow / executeFlow`

#### `models/agentSkillWhitelist.js`
- 对应后端：`endpoints/agentSkillWhitelist.js`
- 暴露方法：`addToWhitelist / removeFromWhitelist / getWhitelist`

#### `models/appearance.js`
- **本地** localStorage 封装（不调后端），管理 `APPEARANCE_SETTINGS` JSON
- 暴露：`get(key) / set(key, value) / getSettings()`，可选 key：`showScrollbar / autoSubmitSttInput / autoPlayAssistantTtsResponse / enableSpellCheck / renderHTML`

#### `models/browserExtensionApiKey.js`
- 对应后端：`endpoints/browserExtension.js`
- 暴露：`getAll / create / delete / revoke`，用于 Chrome 扩展接入

#### `models/communityHub.js`
- 对应后端：`endpoints/communityHub.js`
- 暴露：`getItemFromImportId / getSettings / saveSettings / importItem / publishItem`

#### `models/dataConnector.js`
- 对应后端：`endpoints/extensions/dataConnectors.js`
- 嵌套结构：`github.branches / github.collect`、`gitlab.*`、`youtube.*`、`websiteDepth.*`、`confluence.*`、`obsidian.*`、`drupalwiki.*`、`paperlessngx.*`

#### `models/document.js`
- 对应后端：`endpoints/document.js`
- 暴露：`createFolder / moveToFolder / getDocumentByName / metadataForWorkspace / uploadLink / uploadFile / pinDocument`

#### `models/embed.js`
- 对应后端：`endpoints/embed.js` + `endpoints/embedManagement.js`
- 暴露：`embeds / newEmbed / updateEmbed / deleteEmbed / chats / deleteChat / sendChatFeedback`，给可嵌入 widget 的管理面板用

#### `models/files.js`
- 对应后端：`endpoints/storedFiles.js`
- 暴露：`download(storageFilename)`，下载 Agent 生成的产物

#### `models/googleAgentSkills.js`
- 对应后端：`endpoints/googleAgentSkills.js`
- 暴露：`gmail.getStatus / gmail.saveCredentials / gmail.handleOAuthCallback / gmail.deleteConfig`（同结构还有 Calendar 等子命名空间）

#### `models/invite.js`
- 对应后端：`endpoints/invite.js`
- 暴露：`checkInvite / acceptInvite`，**不**带 token（注册前接口）

#### `models/mcpServers.js`
- 对应后端：`endpoints/mcpServers.js`
- 暴露：`forceReload / listServers / startServer / stopServer / deleteServer / toggleTool`，控制 MCP Hypervisor

#### `models/memory.js`
- 对应后端：`endpoints/memory.js`
- 暴露：`list / create / update / delete / toggle`，工作区/全局记忆 CRUD

#### `models/mobile.js`
- 对应后端：`endpoints/mobile.js`
- 暴露：`connections / approve / disconnect`，移动端 device 配对

#### `models/modelRouter.js`
- 对应后端：`endpoints/modelRouter.js`
- 暴露：`getAll / get / create / update / delete / test`，Model Router CRUD

#### `models/outlookAgent.js`
- 对应后端：`endpoints/outlookAgent.js`
- 暴露：`saveCredentials / handleOAuthCallback / getStatus / deleteConfig`

#### `models/promptHistory.js`
- 对应后端：`endpoints/system.js`（system prompt history 子路由）
- 暴露：`list / restore / delete`

#### `models/scheduledJobs.js`
- 对应后端：`endpoints/scheduledJobs.js`
- 暴露：`list / get / create / update / delete / run / history`

#### `models/system.js`
- **本前端最重的 model**，对应后端：`endpoints/system.js`
- 含 `cacheKeys`（一组 localStorage key 命名）
- 代表方法：`ping / totalIndexes / isOnboardingComplete / markOnboardingComplete / keys / setupComplete / requestToken / recoverAccount / resetPassword / customModels / updateSystem / fetchAppVersion / canDeleteWorkspaces / checkDocumentProcessorOnline / acceptedTOU` + 大量设置类 setters
- 几乎所有 onboarding/Settings 页都会调它

#### `models/systemPromptVariable.js`
- 对应后端：`endpoints/system.js` 下的变量子路由
- 暴露：`all / create / update / delete`，工作区系统提示词模板变量

#### `models/telegram.js`
- 对应后端：`endpoints/telegram.js`
- 暴露：`getConfig / saveConfig / testConnection / deleteConfig`

#### `models/workspace.js`
- **聊天链路的核心**，对应后端：`endpoints/workspaces.js` + `endpoints/chat.js`
- 顶层暴露：`new / update / modifyEmbeddings / chatHistory / streamChat / sendChatFeedback / delete / wipeChat / uploadPfp / removePfp / setPinForDocument / forkThread / generateApiKey` 等
- 子命名空间 `threads`（实际委托给 `WorkspaceThread`）
- 包含常量：`workspaceOrderStorageKey`（侧栏排序）、`maxContextWindowLimit = 0.8`
- 关键方法 **`streamChat({slug}, message, handleChat, attachments)`** 用 `@microsoft/fetch-event-source` 处理 SSE 流，监听 `ABORT_STREAM_EVENT` 中断

#### `models/workspaceThread.js`
- 对应后端：`endpoints/workspaceThreads.js`
- 暴露：`all / new / update / delete / chatHistory / streamChat / fork`
- 与 `Workspace.streamChat` 同形参，仅多一个 `threadSlug`

#### `models/experimental/agentPlugins.js`
- 对应后端：`endpoints/experimental/agentPlugins.js`
- 暴露：`toggleFeature(hubId, active)`，社区中心 Agent 插件启停

#### `models/experimental/liveSync.js`
- 对应后端：`endpoints/experimental/liveSync.js`
- 暴露：`toggleFeature(updatedStatus)`、`getRunsForDocument(...)` 等；含 `featureFlag = "experimental_live_file_sync"`

#### `models/utils/dmrUtils.js`
- 对应后端：`endpoints/utils/dmr.js`
- 暴露：`download(modelId, progressCallback)`，Docker Model Runner 模型下载（带 SSE 进度）

#### `models/utils/lemonadeUtils.js`
- 对应后端：`endpoints/utils/lemonade.js`
- 同上结构，Lemonade 平台模型下载

---

## 6. i18n 国际化

### `i18n.js` 初始化
```javascript
i18next
  .use(initReactI18next)
  .use(LanguageDetector)       // 自动嗅探 navigator.language
  .init({
    fallbackLng: "en",          // 找不到 key → 英文
    debug: import.meta.env.DEV,
    defaultNS,                  // "common"
    resources,                  // 来自 locales/resources.js
    lowerCaseLng: true,
    interpolation: { escapeValue: false },
  });
```

### `locales/` 目录结构
- 每语言一个目录：`<lang>/common.js`（导出 default JS 对象）
- `resources.js` 静态 import 所有语言并组装 `{ [lang]: { common: <obj> } }`，导出 `defaultNS = "common"` 与 `resources`
- 英文 `en/common.js` 约 **1894 行**，是 ground-truth（所有 key 必须先在 en 里定义）

### 支持语言（25 种）
英语 `en`、简体中文 `zh`、繁体中文 `zh-tw`、西班牙语 `es`、德语 `de`、法语 `fr`、韩语 `ko`、爱沙尼亚语 `et`、俄语 `ru`、意大利语 `it`、葡萄牙语（巴西） `pt`、希伯来语 `he`、荷兰语 `nl`、越南语 `vi`、波斯语 `fa`、土耳其语 `tr`、阿拉伯语 `ar`、丹麦语 `da`、日语 `ja`、拉脱维亚语 `lv`、波兰语 `pl`、罗马尼亚语 `ro`、捷克语 `cs`、立陶宛语 `lt`、加泰罗尼亚语 `ca`。

### key 命名约定
- 嵌套对象层级 = 业务功能：`"workspaces.new.title"`、`"settings.llm-preferences.title"`
- 动态 key（如快捷键名）必须登记在 `findUnusedTranslations.mjs` 的 `DYNAMIC_KEY_ALLOWLIST` 中
- 翻译缺失会回退英文（不会渲染空字符串）

### 配套脚本（**根目录 `package.json`**）
- `yarn translations:verify` —— 对照 en/common.js 校验所有语言的 key/类型一致，CI 必跑
- `yarn translations:normalize` —— 重新规范化 en/common.js 排序 + 跑 lint + verify
- `yarn translations:prune` —— **删除** en 里没有任何代码引用的 key（含 `DYNAMIC_KEY_ALLOWLIST` 兜底）
- `yarn translations:create` —— 调 `extras/translator/` 用 AI 一次性补全所有非英文 key

---

## 7. media/

按用途分子目录，全部通过 `import xxx from "@/media/..."` 在组件中引用（Vite 处理为构建产物 URL）：

| 子目录 | 内容 | 用途 |
|---|---|---|
| `logo/` | `anything-llm.png / -dark.png / -icon.png / -infinity.png` | 应用 Logo（深/浅/方形/动效） |
| `illustrations/` | `community-hub.png`、`login-logo.svg / -light.svg` | 装饰插画 |
| `llmprovider/` | 39 个 LLM 提供商 logo（`openai.png`、`anthropic.png`、`ollama.png` …） | `LLMSelection` 卡片图标 |
| `embeddingprovider/` | `voyageai.png` 等少数非共享的 embedder 图标（其余复用 `llmprovider/`） | `EmbeddingSelection` |
| `vectordbs/` | 9 个向量库图标（`chroma.png`、`pinecone.png`、`pgvector.png` …） | `VectorDBSelection` |
| `ttsproviders/` | `deepgram.png`、`elevenlabs.png`、`generic-openai.png`、`kokoro.png`、`piper.png` | TTS 选择卡片 |
| `agents/` | `file-system.png`、`generate-charts.png`、`sql-agent.png`、`mcp-logo.svg` 等 8 张 | Agent skill 介绍页/Settings 工具卡片 |
| `dataConnectors/` | `confluence.png`、`drupalwiki.png`、`obsidian.png`、`paperlessngx.png`（其他在 `components/DataConnectorOption/media/`） | 数据连接器图标补充 |
| `animations/` | `agent-animation.webm`、`router-animation.webm`、`thinking-animation.webm` + 静态 fallback | onboarding/欢迎页背景动效 |
| `announcements/` | `placeholder-1/2/3.png` | 应用内公告轮播 |

**引用方式**：所有图片均通过 ES `import` 进 JSX（`import logo from "@/media/llmprovider/openai.png"; <img src={logo} />`），不放 `public/`。

---

## 8. 新人快速导航表

| 我想做什么 | 应该看哪里 |
|---|---|
| 改 Sidebar 项目顺序/外观 | `components/Sidebar/` + `components/Sidebar/ActiveWorkspaces/` |
| 加一家新 LLM 的配置 UI | 在 `components/LLMSelection/<NewName>Options/index.jsx` 新建，模仿 `OpenAiOptions/`；再注册到 onboarding `pages/OnboardingFlow/Steps/LLMPreference/` |
| 加一个新 Embedder/VectorDB/Transcription | 对应 `components/{EmbeddingSelection,VectorDBSelection,TranscriptionSelection}/<Name>Options/` 新建 |
| 加一个 TTS/STT 提供商 | `components/{TextToSpeech,SpeechToText}/<Name>Options/` |
| 给新页面接后端 API | 新建 `models/<name>.js`，里面用 `fetch(\`${API_BASE}/...\`, { headers: baseHeaders() })`，对应后端 `server/endpoints/<同名>.js` |
| 加新路由路径 | 编辑 `utils/paths.js`，新增方法返回字符串；**所有跳转**都从这里出 |
| 加新键盘快捷键 | 编辑 `utils/keyboardShortcuts.js` 的 `SHORTCUTS`，必要时把 translation key 加进 `findUnusedTranslations.mjs` 白名单 |
| 改主题/暗色模式逻辑 | `hooks/useTheme.js` + `index.css`（Tailwind theme vars） |
| 改流式聊天解析 | `utils/chat/index.js`（`handleChat`） + `models/workspace.js` 的 `streamChat` |
| 改 Markdown / 代码高亮 | `utils/chat/markdown.js` + `utils/chat/themes/*.css` |
| 加新数据连接器 | 后端 `collector/extensions/` 新增 + 前端 `components/Modals/ManageWorkspace/DataConnectors/Connectors/<Name>/` 新增表单 + `models/dataConnector.js` 加方法 + `components/DataConnectorOption/media/` 加图标 |
| 加新 i18n 翻译 | 先在 `locales/en/common.js` 加 key，再 `yarn translations:create` 生成各语言，最后 `yarn translations:verify` |
| 加新 Modal | 用 `components/ModalWrapper/` 包裹；放 `components/Modals/<Name>/` 或就近放业务目录 |
| 在 PromptInput 加新按钮 | `components/WorkspaceChat/ChatContainer/PromptInput/` 下加子组件，再到 `PromptInput/index.jsx` 注册 |
| 加全局轮询任务 | 用 `hooks/usePolling.js`，自动 tab 不可见时暂停 |
| 改 PWA / 推送 | `hooks/useWebPushNotifications.js` + 根 `PWAContext.jsx` |
