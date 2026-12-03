---
title: "Prelude 9B：欧盟 OpenEuroLLM 首个全开放模型，连训练数据都放出来了"
date: "2026-12-04T06:05:00+08:00"
description: "欧盟资助的 OpenEuroLLM 联盟发布首个模型 Prelude 9B：Qwen3 同款架构、Leonardo 超算 1024 卡训练约 10 万亿 token，权重、中间检查点、训练数据、代码与日志全部以 Apache 2.0 开放，被称为少见的端到端真开源。"
author: "Cheman"
slug: hn-prelude-9b-open-european-model
source_article: "https://openeurollm.eu/blog/prelude-announcement"
source_name: "Hacker News"
draft: false
tags: ["Prelude 9B", "OpenEuroLLM", "开源模型", "大语言模型", "多语言", "GitHub Trending"]
categories: ["技术", "开源"]
showToc: true
TocOpen: false
hidemeta: false
comments: false
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: true
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
---

今天在 Hacker News 上看到一条热度很高的讨论：**Prelude 9B**——欧盟联合体 OpenEuroLLM 发布的第一个开放模型，48 小时内拿下 597 分和 144 条评论。它火的理由不是跑分登顶，而是"彻底"二字：权重、训练数据、训练配置与代码、训练日志、评测结果，一口气全部以 Apache 2.0 放出。本文基于 [官方公告](https://openeurollm.eu/blog/prelude-announcement) 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论。

## 一、事件背景

OpenEuroLLM 是一个由欧盟"数字欧洲计划"（Digital Europe Programme，资助协议编号 101195233）共同出资的大模型联盟，目标很直白：给欧洲做一个真正属于自己的开放基础模型家族。Prelude 9B 是这个家族的"第一个音符"——一个 90 亿参数、纯文本的稠密基座模型（base model）。

这次发布之所以能冲上 HN 头部，在于它挑战了近两年行业的一条默认潜规则：所谓"开放模型"，多数时候只开放权重（open weights），训练数据、数据处理流程和训练细节要么遮遮掩掩，要么干脆不提。Prelude 9B 把整条链路都摊开了：

- **全量权重**：base、pre-anneal、post-anneal 三套检查点全部放出，外加训练过程中的中间检查点，instruct 版本标注制作中
- **训练数据**：数据目录与数据集本体公开（退火阶段的数据仍在打包中）
- **训练基建**：训练配置、代码、W&B（Weights & Biases）训练日志、评测框架与全部分数
- **协议**：以上全部 Apache 2.0，可商用

一句话概括：这不是又一个"开放权重"模型，而是目前少见的端到端可复现研究样本。

## 二、核心观点拆解

通读公告，可以提炼出五个核心信息。

**1. 技术路线不冒险，紧跟主流。** Prelude 9B 采用与 Qwen 3 一致的架构：36 层、稠密 decoder-only、embedding 与输出层不共享权重（untied embeddings）、RoPE 位置编码、WSD 训练调度。对研究用途来说，熟悉的架构意味着现成的工具链和实践经验都能直接复用。

**2. 训练规模扎实，但算不上惊人。** 模型在欧洲超算 Leonardo（位于 CINECA）上用 1,024 块 GPU 训练，语料约 10 万亿（10T）token。这个配置放在 2026 年的语境里属于"够用且诚实"的级别，联盟没有拿数字做营销。

**3. 数据配方主打"欧洲风味"。** 训练数据覆盖 35 种语言，总体配比是 80% 英文+数学+代码，剩下 20% 分给其余语言。分词器是为欧洲语言自训的 256k 词表 SentencePiece BPE（另有 128k 变体可选）。

**4. 成绩定位诚实。** 在 Belebele、Global MMLU、INCLUDE、MultiBLiMP、xHellaSwag 等多语言基准上，Prelude 在参评的开放模型中稳定处于第一梯队；在做过去污染（decontaminated）处理的英文基准上，与同规模的其他完全开放模型大体相当。联盟还单独给出了德语、挪威语、芬兰语三个语种的深度评测——选这三个语言多少有点"考试划重点"的意思，也说明多语言能力是这次发布的主叙事。

**5. 定位反复强调：这是基座，不是助手。** 未做指令微调、未做对齐、未做安全过滤，只做 next-token prediction，没有拒答行为也没有对话能力。官方明确警告：别把它直接当聊天机器人部署；流利不等于准确；知识截止 2025 年底。它的定位是下游微调与研究的地基，后训练版本"几周内"发布。

## 三、技术细节

### 架构与训练调度

Prelude 9B 沿用的 WSD（Warmup-Stable-Decay）调度值得多说两句。传统做法是全程恒定学习率最后线性衰减，而 WSD 分三段：先短促热身，再长时间维持较高学习率（stable 阶段），最后用少量数据快速退火（decay/annealing）把模型"压实"。这解释了发布里 pre-anneal 和 post-anneal 两套检查点的含义：stable 阶段结束时的模型和退火完成后的模型各存一份。

这个设计的实际好处是：stable 阶段的任何一个中间检查点，都可以用一小部分额外预算重新退火，衍生出不同数据配比或风格的变体。对研究社区而言，这些中间检查点加上全量训练日志，价值可能不亚于最终权重本身——你可以拿它们做学习率消融、退火策略对比，而不用从零烧 1,024 卡的算力。

### 分词器与上下文

为欧洲语言自训 256k 词表的 SentencePiece BPE，背后的考量是欧洲语言形态变化丰富（芬兰语、匈牙利语这类黏着语的词形组合极多），大词表能减少子词碎片、提高压缩率，对推理吞吐和长文本成本都友好。上下文长度方面，模型以 4K 训练，随后扩展到支持 256K token 的长上下文——注意这与词表的 256k 是两回事，一个管词表大小，一个管序列长度，公告里两个数字恰好相同，别混淆。

### 数据配方的来源清单

公开的配方几乎全是近年开放数据社区的成果：DCLM、Nemotron-CC、FinePDFs、HPLT 3.0、MultiSynt/MT、Starcoder、Olmo-mix、MegaMath、FineMath。粗略归类：英文网页精选集（DCLM、Nemotron-CC）、PDF 文档语料（FinePDFs）、欧洲多语言网页语料（HPLT 3.0）、代码（Starcoder）、数学（MegaMath、FineMath），外加合成与机器翻译类数据（MultiSynt/MT，从命名与联盟公开成果看属于合成数据方向）。

换句话说，Prelude 的意义之一，是把"完全用开放数据、不碰任何版权悬案，能把模型训到什么程度"这个问题，往前实实在在地推了一步。

## 四、实践启示

**怎么跑起来：** 官方称 transformers、vLLM、SGLang 均可开箱即用；权重按 prelude-base、prelude-pre-anneal、prelude-post-anneal 三个检查点发布，prelude-instruct 标注为 WIP。研究配置、代码与 W&B 日志也以独立仓库和项目页形式公开，评测有独立的 oellm-eval 框架与可视化面板。

**适合谁用：**

- **做多语言（尤其欧洲语言）微调的团队**：数据来源与训练过程全透明的欧洲语言基座目前几乎没有第二个选择，可以直接做继续预训练或领域微调
- **研究 WSD 调度与退火策略的人**：中间检查点 + 全量日志是现成的实验材料，不用自己烧卡
- **对合规有硬要求的项目**：Apache 2.0 + 数据来源可查，"模型从什么数据学来的"这个问题有明确答案，这在企业采购和公共部门场景里是稀缺属性

**要避开的坑：**

- 不要直接当助手用——没有指令微调与对齐，没有安全过滤，输出就是纯 next-token prediction
- 不要被流利度迷惑——官方原话是"流利不应被误认为准确"（fluency should not be mistaken for accuracy），小语种上尤其如此，务必配针对性评测
- 高资源语言表现最强，低资源语言需单独验证；官方自己对德/挪/芬做了深度评测，其他语言没有现成结论
- 知识截止 2025 年底，无实时信息、无工具调用，别拿它做时效性任务

## 五、社区讨论与争议

HN 评论区的讨论质量不错，几条代表性观点：

**"这才是真开源。"** 最高赞的讨论线围绕一个事实：训练数据也放出来了，这非常罕见。有网友直言受够了"open weights 被媒体和论坛当成 open source"的现状，认为 Prelude 9B 是少有的端到端真开放，"我们需要远比这更多的东西"。

**为什么别家不敢放数据？** 一条回复链指出：多数模型的训练数据包含版权内容，"获取可能合法，但再分发不一定合法"，所以根本放不出来。而 Prelude 敢放数据还有一个制度性原因——有评论者翻出了欧盟资助协议的条款：拿了欧盟的钱，就要接受透明度义务，交付物与材料可供公共传播使用。"这是协议的一部分。"这个视角很有意思：开源大模型的推进器，这次不是情怀，是预算条款。

**55TB 数据怎么分发？** 有人算账：该项目用了约 55TB 数据（其中七成以上是 token 二进制文件），"大多数组织负担不起这种量级的分发"。反驳立刻跟上：BitTorrent 分发、两块消费级硬盘就装得下，租个 seedbox 每月不到 200 欧元；还有人对比说这比 FineWeb-large（约 44TB）还大。技术上这不是问题，问题只在于愿不愿意。

**欧洲多语言值不值这个配比？** 有评论认为"一个小而通晓所有欧洲语言的开放模型意义重大"——欧盟有 24 种官方语言，算上方言和区域语言（巴斯克语、苏格兰语、威尔士语等）数量更多。但同一位评论者也表达了担忧（自称无证据、只是怀疑）：预训练可能过度侧重多语言，没有跟上把指令、推理和工具使用混入预训练的趋势；而且如今能力强的模型多是更大模型的蒸馏产物，"只靠后训练能不能达到，存疑。但保持乐观"。

**更大胆的期待：** 有人希望看到"LLM 界的 Linux 内核"——一个由企业贡献数据与代码、社区共同维护出世界级水平的开源模型。也有人把话题延伸到数据质量："LLM 只是对喂进去的数据做压缩，garbage in, garbage out"，要训出顶级模型就需要顶级数据；更有人畅想给开放语料配上类似 Wikipedia 的审阅界面，让人能查到"模型为什么这么回答"，甚至对语料提 PR 修正——开放数据不只是能下载，还得能治理。

## 六、总结与观点

我们的判断：

Prelude 9B 的价值，目前更多在**流程与制度层面**，而非模型能力层面。9B 规模、未后训练、10T token 配方，单看跑分并不惊艳；但"权重+数据+代码+日志"全量 Apache 2.0 放出，加上欧盟资助带来的强制透明，让它成为近期能见度最高的训练全过程样本。对研究者来说，中间检查点和训练日志的价值可能超过最终权重本身。

保留意见也有两条：一是上文社区提到的担忧确实存在——2026 年的强力小模型大多靠蒸馏和预训练阶段的能力注入，纯靠后训练能追到什么程度，要等 instruct 版本出来才有答案；二是退火阶段的数据还没打包完，"全量开放"承诺的最后一公里尚未交付，兑现速度值得观察。

接下来值得盯的：几周内的 post-trained 版本（直接检验这个底座的上限）、instruct 版本、以及社区复现训练后对数据配方的改进。如果你正需要找一个可复现、可审计、无版权悬案的欧洲多语言基座，Prelude 9B 目前是极少数认真候选之一。

原文：[Prelude 9B: the first open model from OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement) ｜ 讨论：[Hacker News](https://news.ycombinator.com/item?id=50749376)
