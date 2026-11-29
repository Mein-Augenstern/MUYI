Agent框架与平台选型-LangGraph、各家SDK与低代码平台
====

> 定位：agent 系列第 11 篇。[多智能体编排与框架选型](多智能体编排与框架选型.md)那篇有一张框架决策表，回答"什么时候用哪种拓扑"；这一篇回答面试里更靠前的一问："你用过什么框架，为什么选它，它和别的有什么区别"。逐个过一遍主流框架和平台的定位、积木、许可证，再说清什么时候不该用框架。招聘要求里"熟悉 LangChain 等主流框架"出现在 12% 的专家岗里，字节的一条岗位原文是「熟悉LangChain、扣子、Spring AI等主流框架，能独立完成架构设计、开发及监控调试优化」。
>
> **内容来源**：本篇是学习整理篇。来源是各项目的官方文档和仓库文件（含许可证与版本号），以及 Anthropic 的工程文章《Building effective agents》，均于 2026-11-29 取数。三点要知道：各家的"为什么用我们"都是厂商自述，只有 Anthropic 那篇明确劝人先直接调 API；版本号是当日的主干或最新发布，会很快变化；Claude Agent SDK 的几页是经网页读取工具转存的摘录，引用前建议按文末链接复核。Microsoft Agent Framework 的仓库这次没取到（接口返回 404），只记了别的项目对它的指路。

一、先回答"要不要用框架"
------

Anthropic 那篇工程文章的结论，隔了一年再看仍然是最好的提醒：「Consistently, the most successful implementations weren't using complex frameworks or specialized libraries. Instead, they were building with simple, composable patterns.」很多应用把单次模型调用配好检索和示例就够了。框架的代价它也写明了：「they often create extra layers of abstraction that can obscure the underlying prompts ​​and responses, making them harder to debug. They can also make it tempting to add complexity when a simpler setup would suffice.」建议是：「We suggest that developers start by using LLM APIs directly: many patterns can be implemented in a few lines of code. If you do use a framework, ensure you understand the underlying code.」

OpenAI 的 Agents SDK 文档把分界线画得更具体。自己掌控循环和工具分发、工作流很短、主要就是把模型的回复返回去，直接调 Responses API；希望运行时替你管轮次、工具执行、护栏、交接、会话，用 SDK。两边可以混用：「You do not need to choose one globally.」

LangChain 的文档把生态分成三层，这个分法面试时很好用：

| 层 | 管什么 | 什么时候用 | 例子 |
|---|---|---|---|
| 运行时 | 持久执行、流式、人工介入、状态持久化 | 要底层控制、长时运行的有状态工作流 | LangGraph |
| 框架 | 模型、工具、循环的抽象和集成 | 快速起步、统一团队的搭建方式 | LangChain、OpenAI Agents SDK、Google ADK |
| Harness | 预置的工具、提示词、子代理 | 更自主的智能体、复杂而不确定的任务 | Claude Agent SDK |

框架建在运行时之上——LangChain 1.0 就建在 LangGraph 上。

二、Python 阵营：四个SDK各自的位置
------

**LangChain 与 LangGraph。** LangChain 1.x 的标准入口是 `create_agent`，官方的说法是「a minimal, highly configurable agent harness」，它建在 LangGraph 之上，「This allows us to take advantage of LangGraph's durable execution, human-in-the-loop support, persistence, and more」，但用 LangChain 不需要懂 LangGraph。LangGraph 的积木是图：「The Graph API defines agent workflows as a graph of state, nodes, and edges.」节点和边都是普通函数，可以调模型也可以跑别的代码；状态是节点共享的数据，按通道存，每个通道有自己的归并规则。人工介入靠在节点里调 `interrupt()`，恢复时用 `Command(resume=...)`。两者的分工，文档的建议是：要快速搭、不需要复杂编排用 LangChain；要细粒度控制、长时运行的有状态智能体用 LangGraph。

**OpenAI Agents SDK。** 原语只有三个：智能体、交接、护栏，外加会话和内置的追踪。官方的说法是「a very small set of primitives」，追求的是「Enough features to be worth using, but few enough primitives to make it quick to learn.」它用语言自己的特性来编排智能体，而不是另造一套抽象；默认走 Responses API，但把模型调用包在更高层的运行时里。

**Google ADK。** 定位是「An open-source, code-first toolkit for building, evaluating, and deploying sophisticated AI agents with flexibility and control.」一个智能体由模型、任务指令和可选的工具组成；多于一个智能体的应用就算工作流，但 ADK 不强制你从单智能体搬去多智能体。它现在有 Python、TypeScript、Go、Java 四种实现，对 Java 团队有直接意义。状态放在会话里，按前缀分作用域：不带前缀的只在当前会话有效，`user:` 前缀的跨该用户的所有会话；二进制大件走 Artifacts，同名再存一次就多一个版本。评测是它的强项，最终输出和轨迹都评。

**Claude Agent SDK。** 定位是「Build production AI agents with Claude Code as a library」，拿到的工具、循环和上下文管理都和 Claude Code 是同一套：文件读写、搜索、执行、网页。钩子在应用进程里跑，不占上下文；子代理各开一段新对话，只有最终回复作为工具结果回到父代理，父代理的上下文只长一段摘要。上下文接近上限时自动压缩，代价是「specific instructions from early in the conversation may not be preserved」。

三、Java 阵营：Spring AI 与 LangChain4j
------

**Spring AI。** 定位是「a Spring-friendly API and abstractions for developing AI applications」。入口是 `ChatClient`，流式接口，和 WebClient、RestClient 是一路写法；拦截和增强靠 Advisor 链，检索增强就是一个现成的 Advisor；工具是给方法加一个 `@Tool` 注解；向量库有统一的 `VectorStore` 接口；MCP 的客户端和服务端都支持，官方的说法是 Spring 开发者可以同时参与 MCP 生态的两边。最新发布 2.1.0，Apache 2.0。

**LangChain4j。** 先澄清一个误会，官方文档原话是「LangChain4j is not a Java port of LangChain (Python) — it is built for Java, not ported to it」，按 Java 的习惯从头设计：类型安全、注解、接口、依赖注入。它分两层：低层是各种组件，高层是 AI Services——声明一个接口，框架替你把模型调用和参数填好。工具用 `@Tool`，检索用 `ContentRetriever`，也支持 MCP 客户端。最新发布 1.24.1，Apache 2.0。

四、低代码平台：Dify 与 Coze Studio
------

**Dify。** 定位是「an open-source platform for building AI applications」，可视化地搭工作流、智能体和检索管线，发布出来是网页应用和接口。许可证要当心：它是改过的 Apache 2.0，附加了两条——没有书面授权「you may not use the Dify source code to operate a multi-tenant environment」（一个工作区算一个租户），用它的前端不能去掉控制台里的标志和版权信息。

**Coze Studio。** 扣子开发平台开源出来的核心引擎，自述是「一站式的 AI Agent 可视化开发工具」，提供「Prompt、RAG、Plugin、Workflow」，后端是 Go，前端是 React。Apache 2.0。开源版和商业版功能有差异，README 里写明了音色等部分功能只在商业版。

五、名字会变，别背
------

这一节是 2026-11-29 的快照，面试前再核一遍：

| 现在 | 过去 | 依据 |
|---|---|---|
| Microsoft Agent Framework | AutoGen（仓库已归档）、Semantic Kernel | 两个旧项目的 README 都指向新项目 |
| LangSmith Agent Server | LangGraph Platform、LangSmith Deployment | LangChain 文档改名说明 |
| Claude Agent SDK | Claude Code SDK | Anthropic 文档的改名说明 |
| langchain | 旧的 0.x 线改名为 langchain-classic | 仓库的包声明 |

六、对照表
------

| 项目 | 许可证 | 2026-11-29 的版本 |
|---|---|---|
| LangChain / LangGraph | MIT | 1.5.2 / 1.2.24（主干） |
| OpenAI Agents SDK | MIT | Python 0.26.0，JS 0.22.0 |
| Google ADK | Apache 2.0 | 2.15.1 |
| Claude Agent SDK | Python 是 MIT；TypeScript 适用 Anthropic 的商业条款 | Python 0.2.189，TS 0.3.332 |
| Spring AI | Apache 2.0 | 2.1.0 |
| LangChain4j | Apache 2.0 | 1.24.1 |
| Dify | Apache 2.0 加附加条件 | 1.20.0 |
| Coze Studio | Apache 2.0 | 0.5 系列 |
| LlamaIndex | MIT | 0.14.26 |
| CrewAI | MIT | 1.15.45 |

LlamaIndex 的 README 自述重心已经转向文档解析；CrewAI 定位是多智能体工作流，用 Crews 和 Flows 两个抽象。

七、面试怎么答
------

面试问"用过什么框架"，想听的不是一个名字，而是三句话（本文的归纳）：

1. **为什么用。** 说得出框架替你做了什么——是循环和状态（LangGraph），是护栏和交接（OpenAI Agents SDK），还是现成的工具和上下文管理（Claude Agent SDK）。
2. **为什么不是别的。** 说得出比较过：直接调 API 够不够，另一个框架多给了什么、少了什么。
3. **出了问题怎么办。** 框架的抽象会遮住底层的提示词和响应，所以要知道怎么把每一次模型调用打出来看；用过钩子、中间件、Advisor 这些拦截点的，可以举一个具体的例子。

Java 背景的候选人多一句就够：Spring AI 和 LangChain4j 各是什么、和自己项目里的 Spring 怎么接。招聘要求里点名它们的不多，但问到时答得出，说明你不是只会 Python 那一套。

八、和库里其他篇怎么接
------

* [从零手写最小 Agent](从零手写最小Agent-无框架的模型循环.md)是"不用框架"的那条路，先写过循环再看框架，才知道框架替你做了什么；
* [ReAct 与 LangGraph 工程实践](ReAct与LangGraph工程实践.md)是 LangGraph 落到生产的实例；[多智能体编排与框架选型](多智能体编排与框架选型.md)讲拓扑和决策表；
* 脚手架设计系列讲框架之下的那一层：[总览](../脚手架设计/Agent脚手架总览-ClaudeCode好用在模型之外.md)、[运行时](../脚手架设计/Agent运行时-沙箱、状态与失败恢复.md)；
* 接外部工具的协议见 [MCP 协议与企业落地](MCP协议与企业落地.md)。

九、追问链
------

* 什么时候不该用框架？→ 单次调用配好检索和示例就够的应用；工作流很短、主要是返回模型回复的；最成功的实现往往用的是简单可组合的模式；
* 框架的代价是什么？→ 多一层抽象，遮住底层的提示词和响应，更难调试；还容易诱使人把简单的事做复杂；
* 运行时、框架、Harness 怎么分？→ 运行时管持久执行和人工介入，框架管模型、工具、循环的抽象，Harness 提供预置的工具、提示词和子代理；框架建在运行时之上；
* LangChain 和 LangGraph 什么关系？→ LangChain 1.0 的 `create_agent` 建在 LangGraph 上；前者快速搭，后者要细粒度控制和长时运行时用；
* OpenAI Agents SDK 有哪几个原语？→ 智能体、交接、护栏，外加会话和追踪；
* Java 有什么可选？→ Spring AI（Spring 风格的抽象、Advisor、`@Tool`、MCP 两端）和 LangChain4j（不是 LangChain 的移植，AI Services 声明接口）；
* 用 Dify 要注意什么？→ 许可证是改过的 Apache 2.0：没有书面授权不能做多租户，用它的前端不能去标志；Coze Studio 是 Apache 2.0；
* 被问"用过什么框架"怎么答？→ 三句话：为什么用（框架替你做了什么）、为什么不是别的（比较过什么）、出问题怎么办（怎么看到底层调用）。

一句话总结
------

**框架是替你管循环、状态和拦截点的一层，不是能力的来源：先用几行代码把模式写出来，再决定要不要让框架接管，接管了也要知道它底下发了什么提示词。**

面试官视角小结
------

框架这道题，背名字的人和用过的人一开口就分开。只会报"LangChain、Dify"的，追问一句"LangChain 和 LangGraph 什么关系"就卡住；说得出自己为什么选、另一个方案为什么没选、框架底下每一次模型调用怎么打出来看的，是真用过。最高的信号是反过来劝人别用框架——知道 Anthropic 那篇"最成功的实现没用复杂框架"的结论、能说出框架遮住了什么、什么时候几行代码就够，说明这个人把框架当工具而不是信仰。Java 出身的候选人，答得出 Spring AI 和 LangChain4j 的差别，是加分项，不是必需项。

> 2026-11 新增（学习整理篇 · 「agent」系列第 11 篇）。
