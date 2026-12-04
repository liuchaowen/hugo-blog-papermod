---
title: "Qwen4-35B-A3B：3B 激活参数、100 万上下文，Qwen4 开源系列首秀解读"
date: "2026-12-04T16:05:00+08:00"
description: "Qwen 团队发布 Qwen4 开源系列首个模型 Qwen4-35B-A3B：总参数 35B、每 token 仅激活 3B，采用线性注意力与稀疏注意力混合架构，原生支持 100 万 token 上下文。本文基于模型卡与 HN 社区讨论，拆解其架构设计与落地价值。"
author: "Cheman"
source_article: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
source_name: "Hacker News"
slug: hn-qwen4-35b-a3b
draft: false
tags: ["Qwen4", "MoE", "大模型", "开源", "GitHub Trending"]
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

> 本文基于 [Qwen4-35B-A3B 模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B) 的解读与延伸，观点归纳自原文及 [Hacker News 社区讨论](https://news.ycombinator.com/item?id=50755448)。

2026 年 12 月 3 日，Qwen 团队在 Hugging Face 上发布了 **Qwen4-35B-A3B**，这是 Qwen4 开源模型系列的首个公开权重模型。发布不到一天，模型页就收获了 2150+ 个 like，并冲上 Hacker News 首页——580 points、131 条评论的热度，对于一个月度级别的基础模型发布来说相当罕见。本文从模型卡的架构细节和社区的真实反馈两条线，看看这个模型到底成色如何。

## 一、事件背景

先厘清命名。Qwen4-35B-A3B 中的"A3B"指 **3B Activated**——总参数量约 35B，但通过混合专家（MoE，Mixture of Experts）机制，每个 token 只激活其中 3B 参数参与计算。这是当前开源社区的主流路线：用稀疏激活换推理速度，再用足够大的总参数量保证知识容量。

这次发布的背景值得注意两点：

1. **Qwen4 架构已先行落地**。模型卡提到，自上一代 Qwen3.8-Flash-Next 发布以来，社区已经在本地自部署场景中大量采用 Qwen4 架构；官方旗舰 **Qwen4-Max**（超稀疏设计、面向长时程 agent 任务）也是基于同一架构与训练技术。Qwen4-35B-A3B 是这套架构首次向社区完全开放权重。

2. **定位是"效率型多模态工作模型"**。它是一个带视觉编码器的因果语言模型（pipeline 标签为 image-text-to-text），支持文本、图像、视频输入，Apache 2.0 协议，权重以 BF16 safetensors 分片存储，总文件体积约 113.6 GB，总参数约 568 亿（含嵌入与辅助模块）。

社区对它的预期非常明确：Qwen3.8-27B 曾围绕它形成了繁荣的微调生态，而 Qwen4-35B-A3B 在基准测试上被普遍认为已经超越 Qwen3.8-27B、逼近旗舰级的 Qwen3.8-Flash-Next，能否接棒成为新的"本地部署首选"，是讨论的核心。

## 二、核心观点拆解

模型卡信息量很大，剔除营销表述后，可以归纳出四个真正有信息量的主张。

**主张一：混合注意力架构解决长上下文的成本问题。** Qwen4 没有沿用全量 softmax 注意力，而是把 40 层分成两类：大部分层用线性注意力（Gated DeltaNet），少数层用稀疏注意力（Qwen Sparse Attention），按 10 组"3 层线性 + 1 层稀疏"的节奏交替堆叠。官方给出的收益是：长序列推理更快、KV 缓存占用大幅下降，并且原生支持 **1,048,576 token（约 100 万）上下文窗口**。这套设计与过去一年业界从 Mamba/线性注意力到混合架构的探索一脉相承，Qwen 把它推进到了正式发布产品的层面。

**主张二：n-gram 嵌入是"不花算力换质量"的加法。** 除了常规的 token 嵌入，Qwen4 还挂了一个 **1000 万条目的 n-gram 嵌入表**（第二层使用 bigram/trigram），参数量约 20B。这些嵌入只为模型提供额外的统计先验，推理时不增加额外计算和显存负担（按官方说法）。这是 DeepSeek 系列带火的技术在 Qwen 体系内的落地，也是 HN 评论区讨论最多的细节之一。

**主张三：为 agent 场景做的系统性优化。** 官方强调在知识型工作的真实工作流上做了深度投入，长时程任务交付能力、前端开发/3D 建模/游戏开发等视觉与创造性编码场景都有增强。同时通过"思维更简洁、任务轮次更少"来压缩任务完成的总成本，thinking 档位之间的区分度也更清晰。

**主张四：token 效率即竞争力。** 模型卡专门提到，在 agent 式多轮任务中，过低的推理档位不一定更快——每轮响应快了，但分析不足导致失败重试，总延迟和 token 消耗反而上升。这是一个少见的诚实表述，直接承认了"小模型快≠便宜"的行业现状。

## 三、技术细节

把模型卡的架构参数摊开看，结构相当清晰：

```
Language Model: 35B 总参数 / 3B 激活 + 20B n-gram 嵌入 + 2B MTP
Hidden Dim: 2048        词表: 248,320 (padded)
层数: 40 = 10 × [ 3 × (Gated DeltaNet → MoE) + 1 × (Qwen Sparse Attention → MoE) ]

Gated DeltaNet（线性注意力）: 32 个 V 头 / 16 个 QK 头, head_dim=128
Qwen Sparse Attention:        16 个 Q 头 / 2 个 KV 头, head_dim=256, RoPE dim=64
  └ 稀疏索引器: MQA, 4 query + 1 共享 key 头, 预算 512 blocks / 2048 tokens

MoE: 256 个专家, 每 token 激活 8 路由 + 1 共享, 中间维 512
Gated Residual: 4 分支, 瓶颈秩 256
MTP: 1 层（multi-token prediction, 多步训练）
上下文: 1,048,576 token 原生支持
```

几个值得展开的点：

**线性注意力层的比例是 3:1。** 75% 的层用 Gated DeltaNet 处理序列状态，KV cache 不随上下文长度线性膨胀；只有 25% 的层做真正的 token 级稀疏注意力，负责精确检索远处信息。稀疏注意力层自带一个轻量索引器（4 个 query 头的 MQA 结构），每个 query 最多关注 2048 个 token（512 个 block），以此把注意力计算量控制住。

**共享专家 + 路由专家的 MoE 配置。** 256 个专家中每 token 激活 8 个路由专家加 1 个始终激活的共享专家。共享专家负责通用知识，路由专家负责特化能力，这个配置在 Qwen3.5 系列上已被验证过。

**MTP（Multi-Token Prediction）单层设计。** 一层 MTP 模块以多步方式训练，既可用于训练时辅助信号，也可在推理时被 llama.cpp 等引擎用作投机解码的 draft——HN 上有用户实测开启 MTP 后生成速度进一步提升（`--spec-type draft-mtp`）。

**使用方式**。Transformers 直接加载：

```python
from transformers import AutoProcessor, AutoModelForMultimodalLM

processor = AutoProcessor.from_pretrained("Qwen/Qwen4-35B-A3B")
model = AutoModelForMultimodalLM.from_pretrained(
    "Qwen/Qwen4-35B-A3B", device_map="auto"
)
```

生产部署推荐 SGLang 或 vLLM：

```bash
# vLLM
pip install vllm
vllm serve "Qwen/Qwen4-35B-A3B"

# SGLang
pip install sglang
python3 -m sglang.launch_server \
  --model-path "Qwen/Qwen4-35B-A3B" \
  --host 0.0.0.0 --port 30000
```

采样参数官方给了两组：thinking 模式用 `temperature=1.0, top_p=0.95, top_k=20`；非 thinking 模式用 `temperature=0.7, top_p=0.80, top_k=20, presence_penalty=1.5`。思维深度通过 `reasoning_effort` 控制，支持 `xhigh / high（默认）/ low / off` 四档。另外官方建议给 agent 任务留足输出空间：推理内容上限 262,144 token、最终回复上限 131,072 token。

还有一个容易被忽略的工程细节：Qwen4 的 tokenizer 参考实现依赖 tiktoken 且需要 `trust_remote_code=True`，控制 token 在 ID 层面与普通 token 区分；如果用兼容层的 Jinja chat template，格式化文本相同但 token ID 可能不同。做多轮对话状态管理或缓存的应用要注意这一点。

## 四、实践启示

对不同的使用人群，这个模型的信号不太一样。

**本地/自部署用户：这是目前这个参数档位的明确升级。** 3B 激活意味着消费级和入门级工作站硬件可以跑出可观的吞吐。HN 上有用户报告在 RTX 6000 MaxQ 96GB 上用 NVFP4 量化跑到 438 token/s、带视觉能力；也有用户表示 32GB 内存的 MacBook Air 就能以不错速度运行。对一个原生支持 1M 上下文的多模态模型来说，这个可及性是前所未有的。

**做 API 集成的团队：先算总账再决定。** 有社区用户质疑其 API 单位成本偏高——任务消耗的 token 总量不小，单位价格对比 MiMo V2.6 Pro 等模型并不占优。官方对此的回应思路其实是第三节的"token 效率"主张：任务轮次少、思维简洁，所以总成本可控。谁的算法对，需要拿自己的真实工作流测。

**微调生态玩家：值得提前布局。** Qwen3.8-27B 曾形成一个庞大的微调社区生态，多位 HN 用户认为 Qwen4-35B-A3B 在规模和智能水平上具备同样的潜力，且 Apache 2.0 协议没有额外限制。

**关于 agent 使用的实操建议**（来自官方 best practices）：不要为了省时间默认调低 reasoning_effort——官方明确说低档位可能因分析不足导致更多失败重试，反而拉高总延迟。给足输出长度预算，比压低思考档位更划算。

## 五、社区讨论与争议

HN 评论区的分歧主要集中在三条线上。

**第一条：与 Qwen3.8-Flash-Next 的"王座之争"。** 一位把 Flash-Next 当日常主力的高票用户给出了细致对比：Qwen4-35B-A3B 编码能力"相当不错"，NVFP4 量化精度损失"在测量误差内"，但在复杂任务的指令遵从上差距明显——他让模型上传文件，说了三遍模型还在提议目录结构而没有实际执行，"经典小模型问题，你得说得更具体；Flash-Next 有更多那种 Claude 式的常识"。他的结论很中肯：知识这种东西没法作弊，n-gram 换不来参数里没烤进去的知识；预期它是该级别新的 top-of-class，但不是降维打击。

**第二条：基准分数引发的定位之争。** 有人贴出 Artificial Analysis 的数据：Qwen4-35B-A3B 在 AA Intelligence Index v5.0.2 得 25 分，低于 Mistral Large 4 的 26 分，也低于上一代 Qwen3.8-Flash-Next 的 28 分。怀疑派据此认为"远非智能/成本曲线上的帕累托最优"；本地派则反驳"API 成本数字跟本地运行无关，这个尺寸和速度下没有对手"。一位用户还提到它的 AA-Omniscience 非幻觉率表现出色，"这个小模型竟然是最不幻觉的模型之一"。

**第三条：竞品横评与"真相在真实工作流"。** 评论区出现了大量与 Inkling-2-Mini、MiniCPM5、MiMo V2.6、GLM 5.3-flash、DeepSeek V4.1 Flash 的交叉对比，结论五花八门：有人因为 Inkling 的文风更好而弃用 Qwen，有人发现 Qwen4-35B-A3B 在 high 档位下表现扎实、low 档位下"鲁莽且代码建议毛糙"。一个有意思的花絮：有人在前一天刚从 Flash-Next 换到 GLM 5.3-flash（为了 1M 上下文），这个发布让他陷入了选择困难。

此外，一位用户注意到官方支持 Qwen4 架构的提交里已经出现了 **Qwen4-27B 和 Qwen4-4B** 的字样，Reddit 上还流传着一个神秘的 120B 模型的传闻——Qwen4 开源系列的后续阵容比这个首发模型本身更让社区兴奋。

## 六、总结与观点

Qwen4-35B-A3B 是一个架构信号大于单点性能的发布：线性注意力 + 稀疏注意力的 3:1 混合、千万级 n-gram 嵌入、单层 MTP、原生 1M 上下文，这些组件合在一起，基本框定了下一代开源模型的工程模板。3B 激活的稀疏度让它落入了"消费级硬件可跑"的甜蜜区，这是它相对旗舰 API 模型的真正护城河。

从社区反馈看，两个判断值得保留：其一，基准分数的领先（超越 Qwen3.8-27B、逼近 Flash-Next）与真实 agent 工作流中的指令遵从能力之间仍有差距，小模型的知识容量瓶颈没有被 n-gram 完全绕开；其二，API 成本叙事和本地部署叙事是两条不同的曲线，别用前者的结论否定后者。

接下来值得盯的点：Qwen4-27B/4B 的正式发布（提交记录已经泄露）、微调社区生态能否在一个月内成型，以及各家推理引擎对这套混合架构的优化进度——架构的潜力最终要靠引擎兑现。

- 模型页：https://huggingface.co/Qwen/Qwen4-35B-A3B
- HN 讨论：https://news.ycombinator.com/item?id=50755448
