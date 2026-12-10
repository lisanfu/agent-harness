# business/ 架构流转与调试实录

更新日期：2026-12-10

本文是《业务Agent最小底座》的姊妹篇：前者讲"怎么用和怎么扩展"，本文讲三件事——**整体架构与流转的逐行依据、实际调试方法与一次真实会话的完整证据、契约字段的设计思维逻辑**。所有结论均来自对 `business/` 源码的通读与一次真实子进程会话（产物保留在 `sandbox/business/`）。

## 1. 分层架构

这是一套零依赖的 MCP stdio server，核心设计哲学写在 `business/types.ts` 首行注释：**"模型决定做什么，runtime 决定允许怎么做"**。server 本身不调用任何模型，模型（"宿主大脑"）在外部，通过 3 个 MCP 工具驱动一个受控状态机。

```text
┌─────────────────────────────────────────────────────┐
│  宿主大脑（外部 LLM/Agent）                           │
│  读 request → 产 Decision → 提交 case_step            │
└──────────────────────────┬──────────────────────────┘
                           │ MCP JSON-RPC over stdio（stdout 协议 / stderr 日志）
┌──────────────────────────▼──────────────────────────┐
│ server.ts    MCP 协议层：tools/list、参数白名单、      │
│              BusinessError → JSON-RPC 错误码映射       │
├─────────────────────────────────────────────────────┤
│ runtime.ts   核心状态机：run 生命周期、预算、串行队列、 │
│              审计先行、乐观锁刷新、决策分类处理          │
├──────────────────┬──────────────────────────────────┤
│ tools.ts         │ audit.ts                          │
│ ToolRegistry     │ RunJournal 端口：                  │
│ 效果分级 read/   │  JsonlRunJournal（生产：JSONL 审计  │
│ draft/external + │  + 原子写 result.json）             │
│ ApprovalGateway  │  MemoryRunJournal（测试内存账本）    │
├──────────────────┴──────────────────────────────────┤
│ support-tools.ts  5 个业务工具：ticket.get /          │
│              knowledge.search / ticket.draftReply /   │
│              ticket.addNote / ticket.setStatus(外部)   │
├─────────────────────────────────────────────────────┤
│ store.ts       存储端口（TicketStore/KnowledgeStore）  │
│                + InMemory 演示适配器（乐观锁 revision） │
├─────────────────────────────────────────────────────┤
│ main.ts        组装入口：env 配置 → 依赖注入 → 启动     │
│ errors.ts      BusinessError 统一错误契约               │
│ src/mcp/*      复用的协议骨架（runMcpStdio 等）          │
└─────────────────────────────────────────────────────┘
```

各文件职责：

| 文件 | 角色 | 关键点 |
|---|---|---|
| main.ts | composition root | 读 4 个 `BUSINESS_AGENT_*` 环境变量，`assertDedicatedOutputRoot` 强制输出目录不能落在仓库根/`runs/`/源码目录 |
| server.ts | MCP 门面 | 只暴露 `case_start`/`case_step`/`case_status` 三个工具；`rejectUnknown` 白名单拒参；错误码映射（`not_found`→-32002、`denied`→-32000、`invalid_args`/`stale_step`→-32602） |
| runtime.ts | 状态机核心 | 见 §2 流转分析 |
| types.ts | 公共契约 | `BusinessRequest`（server→模型的决策上下文）、`Decision`（模型→server 的一步动作）、4 种返回 `started/stepped/repair_required/finished` |
| tools.ts | 工具注册与执行网关 | `effect` 三级：`read`（只读）/`draft`（可回滚写入）/`external`（对外副作用）；external 必须走 `ApprovalGateway` 一次性 token，且默认 `specs()` 直接隐藏 |
| support-tools.ts | 领域工具实现 | 每个工具自带 `inputSchema`（给模型看）+ `parse`（运行时真实校验），双重防线 |
| store.ts | 存储端口 | `update()` 要求 `expectedRevision`，不匹配抛 `conflict`——乐观并发控制；`toTicketView` 隐藏 `internalNotes` 等内部字段 |
| audit.ts | 证据层 | 只存 canonical JSON + sha256 哈希，不存原始 thought/参数/输出，防泄漏；`finish` 用 tmp+rename 原子写 |
| errors.ts | 错误契约 | 11 个错误码，`outcomeUnknown` 特殊标记贯穿全局 |
| smoke.ts + test/ | 验证层 | 单元测状态机逻辑、冒烟测真实 stdio 接线 |

## 2. 核心流转

### 2.1 会话生命周期

```text
case_start(ticketId)
  ├─ 校验参数 → 活跃 run 数 < maxActiveRuns？
  ├─ tickets.get 确认工单存在
  ├─ 先写 run_started 审计（写不进就拒绝建会话 ★审计先行）
  └─ 返回 { kind:'started', runId, request }
                │
                ▼  模型读 request（ticket 视图 + tools + 预算 + 最近观察）
case_step(runId, expectedStep=N, Decision{thought, call})
  ├─ 入 per-run 串行队列（enqueue）
  ├─ run 已结束？→ 幂等返回 finished 结果
  ├─ expectedStep ≠ run.step？→ 抛 stale_step（防重放/防并发乱序）
  ├─ 预算检查（wall_clock / max_steps）→ 超了直接 finalize
  ├─ parseDecision 失败 → repair_required（★不消耗当前步，可用同 step 重试）
  ├─ call.name === 'finish' → finalize('finish', summary)
  ├─ 写 decision_received 审计（先审计后执行 ★）
  ├─ registry.execute(name, args, ctx)
  │    ├─ 未知工具/参数非法 → invalid_args → repair_required（步不消耗）
  │    ├─ external 工具 → ApprovalGateway 消费一次性 token，无网关/无审批 → denied
  │    └─ Promise.race 工具超时 → outcomeUnknown=true → ★立即停 run，不自动重试
  ├─ 重新 tickets.get 刷新工单视图（读不到 → finalize('store_unavailable')）
  ├─ 写 action_completed 审计（写不进 → finalize('audit_failed')）
  ├─ observation 入 recent（滑动窗口保留最后 8 条），step+1
  └─ 返回 { kind:'stepped', observation, request(下一步) }
                │
                ▼  循环直到 finish / 预算耗尽
finalize → 写 run_finished 审计 + 原子写 result.json
  返回 { kind:'finished', result: BusinessRunResult }
```

### 2.2 三种"非正常"路径的设计意图

- **`repair_required`**：决策格式错/参数错 → 步数不消耗，附带 hint 让模型自我修正后用同一个 expectedStep 重试。这是给模型的"retry 通道"。
- **`stale_step`**：`expectedStep` 必须精确等于当前步。网络重试、宿主脚本 bug 导致重复提交时，第二次会打到这个错误或命中幂等的 `finished` 结果——每步至多执行一次动作。
- **`tool_outcome_unknown`**：工具超时意味着"动作可能已发生但没收到回执"，此时最安全的做法是停止整个 run 交给人（`status:'interrupted'`），而不是猜测或重试。这是整个底座里最重要的可靠性决策。

### 2.3 停止状态映射（runtime.ts `finalize`）

| stopReason | status | 含义 |
|---|---|---|
| `finish` | `finished` | 模型主动收手，正常 |
| `max_steps` / `wall_clock` | `stopped` | 预算耗尽，结果仍确定 |
| `tool_outcome_unknown` / `audit_failed` / `store_unavailable` | `interrupted` | 状态不确定，需人工介入 |

### 2.4 并发与隔离模型

- **run 内串行**：`enqueue()` 把每个 run 的所有操作（step/status）串在一条 promise 链上，同 run 不可能并行执行两个动作。
- **run 间并行但限流**：`maxActiveRuns`（默认 8）封顶。
- **进程内态**：run 只存在于当前 server 进程内存（`Map<runId, RunEntry>`），进程重启即失。持久的是磁盘上的审计/结果，不是会话状态。

### 2.5 安全边界（默认拒绝）

1. 外部写入工具（`ticket.setStatus`）在 `registry.specs(includeExternal=false)` 就被隐藏——除非 runtime 配置了 `approval` 网关；
2. 即使可见，执行时还要 `ApprovalGateway.authorizeAndConsume` 校验一次性 token——模型说"用户同意了"无效；
3. 模型永远看不到 `internalNotes`（`TicketView` 与 `TicketRecord` 分离）；
4. 审计不落原始内容，只落 sha256，smoke 里专门断言审计文件不含草稿原文。

## 3. 调试方法

### 3.1 跑现成的验证链（由快到慢）

```bash
cd agent-harness   # 需要 Node >= 22.18（原生 TS）

npm run test:business     # 单元级：直接 new BusinessRuntime，测状态机逻辑（无进程/协议）
npm run business:smoke    # 端到端：spawn 子进程，走真实 MCP stdio，验证协议+业务+审计
npm run verify:business   # 两者都跑（CI 用的就是这条）
```

改 runtime/tools 逻辑 → 先跑 `test:business`（毫秒级反馈）；改 server/协议/入口 → 必须跑 `business:smoke`。smoke 失败信息里会自动附带子进程 stderr（`超时；stderr=...`），这是最快的协议层线索。

### 3.2 手工驱动 MCP 协议

server 是纯 stdio JSON-RPC，一行一条。协议层确认：每个请求在 `params._meta` 带 `io.modelcontextprotocol/protocolVersion: '2026-07-28'`（及 clientCapabilities、clientInfo）即可，无需事先 `initialize` 握手。

```bash
node business/main.ts <<'EOF' 2>/tmp/biz-stderr.log
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"case_start","arguments":{"ticketId":"T-1001","maxSteps":5},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{},"io.modelcontextprotocol/clientInfo":{"name":"dbg","version":"1"}}}}
EOF
```

拿到 `runId` 后逐个提交 `case_step` 复现问题决策序列。注意 `case_step.runId` 有严格 UUID 正则（server.ts 的 `RUN_ID_SCHEMA`），手工编 id 会先被协议层挡掉。多步会话推荐直接用驱动脚本 `sandbox/dbg-session.mjs`（见 §4）。

### 3.3 看磁盘证据（每步的"黑匣子"）

run 的输出落在 `BUSINESS_AGENT_OUT`（默认 `sandbox/business/`）下的 `<runId>/`：

```bash
# 审计事件流：run_started → decision_received → action_completed → run_finished
cat sandbox/business/biz-*/audit.jsonl | jq -c '{type,step,tool,ok,errorCode,durationMs}'

# 局末结果：status/stopReason/outcomeCertain/stepCount
cat sandbox/business/biz-*/result.json | jq .
```

排障套路：

- 卡在 `repair_required` → audit 里对应 step 有 `repair_required` 事件 + errorCode，对照返回的 `hint`；
- run 突然 `interrupted` → 看 stopReason：`tool_outcome_unknown` 查工具耗时是否超 `BUSINESS_AGENT_TOOL_TIMEOUT_MS`；`audit_failed` 查输出目录权限/磁盘；
- `stale_step` 频繁出现 → 是宿主侧脚本 step 计数 bug，不是 server 问题；
- 怀疑数据被并发改写 → 对比 audit 中 `ticketRevision` 字段与 store 实际 revision。

### 3.4 用环境变量压缩调试回路

```bash
BUSINESS_AGENT_OUT=/tmp/biz-dbg \          # 专用输出目录（不能指仓库根或 runs/）
BUSINESS_AGENT_MAX_STEPS=3 \               # 快速触发 max_steps 路径
BUSINESS_AGENT_MAX_WALL_MS=1000 \          # 快速触发 wall_clock 路径
BUSINESS_AGENT_TOOL_TIMEOUT_MS=50 \        # 快速触发 outcome_unknown 路径
node business/main.ts
```

四条停止路径都可以用配置确定性复现，不用真等 5 分钟。

### 3.5 单元级调试（runtime 逻辑）

runtime 的依赖全部可注入（`now`、`makeId`、`journalFactory`、`tools`、`approval`），`business/test/runtime.test.ts` 已示范：

- 注入假时钟 `now` 测预算逻辑，不需要 sleep；
- 注入会抛错的 `journalFactory` 测"审计不可用 → 拒绝建会话 / audit_failed"分支；
- 注入 `MemoryRunJournal` 后直接断言 `journal.events` 数组核对事件顺序。

调试新分支时照抄 `setup()` 模式，可用 `--test-name-pattern` 过滤：

```bash
node --test --test-name-pattern="冲突" business/test/runtime.test.ts
```

### 3.6 断点调试

```bash
node --inspect-brk business/main.ts        # 另开终端 chrome://inspect 附加后 F8 恢复
```

两个注意点：

1. `-brk` 会把进程冻结在第 1 行直到调试器附加，终端"没反应"是设计行为不是卡死；
2. stdout 被协议占用，**给 server 加日志必须走 `options.log`/stderr**，`console.log` 会直接破坏 JSON-RPC 流——这是本项目最容易踩的调试坑。

断点最好打的位置：`runtime.ts` `step()` 里 failure 分类区间（约 249-276 行）。更省事的替代：`node --inspect-brk --test business/test/runtime.test.ts`，进程内直调，不必走协议层。

## 4. 真实会话执行实录（2026-12-10）

用 `sandbox/dbg-session.mjs`（spawn 真实子进程，按 smoke.ts 同款协议）驱动完整会话：`case_start → case_step×3（knowledge.search → ticket.draftReply → finish）→ case_status`。

### 4.1 会话结果与架构验证点

| 步骤 | 返回 | 验证到的机制 |
|---|---|---|
| `case_start(T-1001)` | `kind:started`，step=1 | ticket 视图无 `internalNotes`（视图脱敏生效）；可见工具只有 `read/draft` 5 个，external 的 `ticket.setStatus` 未出现（无审批网关即隐藏） |
| step1 `knowledge.search` | `stepped`，命中 KB-REFUND-01 | 只读工具不改动工单，revision 仍为 1；`recentObservations` 累积 1 条 |
| step2 `ticket.draftReply` | `stepped`，revision 1→2 | 乐观锁写入成功，request.ticket 实时刷新 |
| step3 `finish` | `finished`，`stopReason:finish`，`stepCount:2` | finish 本身不算动作步，故 stepCount=2 而非 3 |
| 结束时 `case_status` | 幂等返回同一个 finished 结果 | run 已定局，重放安全 |

### 4.2 audit.jsonl 事件流（6 条）

```text
run_started        step=0  ticketRevision=1  maxSteps=5  maxWallMs=300000
decision_received  step=1  tool=knowledge.search   argsSha256=b2eace…  thoughtSha256=47d80d…
action_completed   step=1  tool=knowledge.search   ok=true  durationMs=1  outputBytes=248
decision_received  step=2  tool=ticket.draftReply  argsSha256=9c3ccc…  thoughtSha256=b70f05…
action_completed   step=2  tool=ticket.draftReply  ok=true  durationMs=1  outputBytes=394  ticketRevision=2
run_finished       step=3  stopReason=finish  outcomeCertain=true  ticketRevision=2
```

事件流印证三条设计纪律：

1. **审计先行**：step1/2 都是 `decision_received`（决策落盘）在前、`action_completed` 在后——决策写入失败动作根本不会执行；
2. **只存哈希不存内容**：thought 原文、草稿全文都不在审计里，只有 `argsSha256/thoughtSha256/outputSha256`（对应 smoke.ts 中 `assert.doesNotMatch(audit, /仓库签收并验收后|fixture：/)` 那条断言）；
3. **revision 轨迹可追溯**：`ticketRevision` 从 1→2 的变化点落在 step2 的 `action_completed` 上，与 result.json 局末状态一致。

### 4.3 排障问答：终端里看到的 Parse error 是什么意思

手工交互时若粘贴的长 JSON 被剪贴板/渲染带入真换行，server 会收到碎片行并逐行报错——这是**容错证明，不是崩溃**：

| 错误 | 含义 |
|---|---|
| `{"code":-32700,"message":"Parse error"}` | 这一行输入连 JSON 都不是（如裸的 `T-1001`） |
| `{"code":-32600,"message":"Invalid Request"}` | 是合法 JSON（如 `1`）但不是合法的 JSON-RPC 请求对象 |
| `"id":null` | JSON-RPC 规范：请求残缺到无法识别 id 时回 `id:null` |

对策：粘贴前确认是一整行；或把请求写入 ndjson 文件用 `( cat req.ndjson; cat ) | node business/main.ts` 喂；多步会话（依赖运行期随机 runId）直接用 `sandbox/dbg-session.mjs`。坏输入不会污染状态机，也不产生任何审计目录。

## 5. 契约字段的设计思维逻辑

`types.ts` 里的字段不是"一开始规划好的"，而是被场景逼出来的——**每个字段背后都站着一个具体的事故场景**。可复用的五步流水线：

### 5.1 第一步：先定最笨的闭环，把"必须传递的话"原样抄下来

假设你就是外部模型，隔着管道操控工单系统，完成"读→写→收手"最小闭环必然发生的对话，逐条翻译成结构体：

| 对话 | 落成的类型 |
|---|---|
| "现在的情况+能做什么+还剩多少" | `BusinessRequest`（ticket、tools、step/maxSteps/remainingMs、recentObservations、system/messages） |
| "我想做 X，因为 Y" | `Decision`（thought + call） |
| "搜到了什么，成功没" | `Observation`（ok、output、error） |
| "单子最终啥结局" | `BusinessRunResult`（status、stopReason、finishSummary） |
| 五问五答的四种阶段 | `started / stepped / repair_required / finished` |

到这一步只是"能跑"，剩下的字段全是第二步加出来的。

### 5.2 第二步：对每个场景问"如果出错/有人撒谎，会怎样"

可靠性字段是故障模式的化石：

| 假想事故 | 逼出来的字段/机制 |
|---|---|
| 模型网络重试，同一步提交两次，草稿写了两遍 | `expectedStep` 防重放 + `runId` 定位会话 |
| 同事在决策间隙改了工单，模型基于旧数据写入覆盖别人的修改 | `revision` 乐观锁 + `conflict` 错误 |
| 工具执行一半超时，回执丢了——到底写没写进去？不知道 | `outcomeUnknown` 标记 + 停机交人工（`tool_outcome_unknown`） |
| 模型陷入死循环，无限调工具烧钱 | `maxSteps` / `maxWallMs` / `remainingMs` |
| 模型自作主张给客户发消息/关单 | `effect` 三级分级 + `ApprovalGateway` 一次性 token |
| 事后要追责但日志不该存客户隐私 | `argsSha256/thoughtSha256`（可验证但不可读） |
| 审计写失败但动作照样执行 → "无账可查"的副作用 | 审计先行顺序本身（runtime.ts L207-211） |

检验方法一句话：**把某个字段删掉，能不能构造出一个让系统变傻/变危险的具体剧本？能，它就是必要的；不能，它就是过度设计。**

### 5.3 第三步：对每个数据结构问"模型需要知道 vs 系统必须自己攥着"

`TicketRecord` 与 `TicketView` 分成两个类型的原因是一条信息边界：模型缺了某字段还能正确决策吗（最小充分）？看了某字段可能被带偏/泄密吗（最小暴露）？同理 `run.queue`、`deadlineAt` 留在私有 `RunEntry`，绝不进 request。

### 5.4 第四步：字段定了，再倒推"谁能生产这个字段"

铁律：**凡是可能诱发行动的输入，只能由 server 产生，不能信模型转述。**

- `request.tools` 里有什么模型才能调什么，清单由 server 拼（external 默认过滤）；
- 模型说"用户已同意"没用，`approvalToken` 必须经 `ApprovalGateway.authorizeAndConsume` 原子校验；
- 模型报的 `expectedRevision` 只是"它的声明"，真裁决在 store 层比对。

这就是"模型决定做什么，runtime 决定允许怎么做"的展开——字段归属 = 权力归属。

### 5.5 第五步：换到自己的业务，重复流水线

以"运维变更 Agent"为例：最小闭环对话（开变更单→看状态和操作→执行→收尾）直接复用骨架；故障清单换内容——误删库（external 命令必须审批）、执行超时不知结果（outcomeUnknown 停机不重跑）、双人同时操作（锁）、无限重试（预算）；信息边界——密钥、拓扑全图不给模型看。字段名变了，**结构同构——因为危险是同构的**。

### 5.6 总结

思维顺序不是"业务有哪些数据 → 定义哪些字段"，而是：

> 先定"模型和系统之间一步对话最少要说清哪几句话"（闭环），再对每一句追问"说错了/听错了/被骗了会出什么事故"（故障模式），每个堵不住的事故就变成一个字段或一条校验规则。

字段是伤疤，不是装饰。看任何人设计的契约，用"删掉它会出什么事"去问，就能快速读懂他的思维逻辑。

## 6. 从业务到架构：五动作方法论（业务→实现的渔）

§5 讲的是"字段怎么来"，本节把它再往前推一层：**拿到一个陌生业务，怎么一步步推出整套架构**。核心命题：

> Agent 架构 = 让一个概率性引擎（模型）去操作一个确定性系统（业务），且不让它把事情搞坏。
>
> 架构不是选出来的，是业务的风险剖面"倒影"出来的。"懂架构"和"懂业务"不是两门课：架构就是业务规则的机器执行版。

### 6.1 动作 1：列出业务全部"动词"，按 可逆性 × 影响面 分级

不要先想"要哪些工具"，先列"这个业务里一个人能做的所有动作"，逐个打两个标签：

```text
                影响面小 ────────────► 影响面大
可逆      │   改备注、打标签          存草稿
不可逆    │   内部标记已读            给客户发消息、关单、退款
```

`support-tools.ts` 的 `effect: read/draft/external` 三级就是这个矩阵的离散化。分级结果直接决定关卡数：可逆的放行、不可逆的拦。这不是技术偏好，是业务里"主管审批流程"的机器翻译。

### 6.2 动作 2：列出业务全部"名词"（状态对象），问三个问题

1. 它有几种状态？允许哪些迁移？（工单 open → pending_customer → resolved，即状态机）
2. 谁会同时碰它？（客服 A、客服 B、客户、系统任务——并发者越多，锁越重）
3. 模型看它时需要看全部吗？（`internalNotes` 的存在 → `TicketView` 的诞生）

`revision` 字段为什么存在？因为第 2 问的答案是"多人同时改一张单"。如果业务里只有模型动工单，`expectedRevision` 整个机制都可以删——这就是"架构随业务变"的最直观证据。

### 6.3 动作 3：数"决策的代价"，代价决定预算和熔断

- 一次错误动作损失多少钱/信任？
- 模型跑飞最坏会怎样？（无限调接口 → 打爆下游）
- 多久必须给结果？（客服 SLA 小时级 → `maxWallMs=300s` 够用；实时风控要砍到秒级）

`maxSteps/remainingMs/toolTimeoutMs` 三层预算的数字全是业务给的，不是技术拍的。

### 6.4 动作 4：找出业务里的"人"，人决定 HITL 的位置

现实业务每个危险动作前都站着一个人（主管审批、财务复核），Agent 架构里这些位置一个不能少，只是换成 token/审批网关表达：

```text
业务现实：客服想关单 → 点"申请关闭" → 主管审批同意 → 关单
底座翻译：模型想 setStatus → 提交带 approvalToken 的 Decision → ApprovalGateway 校验消费 → 关单
```

捷径：**去业务系统里看权限模型和审批流配置——"需要二级审批的操作清单"就是 Agent 里 `effect='external'` 的清单。** 业务系统已经替你回答了一半架构问题。

### 6.5 动作 5：做"故障演习"，每个场景变成一个校验字段

§5.2 那张"假想事故 → 机制"表就是这一步的产物。做完五步，types.ts 不用"设计"——它是五步清单的直接誊写。

### 6.6 反向验证：换个业务，看架构哪里必须变形

**例 1：内部知识问答 Bot（只读业务）**
- 删：`draft/external` 分级、ApprovalGateway、revision 乐观锁（没人写数据）
- 留：预算（防无限检索烧钱）、审计
- 结论：底座里的写保护组件全部是为"写"这个业务事实服务的

**例 2：自动下单采购 Agent（不可逆写为主）**
- 留：effect 分级、审批、审计
- 加：幂等键（超时必须能对账"到底下没下"）、金额维度预算、大额双人复核
- 改：`interrupted` 后不是"交人工"三个字，而是触发正式待办工单
- 结论："钱不可逆"比"客服回复可逆"危险一个量级，架构就必须重一个量级

**例 3：代码修复 Agent（长任务、环境副作用）**
- 加：checkpoint/回滚（git 就是它的 revision）、沙箱隔离（它的 external 边界）
- 改：预算从"步数"变成 token 和机器时长

规律：**每个架构组件都对应业务里的一个"事实"。组件对不上业务事实 = 过度设计；业务事实没有组件兜着 = 事故敞口。**

### 6.7 日常练法

1. 练业务感：接触任何业务系统专门看三样——状态字段枚举（状态机）、权限点列表（危险动作清单）、审批流配置（HITL 位置）。抄下来就是工具分级表原稿。
2. 练架构感：读任何契约做 §5.2 游戏——"删掉这个字段会出什么事故"，猜不出的字段就是还没懂的业务。
3. 顺序：PRD 到手先花半小时写"这个 Agent 最可能把公司害成什么样"清单，它直接决定工具分级、预算、审批、审计四张表，剩下的是誊写。

> 懂业务 = 知道它的动词分级、名词状态机、决策代价和人的位置；懂架构 = 把这四样翻译成字段和关卡。让架构符合业务，就是保证每个组件都能在业务里找到它替谁挡事故——找不到的删掉，找不到的缺口补上。

## 7. 一句话总览

main 组装 → server 收口协议 → runtime 推进状态机 → tools 分级放行 → store 管数据一致性 → audit 留证据。模型的每一次"我想做 X"，都必须依次通过步序、预算、格式、审批、超时、审计六道检查才变成现实；通不过的最好的结局是"这一步重来"，最坏但最安全的结局是"整局停下等人"。调试时优先信任两层证据：`test:business` 的逻辑正确性 + `sandbox/business/<runId>/audit.jsonl` 的逐步行踪。
