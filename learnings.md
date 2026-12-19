# 从 6 篇爱思唯尔顶级综述中学到了什么

依据：`/workspace/elsevier-reviews/` 下 6 篇综述的 PDF 与文本提取（按阅读顺序重排的文本用于读正文，保留版面的文本用于核对双栏标题）。所有题名、作者、期刊、年份、章节名和图、表、Box 编号均已对照原文核实。先前的比较笔记（`review-opinion.md`）仅作参照，其中关于页码的说法未逐一复核，本文改用章节号定位。

## 0. 六篇样本

| # | 题名 | 作者 | 期刊，年 | 篇幅 | 类型 |
|---|---|---|---|---|---|
| A | Concepts and new developments in droplet-based single cell multi-omics | Arthur Chow, Caleb A. Lareau | *Trends in Biotechnology* 42(11), 2024 | 17 页 | 概念型短综述 |
| B | Drug delivery strategies through 3D-printed calcium phosphate | Vishal S. Chaudhari, Priya Kushram, Susmita Bose | *Trends in Biotechnology* 42(11), 2024 | 14 页 | 策略型短综述 |
| C | Global review of human-induced earthquakes（Invited review） | Gillian R. Foulger, Miles P. Wilson, Jon G. Gluyas, Bruce R. Julian, Richard J. Davies | *Earth-Science Reviews* 178 (2018) 438–514 | 77 页 | 数据库型全球综述 |
| D | Laboratory experiments on fault behavior towards better understanding of injection-induced seismicity in geoenergy systems | Yinlin Ji, Hannes Hofmann, Kang Duan, Arno Zang | *Earth-Science Reviews* 226 (2022) 103916 | 24 页 | 因素导向的实验综述 |
| E | Topology in soft and biological matter | Luca Tubiana 等（多作者） | *Physics Reports* 1075 (2024) 1–137 | 137 页 | 跨领域概念综述 |
| F | String cosmology: From the early universe to today | Michele Cicoli, Joseph P. Conlon, Anshuman Maharana, Susha Parameswaran, Fernando Quevedo, Ivonne Zavala | *Physics Reports* 1059 (2024) 1–155 | 155 页 | 长篇理论综述 |

六篇的体裁差别很大：两篇 Trends 短综述十几页，两篇 Physics Reports 超过百页。能迁移的不是它们的篇幅或栏目格式，而是下面这些组织论证的方式。

## 1. 统领问题与定位

- **A 的统领框架最鲜明。** Box 1 先写出一个“理想情形”：每个液滴只装一个细胞，每个细胞只对应一个条形码，液滴中没有来自其他细胞的核酸。正文说明大多数下游分析依赖这些假设，违反假设会干扰解读。四个主题小节各在开头用固定的两行给出 **Baseline**（原有假设）和 **New developments**（新进展），例如“Baseline: at most, one cell must be loaded into a droplet…”。结尾从四个案例提炼出两条认识。
- **D 在引言中单设“术语澄清”（1.3）和“范围与结构”（1.4）。** 1.3 区分 fault/fracture、reactivation/activation、induced/triggered；1.4 说明本文只针对实验室研究、不针对天然地震，并预告四步结构。
- **C 在 1.2 节定义 induced、triggered、stimulated、nuisance 等术语**，并在引言末尾说明全文按人为活动的类型组织。
- **E 的摘要直接说明动机**：各子领域术语不同，结果“confined to their own particular fields”，综述的目的是降低领域之间的壁垒。
- **F 在引言末尾逐节预告内容**，并说明第 4 节会给出一张“report card”式的表格，比较各模型与观测的吻合程度。

启示：好的综述在开头就交代三件事：要回答什么问题、用哪些术语和定义、按什么结构展开。概念型综述可以把“被检验的前提”本身当作统领线索。

## 2. 分类体系与比较基准

- **C 先交代数据能说明什么，再做统计。** 1.7 节列出建库的困难：漏报、表述含糊（如“Seismicity is not reported”）、缺少运行参数、难以判断是否为诱发、多种人为过程同时进行、震级标度不统一、监测台网不足、定位精度差。表 1 列出数据库字段。数据库收录所有“被提出”为人为诱发的案例，不按可信度筛选，作者称之为 caveat emptor。
- **D 用应力路径区分试验类型。** 第 3 节区分位移驱动与注入驱动的剪切试验，图 5、图 6 分别画出两类试验的应力路径，图 7 对比完全排水与局部不排水条件下的破裂机制。表 1、表 2 分别汇总两类试验，列项相同：实验装置、岩性、断层类型、应力路径、主要观察、文献。
- **B 先讲影响因素，再讲干预策略。** “Controlled release from 3DP CaP”一节按基体特征、药物性质说明释放行为，图 2 用鱼骨图归纳影响因素；下一节“Strategies to control…”转向调控方法，图 3 给出策略总览。
- **A 的比较基准就是每节开头的 Baseline。** 各节都在同一格式下回答：原来默认的前提是什么，新方法如何放宽它。

启示：分类维度应来自研究对象本身的差异（驱动方式、排水条件、假设前提、数据完整度），而不是来自作者或发表年份。在汇总证据之前，先说明比较的基准和数据的局限。

## 3. 按问题或机制组织，而不是按作者罗列

- **D** 第 4 节按六类因素组织：断层性质、应力状态、温度、流体物理性质、流体化学、注入方案。每类因素下把多项研究放在一起比较。
- **A** 按四个概念问题组织，每个问题对应一幅图和一个 Box。
- **C** 按人为活动类型组织（地表作业、地下开采、地下注入、爆炸），每一大类末尾设一个 summary 小节（2.3、3.5、4.2.4）。第 7 节“Discussion and conclusions”改用问题作小标题：7.1 How common are induced earthquakes? 7.3 How much stress loading is required…? 7.4 How large are induced earthquakes? 7.5 Natural or induced? 7.6 Why are earthquakes induced by some industrial projects and not others?
- **E** 第 2、3 节先建立各领域共用的数学和物理概念，第 4–7 节分别讨论聚合物、基因组、蛋白质、复杂流体，每个专题末尾有本专题的 Outlook（4.3、5.4、6.11、7.10）。
- **F** 按宇宙演化阶段组织：宇宙学基础、模场、暴胀、暴胀后、暗能量、替代方案，最后是 Outlook。

启示：章节标题最好是因素、问题或机制。讨论部分用问句作标题，能迫使作者给出判断，而不是继续罗列文献。

## 4. 证据分级与矛盾处理

- **D 4.6 节是处理相反结果的范例。** 作者先指出循环注入能否降低诱发地震风险“remains highly debated”：Noël 等（2019）发现循环加压使滑移由稳定转为不稳定；Ji 等（2021b, 2021d）则发现循环注入降低了流体超压比和最大地震矩。随后给出条件解释：“The contradictory conclusions … are primarily due to the drainage condition of the fault.”第 5 节小结重复这一归因，第 6 节第 (6) 条开放问题提出：研究从不排水到排水过渡条件下的滑移转变，“can also help to reconcile the current opposite findings”。矛盾由此被转化为一个可检验的问题。
- **D 还区分了证据的来源条件。** 摘要指出，多数剪切试验在位移驱动条件下完成，注入驱动的试验较少。第 5 节指出，位移驱动试验表明多数储层条件下以无震变形为主，这与多数诱发地震位于上地壳的观测“in direct contradiction”，并由此说明需要开展注入驱动试验。第 5 节对流体黏度的影响写道，趋势因多种因素而异，“should be conducted under site-specific conditions”。
- **C 区分“已报告”与“实际发生”。** 7.1 节指出漏报严重：“The absence of reports of seismicity does not correspond to an absence of seismicity.”作者根据图 111 高震级端的线性分布估计漏报比例：M~4 约 30%，M~3 约 60%，M~2 约 90%（表 4）。在第 6 节，作者因报告数据存在偏差而不计算相关系数，只讨论 MMAX 的上界与各参数的关系。7.5 节说明各案例的证据强度差别很大，并列出前人提出的判别问题（表 7）。
- **F 的结尾坦诚评价自身领域。** 作者写道，尽管已构建了许多弦论暴胀模型，“none of them are particularly compelling”；对于沼泽地猜想，基础较牢固的猜想观测意义最小，观测意义大的猜想则更具推测性。

启示：遇到相反结果，依次追问三点：各项研究的条件是否相同，差异能否归因于某个可检验的条件，需要什么新观测才能判定。报告数据的缺失和不完整本身应被当作证据的一部分来讨论。结论的强度应与证据的强度相匹配。

## 5. 图表的信息架构

| 论文 | 做法 | 图表承担的功能 |
|---|---|---|
| A | 图 1–4 分别对应四个主题，Box 1 总括假设与新进展，Box 2–5 展开各主题的方法细节 | 每幅图回答一个概念问题；Box 承接细节，正文保持主线 |
| B | 图 2 鱼骨图归纳影响因素；图 3 总览调控策略；表 1 按载体组成、打印方法、药物、控释机制列研究；表 2 按 BCS 分类列出药物及对应策略；Box 1 介绍释放动力学模型 | 影响因素与干预策略分开呈现；两张表分别回答“机制是什么”和“该选什么策略” |
| C | 表 1 列数据库字段；表 3 统计各类项目总数与报告有地震的项目数；表 4 估计漏报；图 84–90 为全球和区域分布图；图 91–108 为 MMAX 与各参数的散点图 | 先说明数据来源和局限，再用跨案例图寻找规律 |
| D | 图 5、6 画应力路径；图 7 对比排水条件；表 1、2 以相同列项分别汇总两类试验 | 图给出分类框架，表把每项试验对应到框架中 |
| F | 表 4 在同一基准（Ne ≃ 52）下比较主要弦论暴胀模型对 ns 和 r 的预测 | 在共同基准下并列比较不同模型 |

启示：每幅图、每张表都应回答一个明确的问题。比较表应有统一的列项，并注明比较基准。示意性的分类图与汇总证据的表格应分工明确。

## 6. 摘要、结论与展望

- **摘要。** D 的摘要依次写背景、范围、主要发现（位移驱动试验多、注入驱动试验少）、已取得的认识、仍待解决的问题，并举出三个具体的开放问题。C 的摘要给出具体数字：700 多个案例，漏报比例，MMAX 与项目规模的相关方向，各类活动对应的最大震级。A 的摘要说明综述聚焦四项创新，并提出技术开发原则与设计、基准测试、应用方面的指导。B 的摘要列出五类策略。
- **结论与展望分开。** D 第 5 节“Summary of recent advances”按六类因素归纳已有认识，第 6 节“Open questions and future perspectives”列出 7 个具体问题，每个问题都说明为何重要、可用什么手段研究，第 7 节“Conclusions”简短收束。C 第 6 节“Summary”归纳跨案例规律，第 7 节以问题为标题展开讨论。
- **展望的具体程度。** D 的开放问题指明了条件（如不排水条件、热液条件）和观测手段（如光纤压力传感器）。A 的 Outstanding questions 是四个面向新方法的检验性问题，例如新方法是否已验证测量的是单细胞。B 的 Outstanding questions 涉及体内药代、安全性和标准化。F 的 Outlook 回到尚未解决的根本问题，如宇宙学奇点、de Sitter 空间的显式实现。E 把各专题的局限放在各自的 Outlook 中，第 8 节集中讨论跨领域联系和前瞻。
- **栏目差异。** 两篇 Trends 短综述有 Highlights、Glossary、Outstanding questions 等固定栏目，这些格式不必照搬，但其功能可以借鉴：Highlights 提示核心信息，Glossary 集中定义术语，Outstanding questions 把展望写成可回答的问题。

## 7. 可迁移的核心原则（摘要）

1. 用一个统领问题或统领框架组织全文，并在引言中交代范围、术语和结构。
2. 分类依据来自研究对象的差异，汇总证据前先说明比较基准和数据局限。
3. 按因素、问题或机制组织章节，避免按作者或年份罗列。
4. 对相反结果给出条件解释，并把无法判定的分歧转化为可检验的问题。
5. 区分证据的来源条件，“未报告”不等于“未发生”，结论强度与证据强度相匹配。
6. 每幅图、每张表回答一个问题，比较表使用统一列项和共同基准。
7. 先归纳已有认识，再提出待解问题；展望要具体到条件、手段或可回答的问题。
