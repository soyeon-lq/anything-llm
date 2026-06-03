# 99. AnythingLLM 实战使用与踩坑 FAQ

> 本文沉淀自一次完整的"安装 → 使用 → 排错"会话，覆盖前 9 份代码地图**没讲到的"怎么用 / 怎么排错"实战内容**。
> 与代码地图（00-09）配套阅读。
> 文档目标：**让新人在踩坑前就能查到答案**。
>
> **目录约定**：每节由"现象 → 根因 → 解决"三段式组成，便于按问题反查。

---

## 目录

- [第 1 节. 启动与访问](#第-1-节-启动与访问)
- [第 2 节. 用户与角色（单用户 vs 多用户）](#第-2-节-用户与角色单用户-vs-多用户)
- [第 3 节. 角色权限切换与验证](#第-3-节-角色权限切换与验证)
- [第 4 节. 改造为"BS 架构 + 客户端只能聊天/上传"](#第-4-节-改造为bs-架构--客户端只能聊天上传)
- [第 5 节. 知识库（RAG）完整使用流程](#第-5-节-知识库rag完整使用流程)
- [第 6 节. 上传文档不生效的诊断手册](#第-6-节-上传文档不生效的诊断手册)
- [第 7 节. LLM 配置重启消失的真相与解法](#第-7-节-llm-配置重启消失的真相与解法)
- [第 8 节. 给 LLM 加 Tool / Skill / MCP](#第-8-节-给-llm-加-tool--skill--mcp)
- [第 9 节. 多用户对话历史隔离设计](#第-9-节-多用户对话历史隔离设计)
- [第 10 节. 国际化（中英混杂）](#第-10-节-国际化中英混杂)
- [第 11 节. 常用诊断命令速查](#第-11-节-常用诊断命令速查)
- [第 12 节. 关键文件路径速查](#第-12-节-关键文件路径速查)

---

## 第 1 节. 启动与访问

### 1.0 手机/局域网访问"loading 转圈"问题（高频）

**现象**：手机或局域网其他设备访问 `http://电脑IP:3000`，**网页标题、framework 能加载**，但内容一直 loading。
**控制台报错**：`GET http://localhost:3001/api/... net::ERR_CONNECTION_REFUSED` + `Cannot destructure property 'MultiUserMode' of '(intermediate value)' as it is null`

**根因**：`frontend/.env` 里 `VITE_API_BASE='http://localhost:3001/api'`，手机的 `localhost` 是手机自己，找不到 3001。

**修复**（两个文件改动）：

#### 改 `frontend/.env`：
```env
VITE_API_BASE='/api'    # 改成相对路径
```

#### 改 `frontend/vite.config.js` 的 `server` 块：
```js
server: {
  port: 3000,
  host: "0.0.0.0",      // 允许局域网访问
  proxy: {
    "/api": {
      target: "http://localhost:3001",
      changeOrigin: true,
      ws: true            // WebSocket 也代理（agent 模式需要）
    }
  }
}
```

**重启前端**（Ctrl+C 然后 `yarn dev:frontend`，.env 改动 Vite 不会热重载）后，手机就能正常访问。

**原理**：相对路径 + Vite proxy 让 API 永远走"前端访问域名"，不再依赖 `localhost`。

### 1.1 三个进程必须同时跑

| 进程 | 命令（仓库根） | 端口 | 必需性 |
|---|---|---|---|
| **frontend** | `yarn dev:frontend` | **3000** | ✅ 必需 |
| **server** | `yarn dev:server` | 3001 | ✅ 必需（缺它前端所有 API 调用失败）|
| **collector** | `yarn dev:collector` | 8888 | ⚠️ 上传文档时必需 |

一条命令并发跑三个：`yarn dev:all`。

### 1.2 前端访问地址

```
http://localhost:3000
```

配置在 `frontend/vite.config.js:20-23`：
```js
server: {
  port: 3000,
  host: "localhost"   // 只监听本机，局域网其他设备访问不到
}
```

**如果想让局域网其他机器访问**：把 `host` 改成 `"0.0.0.0"`，重启后用电脑的局域网 IP（如 `http://192.168.x.x:3000`）访问。

### 1.3 启动后首次会发生什么

| 数据库状态 | UI 跳转 |
|---|---|
| 用户表为空 | 自动跳 `/onboarding/home` 引导流程 |
| 已有用户 + multi-user 模式 | 跳 `/login` |
| 已有用户 + 单用户模式 | 跳 `/`（如设了 instance password 会跳 `/login`） |

### 1.4 排查清单

| 症状 | 原因 | 解决 |
|---|---|---|
| 浏览器打开白屏 | Vite 还在编译 | 等终端出现 `ready in xxx ms` |
| 页面能开但所有请求 401/失败 | server (3001) 没起 | `yarn dev:server` |
| 上传文档失败 | collector (8888) 没起 | `yarn dev:collector` |
| 端口 3000 被占 | 其他 Vite 项目在跑 | 改 `vite.config.js:21` 端口，或关闭占用进程 |

---

## 第 2 节. 用户与角色（单用户 vs 多用户）

### 2.1 两种模式对比

| 模式 | `users` 表 | 角色概念 | 登录 | 适用 |
|---|---|---|---|---|
| **single user** | 空（密码存 `system_settings.auth_token`）| ❌ 无 | 可选 | 个人桌面 |
| **multi user** | 真实用户表，含 `role` 字段 | ✅ admin / manager / default | 强制 | 团队 / 产品化 |

### 2.2 当前模式快速检查

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
const { PrismaClient } = require('@prisma/client');
const p = new PrismaClient();
(async () => {
  const m = await p.system_settings.findFirst({ where: { label: 'multi_user_mode' } });
  console.log('multi_user_mode =', m?.value || '(未设置)');
  const u = await p.users.count();
  console.log('users 表条数 =', u);
})().finally(() => p.\$disconnect());
"
```

**输出解读**：
- `multi_user_mode = false` + `users 表条数 = 0` → 单用户模式
- `multi_user_mode = true` + `users 表条数 > 0` → 多用户模式

### 2.3 从单用户切到多用户（两种方法）

#### 方法 A：UI 操作（推荐）

```
浏览器登录 → 左下角 Settings → Security
→ "Multi-User Mode" 开关 → 打开
→ 填第一个 admin 账号的 用户名 + 密码
→ 提交 → 自动登出 → 用新 admin 重新登录
```

#### 方法 B：直接改数据库（应急）

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
const { PrismaClient } = require('@prisma/client');
const bcrypt = require('bcrypt');
const p = new PrismaClient();
(async () => {
  await p.system_settings.upsert({
    where: { label: 'multi_user_mode' },
    update: { value: 'true' },
    create: { label: 'multi_user_mode', value: 'true' }
  });
  const hash = bcrypt.hashSync('Admin@2026', 10);
  const admin = await p.users.create({
    data: { username: 'admin', password: hash, role: 'admin' }
  });
  console.log('Admin created:', admin.id);
})().finally(() => p.\$disconnect());
"
```

### 2.4 三种角色能力速查

| 能做的事 | admin | manager | default |
|---|---|---|---|
| Settings → Admin 组（用户/工作区管理） | ✅ | ✅ | ❌ |
| 改系统级 LLM / Embedder / VectorDB | ✅ | ❌ | ❌ |
| 配置 MCP / Agent Skills 全局开关 | ✅ | ❌ | ❌ |
| 管理用户（加/删/改角色） | ✅ | ✅（不能动 admin） | ❌ |
| 建/删/改 workspace | ✅ | ✅ | ❌（看 `users_can_create_workspaces`） |
| 在自己 workspace 里聊天/上传 | ✅ | ✅ | ✅ |
| 改 workspace 的 LLM / system prompt | ✅ | ✅ | ✅（可改造收紧） |
| 看到完整对话历史 | ✅（admin 后台特权）| 仅自己的 | 仅自己的 |

---

## 第 3 节. 角色权限切换与验证

### 3.1 多用户模式建测试账号

```
admin 账户登录 → Settings → Admin → Users
→ Add User → 填用户名/密码/角色 → 保存
```

**建议建 3 个测试账号**：

| 用户名 | 密码 | 角色 |
|---|---|---|
| `admin` | `Admin@2026` | admin |
| `manager01` | `Manager@2026` | manager |
| `user01` | `User@2026` | default |

> default 用户建好后**没有任何 workspace 权限**，需要 admin → Workspaces → Members 把他加进去，否则登录后没 workspace 可见。

### 3.2 切换角色测试的 4 种姿势

| 方案 | 适用 |
|---|---|
| **登出 + 登入** | 偶尔切换 |
| **隐身窗口 + 普通窗口并排** | 开发调试，3 个角色同时在线对比（**推荐**） |
| **Chrome 多 Profile** | 长期项目，每个 profile 独立 cookies/localStorage |
| **改某用户角色** | admin 编辑用户 role → 该用户硬刷新 |

> ⚠️ 改 role 后该用户当前 session 不会立刻失效，需 Ctrl+Shift+R 硬刷新 UI 才按新角色渲染。

### 3.3 验证当前角色（DevTools）

```js
// 浏览器 Console 跑
JSON.parse(atob(localStorage.getItem('anythingllm_authToken').split('.')[1]))
```

输出形如：
```json
{ "id": 1, "username": "admin", "role": "admin", "iat": 1700000000 }
```

### 3.4 三个不能踩的坑

1. **不要把唯一 admin 降级**——会没人能再升回去
2. **忘了密码**：用 §2.3 方法 B 的 SQL 重 hash 一个密码塞进 users 表
3. **切多用户后没建 admin** → 死循环跳 onboarding，按方法 A 严格走

---

## 第 4 节. 改造为"BS 架构 + 客户端只能聊天/上传"

### 4.1 结论先行

> **当前项目不需要架构改造**，只需要"权限收紧 + UI 裁剪"，工作量约 **3-5 个工作日**。

AnythingLLM 本身已经是 B/S 架构（浏览器 + Node 三进程）；当前角色体系已经支撑 admin / manager / default，70% 需求只要开 multi-user mode 就自动满足。

### 4.2 现状对照诉求

| 诉求 | 当前现状 |
|---|---|
| 聊天 | ✅ default 已开放 |
| 上传文件 | ✅ default 已开放 |
| 看不到 LLM/Embedder/VectorDB 配置页 | ✅ 已 admin-only |
| 看不到 Admin 用户管理 | ✅ 已 admin-only |
| 看不到 MCP/Agent Skills 全局开关 | ✅ 已 admin-only |
| **不能改 workspace 的 LLM/system prompt** | ❌ 当前 default 也能改 |
| **不能建/删 workspace** | ❌ 当前 default 也能建（`users_can_create_workspaces` 可配） |
| **不能改 workspace 文档** | ❌ 当前 default 也能改 |

### 4.3 改造分 4 个阶段

| 阶段 | 工作量 | 内容 |
|---|---|---|
| **Phase 0** | 30 分钟 | 启用 multi_user_mode + 建账号 + 关 systemSettings 开关，覆盖 70% 需求 |
| **Phase 1** | 1-2 天 | 前端按角色隐藏侧栏入口、`pages/WorkspaceSettings/` 整路由套 AdminRoute |
| **Phase 2** | 1 天 | 后端 workspace 配置类 endpoint 加 `flexUserRoleValid([ROLES.admin])` 硬校验 |
| **Phase 3（可选）** | 1-2 天 | 品牌化（custom_app_name、自定义 logo、关 community hub）|
| **Phase 4（可选）** | 视需求 | 文件白名单、上传体积限制、人均 token 配额、审计日志 |

### 4.4 Phase 0 立即可做（0 代码改动）

```
1. Settings → 通用设置 → 开启 multi_user_mode
2. Settings → 关 users_can_create_workspaces
3. Settings → 关 users_can_delete_workspaces
4. Settings → 改 custom_app_name 为你的产品名
5. Settings → 配 LLM / Embedder / VectorDB / MCP
6. Admin → 建 default 用户、建 workspace、把用户加进去
```

### 4.5 Phase 1 关键改造点

#### 前端 —— 按角色隐藏 UI

| 改动点 | 文件 | 操作 |
|---|---|---|
| 侧边栏 workspace 齿轮按钮 | `frontend/src/components/Sidebar/` | 用 `user?.role === "admin"` 包条件渲染 |
| 整个 WorkspaceSettings 页面 | `frontend/src/pages/WorkspaceSettings/index.jsx` | 套 AdminRoute（参考 App.jsx 现成实现） |
| "+ New Workspace" 按钮 | `frontend/src/components/Sidebar/` | 同上 |
| UserMenu 里的"用户设置"项 | `frontend/src/components/UserMenu/` | 按需保留 |

#### 后端 —— 加硬校验

`server/endpoints/workspaces.js` 里改这些路由：

```js
const { flexUserRoleValid, ROLES } = require("../utils/middleware/multiUserProtected");

app.post("/workspace/:slug/update",
  [validatedRequest, flexUserRoleValid([ROLES.admin])],   // ← 加这个
  async (request, response) => { ... }
);
```

需要批改的清单：

| Endpoint | 改为 |
|---|---|
| `POST /workspace/new` | admin-only |
| `POST /workspace/:slug/update` | admin-only |
| `DELETE /workspace/:slug` | admin-only |
| `DELETE /workspace/:slug/:docId` | admin-only |
| `POST /workspace/:slug/update-pin` | 看是否允许用户钉文档 |
| `POST /workspace/:slug/upload` | **保持 any**（你要的）|
| `POST /workspace/:slug/stream-chat` | **保持 any**（你要的）|

### 4.6 常见架构问答

**Q: 需要拆成 C 端 / Admin 端两个前端项目吗？**
不需要。当前 SPA 按角色路由保护，admin 入口对 default 用户**完全不可见**。

**Q: MCP/Skill admin 端配置后 default 用户能用到吗？**
能，**只在 agent 模式（@agent 前缀）**。一旦 admin 启用，**所有 workspace 都能用**（不分用户）。

**Q: 上传文件归属问题？**
当前文档归 workspace，不归个人。**最简方案**：每个 default 用户单独建一个 workspace，零代码改动。

---

## 第 5 节. 知识库（RAG）完整使用流程

### 5.1 五步标准流程

```
[1] 进入 workspace 的 ⚙ → Upload （打开 ManageWorkspace 模态框）
[2] 把文件拖到左栏"My Documents"（系统级文档池）
[3] 勾选 → 点中间的"→ Move to Workspace"（拷贝引用到右栏）
[4] 右栏底部点 [Save and Embed]   ← 关键！这一步才生成向量
[5] 等进度条完成 → 关闭模态框 → 开始问问题
```

### 5.2 必须看懂的两栏布局

```
┌──────────────────────────────┬──────────────────────────────┐
│  📚 My Documents（左栏）       │  🗂 <Workspace> 已加载（右栏） │
│  系统级"文档池"——所有 workspace │  当前 workspace 用到的文档     │
│  共享的源文件，未必都入库       │  ← 只有这里的才参与 RAG 检索   │
└──────────────────────────────┴──────────────────────────────┘
```

> **左栏 = "我家有这些书"** ；**右栏 = "我这次借出去要读的书"**。
> 只把文件丢进左栏 = 没入库 = LLM 看不到。

### 5.3 验证 RAG 真的命中（**最重要**）

LLM 回答下方应该出现：

```
📎 Citations  (3)
   ├─ doc.pdf  (chunk 5)
   ├─ doc.pdf  (chunk 12)
   └─ notes.md (chunk 2)
```

- **有 Citations** → RAG 命中
- **没 Citations** → 没命中任何 chunk，LLM 在凭空答（可能编造）

### 5.4 调参（workspace 级独立配置）

入口：`Sidebar → workspace ⚙ → Settings → Chat Settings / Vector Database`

| 参数 | 含义 | 默认 | 建议 |
|---|---|---|---|
| **Chat Mode** | `chat` = LLM 自由 + RAG；`query` = 纯文档，没命中拒答 | chat | 准确性高 → query |
| **Context Snippets** | 一次塞几个 chunk 进 prompt | 4 | 6-10 |
| **Similarity Threshold** | 阈值，低于丢弃 | No restriction | 误召率高 → 0.25 或 Medium |
| **LLM Temperature** | 越低越严谨 | 0.7 | RAG 场景 → 0.2-0.4 |
| **System Prompt** | 注入指令 | 通用 | 写"严格依据文档，未提及说不知道" |

**防幻觉三件套**：`query` + 低 temperature + 严苛 system prompt。

### 5.5 Chunk Size 调整

环境变量（`.env.development`）：

```env
TEXT_SPLIT_CHUNK_SIZE=1000        # 默认每 chunk 字符数
TEXT_SPLIT_CHUNK_OVERLAP=20       # 相邻 chunk 重叠字符
```

**改后**：老文档已 embedding 的不会自动重切，需要**删除文档 → 重新上传 → 重新 Save and Embed**。

### 5.6 Pin 文档（可选）

模态框右栏每个文档左边的📌图标：
- **未 pin**：只在相似度命中时被注入 prompt（默认）
- **已 pin**：**每次对话都把整篇全文注入 system prompt**

**适用 pin**：项目章程、API 规范、产品说明书
**不适合 pin**：大量历史邮件（会瞬间打爆上下文窗口）

---

## 第 6 节. 上传文档不生效的诊断手册

### 6.1 现象 → 5 步定位

```
❶ 看 storage/documents/custom-documents/ 有没有 .json 文件
   有  → collector 解析成功
   无  → collector 解析失败，看 ❷

❷ 看 collector 终端日志（跑 yarn dev:collector 那个窗口）
   有 [SUCCESS] → server 没接到，看 ❸
   有错误信息  → 按 §6.4 对照表

❸ 看数据库 workspace_documents 表
   = 0  → 解析成功但没 Save and Embed
   > 0  → 已入库，看 ❹

❹ 看 document_vectors 表条数
   = 0  → embedder 配置错或调不通
   > 0  → 已生成向量

❺ 在 workspace 问问题
   没 Citations → similarity threshold 太严
   有 Citations → 大功告成
```

### 6.2 已知坑①：`.doc` 格式根本不支持

`collector/utils/constants.js` 第 8-9 行和 58-59 行有官方 TODO：

```js
// TODO: Create asDoc.js that works for standard MS Word files.
// "application/msword": [".doc"],

// TODO: Create asDoc.js that works for standard MS Word files.
// ".doc": "./convert/asDoc.js",
```

**`.doc`（Word 97-2003 二进制格式）与 `.docx`（Word 2007+ XML 格式）是完全不同的格式**：
- `.docx` 解析用 `mammoth`（langchain DocxLoader），支持
- `.doc` 需要 `word-extractor` / `textract` 等专门库，**当前不支持**

**解决**：
1. **最简单**：用 WPS / Office 打开 → 另存为 `.docx` 再上传
2. **批量转换**（LibreOffice 命令行）：
   ```bash
   "C:/Program Files/LibreOffice/program/soffice.exe" --headless --convert-to docx *.doc
   ```
3. **加 .doc 支持**：实现 `collector/processSingleFile/convert/asDoc.js`（见 §6.5）

### 6.3 已知坑②：`collector/hotdir/` 不是手动复制目录！

`collector/hotdir/__HOTDIR__.md` 官方说明：
> "This is a pre-set file location that documents will be written to when uploaded by AnythingLLM. There is really no need to touch it."

**正确上传流程**：

```
浏览器拖文件
  ↓
POST /api/document/upload          (server)
  ↓
HTTP 转 collector POST /process    (server → collector)
  ↓
collector 把文件放 hotdir/         (临时)
  ↓
解析 (asDocx.js 等)               ← 失败的话文件会留 hotdir
  ↓
成功 → 写 storage/documents/custom-documents/<file>.json
  ↓
trashFile() 清掉 hotdir/<file>
  ↓
左栏 "My Documents" 显示出来
  ↓
用户勾选 → Move to Workspace → Save and Embed   ← 关键！
  ↓
workspace_documents 表写记录
  ↓
LLM 提问能用了
```

**如果你手动复制文件到 `collector/hotdir/`**：collector 不会自动处理。

### 6.4 上传错误对照表

| collector 日志 | 含义 | 解决 |
|---|---|---|
| `[Collector] The provided filetype of .doc does not have a preset...` | 格式不支持 | 转 `.docx` |
| `Error: Could not find main document part. Are you sure this is a valid .docx file?` | docx 文件损坏 | 用 Word 重新打开另存 |
| `EACCES: permission denied` | 写权限不足 | 检查 storage 目录权限 |
| 无任何上传日志 | 没通过 UI 上传 | 走 UI 模态框拖拽 |

### 6.5 加 `.doc` 支持的完整代码

```bash
cd "F:/git仓库/anything-llm/collector"
yarn add word-extractor
```

新建 `collector/processSingleFile/convert/asDoc.js`：

```js
const { v4 } = require("uuid");
const WordExtractor = require("word-extractor");
const { createdDate, trashFile, writeToServerDocuments } = require("../../utils/files");
const { tokenizeString } = require("../../utils/tokenizer");
const { default: slugify } = require("slugify");

async function asDoc({ fullFilePath = "", filename = "", options = {}, metadata = {} }) {
  const extractor = new WordExtractor();
  const extracted = await extractor.extract(fullFilePath);
  const content = extracted.getBody();

  if (!content || !content.trim().length) {
    if (!options.absolutePath) trashFile(fullFilePath);
    return { success: false, reason: `No text content found in ${filename}.`, documents: [] };
  }

  const data = {
    id: v4(),
    url: "file://" + fullFilePath,
    title: metadata.title || filename,
    docAuthor: metadata.docAuthor || "no author found",
    description: metadata.description || "No description found.",
    docSource: metadata.docSource || "legacy doc file uploaded by the user.",
    chunkSource: metadata.chunkSource || "",
    published: createdDate(fullFilePath),
    wordCount: content.split(/\s+/).length,
    pageContent: content,
    token_count_estimate: tokenizeString(content),
  };

  const document = writeToServerDocuments({
    data,
    filename: `${slugify(filename)}-${data.id}`,
    options: { parseOnly: options.parseOnly },
  });
  if (!options.absolutePath) trashFile(fullFilePath);
  return { success: true, reason: null, documents: [document] };
}

module.exports = asDoc;
```

然后改 `collector/utils/constants.js` 取消注释：

```js
const ACCEPTED_MIMES = {
  // ...
  "application/msword": [".doc"],       // 去掉前面的 //
  // ...
};

const SUPPORTED_FILETYPE_CONVERTERS = {
  // ...
  ".docx": "./convert/asDocx.js",
  ".doc": "./convert/asDoc.js",         // 去掉前面的 //
  // ...
};
```

重启 collector → `.doc` 即可上传。

### 6.6 完整支持的格式清单

| 类别 | 支持 ✅ | 不支持 ❌ |
|---|---|---|
| **Word** | `.docx` | **`.doc`**、`.dot`、`.dotx` |
| **Excel** | `.xlsx` | `.xls`、`.xlsm` |
| **PPT** | `.pptx` | `.ppt` |
| **PDF** | `.pdf` | — |
| **OpenOffice** | `.odt`、`.odp` | `.ods` |
| 文本 | `.txt`、`.md`、`.org`、`.adoc`、`.rst`、`.csv`、`.json`、`.html` | — |
| 邮件/电子书 | `.mbox`、`.epub` | `.eml`、`.msg` |
| 音频（Whisper）| `.mp3`、`.wav`、`.mp4`、`.mpeg`、`.ogg`、`.opus`、`.m4a`、`.webm` | — |
| 图片（OCR）| `.png`、`.jpg`、`.jpeg`、`.webp` | `.gif`、`.bmp`、`.tiff`、`.heic` |

**规律**：基本只支持 Office 2007+ 新格式（XML/ZIP 系），老二进制格式都不支持。

### 6.7 hotdir 清理脚本

```bash
# 备份
mkdir -p "D:/anythingllm-backup-docs" && cp "F:/git仓库/anything-llm/collector/hotdir/"*.doc* "D:/anythingllm-backup-docs/"

# 清空（保留 __HOTDIR__.md）
find "F:/git仓库/anything-llm/collector/hotdir/" -type f ! -name '__HOTDIR__.md' -delete

# 清残留向量
cd "F:/git仓库/anything-llm/server" && node -e "
const { PrismaClient } = require('@prisma/client');
const p = new PrismaClient();
(async () => {
  const r = await p.document_vectors.deleteMany({});
  console.log('清理向量:', r.count);
})().finally(() => p.\$disconnect());
"
```

---

## 第 7 节. LLM 配置重启消失的真相与解法

### 7.1 现象

UI 改 LLM Provider / API Key / Base URL → 当前能用 → **重启 server 后所有配置消失**。

### 7.2 根因：开发模式刻意不持久化

`server/utils/helpers/updateENV.js:1342` + `:1352`：

```js
process.env[envKey] = nextValue;                          // 只改内存
// ...
if (process.env.NODE_ENV === "production") dumpENV();     // 只在 production 才写文件！
```

`server/index.js:1-3`：
```js
process.env.NODE_ENV === "development"
  ? require("dotenv").config({ path: `.env.${process.env.NODE_ENV}` })  // 读 .env.development
  : require("dotenv").config();                                          // 读 .env
```

**结论**：
- dev 模式（`yarn dev:server`）：UI 改的配置只更新 `process.env` 内存，**不写文件 → 重启全丢**
- prod 模式：调 `dumpENV()` 写入 `.env`，**重启保留**

### 7.3 为什么这样设计

| 角度 | 解释 |
|---|---|
| 保护开发者 | 防止本地调试时把真实密钥写进 .env，然后 git commit 推到公开仓库 |
| 不污染源码树 | `.env.development` 不和 example 偏离 |
| 跟生产分离 | 生产环境靠挂载 storage 卷 |

### 7.4 四种解法

#### ✅ 方案 A：手动编辑 `.env.development`（**推荐**，30 秒）

打开 `F:/git仓库/anything-llm/server/.env.development`，找到对应 provider 配置块，去掉前面的 `#` 填值。

**OpenAI 兼容协议**（自建代理/中转/DeepSeek/智谱/Ollama OpenAI 模式等）：

```env
LLM_PROVIDER='generic-openai'
GENERIC_OPEN_AI_BASE_PATH='https://你的BaseURL/v1'
GENERIC_OPEN_AI_API_KEY=sk-你的key
GENERIC_OPEN_AI_MODEL_PREF='你的模型ID'
GENERIC_OPEN_AI_MODEL_TOKEN_LIMIT=128000

EMBEDDING_ENGINE='generic-openai'
GENERIC_OPEN_AI_EMBEDDING_BASE_PATH='https://你的BaseURL/v1'
GENERIC_OPEN_AI_EMBEDDING_API_KEY=sk-你的key
EMBEDDING_MODEL_PREF='text-embedding-3-small'
EMBEDDING_MODEL_MAX_CHUNK_LENGTH=8192

VECTOR_DB="lancedb"

# 必填的安全密钥（改了会让所有 token 失效，需重新登录）
JWT_SECRET="至少32位随机串"
SIG_KEY="至少32位随机串"
SIG_SALT="至少32位随机串"
```

保存后 nodemon 自动重启。

#### ✅ 方案 B：换用生产模式

```bash
cp "F:/git仓库/anything-llm/server/.env.development" "F:/git仓库/anything-llm/server/.env"
yarn prod:server
```

之后 UI 改的配置会自动 `dumpENV()` 写入 `.env`，重启不丢。代价：**没有 nodemon 热重载**。

#### ⚙️ 方案 C：改代码让 dev 模式也写

修改 `server/utils/helpers/updateENV.js:1352`：
```js
// 原版
if (process.env.NODE_ENV === "production") dumpENV();

// 改后
dumpENV();
```

不推荐（偏离官方设计，升级冲突）。

#### 📌 方案 D：手动 dump

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
require('dotenv').config({ path: '.env.development' });
['LLM_PROVIDER','OPEN_AI_KEY','GENERIC_OPEN_AI_BASE_PATH','GENERIC_OPEN_AI_API_KEY','GENERIC_OPEN_AI_MODEL_PREF','EMBEDDING_ENGINE'].forEach(k => console.log(k + '=' + (process.env[k] || '')));
"
```

### 7.5 完整 Provider 配置速查

| Provider | 关键 env keys |
|---|---|
| **OpenAI 官方** | `LLM_PROVIDER='openai'`、`OPEN_AI_KEY`、`OPEN_MODEL_PREF` |
| **OpenAI 兼容（第三方）** | `LLM_PROVIDER='generic-openai'`、`GENERIC_OPEN_AI_BASE_PATH`、`GENERIC_OPEN_AI_API_KEY`、`GENERIC_OPEN_AI_MODEL_PREF` |
| **Anthropic** | `LLM_PROVIDER='anthropic'`、`ANTHROPIC_API_KEY`、`ANTHROPIC_MODEL_PREF` |
| **Azure OpenAI** | `LLM_PROVIDER='azure'`、`AZURE_OPENAI_ENDPOINT`、`AZURE_OPENAI_KEY`、`AZURE_OPENAI_MODEL_PREF` |
| **Ollama** | `LLM_PROVIDER='ollama'`、`OLLAMA_BASE_PATH`、`OLLAMA_MODEL_PREF` |
| **LM Studio** | `LLM_PROVIDER='lmstudio'`、`LMSTUDIO_BASE_PATH` |
| **DeepSeek 官方** | `LLM_PROVIDER='deepseek'`、`DEEPSEEK_API_KEY`、`DEEPSEEK_MODEL_PREF` |
| **OpenRouter** | `LLM_PROVIDER='openrouter'`、`OPENROUTER_API_KEY` |

### 7.6 安全提醒

- ⚠️ `.env.development` **不在 .gitignore**，填了真 key 后**务必加入 .gitignore**
- ⚠️ 改 `JWT_SECRET`/`SIG_KEY`/`SIG_SALT` 会让所有 token 失效，所有用户被登出
- ⚠️ 别用 echo 把 key 输出到 Bash 历史

---

## 第 8 节. 给 LLM 加 Tool / Skill / MCP

### 8.1 关键认知：普通聊天**不调用任何 tool**

| 模式 | 触发方式 | 走的路径 | 能调工具吗 |
|---|---|---|---|
| **普通聊天** | 直接输入 | `chats/stream.js` → 直接调 LLM | ❌ **完全不能** |
| **Agent 模式** | 消息以 `@agent` 开头 | `endpoints/agentWebsocket.js` → aibitat | ✅ 可以 |

**为什么"问今天几号"没回答**：走的是普通聊天，没工具，LLM 凭训练数据猜。

### 8.2 默认启用的工具（只有 3 个）

`server/utils/agents/defaults.js:11-15`：
```js
const DEFAULT_SKILLS = [
  AgentPlugins.memory.name,         // 记忆
  AgentPlugins.docSummarizer.name,  // 文档摘要
  AgentPlugins.webScraping.name,    // 网页抓取
];
```

**没有"获取当前时间"** —— 这种简单需求应该走 system prompt，不需要 tool。

### 8.3 五种加工具的方式（从易到难）

| 方式 | 在哪加 | 适合 | 重启 | 难度 |
|---|---|---|---|---|
| **A. 注入 system prompt** | Workspace 设置 | 静态信息（日期、用户信息）| ❌ | ⭐ |
| **B. MCP 服务器** | `server/storage/plugins/anythingllm_mcp_servers.json` | 现成 MCP 生态 | ✅ | ⭐⭐ |
| **C. Agent Flow（无代码）** | UI → Agent Skills → Flows | 多步工作流 | ❌ | ⭐⭐ |
| **D. Custom Skill** | `server/storage/plugins/agent-skills/<name>/` | 写 JS 函数当工具 | ✅ | ⭐⭐⭐ |
| **E. 内置 plugin** | `server/utils/agents/aibitat/plugins/` | PR 回主仓库 / 深度集成 | ✅ | ⭐⭐⭐⭐ |

### 8.4 方案 A：System Prompt 注入（最常用）

`Workspace 设置 → Chat Settings → System Prompt`：

```
你是一个智能助手。当前日期是 2026-06-03。请用中文回复。
```

**优点**：零代码、零重启、普通聊天和 agent 模式都生效

### 8.5 方案 B：MCP 服务器配置示例

`server/storage/plugins/anythingllm_mcp_servers.json`：

```json
{
  "mcpServers": {
    "time": {
      "command": "uvx",
      "args": ["mcp-server-time", "--local-timezone=Asia/Shanghai"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "D:/我的文档"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxx" }
    }
  }
}
```

然后 UI → Settings → Agent Skills → MCP Servers → 启用对应 server。

### 8.6 方案 D：Custom Skill 完整示例

目录：`server/storage/plugins/agent-skills/get-current-date/`

**`plugin.json`**：
```json
{
  "active": true,
  "hubId": "get-current-date",
  "name": "get-current-date",
  "schema": "skill-1.0.0",
  "version": "1.0.0",
  "description": "Returns the current date and time in ISO format",
  "author": "@me",
  "setup_args": {
    "timezone": {
      "type": "string",
      "required": false,
      "input": { "type": "text", "default": "Asia/Shanghai" }
    }
  },
  "entrypoint": {
    "file": "handler.js",
    "params": {
      "format": { "description": "iso | locale | unix", "type": "string" }
    }
  }
}
```

**`handler.js`**：
```javascript
module.exports.runtime = {
  handler: async function ({ format = "iso" }) {
    const tz = this.runtimeArgs.timezone || "Asia/Shanghai";
    const now = new Date();
    if (format === "locale") return now.toLocaleString("zh-CN", { timeZone: tz });
    if (format === "unix") return String(Math.floor(now.getTime() / 1000));
    return now.toISOString();
  },
};
```

**`this` 上下文**：
- `this.config` — manifest 信息
- `this.runtimeArgs` — setup_args 用户填的值
- `this.introspect(msg)` — 推消息到前端"agent 思考"流
- `this.logger` — 服务端日志

### 8.7 推荐选择

| 你的需求 | 推荐 |
|---|---|
| 让 LLM 知道当前日期 | **方案 A**（system prompt 写死即可，30 秒）|
| 复用社区现成工具（GitHub/文件系统/数据库）| **方案 B**（MCP）|
| 多步骤工作流 | **方案 C**（Flow）|
| 自己写一段 JS 当工具 | **方案 D**（Custom Skill）|
| PR 回主仓库 | **方案 E**（内置 plugin）|

---

## 第 9 节. 多用户对话历史隔离设计

### 9.1 现象

> default 用户登录后，**workspace 看得到，但里面没有 admin 之前发的对话**；admin 在 Settings → Workspace Chats 却能看到全部对话。

### 9.2 根因：代码里的两层访问控制

#### 第一层：Workspace 可见性（`server/models/workspace.js:411 whereWithUser`）

```js
if ([ROLES.admin, ROLES.manager].includes(user.role))
  return this.where(clause);                  // admin/manager 看全部

return await prisma.workspaces.findMany({     // default 只看关联表里有自己的
  where: { workspace_users: { some: { user_id: user.id } } }
});
```

#### 第二层：对话历史按 user_id 强制过滤（`server/models/workspaceChats.js:33 forWorkspaceByUser`）

```js
where: {
  workspaceId: workspaceId,
  user_id: userId,          // ← 关键：按 user_id 强制过滤
  include: true,
}
```

### 9.3 admin 后台是特权视图

`server/endpoints/admin.js` 的 `GET /admin/workspace-chats`：
```js
// 不按 user_id 过滤，返回全部
await WorkspaceChats.whereWithData({}, limit, offset, orderBy);
```

只对 admin 开放，**返回所有用户的所有对话**。

### 9.4 对话可见性对照表

| 视角 | 路径 | 看到的对话 |
|---|---|---|
| user01 进 workspace | 点 workspace 卡片 | **只看到自己的** |
| admin 进 workspace | 点 workspace 卡片 | **只看到 admin 自己的** |
| admin 进后台 | Settings → Workspace Chats | **全部用户的全部对话** |

### 9.5 设计取舍

| 适合 | 不适合 |
|---|---|
| SaaS / 多租户场景（隐私保护） | 团队共享知识库（希望大家看到彼此的提问） |

### 9.6 三种解法

#### 解法 A：一次性把老对话转给新用户（应急）

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
const { PrismaClient } = require('@prisma/client');
const p = new PrismaClient();
(async () => {
  const r = await p.workspace_chats.updateMany({
    where: { workspaceId: 1, user_id: 1 },
    data: { user_id: 2 }
  });
  console.log('转移完成:', r.count);
})().finally(() => p.\$disconnect());
"
```

#### 解法 B：改代码让对话共享（推荐用于团队）

`server/models/workspaceChats.js:33`，删掉 `user_id: userId` 这一行 where 条件 → 同 workspace 所有成员对话互相可见。

**注意**：删除/反馈对话的接口也按 user_id 校验，要一起调整，否则用户能看到不能操作。

#### 解法 C：用 Thread 隔离 + 全局共享

让所有人都用同一个 thread，配合解法 B → 知识库共享 + 私密对话二合一。

---

## 第 10 节. 国际化（中英混杂）

### 10.1 关键事实

| 指标 | 数据 |
|---|---|
| 英文 key 总数 | **1180** |
| 中文（zh）key 总数 | **1180** |
| **中文缺失 key** | **0** ✅ |

**中文翻译完整覆盖**，行数差 88 只是 JSON 格式不同。

### 10.2 你看到英文的 3 个真实原因

#### ① 浏览器没切到中文（最常见）

```
UserMenu → Language Preference → 选 "中文 (Chinese)"
```

i18next 优先级：`localStorage.i18nextLng → navigator.language → en`

#### ② 硬编码英文（少数）

部分代码直接写死英文字符串，没用 `t()`。**已确认的 7 处**：

| 文件 | 行 | 文案 |
|---|---|---|
| `components/Modals/ManageWorkspace/DataConnectors/Connectors/Confluence/index.jsx` | 283 | `"Collecting pages..." / "Submit"` |
| `.../DrupalWiki/index.jsx` | 177 | 同 |
| `.../Github/index.jsx` | 158 | `"Collecting files..." / "Submit"` |
| `.../Gitlab/index.jsx` | 184 | 同 |
| `.../PaperlessNgx/index.jsx` | 111 | `"Importing documents..."` |
| `.../WebsiteDepth/index.jsx` | 123 | `"Scraping website..."` |
| `WorkspaceChat/.../EditPresetModal.jsx` | 132 | `"Deleting..." / "Delete Preset"` |

这些**无论切哪国语言都是英文**，必须改代码。

#### ③ 后端返回的英文（前端 i18n 管不了）

| 来源 | 例子 | 能改吗 |
|---|---|---|
| LLM 自身回答 | 你问中文回英文 | 改 system prompt：`Always respond in Chinese` |
| API 错误信息 | `"Workspace not found"` | 改 server endpoint message |
| Provider 名 | `OpenAI` `Ollama` | 专有名词，不该翻译 |

### 10.3 中文化方案（分层）

| 优先级 | 动作 | 工作量 | 覆盖率提升 |
|---|---|---|---|
| ⭐⭐⭐ | 切语言到中文 + system prompt 强制中文回复 | 30 秒 | 95% |
| ⭐⭐ | 修 Onboarding/Login/Chat 主界面硬编码 | 1-2 小时 | +3% |
| ⭐ | 修 Settings/Admin 硬编码 | 半天 | +2% |
| ⭐ | 后端错误信息中文化 | 1-2 天 | 主要是 toast 文案 |

### 10.4 修硬编码示例（以 Github 为例）

```jsx
// 改前
{loading ? "Collecting files..." : "Submit"}

// 改后
{loading ? t("data-connectors.github.loading") : t("common.submit")}
```

然后在 `locales/zh/common.js` 加：
```js
"data-connectors": {
  "github": { "loading": "正在收集文件..." }
}
```

辅助命令：
```bash
yarn translations:verify    # 校验各语言 key 一致性
yarn translations:normalize # 归一化英文
yarn translations:prune     # 删未使用的废弃 key
```

---

## 第 11 节. 常用诊断命令速查

### 11.1 数据库快照

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
const { PrismaClient } = require('@prisma/client');
const p = new PrismaClient();
(async () => {
  console.log('=== users ===');
  (await p.users.findMany({ select: { id:true, username:true, role:true } }))
    .forEach(u => console.log(' ', u));

  console.log('=== workspaces ===');
  (await p.workspaces.findMany({ select: { id:true, slug:true, name:true } }))
    .forEach(w => console.log(' ', w));

  console.log('=== workspace_users (谁能看哪个 workspace) ===');
  (await p.workspace_users.findMany())
    .forEach(wu => console.log(' ', 'user', wu.user_id, '→ ws', wu.workspace_id));

  console.log('=== workspace_documents (在 workspace 里的文档) ===');
  console.log(' 总数:', await p.workspace_documents.count());

  console.log('=== workspace_chats ===');
  console.log(' 总数:', await p.workspace_chats.count());

  console.log('=== document_vectors ===');
  console.log(' 总数:', await p.document_vectors.count());

  console.log('=== systemSettings 关键项 ===');
  (await p.system_settings.findMany({
    where: { label: { in: ['multi_user_mode','vector_db','embedding_engine','users_can_create_workspaces'] } }
  })).forEach(s => console.log(' ', s.label, '=', s.value));
})().finally(() => p.\$disconnect());
"
```

### 11.2 端口检查（Windows）

```bash
netstat -ano | grep ":3000\|:3001\|:8888"
```

期望看到三个 LISTENING。

### 11.3 存储目录健康检查

```bash
echo "=== documents (应有 .json 文件) ==="
ls "F:/git仓库/anything-llm/server/storage/documents/" 2>&1

echo "=== custom-documents (上传文件落点) ==="
ls "F:/git仓库/anything-llm/server/storage/documents/custom-documents/" 2>&1 | head -10

echo "=== lancedb (向量库) ==="
ls "F:/git仓库/anything-llm/server/storage/lancedb/" 2>&1

echo "=== hotdir (应只有 __HOTDIR__.md) ==="
ls "F:/git仓库/anything-llm/collector/hotdir/" 2>&1
```

### 11.4 生成安全密钥

```bash
cd "F:/git仓库/anything-llm/server"
node -e "
const crypto = require('crypto');
function rand(n) { return crypto.randomBytes(n).toString('base64').replace(/[+/=]/g, '').substring(0, n); }
console.log('JWT_SECRET=' + rand(48));
console.log('SIG_KEY=' + rand(48));
console.log('SIG_SALT=' + rand(48));
"
```

### 11.5 验证 JWT 角色（浏览器 DevTools Console）

```js
JSON.parse(atob(localStorage.getItem('anythingllm_authToken').split('.')[1]))
```

### 11.6 数据库重置（核弹按钮）

```bash
cd "F:/git仓库/anything-llm/server"
yarn prisma:reset    # 清空 DB + 重新 migrate + seed
rm -rf storage/documents/custom-documents/  # 清文档
rm -rf storage/lancedb/                      # 清向量库
rm -rf collector/hotdir/!(__HOTDIR__.md)     # 清 hotdir
```

---

## 第 12 节. 关键文件路径速查

### 12.1 配置类

| 用途 | 路径 |
|---|---|
| 开发环境变量 | `server/.env.development` |
| 生产环境变量 | `server/.env` |
| 环境变量样例 | `server/.env.example` |
| Vite 前端配置 | `frontend/vite.config.js` |
| Tailwind | `frontend/tailwind.config.js` |
| Prisma 数据库 schema | `server/prisma/schema.prisma` |
| MCP 服务器配置 | `server/storage/plugins/anythingllm_mcp_servers.json` |
| Custom Skill 存放 | `server/storage/plugins/agent-skills/` |
| Agent Flow 存放 | `server/storage/plugins/agent-flows/` |

### 12.2 数据存储类

| 用途 | 路径 |
|---|---|
| SQLite 主库 | `server/storage/anythingllm.db` |
| 文档原文 | `server/storage/documents/custom-documents/*.json` |
| 向量库（默认 LanceDB） | `server/storage/lancedb/<workspace-slug>.lance/` |
| Native 模型权重 | `server/storage/models/` |
| collector 临时收件箱 | `collector/hotdir/`（**不要手动放文件**） |

### 12.3 关键源码类（按"想做什么"分）

| 想做什么 | 看哪个文件 |
|---|---|
| 改一条 API 路由 | `server/endpoints/<name>.js` |
| 改 LLM provider 适配 | `server/utils/AiProviders/<name>/index.js` |
| 改向量库适配 | `server/utils/vectorDbProviders/<name>/index.js` |
| 改 Embedder | `server/utils/EmbeddingEngines/<name>/index.js` |
| 改文件解析器 | `collector/processSingleFile/convert/asXxx.js` + `collector/utils/constants.js` |
| 加 Agent 内置工具 | `server/utils/agents/aibitat/plugins/` |
| 改默认启用工具 | `server/utils/agents/defaults.js:11-15` |
| 改 ENV 持久化逻辑 | `server/utils/helpers/updateENV.js:1352` |
| 改 workspace 访问控制 | `server/models/workspace.js:411 whereWithUser` |
| 改对话访问控制 | `server/models/workspaceChats.js:33 forWorkspaceByUser` |
| 改 Chunk size | `.env.development` 的 `TEXT_SPLIT_CHUNK_SIZE` |
| 改默认 system prompt 模板 | Workspace 设置 UI（不在源码） |
| 加翻译 key | `frontend/src/locales/zh/common.js` |
| 改硬编码英文 | grep `frontend/src/` 找裸字符串 |

---

## 📌 文末小贴士

1. **会话过程中所有"测试操作"建议在 default 用户下进行**，避免污染 admin 的真实数据
2. **改 `.env.development` 后 nodemon 会自动重启**，但不会自动重 embed 文档；改 chunk size 等需手动删除文档重传
3. **遇到问题先看三个终端日志**：server 终端、collector 终端、浏览器 DevTools Console
4. **修改任何 workspace_users / workspace_chats 表前，先备份 `anythingllm.db`**
5. **官方仓库 issue 是宝藏**：很多踩坑都被 issue 讨论过，搜关键字往往能找到答案

---

## 📖 配套文档

- [项目导览.md](../项目导览.md) —— 根入口索引
- [00-架构总览](./00-架构总览.md) —— 三进程图、数据流、核心实体
- [01~09](./)  —— 各模块代码地图

---

**文档生成日期**：2026-06-03
**覆盖会话主题**：启动 / 用户角色 / BS 架构改造 / RAG / 上传诊断 / LLM 配置 / Tool 扩展 / 对话隔离 / i18n
