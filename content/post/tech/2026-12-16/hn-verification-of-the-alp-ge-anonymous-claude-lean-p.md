---
title: "41 条命题全部通过：MIT 独立复核 Alpöge–Anonymous–Claude 的 Lean 证明"
date: "2026-12-16T00:00:00+08:00"
description: "MIT 的 Andrew Sutherland 对 15 个 Lean 项目、约 1458 万行代码做了独立复核：7 日公布的 41 条命题全部通过检查，且仅依赖 Lean 的三条标准公理。本文梳理复核方法、关键数据与 Hacker News 上的主要争议。"
author: "Cheman"
slug: hn-verification-of-the-alp-ge-anonymous-claude-lean-p
source_article: "https://math.mit.edu/~drew/alpoge-anon-claude/index.html"
source_name: "Hacker News"
draft: false
tags: ["Lean", "形式化验证", "数学证明", "AI", "Hacker News"]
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

本文基于 <https://math.mit.edu/~drew/alpoge-anon-claude/index.html> 的解读与延伸，观点归纳自原文及 Hacker News 讨论（<https://news.ycombinator.com/item?id=50899093>）。

2026 年 12 月，数学圈和 AI 圈同时被一组 Lean 证明刷屏：Alpöge 等人公布了 41 条命题，随后收到的 15 个 Lean 项目被 MIT 的 Andrew Sutherland 逐一复核。结论很干脆——41 条全部通过，没有一条失败。但这组数字背后还有另一层讨论：14,577,554 行代码、被系统性混淆的命名、以及"Lean 编译通过"究竟能证明什么。这篇文章把技术细节和社区争议拆开来看。

## 一、事件背景

先把时间线摆清楚。

12 月 7 日，Alpöge 公开了 41 条 Lean 命题，打包为 `statements_only.tar.gz`（sha256 前缀 `8320c39d8c43ba74…`）。这份包只包含"要证明什么"，不包含证明本身。

12 月 12 日，15 个 Lean 项目送达。12 月 14 日 16:28 UTC，MIT 的 Andrew Sutherland 更新页面，宣布所有检查已完成。他特别注明，这些检查是"用 Claude Code 跑的"——复核者本人是数学家，执行层大量借助了 AI 工具。

复核结果发布在 Hacker News 后拿到 139 分、125 条评论，讨论热度远超一般的数学进展帖。原因不只在于结论本身，而在于它踩中了当下最敏感的几个话题：AI 参与数学发现、证明的可读性、学术优先权，以及"可验证"与"可理解"之间的裂缝。

## 二、核心观点拆解

原文的核心判断可以归纳成四句话。

**第一，范围明确。** 复核对象是 12 日收到的 15 个 Lean 项目，对照的是 7 日公布的 41 条命题。所有检查已结束，不是抽样，不是部分完成。

**第二，结果全绿。** 41 条命题在 15 个项目中都找到了对应的定理，每条至少有一个定理的陈述与公布版本一致；其中 15 条是"命名分件"形式，即一条命题被拆成多个带名字的子命题分别证明。41 条全部通过已完成的每一项检查，没有一条失败。

**第三，技术门槛卡得很死。** 每个目标都比对了命题陈述，确认证明只依赖 Lean 的三条标准公理（`propext`、`Classical.choice`、`Quot.sound`），并由 Lean 内核接受。换句话说，不是"看起来像证明"，而是内核层面通过。

**第四，也是最容易被忽略的一句：** 这些检查说明 Lean 接受了对这些命题的证明；至于命题本身是否表达了人们想要表达的意思，是另一个问题，本次复核并未解决。原文把这句话单独拎出来，等于主动划清了"证明正确"与"语义正确"的边界。

规模数据同样值得注意：15 个项目合计 100,327 个模块、14,577,554 行 Lean 代码，全部建立在 Mathlib 之上。源码以 14 个 tarball（225 MB）的形式发布，附带哈希。

## 三、技术细节

### 复核流水线长什么样

Sutherland 的流程可以拆成五步：

1. 在沙箱中构建每个项目，避免构建环境互相污染；
2. 把项目中的定理陈述与 7 日公布的 41 条命题逐条比对；
3. 用多个相互独立的证明检查器重新检查，降低单一实现 bug 被利用的风险；
4. 记录日志、输入与导出哈希，并在 13 日做了 RFC 3161 时间戳；
5. 把结果、日志和导出文件公开在项目页上。

原文还提到两项衔接工作：把已公布的 abc 与 ERH 命题桥接到 Formal Conjectures 中对应的陈述。这一步的意义在于，让"待证命题"本身也进入可机检、可对照的公共形式化体系，而不是停留在某个私人文件里。

### 为什么是 1458 万行

HN 上最高票的问题非常直白：这 1400 多万行到底是真正复杂的逻辑，还是塞了大量数据表？

高票回答打了个比方：纸面上的数学证明相当于"高层伪代码"，可以跳过显而易见的细节，可以引用别人已发表的引理；而机器检查要求把伪代码改写成可直接运行的底层代码，每个细节都要补齐，缺一个环节都不行。所以代码量会膨胀几个数量级，其中大部分是定义、管道代码、辅助引理和重复的样板，而不是数据。

另一个旁证来自 Riemann 假设：最初的形式化版本有 1740 万行，社区整理后压缩到 7.6 万行。也就是说，行数主要反映的是"未经整理的形式化草稿"的体量，而不是问题的数学复杂度。有评论者提到，这批证明的很大一部分工作是在补 Mathlib 里尚未形式化的既有数学。

### 15 个项目的分布

| 项目 | 模块数 | 行数 | 覆盖命题 |
|------|--------|------|----------|
| project-01 | 13,128 | 1,881,892 | BombieriLangConjecture、LangSilvermanConjecture、ShafarevichVarieties、SzpiroConjectureSharp、TorsionConjecture |
| project-02 | 11,457 | 1,642,299 | AbcInequalityRelative、BogomolovMiyaokaYau、EffectiveFaltings、EffectiveShafarevich、SharpMordellConjecture |
| project-03 | 8,042 | 1,145,984 | EffectiveMordell、EffectiveMordellSharp、EffectiveRidout、ErdosSzemeredi、FueterPolyaExplicit、HeightConjecture、SkolemPositivity、SkolemProblem、UniformMordellCountSharp |
| project-04 | 7,805 | 1,177,318 | BombieriLangHeights、BombieriLangHypersurface、SerreUniformityQuestion、UniformBombieriLang |
| project-05 | 7,091 | 1,044,785 | BombieriLangConjecture、BombieriLangHeights、EffectiveFaltingsCosets、FueterPolyaConjecture、SzpiroConjecture |
| project-06 | 6,152 | 798,334 | EffectiveMordellSharp、SerreUniformityQuestion、VojtaConjecture |
| project-07 | 4,786 | 641,398 | FueterPolyaConjecture、PolynomialValues、SerreUniformityQuestion |
| project-08 | 4,666 | 651,470 | SerreUniformityQuestion、UniformMordellCount、UniformMordellCountSharp |
| project-09 | 4,235 | 638,836 | BombieriLangHeights |
| project-10 | 4,076 | 547,411 | SzpiroConjecture、SzpiroConjectureSharp |
| project-11 | 3,434 | 482,641 | AbcInequalityRationals、ClassGroupsAndFields、EffectiveRoth、EffectiveSubspace、MordellPlaneCurves |
| project-12 | 3,282 | 623,016 | FourTermEquation |
| project-13 | 3,175 | 499,037 | AbcInequalityFields、AbcInequalityRelative |
| project-zeros | 6,408 | 918,800 | ArtinHolomorphy、DedekindConjecture、ExtendedRiemannHypothesis |
| project-zilber-pink | 12,590 | 1,884,333 | ZilberPinkConjecture、ZilberPinkHeights |

覆盖范围从 abc 猜想的各种形式、Szpiro 猜想、Mordell 型有效界，到 Vojta、Zilber–Pink，以及扩展黎曼假设。每条命题在表中都标注了通过性，其中 15 条带"某个检查器触及了自身限制"的备注。

### 检查器也会撞墙

原文反复强调：某些检查器在个别目标上碰到了自己的限制——步数预算耗尽、递归深度或栈深度触顶——但这些限制并不等于拒绝，相关项目页会写明哪个检查器卡在哪、后续如何绕过。这种表述很克制，也符合形式化验证社区的习惯：工具失败和证明失败必须分开记。

## 四、实践启示

**证明通过 ≠ 命题正确。** 这是全文最重要的工程教训，和软件测试里"测试通过不代表需求正确"是同构的。Lean 内核能保证的是"从公理到结论的推导合法"，不能保证"结论就是你想说的那个东西"。所以真正严谨的复核必须包含两步：检查证明，以及由领域专家核对命题的形式化表达是否符合原始数学意图。

**可复现性要设计进去。** 沙箱构建、哈希清单、RFC 3161 时间戳、公开日志，这套组合拳让"我检查过了"变成可以被第三方重跑的事实记录。对做 AI 生成代码审计的团队来说，这套方法论可以直接搬：输入哈希、执行环境隔离、多实现交叉验证、结果留痕。

**多检查器是必要的冗余。** 单一内核实现的 bug 可能导致误判，用多个独立检查器交叉验证，能把"工具链被欺骗"的概率压低。文章里多次出现"某个检查器达到限制"的说明，也提醒我们：交叉验证时要把工具限制当作观测结果记录下来，而不是简单丢掉。

**可读性债要趁早处理。** 1458 万行里包含大量系统化的命名混淆：定理名如 `w072955.w765667`，变量名如 `v121985x`。这不会影响内核检查，但会极大地抬高人类理解与复用成本。如果团队要用 AI 生成形式化产物，命名规范、模块分层、文档应作为交付标准的一部分，而不是"以后再清理"。

**发布策略需要预先设计。** 从社区讨论看，这批工作经历了"先发粗糙证明被批评、再只公布结论被质疑造假、最后发混淆版被指隐瞒"的循环。对任何在竞争性领域做研究的团队，这提示的其实是流程问题：在结果产生之前就约定"何时发布、发什么、如何署名、如何回应质疑"，比事后补救更有效。

## 五、社区讨论与争议

HN 的 125 条评论大致分成几条主线。

**关于混淆命名。** 有人贴出 `theorem w072955.w765667 : AbcInequalityRationals.Statement := W439130.W398142` 这样的例子，认为混淆是系统性的、远超定理名层面。反对意见指出，这看起来更像宏展开或名字修饰的副产物，类似 C++ 的 name mangling 或 Racket 展开后的变量名，未必是刻意为之。也有人提到，公布页面上的顶层命题名是可读的，混淆主要发生在中间层。

**关于是否值得信任。** 一条高票评论认为，混淆会让"用恒真命题或误导性陈述伪装证明"更难被发现；立刻有人反驳：Lean 的机制下，只要目标定理编译通过，依赖链上的每一步都必须被证明，检查器不会被名字和恒真式骗过。争论的焦点最后收敛到前面那句话——机器能检查推导，不能检查"命题是否是你想证的那个"。

**关于学术规范与优先权。** 相当多评论对"故意混淆"表达了不适，认为数学贡献应该以可读、可复现的形式公开，否则不应获得署名优先权；也有人认为，"第一个给出人类可读版本的人"才应获得荣誉，混淆版本最多算个脚注。另一派则认为，在 AI 竞赛的背景下，优先权规则本身正在失效，"可信地声明我证出来了"已经足够让其他实验室去复现。

**关于动机的猜测。** 评论区有大量猜测，把这批证明与椭圆曲线、RSA 因子分解、抗量子密码的动向联系起来，甚至出现"新数学框架会削弱现有密码学"的说法。这些都属于网友推测，原文和复核页面没有任何证据支持；讨论中也有多条回复明确表示这是猜测（conjecture），不应当作事实传播。阅读这类帖子时，把"可验证的技术结论"和"围绕动机的叙事"分开，是基本纪律。

**关于 AI 与署名。** 有评论质疑：拥有未公开模型访问权的人跑赢马拉松，意义有多大？也有人指出，纯人类数学家同样会先发预印本、再慢慢清理，只是这次时间尺度被压缩到了几天，放大了所有矛盾。还有一条颇受欢迎的总结：这四条路——发精修版、发粗糙版、只发结论、发混淆版——Alpöge 都走过了，每一条都被批评，说明问题不全在个人选择，也在社区尚未形成新规范。

## 六、总结与观点

我的判断分三层。

第一层是技术结论：**这轮复核是干净的**。41/41 通过、仅依赖三条标准公理、内核接受、日志与哈希公开，这些是可以独立重跑的硬事实。对"AI 能否产出可机检的数学证明"这个问题，它给出了一个明确的正面样本。

第二层是方法结论：**"验证"这个词需要拆开用**。Lean 内核验证的是推导，不是语义；多检查器验证的是工具链，不是意图；时间戳与哈希验证的是记录完整性，不是学术价值。把这几层混在一起谈，就会产生大量无效争论。原文那句"命题是否符合意图是另一个问题"，值得所有做形式化与 AI 审计的人抄在工位上。

第三层是生态结论：**可读性正在成为新的稀缺资源**。1458 万行、系统化混淆、以及 1740 万行压到 7.6 万行的前例，说明当前形式化产物的"信息密度"极低，大部分体积是机械展开的管道代码。谁能把这类产物压缩、重构、注释成人类可读的形式，谁就掌握了下一阶段的关键能力。已有评论建议训练专门的模型做"去混淆"和"证明转论文"，这个方向大概率会有人做。

需要保留的疑问也很清楚：命题语义是否准确、证明背后的数学框架是否成立、14 个 tarball 中的中间层是否真的只是机械展开，这些都需要领域专家花时间读。复核页面本身也承认，这不在本次检查范围内。

对开发者而言，最实际的可迁移经验是流程而非结论：沙箱 + 哈希 + 多实现交叉验证 + 明确区分"工具限制"与"验证失败"，这套做法不只适用于 Lean，也适用于任何"AI 生成、必须可信"的产出。

原文：<https://math.mit.edu/~drew/alpoge-anon-claude/index.html>
讨论：<https://news.ycombinator.com/item?id=50899093>
