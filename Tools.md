# 工具参考

工具定义是**唯一真相源**：同一份 TypeBox schema 同时喂给进程内代理与对外 MCP 出口。
这从根上避免了「Web 接口与 MCP 两份逻辑各写一遍」的问题。

当前共 **52 个内置工具**（外部 MCP 工具在运行期动态并入，不计入该数）。

## 1. 设计原则

1. **粒度对代理友好，而不是对人类友好。** 人不介意多点几次，代理介意多轮往返。因此提供 `get_device_context` 这类「一次拿全」的聚合工具，而不是让代理用 `send_command` 反复试探 —— 每一次往返都是 token 与延迟。
2. **读写分离。** 只读命令与配置变更是两类工具，走两套权限路径，不共用一个入口。
3. **token 预算可控。** 全部工具 schema 序列化后控制在约 4000 token 以内（含描述）。超出就说明工具切得太碎，应合并。
4. **返回格式统一。** 所有工具返回同一个 envelope，代理不必为每个工具记不同形状。
5. **风险显式声明。** 每个工具带 `risk` 与 `scope`，闸门与快照逻辑据此自动决策，不靠硬编码分支。

## 2. 统一返回格式

```ts
interface ToolResult<T = unknown> {
  ok: boolean;
  data?: T;
  error?: {
    code: string;        // 机器可判定，如 'UNRECOGNIZED' / 'NOT_ALLOWED_IN_READ_MODE'
    message: string;     // 人类可读说明
    raw?: string;        // 设备原始回显，用于排错
  };
  meta: {
    ms: number;                              // 耗时
    deviceId?: string;                       // 涉及设备
    settled?: 'prompt' | 'quiet' | 'confirm'; // 回显判定强度（透传自通信层）
  };
}
```

代理看到的就是这个 JSON。`error.code` 是代理做修正决策的依据，`error.raw` 让它在必要时读原文自行判断。

## 3. 风险等级与作用域

```ts
type RiskLevel = 'read' | 'write' | 'danger';
type ToolScope = 'device' | 'local';
```

| `risk` | `scope` | 含义 | 策略 |
|---|---|---|---|
| `read` | `device` | 读设备状态，不改配置 | **自动执行**，无闸门 |
| `read` | `local` | 只改本地数据（别名、拓扑手补、报告落盘） | **自动执行**，无闸门 |
| `write` | `device` | 修改设备配置 | **强制先快照** → 事务下发 → 期望校验 → 失败可回滚 |
| `danger` | `device` | 破坏性操作，不可撤销 | **人工闸门**，等待显式批准 |

> `risk` 描述的是**对设备的侵入性**。本地数据操作不影响设备，故归 `read`，靠 `scope: 'local'` 区分。

## 4. 工具清单

### 4.1 设备发现与连接

| 工具 | 说明 | risk / scope |
|---|---|---|
| `scan_devices` | 扫描 `127.0.0.1:2000–2050`。**host 不进 schema**，从接口层面杜绝被改造成网络扫描器 | read / local |
| `connect_device` | 连接设备，返回型号 / 提示符 / 视图 / 编码 | read / device |
| `list_devices` | 列出已知设备 | read / local |
| `disconnect_device` | 断开设备（仅关会话，不改配置，故不是 write） | read / device |
| `rename_device` | 设备别名 | read / local |
| `ssh_connect` | SSH 连接，认证二选一（密码 / 私钥） | read / device |
| `ssh_list` | 已保存的 SSH 连接元数据（**不返回密码与私钥**） | read / local |
| `register_device` | 注册设备（无 `.topo` 的临时模式），连接并持久化别名 | read / device |
| `auto_discover_devices` | 逐端口建会话并持久化，**失败端口带原因回传**（「扫到 5 个只连上 3 个」必须让代理知道剩下的为什么没连上） | read / device |
| `unregister_device` | 从工作台移除（断会话 + 清别名；设备在 eNSP 里仍在线） | read / device |

> `ssh_connect` 的设备 id 形如 `ssh:host:port`，与 Telnet **共用同一套通信状态机**（提示符 / 分页 / 编码 / 清洗）。
> SSH 传输层不是独立实现：它只把 ssh2 的 shell 通道适配成字节通道，两条通道行为一致是硬约束。

### 4.2 只读交互与视图

| 工具 | 说明 | risk / scope |
|---|---|---|
| `get_device_context` | **一次拿全**设备上下文（型号 / 视图 / 接口 / 关键状态），减少往返 | read / device |
| `run_show_command` | 执行单条只读命令 | read / device |
| `change_view` | 切换设备视图（`quit` / `return` / `system-view` / `interface`…），只发命令不改配置 | read / device |
| `collect_device_diagnostics` | 一台或多台批量跑常用只读取证命令（CPU / 内存 / 接口 / 路由表 / ARP / logbuffer）。**只取证、不判定** —— 判定留给代理 | read / device |
| `save_config_snapshot` | 采集 `display current-configuration` 全文入库 | read / device |
| `list_snapshots` | 快照列表 | read / local |
| `diff_with_snapshot` | 与快照比对，结果是界面上的分色对比卡 | read / device |
| `answer_device_prompt` | **应答设备确认提示的唯一入口**（`[Y/N]` / `(y/n)[n]` 等） | **danger** / device |

> `save_config_snapshot` 的 `risk` 是 `read`（不下发配置），但它**写磁盘**，因此默认不参与并发调度。
> `answer_device_prompt` 之所以是 `danger`：应答破坏性命令的确认提示本身就是破坏性操作。

### 4.3 附件与图片

| 工具 | 说明 | risk / scope |
|---|---|---|
| `read_attachment` | 按行分页读取附件 / 导出文件 / 溢出归档。支持 PDF 与 Office / ODF / RTF 文本抽取 | read / local |
| `read_image` | 读取受管目录里的图片并交给模型（按文件头判真伪，不信扩展名） | read / local，`concurrencySafe`，**不外露给外部 MCP 出口** |

> **可读范围** = 附件归档 + 导出目录（两者同属应用受管目录）。放宽到导出目录的原因很实际：
> 代理导出报告后需要能读回它，否则能力缺失会让代理自己找一条更糟的路。
> 读取路径经 realpath 前后各校验一次，`..` 与软链同样拦截。
>
> `read_image` 不外露给 MCP：它的产物是图片，而「外部客户端那头的模型能不能看图」在这里无法判定，按「未知能力即拒绝」处理。

### 4.4 配置变更

| 工具 | 说明 | risk / scope |
|---|---|---|
| `apply_config` | **核心写工具**：下发变更集 → 逐条读回显 → 识别错误 → 期望校验 | write / device |
| `verify_expectation` | 单独校验某条命令的回显是否符合预期 | read / device |
| `restore_snapshot` | 回滚到快照（按段 diff 生成回退命令集） | write / device |
| `save_configuration` | 保存当前配置到启动配置 | **danger** / device |
| `reset_saved_configuration` | 清空启动配置 | **danger** / device |

`apply_config` 的安全管道（**不可绕过**）：

```
校验参数 → 检查快照已就绪 → 危险命令检查 → 下发 → 逐条读回显识别错误
        → 期望校验 → 写变更记录 →（失败）交给模型修正或回滚
```

**两条硬约束**：

- **写操作的前置条件是快照已就绪。** 快照失败即拒绝下发。
- **`restore_snapshot` 拒绝不完整快照。** 快照 `complete === false`（采集被截断）时直接返回
  `SNAPSHOT_INCOMPLETE`，不做半可信回滚。

`reset_saved_configuration` 为什么单独存在：这条命令既在用户视图、又会弹确认，经 `apply_config` 走要「先撞视图错 → 换写法停在提示 → 再补一次应答」三步。实测清空 15 台被拖成 30 次工具调用，还因路由器提示写法不同出现过假成功。

> `save_configuration` / `reset_saved_configuration` 获批后可以应答**它自己刚触发的那次**提示；
> 应答设备上**已挂起的任意提示**仍然只能走 `answer_device_prompt`。

### 4.5 拓扑

| 工具 | 说明 | risk / scope |
|---|---|---|
| `get_topology` | 读取当前合并拓扑（三层） | read / device |
| `refresh_topology` | 对已连接设备实采 LLDP 邻居重新推导 | read / device |
| `import_topology_file` | 解析 `.topo` 工程或 `.paper` 实验包为 file 层（最权威） | read / local |
| `find_topology_files` | 搜索候选拓扑文件（缺省扫桌面 / 文档 / 下载） | read / local |
| `save_topo_file` | 把当前合并拓扑写回 `.topo`，可顺带拉起 eNSP | write / local |

> `save_topo_file` 的 `path` **必须位于导出目录内**且目标文件不存在 —— 越界 / 同名一律 `BAD_PARAM`，杜绝静默覆盖用户工程。
> 导入侧另有两道体积闸门：原始文件 > 20 MB 直接拒绝；gzip 分支带解压上限，挡住「小文件解出几十 GB」。

### 4.6 验证套件

全部为**只读判定**工具，返回结构化结论而非原始回显（原始回显放 `clean`）：

| 工具 | 关注点 |
|---|---|
| `verify_ping` | 指定设备 ping 目标，判定 reachable / unreachable / unknown（含丢包率与时延） |
| `verify_connectivity` | 批量读接口状态，聚合 up/down 数与明细 |
| `verify_route` | 路由表命中判定（可给网段或裸 IP），或返回路由摘要 |
| `verify_arp` | ARP 表条目数与指定 IP 是否学到 MAC |
| `verify_dhcp` | 是否有 dhcp 配置 + 各地址池网段 / 总量 / 已用 |
| `verify_nat` | NAT 会话 / Easy IP / 端口映射配置判定 |
| `verify_eth_trunk` | Eth-Trunk 聚合组状态与成员端口 |

> 与 `verify_expectation` 的区别：这里判定的是**实验目标是否达成**，后者判定的是**某条命令的回显是否符合预期**。

### 4.7 实验验收

| 工具 | 说明 | risk / scope |
|---|---|---|
| `check_experiment` | 传入整张验收清单，逐项执行只读命令，输出 ✔/✘ + 证据回显 + 失败原因 | read / device |

九类验收项：`ping` / `interface` / `ospf`（邻居 Full）/ `dhcp` / `route` / `arp` / `nat` / `eth_trunk` / `config`（配置含指定子串）。

**判定三态严格区分**：`pass` 达成 / `fail` 未达成（有明确证据）/ `error` 无法判定（设备未连接、命令失败、参数不全）。
「没测出来」绝不谎报成「没达成」。

**刻意不打分**：只给逐项结论与计数，不产出 0~100 之类的分数 —— 分数会诱导只看数字不看失败项，而验收的价值在「哪一项没达成、为什么」。

### 4.8 任务级封装

一次调用完成「生成配置 → 逐台下发 → 校验」，全部复用 `apply_config` 的安全管道，
**不另开一条绕过闸门的路径**：

| 工具 | 说明 | risk / scope |
|---|---|---|
| `execute_task` | 覆盖 `pc_connectivity` / `ospf` / `vlan` / `dhcp` / `static_route` / `rip` / `acl_nat` / `eth_trunk` 八类任务 | write / device |
| `batch_configure` | 多台设备各自一组命令，单台失败不阻断其余 | write / device |
| `rollback_task` | 把一次任务中所有设备的变更**只弹一次确认**后整体回滚 | write / device |

计划生成器是**纯函数**：入参非法（如 `acl_nat` 既无 ACL 也无 Easy IP）时抛错，转成 `BAD_PARAM` 并带上可读原因 —— 绝不把内部错误直接甩给模型。

`execute_task` / `batch_configure` 的结果都带 `snapshots` 字段，**失败设备也带**（失败可能发生在中途、部分命令已生效，其快照同样需要能回收），这是「失败 → 一键回现场」的闭环补全。

### 4.9 实验模板与教学

| 工具 | 说明 | risk / scope |
|---|---|---|
| `list_lab_templates` | 内置模板清单（静态路由互通 / RIP 三路由 / NAT Easy IP / 双链路聚合） | read / local |
| `run_lab_template` | 一句话起整场实验：角色映射 → 逐台下发 → 逐条校验 | write / device |
| `export_lab_guide` | 以当前合并拓扑为骨架生成图文实验手册（Markdown） | read / local |
| `analyze_reference_configs` | 把参考配置按协议归类，抽代表命令与所属设备；分析结果可落盘 | read / local |

> `analyze_reference_configs` 的 `path` 分支**按内容判编码**（UTF-8 严格校验优先、失败回退 GBK）。
> 若硬解 UTF-8，中文 GBK 的实验指导书会整份变成乱码，而模型会照乱码摘要去配真机。

### 4.10 知识库与实验规划

| 工具 | 说明 | risk / scope |
|---|---|---|
| `lookup_vrp_command` | 离线 VRP 命令事实词典（**20 个主题**，每条含语法 / 说明 / 示例 + 易错点）。**防幻觉工具** —— 下发配置前先查证语法与参数 | read / local，`concurrencySafe` |
| `plan_experiment` | 把「拓扑 + 自然语言目标」变成可直接喂给 `execute_task` 的参数包 | read / local，`concurrencySafe` |

**`lookup_vrp_command` 三级检索**：精确（id / 别名）→ 子串 / 正文（取匹配文本**最长**者）→ 未命中返回 `matched: false` + 可用主题清单（**不算工具失败**）。
命中方式由 `matchedBy`（`exact` / `alias` / `content`）回传。

主题覆盖 `ospf` / `vlan` / `l3_switch` / `single_arm` / `dhcp` / `dhcp_relay` / `acl` / `nat` / `static_route` /
`rip` / `route_adv` / `stp` / `vrrp` / `eth_trunk` / `interface` / `ipv6` / `device_mgmt` / `basics` /
`troubleshoot` / `error_ref`。

**`plan_experiment` 治的是「模型自己填参数抄错地址」**（`10.0.1213.0` 是真实翻车案例）：
地址全部**算出来** —— 互联网段 `10.0.AB.x/24` 低侧 `.1` 高侧 `.2`、回环 `X.X.X.X/32`、
主机网段 `192.168.V.0/24` 网关 `.1` 主机 `.10` 起；编号冲突 / 拼接越界 fail-fast 转 `warnings`，
**绝不产出非法网段**。

### 4.11 报错诊断与下发前预检

不是独立工具，而是接在 `apply_config` / `run_show_command` 的返回里，把「一句生硬的设备报错」
变成「可执行的修正线索」。

| 能力 | 挂载点 | 返回字段 |
|---|---|---|
| **失败诊断**（错误码 → 中文释义 / 常见根因 / 可照做的纠正 / 相关主题） | `apply_config` 失败、`run_show_command` 失败 | `error.message` 追加「诊断提示」+ `data.diagnosis` |
| **静态预检**（下发前对命令集做纯本地反模式扫描） | `apply_config`（成功 / 未达期望 / 停在确认提示各分支） | `data.preflight[]` |

- **为什么诊断不合并进错误码**：设备错误码只有 5 个语法类，而同一码下的根因差别很大 ——
  `Wrong parameter` 可能是反掩码写错、也可能是 VLAN ID 越界。实测「只回设备原文」时模型会**照着原样重试同一条命令**；
  带上根因与纠正后才会换方向。
- **为什么预检只提示不拦截**：静态分析看不到设备上已有的配置（`allow-pass` 可能上一批刚配过），
  误拦一次会让正确的变更做不下去。`level: 'warn'` 是确定性问题，`'info'` 是依赖项提示。

规则清单：`fullwidth-char` / `wildcard-vs-mask` / `mask-vs-wildcard` / `rip-classful-network` /
`vlan-id-range` / `trunk-without-allow-pass` / `access-without-default-vlan` /
`dot1q-without-arp-broadcast` / `dhcp-without-enable` / `vlanif-without-vlan` /
`save-in-apply` / `user-view-command-in-system-view`。

> 掩码判定用「形状互斥」而非「见到某个掩码就报」—— 两可值必须放过，否则误报会让告警失去可信度。

### 4.12 报告导出

| 工具 | 说明 | risk / scope |
|---|---|---|
| `list_sessions` | 会话列表（标题 / 时间 / 消息数） | read / local |
| `export_session_report` | 导出会话报告（md / json）到导出目录 | read / local |
| `export_change_report` | 导出**设备配置命令报告**（数据源是变更记录，不是会话树） | read / local |

> 导出后需要看内容时用 `read_attachment` 读回该路径 —— 导出目录在可读根内，所以「导出 → 读回」是一条闭环。

### 4.13 轮内交互

| 工具 | 说明 | risk / scope |
|---|---|---|
| `ask_user_question` | 向用户提问并就地暂停等待 | read / local，**不带** `concurrencySafe` |
| `todo_write` | 维护待办清单（按会话根 ID 分桶） | read / local，**不带** `concurrencySafe` |

这两个工具**在无会话归属的出口**（对外 MCP）会返回 `UNSUPPORTED`，让模型改用「按最合理假设继续 + 在结论里说明」。

## 5. 危险命令清单

命中清单或结构规则的命令一律拦截，进入人工闸门。

**显式清单**（不区分大小写，忽略首尾空白）：

| 命令 | 后果 |
|---|---|
| `reboot` | 设备重启，实验中断 |
| `reset saved-configuration` | 清空启动配置 |
| `reset current-configuration` | 清空当前配置 |
| `erase startup-config` | 清空启动配置 |
| `delete /unreserved` | 永久删除文件，不可恢复 |
| `format` | 格式化存储 |
| `startup saved-configuration` | 篡改启动配置指向 |
| `undo startup saved-configuration` | 移除启动配置指向 |
| `rollback configuration` | 整机配置回退 |
| `save` | 把当前（可能错误的）配置固化为启动配置 |
| `factory-configuration` | 恢复出厂 |

**结构规则**（正则匹配即拦截）：

1. `^\s*undo\s+startup\b` —— 任何涉及启动配置的 undo
2. `^\s*(clear|reset)\s+configuration\b` —— 任何清空性 configuration 操作
3. `^\s*delete\s+.*\s/unreserved\b` —— 永久删除的任意写法
4. `^\s*stop\s+` 类强制终止命令（部分版本存在）
5. `^\s*undo\s+save\b` —— 撤销 `save` 相关配置（缩写形式也要拦）

**闸门交互**：命中后代理的调用被挂起，界面弹出确认框，展示设备、命令全文、后果说明与当前是否有可用快照。
用户批准后继续；拒绝则工具返回 `{ ok: false, error: { code: 'GATE_REJECTED' } }`，代理据此改道。

## 6. 单一真相源 → 双出口

```ts
export const registry: ToolSpec[] = [ /* 52 个工具声明 */ ];

// 出口一：给进程内代理（function calling schema）
export function toLLMTools(): LLMFunction[] { ... }

// 出口二：给对外 MCP 服务
export function toMcpTools(): McpTool[] { ... }
```

两个出口都从同一份 `ToolSpec[]` 生成。

**两份工具集合在装配层就分叉**：

- 进程内代理用 `agentTools()`（内置 + 运行期并入的外部 MCP 工具）
- 对外 MCP 服务用 `builtinTools()`（**恒为**内置表）

对外出口再兜一道底：过滤掉 `risk === 'danger'` 的、`mcp__` 前缀的外部工具名、以及显式标记不外露的
（当前只有 `read_image`）。**外部客户端不应拥有比应用内更强的权限**，也不会重新制造
「外部客户端调外部工具」的自环。

### 6.1 工具 schema 的根必须是 `object`

两个出口都对 schema 的根类型有硬要求 —— OpenAI 兼容端点的函数入参校验只认根 `type: 'object'`，
MCP 的 `inputSchema` 同理。而 `Type.Union([...])` 生成的是 `{ anyOf: [...] }`（没有 type 字段），
这种 schema 会让**整轮请求**被 400 拒绝：

```
schema must be a JSON Schema of 'type': "object", got 'type': null
```

关键在于**它和「本轮是否调用该工具」无关** —— 只要工具在表里，每次发消息都失败，等于整个会话不可用。

因此：内置工具统一用「判别字段 + 各分支字段可选」的 object 根，出口侧再做统一兜底
（外部 MCP 工具的 schema 来自第三方服务器，防不住笔误与不合规输入）。
**一个工具的 schema 不该有能力炸掉整轮对话。**

## 7. token 预算

| 分组 | 来源 |
|---|---|
| 发现与连接（含 SSH、注册模式） | `tools/device.ts` `tools/register.ts` |
| 只读交互 / 视图切换 / 确认应答 / 附件图片 | `tools/command.ts` `tools/image.ts` `tools/attachments.ts` |
| 配置变更 | `tools/config.ts` |
| 拓扑 | `tools/topology.ts` |
| 验证与验收 | `tools/verify.ts` `tools/check.ts` |
| 任务级封装与回滚 | `tools/tasks.ts` `tools/rollback-task.ts` |
| 报告与变更导出 | `tools/sessions.ts` `tools/changes.ts` |
| 教学与备课 | `tools/lab.ts` `tools/lab-template.ts` `tools/reference.ts` `tools/diagnose.ts` |
| 知识库与规划 | `tools/vrp-knowledge.ts` `tools/experiment.ts` |
| 轮内交互 | `tools/interaction.ts` |
| **合计** | **52** |

口径说明：

- 数量以工具注册表的 `TOOLS` 数组为准，有单测与分类表**双向对账**，新增工具漏登记会直接失败。
- **外部 MCP 工具不在静态表里** —— 它们在运行期动态并入，名字形如 `mcp__<服务器>__<工具>`，
  因此「代理实际可用工具数」= 52 + 已连接的外部工具数。
- 工具按版本分期注册，不一次性把全部工具塞给模型（schema 会一直占用上下文）。
