# 02 · Server AI 与向量层

> 范围：`server/utils/` 下的 `AiProviders/`、`vectorDbProviders/`、`EmbeddingEngines/`、`EmbeddingRerankers/`、`EmbeddingWorkerManager.js`、`SpeechToText/`、`TextToSpeech/`、`TextSplitter/`、`vectorStore/`。
> 不涵盖 agents、chats、helpers、boot 等（见其他卷）。

---

## 1. 模块总览

这一层是 AnythingLLM 的 **"AI 能力适配中台"**。上层（`endpoints/chat.js`、`endpoints/workspaces.js`、`utils/chats/*`）只面向"统一接口"调用；下层（OpenAI / Anthropic / Ollama / LanceDB / Pinecone / Whisper / TTS 等）通过本层的 provider 子目录被屏蔽。所有"换一家模型/向量库/embedding/语音引擎"都只是 `process.env` 切换 + 工厂函数返回不同 provider 实例。

**统一抽象模式**（贯穿全层）：
- **LLM provider**：每个目录一个类（`OpenAiLLM`、`AnthropicLLM` 等），构造函数签名都是 `constructor(embedder = null, modelPreference = null)`，必须暴露 `streamingEnabled()`、`promptWindowLimit()`、`isValidChatCompletionModel(name)`、`constructPrompt(args)`、`getChatCompletion(messages, opts)`、`streamGetChatCompletion(messages, opts)`、`handleStream(res, stream, props)`、`embedTextInput(text)`、`embedChunks(chunks)`、`compressMessages(args, history)`。工厂在 `utils/helpers/index.js` 的 `getLLMProvider({provider, model})`（第 136 行）。
- **向量库 provider**：所有类都 `extends VectorDatabase`（基类 `vectorDbProviders/base.js`），必须实现 `connect()`、`heartbeat()`、`totalVectors()`、`namespaceCount(ns)`、`hasNamespace(ns)`、`addDocumentToNamespace(ns, doc, filePath)`、`deleteDocumentFromNamespace(ns, docId)`、`performSimilaritySearch({namespace,input,LLMConnector,similarityThreshold,topN,filterIdentifiers})`、`similarityResponse({client,namespace,queryVector,...})`、`"delete-namespace"(reqBody)`、`reset()`、`curateSources(sources)`。工厂在 `utils/helpers/index.js` 的 `getVectorDbClass(name)`（第 87 行）。
- **Embedder provider**：每个类必须暴露 `embedTextInput(text)`、`embedChunks(textChunks)`、`maxConcurrentChunks`、`embeddingMaxChunkLength`。工厂 `getEmbeddingEngineSelection()`（第 274 行）。
- **新人加 provider 三步走**：(1) 在对应目录新建 `<name>/index.js`，导出类；(2) 在 `utils/helpers/index.js` 的 `getLLMProvider`/`getVectorDbClass`/`getEmbeddingEngineSelection` 的 switch 里加 case；(3) 在 `frontend/src/components/LLMSelection/`（或 `VectorDBSelection/`、`EmbeddingSelection/`）加一个配置 UI 卡片，并在 `.env.example` / `frontend/src/utils/constants.js` 补默认值。

**三个关键默认值**（出厂即可用）：
- **LanceDB** 作为默认向量库——零依赖，纯文件存储到 `STORAGE_DIR/lancedb/`，无需外部服务，适合"开箱即用 + 离线"。
- **Native embedder**（`Xenova/all-MiniLM-L6-v2`，23MB）作为默认 embedding——用 `@xenova/transformers` 在 Node 进程里跑，无 API key 即可工作。
- **RecursiveCharacterTextSplitter**（来自 `@langchain/textsplitters`）作为默认切分器——按字符回退式切分（先按 `\n\n` 段落，再 `\n` 行，再空格，再字符），默认 `chunkSize=1000`、`chunkOverlap=20`。

---

## 2. AiProviders（38 家 LLM 适配器）

### 2.1 统一形状

每个 provider 的 `index.js` 都是同一套骨架：

```
class XxxLLM {
  constructor(embedder, modelPreference) {
    // 校验 env、初始化 SDK 客户端、设定 this.model
    this.embedder = embedder ?? new NativeEmbedder();
    this.limits = { history, system, user };    // 通常按上下文窗口分 15/15/70
    this.defaultTemp = 0.7;
  }
  streamingEnabled()                     // 几乎都返回 true
  static promptWindowLimit(modelName)    // 通常查 MODEL_MAP
  promptWindowLimit()                    // 实例版
  isValidChatCompletionModel(modelName)  // 预检模型可用性
  constructPrompt({systemPrompt, contextTexts, chatHistory, userPrompt, attachments})
  getChatCompletion(messages, {temperature})              // 同步一次性
  streamGetChatCompletion(messages, {temperature})        // 流式
  handleStream(response, stream, {uuid, sources})         // 把流写到 Express res
  embedTextInput(text)                   // 委托给 this.embedder
  embedChunks(chunks)                    // 委托给 this.embedder
  compressMessages(promptArgs, rawHistory)                // 调 messageArrayCompressor
}
```

注意：`#appendContext(contextTexts)` 把 RAG 检索结果拼到 system prompt 里、`#generateContent({userPrompt, attachments})` 处理多模态附件（图片），这两个是绝大多数 provider 都会实现的私有方法，签名一致。

性能指标（token/s、duration、prompt/completion tokens）统一通过 `helpers/chat/LLMPerformanceMonitor.js` 的 `measureAsyncFunction` / `measureStream` 包裹，确保所有 provider 输出同样形状的 `metrics`。

### 2.2 全部 Provider 清单

| # | 路径 | 适配服务 | 接入方式 | 关键说明 |
|---|---|---|---|---|
| 1 | `AiProviders/openAi/index.js` | OpenAI 官方 | `openai` SDK，走 `responses.create` 新接口 | 默认 `gpt-4o`；`o*` / `gpt-5` 系列强制 `temperature=1`；多模态 `input_image`；模型校验先用 `gpt`/`o` 前缀短路。 |
| 2 | `AiProviders/anthropic/index.js` | Anthropic Claude | `@anthropic-ai/sdk` 原生 SDK | 上下文 100k 兜底；启动时异步拉取 `model.max_tokens`；带 `getAnythingLLMUserAgent` 头；支持 prompt caching（`cacheControl`）。 |
| 3 | `AiProviders/bedrock/index.js` | AWS Bedrock | `@aws-sdk/client-bedrock-runtime` 的 `ConverseCommand` / `ConverseStreamCommand` | 4 种 auth：iam_role / 静态 ak/sk / sessionToken / Bedrock API Key；`noSystemPromptModels` 与 `noTemperatureModels` 黑名单避免崩；`utils.js` 封装 credential/客户端构造。 |
| 4 | `AiProviders/azureOpenAi/index.js` | Azure OpenAI | `openai` SDK + `formatBaseUrl` | 因为 Azure 部署名不暴露模型元数据，依赖用户显式 `AZURE_OPENAI_MODEL_TYPE=reasoning` 来识别 o1 推理模型。 |
| 5 | `AiProviders/gemini/index.js` | Google Gemini | `openai` SDK 走 `generativelanguage.googleapis.com/v1beta/openai/` 兼容端点 | `defaultModels.js` + 远程缓存（`STORAGE_DIR/models/gemini`）；Gemma 系列在 `NO_SYSTEM_PROMPT_MODELS` 内会把 system 合并到 user。 |
| 6 | `AiProviders/cohere/index.js` | Cohere | `cohere-ai` SDK 原生 | 不接受 `modelPreference` 第二参数，全靠 env。 |
| 7 | `AiProviders/mistral/index.js` | Mistral 官方 | OpenAI 兼容端点 `api.mistral.ai/v1` | `defaultTemp = 0.0`。 |
| 8 | `AiProviders/ollama/index.js` | Ollama 本地服务 | `ollama` 官方 SDK | 启动后异步 `cacheContextWindows()` 缓存每个模型的 ctx；`applyOllamaFetch` 注入超时与 keepAlive；`OLLAMA_AUTH_TOKEN` 可选。 |
| 9 | `AiProviders/lmStudio/index.js` | LM Studio 本地 | OpenAI 兼容 | 因 0.2.17 后多模型 chat 有 bug，必须显式传 `LMSTUDIO_MODEL_PREF`。 |
| 10 | `AiProviders/localAi/index.js` | LocalAI | OpenAI 兼容 | 标准简单壳。 |
| 11 | `AiProviders/koboldCPP/index.js` | KoboldCPP | OpenAI 兼容 | 模型必须显式给。 |
| 12 | `AiProviders/textGenWebUI/index.js` | oobabooga text-generation-webui | OpenAI 兼容 | `model = null`（端点决定）。 |
| 13 | `AiProviders/huggingface/index.js` | HF Inference Endpoint | OpenAI 兼容 + `tgi` 桩模型名 | HF 端点单实例只跑一个模型，所以 `model="tgi"`。 |
| 14 | `AiProviders/togetherAi/index.js` | Together.ai | OpenAI 兼容 | 1 周缓存远程模型清单到 `STORAGE_DIR/models/togetherAi`。 |
| 15 | `AiProviders/fireworksAi/index.js` | Fireworks AI | OpenAI 兼容 | 同样有 `STORAGE_DIR/models/fireworks` 缓存。 |
| 16 | `AiProviders/perplexity/index.js` | Perplexity Sonar | OpenAI 兼容 + `models.js` 静态表 | 在线搜索类模型。 |
| 17 | `AiProviders/openRouter/index.js` | OpenRouter | OpenAI 兼容 + 模型聚合 | `defaultTimeout = 3000` 应对中转无 `finish_reason` 的流挂死；模型清单缓存到 `STORAGE_DIR/models/openrouter`。 |
| 18 | `AiProviders/groq/index.js` | Groq | OpenAI 兼容，超快 LPU | 默认 `llama-3.1-8b-instant`。 |
| 19 | `AiProviders/cerebras/index.js` | Cerebras | OpenAI 兼容 | 默认 `gpt-oss-120b`；`defaultTemp = 0`。 |
| 20 | `AiProviders/sambanova/index.js` | SambaNova | OpenAI 兼容 | 借 `MODEL_MAP` 查 ctx。 |
| 21 | `AiProviders/xai/index.js` | xAI Grok | OpenAI 兼容 `api.x.ai/v1` | 默认 `grok-beta`。 |
| 22 | `AiProviders/deepseek/index.js` | DeepSeek | OpenAI 兼容 | 默认 `deepseek-chat`。 |
| 23 | `AiProviders/moonshotAi/index.js` | Kimi/Moonshot | OpenAI 兼容 | 默认 `moonshot-v1-32k`。 |
| 24 | `AiProviders/minimax/index.js` | MiniMax | OpenAI 兼容 `api.minimax.io/v1` | 默认 `MiniMax-M2.7`。 |
| 25 | `AiProviders/zai/index.js` | Z.AI (智谱 GLM) | OpenAI 兼容 `api.z.ai/api/paas/v4` | 默认 `glm-4.5`，ctx 走 Vercel AI Gateway 别名。 |
| 26 | `AiProviders/giteeai/index.js` | Gitee AI（国内） | OpenAI 兼容 `ai.gitee.com/v1` | 用 `LEGACY_MODEL_MAP`；缓存到 `STORAGE_DIR/models/giteeai`。 |
| 27 | `AiProviders/cometapi/index.js` | CometAPI（聚合） | OpenAI 兼容 `api.cometapi.com/v1` | `COMETAPI_IGNORE_PATTERNS` 过滤模型；3s timeout。 |
| 28 | `AiProviders/novita/index.js` | Novita.ai | OpenAI 兼容 `api.novita.ai/v3/openai` | 模型清单缓存到 `STORAGE_DIR/models/novita`。 |
| 29 | `AiProviders/ppio/index.js` | PPIO | OpenAI 兼容 `api.ppinfra.com/v3/openai` | 加 `HTTP-Referer` 与 `X-API-Source` 头。 |
| 30 | `AiProviders/apipie/index.js` | ApiPie | OpenAI 兼容 `apipie.ai/v1` | 模型清单缓存。 |
| 31 | `AiProviders/liteLLM/index.js` | LiteLLM Proxy | OpenAI 兼容 | 任意路径都行（自己搭代理）。 |
| 32 | `AiProviders/genericOpenAi/index.js` | 任意 OpenAI 兼容端点 | `openai` SDK + 自定义 headers | "兜底壳"——只要别人遵守 OpenAI 协议就能接；可注入 `parseCustomHeaders`。 |
| 33 | `AiProviders/lemonade/index.js` | AMD Lemonade（NPU/iGPU） | OpenAI 兼容 + `parseLemonadeServerEndpoint` | 本地化推理（PC AMD GPU）。 |
| 34 | `AiProviders/dellProAiStudio/index.js` | Dell Pro AI Studio | OpenAI 兼容 | 商用 PC 端推理。 |
| 35 | `AiProviders/dockerModelRunner/index.js` | Docker Model Runner | OpenAI 兼容 | 模型清单 24h 缓存到 `STORAGE_DIR/models/docker-model-runner`。 |
| 36 | `AiProviders/foundry/index.js` | Microsoft Foundry Local | OpenAI 兼容 + `parseFoundryBasePath` | 本地推理。 |
| 37 | `AiProviders/nvidiaNim/index.js` | NVIDIA NIM | OpenAI 兼容 + `parseNvidiaNimBasePath` | 企业 GPU 推理。 |
| 38 | `AiProviders/privatemode/index.js` | Privatemode（隐私推理） | OpenAI 兼容 | 内置 `contextWindows` 静态表。 |

**特殊"非 provider"目录：**

- `AiProviders/modelMap/`：**全局上下文窗口查询表**。`index.js` 是 `ContextWindowFinder` 单例，启动时拉取 BerriAI/litellm 上游 `model_prices_and_context_window.json`，缓存到 `STORAGE_DIR/models/context-windows/`（3 天过期），所有 provider 的 `promptWindowLimit()` 最终都查它。`legacy.js` 是离线兜底表。
- `AiProviders/modelRouter/`：**workspace 级智能路由**。`AnythingLLMModelRouter` 在 chat 入口前 `resolve(context)`：先跑"计算规则"（token 数、关键字等零成本规则），再跑"LLM 规则"（小模型预判，带缓存），最后回退到 sticky 路由或默认模型。命中后实例化目标 provider 作为 `delegateProvider`，本身只是一层装饰器。是 `chats/stream.js` 调度 `getLLMProvider` 之外的"另一条路"。

---

## 3. vectorDbProviders（9 家向量库）

### 3.1 统一形状

基类 `vectorDbProviders/base.js`（`class VectorDatabase`，200 行）定义全部抽象方法（详见 第 1 节 接口表）。一个典型 provider 的工作分三类：

1. **生命周期**：`connect()` 建 client → `heartbeat()` 健康检查 → `reset()` 清库；
2. **namespace 级**：`hasNamespace(ns)` / `namespaceCount(ns)` / `"delete-namespace"({namespace})` / `deleteVectorsInNamespace`；
3. **文档级**：
   - `addDocumentToNamespace(ns, docData, fullPath)`：从文件读取分块 → 检查 `cachedVectorInformation`（向量缓存）→ 命中则直接灌入；未命中则调 `TextSplitter` 切分、调 `embedder.embedChunks()` 生成向量、写库、再 `storeVectorResult` 落地缓存；
   - `deleteDocumentFromNamespace(ns, docId)`；
   - `performSimilaritySearch({namespace, input, LLMConnector, similarityThreshold, topN, filterIdentifiers})`：对用户 query 做 `LLMConnector.embedTextInput(input)` 拿到 queryVector，再调内部 `similarityResponse({client, namespace, queryVector,...})` 实际查库；
   - 大多数 provider 还有 `rerankedSimilarityResponse`（先 topN×3 召回，再 NativeEmbeddingReranker 重排）。

### 3.2 全部 Provider 清单

| # | 路径 | 接入 | 关键差异 |
|---|---|---|---|
| 1 | `vectorDbProviders/lance/index.js` | `@lancedb/lancedb` 本地嵌入式 | **默认**。零外部依赖，文件存到 `STORAGE_DIR/lancedb/`。`distanceToSimilarity` 把 L2 距离归一为 0~1；`tables()` 直接列 LanceDB 表；自带 reranker 流程。 |
| 2 | `vectorDbProviders/pinecone/index.js` | `@pinecone-database/pinecone` SDK | 全云。`describeIndex` 检查 ready；`namespaces` 概念直接对接 Pinecone 内置 namespace。 |
| 3 | `vectorDbProviders/chroma/index.js` | `chromadb` SDK | 自建 Chroma 实例。`COLLECTION_REGEX` + `normalize()` 把不合规的 workspace slug 改写为合法 collection 名（3-63 字符、不能是 IPv4）。 |
| 4 | `vectorDbProviders/chromacloud/index.js` | `chromadb` 的 `CloudClient`，**继承自 `Chroma`** | 只 override `connect()`；带 Chroma Cloud quota 表（maxEmbeddingDim 4096、maxDocBytes 16384 等）。 |
| 5 | `vectorDbProviders/qdrant/index.js` | `@qdrant/js-client-rest` | REST 客户端；`cluster.clusterStatus()` 健康检查；可选 API key。 |
| 6 | `vectorDbProviders/weaviate/index.js` | `weaviate-ts-client` SDK | 字段名需 `camelCase`（专门引了 `helpers/camelcase.js`）；`misc.liveChecker()` 健康检查。 |
| 7 | `vectorDbProviders/milvus/index.js` | `@zilliz/milvus2-sdk-node` 的 gRPC SDK | `normalize()` 强制 collection 名只能字母数字下划线且必须字母/下划线开头，否则前缀 `anythingllm_`。 |
| 8 | `vectorDbProviders/zilliz/index.js` | **继承自 `Milvus`** | Zilliz Cloud 即 Milvus 云版，只 override `connect()`（用 `ZILLIZ_ENDPOINT` + `ZILLIZ_API_TOKEN`）。 |
| 9 | `vectorDbProviders/astra/index.js` | `@datastax/astra-db-ts` | DataStax Astra DB；`sanitizeNamespace` 给所有 namespace 加 `ns_` 前缀。 |
| 10 | `vectorDbProviders/pgvector/index.js` | `pg` 原生 + `pgvector` 扩展 | **特例**：单表多 workspace（按 `namespace` 列区分），用 SQL 操作子查询；支持多种距离算子（`<->` L2、`<#>` 内积、`<=>` cosine 等）；`reset()` 是 DROP TABLE 因为向量维度不能 ALTER。表名可配置 `PGVECTOR_TABLE_NAME`（默认 `anythingllm_vectors`）。 |

工厂在 `helpers/index.js:87` 的 `getVectorDbClass(name)`，name 来自 `process.env.VECTOR_DB`。

---

## 4. EmbeddingEngines & EmbeddingRerankers

### 4.1 EmbeddingEngines 统一形状

每个 embedder 类暴露：

```
class XxxEmbedder {
  constructor() {
    this.model = process.env.EMBEDDING_MODEL_PREF;
    this.maxConcurrentChunks = N;        // 每次 API 调用最多 N 段文本
    this.embeddingMaxChunkLength = M;    // 每段最大字符/token 数（与 TextSplitter 协商）
  }
  embedTextInput(text)        // 单段 → 单向量
  embedChunks(textChunks)     // 多段 → 多向量，内部 toChunks 切批 + reportEmbeddingProgress 上报
}
```

### 4.2 全部 Embedding Engines

| # | 路径 | 接入 | 关键说明 |
|---|---|---|---|
| 1 | `EmbeddingEngines/native/index.js` (+ `constants.js`) | `@xenova/transformers` 在 Node 本地跑 | **默认**。`defaultModel = "Xenova/all-MiniLM-L6-v2"`（23MB）；可换 `Xenova/nomic-embed-text-v1`（139MB，8k ctx）、`MintplexLabs/multilingual-e5-small`。模型缓存到 `STORAGE_DIR/models/`；HF 不通时回退到 `cdn.anythingllm.com/support/models/`。`chunkPrefix` / `queryPrefix` 是 e5/nomic 类模型要求的提示前缀。 |
| 2 | `EmbeddingEngines/openAi/index.js` | `openai` SDK | 默认 `text-embedding-ada-002`；批次 500；8191 token。 |
| 3 | `EmbeddingEngines/azureOpenAi/index.js` | `openai` 的 `AzureOpenAI` | 单次最多 16 段（Azure 限制）。 |
| 4 | `EmbeddingEngines/gemini/index.js` | Gemini OpenAI 兼容端点 | 默认 `gemini-embedding-001`，2048 token；批次 4。 |
| 5 | `EmbeddingEngines/cohere/index.js` | `cohere-ai` SDK | 默认 `embed-english-v3.0`；query/doc 用不同 `inputType`。 |
| 6 | `EmbeddingEngines/mistral/index.js` | Mistral OpenAI 兼容 | 默认 `mistral-embed`。 |
| 7 | `EmbeddingEngines/ollama/index.js` | `ollama` SDK | 批次默认 1，可调 `OLLAMA_EMBEDDING_BATCH_SIZE`。 |
| 8 | `EmbeddingEngines/voyageAi/index.js` | `@langchain/community` 的 `VoyageEmbeddings` | 默认 `voyage-3-lite`；批次 128；按模型查 chunk 上限。 |
| 9 | `EmbeddingEngines/liteLLM/index.js` | LiteLLM Proxy | 批次 500。 |
| 10 | `EmbeddingEngines/openRouter/index.js` | OpenRouter | 默认 `baai/bge-m3`。 |
| 11 | `EmbeddingEngines/lmstudio/index.js` | LM Studio | 批次 1（本地小服务）。 |
| 12 | `EmbeddingEngines/localAi/index.js` | LocalAI | 标准壳。 |
| 13 | `EmbeddingEngines/lemonade/index.js` | AMD Lemonade | 批次 50。 |
| 14 | `EmbeddingEngines/genericOpenAi/index.js` | 任意 OpenAI 兼容端点 | 兜底壳；`maxConcurrentChunks` 由环境/getter 决定。 |

### 4.3 EmbeddingRerankers

只有一个：`EmbeddingRerankers/native/index.js` —— `NativeEmbeddingReranker`，模型 `Xenova/ms-marco-MiniLM-L-6-v2`（取代旧的 mxbai-rerank-xsmall，CPU 上 18 文档从 6s 降到 1.6s）。单例 `#model` / `#tokenizer` / `#transformers` 懒加载；缓存路径同 native embedder（`STORAGE_DIR/models/`）。LanceDB 的 `rerankedSimilarityResponse` 是它的主要消费者。

### 4.4 EmbeddingWorkerManager.js（单文件，~200 行）

**作用**：当 workspace 上传文档触发 embedding 时，**fork 一个子进程**（`embedding-worker.js`，位于 `BackgroundWorkers/jobs/`）跑实际向量化，主线程通过 SSE 实时把进度推给前端，避免 embedding 阻塞主 Express 事件循环。

关键数据结构：
- `runningWorkers: Map<slug, {worker, jobId}>` —— 每个 workspace 至多一个 worker；
- `sseConnections: Map<slug, Set<Response>>` —— 多前端 SSE 共享同一份进度流；
- `eventHistory: Map<slug, event[]>` —— SSE 重连时回放历史事件（`all_complete` 后 10s 清空）。

关键函数：
- `embedFiles(slug, files, workspaceId, userId)`：若已有 worker → `worker.send({type:"add_files"})` 追加；否则通过 `BackgroundService.spawnWorker` 起新 worker。
- `removeQueuedFile(slug, filename)`：告诉 worker 跳过队列中的文件，并清理事件历史。
- `addSSEConnection/removeSSEConnection`：前端 EventSource 注册/注销。
- `isNativeEmbedder()`：判断是否启用了 worker 流（非 native embedder 走旧的同步路径 `Document.addDocuments`，仍能通过 `emitProgress` 发 SSE）。

---

## 5. TextSplitter（重要）

**单文件 `TextSplitter/index.js`**，导出 `TextSplitter` 类，内部委托给 `RecursiveSplitter`（Langchain `@langchain/textsplitters` 的 `RecursiveCharacterTextSplitter`）。

**默认值**：
- `chunkSize = 1000`（字符数，非 token）；
- `chunkOverlap = 20`；
- `chunkPrefix = ""`（e5/nomic 等模型可以注入 `search_document: `）；
- `chunkHeaderMeta = null`（可注入文档标题、发布日期、源 URL 等，会被序列化为 `<document_metadata>...</document_metadata>` 前缀）。

**静态工具方法**：
- `TextSplitter.determineMaxChunkSize(preferred, embedderLimit)`：取 `min(preferred, embedderLimit)`，确保不超过 embedding 模型硬上限；
- `TextSplitter.buildHeaderMeta(metadata)`：从 `{title, published, chunkSource}` 抽出可注入的 header（`chunkSource` 必须是 `link://` 或 `youtube://` 才会被采纳，避免暴露内部路径）。

**在 RAG pipeline 的位置**：
1. Collector（`collector/`，另一卷）首次切分一次（粗切）；
2. Server 端 `addDocumentToNamespace` 拿到 collector 落地的 JSON 文档后，**再用 TextSplitter 二次切分**（用当前 embedder 的 `embeddingMaxChunkLength` 作上限），保证不超模型上限；
3. 切完每段 prepend `stringifyHeader()` 输出的 metadata + `chunkPrefix`，再交 embedder 转向量。

切分策略：`RecursiveCharacterTextSplitter` 按 `["\n\n","\n"," ",""]` 优先级回退切分——尽量在段落/换行/词边界断开，最坏才在字符断。

---

## 6. SpeechToText & TextToSpeech

### 6.1 STT（语音转文字）

入口 `SpeechToText/index.js` 的 `getSTTProvider()` 按 `STT_PROVIDER` 分发；默认值字符串 `"native"` 但**无 native 实现**——浏览器端走 Web Speech API，本目录只处理服务器端 provider。

| 路径 | 接入 | 说明 |
|---|---|---|
| `SpeechToText/openAi/index.js` | `openai` SDK 的 `audio.transcriptions` | 默认 `whisper-1`；`toFile(buffer, filename)` 包装。 |
| `SpeechToText/openAiGeneric/index.js` | 任意 OpenAI 兼容端点 | 兜底壳；可能需要 `convertAudioBufferToWav` 转码。 |
| `SpeechToText/lemonade/index.js` | AMD Lemonade | 调 `convertAudioBufferToWav`（whisper.cpp 后端拒绝 webm/opus）。 |
| `SpeechToText/deepgram/index.js` | Deepgram REST | 默认 `nova-3`；根据扩展名设 `Content-Type` 提示。 |
| `SpeechToText/helpers.js` | —— | `convertAudioBufferToWav` 借 collector 的 ffmpeg 把 webm/opus 转成 16kHz mono WAV，供 whisper.cpp 后端用。 |

### 6.2 TTS（文字转语音）

入口 `TextToSpeech/index.js` 的 `getTTSProvider()` 按 `TTS_PROVIDER` 分发；默认 `"openai"`。

| 路径 | 接入 | 说明 |
|---|---|---|
| `TextToSpeech/openAi/index.js` | `openai` SDK 的 `audio.speech.create` | 默认 voice `alloy`，model `tts-1`。 |
| `TextToSpeech/elevenLabs/index.js` | `elevenlabs` SDK | 默认 voice `21m00Tcm4TlvDq8ikWAM`（Rachel），model `eleven_multilingual_v2`；带 `voices()` 静态方法供前端选音色。 |
| `TextToSpeech/kokoro/index.js` | kokoro-fastapi（OpenAI 兼容） | 默认 voice `af_bella`；本地化 TTS。 |
| `TextToSpeech/openAiGeneric/index.js` | 任意 OpenAI 兼容 | 兜底壳。 |

注：浏览器端"默认 TTS"是 Web Speech `speechSynthesis`（前端独立处理），本目录是"用外部 API 替换浏览器 TTS"的服务器端实现。

---

## 7. vectorStore（本地向量缓存）

**目录只有一个文件**：`vectorStore/resetAllVectorStores.js`（60 行）。**重要：它不是"另一种向量库"**，而是"换 embedding 模型/向量库时**清空所有本地缓存与远程 namespace** 的运维工具"。

真正的"本地向量缓存"实现在 `utils/files/index.js`（属于另一卷的范围），核心两个函数：
- `storeVectorResult(vectorData, filename)`：把 embedding 结果落地到 `STORAGE_DIR/vector-cache/<sha>.json`；
- `cachedVectorInformation(filename, checkOnly)`：addDocument 时按内容 hash 命中缓存，**避免重复 embedding 同一文档**（换向量库重新灌入时直接用缓存的向量，省 API 费用）。

`resetAllVectorStores({vectorDbKey})` 干的事：
1. `purgeEntireVectorCache()` 清整个 `vector-cache/` 文件夹；
2. `DocumentVectors.delete()` + `Document.delete()` 清数据库的文档/向量记录；
3. 对每个 workspace 调 `VectorDb["delete-namespace"]({namespace: slug})` 清远程命名空间；
4. pgvector 特例：直接 `VectorDb.reset()` DROP TABLE（因为 vector 列维度不能 ALTER）。

调用场景：用户在管理后台切换 embedding 引擎 / 向量库时，触发此函数防止维度/格式不匹配。

---

## 8. RAG 端到端时序图（带文件路径）

```
浏览器：用户在 workspace 里发一条消息
  │
  ▼  POST /api/workspace/:slug/chat
endpoints/workspaces.js                          (路由层，另一卷)
  │
  ▼  根据 workspace.chatMode
utils/chats/stream.js   或   utils/chats/index.js
  │
  ├── 若 workspace 绑了 router：
  │     utils/AiProviders/modelRouter/index.js
  │       └─ AnythingLLMModelRouter.resolve()    （选 delegateProvider）
  │
  ▼  否则
utils/helpers/index.js : getLLMProvider({provider, model})    第 136 行
  │   └─ new XxxLLM(embedder, modelPref)
  │       └─ embedder = utils/helpers/index.js : getEmbeddingEngineSelection()  第 274 行
  │            └─ new XxxEmbedder()   （默认 NativeEmbedder）
  │
  ▼  需要检索上下文时
utils/helpers/index.js : getVectorDbClass()   第 87 行
  │   └─ 实例化 LanceDb / Pinecone / Chroma / PGVector / ...
  │
  ▼  执行检索
vectorDbProviders/<vdb>/index.js : performSimilaritySearch({
    namespace: workspace.slug,
    input: userMessage,
    LLMConnector: llm,      ← 用 llm.embedTextInput(input) 拿 queryVector
    similarityThreshold,
    topN,
    filterIdentifiers,
  })
  │   └─ similarityResponse({client, namespace, queryVector, ...})
  │   └─ （LanceDB 额外）EmbeddingRerankers/native/index.js : rerank()
  │
  ▼  得到 contextTexts + sources
回到 utils/chats/stream.js
  │   └─ llm.constructPrompt({systemPrompt, contextTexts, chatHistory, userPrompt, attachments})
  │
  ▼
llm.streamGetChatCompletion(messages, {temperature})
  │   └─ utils/helpers/chat/LLMPerformanceMonitor.js : measureStream()
  │
  ▼
llm.handleStream(response, stream, {uuid, sources})
  │   └─ 通过 utils/helpers/chat/responses.js : writeResponseChunk() 把 token 写回 SSE
  │
  ▼
浏览器：流式接收文字 + 最终 sources

文档导入侧（独立链路）：
  上传文件
    ▼ collector/ 处理（另一卷）→ 落地 JSON 到 STORAGE_DIR/documents/
    ▼ endpoints/workspaces.js : POST /update-embeddings
    ▼ EmbeddingWorkerManager.js : embedFiles(slug, files, workspaceId, userId)
    ▼ fork 子进程 BackgroundWorkers/jobs/embedding-worker.js
        ▼ vectorDbProviders/<vdb>/index.js : addDocumentToNamespace()
            ├─ utils/files/index.js : cachedVectorInformation()   缓存命中？
            ├─ TextSplitter/index.js : splitText()                未命中则切分
            ├─ embedder.embedChunks(chunks)                       embedding
            ├─ 写入向量库
            └─ utils/files/index.js : storeVectorResult()         落地缓存
    ▼ SSE 推 all_complete 给前端
```

---

## 9. 新人快速导航表

| 我想做什么 | 应该看 |
|---|---|
| 加一个新的 LLM provider | `AiProviders/<name>/index.js`（仿 `openAi/index.js`）+ `utils/helpers/index.js` 的 `getLLMProvider`/`getLLMProviderClass`/`getBaseLLMProviderModel` 加 case + 前端 `frontend/src/components/LLMSelection/` 加 UI 卡片 |
| 加一个新的向量库 | `vectorDbProviders/<name>/index.js` 继承 `VectorDatabase` + `helpers/index.js` 的 `getVectorDbClass` 加 case + `vectorDbProviders/base.js` 看抽象方法清单 |
| 加一个新的 embedding 引擎 | `EmbeddingEngines/<name>/index.js`（仿 `openAi/index.js`）+ `helpers/index.js` 的 `getEmbeddingEngineSelection` 加 case |
| 改 chunk size / overlap | `TextSplitter/index.js` 第 159 行（默认 `chunkSize=1000`、`chunkOverlap=20`）；运行时 workspace 级覆盖见 `models/workspace.js` 的 `openAiTemp` 同位置字段 |
| 看上下文窗口怎么定 | `AiProviders/modelMap/index.js` (`ContextWindowFinder`) + `AiProviders/modelMap/legacy.js`（离线兜底） |
| 调试 embedding worker 卡死 | `EmbeddingWorkerManager.js` + `BackgroundWorkers/jobs/embedding-worker.js`（另一卷） |
| 换 embedding 引擎清空缓存 | `vectorStore/resetAllVectorStores.js` + `utils/files/index.js` 的 `purgeEntireVectorCache` |
| 看 LanceDB 默认存哪 | `vectorDbProviders/lance/index.js` 的 `get uri()` —— `STORAGE_DIR/lancedb/` |
| 接入新 STT/TTS | `SpeechToText/index.js` 或 `TextToSpeech/index.js` 加 switch case + 子目录实现 `transcribe()` 或 `ttsBuffer()` |
| 让某模型不带 system prompt | 仿 `bedrock/index.js` 的 `noSystemPromptModels` 或 `gemini/index.js` 的 `NO_SYSTEM_PROMPT_MODELS` |
| 给 LLM 调用加性能埋点 | 用 `utils/helpers/chat/LLMPerformanceMonitor.js` 的 `measureAsyncFunction` / `measureStream` 包裹（所有 provider 已统一） |
| 用 reranker 提升 RAG 命中 | `EmbeddingRerankers/native/index.js`；LanceDB 已默认调用，其它 vdb 自行接入 |
| 接入 workspace 智能路由 | `AiProviders/modelRouter/index.js`（`AnythingLLMModelRouter`）+ `utils/router/`（另一卷） |
| Bedrock IAM 鉴权失败 | `AiProviders/bedrock/utils.js` 的 `createBedrockCredentials` / `getBedrockAuthMethod` |
| Ollama 本地模型 ctx 不对 | `AiProviders/ollama/index.js` 的 `cacheContextWindows()`，或手动设 `OLLAMA_MODEL_CTX` |
