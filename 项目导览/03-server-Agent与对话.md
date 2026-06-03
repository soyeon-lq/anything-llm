# 03 · Server Agent 与对话编排

> **范围**：`server/utils/{chats, DocumentManager, agents, agentFlows, MCP, memories}`
> **作用**：AnythingLLM 后端的"对话大脑"——从把用户文字翻译成检索 + LLM 调用，到驱动多 Agent 工具循环，再到无代码工作流和外部 MCP 工具的接入，全部集中在这一层。
> **不在本文范围**：LLM/向量库的具体适配（看 `02-server-AI与向量层.md`）、HTTP 路由（看 `01-server-入口与endpoints.md`）。

---

## 1. 模块总览

这一层位于 `endpoints/`（HTTP/WebSocket 路由）与 `AiProviders/`、`vectorDbProviders/`（外部能力）之间。endpoints 把请求收下来后，几乎所有"做事"的逻辑都委托给这里：检索哪些文档、拼什么 system prompt、调哪个模型、要不要进入 agent 循环、agent 调了哪些工具、最后把回答写回 DB 并流给前端。

AnythingLLM 一共有 **三种对话形态**，对应三条主链路：

| 模式 | 入口 | 实现 | 适用场景 |
|---|---|---|---|
| **普通 RAG 对话** | `chats/stream.js`（流式）、`chats/apiChatHandler.js`（同步） | 检索 → 拼 prompt → 一次性问 LLM | 99% 的工作区聊天，无工具调用 |
| **Agent 对话** | `chats/agents.js` 检测到 `@agent` 或 native tool calling → `agents/index.js::AgentHandler` | 多轮 tool-calling 循环，可调内置插件/MCP/导入插件 | 用户要求"上网搜""查数据库""存文件" |
| **Agent Flow** | 作为 agent 的一个 tool 暴露：`agentFlows/index.js::loadFlowPlugin` | 解释执行 JSON 配置：start → apiCall → llmInstruction → webScraping | 把固定流程沉淀为可复用"无代码工作流" |

三者并非互斥：Agent Flow 实质上是被注册成一个 agent 工具的 JSON 解释器；MCP 工具同样被适配成 agent 工具。统一在 `aibitat`（自研多 Agent 编排框架）里调度。

**aibitat 是什么**：`server/utils/agents/aibitat/index.js` 第 15 行起，是 AnythingLLM 借鉴 Microsoft Autogen 的命名风格自研的多 agent 框架。核心抽象是 **agent**（带 role + functions 的角色）、**channel**（多 agent 聊天室）、**function**（可调用工具）、**plugin**（往 aibitat 实例上挂功能的扩展点）。所有 LLM 调用、工具循环、流式推送都通过它的 EventEmitter 串起来。

---

## 2. chats/ —— 对话编排核心

```
chats/
├── index.js              共用工具（slash 命令、历史拉取、prompt 拼装）
├── stream.js             浏览器走的「流式工作区聊天」入口
├── apiChatHandler.js     开发者 API（/v1/workspace/.../chat）的同步入口
├── openaiCompatible.js   OpenAI-compatible（/v1/chat/completions）兼容入口
├── embed.js              嵌入式 Widget 的聊天入口
├── agents.js             检测「应该把这次对话转交 agent」并写出 websocket 升级帧
└── commands/
    └── reset.js          /reset 命令实现
```

### 2.1 流式 vs 非流式 vs 嵌入式

| 入口 | 写回方式 | 历史表 | 谁用 |
|---|---|---|---|
| `stream.js::streamChatWithWorkspace` | SSE 分片，`writeResponseChunk(response, ...)` | `workspace_chats` | 主前端 React |
| `apiChatHandler.js::chatSync` | 同步返回 JSON | `workspace_chats` | 外部脚本/curl 用户 |
| `openaiCompatible.js::chatSync` | 同步返回 + 转 OpenAI 格式 | `workspace_chats` | 任何 OpenAI 客户端 SDK |
| `embed.js::streamChatWithForEmbed` | SSE 分片 | `embed_chats` | 网站嵌入式聊天小部件 |

### 2.2 「查 vector → 拼 prompt → 调 LLM → 写日志」完整 pipeline

以最有代表性的 `stream.js::streamChatWithWorkspace`（第 18-345 行）为例，pipeline 的每一步：

1. **第 28 行**：`grepCommand(message, user)` 把 `/reset` 之类的内置/用户预设命令展开成普通文本（实现在 `index.js::grepCommand` 第 12-37 行）。
2. **第 43-52 行**：`grepAgents(...)`——若发现 `@agent` 前缀或工作区是 automatic+原生 tool calling，立刻 `return`，让 agent 链路接手（见 `agents.js`）。
3. **第 54-66 行**：`resolveLLMConnector(...)`——决定用哪家 provider（普通 chat 直连或经过 model router）。同时 `prefetchedContext` 会复用 router 已经做过的检索/历史拉取，避免重复工作。
4. **第 88-91 行**：取消息上限 `workspace.openAiHistory`（默认 20）、检查向量库是否有命名空间。
5. **第 94-121 行**：query 模式 + 空向量库 → 直接拒绝回答（写入 `queryRefusalResponse` 或默认提示），不让 LLM 编造。
6. **第 142-157 行**：`DocumentManager.pinnedDocs()` 取"钉住"的文档（见第 3 节），并把它们的内容塞到 `contextTexts`、来源信息塞到 `sources`。
7. **第 160-175 行**：`WorkspaceParsedFiles.getContextFiles(...)` 拉本轮上传/粘贴进对话的文件。
8. **第 177-192 行**：`VectorDb.performSimilaritySearch(...)`——这才是 RAG 的真正命中点：
   - `similarityThreshold = workspace.similarityThreshold`（在 workspace 设置页配的相似度阈值，低于它的命中直接丢）
   - `topN = workspace.topN`（默认 4）
   - `filterIdentifiers = pinnedDocIdentifiers`（已经钉住的文档不重复进 RAG，避免重复）
   - `rerank = workspace.vectorSearchMode === "rerank"`（启用 reranker）
9. **第 207-213 行**：`fillSourceWindow(...)`——若本轮 RAG 命中的文档不够 topN 个，从历史会话里的引用补齐。
10. **第 259-264 行**：`chatPrompt(workspace, user, {prompt, rawHistory})`——这是构造 system prompt 的地方，定义在 `index.js::chatPrompt` 第 92-109 行：先读 `workspace.openAiPrompt`（管理员配的）或 `SystemSettings.saneDefaultSystemPrompt`，过一遍变量替换 `SystemPromptVariables.expandSystemPromptVariables`，再交给 `promptWithMemories` 注入用户记忆（见第 7 节）。
11. **第 265-274 行**：`LLMConnector.compressMessages(...)`——provider 自己的「上下文压缩 + 装配 messages 数组」逻辑，确保 prompt + context + history 不超 token 上限。
12. **第 278-309 行**：根据 `streamingEnabled()` 走两条分支：流式 `streamGetChatCompletion + handleStream` 或非流式 `getChatCompletion`。
13. **第 311-334 行**：`WorkspaceChats.new(...)` 持久化整个 turn（含 sources / metrics），然后写出 `finalizeResponseStream` 帧给前端，连同新建 `chat.id` 一起返回。

### 2.3 引用（citations）的回流路径

`sources` 数组在 pipeline 里一路携带：
- 第 152-156 行：pinned 文档先入 `sources`，每条截 1000 字预览
- 第 223 行：vector search 的命中追加进来
- 第 306 行：作为参数传入 `handleStream(response, stream, { uuid, sources })`，由 provider 的 `handleStream` 实现把它跟着最终 `textResponseChunk` 一起写给前端
- 第 317 行：完整写入 `workspaceChats.response.sources`，前端下次拉历史时直接渲染

### 2.4 可配置项速查

| 参数 | 读取位置 | 来源 |
|---|---|---|
| 默认 chat mode | `workspace.chatMode` | workspace 设置页（automatic/chat/query） |
| 历史长度 | `workspace.openAiHistory` 默认 20 | workspace 设置页 |
| 相似度阈值 | `workspace.similarityThreshold` | workspace 设置页 |
| RAG topN | `workspace.topN` 默认 4 | workspace 设置页 |
| 是否 rerank | `workspace.vectorSearchMode === "rerank"` | workspace 设置页 |
| 温度 | `workspace.openAiTemp ?? LLMConnector.defaultTemp` | workspace 设置页 |
| 系统提示词 | `workspace.openAiPrompt` 或 `SystemSettings.saneDefaultSystemPrompt` | workspace 设置页 / 全局系统设置 |
| query 模式拒答文案 | `workspace.queryRefusalResponse` | workspace 设置页 |

### 2.5 commands/reset.js

`/reset` 不删历史，而是把已有 chats 全部标记为 `include=false`，下次取上下文时跳过；同时清除 model router 的粘性路由缓存（`ModelRouterService.resetForWorkspace`）。在 `index.js::VALID_COMMANDS` 第 8-10 行注册。

---

## 3. DocumentManager

文件：`server/utils/DocumentManager/index.js`（仅 72 行，**这是整个 monorepo 里最小的"管理器"**）。

**职责非常窄**：只负责取出某个 workspace 里被「钉住（pinned）」的文档原文，加上 token 预算守门员。它不管 embedding、不管删除、不管同步。

- `pinnedDocuments()` → 直接查 `Document.where({ workspaceId, pinned: true })`，返回 Prisma 记录
- `pinnedDocs()` → 把每条记录的 `docpath` 解析成 `storage/documents/<docpath>` 的 JSON 文件（这是 collector 处理过后落盘的格式），逐个读出 `pageContent` + `token_count_estimate`，累计不超过 `maxTokens`（构造时传入 `LLMConnector.promptWindowLimit()`）

**与其他模块的关系**：
- `chats/stream.js`、`chats/embed.js`、`chats/apiChatHandler.js`、`chats/openaiCompatible.js` 都会 `new DocumentManager(...).pinnedDocs()` 把这部分文档塞到上下文最前面
- agent 模式下 `agents/index.js::AgentHandler.#fetchParsedFileContext`（第 729-785 行）也用它注入每轮对话
- **真正的 embedding 删除/同步** 在 `models/documents.js` + `vectorDbProviders/*` 里，不在这里——这个文件名容易误导

---

## 4. agents/ —— Agent 框架（核心）

```
agents/
├── index.js                       AgentHandler 类：agent 入口
├── defaults.js                    USER_AGENT / WORKSPACE_AGENT 定义、内置 skill 装载
├── ephemeral.js                   EphemeralAgentHandler：一次性 agent（无 socket）
├── imported.js                    导入的自定义 agent（hub 下载 / 文件夹定义）
├── imported-manifest.schema.json  imported plugin 的 JSON Schema
└── aibitat/                       自研多 agent 框架（见 4.2）
```

### 4.1 顶层文件

#### `index.js` —— `AgentHandler`

`endpoints/agentWebsocket.js`（不在本文范围）收到 WS 连接时，会拿 invocation uuid `new AgentHandler({uuid}).init()`，然后调 `createAIbitat({socket}).then(() => handler.startAgentCluster())`。

关键方法：
- `static isAgentInvocation(...)`（第 50-62 行）：判断一条 message 是不是 agent 对话（`@agent` 前缀，或 automatic 模式 + 原生工具调用）
- `#providerSetupAndCheck()`（第 457-470 行）：解析 provider/model，三级 fallback：workspace.agentProvider → workspace.chatProvider → 系统 `LLM_PROVIDER`
- `#resolveRouterProvider()`（第 472-526 行）：若 provider 是 `anythingllm-router`，再走一遍 model router 解析真实 provider/model
- `#loadAgents()`（第 692-712 行）：把 `USER_AGENT` 和 `WORKSPACE_AGENT` 注册进 aibitat，并记录两者要加载的工具
- `#attachPlugins(args)`（第 557-690 行）：**这是最重要的一段**——根据工具名前缀决定怎么装载：
  - `parent#child` → aibitat plugins 里某 plugin 的子 skill（如 `request-user-input#input-question`）
  - `@@flow_<uuid>` → 走 `AgentFlows.loadFlowPlugin(uuid)`，把 flow 包成 tool
  - `@@mcp_<name>` → 走 `MCPCompatibilityLayer.convertServerToolsToPlugins(name)`，把 MCP server 的 tools 全部展开成单个 tool plugin
  - `@@<hubId>` → 走 `ImportedPlugin.loadPluginByHubId(hubId)`，加载自定义/社区插件
  - 普通名字 → 直接 `AgentPlugins[name]`
- `createAIbitat({socket})`（第 787-855 行）：实例化 `AIbitat`，挂 `websocket` 和 `chatHistory` 两个固定 plugin，再调 `#loadAgents + #attachPlugins`
- `startAgentCluster()`（第 873-880 行）：调用 `aibitat.start(...)` 启动整个对话循环

#### `defaults.js`

定义内置的两个 agent：
- `USER_AGENT`（第 43-51 行）：`name: "USER"`、`interrupt: "ALWAYS"` —— 每一轮都会停下来等用户输入
- `WORKSPACE_AGENT`（第 53-95 行）：`name: "@agent"`，role 来自 `Provider.systemPrompt(...)`（每个 provider 自带专属的 agent system prompt），`functions` 由四部分拼接：
  1. `agentSkillsFromSystemSettings()` —— 启用的内置 skill（含 default skills `memory/docSummarizer/webScraping`，外加管理员在系统设置里勾选的 sql-agent / filesystem-agent / create-files-agent / gmail / outlook / google-calendar 等）
  2. `clarifyingQuestionsSkillIfEnabled()` —— 如果开了 clarifying questions 开关，把 `request-user-input` 的子 skill 挂进来
  3. `ImportedPlugin.activeImportedPlugins()` —— `storage/plugins/agent-skills/` 下所有 `active: true` 的导入插件（带 `@@` 前缀）
  4. `AgentFlows.activeFlowPlugins()` —— `storage/plugins/agent-flows/` 下所有 active flow（带 `@@flow_` 前缀）
  5. `new MCPCompatibilityLayer().activeMCPServers()` —— 当前在线的 MCP server（带 `@@mcp_` 前缀）

#### `ephemeral.js`

`EphemeralAgentHandler extends AgentHandler`——「一次性 agent」，**没有 websocket、不写消息日志、用完即销毁**。`apiChatHandler.js` 当 API 调用的 workspace 走 agent 流程时会用它（避免必须升级到 WS）。配合 `EphemeralEventListener`（用 EventEmitter 替代 socket）把 agent 的 introspection 输出收集起来再合并到同步响应里。

#### `imported.js`

让用户/管理员把第三方插件丢进 `storage/plugins/agent-skills/<hubId>/` 即可被 agent 使用。每个插件目录包含：
- `plugin.json` —— 描述符（必须有 `hubId / active / setup_args / entrypoint.params / description / examples`）
- `handler.js` —— 导出 `runtime` 对象（含 `handler` 函数），由 aibitat 的 `function` 机制调用

`importCommunityItemFromUrl(url, item)`（第 214-314 行）从 community hub 下载 zip 包并解压到 `agent-skills/`，过程中校验 zip-slip 避免目录穿越。`imported-manifest.schema.json` 是 plugin.json 的 JSON Schema（供管理后台校验导入合法性）。

### 4.2 aibitat/ 子目录（重头戏）

```
aibitat/
├── index.js          AIbitat 类，1440 行 —— 框架核心
├── error.js          APIError 类
├── example/          独立可跑的 demo（不进生产）
├── plugins/          内置工具
├── providers/        agent 专用 LLM 适配器
└── utils/            Deduplicator、summarize、ToolReranker
```

#### 4.2.1 核心概念

| 概念 | 在哪里 | 干什么 |
|---|---|---|
| **agent** | `aibitat.agent(name, {role, functions, interrupt})` 第 295 行 | 一个角色，含 system prompt（role）+ 可调工具名列表 |
| **channel** | `aibitat.channel(name, members, config)` 第 308 行 | 多 agent 群聊室（AnythingLLM 业务上没用到，留作扩展） |
| **function** | `aibitat.function({name, description, parameters, handler})` 由 plugin 的 `setup(aibitat)` 调用 | 一个可被 LLM 调用的工具，含 JSON Schema 参数定义 |
| **plugin** | 任意带 `setup(aibitat)` 的对象，用 `aibitat.use(plugin)` 安装 | 给 aibitat 实例挂功能（监听事件、注册 function、覆盖方法等） |
| **interrupt** | agent 配置里的 `"ALWAYS"` / `"NEVER"` | `"ALWAYS"` 表示每轮结束都暂停等用户输入；USER_AGENT 用它实现「LLM 回答完→停下问用户」 |
| **handlerProps** | 构造时传入，挂在 `aibitat.handlerProps` 上 | 携带 invocation/log/routingMetadata 给所有 plugin 共享 |

#### 4.2.2 工具循环：`chat → reply → handleExecution/handleAsyncExecution` 三段

- `start(message)` 第 541-553 行：把第一条消息丢进历史，触发 `chat`
- `chat(route)` 第 561-643 行：判断 from 是否 channel；若是直聊，调 `reply(route)` 拿回复，根据是否 INTERRUPT / TERMINATE 决定是否继续 ping-pong
- `reply(route)` 第 836-930 行：拉历史 + system prompt + 工具列表 → 决定走 `supportsAgentStreaming ? handleAsyncExecution : handleExecution`
- `handleAsyncExecution / handleExecution` 第 961-1244 行：**这是 agent 的灵魂**——
  1. 调 provider 的 `complete`/`stream` 拿到 `{ functionCall, textResponse }`
  2. 若有 `functionCall`：查 `this.functions.get(name)`，执行 `fn.handler(args)`，把结果用 `role: "function"` 追加到 messages 里递归再调一轮
  3. `depth >= maxToolCalls`（默认 10，可被 `AGENT_MAX_TOOL_CALLS` env 覆盖，见第 73 行）后强制只允许最后一次 tool 调用，然后必须出文本
  4. 若 `skipHandleExecution=true`（被 flow 的 `directOutput` 触发，第 29 行注释）则跳过递归直接把 tool 的原始输出当成 LLM 回答推给前端
  5. 工具如果产生了 attachment（图片等），通过 `collectToolAttachments()` 在下一轮注入成 user message 供 LLM「看到」

#### 4.2.3 plugins/ —— 内置工具

| 文件 | name | 作用 | 备注 |
|---|---|---|---|
| `web-browsing.js` | `web-browsing` | Google/SERPER/SearchAPI/Bing... 网页搜索 | 46KB，**最大插件**，含十几家搜索 provider |
| `web-scraping.js` | `web-scraping` | 抓单个 URL 的内容 | 调 collector |
| `summarize.js` | `document-summarizer` | 摘要长文本 | LangChain 的 map-reduce |
| `rechart.js` | `create-chart` | 让 LLM 生成 recharts JSON 配置 | 前端渲染 |
| `memory.js` | `rag-memory` | search/store 工作区向量库 | 这是 agent 用的 RAG memory，与第 7 节的"用户记忆"不同 |
| `chat-history.js` | `chat-history` | 把 agent 输出存进 `workspace_chats` | 固定挂载，不暴露给 LLM |
| `websocket.js` | `websocket` | 与前端 WS 通信、askForFeedback、requestToolApproval、requestUserClarification | 固定挂载 |
| `http-socket.js` | `httpSocket` | 同 websocket 但走 HTTP / 工作线程 IPC | 给 ephemeral / scheduled jobs / telegram bot 用 |
| `cli.js` | `cli` | 终端运行 example 用 | 不进生产路径 |
| `request-user-input.js` | `request-user-input` | clarifying questions（向用户问 input/choice） | 配合 `clarifyingQuestionsSkillIfEnabled` |
| `router-classifier.js` | `router-classifier` | model router 的 LLM 分类器 | 给 router 用 |
| `file-history.js` | (helper) | 跟踪 agent 创建过的文件 | 配合 create-files |
| `sql-agent/` | `sql-agent` | list-database / list-table / get-table-schema / query | 4 个子工具，连数据库 |
| `filesystem/` | `filesystem-agent` | read-text-file / write-text-file / edit-file / copy / move / search / list-directory / get-file-info / create-directory / read-multiple-files | 11 个文件系统工具，仅在 Desktop 版可用 |
| `create-files/` | `create-files-agent` | 生成 docx / pdf / pptx / xlsx / text | 5 个文件生成子工具 |
| `gmail/` | `gmail-agent` | search / send / drafts / threads / account | OAuth 接入 Gmail |
| `outlook/` | `outlook-agent` | 类似 gmail | OAuth 接入 Microsoft Graph |
| `google-calendar/` | `google-calendar-agent` | 日历事件 | OAuth |

新增内置工具的标准做法：在 `plugins/<name>.js` 里 `module.exports = { <name>: { name, startupConfig, plugin: function(args) { return { name, setup(aibitat) { aibitat.function({...}); } } } } }`，然后在 `plugins/index.js` 注册。

#### 4.2.4 providers/ —— Agent 专用 LLM 适配器

`aibitat/providers/` 与 `server/utils/AiProviders/` **是平行的、不能互换**——前者实现 `complete(messages, functions) / stream(messages, functions, eventHandler)` 接口（多了一个 `functions` 入参用于 tool calling），后者只服务普通 chat。每个 provider 都继承 `Provider`（`providers/ai-provider.js`），约 35 个 provider 文件一一对应（openai/anthropic/ollama/azure/...）。`providers/index.js` 是注册表，新增 provider 必须在这里登记。

`Provider.systemPrompt({provider, workspace, user, prompt})`（被 `defaults.js::WORKSPACE_AGENT.getDefinition` 调用）让每家 provider 自己定 agent system prompt，因为不同模型对 tool calling 的指令风格要求差异很大。

#### 4.2.5 utils/

- `dedupe.js`：`Deduplicator` 类，防 LLM 反复调同一工具（hash 输入参数判重、冷却时间、`markUnique` 一次性约束）
- `toolReranker.js`：`ToolReranker.isEnabled() / rerank(prompt, functions)` —— 把工具列表先用 embedding rerank 筛 topN 再喂给 LLM，能减 80% token，文档 https://docs.anythingllm.com/agent/intelligent-tool-selection
- `summarize.js`：LangChain 的长文档摘要工具

#### 4.2.6 WebSocket 通信细节

`plugins/websocket.js`（369 行）做的事远不止"发消息"：
- `aibitat.introspect(text)` → 前端弹出 statusResponse "思考中"气泡
- `aibitat.socket.send(type, content)` → 给前端发任意类型帧
- `aibitat.requestToolApproval({skillName, payload, description})` → 弹"是否允许此工具执行"对话框，2 分钟超时（白名单 `AgentSkillWhitelist` / env `AGENT_AUTO_APPROVED_SKILLS` 自动通过）
- `aibitat.requestUserClarification({questions, allowSkip, timeoutMs})` → 弹问卷
- `socket.askForFeedback(socket, node)` → INTERRUPT 时弹"请给出反馈"输入框
- WEBSOCKET_BAIL_COMMANDS `["exit", "/exit", "stop", "/stop", "halt", "/halt", "/reset"]` → 用户输入这些会立即关 socket 跳出循环

---

## 5. agentFlows/ —— 无代码 Agent 流

```
agentFlows/
├── index.js                类 AgentFlows：磁盘读写 + loadFlowPlugin 把 flow 转成 agent tool
├── flowTypes.js            block 类型定义（start / apiCall / llmInstruction / webScraping）
├── executor.js             FlowExecutor 类：解释器
└── executors/
    ├── api-call.js         apiCall block 的执行器
    ├── llm-instruction.js  llmInstruction block 的执行器
    └── web-scraping.js     webScraping block 的执行器
```

### 5.1 总体设计

**一个 flow = `storage/plugins/agent-flows/<uuid>.json`**。结构示例：

```json
{
  "name": "Daily news digest",
  "description": "Scrape news and summarize",
  "active": true,
  "steps": [
    { "type": "start", "config": { "variables": [{ "name": "topic", "value": "AI" }] }},
    { "type": "webScraping", "config": { "url": "https://news.ycombinator.com", "resultVariable": "page", "directOutput": false }},
    { "type": "llmInstruction", "config": { "instruction": "Summarize ${page} focused on ${topic}", "resultVariable": "summary" }}
  ]
}
```

### 5.2 flowTypes.js —— 4 种 step type

| type | 用途 | 由谁执行 |
|---|---|---|
| `start` | 初始化变量 | `executor.js` 内联（第 147-157 行） |
| `apiCall` | 任意 HTTP 请求 | `executors/api-call.js` |
| `llmInstruction` | 用当前 aibitat 的 provider 跑一段提示词 | `executors/llm-instruction.js` |
| `webScraping` | 抓单个 URL | `executors/web-scraping.js` |

新增 flow step type 的步骤：
1. 在 `flowTypes.js::FLOW_TYPES` 里加一条记录（包含 `type / description / parameters`）
2. 在 `executors/<new-type>.js` 写 `async function(config, context) { return ... }`
3. 在 `executor.js::executeStep` 的 switch 里加 case

### 5.3 executor.js —— 解释器细节

- `replaceVariables(config)` 第 106-128 行：深度替换 `${varName}` 占位符；变量值通过 `getValueFromPath` 支持 `data.items[0].name` 这种 JSON 路径表达式（注意：变量名不要带 `${}`，写法是 `${varName}` 字面，里面是变量名）
- `executeStep(step)` 第 135-180 行：每步先 `replaceVariables` 再分发到具体 executor；若 `config.resultVariable` 或 `responseVariable` 存在则把结果存进 `this.variables`；若 `config.directOutput=true` 则用 `{directOutput: true, result}` 包装让外层短路
- `executeFlow(flow, initialVariables, aibitat)` 第 188-229 行：合并 start block 的默认值 + 调用方传入的 initialVariables（后者覆盖前者），顺序执行所有 step；任一 step 抛错则中止后续，返回 `{ success, results, variables, directOutput }`

### 5.4 与 agents/ 的关系

Flow 不是独立入口，而是被 **包装成一个 agent tool 暴露给 LLM**，见 `AgentFlows.loadFlowPlugin(uuid)`（`index.js` 第 218-276 行）：
- 工具名 = `sanitizeToolName(flow.name)` 把"Daily news digest"转成"daily_news_digest"（满足 OpenAI tool name 规范 `^[a-zA-Z0-9_-]{1,64}$`）
- 工具的 `parameters` = start block 里声明的 variables，每个映射成 string 类型的 property
- 工具的 `handler` = 调 `executeFlow(uuid, args, aibitat)`，若有 `directOutput` 则置 `aibitat.skipHandleExecution=true` 让 aibitat 把 flow 结果当成 LLM 回答直接吐出（不再继续 tool 循环）

`llmInstruction` step 内部调的是 **当前 aibitat 实例的 provider**（`aibitat.getProviderForConfig(aibitat.defaultProvider)`），所以 flow 跑的是和外层 agent 同样的模型。

---

## 6. MCP/

MCP（Model Context Protocol）是 Anthropic 提出的开放协议，让 LLM 应用通过统一 JSON-RPC 接口接入任意外部工具/资源服务器。AnythingLLM 用它做工具市场——用户可以接入社区任何 MCP server，立刻变成 agent 工具。

```
MCP/
├── index.js              MCPCompatibilityLayer（单例）：把 MCP tool 转 agent plugin
└── hypervisor/
    └── index.js          MCPHypervisor 基类：管理 MCP server 进程生命周期
```

### 6.1 AnythingLLM 是「自实现客户端」

不是用 `mcp-hypervisor` 第三方 CLI，而是直接用官方 `@modelcontextprotocol/sdk` 启 stdio/SSE/HTTP 三种 transport 的 `Client`。`MCPHypervisor` 是个 **单例**（第 36-61 行），第一次构造时初始化配置文件路径并打日志，后续调用直接复用实例。

### 6.2 配置文件

`storage/plugins/anythingllm_mcp_servers.json`（路径在 `hypervisor/index.js::#setupConfigFile` 第 67-90 行解析），结构：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data"],
      "env": { "FOO": "bar" },
      "anythingllm": { "suppressedTools": ["delete_file"] }
    }
  }
}
```

`anythingllm.suppressedTools` 是 AnythingLLM 私有扩展，让管理员在 UI 上勾掉某些危险工具不暴露给 agent（`getSuppressedTools(serverName)` 第 188-191 行）。

### 6.3 MCP 工具如何进入 agent 工具列表

调用链：
1. `defaults.js::WORKSPACE_AGENT.getDefinition` → `new MCPCompatibilityLayer().activeMCPServers()` 返回 `['@@mcp_filesystem', '@@mcp_github', ...]`
2. `AgentHandler.#attachPlugins` 第 622-651 行：遇到 `@@mcp_` 前缀，调 `convertServerToolsToPlugins(name)`
3. `MCPCompatibilityLayer.convertServerToolsToPlugins(name)` 第 28-127 行：
   - `mcp.listTools()` 拉该 server 暴露的所有 tool
   - 过滤掉 `suppressedTools`
   - 对剩下每个 tool 生成一个 agent plugin，plugin 的 `handler` 内调 `mcp.callTool({name, arguments})` 并用 `returnMCPResult(result)` 把结果序列化成字符串返回给 LLM
4. aibitat 把这些 plugin 一一 `aibitat.use(...)`，于是 LLM 可调用如 `filesystem-read_file`、`github-create_issue`

`MCPHypervisor.bootMCPServers()` 在第一次 `activeMCPServers()` 被调时把所有配置过的 server 都启动（spawn 子进程或建 SSE 连接），并把成功/失败状态记录到 `this.mcpLoadingResults`，供 UI 展示。

### 6.4 服务器生命周期 API

`MCPCompatibilityLayer` 暴露给 endpoints 的几个方法：
- `servers()` —— 列出所有配置 server 当前状态（pid、tools、error）
- `toggleServerStatus(name)` —— UI 启停按钮
- `deleteServer(name)` —— UI 删除按钮（同时清理配置文件）
- `toggleToolSuppression(serverName, toolName, enabled)` —— UI 勾选/取消某 tool 是否暴露

---

## 7. memories/

```
memories/
└── index.js   仅 139 行：promptWithMemories 注入函数
```

### 7.1 设计目标

让 LLM 在每次对话里"记得"用户偏好（"我是 Java 工程师"、"住北京"、"喜欢简短回复"），实现跨会话的个性化。

### 7.2 存储位置

**不在向量库，在关系数据库**：表名 `memory`（在 `prisma/schema.prisma` 里定义），通过 `server/models/memory.js` 操作。每条记录是一段纯文本 + scope（global/workspace）+ userId + workspaceId + lastUsedAt 等元数据。

### 7.3 何时写入

**两条路径**：
- **用户显式说**："记住我喜欢用 TypeScript" → agent 调用 `rag-memory` plugin 的 `store` action（`agents/aibitat/plugins/memory.js` 第 123-158 行），但注意 **这条路径把内容存进了向量库**，不是 memory 表
- **自动提取（重点）**：后台 job `server/jobs/extract-memories.js`（不在本文范围）周期性地用 LLM 扫描最近 chat 历史抽取个人事实，写入 memory 表

### 7.4 何时读出

每次构造 system prompt 时都注入。链路：
- `chats/index.js::chatPrompt` 第 102-108 行 → 调 `promptWithMemories({systemPrompt, userId, workspaceId, prompt, rawHistory})`
- `memories/index.js::getMemoriesForPrompt` 第 26-58 行：
  1. 系统设置 `memoriesEnabled` 关了 → 返回空串
  2. 并发拉 `Memory.globalForUser(userId)` + `Memory.forUserWorkspace(userId, workspaceId)`
  3. 若 workspace memories > `Memory.MAX_INJECTED_WORKSPACE_LIMIT`（一般为 5），用 `NativeEmbeddingReranker` 拿当前 prompt + 最近 3 条历史做 rerank 取 top5
  4. 更新 `lastUsedAt` 字段（用于淘汰旧 memory）
  5. `formatMemories(...)` 拼成 `## Things I Remember About You\n- ...\n- ...` 块追加到 system prompt 末尾
- `agents/aibitat/providers/ai-provider.js::systemPrompt` 也会被 `WORKSPACE_AGENT.getDefinition` 调到，间接走同样的注入

---

## 8. 端到端时序：用户在 agent 模式下发一条消息

```
浏览器 [WS open] → server/endpoints/agentWebsocket.js
    └─ new AgentHandler({ uuid }).init()
         ├─ #validInvocation()                                 // 查 WorkspaceAgentInvocation 记录
         ├─ #providerSetupAndCheck()                           // workspace.agentProvider → 三级 fallback
         │    └─ #resolveRouterProvider()                      // 若是 anythingllm-router，再走 model router
         └─ getAndClearInvocationAttachments(uuid)             // 取出 HTTP 阶段缓存的 attachments

        await handler.createAIbitat({ socket: ws })
            ├─ new AIbitat({ provider, model, chats, handlerProps })   // server/utils/agents/aibitat/index.js:91
            ├─ aibitat.use(AgentPlugins.websocket.plugin({ socket }))  // 挂 introspect / requestToolApproval
            ├─ aibitat.use(AgentPlugins.chatHistory.plugin())          // 挂消息持久化
            ├─ #loadAgents()
            │    └─ WORKSPACE_AGENT.getDefinition(provider, workspace, user, prompt)
            │           ├─ Provider.systemPrompt({...})        // 各家 provider 自定义 agent system prompt
            │           ├─ agentSkillsFromSystemSettings()     // 内置 skill 名单
            │           ├─ ImportedPlugin.activeImportedPlugins()
            │           ├─ AgentFlows.activeFlowPlugins()
            │           └─ new MCPCompatibilityLayer().activeMCPServers()
            └─ #attachPlugins() 按前缀分发：parent#child / @@flow_ / @@mcp_ / @@ / 普通名

        await handler.startAgentCluster()
            └─ aibitat.start({ from: USER, to: @agent, content: stripAgentCommand(prompt), attachments })
                └─ aibitat.chat({ to: USER, from: @agent })
                     └─ aibitat.reply({ to: USER, from: @agent })
                          ├─ fetchParsedFileContext()          // DocumentManager.pinnedDocs + WorkspaceParsedFiles
                          ├─ ToolReranker.rerank(prompt, functions)  // 若开启 Intelligent Skill Selection
                          ├─ resolveRoute(userPrompt)          // 每轮重新评估 model router
                          ├─ providerInstance.stream(messages, functions, eventHandler)
                          └─ handleAsyncExecution / handleExecution （递归调用工具直至无 functionCall）
                               ├─ functionCall.name === "web-browsing"
                               │   └─ AgentPlugins.webBrowsing.handler({ query })
                               │        └─ Google/Serper/Bing... 搜索 → 返回结果
                               ├─ functionCall.name === "filesystem-read_file"  (MCP)
                               │   └─ MCPCompatibilityLayer 包装 → mcp.callTool(...)
                               ├─ functionCall.name === "daily_news_digest"  (Flow)
                               │   └─ AgentFlows.executeFlow(uuid, args, aibitat)
                               │        └─ FlowExecutor 顺序跑 start → apiCall → llmInstruction → ...
                               └─ 最终无 functionCall → 返回 textResponse

        每个 functionCall 完成
            ├─ aibitat.socket.send("reportStreamEvent", { type, uuid, ... })   → 前端实时显示
            ├─ aibitat.flushCitations(uuid)                                    → 前端追加引用
            └─ AgentPlugins.chatHistory  onMessage 监听
                 └─ WorkspaceChats.upsert(trackedChatId, { prompt, response, sources, metrics, ... })
```

---

## 9. 新人快速导航表

| 我想做什么 | 应该看 / 改 |
|---|---|
| 改默认 system prompt | `chats/index.js::chatPrompt` 第 92-109 行；workspace 设置页对应 `workspace.openAiPrompt`；全局默认在 `models/systemSettings.js::saneDefaultSystemPrompt` |
| 改 RAG topN / 相似度阈值默认值 | `chats/stream.js` 第 183-186 行（`workspace.similarityThreshold`、`workspace.topN`） |
| 修改 query 模式找不到内容时的回复 | `chats/stream.js` 第 95-97 行（`workspace.queryRefusalResponse`） |
| 新增一种 slash 命令（如 `/help`） | `chats/commands/<name>.js` 写实现，`chats/index.js::VALID_COMMANDS` 注册 |
| 新增一个内置 agent 工具 | `agents/aibitat/plugins/<name>.js` 写 `module.exports = { <name>: { name, startupConfig, plugin(args) {...} } }`；`plugins/index.js` 注册；`agents/defaults.js::DEFAULT_SKILLS` 或前端"agent skills"设置页打开 |
| 新增一个 agent provider | `agents/aibitat/providers/<name>.js` 继承 `Provider` 实现 `complete/stream`；`providers/index.js` 注册；`agents/index.js::checkSetup / providerDefault` 加 case |
| 新增一种 flow step | `agentFlows/flowTypes.js` 加类型 + `agentFlows/executors/<name>.js` 写执行器 + `agentFlows/executor.js::executeStep` switch 加 case |
| 接入新的 MCP server | 编辑 `storage/plugins/anythingllm_mcp_servers.json` 加条目；或走 UI（settings → MCP servers） |
| 修改 agent 最大工具调用次数 | env `AGENT_MAX_TOOL_CALLS`（默认 10，见 `aibitat/index.js::defaultMaxToolCalls` 第 73 行） |
| 让某些 agent 工具默认免审批 | env `AGENT_AUTO_APPROVED_SKILLS=skill1,skill2`；或前端 `AgentSkillWhitelist` 配置 |
| 看 agent 思考日志 | 后端控制台找 `\x1b[36m[AgentHandler]\x1b[0m`、`[debug]:` 前缀的输出；前端打开 "introspection" 开关 |
| 修改导入插件目录位置 | `agents/imported.js` 第 6-9 行（`storage/plugins/agent-skills/`，由 `STORAGE_DIR` env 控制） |
| 修改 flow 文件位置 | `agentFlows/index.js::flowsDir` 第 18-20 行（`storage/plugins/agent-flows/`） |
| 修改 memory 注入数量上限 | `models/memory.js::MAX_INJECTED_WORKSPACE_LIMIT`；关闭整个 memory 系统：系统设置 `memoriesEnabled` |
| 让某种工具调用「直接出结果不再让 LLM 处理」 | 工具 handler 里设置 `aibitat.skipHandleExecution = true`；或 flow step 配置 `directOutput: true` |
| 调整 ephemeral agent（API 模式 agent） | `agents/ephemeral.js`，注意它继承自 `AgentHandler` 但用 `EphemeralEventListener` 替换 socket |
| 在 agent 回复里加引用 | 工具内调 `aibitat.addCitation({id, title, text, chunkSource, score})`；finalize 时由 `flushCitations(uuid)` 推给前端 |
| 在 agent 工具里推图回前端 | `aibitat.addToolAttachment({name, mime, contentString})`；下一轮会作为 user message 注入让 LLM「看到」 |
| 让 agent 弹问卷问用户 | 启用系统设置 `agent_clarifying_questions_enabled`；工具内调 `aibitat.requestUserClarification({questions, allowSkip, timeoutMs})` |

---

> **关联文档**：
> - 普通 LLM provider / 向量库 → `02-server-AI与向量层.md`
> - HTTP / WebSocket 路由层 → `01-server-入口与endpoints.md`
> - workspace_chats / memory 数据模型 + 后台 job → `05-server-数据模型与后台任务.md`
