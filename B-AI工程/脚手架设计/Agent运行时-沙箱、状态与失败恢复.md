Agent运行时-沙箱、状态与失败恢复
====

> 定位：脚手架设计系列第 8 篇。前七篇讲怎么把一个智能体做得好用；这一篇讲把它放到生产上之后，循环之外要管的事：运行时到底是什么、沙箱怎么选、状态怎么存怎么续、工具重试怎样才不重复执行、失败了怎么处理、并发怎么排、出了事怎么回放。招聘要求里把这些统称为 Harness 或 Runtime，字节的岗位原文是「负责长任务运行时、执行沙箱与端到端质量评测底座建设」。
>
> **内容来源**：本篇是学习整理篇。来源是 OpenAI Agents SDK 文档（取自仓库主分支，可能比线上略新）、Claude Code 与 Claude Agent SDK 的官方文档、Anthropic 的工程文章、LangGraph 文档、Google ADK 文档、Linux 内核文档、gVisor 与 Firecracker 文档、E2B 与 Modal 文档、OpenTelemetry 的 GenAI 语义约定，均于 2026-11-29 取数。三点时效要记住：Codex 的沙箱文档取的是 2025-11-19 的历史快照；OpenAI 平台文档与 Anthropic 的 API 文档这次没取到（限流与地区限制），相关处以 SDK 文档为准；"熔断器"在这次取到的来源里都没有出现，文中不做断言。引号里是原文，取舍表和"怎么做"是本文的归纳。

一、运行时是什么：循环归谁管
------

Claude Code 的文档给了一个最直接的定义：模型之外，提供工具、管理模型看到什么的那一层。「Claude Code is the layer around the model that provides the tools and manages the context the model sees. This surrounding layer is what the term agentic harness refers to.」

这一层里最核心的是一个循环。OpenAI Agents SDK 把它写在 `Runner` 里：调模型，模型要交接就换智能体再来一轮，模型要调工具就执行工具、把结果追加进上下文再来一轮；什么时候算结束，规则是「it produces text output with the desired type, and there are no tool calls」，轮数超过 `max_turns` 就抛 `MaxTurnsExceeded`。Claude Agent SDK 跑的是同一个循环，一轮的定义是「Claude produces output, and if it includes tool calls, the SDK executes them and the results feed back to Claude automatically. This happens without yielding control back to your code.」

循环归运行时管，循环周围的事也归它。OpenAI 文档里的说法是「The outer runtime still owns approvals, tracing, handoffs, and tracking the state needed to resume runs.」绕过运行时直接调工具会丢掉一整条流水线：「calling it directly bypasses the tool runtime pipeline, including schema validation, context injection, guardrails, timeouts, failure handling, and tracing.」

把一次运行拆开，运行时在每一步要管的事如下（本文的归纳）：

| 循环里的一步 | 运行时要管的 |
|---|---|
| 调模型 | 超时、重试、预算、错误分类 |
| 执行工具 | 权限、沙箱、并发上限、幂等、报错怎么回填 |
| 结果回填 | 上下文压缩，别把窗口撑爆 |
| 每一步之间 | 存检查点，崩了能续；审批时能暂停 |
| 全程 | 追踪、轨迹落盘、回放 |

各家框架的形态不同，但都是这个循环的变体：LangGraph 是图执行器，每个 super-step 存一份快照；Google ADK 的 Runtime 是 Runner 和执行逻辑之间的事件循环，执行逻辑产出一个事件就暂停，Runner 处理完（含落盘）才恢复。

二、沙箱：模型是不可信的执行决策者
------

**为什么要沙箱。** 智能体的行为不是写死的代码，而是按读到的内容临时生成的，所以读到的内容能影响它做什么——文件、网页、用户输入都可能带着指令。Anthropic 文档的措辞是「their behavior can be influenced by the content they process: files, webpages, or user input. This is sometimes called prompt injection.」沙箱防的是注入之后的那一步：代码在容器里跑，可能去打内核漏洞，所以隔离强度要按这个威胁来选。

**有哪几种手段，各自代价是什么。**

| 手段 | 隔离方式 | 代价 | 谁在用 |
|---|---|---|---|
| 容器 | 共享宿主内核 | 「a kernel vulnerability could allow container escape」 | 托管沙箱的最低档 |
| seccomp、Landlock | 内核原语，限制系统调用和文件、网络权限 | 内核文档明说「System call filtering isn’t a sandbox」，只是缩小暴露面 | Codex 在 Linux 上的做法 |
| gVisor | 用户态的应用内核，系统调用自己实现 | 没重实现的内核特性用不了 | 强度高于容器 |
| Firecracker 微虚机 | 每个沙箱一个内核，靠 hypervisor 隔离 | 要预分配资源、启动一个完整内核 | E2B 等托管沙箱 |
| macOS Seatbelt | 系统自带的 `sandbox-exec` | 只管文件系统，不管网络 | Claude Code、Codex |

两句话帮着取舍。gVisor 对内核原语的批评是「the workload is only one system call away from host compromise」；而虚拟机也不是自动更安全：「VMs aren't automatically "more secure" than alternatives like gVisor. VM security depends heavily on the hypervisor and device emulation code.」WebAssembly 这次只取到一句定位，不足以支持结论。

**具体产品怎么做，能学到三条。**

1. **只沙箱一部分，等于留了一半在外面。** Claude Code 默认只沙箱 Bash 命令：「Built-in file tools, MCP servers, and hooks still run directly on your host.」沙箱运行时或自己起容器，才把整个进程包进去。
2. **文件和网络要一起隔。** Anthropic 的沙箱运行时文档写得很直白：「Without file isolation, a compromised process could exfiltrate SSH keys or other sensitive files. Without network isolation, a process could escape the sandbox and gain unrestricted network access.」网络默认全拒：「An empty allowedDomains list means no network access.」
3. **凭据不要交给智能体。** 推荐做法是在安全边界之外跑一个代理：「The agent sends requests without credentials, the proxy adds them, and forwards the request to its destination.」好处是智能体永远看不到凭据，代理还能做白名单和审计。

还有两个常被忽略的细节。Claude Code 的沙箱默认是 fail-open 的：平台不支持或依赖检查失败时「Claude Code runs commands without sandboxing」，要当安全门用的部署得显式设 `sandbox.failIfUnavailable`。它还留了一个逃生口：沙箱里失败的命令，模型可以带 `dangerouslyDisableSandbox` 重试，在 `bypassPermissions` 模式下不弹窗。权限门也不等于沙箱——Anthropic 文档的原话是「This is a permission gate, not a sandbox.」

三、状态：存什么、存在哪、怎么续
------

循环本身不带状态，状态在外面。三家各有各的存法：

| | 存的是什么 | 存在哪 | 怎么续 |
|---|---|---|---|
| OpenAI Agents SDK 的 Sessions | 对话历史 | SDK 替你管，默认是 `SQLiteSession` | 每次运行前把历史前置到输入 |
| Claude Agent SDK | 会话转录，默认 JSONL | `~/.claude/projects/` | 接 `SessionStore` 才能跨副本续跑 |
| LangGraph | 每个超步一份图状态快照 | checkpointer，生产要接数据库 | 从最近一次成功的超步重启 |

三个要紧的点：

* **会话存的是对话，不是文件系统。** Claude Agent SDK 文档的原话是「Sessions persist the **conversation**, not the filesystem.」文件改动要靠文件检查点，而检查点只覆盖 Write、Edit 这些工具做的改动，用 Bash 改的文件不算。
* **检查点只在步与步之间写。** LangGraph 的 pending writes 机制会把同一步里已经成功的节点结果先落盘，恢复时不重跑这些节点；但步中间崩了，这一步就得从头来。
* **会话标识不是鉴权。** OpenAI 文档说得很清楚：「A session ID selects conversation history; the session ID does not authenticate a user or authorize access to that history.」谁能读到哪段历史，得自己管。

**审批时的暂停和恢复。** 工具声明需要审批，运行就暂停。LangGraph 的做法是存状态、无限等待，`thread_id` 就是游标：「The `thread_id` you choose is effectively your persistent cursor.」恢复时要注意，它不是从那一行接着跑：「the runtime restarts the entire node from the beginning」，中断之前的代码会再执行一遍。OpenAI 的做法是把暂停的运行序列化成 `RunState`，人批准或拒绝后用同一个状态续跑。

四、幂等与重放：所有运行时都是至少一次
------

这是生产上最容易出事的一条。OpenAI 文档把场景写得很具体：「If a tool performs an external action and the process stops before the application stores the updated run state, resuming from the older approved snapshot can execute the tool again.」例子是付款已经完成，快照里却没有记录。LangGraph 说得同样直白：「It does not make external side effects happen exactly once.」，副作用在节点边界之外，「Application code must make those effects idempotent.」

所以幂等是应用的事，不是运行时的事。官方给的做法有三步：

1. 给每个有副作用的逻辑动作分配稳定的幂等键，交给目的地原子去重——「An approval decision or a local completion flag alone cannot make the external action and the saved run state one atomic operation.」
2. 目的地不支持幂等键时，先对账再重试：「A missing result in an ordinary lookup is not proof that retrying is safe」，读可能滞后，前一个请求可能还在跑。
3. 结果确定不了，就记为 unknown，不要自动重放。

"回放"这个词也要当心。LangGraph 的 Replay 是重新执行而不是读缓存：「LLM calls, API requests, and interrupts fire again and may return different results.」

五、失败处理与降级
------

**重试。** 三家的默认值放在一起看：

| | 默认开不开 | 退避 | 对哪些错重试 |
|---|---|---|---|
| OpenAI Agents SDK | 「Retries are runtime-only and opt in.」 | 示例是 0.5 秒起步、倍率 2、带抖动 | 示例只对 408、409、429 和 5xx |
| LangGraph | 开 | 3 次尝试，首次 0.5 秒，倍率 2.0，上限 128 秒，带抖动 | 默认除少数异常外都重试，HTTP 库异常只重试 5xx |
| Claude Code | 开 | 「retries transient failures up to 10 times with exponential backoff」 | 已经流式输出一部分之后的失败不一定重试 |

**超时。** OpenAI SDK 的 `ModelSettings.timeout` 只限单次模型调用的尝试，「It does not limit the full agent run, function-tool execution, or retry backoff.」工具超时默认把超时当成一条结果回给模型，模型据此换办法；要改成直接终止运行，用 `timeout_behavior="raise_exception"`。

**报错即上下文。** 工具崩溃时，默认给模型一条错误说明，让它自己纠正；模型调了不存在的工具，默认抛 `ModelBehaviorError`，也可以改成把错误回给模型再跑一轮。沙箱拦掉的网络请求同理，Claude Code 会把被拒的域名写进命令结果，「so Claude sees what was blocked」。

**预算。** 轮数用 `max_turns` 封顶，花费用 `max_budget_usd` 封顶。Claude Agent SDK 文档的说法是「Setting a budget is a good default for production agents.」两处细节：花费字段只是客户端估算，「not authoritative billing data」；预算只算本次调用自己的花费，恢复会话带来的历史花费不计入。

**分类。** OpenAI SDK 把错误分成模型行为错误和用户、代码错误两类；Claude Code 把运行时错误映射到底层 API 的错误码，`429` 是用量限制，`529` 是过载。熔断器在这次取到的来源里没有出现，通用的重试、幂等、降级做法可以回看 A 轨的[调用外部接口的失败处理](../../A-后端内核/java/开发规范/调用外部接口的失败处理.md)和 C 轨的[应急预案三板斧](../../C-架构/DDD与方法论/方法论/应急预案三板斧-限流降级切流.md)，搬到智能体上的差别只有一条：报错可以回给模型，让它自己纠正，而不是只能向上抛。

六、并发与调度
------

* **一轮里的多个工具调用。** SDK 默认全部一起启动，`max_function_tool_concurrency` 可以设上限。「模型能不能一轮发多个」和「SDK 怎么并发执行」是两个独立的开关。
* **子代理默认在后台。** Claude 的子代理各有独立上下文，可以并发，结果标着 `async_launched`，报告在之后某一轮到达。代价是 token：Anthropic 自家的数据是「agents typically use about 4× more tokens than chat interactions, and multi-agent systems use about 15× more tokens than chats.」
* **并行分支共享状态，但顺序不确定。** ADK 的并行分支不自动共享对话历史，共享会话状态，「the event order is not deterministic」，所以不要让一个分支去读另一个分支还在写的键。
* **无状态循环、有状态会话。** 循环的输入是条目列表或可序列化的状态，会话和检查点在外面；要跨副本续跑，就得把会话放到共享存储里——Serverless、自动扩缩容的工作进程没有共享文件系统，这是接 `SessionStore` 的直接动机。

租户级的并发上限和排队调度，这次取到的来源里没有明确的官方表述，不做断言。

七、可观测与回放
------

**追踪怎么切。** OpenAI SDK 把整次运行包成一个 trace，每次调用一个 span，每轮模型调用一个 span，护栏和交接各自一个 span；同一个会话的多次运行用 `group_id` 关联，「you might use a chat thread ID」。Claude Agent SDK 的粒度类似，工具的 span 还分成等权限和执行两段；子代理的 span 嵌在父代理的工具 span 下，整条委托链是一条 trace。

**通用的命名约定。** OpenTelemetry 的 GenAI 语义约定已经搬到独立仓库，各页的状态都还是 Development。操作名分三种：模型驱动控制流用 `invoke_agent`，应用定义控制流用 `invoke_workflow`，入口既不是智能体也不是工作流就用框架入口的名字。工具执行的 span 叫 `execute_tool {gen_ai.tool.name}`，工具多半由应用代码直接执行，要自己埋点。

**回放。** LangGraph 可以从旧检查点重放，或者改了状态分叉；两者都是「resuming from a prior checkpoint」，检查点之前的节点不重跑。会话转录本身就是审计轨迹，Claude Agent SDK 文档给的动机之一是「Keep transcripts in storage you already govern, with your own retention rules, encryption, and access controls.」

八、和库里其他篇怎么接
------

* [长任务篇](Agent长任务-进度状态与增量交付.md)讲的是用户视角的会话恢复与检查点，这一篇讲的是运行时视角，两篇对照着看；
* [人机协同篇](../agent/Agent人机协同-从头部智能体看审批与权限设计.md)讲权限模式和审批设计，本篇第三节的审批暂停是它在运行时的落点；拒绝规则在 `bypassPermissions` 模式下依然生效，这是那边的结论在这边的印证；
* [身份链与工具安全](../agent/智能体的身份链与工具安全.md)讲凭据为什么不交给模型，本篇的代理注入是同一条原则的部署形态；
* [验证回路](Agent验证回路-让智能体自己发现错了.md)讲怎么让智能体自己发现错误，本篇的"报错即上下文"是把外部错误交给它的通道；
* 追踪与评测的关系见[评测与可观测](../agent/Agent评测与可观测-guards与成本.md)。

九、追问链
------

* 运行时和 Harness 是什么关系？→ 同一个东西的两个名字：模型之外提供工具、管理上下文、跑循环的那一层；招聘要求里两个词都在用；
* 沙箱为什么必要，容器够不够？→ 模型的行为由读到的内容决定，注入之后会执行代码；容器共享宿主内核，内核漏洞就是逃逸，强度更高的有 gVisor 和微虚机；
* 沙箱最常漏的两件事？→ 文件和网络要一起隔；只沙箱 Bash 时，文件工具、MCP、钩子还在宿主上；
* 崩了怎么续？→ 状态在外面：会话、检查点。检查点在步与步之间写，从最近一次成功的步重启；审批时的暂停靠存状态加游标；
* 工具重试会不会重复执行？→ 会，所有运行时都是至少一次。幂等是应用的事：稳定的幂等键、交给目的地原子去重、不确定时先对账再重试；
* 工具报错该抛还是该回给模型？→ 默认回给模型，让它自己纠正；有副作用的错误和预算超限才向上抛；
* 多智能体的代价？→ token 是单智能体的好几倍，Anthropic 自家的数据是单智能体约 4 倍、多智能体约 15 倍于聊天；并行分支共享状态但顺序不确定；
* 追踪怎么切？→ 一次运行一条 trace，一轮模型调用一个 span，工具一个 span；OpenTelemetry 的 GenAI 约定还没稳定，先按它的名字埋点。

一句话总结
------

**循环归运行时管，状态放在外面，副作用是至少一次的——沙箱把文件和网络一起隔、凭据交给边界外的代理、幂等键交给目的地，这三条做到了，智能体才谈得上跑在生产上。**

面试官视角小结
------

运行时这道题，区分度在有没有在生产上被"重复执行"和"续不上"咬过。能说清 Harness 是什么、沙箱有哪几档的，是读过文档；能讲出"审批不等于恰好一次"、说出幂等键该放在目的地、知道回放是重新执行的，是想过失败路径。最高分信号是把后端的老本行接过来：超时、重试、退避、幂等、熔断这些在分布式系统里做过的事，搬到智能体上只多了一条——报错可以回给模型，让它自己纠正。反过来，只说"有沙箱就安全了"的候选人，多半没注意到只沙箱 Bash 时文件工具还在宿主上。

> 2026-11 新增（学习整理篇 · 「脚手架设计」系列第 8 篇）。
