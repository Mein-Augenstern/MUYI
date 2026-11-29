模型后训练-SFT、LoRA、RLHF与何时微调
====

> 定位：llm基础系列第 3 篇。前两篇讲 token、幻觉和模型选型；这一篇讲岗位要求里常出现、应用工程师却多半没做过的一组词：SFT、LoRA、QLoRA、RLHF、DPO、GRPO、RLVR、蒸馏各指什么，LoRA 为什么能用很少的参数微调大模型，微调能解决什么、不能解决什么，以及面试里最常问的"RAG、微调、长上下文怎么选"。微调出现在 22% 的技术专家岗里，强化学习 19%。
>
> **内容来源**：本篇是学习整理篇。来源是 Hugging Face 的 TRL、PEFT、transformers 文档（huggingface.co 在本机解析异常，改读 GitHub 主分支上的文档源文件）、OpenAI 的模型优化文档（经网页读取工具转存）与接口规范仓库、微软 Foundry 的文档、vLLM 文档，以及论文：LoRA、QLoRA、InstructGPT、DPO、DeepSeekMath、Tulu 3，均于 2026-11-29 取数。两处没取到要说明：OpenAI 的微调指南和定价页、Google Vertex AI 的微调页都被网络拦住，所以"最少要多少条数据"的官方数字、"RAG、微调、长上下文怎么选"的官方原话、训练的具体单价都没有；文中回答这些问题的部分是本文基于能取到的材料的归纳，已逐处标明。常见模型尺寸的显存表没有官方数字，不估算。引号里是原文。

一、一张术语地图
------

先把词理清。Tulu 3 的论文把后训练的目的说成一句话：「Language model post-training is applied to refine behaviors and unlock new skills」——改的是行为，解锁的是技能。它的配方是三个阶段：监督微调、直接偏好优化、可验证奖励的强化学习。

| 术语 | 一句话 | 在流程里的位置 |
|---|---|---|
| 预训练 | 在海量文本上预测下一个 token，不需要人工标注 | 一切的起点，得到基座模型 |
| 继续预训练 | 拿领域语料在基座上再预训练一遍 | 可选，用的是原始语料，不是问答对 |
| 监督微调（SFT） | 用输入输出对做全监督训练 | 后训练的第一步，最常用 |
| 参数高效微调（PEFT） | 只训练少量新增的参数 | 一类方法的总称 |
| LoRA | 冻结原权重，每层注入可训练的低秩矩阵 | PEFT 里最常见的一种 |
| QLoRA | 把基座量化成 4 比特再训 LoRA | 更省显存的 LoRA |
| RLHF | 用人类偏好当奖励信号来微调 | SFT 之后的对齐阶段 |
| DPO | 跳过奖励模型，直接用偏好对优化策略 | 偏好调优的一种 |
| GRPO | PPO 的变体，不要价值网络，用一组输出的平均奖励当基线 | 强化学习阶段的一种算法 |
| RLVR | 奖励模型换成验证函数，答对才给分 | 结果可验证的任务用的强化学习 |
| 蒸馏 | 训练一个更小的学生模型去学教师模型 | 降推理成本，和微调并列 |

几条权威定义。SFT 是「the simplest and most commonly used method to adapt a language model to a target dataset」，目标是把目标序列的负对数似然降到最小；OpenAI 的说法更直白，SFT 就是「Provide examples of correct responses to prompts to guide the model's behavior」。LoRA「freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture」。QLoRA 再进一步，梯度「backpropagates … through a frozen, 4-bit quantized pretrained language model into Low Rank Adapters (LoRA)」。RLHF 是「uses human preferences as a reward signal to fine-tune our models」。

二、微调能解决什么，不能解决什么
------

**它擅长的是行为，不是知识。** OpenAI 对微调的描述是：给出应用里预期的输入输出，「get a model that excels in the tasks you'll use it for」，能让模型「consistently format responses in a certain way or handle novel inputs」。它列的四点收益都和"行为"有关：例子可以多过单次请求的上下文窗口；提示可以更短，「which saves on token costs at scale and can be lower latency」；专有数据不必每次请求都带着；可以训练更小更便宜的模型去做大模型不划算的事。

而模型不知道的事实，OpenAI 的建议是用上下文带进去：提示里放上「data from private databases or current, up-to-the-minute information」这类训练数据之外的内容。知识经常变、还要能追溯到出处，靠的是检索；行为要稳定、要省 token 和延迟，才轮到微调。这一句是本文的归纳，没有取到哪家官方对"RAG 还是微调"的直接表述。

**顺序是：评估，提示，必要时才微调。** OpenAI 的工作流是第一步写评估建基线，第二步写提示，第三步才是「For some use cases, it may be desirable to fine-tune a model for a specific task」，并且明说「The prompt engineering process may be all you need in order to get great results for your use case」。Hugging Face 的 PEFT 文档是同样的次序：先用提示里的少样本示例看模型能不能做，「If the model solves your problem, great!」，不够再上适配器类方法。

**小模型可以逼近大模型，但有代价。** InstructGPT 的结果是，13 亿参数的模型输出比 1750 亿的 GPT-3 更受标注员偏好，「despite having over 100x fewer parameters」，两者只差在后者的那组人类数据上做过的微调。代价叫对齐税：对齐之后「comes at the cost of lower performance on certain tasks that we may care about」，所以微调完要回头检查旧能力有没有退化。

**面试怎么答"RAG、微调、长上下文怎么选"。** 三句话（本文的归纳）：材料一次装得下、问题不多，直接给长上下文；知识量大、经常变、要能指出出处，用检索；行为、格式、风格要稳定，样本攒够了，想省 token 和延迟，才微调。然后补一句顺序：先评估、再提示、最后才微调，微调改的是行为，不是往模型里灌事实。

三、数据：格式、多少、质量
------

**格式。** Hugging Face 的对话格式是每条样本一个消息列表，每条消息有 `role` 和 `content`；给了对话数据，训练器会自动套模型的聊天模板。只在助手的回答上算损失，打开 `assistant_only_loss`。和智能体直接相关的一条：对话数据里每条样本要额外带一列 `tools`，模型决定调用工具时输出的是 `tool_calls` 字段而不是普通的 `content`。OpenAI 的接口要求上传 JSONL 文件；偏好数据是同一条提示配一个更好的和一个更差的回答。

**多少。** OpenAI 官方的"最少多少条"这次没取到，能取到的 Cookbook 说法是「Many hundreds or thousands of examples」。论文里的数字只能当量级参考：InstructGPT 的监督微调集约 1.3 万条提示；QLoRA 的发现更重要——「data quality is far more important than dataset size」，9000 条高质量数据在聊天任务上胜过 45 万条。

**切分与过拟合。** 训练集和验证集分成两个文件，验证样本和最终测试样本都不能进训练集。轮数越多模型学得越充分，过拟合的风险也越高；把学习率的倍数调小有助于减少过拟合。Hugging Face 的文档建议先小规模试跑，确认输入、损失和评估都正常再跑完整训练。

四、LoRA：用更少的参数达到同样的效果
------

**直观解释。** LoRA 论文的假设是，模型适配时权重的变化量本身是低秩的：「We hypothesize that the change in weights during model adaptation also has a low "intrinsic rank"」。既然变化量可以用两个小矩阵的乘积近似，那就冻结原来的权重，只训这两个小矩阵。秩可以很低：在 GPT-3 175B 上，「a very low rank (i.e., r in Figure 1 can be one or two) suffices even when the full rank (i.e., d) is as high as 12,288」。

**三个常调的参数。** `r` 是秩，决定更新矩阵的大小，「A higher rank means the model has more parameters to train, but it also means the model has more learning capacity」；`lora_alpha` 是缩放因子，原实现里缩放系数是 `lora_alpha/r`；目标模块默认只加在每个注意力块的查询层和值层，而 QLoRA 是给所有线性层都加，要照它那样做就把 `target_modules` 设成 `"all-linear"`。官方示例的常用取值是 `r=8, lora_alpha=32, lora_dropout=0.1`。

**省在哪里。** GPT-3 175B 上可训练参数可以少到原参数量的 0.01%；和用 Adam 全量微调相比，「LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times」，训练时的显存从 1.2TB 降到 350GB。推理没有额外延迟，因为部署时可以把低秩矩阵直接加回原权重；保存下来的只有适配器，一个几百兆都不到的文件，换任务减掉再加另一组就行。

**QLoRA 再省一层。** 它做了三件事：4 比特的 NormalFloat 数据类型、双重量化、分页优化器。结果是 65B 的模型可以在单张 48GB 的显卡上微调，而 16 比特全量微调需要 780GB 以上。

五、训练流程：三条路
------

**用 Hugging Face 自己训。** 最小流程三步：加载预训练模型，把训练参数连同模型和数据集交给 `Trainer`，调用 `train()`。transformers 的默认超参数是学习率 5e-5、训练 3 个 epoch；LoRA 类的适配器通常用更高的学习率，约 1e-4，因为只学新增的参数。用 TRL 做监督微调，是先把数据整理成它认的格式，配好 `SFTConfig`，再把模型、配置、数据集交给 `SFTTrainer`；要用 LoRA，把 `peft_config` 传进去就行。

**用托管接口。** OpenAI 的流程是五步：收集数据，以 JSONL 上传，创建微调任务，带强化微调的话还要定义打分器，最后评估。它的接口里微调方法只有三种：`supervised`、`dpo`、`reinforcement`。可调的超参数是批大小（1 到 256）、学习率倍数、轮数（1 到 50），三者默认都是自动。

**用低代码工具。** Unsloth、Axolotl、LLaMA-Factory 这三个都是开源项目，定位分别是更快更省显存、一份 YAML 配置贯穿全流程、零代码的命令行和网页界面；它们的数据都只有项目自己的说法，没有独立评测。训好的适配器可以用 vLLM 按请求加载，`max_lora_rank` 要按所有适配器里最大的秩来设。

**怎么评估。** 先用评估建基线，用能代表真实输入的测试数据，和基座模型并排比；评估的提示要覆盖训练分布之外的指令，看泛化；最后回头查旧能力有没有退化。

六、偏好优化与强化学习：从 RLHF 到 GRPO
------

**RLHF 的三步。** InstructGPT 的做法是：「Step 1: Collect demonstration data, and train a supervised policy」；「Step 2: Collect comparison data, and train a reward model」；「Step 3: Optimize a policy against the reward model using PPO」。第二步和第三步可以循环：在当前最好的策略上收更多比较数据，训新的奖励模型，再训新的策略。

**DPO 跳过奖励模型。** 常规做法是先拟合一个奖励模型，再用强化学习找一个最大化它的策略，这个过程复杂而且常常不稳定。DPO 论文发现，给奖励模型换一种参数化，就能直接写出对应的最优策略，于是「allowing us to solve the standard RLHF problem with only a simple classification loss」。训练数据是同一个提示下的一对回答，一个更好一个更差；它省掉了训练时的采样和大量调参，但仍然需要一个参考模型，通常从监督微调后的模型初始化。

**GRPO 不要价值网络。** PPO 的价值函数通常是和策略同量级的另一个模型，显存和算力负担很重；而在语言模型场景里，通常只有最后一个 token 拿到奖励分，逐 token 的价值函数很难训。DeepSeekMath 论文的 GRPO 因此「foregoes the critic model, instead estimating the baseline from group scores」。做法是对同一个问题采样一组输出，奖励模型打分后「normalized by subtracting the group average and dividing by the group standard deviation」，归一化后的奖励就是这组输出里每个 token 的优势。

**RLVR：答对才给分。** 它保留 RLHF 的目标，但把奖励模型换成验证函数：「the policy only receives a reward when its generated responses are verifiably correct」。适合的是结果可验证的任务，比如数学和精确的指令遵循。

**岗位要求里的"Agent 强化学习环境、Rollout"是什么。** 以 TRL 的 GRPO 为例：工具是无状态的普通函数，比如计算器、网页搜索；环境「is the more general form: a stateful object built fresh per rollout」，带一个 `reset` 钩子和可选的 `get_reward`；一次 rollout 是一轮完整的采样——环境先给出任务和提示，模型多轮调用工具，最后环境给出奖励。奖励可以来自两处：训练器持有的奖励函数（比如检查格式）和环境自己返回的、依赖内部状态的奖励，两者相加。工程上常把生成和训练解耦，用推理服务器流式地产生 rollout，训练器同时更新模型。

七、和库里其他篇怎么接
------

* [模型生态与选型](2026-10模型生态与选型-没有全能冠军.md)回答"用哪个模型"，本篇回答"要不要在选好的模型上再训一下"；
* [上下文工程总览](../上下文工程/上下文工程总览-窗口里该放什么.md)和 [rag 系列](../rag/)是"不微调"的那条路：知识和示例放在上下文里；
* 评测是整件事的前提，怎么建评估见 [Agent 评测体系](../agent/Agent评测体系-评测集、裁判校准与上线门禁.md)；
* 强化学习里的"环境"和智能体的运行时是一回事的两面，见[运行时](../脚手架设计/Agent运行时-沙箱、状态与失败恢复.md)。

八、追问链
------

* SFT、LoRA、RLHF、DPO、GRPO 各是什么？→ 监督微调用输入输出对教行为；LoRA 冻结原权重只训低秩矩阵；RLHF 用人类偏好训奖励模型再用强化学习优化；DPO 跳过奖励模型直接用偏好对；GRPO 不要价值网络，用一组输出的平均奖励当基线；
* 微调能解决什么、不能解决什么？→ 解决行为：格式、风格、特定任务的表现、省 token 和延迟、小模型替大模型；不解决知识，知识靠上下文带进去；
* 什么时候该微调？→ 评估、提示、必要时微调；提示工程常常就够了；
* LoRA 为什么省？→ 权重变化量是低秩的，两个小矩阵就能近似；可训练参数少一万倍，显存少三倍，推理没有额外延迟；
* 需要多少数据？→ 质量比数量重要，9000 条高质量胜过 45 万条；几百到几千条是常见的量级；
* RLHF、DPO、GRPO、RLVR 怎么串起来？→ 先监督微调；要偏好用 DPO 或 RLHF；不要价值网络用 GRPO；结果可验证的任务用 RLVR；
* 岗位要求里的"强化学习环境、Rollout"？→ 环境是每次 rollout 新建的有状态对象，带重置和奖励；rollout 是一轮完整的采样；工具是无状态函数；
* RAG、微调、长上下文怎么选？→ 知识多变要追溯用检索，行为要稳定用微调，材料装得下问题不多用长上下文；先评估、再提示、最后微调。

一句话总结
------

**微调改的是行为，不是知识：先评估、再提示、必要时才微调；LoRA 让这件事从一座机房变成一张显卡；偏好优化和强化学习是它之后的对齐阶段，环境、rollout、奖励就是它们的语言。**

面试官视角小结
------

后训练这道题，应用工程师容易走两个极端：要么一个词都答不上，要么把微调当万能药。能按顺序说清"评估、提示、必要时微调"、知道微调擅长行为而不擅长知识的，有正确的判断；能讲出 LoRA 的低秩假设、秩和缩放因子各管什么、为什么推理没有额外延迟的，读过论文或跑过训练。被问"RAG、微调、长上下文怎么选"时，最高分不是背一张对比表，而是先问回去：知识多久变一次、要不要出处、样本攒了多少、延迟和成本卡在哪，再给结论。知道对齐税、说得出微调完要回头查旧能力的，是想过代价的人。

> 2026-11 新增（学习整理篇 · 「llm基础」系列第 3 篇）。
