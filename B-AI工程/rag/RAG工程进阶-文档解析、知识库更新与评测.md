RAG工程进阶-文档解析、知识库更新与评测
====

> 定位：rag 系列第 5 篇。前四篇讲检索链路怎么搭、怎么切、向量库怎么选、什么时候上图谱；这一篇讲搭完之后的三件工程事：进来的文档怎么解析才不丢结构，知识库怎么保持新鲜、权限怎么在检索时生效，以及一套 RAG 怎么评测。面试题调研里"知识库更新与索引新鲜度""文档解析""不同用户的数据怎么隔离""RAG 评测指标"都是常被问而库里没有成文答案的题，招聘要求里 RAG 出现在 27% 的专家岗里。
>
> **内容来源**：本篇是学习整理篇。来源是 LlamaIndex、LangChain、Qdrant、Weaviate、Milvus、pgvector、Elasticsearch、RAGAS、TruLens、LangSmith 的官方文档（LangChain 的索引文档页面多次改址没取到，改用仓库源码里的说明），各解析工具的官方说明，以及几篇论文：OmniDocBench（CVPR 2025）、RAGAS、Lost in the Middle 等，均于 2026-11-29 取数。三点要记住：各工具 README 上的对比数字都是厂商在自己的基准上自报的，和论文口径不能直接比；OmniDocBench 评的是 GPT-4o、Qwen2-VL 那一代模型；"先过滤后检索"这个叫法没有取到权威定义，文中只描述各库的实际行为。引号里是原文，"面试怎么答"是本文的归纳。

一、文档解析：先看有没有文本层
------

**第一步永远是分清两类 PDF。** 机器生成的 PDF 自带文本层，直接抽就行；扫描件和图片没有文本层，得靠光学字符识别或视觉模型。基础库 pdfplumber 在自己的说明里就把边界画清了：「Works best on machine-generated, rather than scanned, PDFs.」它的定位是给出每个字符、矩形、线条的底层信息；PyMuPDF 从 2.0 版起自带版面分析；扫描件的识别，PyMuPDF 官方对比后推荐接 RapidOCR。

**两条技术路线。** OmniDocBench 论文的概括是，一条是「Pipeline-based approaches that decompose the task into layout analysis, OCR, formula/table recognition, and reading order estimation」，另一条是「End-to-end vision-language models (VLMs) that directly output structured representations (e.g., Markdown)」。流水线把版面分析、字符识别、公式表格、阅读顺序拆开各做各的；端到端的视觉语言模型看一眼整页，直接输出 Markdown。

**哪条更好。** OmniDocBench（981 个样本，九类文档来源）的结论是分情况的：「pipeline tools and expert models have better performance on common data like academic papers and challenging cases such as tables with merged cells compared to VLMs. However, VLMs demonstrate stronger generalization on uncommon PDF types like slides and exam papers」。所有模型在多栏和复杂版面上都掉准确率：「we observe a clear drop in accuracy on multi-column and complex layouts」。阅读顺序是既有基准普遍漏评的一项，也是多栏文档最容易出错的地方。

**主流工具各自的位置。**

| 工具 | 定位 | 适合 |
|---|---|---|
| pdfplumber、PyMuPDF | 基础库，有文本层的 PDF | 轻量场景，自己控制流程 |
| Docling（IBM） | 版面、阅读顺序、表格、公式，扫描件走字符识别 | 两条路都要，本地运行 |
| Marker | 混合模式：干净的正文走 CPU，只对公式、复杂表格、扫描页调用视觉模型 | 成本敏感 |
| MinerU | 分四档解析，最低档不用加速器 | 本地部署，配置可选 |
| Unstructured | 面向大模型的摄取组件库，图片要外接识别引擎 | 通用摄取 |
| LlamaParse | 商业服务，生成式模型端到端理解 | 不想自己维护模型 |

两处细节选型时会用到。Marker 的代码是 Apache 2.0，但模型权重是另一种许可，商业使用有门槛。LlamaParse 对"直接把 PDF 丢给多模态模型"的判断可以参考（厂商自述）：「For a single short document, passing the raw PDF to a multimodal model often works fine. At scale it breaks down: tables lose structure, scanned pages produce noisy OCR, and token cost scales linearly with raw page content」。

**面试怎么答。** 先问有没有文本层，再分三步：有文本层的用解析库加版面模型保住表格和阅读顺序；没有的走字符识别或视觉模型；最后一定要评，解析质量可以用 OmniDocBench 那样的端到端指标量，别凭肉眼看几篇。各家自报的准确率不要横向比，它们用的不是同一份数据。

二、知识库更新：文档变了，向量怎么跟上
------

知识库不是一次建完就完的，文档会改、会删、会过期。两家的做法可以当成模板。

**LlamaIndex：文档标识加内容哈希。** 给摄取管道挂上文档存储就启用了文档管理，它会「actively look for duplicate documents」，依据是每个文档的标识和内容哈希：「If a duplicate doc_id is detected, and the hash has changed, the document will be re-processed and upserted」；哈希没变就跳过。索引层也支持按文档更新和刷新，`refresh()` 只重新处理「documents who have the same doc id_, but different text contents」。两个前提常被忘掉：加载数据时就要给每个文档设好标识；多个索引共用同一份文档存储时，删除默认不动共享的节点。

**LangChain：记录哪些写过了。** 索引接口给每个文档算哈希，「stores the hash together with the write time and the source id in the record manager」，后续运行据此判断哪些已经索引过。清理旧数据有三种模式：

| 模式 | 做什么 | 风险 |
|---|---|---|
| incremental | 边索引边清理"本轮见过的来源下、没更新的文档" | 同一来源的文档分散在多批时会重复劳动 |
| full | 删除本轮加载器没有返回的所有文档 | 加载器必须返回全量，否则会误删 |
| scoped_full | 只清理本轮见过的来源 | 在内存里跟踪来源，千万级文档要并行 |

两个坑。full 模式下，「the loader should be returning the entire dataset, and not just a subset」，否则会删掉不该删的；记录管理器的时间戳要取服务端的单调时钟，「otherwise there may be data loss when cleaning up old documents」。还有一条容易漏：换了嵌入模型，整个索引要重建，LangChain 为此提供了 `force_update`。重建一次要花多少钱、多长时间，这次没有取到量化的一手数据。

**面试怎么答。** 三件事说清：每个文档有稳定的标识和内容哈希，变了就更新、没变就跳过；删除和过期靠清理策略，按来源范围清理最稳；"新鲜"取决于管道的延迟，从文档改完到向量可检索隔了多久，要能说出一个数。

三、检索时的权限过滤：租户隔离与文档级权限
------

先分清两类需求：租户之间互相看不见，是隔离；同一租户内按用户、角色、群组细分谁能读哪篇，是文档级权限。各家向量库的做法差别不小：

| 向量库 | 租户隔离怎么做 | 要注意的 |
|---|---|---|
| Qdrant | 尽量所有租户放一个集合，按载荷字段过滤；只有「a limited number of tenants that need strict isolation」才一租户一集合 | 不带租户过滤的全局查询更慢；数组字段上的多个条件默认可以匹配不同元素，要"同一元素同时满足"得用嵌套对象过滤 |
| Weaviate | 每个租户存在独立分片，「Data stored in one tenant is not visible to another tenant」 | 默认关闭；自动建租户有拼错名字造出一堆租户的风险 |
| Milvus | 数据库、集合、分区、分区键四级，默认上限从 64 个到数百万个租户 | 分区级和分区键级不支持角色权限，分区键级隔离相对弱 |
| pgvector | 共享同一个近似索引时，一个租户的向量会影响其他租户的召回 | 要隔离就用分区或分表 |
| Elasticsearch | 在角色上用一条查询定义「the documents that each role can access」 | 角色不写文档级权限就等于能读全部；不作用于写接口 |

pgvector 那一条值得多说一句，因为它揭示的是近似检索的通病：「With approximate indexes, filtering is applied *after* the index is scanned. If a condition matches 10% of rows, with HNSW and the default `hnsw.ef_search` of 40, only 4 rows will match on average.」条件过滤得很窄时，先扫索引再过滤会漏掉本该命中的文档；解法是开迭代扫描，或者数据量不大时先在过滤列上建普通索引，走精确检索。

**面试怎么答。** 租户隔离按规模和合规要求选：租户少而隔离严的，一租户一集合或一数据库；租户多的，单集合加过滤，并注意过滤字段要建索引。文档级权限在检索条件里带上用户或角色，别检索完再在应用层过滤——那样既慢，又容易把过滤漏掉。检索时的权限要和身份链一起设计，见[智能体的身份链与工具安全](../agent/智能体的身份链与工具安全.md)。

四、RAG 评测：检索侧和生成侧分开评
------

**检索侧。** 最简单的两个指标是命中率和倒数排名：检索结果里只要有任意一个期望文档就算命中，倒数排名默认取第一个相关文档的排名倒数。RAGAS 分得更细：上下文精确率看相关块有没有排在前面，「the mean of the precision@k for each chunk in the context」；上下文召回率看有没有漏，原文是「It focuses on not missing important results」，但计算时必须有参考答案。Anthropic 在上下文检索那篇文章里用的指标很直白：「1 minus recall@20」，也就是前 20 个块里没捞到相关文档的比例。

**生成侧。** RAGAS 的忠实度衡量回答和检索上下文在事实上有多一致，算法是把回答拆成一条条断言，数有多少条能被上下文支撑；答案相关性看回答有没有直接回应问题，「does not take into account factuality, but penalises cases where the answer is incomplete」。TruLens 把它归纳成三元组：「context relevance, groundedness and answer relevance」，三项都过，才能说应用在知识库范围内没有幻觉。

| 工具 | 定位 |
|---|---|
| RAGAS | 无需参考答案的评测框架，覆盖检索、忠实使用上下文、生成三个维度；也做测试集生成 |
| TruLens | 以三元组为核心，按 RAG 架构的每条边分别评幻觉 |
| LlamaIndex Evaluators | 响应评测、问题生成、检索评测三块 |
| LangSmith | 用数据集和标准给输出打分，对比版本、抓回归；线上评测器自动跑在生产轨迹上 |

**模型当裁判的风险。** 已知的偏差是位置、冗长和自我偏好；校准的参考数字来自 RAGAS 的论文——和人类标注的一致率，忠实度 0.95、答案相关性 0.78、上下文相关性 0.70，但数据集只有 50 个维基页面。工程上的校准办法，LangSmith 文档给了一条：「LangSmith allows you to collect human corrections on evaluator scores. With this selection enabled, corrections are then inserted automatically as few-shot examples into your prompt.」

**没有标注答案怎么评。** 两条路：合成测试集，RAGAS 用知识图谱的方法生成，从文档里抽出关系再生成问题，抽取器可以按领域自定义；或者只用不需要参考的指标，忠实度、上下文相关性、答案相关性都不需要标签，但检索侧的召回率仍然需要。

五、四种失败模式和对策
------

| 失败模式 | 根因 | 对策 |
|---|---|---|
| 检索不到 | 分块时丢了上下文 | 给每块加上下文再嵌入；补关键词检索；重排 |
| 检索到但没用上 | 相关信息在长上下文中间，或被无关内容带偏 | 控制送进窗口的位置和数量；过滤无关段落 |
| 上下文冲突 | 检索到的内容和模型已有的知识冲突 | 明确以检索内容为准，冲突时让模型说出来 |
| 多版本并存 | 旧版本没清理 | 清理策略按来源范围走；文档带版本和过期时间 |

第一条有数字。Anthropic 对上下文检索的自测是：top-20 检索失败率基线 5.7%，只加上下文嵌入降到 3.7%，再加关键词检索降到 2.9%，再加重排降到 1.9%。代价是一次性的生成成本，按他们的假设是每百万文档 token 1.02 美元。第二条的权威说法来自 Lost in the Middle 一文：性能在相关信息位于开头或结尾时最高，在中间时「significantly degrades」，对号称长上下文的模型也一样。无关的检索内容不只是浪费 token，它会降低准确率。

第三、四条的来源比前两条薄：上下文冲突只取到"检索内容与模型参数知识冲突"这一种，证据之间互相冲突没有专门来源；多版本并存只有 LangChain 清理模式的间接证据。

六、进阶模式一句话
------

* **Agentic RAG**：让智能体自己决定检索什么、要不要再检索；
* **Self-RAG**：按需检索并自我反思，而不是固定取若干段；
* **Corrective RAG**：给检索到的文档打置信度，低了对症处理，必要时用网页搜索补充；
* **上下文检索**：Anthropic 的做法，给每块生成一段说明它所属上下文的文字再嵌入；
* **GraphRAG**：见本系列的[第四篇](GraphRAG与知识图谱检索-多跳问题的解法.md)。

七、和库里其他篇怎么接
------

* 检索链路怎么搭、怎么切，见[体系篇](RAG体系与项目定位.md)和[切分篇](RAG切分策略实战.md)；
* 各向量库的选型，见[向量检索选型](向量检索选型-pgvector-Redis-Milvus-Qdrant.md)；本篇第三节的权限过滤是选型之后才冒出来的问题；
* 评测和智能体的评测体系是一套方法，RAG 评测只是其中一个场景，通用的评测集、裁判校准、上线门禁见 agent 目录的[评测与可观测](../agent/Agent评测与可观测-guards与成本.md)；
* 上下文为什么丢、窗口里的东西怎么排，见上下文工程系列的[总览篇](../上下文工程/上下文工程总览-窗口里该放什么.md)。

八、追问链
------

* PDF 里有图片或扫描内容怎么处理？→ 先看有没有文本层：没有就走字符识别或视觉模型；有文本层但版面复杂的，加版面分析保住表格和阅读顺序；最后用指标评解析质量；
* 流水线和视觉模型哪条路线好？→ 常见文档和难例上流水线与专用模型更准，少见类型和模糊扫描上视觉模型更稳；多栏和阅读顺序是共同的难点；
* 知识库怎么保持新鲜？→ 文档标识加内容哈希，变了就更新；删除靠清理策略，按来源范围清理最稳；能说出从改完到可检索的延迟；
* 多个用户的数据怎么隔离？→ 租户隔离按规模和合规要求选向量库的做法；文档级权限放进检索条件，别在应用层事后过滤；注意近似检索先扫索引后过滤会漏；
* RAG 怎么评测？→ 检索侧看命中、排序、有没有漏；生成侧看忠实度和相关性；分开评，才知道问题出在哪一侧；
* 模型当裁判靠谱吗？→ 校准之后才靠谱：和人工标注对一遍一致率，收集纠正当少样本示例；注意位置和长度偏差；
* 检索到了但回答没用上怎么办？→ 相关信息放窗口的开头或结尾，无关的段落别送进去；无关内容会降低准确率。

一句话总结
------

**解析先看文本层，更新靠标识加哈希，权限放进检索条件，评测把检索和生成分开——这四件事做扎实，RAG 才从演示变成系统。**

面试官视角小结
------

RAG 这道题，大部分人能讲清检索链路的四步，区分度在链路之后的工程事。问"文档怎么解析"，答得出两类 PDF 和两条路线、知道阅读顺序是多栏文档的难点的，是真正处理过脏文档；问"知识库怎么更新"，说得出标识、哈希、清理策略和新鲜度延迟的，是上过线。权限那一问最容易露馅：在应用层检索完再过滤的候选人，多半没想过近似检索先扫索引后过滤会漏。最高的信号是评测——把检索侧和生成分开评、说得出裁判要和人工校准的，是知道 RAG 的效果要靠数字管，不是靠肉眼看几篇。

> 2026-11 新增（学习整理篇 · 「rag」系列第 5 篇）。
