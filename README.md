# academic-review-writing：学术综述写作技能

一套通用的学术综述写作、重组、评审与修改方法，适用于中英文、理工科与交叉学科的综述论文。方法从 6 篇爱思唯尔（Elsevier）顶级期刊综述中提炼。

A reusable skill for drafting, restructuring, auditing, and revising academic review papers in Chinese or English. The principles are distilled from six Elsevier review articles published in *Trends in Biotechnology*, *Earth-Science Reviews*, and *Physics Reports*.

## 核心思路

综述的价值在于综合判断，而不在于罗列文献。本技能围绕七个原则组织：

1. 用一个统领问题组织全文，并交代范围、术语和结构。
2. 先确定比较基准和分类框架，再汇总证据。
3. 按问题、因素或机制组织章节，避免按作者罗列。
4. 对相反结果给出条件解释，并把无法判定的分歧转化为可检验的问题。
5. 区分证据的来源条件，使结论强度与证据强度匹配。
6. 每幅图、每张表回答一个明确的问题。
7. 先归纳已有认识，再提出具体的待解问题。

## 标杆来源

| 题名 | 作者 | 期刊，年 |
|---|---|---|
| Concepts and new developments in droplet-based single cell multi-omics | Arthur Chow, Caleb A. Lareau | *Trends in Biotechnology* 42(11), 2024 |
| Drug delivery strategies through 3D-printed calcium phosphate | Vishal S. Chaudhari, Priya Kushram, Susmita Bose | *Trends in Biotechnology* 42(11), 2024 |
| Global review of human-induced earthquakes | Gillian R. Foulger, Miles P. Wilson, Jon G. Gluyas, Bruce R. Julian, Richard J. Davies | *Earth-Science Reviews* 178 (2018) 438–514 |
| Laboratory experiments on fault behavior towards better understanding of injection-induced seismicity in geoenergy systems | Yinlin Ji, Hannes Hofmann, Kang Duan, Arno Zang | *Earth-Science Reviews* 226 (2022) 103916 |
| Topology in soft and biological matter | Luca Tubiana 等 | *Physics Reports* 1075 (2024) 1–137 |
| String cosmology: From the early universe to today | Michele Cicoli, Joseph P. Conlon, Anshuman Maharana, Susha Parameswaran, Fernando Quevedo, Ivonne Zavala | *Physics Reports* 1059 (2024) 1–155 |

各篇的具体写法见 [`skill/references/elsevier-benchmarks.md`](skill/references/elsevier-benchmarks.md)。本仓库不包含原文 PDF。

## 目录结构

```
.
├── README.md
├── learnings.md                              # 从 6 篇综述中学到的写作原则（中文分析）
└── skill/
    ├── SKILL.md                              # 技能主体：写作与修改流程
    └── references/
        ├── elsevier-benchmarks.md            # 6 篇标杆综述的结构与写法
        └── self-audit-checklist.md           # 投稿前自查清单
```

## 使用方法

### 作为 Cursor / Agent 技能

将 `skill/` 目录复制为技能目录（目录名可用 `academic-review-writing`），或通过支持技能导入的工具加载 `skill/SKILL.md`。之后可以这样提出请求：

- “按 academic-review-writing 重写这篇综述的大纲。”
- “用这个技能检查我的综述稿，列出问题。”
- “根据审稿意见修改这篇综述，并给出修改说明。”

### 人工使用

1. 阅读 [`learnings.md`](learnings.md)，了解各项原则及其出处。
2. 按 [`skill/SKILL.md`](skill/SKILL.md) 的步骤写作或修改。
3. 投稿前按 [`skill/references/self-audit-checklist.md`](skill/references/self-audit-checklist.md) 逐项检查。

## 许可

如需公开分享，请由作者选择许可协议。标杆论文的著作权归原作者和出版者所有，本仓库只包含对其写作方法的分析。
