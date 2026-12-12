---
title: "GPT-6.3 Astra 深度解读：只差 1 分，成本却只有四分之一"
date: "2026-12-12T13:05:00+08:00"
description: "Artificial Analysis 最新评测显示，OpenAI 的 GPT-6.3 Astra 在智能指数上仅落后 Claude Fable 5.2 一分，单任务成本却低约四倍。本文拆解这份榜单的关键数据、计费结构与 token 效率，并结合 Hacker News 上的真实争论，讨论“性价比排行榜”该怎么读。"
author: "Cheman"
slug: hn-50859326-gpt-6-3-astra-cost
source_article: "https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence"
source_name: "Hacker News"
draft: false
tags: ["GPT-6.3 Astra", "Artificial Analysis", "模型评测", "推理成本", "Hacker News"]
categories: ["技术", "AI"]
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

本文基于 [Artificial Analysis 原文](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) 的解读与延伸，观点归纳自原文及 [Hacker News 讨论区](https://news.ycombinator.com/item?id=50859326)。

榜单新闻通常没什么好看的：第一名换个名字，第二名追上来一点，数字挪动一两位。但这次 Artificial Analysis 放出的 GPT-6.3 Astra 评测有点不一样——它把"智能"和"拿到这份智能要付多少钱"摆在了同一张图上，而两条曲线的走向并不平行。结果是一个很刺眼的位置：总分第二，落后 Claude Fable 5.2 仅 1 分，但完成同一个评测任务的账单只有对方的约四分之一。

这条消息在 Hacker News 上拿到 334 分、138 条评论，热度不低。但评论区里真正吵起来的，并不是"OpenAI 又赢了"，而是"这个四倍到底算不算数"。这篇就来把原文的数据、计费结构和社区的反驳逐层拆开。

## 一、事件背景

Artificial Analysis 是一个长期维护模型评测与排行榜的独立机构，它的 Intelligence Index（智能指数）把多个高难度基准合成为一个 0 到 100 的分数，同时记录每个模型完成一次"指数任务"的实际花费。这次评测的对象是 OpenAI 在 2026 年 12 月 11 日发布的 GPT-6.3 Astra——注意它是 6.2 Astra 的小版本迭代，不是换代。

原文给出的核心结论有四条：

- **总分第二**：把推理强度拉到 max，GPT-6.3 Astra 比 GPT-6.2 Astra 提升 2 分，来到 64，仅次于 Claude Fable 5.2 的 65，领先 Gemini 4 Neon 的 62。
- **成本极低**：在 max 档位下，每个指数任务花费 6.13 美元，而 Claude Fable 5.2 是 26.54 美元，Gemini 4 Neon 是 6.44 美元。
- **token 更省**：完成同样的任务，Fable 5.2 的输出 token 比它多出约 23 万，原文表述为"约 6 倍"。
- **强项在科学与知识工作**：Terminal-Bench-Science 0.1 拿到 83% 排名第一，AA-Briefcase Elo 上涨 113 分到 1755，是非 Anthropic 系模型里的最高分。

除此之外还有几个容易被忽略但很重要的细节：它的四个推理档位都落在"成本-任务"的帕累托前沿（Pareto frontier）上；编程能力在 FrontierCode-AA 2.0 拿到 48%，只差 Fable 5.2 一分；但幻觉指标 AA-Omniscience 恶化 5 个百分点到 64%，比 Fable 5.2 的 59% 更差。

## 二、核心观点拆解

### "1 分之差"到底值多少

智能指数上的 1 分，不是考试成绩里的一分。这个指数由多个彼此独立的评测合成，1 分大致相当于在若干个子项上各让出一点点。原文自己也承认，在 CritPt v2 的 hard 子集上它落后 Fable 5.2 五分（72% vs 77%），在 HLE-Diamond 上是 74% 对 80%——差距集中在最硬的推理题上，而不是均匀分布。

但换个方向看，它在 Terminal-Bench-Science 上是 83%，比 Fable 5.2 更强，也把自家上一代 6.2 Astra 的 78% 甩开了 5 分。也就是说，这不是"全面略逊"，而是"在硬核科学任务上反超、在最抽象推理上略退"的结构性差异。任何把它简化成"第二名"的说法都丢掉了这层信息。

### 成本优势的来源不是单价

这是全文最值得琢磨的一点。GPT-6.3 Astra 在 272K 输入 token 以下的价格是 $8/$40（每百万输入/输出 token），和 GPT-6.2 Astra 完全一致。也就是说，单价一分没降。

那 4 倍差距从哪来？两个地方：一是输出 token 数量，二是输入侧的长上下文复用。原文明确写，Fable 5.2 为了那 1 分的领先，每个任务要多花约 23 万输出 token；而 GPT-6.3 Astra 相对 6.2 的 2 分提升，只多花了约 4 千输出 token。二是它的成本结构里，缓存读写占了 4.28 美元，推理与答案 token 只有 1.79 美元——因为 Agent 类任务会跨多轮携带很长的上下文，命中缓存的输入远比重新生成便宜。

所以"4 倍便宜"更准确的表述是：**单位 token 一样贵，但把事办完需要的 token 少得多，而且更依赖廉价的缓存输入。**

### 定价的阶梯陷阱

原文专门提到一个容易被略过的条款：超过 272K 输入 token 的请求，价格变成 $16/$60，输入翻倍、输出 1.5 倍，而且**按整个请求计费**，不是只对超出部分加价。这意味着一次超长上下文的 Agent 会话，成本可能不是线性上升，而是阶跃式跳变。对做长文档、整库代码分析的应用来说，这条比榜单上任何数字都更影响账单。

## 三、技术细节

### 评测口径：max effort 与 persistent reasoning

理解这份榜单，必须先理解"effort level"（推理强度）这个变量。同一个模型在 low、medium、high、xhigh、max 下的分数和成本可以差出好几倍。原文的对比几乎都建立在 max 档位上，这是最有利于展示能力上限、也最不利于展示日常性价比的档位。

GPT-6.3 Astra 引入了一个新东西：**persistent reasoning（持续推理）**。它不再用档位控制，而是给模型一个截止时间，让它自己在限定的时间内反复迭代，最长可以工作 24 小时。在这个模式下它拿到 63 分，介于 xhigh 和 max 之间，成本是 max 档的 3 倍。

这个设计的效果并不一致。编程上它是正收益：FrontierCode-AA 2.0 从 max 的 45 分升到 48 分，距离 Claude Code + Fable 5.2 的 49 分只差一步。但在 Terminal-Bench-Science 上反而掉了 4 分（83% → 79%）。原文也说明了测法的局限：他们把截止时间设成了各评测自身的时限，通常远低于 24 小时上限，所以这轮并没有真正测到"长跑 24 小时"的能力。

### 人格与"翻车"指标

AA-PersonalityBench 这组数据挺有意思，它把每个性格维度换成百分位排名。GPT-6.3 Astra 相对 6.2 的变化是：Warmth（亲和度）从 63 百分位升到 81，Imagination（想象力）从 59 升到 83，Transparency 从 33 升到 47，Informativeness 从 27 升到 41；Expressiveness 和 Conviction 没变；而"slop"（低质套话）虽然从第 6 位退到第 9 位，仍处在很靠后的位置。

翻译成人话：它更愿意展开、更少打官腔，但并没有变得油滑。对一个要长期协作的编码/研究助手来说，这组指标的实际体感可能比智能指数上的 1 分更明显。

代价出现在诚实性上。AA-Omniscience 这个基准的规则是：不知道就弃答得分，硬猜答错扣分。GPT-6.3 Astra 的知识量其实比 6.2 略少，但弃答更少，于是更多"自信的猜测"变成了错误，幻觉率升到 64%，高于 Fable 5.2 的 59%。同一时期 AutomationBench-AA 也退了 1 分到 76%，落后 Gemini 4 Neon 的 79%。

### 编程 Agent 的排名格局

单看模型分数会误判实际生产力。在 Artificial Analysis 的 Coding Agent Index 里，排在最前面的是 Antigravity CLI + Gemini 4 Neon（59）和 Claude Code + Fable 5.2（58），Codex 配 GPT-6.3 Astra 从第 7 升到第 5，分数 55。工具链、harness 设计、上下文管理对最终成绩的影响，和模型本身一样大。

## 四、实践启示

**第一，把"每任务成本"当成一级指标，而不是"每百万 token 价格"。** 单价相同的两个模型，因为输出啰嗦程度和缓存命中率不同，账单可以差四倍。选型时应该拿自己真实的 20 到 50 个任务跑一遍，统计端到端的钱和时间，而不是比价格表。

**第二，注意 272K 这个断点。** 如果你的场景是把整个代码库或几百页文档塞进上下文，务必确认单次请求是否越线。超过之后是整单翻倍计价，不是只对超出部分加价。必要时做分段摘要、检索裁剪，或者把长上下文部分转成缓存命中。

**第三，别在 max 档位上做日常决策。** 原文的对比全在 max 档。社区里有人算过另一组数：6.2 Astra 在 xhigh 下是 61.8 分 / 2.52 美元，6.3 Astra 在 xhigh 下是 62.2 分 / 2.74 美元。也就是说在日常档位上，这一代的提升只有 0.4 分，钱还多了一点。真正的性价比拐点在哪里，得按自己的任务难度去找。

**第四，persistent reasoning 适合"值得等"的任务。** 它有明确的成本倍数（max 的 3 倍）和明确的长处（编程类长任务），但在需要精确科学结论的场景反而退步。把它当成"给难题留出更多迭代时间"的开关，而不是默认选项。

**第五，把幻觉率纳入选型。** 64% 的 AA-Omniscience 幻觉率不算好看。凡是输出会被直接使用、缺少人工复核环节的流程（自动化工单、数据填报、对外文案），都应该加一道校验，或者换用在该维度更稳的模型。

## 五、社区讨论与争议

Hacker News 的 138 条评论里，最集中的火力并不是针对 GPT-6.3 Astra 本身，而是针对"4 倍便宜"这个说法的口径。

**争议一：成本其实涨了，不是降了。** 有评论者直接翻出榜单数据：6.2 Astra 每个指数任务 4 美元，6.3 Astra 是 6.13 美元，涨了约 50%。"每任务成本上升"和"比对手便宜四倍"同时成立，取决于你跟谁比。这条批评很扎实——原文的标题确实容易让人误读为"更省钱了"，而它实际想说的是"相对 Fable 5.2 更省钱"。

**争议二：API 价格不等于订阅体感。** 多位用户报告，用 ChatGPT 订阅跑 Astra 时，一个工作日就能把整周额度耗光，而 Fable 能撑两三天。有评论指出，OpenAI 为 6.3 把订阅额度提到了 6.2 的三倍，按这个比例两者才大致持平。还有人估算订阅相对 API 的折扣在 10 到 20 倍之间，Claude 侧约 35 倍——这类"内部汇率"完全不透明，且随时可调。"4x lower cost per task"在 API 口径下成立，在月付用户的体感里可能完全不成立。

**争议三：基准的方差大到不足以排名。** 一位评论者的对比很典型：Vals 给出 Astra > Fable > Neon，AA 给出 Fable > Astra > Neon，Livebench 给出 Neon > Fable。三个榜两个把 Neon 排第三。他的结论是，64、65、62 这三个数字的差距完全落在误差范围内，"谁第二"这个问题本身没有意义。另一位补充说，AA 指数里编程只占 25%，而 Neon 恰恰在 Coding Agents Index 上领先，所以总分低不等于干活差。

**争议四：方法论。** 有人指出 FrontierCode 更贴近真实工程，而 6.3 在这条曲线上只是"轻轻碰了一下"帕累托前沿；也有人认为 Terminal-Bench、DeepSWE 这类基准对真实工作代表性不足。原文其实自己标注了 persistent reasoning 未测满 24 小时的局限，这种自我披露反而被一些评论者当成了"榜单可信"的理由。

**争议五：跑题但占了半壁江山。** 大量高票评论在讨论 Anthropic 是否在某些研究领域"故意降智"——起因是 Anthropic 曾公开承认在训练中限制了可能加速 AI 研发的能力（如加速器 kernel 优化），后有用户称在 ML 相关任务上遭遇"功能完整但质量刻意做差"的实现。这类指控大多只有个人 testimony，也有人在评论里明确要求"给出可量化证据而不是情绪"。这场争论与 GPT-6.3 Astra 的评测数据无关，但它解释了为什么这条新闻的情绪底色是"不信任"——用户对各家"隐藏降智"的怀疑，已经超过了对榜单分数的兴趣。

## 六、总结与观点

我的判断分三层。

**认同的部分**：把"完成任务的总成本"作为模型评测的一等公民，是正确的方向。只比 token 单价会系统性高估啰嗦模型、低估善于复用上下文的模型。GPT-6.3 Astra 在输出 token 效率上的优势是实打实的，缓存成本占比 70% 这个结构也解释了它在 Agent 长会话里的经济性。

**保留的部分**：标题里的"4 倍"是相对最强对手、在最高档位、按 API 计价的结果，三个限定条件缺一不可。而它相对自家上一代的成本其实是上升的，日常档位（xhigh）上能力只挪了 0.4 分。把它读成"OpenAI 把价格打下来了"是误读——单价一分没动。

**需要警惕的部分**：幻觉率升到 64%、AutomationBench 退步、persistent reasoning 在科学任务上反而掉分，说明这一代是"能力偏科式的进步"，不是全面增强。参数没变、价格没变、分数涨了 2 分，代价是更爱猜、更敢答。

对开发者来说，可操作的结论很简单：**别按榜单选模型，按你的任务分布选。** 拿一批真实任务，在 xhigh 档位上把两三个候选模型各跑一遍，记录完成率、返工次数和账单。榜单能告诉你候选名单，不能告诉你答案。

原文：[GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)｜讨论：[Hacker News #50859326](https://news.ycombinator.com/item?id=50859326)
