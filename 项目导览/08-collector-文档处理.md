# 08 · Collector 文档处理服务

> 本文档面向 AnythingLLM 新人，目的是把 `F:/git仓库/anything-llm/collector/` 这个独立 Node.js 服务讲清楚：**它怎么把一份原始 PDF / 网页 / 音频变成 server 端可向量化的 JSON 文档？**

---

## 1. 模块总览

### 1.1 为什么要单独拆一个 collector 进程？

AnythingLLM 把"文档解析"和"主业务（聊天 / 鉴权 / 向量库）"在物理进程上做了**职责切分**：

- **主 server**（`server/` 目录，默认 3001 端口）—— Web API、鉴权、对话、嵌入、向量库交互。
- **collector**（`collector/` 目录，默认 8888 端口）—— 重 IO/CPU 的文件解析：PDF / DOCX / 音频转写 / OCR / Puppeteer 抓网页 / GitHub 仓库克隆…

这样做的好处：

| 收益 | 说明 |
|---|---|
| **隔离崩溃** | Puppeteer / tesseract.js / ffmpeg 任何一个解析器挂掉，只死 collector 子进程，主 server 仍可服务对话 |
| **解放主线程** | 解析单张 200 页 PDF 可能锁 CPU 几分钟，不能阻塞主 server 的实时聊天 |
| **可独立缩容** | Docker 部署时可以给 collector 单独分配 CPU/内存 |
| **依赖隔离** | collector 里有 `puppeteer`、`@xenova/transformers`、`tesseract.js` 等"巨型依赖"，主 server 不必背着它们 |

### 1.2 通信方式：HTTP + 共享密钥签名

server → collector 的所有 RPC 都走 HTTP（不是 grpc / 不是 socket）：

- server 端代码在 `server/utils/collectorApi/`，用 `fetch` 调 `http://localhost:8888/<path>`。
- 每个请求都带 **`X-Integrity` 头**，是 server 用 RSA 私钥签的请求体 hash。collector 用对应的公钥校验（见 `collector/utils/comKey/index.js`）。
- 涉及"原始凭据明文"传输的接口（GitHub PAT、Confluence Token…）还会带 **`X-Payload-Signer` 头**，里面是 server 用 RSA 私钥加密过的 EncryptionManager 对称密钥；collector 用公钥解出来后塞进 `EncryptionWorker`（见 `collector/middleware/setDataSigner.js`），就能跟 server 用同一把 AES 钥匙加解密敏感字段。

> 关键不变量：**collector 永远不持有自己的密钥**。它只是个"被动解析工"，所有信任都来自跟 server 共享的 `server/storage/comkey/ipc-pub.pem`。

### 1.3 数据流

```
浏览器拖入 file.pdf
   │
   ▼
server: POST /api/document/upload
   │   (Multer 把 file 写到 server/storage/hotdir/file.pdf)
   ▼
server: collectorApi.processDocument("file.pdf")
   │   (内部 fetch http://localhost:8888/process)
   ▼
collector: POST /process (verifyPayloadIntegrity 校验)
   │
   ▼
processSingleFile/index.js     ← 根据扩展名 dispatch
   │
   ▼
processSingleFile/convert/asPDF/index.js
   │   1. PDFLoader 提取文本（失败则走 OCRLoader）
   │   2. 拼接 pageContent + 元数据 (title/docAuthor/wordCount/token_count_estimate…)
   │   3. writeToServerDocuments() 写入 server/storage/documents/custom-documents/<slug>-<uuid>.json
   ▼
collector: HTTP 200 返回 { documents: [{ ...metadata, pageContent, location }] }
   │
   ▼
server: 拿到 documents[].location，登记到 SQLite (workspace_documents 表)
   │
   ▼
用户在 UI 点 "Move to workspace"
   │
   ▼
server: 读 json → 切分 → embedder.embed(chunks) → vectorDb.insert()
```

### 1.4 hotdir 机制

`collector/hotdir/` 是一个**"中转篮"**：

- **server** 在 Multer 中把上传文件落盘到 `server/storage/hotdir/<filename>`。注意：在 monorepo 部署里 `collector/hotdir/` 通常是软链接或直接指向 `server/storage/hotdir/`（`utils/constants.js` 把 `WATCH_DIRECTORY` 算成 `collector/../hotdir`）。
- **collector** 启动时（`index.js` 第 218 行 `wipeCollectorStorage()`）会清空 hotdir 里除 `__HOTDIR__.md` 外的所有残留文件，防止旧进程崩溃留下的脏数据。
- 每个 `convert/asXxx.js` 解析完后会 `trashFile(fullFilePath)` 删除源文件——hotdir 用完即抛，不是长期存储。
- ⚠️ **它不是 chokidar 那种"扔进去自动入库"的真正 hotdir**。文件名"hotdir"是历史遗留，实际由 server 显式 POST 通知 collector 处理哪个文件。

---

## 2. 启动入口

### 2.1 `collector/index.js`（约 230 行，请务必先读这个文件）

```javascript
const app = express();
const FILE_LIMIT = "3GB";    // 单次请求 body 上限 3GB
const COLLECTOR_PORT = getCollectorPort();  // 默认 8888

app.use(bodyParser.text({ limit: FILE_LIMIT }), bodyParser.json({...}), ...);

app.post("/process",      [verifyPayloadIntegrity], processSingleFile handler);
app.post("/parse",        [verifyPayloadIntegrity], 同上但 parseOnly=true);
app.post("/process-link", [verifyPayloadIntegrity], processLink handler);
app.post("/util/get-link",          [verifyPayloadIntegrity], 仅取文本不入库);
app.post("/util/convert-audio-to-wav", [verifyPayloadIntegrity], ffmpeg 转 wav);
app.post("/process-raw-text",       [verifyPayloadIntegrity], 文本直入);

extensions(app);   // 挂载 /ext/* 一票路由（GitHub、Confluence、YouTube…）

app.get("/accepts", → 返回 ACCEPTED_MIMES);
app.all("*",        → 200);   // 兜底，避免 404 刷日志

app.listen(8888, async () => { await wipeCollectorStorage(); ... });
```

要点：

| 行为 | 解释 |
|---|---|
| `FILE_LIMIT = "3GB"` | 之所以这么大，是因为 server 把整个文件 base64 后塞进 JSON body 转发；不放开会拒收 |
| `app.all("*", → 200)` | 不返回 404，对探活/反向代理友好 |
| `wipeCollectorStorage()` 在 listen 回调里 | 启动时先洗一遍 hotdir 和 storage/tmp，防止"上次崩溃留下的半成品" |

### 2.2 `nodemon.json`

```json
{ "events": {} }
```

空配置——dev 监听规则全写在 `package.json` 的 `scripts.dev` 里：

```bash
nodemon --ignore hotdir --ignore storage --trace-warnings index.js
```

**为什么 ignore hotdir / storage？** 因为它们是运行时产物，文件每秒都在变；如果不 ignore，nodemon 会无限重启。

### 2.3 `package.json` 关键依赖速查

| 依赖 | 用途 |
|---|---|
| `express` / `body-parser` / `cors` | HTTP 服务基础 |
| `pdf-parse` | PDF 文本提取（提供 `pdf.js` 底层） |
| `mammoth` | DOCX → 纯文本（实际项目里现用 `langchain` 的 `DocxLoader`，但 `mammoth` 仍是同步直接备份） |
| `officeparser` | 解析 `.pptx` / `.odt` / `.odp` |
| `node-xlsx` | 解析 `.xlsx`，输出 2D 数组 |
| `mbox-parser` | 解析邮件归档 `.mbox`（每封邮件一条 document） |
| `epub2` (Mintplex fork) | 解析 `.epub` |
| `tesseract.js` | OCR 引擎（扫描 PDF + 图片） |
| `sharp` | 图像处理（OCR 时把 PDF 页面渲染成 PNG） |
| `wavefile` | WAV 文件读写（本地 Whisper 用） |
| `@xenova/transformers` | 在 Node 里跑 ONNX 版 Whisper（本地转写） |
| `openai` | OpenAI Whisper API（远程转写） |
| `puppeteer` | Headless Chromium 抓网页 |
| `langchain` + `@langchain/community` | 文档 loader：Puppeteer、Docx、EPub、GithubRepo |
| `turndown` + `node-html-parser` + `html-to-text` | HTML → Markdown / 纯文本 |
| `cheerio`（实际通过 `node-html-parser`） | HTML 解析 |
| `mime` | 文件 MIME 推断 |
| `slugify` / `uuid` | 文件名/ID 生成 |
| `js-tiktoken` | token 数估算（cl100k_base 编码） |
| `winston` | 生产模式日志输出 |
| `youtube-transcript-plus` / `youtubei.js` | YouTube 字幕和视频元数据抓取 |
| `fix-path` / `strip-ansi` | macOS GUI 启动场景修复 `$PATH`，让 ffmpeg/python 能被找到 |

---

## 3. middleware/

只有 3 个文件：

### 3.1 `verifyIntegrity.js` —— `verifyPayloadIntegrity`

**功能**：用 `comKey.verify(signature, request.body)` 校验 `X-Integrity` 头里的 RSA-SHA256 签名是否匹配请求体。

**关键代码**：

```javascript
function verifyPayloadIntegrity(request, response, next) {
  const comKey = new CommunicationKey();
  if (process.env.NODE_ENV === "development") {
    comKey.log("verifyPayloadIntegrity is skipped in development.");
    runtimeSettings.parseOptionsFromRequest(request);
    next(); return;
  }
  const signature = request.header("X-Integrity");
  if (!signature) return response.status(400).json({ msg: "Failed integrity signature check." });
  const validSignedPayload = comKey.verify(signature, request.body);
  if (!validSignedPayload) return response.status(400).json({...});
  runtimeSettings.parseOptionsFromRequest(request);  // 顺便提取 runtimeSettings
  next();
}
```

**注意点**：

- dev 模式**完全跳过签名校验**，方便本地调试。
- 校验顺路会调 `runtimeSettings.parseOptionsFromRequest(request)`，把 `options.runtimeSettings.allowAnyIp` / `browserLaunchArgs` 等动态配置塞进单例。

### 3.2 `setDataSigner.js` —— `setDataSigner`

**功能**：解出 `X-Payload-Signer` 头里 server 用 RSA 私钥加密过的对称密钥，构造一个 `EncryptionWorker` 实例挂到 `response.locals.encryptionWorker`。

**用途**：只有需要"加密/解密敏感字段"的接口才挂这个中间件——典型是 `/ext/*` 系列（GitHub PAT、Confluence Token 等要写进 chunkSource，方便 resync 时复用）。所以你会看到 `extensions/index.js` 里很多路由都是 `[verifyPayloadIntegrity, setDataSigner]` 两个中间件组合。

### 3.3 `httpLogger.js`

仅 dev 模式启用（且 `ENABLE_HTTP_LOGGER` 为真），打彩色的 `[HTTP] 200 POST -> /process @ 10:23:45` 之类日志，便于调试。

---

## 4. processSingleFile/ —— 单文件处理（核心）

### 4.1 `index.js`（路由分发器）

```javascript
async function processSingleFile(targetFilename, options = {}, metadata = {}) {
  const fullFilePath = normalizePath(
    options.absolutePath || path.resolve(WATCH_DIRECTORY, targetFilename)
  );
  // 安全：path traversal 防御
  if (!options.absolutePath && !isWithin(WATCH_DIRECTORY, fullFilePath))
    return { success: false, reason: "Filename is a not a valid path to process." };
  if (RESERVED_FILES.includes(targetFilename)) return ...;
  if (!fs.existsSync(fullFilePath)) return ...;

  const fileExtension = path.extname(fullFilePath).toLowerCase();
  let processFileAs = fileExtension;
  if (!SUPPORTED_FILETYPE_CONVERTERS.hasOwnProperty(fileExtension)) {
    if (isTextType(fullFilePath)) processFileAs = ".txt";       // 兜底当文本
    else { trashFile(fullFilePath); return { success: false, ... }; }
  }
  const FileTypeProcessor = require(SUPPORTED_FILETYPE_CONVERTERS[processFileAs]);
  return await FileTypeProcessor({ fullFilePath, filename, options, metadata });
}
```

**核心思想**：根据 `path.extname` 查 `SUPPORTED_FILETYPE_CONVERTERS` 表（在 `utils/constants.js`）拿到对应 `convert/asXxx.js` 的路径，`require` 它并调用统一签名的函数 `({ fullFilePath, filename, options, metadata }) => { success, reason, documents }`。

**`SUPPORTED_FILETYPE_CONVERTERS` 完整映射表**（来自 `utils/constants.js`）：

| 扩展名 | 走哪个 converter |
|---|---|
| `.txt` / `.md` / `.org` / `.adoc` / `.rst` / `.csv` / `.json` / `.html` | `convert/asTxt.js` |
| `.pdf` | `convert/asPDF/index.js` |
| `.docx` | `convert/asDocx.js` |
| `.pptx` / `.odt` / `.odp` | `convert/asOfficeMime.js` |
| `.xlsx` | `convert/asXlsx.js` |
| `.mbox` | `convert/asMbox.js` |
| `.epub` | `convert/asEPub.js` |
| `.mp3` / `.wav` / `.mp4` / `.mpeg` / `.ogg` / `.oga` / `.opus` / `.m4a` / `.webm` | `convert/asAudio.js` |
| `.png` / `.jpg` / `.jpeg` / `.webp` | `convert/asImage.js` |

> **未被支持的扩展名**：调用 `isTextType()`（先看 MIME，再用首 1KB 字节做 null/控制字符比例判断），如果像文本就当 `.txt` 处理，否则报错。

### 4.2 `convert/` 各解析器详解

**统一输出格式**（每个 `asXxx.js` 最终都构造这个 `data` 对象，传给 `writeToServerDocuments`）：

```javascript
{
  id: v4(),                          // UUID
  url: "file://" + fullFilePath,     // 或 web://... obsidian://... github://...
  title, docAuthor, description, docSource, chunkSource,
  published,                          // 文件创建时间字符串
  wordCount,                          // 简单按空格分
  pageContent,                        // ⭐ 真正的正文
  token_count_estimate,               // tokenizer.tokenizeString(pageContent)
}
```

---

#### 4.2.1 `asTxt.js`（纯文本）

- 用 `fs.readFileSync(filePath, "utf8")` 一把读完，没有任何解析。
- 对应所有"看起来像文本"的扩展（`.md` / `.json` / `.csv` / `.html` 全走这里 —— **不会渲染 HTML / 解析 Markdown，就是把源码当文本入库**）。
- 这是最朴素也最常用的 fallback。

#### 4.2.2 `asPDF/index.js` + `asPDF/PDFLoader/`

```javascript
const pdfLoader = new PDFLoader(fullFilePath, { splitPages: true });
let docs = await pdfLoader.load();
if (docs.length === 0) {  // 文本提取空 → 大概率是扫描件 → 上 OCR
  docs = await new OCRLoader({ targetLanguages: options?.ocr?.langList }).ocrPDF(fullFilePath);
}
```

**`PDFLoader/index.js`** 自实现的轻量级 loader：

- 用 `pdf-parse` 内置的 `pdf.js` v1.10.100 提取文本。
- 按 Y 坐标变化决定是否插换行（避免词被空格拼到下一行）。
- 输出每页一个 `{ pageContent, metadata: { source, pdf: { version, info, metadata, totalPages }, loc: { pageNumber } } }`。

**OCR 降级**：如果 PDF 是扫描件（pdf.js 提取出 0 字符），自动用 `OCRLoader.ocrPDF()` 把页面渲染成 PNG（用 `sharp`），再用 `tesseract.js` 多 worker 并行识别。详见第 9.2 节。

#### 4.2.3 `asDocx.js`

```javascript
const { DocxLoader } = require("langchain/document_loaders/fs/docx");
const loader = new DocxLoader(fullFilePath);
const docs = await loader.load();
// 拼接所有 pageContent
```

底层用 `mammoth` 库（langchain 包装的）把 DOCX 转成纯文本。

#### 4.2.4 `asOfficeMime.js`

```javascript
const officeParser = require("officeparser");
content = await officeParser.parseOfficeAsync(fullFilePath);
```

`officeparser` 一个库覆盖 `.pptx` / `.odt` / `.odp`，统一返回纯文本字符串。

#### 4.2.5 `asXlsx.js`

最复杂的一个解析器（约 195 行）：

1. `xlsx.parse(filePath)` 拿到 `[{name, data: 2D 数组}, ...]`。
2. **每个 Sheet 转成 CSV 字符串**（`convertToCSV()` 里给含逗号的单元格加引号）。
3. 分两种模式：
   - **`parseOnly: true`**：所有 sheet 拼成一个 document（用 `\nSheet: <name>\n<csv>\n` 分隔）。
   - **正常入库**：每个 sheet 单独写一个 `.json`，统一放进一个名为 `<slug>-<v4切片>/` 的子文件夹。

#### 4.2.6 `asMbox.js`

```javascript
const mails = await mboxParser(fs.createReadStream(fullFilePath));
for (const mail of mails) {
  // 每封邮件一个 document
  writeToServerDocuments({ data: { ...mail.text, docAuthor: mail.from?.text, title: subject + ".mbox", ... } });
}
```

**特殊点**：一封邮件 = 一个文档。一个 mbox 文件可能产出几十上百个 `documents[]`。

#### 4.2.7 `asEPub.js`

```javascript
const { EPubLoader } = require("langchain/document_loaders/fs/epub");
const loader = new EPubLoader(fullFilePath, { splitChapters: false });
const docs = await loader.load();
docs.forEach((doc) => (content += doc.pageContent));
```

`splitChapters: false` —— 整本书拼成一个 document 入库。

#### 4.2.8 `asAudio.js`（音频转写）

```javascript
const WHISPER_PROVIDERS = { openai: OpenAiWhisper, local: LocalWhisper };
const WhisperProvider = WHISPER_PROVIDERS[options?.whisperProvider] || WHISPER_PROVIDERS.local;
const whisper = new WhisperProvider({ options });
const { content, error } = await whisper.processFile(fullFilePath, filename);
```

- `options.whisperProvider` 来自 server 端的系统设置（`whisper-1` provider 字段），允许选 OpenAI Whisper API 或本地 `@xenova/transformers` 跑的 `Xenova/whisper-small`。
- 详见第 9.3 节 WhisperProviders。

#### 4.2.9 `asImage.js`（图片 OCR）

```javascript
let content = await new OCRLoader({
  targetLanguages: options?.ocr?.langList,
}).ocrImage(fullFilePath);
```

直接调 `tesseract.js`，单 worker 跑（图片不像 PDF 需要分页并行）。

---

## 5. processLink/ —— URL 抓取

### 5.1 `index.js`（两个入口函数）

- `processLink(link, scraperHeaders, metadata)` —— **入库**，调 `scrapeGenericUrl({ saveAsDocument: true })`。
- `getLinkText(link, captureAs)` —— **临时取文本**（agent 工具调用场景），`saveAsDocument: false`。

### 5.2 `convert/generic.js`（约 240 行，URL 抓取的核心）

#### 流程

```
URL → determineContentType(link)
  ├─ 是 YouTube URL → loadYouTubeTranscript(...)
  ├─ Content-Type 是 application/pdf 等已注册 MIME → downloadURIToFile + processSingleFile (处理为文件)
  └─ 否则 → getPageContent({ link, captureAs, headers })
        ├─ 首选：Puppeteer 抓真实渲染后 HTML → htmlToMarkdown 转 markdown
        └─ Puppeteer 挂了：fallback fetch + htmlToMarkdown
```

#### 反爬 / Cookie / UA 处理

```javascript
// 1. 用户可在 scraperHeaders 里传任意自定义头
let overrideHeaders = validatedHeaders(headers);
if (Object.keys(overrideHeaders).length > 0) {
  loader.scrape = async function () {
    ...
    await page.setExtraHTTPHeaders(overrideHeaders);  // 直接设置到 puppeteer 请求
    ...
  };
}

// 2. macOS 15.1+ 开发模式特例：headless=new 会让 Chromium 崩，自动切到非 headless
if (process.platform === "darwin" && process.env.NODE_ENV === "development") {
  launchConfig.headless = "false";
}

// 3. 自定义 browserLaunchArgs（来自 runtimeSettings，e.g. --proxy-server=...）
args: runtimeSettings.get("browserLaunchArgs")

// 4. Puppeteer 完全失败 → fetch 兜底，UA 伪装成 Chrome 85
"User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/85.0.4183.83 Safari/537.36,gzip(gfe)"
```

### 5.3 `helpers/index.js`

工具函数集：

| 函数 | 作用 |
|---|---|
| `parseContentType(header)` | 把 `text/html; charset=utf-8` 切成纯 MIME `text/html` |
| `getContentTypeFromURL(url)` | HEAD 请求 5 秒超时，拿 `Content-Type` |
| `determineContentType(uri)` | 综合决策走 `web` / `file` / `youtube` 哪条路径 |
| `processAsFile({ uri, saveAsDocument })` | URL → downloadURIToFile → processSingleFile 转交 |
| `returnResult({ success, content, documents, saveAsDocument })` | 统一不同模式下的返回 shape |

### 5.4 `helpers/htmlToMarkdown.js`（约 200 行）

把抓回来的 raw HTML 清洗 + 转 markdown，是搜索效果好坏的关键：

1. **优先取 `<article>` / `<main>` / `[role="main"]`** —— 砍掉页面 chrome（导航/侧栏）。
2. **删 junk**：`script` / `style` / `nav` / `footer` / `header` / `aside` / `iframe` / `svg` / `[aria-hidden="true"]` / `[hidden]` / 设了 `display:none` 的元素。
3. **链接/图片 URL 补绝对路径**（`resolveUrls()`）。
4. **删除黑名单图片**：GitHub camo 代理、shields.io 徽章、travis-ci 等噪音图。
5. **去 base64 内嵌图**（`data:` 开头直接 remove）。
6. **去维基百科风格的引用脚注**（`sup.reference`、`.reflist`、`#References`）。
7. 用 `Turndown` 转 markdown，自定义 `compactLinks` 规则避免长 alt 文本。
8. **后处理正则**：删超长 URL（>200 字符）的图/链接、删 `[1]` / `[edit]`、压缩 3+ 个连续换行成 2 个。

> 这一步是 RAG 召回质量的隐形天花板。如果用户抱怨"搜不到主体内容"，先看这里有没有把正文砍错。

---

## 6. processRawText/

### 6.1 `index.js`

用户在 UI 里直接贴一段文本（"我有一段说明书，不想存成文件"），server 把它 POST 到 `/process-raw-text`，进入这里：

```javascript
async function processRawText(textContent, metadata) {
  if (!textContent || textContent.length === 0) return { success: false, ... };
  const data = {
    id: v4(),
    url: METADATA_KEYS.possible.url(metadata),         // 智能选 web:// 或 file://
    title: ..., docAuthor: ..., description: ...,
    chunkSource: ..., published: ...,
    wordCount, pageContent: textContent,
    token_count_estimate: tokenizeString(textContent),
  };
  const document = writeToServerDocuments({ data, filename: `raw-${slug}-${id}` });
  return { success: true, reason: null, documents: [document] };
}
```

**特点**：

- 不落任何源文件到 hotdir，直接构造 document 写 `server/storage/documents/custom-documents/<filename>.json`。
- `METADATA_KEYS.possible.url()` 智能判断：传入 `metadata.url` 看起来是 HTTP(S) 就用 `web://<url>.website`，否则退化为 `file://<title>.txt`。
- 默认无切分（切分由 server 在 embed 时做）。

---

## 7. extensions/ —— 高级数据源

### 7.1 `index.js` —— 路由聚合器

`extensions(app)` 函数在 `collector/index.js` 第 206 行被调用，往 Express app 上挂 8 条 `/ext/*` 路由。所有路由都先过 `verifyPayloadIntegrity`，需要加密敏感字段的还会加 `setDataSigner`。

| 路由 | 处理函数 | 说明 |
|---|---|---|
| `POST /ext/resync-source-document` | `RESYNC_METHODS[type]` | 见第 7.2 节 |
| `POST /ext/:repo_platform-repo` | `loadGithubRepo` / `loadGitlabRepo` | 整仓克隆 |
| `POST /ext/:repo_platform-repo/branches` | `RepoLoader.getRepoBranches()` | 列分支供前端下拉 |
| `POST /ext/youtube-transcript` | `loadYouTubeTranscript` | 单视频字幕 |
| `POST /ext/website-depth` | `websiteDepth(url, depth, maxLinks)` | 整站爬虫 |
| `POST /ext/confluence` | `loadConfluence` | Confluence 空间整空间抓 |
| `POST /ext/drupalwiki` | `loadAndStoreSpaces` | DrupalWiki 多 space 同步 |
| `POST /ext/obsidian/vault` | `loadObsidianVault` | Obsidian 整库导入 |
| `POST /ext/paperless-ngx` | `loadPaperlessNgx` | Paperless-ngx 文档管理系统 |

### 7.2 `extensions/resync/index.js` —— 增量重新同步

老文档过时了想刷新内容？走这条线。它根据 chunkSource 协议头（`link://` / `youtube://` / `confluence://` / `github://` / `drupalwiki://` / `paperless-ngx://`）分发到不同 fetch 函数，重新拉一次 pageContent 返回给 server 覆盖。

```javascript
module.exports = {
  link:          resyncLink,
  youtube:       resyncYouTube,
  confluence:    resyncConfluence,
  github:        resyncGithub,
  drupalwiki:    resyncDrupalWiki,
  "paperless-ngx": resyncPaperlessNgx,
};
```

**关键技巧**：对 confluence/github/drupalwiki/paperless-ngx 这种需要凭据复访的源，凭据是在第一次入库时**加密**写进 `chunkSource` 的 `payload` query param。resync 时通过 `response.locals.encryptionWorker.expandPayload(chunkSource)` 解出来，恢复原始 URL + token，再调对应 loader 的 `fetchXxx` 函数。

### 7.3 各数据源详解

#### 7.3.1 `utils/extensions/RepoLoader/` —— GitHub / GitLab 仓库

```
RepoLoader/
├── index.js              ← resolveRepoLoader/resolveRepoLoaderFunction 工厂
├── GithubRepo/
│   ├── index.js          ← loadGithubRepo / fetchGithubFile
│   └── RepoLoader/index.js  ← GitHubRepoLoader 类
└── GitlabRepo/
    ├── index.js          ← loadGitlabRepo / fetchGitlabFile
    └── RepoLoader/index.js  ← 类似 GitHub 版，多了 issues + wiki 支持
```

**GitHubRepoLoader**（`GithubRepo/RepoLoader/index.js`）：

| 字段 | 来源 |
|---|---|
| **数据源** | GitHub 仓库 |
| **认证** | 可选 PAT（Personal Access Token），不传则只抓默认分支顶层文件（rate limit 限制） |
| **抓取策略** | 用 `@langchain/community` 的 `GithubRepoLoader`，`recursive: !!this.accessToken` —— 有 token 才递归整个目录树。`maxConcurrency: 5` 控速 |
| **元数据** | author、project、branch（默认自动选 `main` 或 `master`） |
| **输出** | 每个源文件一个 document，`chunkSource = github://<repo>?payload=<encrypted{owner,project,branch,path,pat}>` |
| **分支列表** | `getRepoBranches()` 用 `https://api.github.com/repos/.../branches?per_page=100&page=N` 分页拉，sort 时把 main/master 置顶 |

**GitlabRepoLoader**（`GitlabRepo/RepoLoader/index.js`）：

- 比 GitHub 多了 **issues**（含 discussions 转 markdown）和 **wiki** 抓取能力。
- 支持自托管 GitLab（不限于 gitlab.com）。

#### 7.3.2 `utils/extensions/Confluence/`

**`index.js`** + **`ConfluenceLoader/index.js`**：

- **数据源**：Confluence Cloud 或自托管 Server / Data Center。
- **认证**：两选一
  - PAT（Personal Access Token）—— `Authorization: Bearer <pat>`
  - username + accessToken —— `Authorization: Basic base64(username:token)`
- **抓取策略**：`fetchAllPagesInSpace(start, limit=25)` 递归翻页（用 `start += data.size`），把整个 space 的所有 page 拉光。
- **特殊处理**：自定义 fork 的 ConfluencePagesLoader（不用 langchain 原生的），原因是 langchain 版本**漏掉了代码块**——这里用正则 `<ac:structured-macro ac:name="code">` 显式提取代码 + 用 `htmlToText` 转纯文本。
- **bypassSSL**：自托管 Confluence 自签证书场景，能临时 `NODE_TLS_REJECT_UNAUTHORIZED=0`（用完恢复 `1`）。
- **输出 chunkSource**：`confluence://<pageUrl>?payload=<encrypted{baseUrl,spaceKey,token,username,cloud,bypassSSL}>`

#### 7.3.3 `utils/extensions/DrupalWiki/`

**作者**：Eugen Mayer (KontextWork) 贡献。

- **数据源**：Drupal Wiki（基于 Drupal 的企业知识库）。
- **认证**：`accessToken` → `Authorization: Bearer <token>`
- **抓取策略**：
  1. `loadAndStoreSpaces({ baseUrl, spaceIds, accessToken })` —— 接收逗号分隔的 spaceIds（如 `"21,56,67"`）。
  2. 每个 space 调 `/api/rest/scope/api/page?size=100&space=<id>&page=N` 分页取 pageId 列表。
  3. 每个 pageId 调 `/api/rest/scope/api/page/<id>` 取详情。
  4. **附件处理**：再调 `/api/rest/scope/api/attachment?pageId=<id>&size=2000`，下载附件到 hotdir 并 `processSingleFile()` 递归走标准解析流程（PDF/DOCX 等）。
- **去重**：`id = ${hostname}.${spaceId}.${pageId}.${created}` —— 重复导入不会重复入库。
- **输出 chunkSource**：`drupalwiki://<baseUrl>/node/<pageId>?payload=<encrypted{baseUrl,pageId,accessToken}>`

#### 7.3.4 `utils/extensions/ObsidianVault/`

- **数据源**：用户本地 Obsidian Vault（前端用 File System Access API 整个文件夹读出来，把 `[{path, name, content}, ...]` POST 过来）。
- **认证**：无（文件已经在 POST body 里）。
- **抓取策略**：直接遍历 `files` 数组，跳过空内容。
- **vault 名识别**：`parseObsidianVaultPath()` 检查所有文件 path 的第一段是否都相同——是则用它命名子文件夹 `obsidian-vault-<name>-<uuid>`。
- **输出**：每个 .md 一个 document，`chunkSource: obsidian://<file.path>`，**没有 resync**（本地文件 server 端取不到）。

#### 7.3.5 `utils/extensions/PaperlessNgx/`

- **数据源**：Paperless-ngx（开源个人文档管理系统）。
- **认证**：`Authorization: Token <apiToken>`
- **抓取策略**：
  1. `/api/documents/` 分页拉文档元数据（用 `data.next` 翻页）。
  2. 每个文档调 `/api/documents/<id>/download/` 下载原文。
  3. 根据 Content-Type 路由：`text/plain` 直读、`application/pdf` 用 `pdf-parse` 解析、其它兜底当文本。
- **输出 chunkSource**：`paperless-ngx://<docId>?payload=<encrypted{baseUrl,token}>`

#### 7.3.6 `utils/extensions/WebsiteDepth/`

**整站爬虫**（深度抓取）：

- **数据源**：任意 URL + 抓取深度 + 最大链接数。
- **认证**：无。
- **抓取策略**：
  1. `discoverLinks(startUrl, maxDepth=1, maxLinks=20)` —— BFS 翻页，只保留 same-origin 且属于 startUrl 路径前缀下的链接（防止跑到三方域）。
  2. `bulkScrapePages(links, outFolder)` —— 顺序抓（不并发），每个用 Puppeteer + `document.body.innerText` 取纯文本。
- **限速**：靠 `maxLinks` 上限，没有显式 sleep。
- **输出**：每个 URL 一个 document，全部放进 `<hostname-uuid>/` 子文件夹。

#### 7.3.7 `utils/extensions/YoutubeTranscript/`

**`index.js`** + **`YoutubeLoader/index.js`** + **`YoutubeLoader/youtube-transcript.js`**：

- **数据源**：YouTube 视频字幕。
- **认证**：无（公开视频）。
- **抓取策略**：
  1. `validYoutubeVideoUrl(url, true)` 提取 11 位 videoId。
  2. `youtube-transcript-plus` 拉字幕分段。
  3. `youtubei.js` 的 `Innertube.create()` 拉视频元数据（title / description / author / view_count）。
- **特殊处理**：parseOnly 模式下用 `buildTranscriptContentWithMetadata()` 把元数据以 `<title>...</title>` 形式塞到正文前面，让 LLM 能回答"这个视频多少观看量"之类的问题。
- **输出 chunkSource**：`youtube://<url>`；所有同作者视频归类到 `<author> YouTube transcripts/` 子文件夹下。

---

## 8. convertAudioToWav/

### 8.1 为什么要先转 WAV？

Whisper（无论 OpenAI API 还是本地 ONNX 版）期望输入是 **16kHz 单声道 32bit float PCM 的 WAV**。但用户上传的可能是 mp3 / m4a / ogg / webm…，必须先统一格式。

### 8.2 `index.js`

```javascript
async function convertAudioToWav(filename) {
  const inputPath = normalizePath(path.resolve(WATCH_DIRECTORY, filename));
  if (!isWithin(WATCH_DIRECTORY, inputPath)) return { ... };  // path traversal 防御
  const wavFilename = `${path.parse(filename).name}.wav`;
  const outputPath = path.resolve(WATCH_DIRECTORY, wavFilename);
  try {
    const ffmpeg = new FFMPEGWrapper();
    await ffmpeg.convertAudioToWav(inputPath, outputPath);
    return { success: true, reason: null, wavFilename };
  } finally {
    trashFile(inputPath);   // 删源文件，留 WAV 等 caller 用完再删
  }
}
```

**技术选型**：用系统 `ffmpeg` 二进制（不是 Node 库），因为
- 性能远好于 wasm 版。
- `fluent-ffmpeg` 已废弃，所以项目自己用 `child_process.spawnSync` 封装了一个 `FFMPEGWrapper`（见 `utils/WhisperProviders/ffmpeg/index.js`）。

**ffmpeg 命令**：

```bash
ffmpeg -i <input> -ar 16000 -ac 1 -acodec pcm_f32le -y <output>
```

---

## 9. utils/ 详解

### 9.1 `EncryptionWorker/`

`crypto.createCipheriv("aes-256-cbc", key, iv)` 的对称加解密封装。

**与 server 的关系**：跟 `server/utils/EncryptionManager` 用**同一把 AES key**——server 通过 `X-Payload-Signer` 头把 base64 key 发给 collector，经 `setDataSigner` 中间件解出来传给 EncryptionWorker 构造函数。

**特殊方法 `expandPayload(chunkSource)`**：解析 `xxx://...?payload=<encrypted>` 形态的 chunkSource，把 payload 解密后再把里面的 key=value 展开成普通 URL query params。这是 resync 功能的基石。

### 9.2 `OCRLoader/`

| 文件 | 作用 |
|---|---|
| `index.js`（约 350 行） | `OCRLoader` 类（PDF/Image 通用入口）+ `PDFSharp` 类（把 PDF 页面提取为 PNG buffer） |
| `validLangs.js` | Tesseract 支持的 130+ 种语言代码表（注释里附了爬取脚本） |

**OCR 引擎**：`tesseract.js` 6.x（纯 JS 实现的 Tesseract），LSTM 模式。

**PDF OCR 流程**：

1. `pdf-parse` v2.0.550 的 pdf.js 解析 PDF 拿到 page proxy。
2. 用 `sharp` 把每页的图像 op（paintJpegXObject / paintImageXObject / paintInlineImageXObject）提取为 70 DPI 的 PNG buffer。
3. 启动 worker 池（`os.cpus().length` 或上限 4 个），队列式分发 page 给 worker，每批 10 页（`BATCH_SIZE=10`）。
4. **超时保护**：单次 OCR 任务最多 300 秒（`MAX_EXECUTION_TIME`），用 `Promise.race` 实现。
5. 模型缓存到 `${STORAGE_DIR}/models/tesseract/`（首次会下载语种数据文件）。

**语种配置**：默认 `eng`，可通过 `options.ocr.langList` 传 `"chi_sim,eng,jpn"` 多语言混合。

### 9.3 `WhisperProviders/`

| 文件 | 作用 |
|---|---|
| `OpenAiWhisper.js` | 调用 `openai.audio.transcriptions.create({ model: "whisper-1", file })` 远程转写 |
| `localWhisper.js` | 本地用 `@xenova/transformers` 跑 ONNX 版 Whisper |
| `ffmpeg/index.js` | `FFMPEGWrapper` 单例类，定位 ffmpeg 二进制 + 执行音频转码 |

**LocalWhisper 关键点**：

- 默认模型 `Xenova/whisper-small`（250MB），首次自动从 Hugging Face CDN 下载到 `${STORAGE_DIR}/models/Xenova/whisper-small/`。
- 也支持 `Xenova/whisper-large`（1.56GB），用户通过 `options.WhisperModelPref` 选。
- 音频先用 ffmpeg 转 WAV（16kHz / mono / 32f），再用 `wavefile` 库二次校准（不同 ffmpeg 版本输出有差异）。
- **音频校验**：sampleRate ≥ 4kHz、duration ≤ 4 小时、采样数 ≤ 230,400,000（防 OOM）。
- chunk_length=30s、stride=5s（重叠以保上下文连续）。

**FFMPEGWrapper 关键点**：

- `ffmpegPath()` 用 `where`（Windows）或 `which`（其它平台）查找 ffmpeg，先 `patchShellEnvironmentPath()` 修 `$PATH`（详见第 9.10 节）。
- 单例缓存路径，避免每次 spawn 都查找。
- 用 `spawnSync` 同步执行（音频通常不大，几秒内完成）。

### 9.4 `comKey/`

只有一个文件：`CommunicationKey` 类。

```javascript
const keyPath = process.env.NODE_ENV === "development"
  ? path.resolve(__dirname, `../../../server/storage/comkey`)    // dev: monorepo 同根
  : path.resolve(process.env.STORAGE_DIR ?? ..., `comkey`);       // prod: STORAGE_DIR
```

只读 `${keyPath}/ipc-pub.pem`（公钥），用 `crypto.verify("RSA-SHA256", ...)` 校验签名。**私钥永远只在 server 端**。

### 9.5 `downloadURIToFile/`

```javascript
async function downloadURIToFile(url, maxTimeout = 10_000) { ... }
```

把任意 URL 流式下载到 hotdir：

- 10 秒超时（`AbortController`）。
- **智能扩展名补全**：URL 路径没扩展名时（如 `https://arxiv.org/pdf/2307.10265`），用 HEAD 响应的 Content-Type 反查 `ACCEPTED_MIMES` 补一个（比如补 `.pdf`），否则后续 `processSingleFile` 会因为不认识扩展名而拒收。
- 用 `stream/promises` 的 `pipeline()` 流式写入，避免大文件 OOM。

### 9.6 `extensions/`（不是顶层 `extensions/`）

与顶层 `collector/extensions/` 的区别：

| 目录 | 职责 |
|---|---|
| `collector/extensions/` | **HTTP 路由层**：在 Express app 上挂 `/ext/*` 路由 + resync 分发表 |
| `collector/utils/extensions/` | **业务实现层**：各数据源的具体 loader 类（GitHub、Confluence、YouTube 等） |

简言之：顶层 `extensions/` 是入口，`utils/extensions/` 是骨肉。

### 9.7 `files/`

| 文件 | 作用 |
|---|---|
| `index.js` | 文件操作工具集 |
| `mime.js` | `MimeDetector` 类，包装 `mime` 库 + 自定义覆盖（把 `.ts` `.py` 等"代码文件"强制视为 text/plain） |

**`index.js` 关键函数**：

| 函数 | 说明 |
|---|---|
| `documentsFolder` | 解析后的文档落盘根目录（dev: `../../../server/storage/documents`，prod: `$STORAGE_DIR/documents`） |
| `directUploadsFolder` | 临时（parseOnly）文件落盘目录 |
| `isTextType(filepath)` | 综合 MIME + 首 1KB 字节 null/控制字符比例判断是否文本 |
| `isKnownTextMime(filepath)` / `parseableAsText(filepath)` | 上面的两步实现 |
| `trashFile(filepath)` | 删文件（忽略不存在或是目录） |
| `createdDate(filepath)` | 文件创建时间字符串（用 `birthtime`） |
| `writeToServerDocuments({ data, filename, destinationOverride, options })` | ⭐ **整个 collector 的"出口函数"**：把 data 写成 JSON 到 documents 或 direct-uploads 目录，返回带 `location` 字段的 document |
| `wipeCollectorStorage()` | 启动时洗 hotdir 和 storage/tmp |
| `isWithin(outer, inner)` | path traversal 防御（不跟 symlink） |
| `normalizePath(filepath)` | 删 `../`、防 `.` / `/` 等危险 path |
| `sanitizeFileName(filename)` | 删 Windows 非法字符 + Unicode 引号（防 charset 转换后变成 `"` 把文件名打废） |

### 9.8 `http/`

`reqBody(request)` —— 解决一个细节：body-parser 既配了 `text` 又配了 `json`，所以 `request.body` 可能是 string 也可能是 object，需要兜底 `typeof === "string" ? JSON.parse : ...`。

`validBaseUrl(baseUrl)` —— 简单 `new URL()` 试一下；`getCollectorPort()` —— 从 env 读 + 校验范围。

### 9.9 `logger/`

```javascript
class Logger {
  constructor() {
    if (Logger._instance) return Logger._instance;
    this.logger = process.env.NODE_ENV === "production"
      ? this.getWinstonLogger()
      : console;       // dev 直接 console，方便看 ANSI 颜色
  }
}
```

生产模式用 winston，**直接 monkey-patch** `console.log` / `console.error` / `console.info` 三个方法，所以代码里到处 `console.log` 实际上都进了 winston pipeline，输出统一前缀 `[collector] info: ...`。

### 9.10 `runtimeSettings/`

单例类，存储**每请求动态注入**的运行时配置：

| 配置项 | 默认 | 说明 |
|---|---|---|
| `allowAnyIp` | `false` | 是否允许 collector 访问 127.0.0.1/192.168.x.x/10.x.x.x 等内网 IP（SSRF 防护开关） |
| `seenAnyIpWarning` | `false` | 是否已打过"已开启内网访问"的警告（避免刷屏） |
| `browserLaunchArgs` | `[]` | Puppeteer 启动参数（如 `--proxy-server=...`） |

server 端在 `CollectorApi#attachOptions` 里把当前 system settings 拼进 `options.runtimeSettings`，`verifyPayloadIntegrity` 中间件每次都调 `parseOptionsFromRequest()` 刷新单例。

### 9.11 `shell.js`

只有一个函数：`patchShellEnvironmentPath()`。

**为什么需要它？** 在 macOS GUI 启动的 Electron / Docker Desktop 场景下，进程的 `$PATH` 只有系统默认的 `/usr/bin:/bin`，不会带 `/opt/homebrew/bin`、`/usr/local/bin`，导致 ffmpeg / python 等用户安装的工具找不到。

**实现**：

```javascript
if (process.platform === "win32") return process.env;   // Windows 不用
const { default: fixPath } = await import("fix-path");
const { default: stripAnsi } = await import("strip-ansi");
fixPath();   // 从 shell 启动一次 `printf "%s\\n" "$PATH"` 拿真正的 PATH
if (process.env.PATH) process.env.PATH = stripAnsi(process.env.PATH);  // 防 ANSI 转义
```

> 安全提示：`shell.js` 文件名看着像"任意 shell 执行"，但**实际只读取 PATH**，不执行任意命令。

### 9.12 `tokenizer/`

```javascript
class TikTokenTokenizer {
  constructor() { this.encoder = getEncoding("cl100k_base"); }
  tokenizeString(input) {
    if (this.#isTooLong(input)) return Math.ceil(input.length / 8);  // 太长就估算（防 CPU 爆）
    return this.encoder.encode(input).length;
  }
}
```

- 用 `js-tiktoken` 的 `cl100k_base` 编码（GPT-3.5/4 同款）。
- **保护机制**：超过 10MB 估算（`input.length / 8`），避免大文件 tokenize 占满 CPU。

### 9.13 `url/`

URL 校验工具（含一段对安全研究者的友情提醒，作者明确表示**这不是 SSRF 防护**，只是防用户手抖输错）：

| 函数 | 作用 |
|---|---|
| `validURL(url)` | 校验协议是 http/https + 不是内网 IP（除非 `allowAnyIp` 打开） |
| `validateURL(url)` | 自动补 `https://` 前缀、去末尾 `/` |
| `validYoutubeVideoUrl(link, returnVideoId)` | 正则识别 youtu.be / youtube.com / m.youtube.com / music.youtube.com / shorts / embed 等各种 YouTube URL，可选返回 11 位 videoId |
| `isInvalidIp({ hostname })` | 检查首段 octet 是否在 `[192, 172, 10, 127, 169]` —— 屏蔽常见内网/loopback |

### 9.14 `constants.js`

- `WATCH_DIRECTORY = path.resolve(__dirname, "../hotdir")` —— 全局 hotdir 路径。
- `ACCEPTED_MIMES` —— MIME → 扩展名映射表（在 `/accepts` 路由暴露给前端做文件选择器过滤）。
- `SUPPORTED_FILETYPE_CONVERTERS` —— 扩展名 → converter 文件路径映射表（dispatcher 的核心查找表）。

---

## 10. hotdir/ & storage/

### 10.1 `hotdir/`

```
hotdir/
└── __HOTDIR__.md    ← 唯一的"占位/说明"文件，被 RESERVED_FILES 保护，启动清理时跳过
```

- **不是 chokidar 监听机制**。文件名"hotdir"是历史遗留。
- 实际作用：**server 与 collector 之间的临时文件交换区**。server 上传文件到这里，collector 读取并删除。
- `.gitignore` 排除 `hotdir/*`（只保留 `__HOTDIR__.md`）。

### 10.2 `storage/`

```
storage/
├── .gitignore       ← 排除 tmp/* 但保留 tmp/.placeholder
└── tmp/
    └── .placeholder
```

`storage/tmp/` 是 LocalWhisper 在转换音频时的临时目录（先把 mp3 用 ffmpeg 转 WAV 写到这里，读完立即删）。collector 启动时 `wipeCollectorStorage()` 也会洗一遍。

> 真正的"持久化文档"不在这里，而是在 `server/storage/documents/` —— collector 写入是跨目录的（dev 模式硬编码相对路径 `../../../server/storage/documents`，prod 用 `$STORAGE_DIR/documents`）。

---

## 11. 端到端：上传一份 PDF 的完整链路

```
[1] 用户在前端 workspace 页面拖入 report.pdf
        ↓
        frontend/src/components/Modals/MangeWorkspace/Documents/UploadFile/index.jsx
        ↓ 走 POST /api/document/upload (multipart/form-data)
        ↓
[2] server/endpoints/api/document/index.js
        ├─ Multer 把文件写到 server/storage/hotdir/report.pdf
        ├─ 调 CollectorApi.processDocument({ filename: "report.pdf", options, metadata })
        ↓
[3] server/utils/collectorApi/index.js
        ├─ #attachOptions(options) 把 system settings 注入 options.runtimeSettings
        ├─ Sign body: signature = comKey.sign(JSON.stringify(body))
        ├─ fetch("http://localhost:8888/process", {
        │     method: "POST",
        │     headers: { "Content-Type": "application/json", "X-Integrity": signature },
        │     body: JSON.stringify({ filename, options, metadata })
        │   })
        ↓
[4] collector/index.js → POST /process
        ├─ middleware: verifyPayloadIntegrity
        │     ├─ comKey.verify(X-Integrity, body)  ✓
        │     └─ runtimeSettings.parseOptionsFromRequest(req)
        ├─ handler: processSingleFile("report.pdf", options, metadata)
        ↓
[5] collector/processSingleFile/index.js
        ├─ fullFilePath = path.resolve(WATCH_DIRECTORY, "report.pdf")
        ├─ isWithin() ✓
        ├─ fileExtension = ".pdf"
        ├─ FileTypeProcessor = require("./convert/asPDF/index.js")
        ↓
[6] collector/processSingleFile/convert/asPDF/index.js
        ├─ pdfLoader = new PDFLoader(fullFilePath, { splitPages: true })
        ├─ docs = await pdfLoader.load()
        │     └─ PDFLoader 用 pdf-parse/pdf.js 提取文本，按 Y 坐标插换行
        ├─ if (docs.length === 0) → OCRLoader.ocrPDF(fullFilePath) (扫描件兜底)
        ├─ content = docs.map(d => d.pageContent).join("")
        ├─ data = { id, url, title, docAuthor, ..., pageContent: content, token_count_estimate: tokenizeString(content) }
        ├─ document = writeToServerDocuments({ data, filename: `${slug}-${id}` })
        │     └─ 写到 server/storage/documents/custom-documents/report-<uuid>.json
        ├─ trashFile(fullFilePath)  ← 删 hotdir 源文件
        └─ return { success: true, documents: [document] }
        ↓
[7] collector 返回 HTTP 200 给 server
        { filename: "report.pdf", success: true, documents: [{ ...metadata, pageContent, location: "custom-documents/report-<uuid>.json" }] }
        ↓
[8] server/endpoints 把 location 登记到 documents 表（SQLite）
        ↓
[9] 用户在 UI 把 document "Move to Workspace"
        ↓
        server: 读 storage/documents/<location>.json
              → splitter.splitText(pageContent) 切 chunk
              → embedder.embed(chunks) 调嵌入模型
              → vectorDb.insert({ embeddings, metadata })
        ↓
[10] 现在 RAG 对话可以召回这份 PDF 的内容了
```

---

## 12. 新人快速导航表

| 我想做什么 | 应该看 |
|---|---|
| 加支持一种新文件格式（比如 `.org` 已支持，但想自定义解析） | `collector/processSingleFile/convert/asXxx.js` + 在 `utils/constants.js` 的 `SUPPORTED_FILETYPE_CONVERTERS` + `ACCEPTED_MIMES` 注册 |
| 加一个新数据源（如 Notion） | 1. `collector/utils/extensions/Notion/` 新建 loader；2. `collector/extensions/index.js` 挂 `/ext/notion` 路由；3. 如需 resync → `collector/extensions/resync/index.js` 加 `notion` 方法 |
| URL 抓回来的网页内容噪音太多 | `collector/processLink/helpers/htmlToMarkdown.js`（调 junkSelectors / IGNORED_IMG_BASEPATHS / 自定义 turndown 规则） |
| Puppeteer 抓不到 SPA 内容 | `collector/processLink/convert/generic.js` 的 `getPageContent()`，看 `gotoOptions.waitUntil` 和 `evaluate` 逻辑 |
| 改默认 Whisper 模型 / 接其它 ASR | `collector/utils/WhisperProviders/` 新增 provider 类，注册到 `convert/asAudio.js` 的 `WHISPER_PROVIDERS` 映射 |
| 改 OCR 引擎或语种 | `collector/utils/OCRLoader/index.js` —— 改 `tesseract.js` 调用，或换 `vision` 类 API |
| 改 collector 监听端口 | env: `COLLECTOR_PORT=8889`（server 那边 `collectorApi` 也要同步） |
| 抓内网网址被拒 | `collector/utils/url/index.js` —— 设 `COLLECTOR_ALLOW_ANY_IP=true`（或 server 系统设置开关） |
| 加 Puppeteer 启动参数（proxy/代理） | server 端 system settings 写入 `browserLaunchArgs`，会通过 `runtimeSettings` 自动同步给 collector |
| Token 数估算不准 | `collector/utils/tokenizer/index.js` —— 改 encoding 或调整 `MAX_KB_ESTIMATE` / `DIVISOR` 阈值 |
| 文件名包含中文符号被破坏 | `collector/utils/files/index.js` 的 `sanitizeFileName()` —— 加/减禁用字符 |
| collector 启动失败 / 端口冲突 | `index.js` listen 回调和 error 处理，确认 `getCollectorPort()` 取到的端口对 |
| 看 collector 收到了什么请求 | 设 `NODE_ENV=development` + `ENABLE_HTTP_LOGGER=true`，看 `middleware/httpLogger.js` 彩色日志 |
| 跑单元测试 | `collector/__tests__/utils/` —— 已有 `url/index.test.js`、`downloadURIToFile/index.test.js`、`WhisperProviders/ffmpeg/index.test.js`、`extensions/Confluence/ConfluenceLoader.test.js` 4 套 |

---

## 附：collector 目录速览（一图流）

```
collector/
├── index.js                         ← Express 入口（7 个 POST + extensions + accepts）
├── package.json / nodemon.json
├── middleware/
│   ├── verifyIntegrity.js           ← X-Integrity 签名校验
│   ├── setDataSigner.js             ← X-Payload-Signer 解 AES key
│   └── httpLogger.js                ← dev 彩色 HTTP 日志
├── processSingleFile/
│   ├── index.js                     ← 扩展名 dispatch
│   └── convert/
│       ├── asTxt.js (.txt/.md/.csv/.json/.html/.org/.adoc/.rst)
│       ├── asPDF/index.js + PDFLoader/  (.pdf, OCR 兜底)
│       ├── asDocx.js (.docx)
│       ├── asOfficeMime.js (.pptx/.odt/.odp)
│       ├── asXlsx.js (.xlsx → 每 sheet 一 doc)
│       ├── asMbox.js (.mbox → 每封邮件一 doc)
│       ├── asEPub.js (.epub)
│       ├── asAudio.js (mp3/wav/m4a/... → Whisper)
│       └── asImage.js (png/jpg/webp → Tesseract OCR)
├── processLink/
│   ├── index.js                     ← processLink + getLinkText
│   ├── convert/generic.js           ← Puppeteer 抓页 + fallback fetch
│   └── helpers/
│       ├── index.js                 ← Content-Type 探测 + 文件下载分支
│       └── htmlToMarkdown.js        ← HTML 清洗 + Turndown
├── processRawText/index.js          ← 用户贴文本直入库
├── convertAudioToWav/index.js       ← ffmpeg 转 16k mono 32f WAV
├── extensions/
│   ├── index.js                     ← /ext/* 路由聚合（8 条路由）
│   └── resync/index.js              ← 增量重同步分发（link/youtube/confluence/github/drupalwiki/paperless-ngx）
├── utils/
│   ├── constants.js                 ← WATCH_DIRECTORY + ACCEPTED_MIMES + SUPPORTED_FILETYPE_CONVERTERS
│   ├── EncryptionWorker/index.js    ← AES-256-CBC + expandPayload
│   ├── OCRLoader/index.js + validLangs.js  ← tesseract.js 多 worker
│   ├── WhisperProviders/
│   │   ├── OpenAiWhisper.js         ← OpenAI API
│   │   ├── localWhisper.js          ← Xenova/whisper-small 本地 ONNX
│   │   └── ffmpeg/index.js          ← FFMPEGWrapper 单例
│   ├── comKey/index.js              ← RSA 公钥验签 + 解密
│   ├── downloadURIToFile/index.js   ← URL → hotdir，智能补扩展名
│   ├── extensions/                  ← 各数据源 loader 业务实现
│   │   ├── Confluence/  (+ ConfluenceLoader/)
│   │   ├── DrupalWiki/  (+ DrupalWiki/)
│   │   ├── ObsidianVault/
│   │   ├── PaperlessNgx/ (+ PaperlessNgxLoader/)
│   │   ├── RepoLoader/  (index + GithubRepo/ + GitlabRepo/)
│   │   ├── WebsiteDepth/
│   │   └── YoutubeTranscript/ (+ YoutubeLoader/)
│   ├── files/index.js + mime.js     ← writeToServerDocuments 等核心 IO 工具
│   ├── http/index.js                ← reqBody / getCollectorPort
│   ├── logger/index.js              ← winston (prod) / console (dev) 单例
│   ├── runtimeSettings/index.js     ← 每请求注入的动态配置单例
│   ├── shell.js                     ← patchShellEnvironmentPath（macOS PATH 修复）
│   ├── tokenizer/index.js           ← cl100k_base + 长度保护
│   └── url/index.js                 ← validURL / validYoutubeVideoUrl
├── hotdir/__HOTDIR__.md             ← 临时文件交换区（启动自动清空）
├── storage/tmp/.placeholder         ← Whisper 转码临时区
└── __tests__/utils/                 ← 4 套 Jest 单测
    ├── url/index.test.js
    ├── downloadURIToFile/index.test.js
    ├── WhisperProviders/ffmpeg/index.test.js
    └── extensions/Confluence/ConfluenceLoader.test.js
```
