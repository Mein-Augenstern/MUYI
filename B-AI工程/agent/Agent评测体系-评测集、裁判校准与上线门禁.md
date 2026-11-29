Agent评测体系-评测集、裁判校准与上线门禁
====

> 定位：agent 系列第 10 篇。[评测与可观测](Agent评测与可观测-guards与成本.md)那篇讲三层评测和四道护栏，回答"评测有几层"；这一篇讲怎么从零搭一套：先定成功标准，评测集从哪来、要多大，指标怎么选，谁来判分，模型当裁判怎么校准，Agent 特有的轨迹问题，公开基准什么时候能用，上线门禁怎么设。招聘要求里评测出现在 59% 的技术专家岗和 74% 的负责人岗，负责人岗把它当成交付物。
>
> **内容来源**：本篇是学习整理篇。来源是 OpenAI 的评测最佳实践与 Agent 评测文档（两页经网页读取工具转存，不是原始字节）、Anthropic 的官方文档与工程文章（定义成功标准、Skills 的评测做法、评测方法论）、Google ADK 的评测文档、Langfuse、LangSmith、promptfoo、Braintrust 的文档，Hamel Husain 署名的博客，以及论文：τ-bench、MT-Bench 的裁判研究、OSWorld、WebArena、GAIA、BrowseComp、SWE-bench，均于 2026-11-29 取数。三点时效与缺口：OpenAI 的 Evals 平台「will become read-only for existing users on October 31, 2026, and the platform is scheduled to shut down on November 30, 2026」，现在的入口是轨迹评分、数据集和评测运行；评测集的版本化、训练数据污染与评测集泄露的防范、灰度发布的分批做法，这次没有取到直接讲它们的原文，文中不做断言。引号里是原文，"怎么做"的小结是本文的归纳。

一、评测是什么，为什么非做不可
------

OpenAI 的定义最简洁：「Evals are structured tests for measuring a model’s performance.」紧跟着的一句更重要：评测是「one of the only ways to _improve_ performance of an LLM-based application」。Google ADK 文档说清了为什么传统测试不够用：模型是概率性的，「deterministic "pass/fail" assertions are often unsuitable for evaluating agent performance」，要看的不只是最终输出，还有轨迹——到达结果的那一串步骤。

没有评测的调试是被动的，Anthropic 工程文章的描述很准：「Absent evals, debugging is reactive: wait for complaints, reproduce manually, fix the bug, and hope nothing else regressed.」所以 OpenAI 把「Adopt eval-driven development: Evaluate early and often.」列为第一条建议，把「Vibe-based evals: Using “it seems like it’s working” as an evaluation strategy, or waiting until you ship before implementing any evals.」列为反模式。起点不用高，Anthropic 的路线图第一步是「Start with what you already test manually」。

**离线和在线。** 离线评测在固定数据集上跑，用来确认改动能不能上线；在线评测给生产流量打分，看质量随时间的变化。Hamel Husain 把测试分三层：单元测试、人评与模型评测、A/B 测试，成本逐层升高，所以执行节奏也不同——单元测试每次改代码都跑，A/B 测试不会天天做。

**一条评测由什么构成。** 最简单的形式是输入加期望输出；到了智能体这里要多几样。Anthropic 的描述是：「a coding agent receives tools, a task (building an MCP server in this case), and an environment, executes an "agent loop" (tool calls and reasoning), and updates the environment」。几个术语顺带记住：评分器是「logic that scores some aspect of the agent’s performance」，一个任务可以有多个评分器；每尝试一次任务叫一次试验；因为输出每次不同，所以要跑多次试验。

二、先定成功标准，再建评测
------

顺序不能反。Anthropic 文档要求成功标准满足四个词：具体、可度量、可实现、相关——不说"表现好"，说"情感分类准确"。谁来定？「The people closest to product requirements and users are best positioned to define success.」

智能体的成功常常是多维的，Anthropic 给的例子一句话里有三种判法：「is the ticket resolved (state check), did it finish in <10 turns (transcript constraint), and was the tone appropriate (LLM rubric)?」工单有没有解决查状态，轮数查轨迹，语气靠模型按量规打分。

什么是好任务，也有标准：「A good task is one where two domain experts would independently reach the same pass/fail verdict.」两位专家自己能不能通过这个任务，是检验的办法；任务说明里的含糊，最后都会变成指标里的噪声。

三、评测集从哪来，要多大
------

**来源。** OpenAI 列的一串是：「synthetic eval data, domain-specific eval data, purchased eval data, human-curated eval data, production data, and historical data」，两个前提是开发阶段就开始记日志，「Log as you develop so you can mine your logs for good eval cases」，以及别犯这个反模式：「Creating eval datasets that don’t faithfully reproduce production traffic patterns.」覆盖面要三类都有：「typical cases, edge cases, and adversarial cases」，并用人工专家标注。上线之后闭环就开始转：LangSmith 的说法是「a failure you saw once becomes a test you run every time.」

**要多大。** 两家的口径不一样，其实对应两种用途：

| 用途 | 口径 | 出处 |
|---|---|---|
| 回归、自动评分的评测集 | 「More questions with slightly lower signal automated grading is better than fewer questions with high-quality human hand-graded evals.」；文档示例从 50 组到一万条不等 | Anthropic 文档 |
| 看能力的评测集 | 「running a small set of high-quality tasks for multiple trials (with pass^k metric) can reliably reveal rich insights」 | τ-bench 论文 |
| 刚起步 | 「Build three scenarios that test these gaps.」 | Anthropic 的 Skills 文档 |

Hamel Husain 的建议最朴素，也最常被跳过：「Look at your data. Nothing replaces the insight gained from examining real examples.」合成数据可以用，OpenAI 建议让模型帮忙扩充测试样例；但合成数据的偏差这次没有取到直接讲它的原文。

**两个纪律。** 一是评分器要防作弊：「Tasks and graders should be designed so that passing genuinely requires solving the problem rather than exploiting unintended loopholes.」二是基线要管好：输入、期望输出、必需的用例集或评分器的定义变了，「review and update the baseline before comparing releases」。

四、指标：成功率、稳定性、效率、成本
------

**pass@k 和 pass^k。** 代码生成这类任务用 pass@k，k 次里至少一次成功就算过，它奖励"多试几次总能碰上"。客服这类要稳定性的任务不一样，τ-bench 论文提出了另一个指标：「we propose a new metric – pass^k (pass hat k), defined as the chance that all k i.i.d. task trials are successful, averaged across tasks.」k 增大时两个指标走向相反。τ-bench 的实验结果说明差别有多大：当时最强的函数调用智能体「succeed on <50% of the tasks, and are quite inconsistent (pass^8 <25% in retail)」。

为什么同一个任务要多跑几次，Anthropic 给了原因：「Each task has its own success rate—maybe 90% on one task, 50% on another—and a task that passed on one eval run might fail on the next.」

**判什么。** τ-bench 的判法是看终态：「compares the database state at the end of each episode with the ground truth expected state」，对话过程怎么变都行。这样设计是因为同一任务的合法轨迹太多了，用唯一的数据库结果换来可自动校验。多组成部分的任务要给部分分：一个客服智能体「correctly identifies the problem and verifies the customer but fails to process a refund is meaningfully better than one that fails immediately」。

单智能体比纯问答多出来的评测面是工具：「whether the agent is able to select the correct tool to use」和有没有用对的参数；多智能体再多一个，交接的准确性。

**成本与效率。** 可追踪的基线指标有四样：「latency, token usage, cost per task, and error rates」。这四样和成功率一起看，才有取舍可讲。

五、谁来判分：代码、模型、人
------

Anthropic 文档给的优先顺序是：「choose the fastest, most reliable, most scalable method」，代码评分排第一，最快最可靠，缺点是不够细；人工评分「Most flexible and high quality, but slow and expensive. Avoid if possible.」工程文章的建议收成一句：「We recommend choosing deterministic graders where possible, LLM graders where necessary or for additional flexibility, and using human graders judiciously for additional validation.」智能体的评测通常是三种评分器混用，各评轨迹或结果的一部分。

人工评测的最大难点是专家之间不一致，OpenAI 列的挑战第一条就是「Disagreement among human experts」。所以人最值钱的用法不是去打分，而是校准模型评分器。

**打分的粒度。** 能用二值就用二值。Hamel 的经验是：「binary decisions provide clarity that more complex scales often obscure. When faced with a 1-5 scale, evaluators frequently struggle with the difference between a 3 and a 4」。要比较的时候，模型更擅长的是判断：「evaluations should focus on tasks like pairwise comparisons, classification, or scoring against specific criteria instead of open-ended generation.」

六、模型当裁判：先校准，再扩大
------

模型评分的好处是快、灵活、能判断复杂的东西，前提是先验证可靠，Anthropic 文档的原话是「Test to ensure reliability first, then scale」。OpenAI 的流程更具体：先和人工标注对一致率，「before optimizing for cost or latency」，等裁判又快又便宜又稳定一致了再扩大。反模式也点名了：「Not calibrating your automated metrics against human evals.」

**能信到什么程度。** MT-Bench 那篇论文用专家投票验证过，GPT-4 级别的裁判和人类的一致率「exceeding 80%, achieving the same level of human-human agreement」。同一篇论文也列了局限：位置偏差、冗长偏差、自我增强偏差，以及推理能力有限。位置偏差是其中最要防的：「Most LLM judges favor the first position」，论文测试的裁判里只有 GPT-4 在超过 60% 的情况下给出一致结果。

**三条实操。**

1. **成对比较时交换位置。** 保守做法是调两次裁判，两个顺序下都赢才算赢，不一致算平局：「only declare a win when an answer is preferred in both orders」。控制回答的长度，因为模型偏爱长回答。
2. **校准要有数字。** promptfoo 的建议是「Calibrate the judge on labeled pass/fail examples before trusting it in CI」；Langfuse 把校准做成了一次实验：裁判对数据集每条跑一遍，得到裁判的分数和期望两个标签，「reports how often they agree」。
3. **量规写具体，给裁判留退路。** 模糊的量规会让裁判的结果前后不一致；Anthropic 文档给的三条建议里有「Have detailed, clear rubrics」，OpenAI 补了一条：先推理再打分能提升效果。还要给裁判一个"不知道"的出口，避免它硬编。

七、Agent 评测特有的三件事
------

**轨迹和结果分开看。** OpenAI 的路径是两段：先看单条轨迹把问题调清楚，「Once you know what “good” looks like, move from individual traces to repeatable datasets and eval runs.」多轮对话的智能体更依赖模型评分器，因为很多任务有多个正确的解法。

**评测里的智能体要和生产里的一样。** 原话是：「It’s essential that the agent in the eval functions roughly the same as the agent used in production, and that the environment itself doesn’t introduce further noise.」分数低不一定是智能体差：「the agent fails to solve tasks due to grading bugs, agent harness constraints, or ambiguity」。

**必须读轨迹。** 这一条 Anthropic 当成内部规则：「we do not take eval scores at face value until someone digs into the details of the eval and reads some transcripts.」任务失败时，轨迹能告诉你到底是智能体真错了，还是评分器错了。失败还应当看起来公平：「it’s clear what the agent got wrong and why.」

八、公开基准：各自测什么，什么时候别用
------

| 基准 | 测什么 | 规模 |
|---|---|---|
| τ-bench | 和模拟用户多轮对话、遵守领域规则，比较数据库终态 | 零售、航空两个领域 |
| OSWorld | 真实计算机环境里的任务，每个带初始状态和评测脚本 | 369 个任务 |
| WebArena | 自托管网站上的任务，评功能正确性 | 四个领域 |
| GAIA | 通用助手级别的现实问题，要推理、多模态、浏览、用工具 | 466 题 |
| BrowseComp | 需要在网上持续检索的难题，答案短、好校验 | 1,266 题 |
| SWE-bench | 真实仓库的 issue 与对应的修改 | 2,294 个问题；人工校验的子集 500 题 |

公开基准的用处是比模型、比通用能力，自己的产品效果它测不了——BrowseComp 自己就承认回避了真实用户查询分布的难点。基准还会饱和：「An eval at 100% tracks regressions but provides no signal for improvement.」SWE-bench Verified 的分数从 30% 涨到接近饱和，就是例子。Terminal-Bench 的任务数这次没有取到可靠原文，不列数字。

九、上线门禁与回归
------

**两类评测，目标通过率不同。** 能力评测问的是「What can this agent do well?」，应该从低通过率起步，给团队一座爬的坡；回归评测防的是改了这里、坏了那里。Anthropic 的经验是「As teams hill-climb on capability evals, it’s important to also run regression evals to make sure changes don’t cause issues elsewhere」，能力评测的通过率高了，就「graduate」成回归套件，持续跑着防漂移。OpenAI 的说法是持续评测：「run evals on every change, monitor your app to identify new cases of nondeterminism, and grow the eval set over time.」

**门禁怎么设。** Langfuse 文档给了两条策略：必需的用例全部通过；已通过的用例不得回退。最要紧的一条是失败时怎么算：「Missing cases, duplicate case IDs, task failures, and missing or invalid evaluator results must fail the gate rather than count as passes.」缺用例、评分器没出结果，都不能当成通过。落地到流程里，是在合并请求上跑实验，分数越线就让任务失败。

**上线之后。** 在线评测给进来的生产轨迹跑模型裁判或代码检查；监控里发现的样例沉淀成数据集，数据集上做实验，实验通过了部署，部署又产生新的轨迹——这就是闭环。A/B 测试是和基线版本比的定量方法；灰度发布怎么分批，这次没有取到原文。

十、工具一览
------

| 工具 | 现状与定位 |
|---|---|
| OpenAI | Evals 平台在 2026-10-31 转为只读、定于 11-30 停服；现在的入口是轨迹评分、数据集和评测运行 |
| Anthropic | 没有独立的评测产品；Skills 的评测做法是自己搭 |
| LangSmith | 用数据集和标准给输出打分，对比版本、抓回归 |
| Langfuse | 开源的 AI 工程平台，评测与可观测并列，有门禁策略和校准实验 |
| promptfoo | 在编辑器和持续集成里跑评测 |
| Braintrust | 系统化评测，上线前发现回归 |

RAG 的评测指标和工具见 rag 系列的[工程进阶篇](../rag/RAG工程进阶-文档解析、知识库更新与评测.md)。

十一、和库里其他篇怎么接
------

* [评测与可观测](Agent评测与可观测-guards与成本.md)讲三层评测和四道护栏，本篇是它前面的"怎么搭"和后面的"怎么守门"；
* [验证回路](../脚手架设计/Agent验证回路-让智能体自己发现错了.md)讲怎么让智能体自己发现错误，是评测的反面：一个从外面量，一个从里面修；
* [运行时](../脚手架设计/Agent运行时-沙箱、状态与失败恢复.md)讲追踪怎么切、轨迹怎么落盘，是本篇"必须读轨迹"和在线评测的基础；
* 上下文工程和提示词的改动怎么验证有效，回到本篇的回归评测。

十二、追问链
------

* 评测集从哪来？→ 生产日志、用户反馈、领域专家、合成数据；开发阶段就开始记日志；覆盖典型、边界、对抗三类；
* 评测集要多大？→ 看用途：回归求多求自动评分，能力评测求准求质量；刚起步三个场景就够；重要的是亲自看数据；
* pass@k 和 pass^k 的区别？→ 前者是 k 次里至少一次成功，后者是 k 次全部成功；客服这类要稳定的任务用后者；
* 谁来判分？→ 能用代码就用代码，必要的再用模型，人用来校准模型；二值判断比量表清楚，比较比打分可靠；
* 模型当裁判靠谱吗？→ 校准之后才靠谱：和人工标注对一致率，交换位置防位置偏差，量规写具体，给裁判留退路；
* Agent 评测和普通评测差在哪？→ 多了轨迹、环境和多轮；评测里的智能体要和生产一致；分数低要先排除评分器的错；必须读轨迹；
* 上线门禁怎么设？→ 必需用例全过、已通过的不回退；缺用例和评分器失效一律算失败；能力评测通过率高了就转成回归套件；
* 公开基准什么时候用？→ 比模型、比通用能力；产品效果要自己的评测集；基准会饱和，饱和了只能测回归。

一句话总结
------

**评测是一套工程，不是一次打分：成功标准先于评测集，评测集忠于生产流量，裁判先校准再扩大，轨迹必须读，门禁把缺的和坏的一律算失败。**

面试官视角小结
------

评测这道题，多数候选人答得出"要有一个评测集、要让模型打分"，区分度在细节和纪律。能说出评测集从哪采样、要覆盖哪三类、为什么能力评测和回归评测的目标通过率不同的，是搭过；能讲出 pass@k 和 pass^k 的区别、裁判要先和人工标注校准、成对比较要交换位置的，是踩过坑。最高的信号有三个：一是"必须读轨迹"，知道分数低可能是评分器的错，说明这个人不信表面数字；二是门禁的失败语义，缺用例和评分器失效算失败而不是通过，说明想过生产；三是把评测和改进连起来——看过一次的失败变成每次都跑的测试，评测才是闭环而不只是一份报告。

> 2026-11 新增（学习整理篇 · 「agent」系列第 10 篇）。
