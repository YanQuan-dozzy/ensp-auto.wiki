# 架构设计

## 1. 架构总览

系统按「**能力在下，页面在上**」切成两层，中间只留一条 IPC 边界。

```
┌─ 渲染进程（React 19 / 无 Node 权限）──────────────────────────────┐
│  设备树           主舞台（tab）                 AI 面板            │
│  · 扫描/连接      · 拓扑画布 React Flow         · 消息流           │
│  · 别名/状态      · 终端 xterm.js               · 计划卡           │
│                                                 · 工具调用卡       │
│                                                 · 闸门弹窗         │
└──────────────────────── IPC 边界 ────────────────────────────────┘
        contextBridge 白名单 · 渲染进程不可直接访问 fs / net / db
┌─ 主进程（Node = 特权层）──────────────────────────────────────────┐
│  AgentRuntime 适配层            │  ToolRegistry                   │
│  · react.runtime（自研循环）     │  · 类型化 schema（TypeBox）      │
│  · mock.runtime（离线/测试）     │  · 风险等级 read/write/danger    │
│  ───────────────────────────────┴──────────────────────────────   │
│  DeviceSession 管理器                                             │
│  · 每设备命令队列（严格串行）  · 快照与回滚  · 期望校验             │
│  ──────────────────────────────────────────────────────────────   │
│  TelnetClient / SshChannel                                        │
│  · net socket  · 提示符状态机  · 分页续读  · 编码自适配            │
│  · 错误结构化  · 双通道（程序 / 交互）                             │
│  ──────────────────────────────────────────────────────────────   │
│  Store：JSON KV（设置 / 别名 / 快照 / 索引） + JSONL（会话树）       │
└───────────────────────────────────────────────────────────────────┘
                             │ TCP
                             ▼
              eNSP 虚拟设备 127.0.0.1:2000–2050
```

四条关键设计约束：

- **渲染层完全没有特权。** 想操作设备，唯一路径是 IPC。
- **AgentRuntime 与 ToolRegistry 平级。** 代理只负责「决定调什么」，工具负责「怎么调」，二者靠 schema 契约解耦。这也让「工具既给代理用、也对外暴露 MCP」成为自然结果。
- **DeviceSession 是并发的唯一收敛点。** 终端输入和代理命令都走同一条队列，从根上杜绝串包。
- **通信层不懂 eNSP 业务。** 它只负责「发一串字节、收回一段干净文本 + 一个提示符」，业务语义（视图、快照、校验）全在上一层。

## 2. 技术选型

### 2.1 为什么是 Electron + Node，且不用 Python 后端

不是偏好，是约束推出来的：

1. 「纯代理」必须先有 agent runtime（ReAct 循环 + 工具调用 + 流式 + 中断 + 状态）。自研约 300 行即可，但必须跑在某个进程里。
2. 调研过的候选被逐个淘汰：
   - 保留 Python 后端：参考原型里唯一有价值的通信层恰好是最大技术债，**本来就要重写**；桌面化后其 Web 路由与模块级全局字典全部作废。因此「复用 Python」的收益 ≈ 0，成本却是双运行时打包 + 双调试链路。
   - Tauri + Rust：无法复用任何既有积累，Telnet 层要从零重写。
3. 结论：**Electron + React + TypeScript**，Node 单特权层，无 Python 运行时依赖。

### 2.2 为什么引 `pi-ai` 而不引 `pi-agent-core`

对两个包做实际元数据取证后的结论：

| 包 | 模块格式 | 运行期依赖 |
|---|---|---|
| `pi-agent-core` | ESM only | chord、pi-telemetry、typebox、diff、ignore、yaml |
| `pi-ai` | ESM only | `@anthropic-ai/sdk`、`@google/genai`、`openai` 等（**子路径 import + 懒加载**，未用的 provider 不加载） |

1. **引 `pi-ai` 统一模型层，不引 `pi-agent-core`。** 子路径 provider import 让 anthropic / google 的原生 SDK 只在首次使用对应 provider 时才加载，不进首屏主进程包；换来的是多 provider 一套代码切换。
2. **架构耦合理由仍然成立。** 工具循环是领域强耦合的 —— 权限闸门、配置快照、事务回滚、中断恢复、执行轨迹都长在自研循环里；通用内核不认识「设备 / 视图 / 快照」这些概念，套上去要一路与它的抽象对抗。**只借模型层，循环还是自研的。**
3. **TypeBox schema 双出口顺带落地。** `pi-ai` 直接反出 TypeBox，工具 schema 迁移为 TypeBox 后，一份 schema 同时喂 LLM 与 MCP（TypeBox 对象即 JSON Schema）。

借鉴 pi 的方法论，并在本项目的落地：

| 借鉴点 | 落地位置 |
|---|---|
| 统一的 Models 集合（provider 工厂 + `models.stream`） | 每任务按设置装配，provider / baseUrl / model 即改即生效 |
| 每请求显式 `apiKey` | 密钥走系统凭据库，不经 IPC 回传 |
| 树状会话（JSONL + `parentId`） | 会话消息树，可回溯到任意节点换路重走 |
| 执行中可排队输入 | 代理跑着的时候仍能发纠偏消息 / 后续指令 |
| 权限层（所有特权操作过闸门） | 风险分级 + 破坏性命令强制人工确认 |

### 2.3 选型清单

| 关注点 | 选型 | 理由 |
|---|---|---|
| 壳 | Electron（electron-vite） | 单 exe 打包成熟；开发体验好 |
| 渲染 | React 19 + TypeScript + Vite | 生态与可维护性 |
| 状态 | Zustand | 事件流场景够用，比 Redux 轻 |
| 终端 | **xterm.js** | ANSI / 光标 / 分页 / 清屏天然支持，比手写 `div` 高一个量级 |
| 拓扑图 | React Flow（`@xyflow/react`） | 交互式网络拓扑的事实标准 |
| Schema | TypeBox | 与 JSON Schema 同构，可同时喂 LLM 与 MCP |
| 持久化 | JSON KV + JSONL | 体量小、原子写简单；**刻意不引 SQLite**（原生模块需 rebuild，是明确的安装风险点） |
| 设备通信 | Node `net` / `ssh2` + 内置 `TextDecoder` | 纯文本 TCP；编码回退用内置 `TextDecoder`（Electron 的 ICU 自带 gbk），不再引 `iconv-lite` |
| 模型层 | `@earendil-works/pi-ai` | 统一多 provider，子路径 import 懒加载 |
| 打包 | electron-builder | 单 exe 便携版 |

## 3. 进程模型与 IPC

### 3.1 职责划分

| 进程 | 职责 | 明确不做 |
|---|---|---|
| **主进程** | 设备通信、会话管理、快照、持久化、Agent 循环、模型调用、工具执行 | 不做 UI 渲染 |
| **渲染进程** | 界面渲染、本地 UI 状态、用户交互 | **不碰 `fs` / `net` / `child_process` / 数据库** |
| **preload** | 通过 `contextBridge` 暴露白名单 API，做参数校验与类型收窄 | 不含业务逻辑 |

安全配置：`contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`、严格 CSP（xterm 与字体必须本地打包，禁止走 CDN）。

### 3.2 IPC 通道分组

**invoke（渲染 → 主，请求/响应）**

| 分组 | 通道示例 |
|---|---|
| 设备 | `device:scan`、`device:connect`、`device:disconnect`、`device:rename`、`device:forget`、`device:list` |
| 终端 | `terminal:write`、`terminal:resize`、`terminal:buffer`（回放用，含字节段与 `fromAgent` 标记）、`terminal:clear` |
| 代理 | `agent:run`、`agent:abort`、`agent:gate`、`agent:enqueue` |
| 会话 | `session:list` / `:get` / `:export`、`session:bookmark`、`session:compare` |
| 变更审计 | `changes:list` / `:remove` / `:clear` / `:export` |
| 拓扑 | `topology:get` / `:refresh` / `:save-manual` / `:remove` / `:import-file` / `:find-files` / `:import-path` |
| 设置与密钥 | `settings:get` / `:set`、`secret:has` / `:set` |
| 技能 | `skills:list` / `:get` / `:save` / `:remove` / `:set-enabled` / `:import-*` / `:distill` |
| 环境 | `ensp:locate`、`ensp:pick-exe`、`diag:run` |
| 窗口 | `window:minimize` / `:maximize` / `:close` / `:is-maximized` |

**event（主 → 渲染，单向推送）**

| 通道 | 载荷 |
|---|---|
| `device:scan-progress` | `ScanProgress` |
| `device:state-changed` | `Device` |
| `terminal:data` | `TerminalDataPayload`（含 `fromAgent`） |
| `terminal:closed` | `{ deviceId, reason }` |
| `agent:event` | `AgentEventPayload`（含 `runtime`） |
| `topology:updated` | `Topology` |
| `session:list-updated` | `SessionNodeMeta[]` |
| `skills:updated` | `SkillSummary[]` |
| `mcp:status` | `McpStatusPayload` |
| `window:state-changed` | `{ isMaximized }` |

> **设计约束**：所有 invoke 通道的参数在主进程侧**重新校验**，不信任渲染层传入的任何值；设备 ID、命令字符串、文件路径都做白名单或格式校验。

## 4. 目录结构

```
ensp-auto/
├─ src/
│  ├─ main/                    # 主进程 = 特权层
│  │  ├─ index.ts              # 窗口 / 生命周期 / 安全配置
│  │  ├─ ipc/                  # 通道注册与统一校验（按域拆分）
│  │  ├─ core/
│  │  │  ├─ telnet/            # socket + 状态机 + 编码 + 分页
│  │  │  │  ├─ TelnetClient.ts
│  │  │  │  ├─ prompt.ts       # 提示符解析与视图判定
│  │  │  │  ├─ cleaner.ts      # ANSI / 退格 / 回显行清洗
│  │  │  │  ├─ errors.ts       # VRP 错误识别
│  │  │  │  └─ encoding.ts     # UTF-8 / GBK 探测与切换
│  │  │  ├─ transport/         # SshChannel：把 ssh2 shell 适配成 ByteChannel
│  │  │  ├─ session/           # DeviceSession 队列 / 快照 / 期望校验
│  │  │  ├─ topology/          # 领域模型 + 三层来源 + 合并 + 布局 + 接线
│  │  │  ├─ session-tree/      # JSONL 会话树读写与报告生成
│  │  │  ├─ attachments/       # 附件归档、PDF / Office 抽取、溢出归档
│  │  │  ├─ storage/           # 占用统计与分类清理
│  │  │  ├─ ensp/              # eNSP 定位链与启动器
│  │  │  ├─ diagnose/          # 环境体检编排与端点探活
│  │  │  ├─ fs/                # 原子写、索引形状校验、损坏留档
│  │  │  └─ store/             # 设备 / 快照 / 会话日志
│  │  ├─ agent/                # 运行时接口 + react/mock 双实现 + 循环 + 闸门
│  │  ├─ tools/                # 工具注册表与各域工具实现
│  │  └─ services/             # 通知、权限口径等装配层
│  ├─ preload/                 # preload（CJS，sandbox: true）
│  ├─ shared/                  # 主/渲染共用：类型、通道契约、运行时策略、端口
│  └─ renderer/                # 渲染层：features/{agent,terminal,topology,settings}
├─ tests/
│  ├─ harness/                 # 测试入口与打包脚本
│  ├─ unit/                    # 全部单测（*.test.mjs），不需要 Electron / eNSP
│  └─ mock-device/             # 可编程 Mock 设备（VRP / SSH）
├─ tools/                      # 文档路径校验、编码修复、启动器与图标生成脚本
└─ resources/                  # 图标、字体（本地打包，禁 CDN）
```

## 5. 核心模块

### 5.1 TelnetClient

只做一件事：**发一串字节，收回一段干净文本 + 当前提示符 + 视图**。
详细规格见 [设备通信层](Transport)。

```ts
interface TelnetClient {
  connect(host: string, port: number): Promise<{ banner: string }>;
  close(): void;

  // 程序通道：给代理用，返回清洗后的结构化结果
  exec(command: string, opts?: { timeoutMs?: number }): Promise<CommandResult>;

  // 交互通道：给 xterm 用，透传原始字节流
  rawWrite(data: string): void;
  onRawData(cb: (chunk: Buffer) => void): () => void;
  onClose(cb: (reason: string) => void): () => void;
}

interface CommandResult {
  ok: boolean;
  clean: string;          // 清洗后回显（去 ANSI / 去回显行 / 去提示符）
  raw: string;            // 原始回显，供可观测与排错
  prompt: string;         // 结束时的提示符，如 "[Core-SW1]"
  view: ViewKind;         // 由提示符推断的当前视图
  error?: string;         // 识别到的 VRP 错误原文
  ms: number;             // 耗时
  truncated?: boolean;    // 是否因超过上限被截断
}
```

### 5.2 DeviceSession

**并发的唯一收敛点。** 每个已连接设备持有一个 `DeviceSession`：

- **命令队列**：Promise 链实现的严格串行队列。终端输入与代理命令共用同一条队列，从根本上杜绝两个来源同时写同一 socket 导致的串包与回显错位。
- **双通道**：程序通道的读操作用「拦截器」模式 —— 在读取窗口内同时把原始字节转发给交互通道（终端仍能看到代理在做什么），但只有程序通道的调用者拿到结构化结果。
- **快照与回滚**：采集 `display current-configuration` 全文入库；回滚时生成回退变更集并下发。
- **期望校验**：对回显做断言（正则 / 包含 / 不包含），供配置变更后自动判定成败。

### 5.3 TopologyService

拓扑是**结构化数据**，不是图片。三类来源按优先级降级合并：

| 优先级 | 来源 | 说明 |
|---|---|---|
| 1 | 工程文件解析 | 解析 eNSP `.topo` 工程与 `.paper` 实验包，最权威 |
| 2 | LLDP 实采推导 | `display lldp neighbor` 推导链路，best-effort，不阻塞 |
| 3 | 画布手动补画 | 用户在 React Flow 画布补画，权级最低 |

合并规则：节点按 `id`（设备节点即 `deviceId`）归并，手动节点覆盖坐标 / 名称并在结果上标记 `source: manual`；链路按端点对去重、手动链路的 label 优先。

详见 [拓扑](Topology)。

### 5.4 Store

| 存储 | 内容 | 形态 |
|---|---|---|
| JSON KV | 设备别名与偏好、配置快照、快照索引、变更记录 | 各一个 JSON 文件，读写走统一原子写（唯一临时名 + rename）；索引带形状校验（坏条目丢弃并告警） |
| JSONL | 会话消息树 | 每会话一个 `tree-<rootId>.jsonl`，一行一节点含 `parentId`，**只追加** |
| 系统凭据库 | 模型 API 密钥、设备凭据 | Electron `safeStorage` |

会话树用 JSONL 的理由：**分支不需要多文件**。整个会话历史在一个文件里，靠 `parentId` 构成树，任意节点可回溯重走。

### 5.5 eNSP 定位与环境体检

这两块解决同一个问题：**应用的失败大多来自外部依赖，而原来的反馈闭环是「等第一次任务炸掉」**。

**eNSP 定位** 是一条优先级链（设置 → 环境变量 → 注册表 `.topo` 关联 → 常见安装路径）。定位函数返回**全部候选及命中情况**，界面可展开告诉用户「我都找过哪儿」，失败时不再是一句无从下手的「找不到 eNSP」。

**环境体检**的检查项与关键取舍：

| 检查项 | 手段 | 取舍 |
|---|---|---|
| API Key | 读主进程内存态 | 只回末 4 位，完整值不出主进程 |
| 模型端点 | 发一条真实对话请求 | 见下 |
| eNSP 客户端 | 定位链 | 未找到时提供「指定路径」入口 |
| MCP 端口 | 尝试绑定 `127.0.0.1:port` | 服务已在运行时跳过探测，避免自己占自己 |
| 数据目录 | 写-删探测文件 | 设置 / 快照 / 会话历史都落在这里 |

探活为什么发**真实对话请求**而不是 `GET /models`：`/models` 验证不了**模型名是否正确**，而模型名写错是这个应用里最常见的配置事故。请求刻意**不带 `max_tokens`** —— OpenAI 新代只接受 `max_completion_tokens`，Anthropic 又强制要求 `max_tokens`，省略它两边都成立。

错误分类是这块的核心价值，必须分开报而不是笼统「请求失败」：

- **HTTP**：`401/403` 密钥问题、`404` 端点问题、`400/422` 模型名问题、`429` / `5xx` 归为「配置是通的，服务商侧问题」
- **网络**：DNS 失败 / 连接被拒 / 超时 / TLS 证书，四类各自的修法完全不同

计划前置在设置页还有一个副作用是好的：**它让「没配密钥」和「配置错了」区分开** —— 前者是 `skipped`，后者才是 `fail`。

## 6. 数据模型

```ts
// 设备
type DeviceId = string;            // "127.0.0.1:2008" 或 "ssh:host:port"
type ViewKind = 'user' | 'system' | 'interface' | 'vlan' | 'ospf' | 'acl' | 'other';

interface Device {
  id: DeviceId;
  port: number;
  name: string;                    // 用户别名，默认取设备型号或端口
  connected: boolean;
  model?: string;                  // 由 display version 解析
  vrpVersion?: string;
  view?: ViewKind;
  encoding: 'utf8' | 'gbk';
  lastSeenAt: number;
}

// 会话消息树（JSONL 每行一个）
interface SessionNode {
  id: string;
  parentId: string | null;         // null = 根
  role: 'user' | 'assistant' | 'tool';
  content: string;
  toolCall?: {
    callId: string;
    name: string;
    args: unknown;
    result?: unknown;
    ok?: boolean;
    ms?: number;
  };
  createdAt: number;
}

// 配置快照元数据（正文按设备分目录存 .txt）
interface SnapshotMeta {
  id: string;
  deviceId: DeviceId;
  label: string;
  sizeBytes: number;
  hashShort: string;
  createdAt: number;
  complete: boolean;               // false = 采集被截断，不得作为回滚基线
}

// 拓扑
interface TopologyNode {
  id: DeviceId;
  label: string;
  deviceType: 'router' | 'switch' | 'firewall' | 'host' | 'unknown';
  source: 'project-file' | 'lldp' | 'manual';
  position: { x: number; y: number };
}

interface TopologyEdge {
  id: string;
  from: { deviceId: DeviceId; iface: string };
  to: { deviceId: DeviceId; iface: string };
  source: 'project-file' | 'lldp' | 'manual';
  status?: 'up' | 'down';
}
```

> **`complete` 字段为什么重要**：设备回显超过缓冲上限时，通信层只保留「头一半 + 尾一半，中间丢弃」，
> 而回滚命令是按段 diff 出来的 —— 缺中间段会把「其实存在的段」判成新增 / 删除，
> 回滚既可能漏撤销又可能误撤销，**且它会报成功**（每条命令回显正常），事后无人能发现。
> 因此采集时一旦发生截断或解码问题即写 `complete: false`，回滚时命中该标记直接拒绝，不做半可信回滚。

## 7. 一次任务的完整时序

以「在三台设备上跑通 OSPF」为例：

```
渲染进程          主进程                                     eNSP 设备
   │                │                                            │
   │ agent:run ────▶│                                            │
   │                │ AgentRuntime.run()                         │
   │                │   ├─ 组装上下文（设备列表 + 拓扑 + 会话历史） │
   │                │   └─ 调模型，流式拿回计划                    │
   │ ◀── plan ──────│                                            │
   │                │ tool: scan_devices           ──────────────▶ 端口探测
   │ ◀─ tool_start ──│                                            │
   │ ◀─ tool_end ────│                                            │
   │                │ tool: connect_device(2008)                 │
   │                │   └─ 建连 ────────────────────────────────▶ 读 banner 到首个提示符
   │                │   └─ 主动关分页 screen-length 0 temporary ─▶
   │                │ tool: get_device_context(2008)             │
   │                │   └─ exec("display version") ─────────────▶
   │                │   └─ 状态机读至提示符 → 清洗 → 解析型号     │
   │ ◀─ tool_end ────│                                            │
   │                │ tool: save_config_snapshot(2008)   ← 写操作前置条件
   │                │   └─ exec("display current-configuration") ▶
   │                │   └─ 落库 snapshots                       │
   │                │ tool: apply_config(...)  risk=write        │
   │                │   └─ 闸门判定 → 快照已就绪 → 下发           ▶
   │                │   └─ 逐条读回显，识别 % Unrecognized / Error:│
   │                │   └─ 全部成功 → 进入校验                    │
   │                │ tool: verify_expectation("display ospf peer")
   │                │   └─ 断言 "Full" 出现 ──────────────────▶
   │                │   └─ 不达期望 → 回到模型请求修正（循环上限内）│
   │                │ tool: export_session_report               │
   │ ◀── text ───────│  最终结论 + 变更摘要 + 快照 ID            │
   │ ◀── done ───────│                                            │
```

关键设计点：

- **写操作的前置条件是快照已就绪。** 快照失败则拒绝执行变更，这是硬约束而非提示。
- **每一步都先发 `tool_start` 再发 `tool_end`**，界面因此能实时显示「正在做什么」。
- **校验失败不停机。** 回退给模型请求修正，循环上限后终止并保留全部现场。
- **闸门在循环内挂起**，不是执行后再问。等待期间任务状态为 `awaiting_gate`。

更多运行时细节见 [代理内核](Agent-Runtime)。
