# 开发与构建

## 1. 常用命令

| 目的 | 命令 | 说明 |
|---|---|---|
| 开发（HMR） | `npm run dev` | electron-vite dev |
| 类型检查 | `npm run typecheck` | **node / web / tests 三套** tsconfig |
| 单元测试 | `npm test` | 先打测试包，不需要 Electron、不需要 eNSP |
| 重新打包 | `npm run build` | `electron-vite build`，产出 `out/` |
| 检查 + 打包 | `npm run verify` | typecheck + 文档路径校验 + build |
| 便携版单 exe | `npm run dist` | electron-builder（耗时较久） |
| 启动应用 | `start.cmd` / `start.exe` | 加载 `out/` 产物并注册任务栏图标 |
| 文档路径校验 | `python tools/check-doc-paths.py` | 改过文档后跑一次 |

## 2. 改完代码必须「重新打包 + 重启应用」

### 2.1 为什么

- `start.cmd` / `start.exe` / 任务栏快捷方式加载的**永远是 `out/` 的构建产物，不是 `src/`**
- `out/` 只在执行 `npm run build` 时刷新
- 因此「`tsc` 过 + 单测全绿」只证明**代码正确**，不证明**跑起来的应用是新代码**

只改源码不重新打包 → 启动的应用还是旧行为，任何「明明改了却没生效 / 现象没变」的排查结论都是假的。

### 2.2 完整验证闭环

```powershell
# 1) 类型检查
npm run typecheck

# 2) 全部单元测试
npm test

# 3) 重新打包  ← 漏了这步，后面全白做
npm run build

# 4) 关掉已在运行的窗口，再重启应用
taskkill /IM electron.exe /F
start.cmd
```

**第 4 步不能省**：主进程有**单实例锁** —— 第二次启动只会**唤起已有窗口**，不会开新窗口。
也就是说**旧实例不退出，新代码永远不会被加载**。

> Windows 上执行注意：PowerShell 5.1 **不支持 `&&` / `||` 串联**，用 `;` 顺序执行；
> 路径含空格要加双引号；**不要用 heredoc**。

### 2.3 各层改动在 dev 模式下如何生效

| 改动位置 | `npm run dev` 下 | 用 `out/` 产物运行 |
|---|---|---|
| `src/renderer/**` | HMR 自动生效 | **必须 `npm run build`** |
| `src/main/**` | 自动重建 → **整个 Electron 重启** | **必须 `npm run build`** |
| `src/preload/**` | 自动重建 → 只做渲染进程 full-reload（**不重启主进程**） | **必须 `npm run build`** |
| `src/shared/**` | 两端共用 → 一般需手动重启应用确认 | **必须 `npm run build`** |
| `tests/**` | 与运行无关，`npm test` 会先重打测试包 | 同左 |
| `package.json` / `electron.vite.config.ts` | **必须完全重启 dev** | **必须 `npm run build`** |

> **preload 的坑**：dev 下 preload 改动只触发页面重载，主进程侧代码与已建立的状态仍是旧的。
> 凡是「IPC 通道 / preload 暴露的 API」这类要两端同时对齐的改动，**一律完整重启应用**再验证。

## 3. 加东西时的同步清单（漏一处 = 静默失效）

| 改动 | 需要同步的位置 |
|---|---|
| **加设置项**（5 处） | ① 共享类型里的 `Settings` ② 同文件的 `DEFAULT_SETTINGS` ③ 主进程设置的深度合并 ④ IPC 设置白名单 ⑤ 设置弹窗表单。新增**分区**还要补导航分组、页签元数据与渲染分支 |
| **加 IPC 通道**（5 处） | ① 通道常量 ② 对应域的处理器 ③ 处理器注册入口 ④ preload ⑤ 共享 API 类型。有单测做**双向对账** |
| **删源码模块**（3 处） | ① 测试入口的 re-export 清单 ② 对应用例 ③ 源码里的引用注释。两套主 tsconfig 的 `include` 都不含 `tests/`，只有打测试包时才会暴露 |
| **改文档里的路径** | 跑 `python tools/check-doc-paths.py` |

## 4. 测试体系

| 层次 | 内容 |
|---|---|
| 单元测试 | 状态机 / 清洗 / 错误识别 / 拓扑解析 / 会话树 / 任务计划 / 验证解析 / 落盘与安全管道 |
| 通信层集成 | Mock VRP 设备与 Mock SSH 设备，覆盖分页 / 编码 / 兜底 / 并发 / 断线 |
| 端到端 | MCP 端到端、配置链路、工程文件解析 |

- **测试不需要 Electron，也不需要 eNSP** —— 通信层行为由可编程 Mock 设备覆盖。
- `tests/harness/` 负责把被测源码打包成单测可加载的产物；**改完 `src/**` 必须先重打测试包**，
  否则测的是旧代码。
- `tsconfig.tests.json` 也是门禁的一部分 —— 它专门覆盖测试入口，
  否则「删了源码模块却漏改 harness」这类问题只能等跑测试时才炸。

```bash
npm test                       # 等价于下面两步
node tests/harness/bundle.mjs
node --test "tests/unit/*.test.mjs"
```

用例数不写死在文档里（历史上写死过一次，很快就过期）。跑 `npm test` 看末尾的 `# pass`，
或数一下 `tests/unit/*.test.mjs` 的文件数。

## 5. 硬约束与陷阱

这些是「会真炸」的条目，写在这里避免重复踩：

| 约束 | 说明 |
|---|---|
| **工具 schema 的根必须是 `object`** | 根写成 `anyOf` 会让**每个请求都 400**，整个会话不可用（详见 [工具参考](Tools) 第 6.1 节） |
| **快照 `complete !== true` 不得作为回滚基线** | 采集被截断 → 回滚必须拒绝，返回 `SNAPSHOT_INCOMPLETE` |
| **设备确认提示的唯一应答入口** | 通信层见提示即挂起；别在别处抢答 |
| **并发资格靠工具自己声明** | `risk: 'read'` 不等于可以并发。规则：只有连续的一段只读调用并行，**任何写操作都是屏障** |
| **压缩的「轮」按一次模型往返切** | 按 user 消息切轮会永远只算出 1 轮，导致压缩在最需要它的长实验场景下完全失效 |
| **真实 token 用量 = `input + cacheRead + cacheWrite`** | 只读 `input` 会在长会话里严重低估，压缩永远不触发 |
| **摘要式压缩必须先摘要、后修剪** | 顺序反了，原文已换成占位符，摘要就无从下手 |
| **计划模式是硬约束，不是提示词** | 非只读工具在处理前被拒绝，提示词块只负责说清「该产出什么」 |
| **`risk` 是工具级声明，挡不住参数级命令** | 把参数拼进设备命令的工具，内部必须保持危险分类 + 只读校验双校验 |
| **单实例锁是硬约束** | 多实例会互相覆盖持久化数据；代价是 dev 与产物模式不能并存 |
| **正则常量带 `g` 不要导出** | 跨模块共享 `lastIndex` 会静默失配 |
| **删 CSS 类前全仓检索** | 类型检查查不出 CSS 类引用 |
| **编码** | 写含中文的文件后**必须校验编码**；`.ps1` 需 UTF-8 with BOM；`.cmd` 需 GBK + CRLF |
| **`.mjs` 里不能写 TS 的非空断言** | 测试文件是原生 JS |
| **打包主进程与测试打包容器的外部依赖清单要一致** | CJS 动态 `require` 打进 ESM 会炸 |

## 6. 开发约定

- 所有源文件使用 UTF-8 编码
- 行尾由 `.gitattributes` 统一（源码 LF）；Windows 脚本例外：`.cmd` 需 GBK + CRLF，`.ps1` 需 UTF-8 with BOM（PowerShell 5.1 会把无 BOM 的中文当 GBK 误读）
- **交付节奏**：抽象接口 → real / mock 双实现 → bridge / preload 封装 → 测试 → 文档更新
- 改代码同时补对应用例
- 敏感信息（LLM 密钥、设备密码）仅存于本机应用数据目录，**不入库、不上传**

## 7. 提交前自查

```text
□ npm run typecheck               三套 tsconfig 均无错误
□ npm test                        全绿
□ npm run build                   通过，产物三查：
                                    · out/renderer/assets/ 非空
                                    · index.html 引用的哈希与实际文件名一致
                                    · 各段产物 node --check 通过
□ 改过文档 → python tools/check-doc-paths.py
□ 启动应用人工过一遍（先彻底退出旧实例）
```

> 构建产物三查不是形式主义：`file://` 下引用哈希对不上就是**黑屏**，而构建本身会报成功。
