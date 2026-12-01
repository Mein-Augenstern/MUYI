Agent任务规划-Plan-and-Execute、重规划与反思
====

> 定位：agent 系列第 12 篇。[ReAct 与 LangGraph 工程实践](ReAct与LangGraph工程实践.md)讲的是"每轮推一步、调一个工具、看结果再走"的循环；这一篇讲另一类循环形态：先把任务拆成计划再执行。要回答的是：ReAct 有什么毛病、规划器和执行器怎么分工、计划赶不上变化时怎么重规划、规划器怎么知道执行层有哪些工具、反思什么时候有用、什么时候不该规划、规划的质量怎么评。招聘要求里提到规划的岗位占技术专家层的 26%、负责人层的 61%；面试题调研里"Plan-and-Execute 与重规划"有 7 个来源，面经里那道"规划器如果不知道执行层有哪些工具，怎么制定可执行的计划"一直没有成文答案。
>
> **内容来源**：本篇是学习整理篇。来源是 LangChain 的官方博客《Plan-and-Execute agents》（2023-05-10）与 LangGraph 的归档教程；论文 ReWOO、Plan-and-Solve、LLMCompiler、Reflexion、Self-Refine、多智能体失败模式（MAST）、TravelPlanner、PlanBench；Anthropic 的四篇工程文章；Claude Code 的官方文档；OpenAI 的《A practical guide to building agents》；LangSmith 的评测文档。均于 2026-12-01 取数。四点要知道：论文里的数字都是各家在自己基准上的自测，用的模型是 2023 年那一批，只能看方向，不能和今天的模型直接比；LangGraph 那篇 Plan-and-Execute 教程已经归档，旧地址现在重定向到一个叫 `TodoListMiddleware` 的中间件，说明生态本身在从"单独的规划图"转向"给智能体一个待办工具"；旧版 Claude Code 最佳实践里"探索、计划、编码、提交"的原文已被官方重写，没有取到，文中只引现行文档；"整体重规划"和"局部修补"的定量对比没有专门来源。引号里是原文，"怎么答"的小结是本文的归纳。

一、ReAct 的四个毛病
------

规划模式要解决的，就是边想边做会出的四类问题。

**每一步都只看眼前。** LangChain 博客说得很直白：「It requires an LLM call for each tool invocation. The LLM only plans for 1 sub-problem at a time. This may lead to sub-optimal trajectories, since it isn't forced to "reason" about the whole task.」

**历史越滚越长。** 模型接口是无状态的，每等一个工具返回再续写，就得把之前的全部历史重传一遍。ReWOO 论文的计算是输入 token 随步数二次方增长：「input tokens quadratically grow oversize as the number of steps k increases, usually leading to token limit excess, ridiculously high computation, and time expenses.」提示词缓存能让重复的部分便宜，但挡不住历史变长、注意力被稀释，那是[提示词缓存篇](../上下文工程/提示词缓存-让重复的上下文变便宜.md)和[四板斧篇](../上下文工程/Agent上下文工程-注意力预算与四板斧.md)讲的事。

**会漏步骤。** Plan-and-Solve 论文统计了逐步推理在 100 道算术题上的错误：计算错误 7%，漏步错误 12%，语义误解 27%；换成先定计划再按计划执行的提示，漏步错误降到 7%。

**中间结果会把执行带偏。** LLMCompiler 论文点名两类失效：「Common failure cases include repetitive invocation of the same function」，以及「early stopping based on the partial intermediate results」。ReWOO 论文描述的场景更具体：工具 A 失败就去调工具 B，工具 B 也失败又回头调工具 A，「and so on until hitting the token limit」。

所以 LangChain 给出的三条收益是更快、更省、更准：执行单步时不必每步都问大模型；子任务可以交给更小的模型；规划器被迫「explicitly “think through” all the steps required to accomplish the entire task」。

二、Plan-and-Execute：规划器、执行器、重规划器
------

最朴素的定义来自 LangChain 博客。两个部件：规划器让模型「generate a multi-step plan to complete a large task」；执行器拿着用户请求和计划里的一步，调一两个工具把它做完。做完之后，「the agent is called again with a re-planning prompt, letting it decide whether to finish with a response or whether to generate a follow-up plan」。执行器本身常常就是一个 ReAct 智能体——官方的最初实现是「This allows for the executor agent to take in a high level objective (a single step) and figure out which tools to use to accomplish that」。

**大模型规划，小模型执行。** LangGraph 教程把好处列成两条：「1. Explicit long term planning (which even really strong LLMs can struggle with) 2. Ability to use smaller/weaker models for the execution step, only using larger/better models for the planning step」。OpenAI 的指南给了操作顺序：原型期每个任务都用最强的模型建基线，「From there, try swapping in smaller models to see if they still achieve acceptable results.」

**LangGraph 教程里的图长这样。** 状态只有四样：输入、计划、已完成的步骤、最终回复。图是线性的，重规划之后二选一：

```python
workflow.add_edge(START, "planner")
workflow.add_edge("planner", "agent")
workflow.add_edge("agent", "replan")
workflow.add_conditional_edges("replan", should_end, ["agent", END])
```

执行器每轮只取计划的第一步，连同完整计划一起交给一个 ReAct 智能体，结果记进"已完成的步骤"。重规划器的输出被结构化成二选一：要么是一个给用户的回复，要么是一份新的计划——「If you want to respond to user, use Response. If you need to further use tools to get the answer, use Plan.」教程给这次运行设了 `recursion_limit` 为 50，防止无限重规划。

**另外三种形态。** ReWOO 拆得更开：规划器一次产出全部计划，执行者只负责调工具、收集证据，求解器汇总后给答案，论文称之为「step-wise reasoning, tool-calls, and summarization, into three separate modules: Planner, Worker, and Solver」；因为推理和工具解耦，它把大模型的规划能力挪到了小模型上——「offloads reasoning ability from 175B GPT3.5 into 7B LLaMA」——并在 HotpotQA 上报告「5× token efficiency and 4% accuracy improvement」。LLMCompiler 更进一步，让规划器直接输出一张任务依赖图，没有依赖关系的步骤并行执行，报告「latency speedup of up to 3.7×, cost savings of up to 6.7×, and accuracy improvement of up to ~9% compared to ReAct」。Anthropic 把"动态拆任务再委派"这件事叫编排者—执行者工作流：「a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results」，适合子任务数量和内容都事先写不死的事，比如改代码时到底要动几个文件。

| 形态 | 规划几次 | 执行时调不调大模型 | 能否并行 |
|---|---|---|---|
| ReAct | 不规划，每步现想 | 每步都调 | 不能 |
| Plan-and-Execute（LangGraph 教程） | 一次，之后每步重规划 | 每步都调，但可以用小模型 | 不能 |
| ReWOO | 一次 | 调工具这一步不调，求解时调 | 证据之间无依赖时可以 |
| LLMCompiler | 一次，必要时分轮 | 只在规划和汇总时调 | 能，按依赖图调度 |

三、重规划：计划赶不上变化时
------

2023 年的第一版 Plan-and-Execute 只有开局规划，LangChain 当时就把它列为头号待办：「Right now there is one planning step at the start, but then that is never revisited.」后来出现了三种重规划的形态：

**每步重规划，整份覆盖。** LangGraph 教程的做法。重规划器拿到原始目标、原计划和已完成的步骤，输出一份全新的剩余步骤清单替换掉旧计划，提示词的要求是「Only add steps to the plan that still NEED to be done. Do not return previously done steps as part of the plan.」

**分轮编译，到边界再规划。** LLMCompiler 针对的是依赖图事先画不出来的情况——类比程序里的分支，走哪条路要到运行时才知道。它的做法是每轮只在当前可知的范围内生成一张图，规划器遇到「it can no longer proceed with planning before executing the current plan」时就输出一个结束标记，把中间结果交回去重规划。LangGraph 的对应教程里，汇总节点可以带着一段反馈回去，字段说明写的是「Analysis of the previous attempts and recommendations on what needs to be fixed.」

**增量清单，只改状态。** 前两种都是让模型重新写计划，另一种思路是把计划变成一份持久的清单，只允许改条目的状态。Anthropic 做长任务时的功能清单就是这样：初始化的智能体把一句话需求展开成两百多项功能，全部标成未通过；后面干活的智能体每次只做一项，做完把通过标记改成真。提示词写得很重：「It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality.」他们还发现模型更不容易乱改 JSON：「the model is less likely to inappropriately change or overwrite JSON files compared to Markdown files」。LangChain 现在的 `TodoListMiddleware` 是同一个思路，给智能体一个写待办的工具，「This middleware automatically provides agents with a `write_todos` tool and system prompts to guide effective task planning.」

**代价。** LangChain 博客说得干脆：「The major downside of this approach is that it takes a lot more calls.」LLMCompiler 论文补了另一条：规划器会阻塞下游，「which must wait for the Planner output before initiating their processes」，任务多时要靠流式规划来缓解。所以教程才要设递归上限。

四、规划器怎么知道执行层有哪些工具
------

这是面试里追问最多的一问。来源里能看到三种做法，各有代价。

**把工具说明写进规划器的提示词。** ReWOO 的规划器提示词直接列出每个工具的调用语法和用途，计划里每一步后面跟一个占位符，存这一步取回的证据，后面的步骤直接引用前面的占位符；执行者只做替换，不为每一步调模型。代价有两个。一是工具一多就误用：从两个工具加到七个，抽检 20 个退化样本，「17 of the trajectories involve tool misuse」，论文的结论是「unnecessary tools are harmful to ALMs by potentially introducing extraneous contents」。二是计划会对工具的返回做假设，比如假设搜索结果里一定有某人的年龄，论文管这叫错误的预期，返回里没有就全盘落空。

**把工具定义交给规划器，编译成依赖图。** LLMCompiler 要求用户提供工具定义，「including their descriptions and argument specifications」；规划器输出带依赖的任务图，后续任务用占位符引用前序任务的输出；调度它的是一个不依赖大模型的取任务单元，「This can be implemented with a simple fetching and queuing mechanism without a dedicated LLM」。好处是能并行，代价是图必须是规划器一次想清楚的。

**规划器根本不知道工具。** LangGraph 那篇朴素教程里，规划器的提示词只有一段系统指令和用户目标，工具只绑在执行器上，由执行器自己决定怎么把一步自然语言目标映射成工具调用。LangChain 博客点明了这样做的代价：「It still is restricted by serial tool calling and uses an LLM for each task since it doesn't support variable assignment.」

**怎么答（本文的归纳）。** 先说清楚规划器和执行器看到的东西可以不一样，再说出三条路和各自的代价：规划器看得到工具，计划是可执行的，但工具多了会误用、还容易对返回做错误假设；规划器只写目标、由执行器挑工具，灵活，但每一步仍要调模型，而且只能串行；折中的做法是规划器把步骤写成"需要什么信息"而不是"调哪个工具"，工具的映射留给执行器，再用第四节的反思机制在计划走不通时回头。最后补一句：不管哪条路，规划器对世界的假设错了，计划就会错——所以计划要短，重规划要便宜。

五、反思与自我修正：有外部判据才有用
------

反思是另一条改进路径：不改计划的结构，让模型对自己的输出打分再改。

**Reflexion。** 三个角色：执行者产出动作，评估者打分，自我反思模块「generates verbal reinforcement cues to assist the Actor in self-improvement」；反思的文字存进情景记忆，下一轮带着它重试，记忆通常只留一到三条。效果取决于有没有外部的判据。在决策、推理、编程三类任务上分别报告了 22%、20%、11% 的绝对提升，HumanEval 上到了 91%；但把内部测试去掉之后，准确率反而从 60% 掉到 52%，论文的解释是「the agent is unable to determine if the current implementation is correct without unit tests」；在需要大量探索的任务上四轮之后毫无起色。

**Self-Refine。** 同一个模型串行扮演生成、反馈、修订三个角色，七个生成任务上平均提升约 20%。它在没有外部判据的数学题上几乎无效，原因是模型会被看似通顺的推理链骗过去——ChatGPT 对 94% 的样本的反馈是「everything looks good」；失败的案例里，33% 是反馈指错了位置，61% 是反馈给错了改法，只有 6% 是执行反馈时出的错。弱一点的模型直接失效，「either repeated the same output or generated a hallucinated conversation」。

**Anthropic 的实践结论。** 评估器—优化器工作流的适用前提有两条：人说得清怎样算更好，且模型给得出这样的反馈；自主智能体每一步都要从环境拿到真实结果，「such as tool call results or code execution」，在检查点或卡住时可以停下来问人。做长任务应用时，他们发现让干活的智能体自己批改自己太宽容，于是把评估器拆出来：「Separating the agent doing the work from the agent judging it proves to be a strong lever」——独立评估器不是必选项，「It is worth the cost when the task sits beyond what the current model does reliably solo.」

三篇放在一起，结论是一致的：反思有用的前提是有一个模型说服不了的判据——单元测试、环境状态或者一个刻意调得挑剔的独立评估器。这和[验证回路篇](../脚手架设计/Agent验证回路-让智能体自己发现错了.md)讲的是同一件事。

六、真实产品里的规划
------

**Claude Code 的计划模式。** 定位是只研究、不动手：「Plan mode tells Claude to research and propose changes without making them.」读文件、跑只读的探索命令、写出计划，但在用户批准之前不编辑源码。批准前可以按 `Ctrl+G` 在编辑器里直接改计划；还可以设置在批准时清掉规划阶段的上下文。但默认的工作方式并不是先规划再执行，而是三个阶段交替：收集上下文、采取行动、验证结果，「Claude decides what each step requires based on what it learned from the previous step, chaining dozens of actions together and course-correcting along the way」。

**先写规格，再开新会话实现。** 现行的最佳实践文档给的做法是：需求没想清楚时先让模型访谈你——「Interview me until you could write the spec, then write it to SPEC.md.」——然后「start a fresh session to build from it, so the build begins with a clean context and a written definition of done」，实现完再让一个只有读权限的子代理对照规格审查。大范围的机械改动用批处理拆成 5 到 30 个单元，先给你看计划，批准后每个单元各自开一个工作树。

**长任务的两个实验。** 第一个是双智能体：初始化的那个把一句话需求展开成两百多项功能的清单，后面干活的那个「work on only one feature at a time」，每次提交干净的状态留给下一轮。第二个演进成规划、生成、评估三个智能体。规划器被要求只写产品上下文和高层设计，不写细节，理由是「if the planner tried to specify granular technical details upfront and got something wrong, the errors in the spec would cascade into the downstream implementation」。换到更强的模型后，作者去掉了按冲刺拆分的环节，但留下了规划器，因为「Without the planner, the generator under-scoped」。

**OpenAI 指南的做法**在提示词层面：把现有的操作手册拆成小而清晰的步骤，「Make sure every step in your routine corresponds to a specific action or output」，并把缺信息之类的边界情况写成条件分支。

七、什么时候不该规划
------

**环境完全未知。** ReWOO 论文自己举了反例：在一个找物品的环境里，规划器对环境一无所知，只能穷举所有可能通向目标的计划，「fully relying on foreseeable reasoning becomes impractical」，步数退化到和边看边做一样多。

**任务简单。** Anthropic 的建议是找最简单的方案，「This might mean not building agentic systems at all」；OpenAI 的建议是先把单个智能体的能力做满，「often a single agent with tools is sufficient」。

**贵，而且会过时。** Anthropic 的长任务实验里，单智能体 20 分钟、9 美元做完的事，三智能体的完整脚手架花了 6 小时、200 美元，「The harness was over 20x more expensive」。作者的一句话值得记住：「every component in a harness encodes an assumption about what the model can't do on its own」，模型升级后这些假设会很快失效。

**规划器自己会错。** TravelPlanner 这种多约束的规划任务上，GPT-4 的最终通过率只有 0.6%，论文的说法是「even GPT-4 only achieves a success rate of 0.6%」；PlanBench 的结论是包括计划生成在内，「LLM performance falls quite short, even with the SOTA models」。

**分工带来的新失败。** MAST 那篇论文标了 1,642 条多智能体轨迹，归纳出 14 种失败模式，和规划—执行分工直接相关的几种及占比：步骤重复 15.7%，推理与行动不一致 13.2%，没认出任务已经完成 12.4%，不遵守任务规格 11.8%，任务脱轨 7.4%，不遵守角色规定 1.5%。其中一种典型的角色违规，是一个角色没等主管点头就结束了对话；论文里只改了流程、规定必须由主管拍板，成功率就提高了 9.4%。

八、怎么评规划
------

工程上的默认建议是评结果，不评路径。Anthropic 的说法是：有一种常见的本能是去检查智能体有没有按特定顺序调了特定的工具，「We’ve found this approach too rigid and results in overly brittle tests, as agents regularly find valid approaches that eval designers didn’t anticipate」，所以「it's often better to grade what the agent produced, not the path it took」。LangSmith 的轨迹匹配给了四档宽松度，从严格同序到只要求覆盖参考工具集，按需要选。

但排查问题时要分开归因。LLMCompiler 把自己的失败按模块拆开：规划器占 8%，执行器占 64%，最后的汇总占 28%——多数问题不在规划。TravelPlanner 设计了两种模式，一种要边调工具边规划，一种直接把信息喂给模型、只评纯规划能力，两种模式的得分差最大超过 30%。PlanBench 把规划拆成八项子任务，计划生成、计划验证、重规划各算一项。通用的评测集怎么建、裁判怎么校准，见[评测体系篇](Agent评测体系-评测集、裁判校准与上线门禁.md)。

九、和库里其他篇怎么接
------

* [ReAct 与 LangGraph 工程实践](ReAct与LangGraph工程实践.md)是这一篇的对照面：不规划的那条循环怎么落生产；
* [范式全景](Agent范式全景-workflow与agent的边界.md)里的编排者—执行者工作流，就是第二节末尾那种形态；
* [从零手写最小 Agent](从零手写最小Agent-无框架的模型循环.md)先写过循环，再读这一篇，才知道规划器替你省了什么、又添了什么；
* [长任务篇](../脚手架设计/Agent长任务-进度状态与增量交付.md)讲进度文件和功能清单，是第三节"增量清单"那种形态的用户视角；
* [多智能体编排与框架选型](多智能体编排与框架选型.md)讲拆成多个智能体之后的拓扑，第七节末尾的失败模式是它的反面教材。

十、追问链
------

* 为什么要先规划？→ ReAct 每步只看眼前、历史二次方膨胀、会漏步、中间结果会把执行带偏；规划换来更快、更省、更准；
* 规划器和执行器怎么分工？→ 规划器出步骤清单，执行器把一步做成，通常自己就是 ReAct；规划用大模型、执行用小模型是核心收益；
* 重规划怎么做？→ 三种：每步重规划并整份覆盖剩余计划；分轮编译、到可知边界再规划；增量清单只改状态。代价是调用次数变多，要设递归上限；
* 规划器不知道执行层有哪些工具怎么办？→ 三条路：工具写进规划提示词（可执行，但工具多了误用、会对返回做错误假设）；交给规划器编译成依赖图（能并行）；规划器只写目标、执行器挑工具（灵活但串行且每步调模型）；
* 反思什么时候有用？→ 有模型说服不了的外部判据时：单元测试、环境状态、独立评估器；没有判据，模型会说"看起来都对"；
* 什么时候不该规划？→ 环境完全未知、任务简单、成本不允许；脚手架的每个组件都假设了模型做不到什么，模型升级后就过时；
* 怎么评规划？→ 默认评结果不评路径；归因时把规划、执行、汇总分开，多数失败在执行不在规划；
* 规划的质量本身怎么量？→ 用只评规划的模式（信息直接喂给模型）和边调工具边规划的模式对比；约束满足率、交付率这类可以脚本判分。

一句话总结
------

**规划是把"想"和"做"拆开：想的时候看全局、用大模型，做的时候看一步、用小模型；计划赶不上变化就重规划，但要设上限；没有外部判据，反思只是自我安慰。**

面试官视角小结
------

规划这道题，背过名词的人能说出"先规划再执行"，区分度在三个追问上。第一问"规划器怎么知道有哪些工具"，答得出三种做法和各自代价的，是读过论文或踩过坑；只说"把工具列表传给它"的，没想到工具一多就误用、计划会对返回做假设。第二问"什么时候不该用规划"，能说出环境未知、任务简单、脚手架会随模型升级过时的，有判断力；什么都上规划的，没算过成本。第三问"反思为什么常常没用"，说得出模型会给自己的输出打高分、必须有外部判据的，是真正试过。最高的信号是知道边界：论文里的提升数字是 2023 年那批模型的自测，今天的模型未必需要这些；规划器本身会幻觉，计划越细越危险。

> 2026-12 新增（学习整理篇 · 「agent」系列第 12 篇）。
