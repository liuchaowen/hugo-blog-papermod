---
title: "MiniMax-M4：2.74T 参数、KV Cache 卸载到 SSD，把国产芯片推到功耗墙上的开源 MoE"
date: "2026-12-04T17:00:00+08:00"
description: "MiniMax 发布开源权重多模态 MoE 模型 M4：总参数 2.74T、每 token 激活 66B、1M 上下文。本文解读其 MSA2 稀疏注意力 + MFlashKV 的 SSD 卸载设计、先散后聚的 RL 训练策略，以及 Hacker News 社区的争议与讨论。"
author: "Cheman"
source_article: "https://github.com/MiniMax-AI/MiniMax-M4"
source_name: "Hacker News"
slug: hn-minimax-m4-an-open-weight-natively-multimodal-mixt
draft: false
tags: ["MiniMax", "MoE", "大模型", "稀疏注意力", "开源", "Hacker News"]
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

> 本文基于 [MiniMax-M4 仓库](https://github.com/MiniMax-AI/MiniMax-M4)、[官方博客](https://www.minimax.io/blog/m4) 的解读与延伸，观点归纳自原文及 [Hacker News 社区讨论](https://news.ycombinator.com/item?id=50747624)。

MiniMax 开源了新一代模型 M4 的发布页与[技术报告仓库](https://github.com/MiniMax-AI/MiniMax-M4)：一个原生多模态（natively multimodal）的混合专家（Mixture-of-Experts, MoE）模型，总参数 2.74T，每 token 激活 66B，上下文窗口 1M token。这条消息在 Hacker News 上拿到 487 points、164 条评论，讨论热度不低。仓库本身目前只有 10 个 commit、702 stars，权重官方口径是"即将发布"（We will release the weights soon），所以现在能看的只有技术报告和官方博客——但就内容密度而言，这份"预告"已经足够值得聊一轮。

## 一、事件背景

先交代主体。MiniMax 是国内的头部大模型公司之一，此前以 M 系列模型和 CISPO 强化学习算法为业界所知。这次 M4 的发布节奏比较特别：仓库先上，权重后放，官方博客同步给出技术细节、定价和一批演示案例。

为什么火？三个原因叠加。其一，参数规模罕见——2.74T 总参数放在开源权重阵营里是第一梯队的数据，而每 token 只激活 66B，推理成本对应的是 66B 级别而非 2.74T 级别，这是 MoE 架构的标准卖点，但在这个量级上兑现的开源模型不多。其二，它明确讲了一个"在算力约束下做模型"的故事：官方博客标题就叫 *The Intelligence Frontier Under Compute Constraints*，覆盖了国产芯片适配、HBM 瓶颈绕行、RL 训练成本控制等一堆当下行业最焦虑的话题。其三，博客里出现了 RSI（Recursive Self-Improvement，递归自我改进）这样的表述——早期版本的 M4 参与了自身后续版本的研发流程——这类声明在开源模型社区里天然自带争议流量。

## 二、核心观点拆解

把官方材料拆开，M4 的技术叙事围绕三条设计原则展开，这三条原则决定了后面所有具体设计：

**第一，跨芯片家族高效运行。** MiniMax 明确说目标不是绑定某一种加速器，而是让模型在异构芯片生态上都能跑起来，最大化"累积可用算力"。博客里点名的国产平台包括华为昇腾 950DT 和平头哥（T-Head）镇武 M890 SuperNode。这和大多数开源模型"发布即绑定 CUDA 生态"的路线是两条路。

**第二，软硬件协同设计把利用率推到极限。** 官方说法是在预训练、强化学习、推理多个阶段"顶到了多芯片平台的功耗墙（power wall）"。这不是一句口号式表达，后文的 MSA2 和 MFlashKV 就是这句话的工程兑现。

**第三，推理效率与训练效率同等重要。** 理由很具体：RL 和评测占 M4 总研发算力的 30–40%。推理吞吐上不去，RL 后训练和大规模评测的成本就下不来——推理效率在这里不只是服务用户的指标，而是研发管线自身的成本项。这个视角比常见的"推理快 = 用户体验好"要更本质。

基于这三条原则，M4 有两个最核心的技术声明：MSA2 + MFlashKV 解决 HBM 瓶颈；"先散后聚"（scale-out-then-scale-in）的 RL 训练策略解决专家能力合并问题。另外有两项值得单独列出的声明：一是 RSI 迹象——M4 预训练和中训练在发布前 50 天完成，此后早期版本的 M4 直接参与了 RL 数据构建、RFT、基础设施优化等研发流程，这块算力约占 M4 总研发算力的 15%，且占比还在上升；二是安全能力的主动削减——官方称在开发过程中观察到 M4 能攻破多个此前无公开攻击的同行评审密码学方案、在开源生产代码库中发现大量未知高危漏洞、并能把漏洞串起来完成沙箱逃逸，因此公开发布的通用版本刻意削弱了网络安全方向的能力，将另设面向合规安全研究机构的 Cyber 版本。

## 三、技术细节

**MSA2（MiniMax Sparse Attention 2）。** M4 全部 68 层注意力层都换成了这套新提出的稀疏注意力机制。四个组件叠在一起：KV 共享的多查询注意力（Multi-Query Attention）、细粒度块稀疏注意力（fine-grained block-sparse attention）、压缩多头索引（compressed multi-head indexing）、两层前瞻索引预测（two-layer lookahead index prediction）。官方给出的效果数据是：每 token 的 KV cache 需求相比上一代降低 4 倍，prefill 吞吐提升 4.48 倍，decode 吞吐提升 8 倍。

**MFlashKV。** 单靠 MSA2 压缩还不够，MFlashKV 是配套系统：decode 阶段把绝大部分 KV cache 直接卸载到 SSD，HBM 里只保留热块（hot blocks）和索引。对于必须实时从 SSD 读回的 KV cache 块，前瞻机制把索引计算和数据加载完全隐藏在前一层计算的背后，官方称由此做到"不引入额外开销"的大幅 HBM 节省。

这套设计针对的痛点很明确：上下文越拉越长，KV cache 对 HBM 容量的需求线性膨胀，而 HBM 恰恰是国产芯片相对最紧缺的资源。官方博客直接点破——"HBM 容量限制是我们研发中充分利用算力的首要约束"。把 KV cache 挪到 SSD，本质是用 IO 调度换 HBM 容量，让模型摆脱"显存墙"对上下文长度和并发数的限制。

**跑在国产芯片上的效率数据。** 官方给了一组对比：在输出速度 100 TPS 下，部署在华为昇腾 950DT 上的 M4，吞吐是部署在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍（Kimi 数据引用自 SemiAnalysis）——而 950DT 的 HBM 容量只有 GB300 的 50%，算力只有 13%。README 的说法则是"950DT 上的 M4 比 GB300 上许多更小的开源权重模型吞吐更高、延迟更低"。两组数据指向同一个结论：模型架构层面的效率优势可以大到反过来碾压硬件代差。这也是整篇材料里被社区讨论最多的一点。

**RL 策略：先散后聚。** M4 把相当于预训练算力 20% 的资源投给了强化学习（官方预告未来版本要提到 50%）。策略上分两步：先 scale out——跨多个集群并行训练 28 个领域的专家模型，不少专家模型直接由领域专家主导训练；再 scale in——通过多教师在线策略蒸馏（Multi-teacher On-policy Distillation, MOPD）把专家能力合并进一个统一模型。算法侧继续沿用此前的 CISPO 保证大规模训练的稳定性。官方称相比 SFT 基线，RL 显著抬高了性能上限，在专业领域和长程任务上尤其明显，且能力随 RL 算力增长仍在上升。基础架构层面，他们在训练/推理引擎、计算集群、agent 沙箱三层都做了容错，让百万级沙箱、异构多芯片部署、超长程任务中的单点故障不再中断训练。

**后训练水平参考。** 官方引用了评测后训练能力的 Posttrain Bench v1.2，M4 得分 38.2，"稳步逼近专有前沿模型水平"。注意这是厂商自引数据，第三方复测要等权重放出。

**演示案例。** 博客给的最抓眼球的案例：给 M4 一个空目录和 24 小时工程窗口，要求不依赖 Chromium/WebKit/Gecko/V8 从零写一个图形桌面浏览器——结果超过 4000 次工具调用、12 万行纯 Rust，自实现 HTML5 解析、CSS3 Flexbox/Grid、SVG/Canvas 渲染，其中零依赖 JavaScript 引擎独占 3.2 万行、支持到 ES2022 核心特性，Acid3 兼容性测试 100/100，能跑 React 18 + Redux 的动态应用。此外还有 UE5 C++ 射击游戏开发、Blender 参数化 3D 建模、以及一部全部用代码生成的 64 秒 7 场景短片（开场用 10 万粒子汇聚成图灵肖像）。这些案例的共性是"长程 agentic 任务 + 工程级产出"，和官方强调的 long-horizon coding 能力定位一致。

**定价。** API 定价：输入 $0.80/百万 token，输出 $3.10/百万 token，缓存输入 $0.05/百万 token。另设 M Plan 订阅（同等预算数倍用量、MiniMax Code 夜间闲时 2 倍额度、新模型无 5 小时用量上限）和 MiniMax Code（code.minimax.io）。

## 四、实践启示

**对应用开发者：定价结构值得算一笔账。** $0.80/$3.10 的输入/输出定价放在旗舰级模型里属于激进档位，缓存命中 $0.05/M 的价格意味着 agent 类高频调用场景（系统提示词重复、长上下文复用）成本优势会被进一步放大。如果你的工作负载是 long-horizon coding 或批处理型 agent 任务，M4 权重发布后值得做一轮真实任务的对比评测——但要等权重和第三方评测，官方 showcase 里的浏览器案例再漂亮也是厂商叙事。

**对推理基础设施团队：MSA2/MFlashKV 的思路比模型本身更有迁移价值。** "KV cache 卸载 SSD + 前瞻预取隐藏 IO"不是只能服务 2.74T 模型的黑科技——任何做长上下文推理服务的团队都在被 HBM 容量和 KV cache 压迫，这套"压缩注意力降生成量、分层存储降驻留量、预取降访存延迟"的组合拳是可以按需拆开借鉴的。4 倍 KV 压缩 + 8 倍 decode 吞吐的量级也说明：在架构层面抠效率，收益仍然远大于在部署层面调参。

**对做国产化适配的团队：这是一份重要的可行性证明。** 以前"开源大模型跑在国产芯片上"的叙事多数停留在"能跑"，M4 给出的叙事是"架构为这类硬件量身设计之后，效率反超旗舰 GPU 上跑的二线模型"。如果这个数据方向被独立验证，会实质改变很多团队"选模型还是选硬件"的决策顺序——先按目标硬件的约束挑架构匹配的模型，而不是先锁模型再硬适配硬件。

**对关注模型安全的人：发布侧主动削能力是个先例。** 因为观察到攻击性安全能力就主动削弱公开版本、另设合规机构专用的 Cyber 版本，这个处理方式在开源权重模型里并不多见。它提出了一个会反复出现的问题：开源权重模型的"开源"边界到底怎么定义——权重开放但能力子集被人为削减的版本，和完整版本之间的差距是否会被独立测量和公开。这值得持续跟踪。

## 五、社区讨论与争议

HN 评论区（164 条）的讨论大致分四条线。

**第一条线：这算不算追上了第一梯队？** 评论区热评之一（ecshafer）的观点是：大量 AI 公司的模型都挤在 "GLM 5.3、DeepSeek 4.1" 这一档，但真正摸到再上一档的只有 Google、OpenAI、Anthropic 三家。 replies 里出现了两种回应：一种乐观（dankben 的"给它三个月"——暗示差距会快速收敛），一种泼冷水（YetAnotherNick 指出 GLM 5.3、DeepSeek 4.1 这个档位大约相当于 Google 和 OpenAI 三个月前的水平，差距依然存在）。另一条高赞评论则提出了一个被忽略的变量：这三家梯队公司里只有一家用自己的芯片，如果大家性能打平，自研芯片的那家在成本结构上会占长期优势——而这条评论恰恰是 M4 故事的对立面版本：用别人家芯片的 MiniMax，这次反而是靠架构效率扳回了硬件劣势。

**第二条线：国产芯片效率的震动。** jiraiyasarutobi 的评论被顶得很高："They managed to get insane cost efficiency for serving on Huawei chips. Even more so than GB300. Maybe Jensen's fears were warranted."（他们在华为芯片上做到了疯狂的服务成本效率，比 GB300 还高。也许黄仁勋的担忧是有道理的。）这条评论串起了整个讨论里最有信息量的部分：M4 的真正新闻点可能不是榜单分数，而是"架构-硬件协同设计能弥补多少硬件代差"这个工程问题的答案。

**第三条线：怀疑论。** 不会缺席的声音来自 ChocolateGod："I'm going to guess this is benchmaxed and thus not really usable."（我猜这是刷榜优化出来的，实际没法用。）在权重未放出、评测全部来自厂商的阶段，这个怀疑是合理的默认立场。另一条更有意思的质疑来自 arthur-st：中国模型阵营的进步能否在"头部专有模型的蒸馏渠道被限制"之后延续。这条下面引发了小规模辩论：SV_BubbleTime 反驳说，一个在电力、数据中心、自研芯片上押下重注的国家，不可能把技术路线押在"必须蒸馏美国模型"这个前提上；nl 则补充了一个少有人提的瓶颈——RL 环境供应商通常给前沿实验室 6 个月独家期，这可能是开源模型整体落后 6 个月的结构性原因之一。

**第四条线：价格战的延伸讨论。** M4 的定价公布后，评论区延伸到了整个低价模型生态：有人晒出 DeepSeek 4.1 在 OpenRouter FP8 下的加权均价约 $0.011/M tokens；有人指出 Amazon 的 Ergo 虽然便宜（$0.03/M cached）但许可证里藏着条款——MaaS 业务年收入超 2000 万美元需另行签约，"这不是开放许可证"；还有人观察到 GPT 6.1 Terra 这类贵价模型因为 token 效率高，按"每任务成本"算可能反而更便宜——但立刻有其他用户反驳自己遇到过 Terra 6.1 中途拒绝执行子任务、随意插入不必要"检查点"的行为问题。这条线没有结论，但给 M4 的定价叙事提供了很好的坐标系：便宜不是终点，单位任务成本才是。

## 六、总结与观点

我们的判断分三层。

值得认同的部分：M4 把"算力约束"从一句抱怨变成了一个具体的工程命题，并且给出了一套完整、自洽的解法——用 MSA2 压 KV、用 MFlashKV 换存储层级、用先散后聚的 RL 策略在有限算力下扩展能力边界。尤其是"推理效率是研发成本项"和"架构效率反哺国产芯片"这两个视角，对整个行业的模型-硬件协同设计都有参考价值，这部分内容即使剔除营销成分也是扎实的。

需要保留的部分：所有性能数据目前都是厂商自报，权重"即将发布"但还没发布，第三方复测为零。"3 倍于 GB300 上 Kimi K3.1 的吞吐"这组数据引用链清晰（Kimi 数据来自 SemiAnalysis），但对比对象、量化精度、batch 配置都还有解释空间。RSI 的表述也带着明显的叙事先行色彩——"早期版本参与自身迭代"在工程上完全成立，但离大众想象中的"递归自我改进"有相当距离。在权重落地、独立评测出来之前，"开源前沿"和"刷榜前沿"之间应该先画一条线。

后续值得关注的：一是权重正式发布后的第三方 long-horizon coding 和 agentic 任务复测；二是许可证条款——尤其是 Cyber 版本与通用版本的能力差异是否会被公开测量；三是 MSA2/MFlashKV 的推理栈实现是否会随权重一同开源（如果是，对推理 infra 社区的价值可能不亚于模型本身）；四是 950DT 上的部署数据能否被社区复现。HN 上那句"给它三个月"是不是又灵验一次，答案在这几件事里。

**项目地址：** <https://github.com/MiniMax-AI/MiniMax-M4> · [官方博客](https://www.minimax.io/blog/m4) · [HN 讨论](https://news.ycombinator.com/item?id=50747624)
