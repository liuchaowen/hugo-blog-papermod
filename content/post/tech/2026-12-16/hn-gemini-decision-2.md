---
title: "Gemini Decision 2：不写文字、只打分——决策模型能替代多少分类器？"
date: "2026-12-16T15:00:00+08:00"
description: "Google DeepMind 发布 Gemini Decision 2，在 Artificial Analysis Decision Index 上拿到 79 分并列榜首，延迟压到 120–170ms，输入 0.10 美元/百万 token、输出零计费。本文拆解决策模型与生成式模型的路线差异、API 结构、真实评测数据，以及 HN 社区对定价、可用性和这一品类前景的争论。"
author: "Cheman"
slug: hn-gemini-decision-2
source_article: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
source_name: "Hacker News"
draft: false
tags: ["Gemini", "决策模型", "Google DeepMind", "模型推理", "Hacker News"]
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

本文基于 <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/> 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论（349 points / 101 comments）。

2026 年 12 月 15 日，Google DeepMind 放出 Gemini Decision 2。它没有聊天框，不会逐字往外吐文本，只做一件事：给你一段输入（文字、图片、音频、视频或 PDF）加一批固定问题，一次性返回每个选项的概率分数。官方给出的数字挺扎眼——Artificial Analysis Decision Index 上 79 分，并列第一，比上一代涨 13 分；端到端延迟 120–170ms；输入 0.10 美元/百万 token，输出零计费。

这条路线在 HN 上吵得挺热闹。有人喊"这才是 AI 做自动化的正确形态"，也有人盯着"Decision 1 还是 beta 就出 2 了"和"Vertex 上到底什么时候能用"发问。下面把这篇文章拆开看。

## 一、事件背景

Gemini Decision 2 是 Google 的"决策模型（decision model）"家族第二代。第一代随 Gemini Decisions API 在上个月上线，官方说这段时间里，Google 内部团队和外部开发者已经通过这个 API 打出了超过 **300 亿次决策**——这个量级本身就说明了问题：很多业务场景要的并不是"生成一段话"，而是"对一堆候选打个分、做个选择"。

发布时的核心信息点，按原文列一下：

- **榜单位置**：Artificial Analysis Decision Index 79 分并列第一，比 Gemini Decision 1 提升 13 分。
- **响应速度**：端到端 API 延迟 120–170ms。
- **定价**：输入 0.10 美元/百万 token，输出 token 完全免费；同一份共享输入在一次请求里只计费一次，不管挂在上面多少道题。
- **输入形态**：原生支持 text、image、audio、video、PDF，单请求上下文可到 256K token。
- **可用渠道**：Google AI Studio 直接可用，Gemini for business 处于公开预览；Gemini for business 的调用走 Google Cloud。
- **迁移方式**：老用户把模型名换成 `gemini-decision-2`，跟着迁移指南走。
- **生态接入**：OpenRouter、LangChain、Vercel、LiteLLM、Pydantic AI、Pipecat、LiveKit、OpenCode，以及 google-genai SDK。

原作者是 Felix Yu（Principal Scientist, Google DeepMind）和 Sarah McCarthy（Product Manager, Google DeepMind），文章挂在 Google 官方博客的 Gemini Models 分类下。论文、技术报告这类更底层的东西没有同步放出，所以目前能拿到的信息主要是官方给出的评测数字和 API 示例，这一点在社区里也被反复吐槽——后面会讲。

## 二、核心观点拆解

### 生成式模型的成本结构，对"打分"这件事是浪费

原文花了不少篇幅讲一个对比：生成式模型是逐词写出答案的，为了回答一个是非题，它得把"是的，因为……"整段推理链和输出 token 全部生成出来。对开放式任务（写代码、写文章、聊天）这没问题，但业务系统里大量判断其实是**封闭集的选择**：这条客户消息属于哪个队列？这张图片里有没有火焰？这份合同里卖方签字栏是否为空？这份简历上的年份写的是哪一年？

Decision 模型的做法是把输出空间直接约束到答案集合上，一步给出概率。省掉的是 decode 阶段的 token 生成时间和那部分计费，换来的是毫秒级的响应和可以拿去做阈值判断的校准概率（calibrated probability）。官方那句"$0 output tokens"和"a shared input is billed once per request regardless of how many questions you evaluate"，本质上是在卖同一个逻辑：**批量问、一次算、只为输入付费**。

### 一次请求挂几十上百道题

这是这一代最实用的设计。同一个输入——比如一份 40 页的合同或者一段 20 分钟的通话录音——可以同时挂上几十道 yes/no、多选、以及带评分标准的 rubric 题，全部在一个前向过程里完成。传统做法是调一个生成模型几十次，或者训一堆小分类器再维护它们的版本，或者先做 ASR 转写再跑文本分类。

官方给的实际例子很能说明形态：

- **100 份 PDF 合同**，1 秒内扫完，标出 97 份已签、3 份未签，并进一步指出缺的是供应商签名栏。
- **Call Router**：客服通话的音频直接按 Billing / IT / Shipping / Sales 分类，一次前向完成分流，中间不做语音转文字。
- **视频检查**：10 个并行的 yes/no 检查（找红色汽车），共打出 2,330 次决策，9.7 秒。
- **多模态并行**：同一批素材上同时跑 yes/no、四选一、rubric 打分，作为下游工具调用的触发条件。

### 官方口径里"提升最大"的五个方向

原文说增益集中在多步推理、256K 长上下文、rubric 打分、多语言理解、原生多模态这几块。落到实践上，它点了五类场景：

1. **长文档与长转写的评估**：在 256K 上下文里对合同、PDF、多轮 agent 历史跑几十条合规与 rubric 检查。
2. **图像与视频判断**：agent 点击前先核验屏幕状态；直接对视频帧打分。
3. **知识密集型任务**：AA-Omniscience-Decision、MMLU-Pro 这类基准上的分数更高，可用来快速批改技术内容、给复杂查询做路由。
4. **agent 路由与工具选择**：判断"该不该调工具""要不要升级到更强的推理模型"。
5. **上下文内的排序与检索**：RAG 或搜索里对候选文档、商品做 rerank，一次请求完成。

### 已经在生产里跑的场景

Google 内部有两个比较具体的例子。YouTube 推荐系统用 Decisions API 大规模评估内容质量信号，取代原先的生成式调用，理由是校准概率给出来的信号更稳、更快；Google Shopping 的检索团队则用它在一次决策里表达"这个 offer 对买家好不好"，把原来十几条质量偏好（高运费、总价偏高、报价可靠性等）压成一道题。

外部的早期客户反馈集中在三件事：长混合文档（对话记录、邮件、手机照片、多页 PDF）的并行策略检查与分拣；通话录音直接做质检、合规标记和路由；图像视频的严重程度分级，用来压误报。这三种用法有个共同点——**决策输出不进入正文，只用来决定下一步做什么**。

## 三、技术细节

### API 形状：一个输入，多个问题，三种题型

官方示例用 Python，通过 google-genai SDK 的 `decisions.create` 接口。核心结构是 `input` 数组加 `questions` 字典，每个问题带 `type`：

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {
            "type": "video",
            "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
            "mime_type": "video/mp4",
            "resolution": "low",
        },
    ],
    questions={
        "has_fire": {
            "type": "noul",
            "instructions": "Does the video show fire or flames?",
        },
        "format": {
            "type": "choice",
            "instructions": "Classify the video format.",
            "criteria": {
                "advertisement": "Product ad or commercial.",
                "tutorial": "How-to guide or walkthrough.",
                "news": "News report or interview.",
            },
        },
        "action_intensity": {
            "type": "score",
            "instructions": "Rate the visual action intensity of the clip.",
            "criteria": [
                "Calm scene with minimal motion.",
                "Moderate movement or cuts.",
                "Fast-paced action with dramatic effects.",
            ],
        },
    },
)

print("has_fire:", round(result.answers["has_fire"].noul, 2))
print("format:", result.answers["format"].choice)
intensity = result.answers["action_intensity"]
print(f"intensity={intensity.score:.2f} confidence={intensity.confidence:.2f}")
```

三种题型对应三种任务语义：

| 题型 | 字段 | 返回 | 典型用途 |
| --- | --- | --- | --- |
| 是非（noul） | `type: "noul"` | `noul` 概率 | 质检、合规、门禁式判断 |
| 多选（choice） | `type: "choice"` + `criteria` 字典 | `choice` 标签 | 分类、路由、分拣 |
| 评分（score） | `type: "score"` + `criteria` 列表 | `score` + `confidence` | 严重程度分级、质量打分、rerank |

值得注意的细节是 `resolution: "low"` 这种参数——视频类的输入可以显式降分辨率，用精度换延迟和带宽。这与"决策"的定位是一致的：它不需要看清每一帧的纹理，只需要够支撑判断题的视觉信息。

### 256K 上下文与"共享输入只收一次钱"

256K 的长度对决策模型来说价值不在"一次读完一本书"，而在于**把整个案件放进一次决策**。合同审查的冲突往往跨条款，合规检查需要看多轮 agent 交互的完整轨迹，如果每一道检查都单独发起请求，要么上下文被截断，要么重复计费。共享输入只计费一次的设计，把"几十道检查"的边际成本压到接近零，这是让 rubric 打分、批量合规这类用法在经济上成立的前提。

### 延迟与"一步解码"

120–170ms 的端到端延迟，和"输出 token 免费"其实是同一个技术取舍的两面：不做自回归展开，就没有 decode 阶段的串行依赖，延迟主要由输入编码和一次前向决定，且输入越长延迟越可控。官方文案里用的词是 "in milliseconds" 和 "in one step"，这个定位很直白。

反过来说，这也是它做不了的事。上下文里如果缺少信息、需要外部工具查证、或者要输出一段可读的解释，决策模型都不合适——它的输出空间被限死了。所以原文才会把"agentic routing and tool selection"单独列一块：它的角色是在 agent 链路里当那个**判断档位的齿轮**，真正执行还是交给生成模型和工具。

### 基准与第三方位置

官方提到的基准包括 Artificial Analysis Decision Index、AA-Omniscience-Decision、MMLU-Pro，以及社区讨论里反复出现的 Video-MME。79 分并列第一是官方给的定位。HN 评论区直接贴了 Artificial Analysis 的评测页链接（`artificialanalysis.ai/evaluations/...`），说明这个指数在选购时确实被当参考。

比较有意思的是评论区里出现了一个开源竞品的声音：有团队（Strands）自述其 Strands Decider V2 在部分基准上超过 Gemini Decision 2、部分略逊，唯一明显落后的是视频理解（Video-MME），并且承认正在补这个差距。这类"部分指标互有胜负"的表态，比"全面碾压"的宣传更接近这个品类的真实状态。

## 四、实践启示

### 先找出"决策形状的问题"

HN 上有条评论说得很准：用决策模型的关键不是换模型，而是**先在你的系统里找出"决策形状"的环节**——答案是一个封闭集合、需要多次一掷、且判断结果会直接驱动下游行为。按这个标准扫一遍典型系统，能找到的地方比想象中多：

- **入口分拣**：工单、邮件、客服通话的分类与转派。
- **门禁与核验**：agent 点击前的界面状态确认、上传内容的合规检查。
- **质量分级**：图像/视频缺陷的严重度打分，决定是否人工介入。
- **检索重排**：RAG 召回候选的 rerank，商品列表的排序修正。
- **长文合规**：合同、保单、报告上的多条目 rubric 检查。

反过来，如果答案是开放式的（解释原因、生成补丁、写摘要），或者需要多轮推理加上下文外查证，就不要硬套——那仍然属于生成模型的地盘。

### 成本算一遍就明白

0.10 美元/百万输入 token 加上输出零计费，按量算比以前"生成模型 + 解析 JSON"便宜。但 HN 评论区的一条反对意见很实在：Decision 2 的价格是 Jev（另一个决策模型）的两倍多，而"很多决策流水线是一次性的，不像写代码那样好的判断会不断复利"。这句话有两层意思：一是单次成本低不等于总成本低，二是决策类任务的价值密度通常低于需要长链推理的任务，所以溢价空间有限。

真正决定 TCO 的还是要看"原来这件事怎么做的"。如果原来是一个自训的小分类器，迁移到决策模型的收益是**不再维护训练数据、模型版本、标签漂移**；如果原来是一个大模型生成 JSON 再 parse，收益是**延迟、输出 token 费用和解析失败率**；如果原来靠人工扫，收益是**覆盖率**。这三种账要分开算。

### 别忽略"条件概率可作阈值"

决策模型返回的不只是标签，还有分数和 confidence。这对系统的价值在于**分级分流**：配合阈值，高置信度的走自动流程，中间的送人工复核，低置信度的重试或升级到更贵的模型。评论区有人提到这正是决策模型相对小模型的价值——小模型（他举的是 Qwen4-35b、Inkling 2 Mini 这类）在便宜的验证类任务上"信任度不够"，而校准过的概率让阈值策略变得可写。

### 迁移与集成路径

从工程接入看，官方给的清单说明这不是要你换一整套栈：已有 google-genai SDK、LangChain、OpenRouter、LiteLLM、Vercel AI SDK、Pydantic AI 的用法都能接；实时语音类的 Pipecat、LiveKit 也在里面——考虑到"通话音频直接分类、跳过 ASR"这个卖点，实时语音链路是最能吃到延迟收益的场景。已有 Decision 1 的用户官方说法是改模型名加读迁移指南，门槛不高。

## 五、社区讨论与争议

HN 这条帖子 349 points、101 条评论，观点分歧很清晰。

**关于发布节奏和成熟度**。一位用户说自己两周前想试 Decision 1，界面告诉他还在 beta，于是质疑"第一个还是 beta 就发第二个，是蹭热度吗"。另一位直接说"他们连 Decision 1 都没稳定下来"。这类声音指向一个信任问题：同一个 API 上线一个月、三十亿次调用，第二代就并列榜首，用户会怀疑迭代速度是不是跑在了稳定性前面。官方文档也确实把 Gemini for business 说成 public preview，说明企业侧的成熟度还在路上。

**关于渠道可用性**。不止一条评论在问"Vertex 上什么时候能用"，措辞相当不客气："又是 Google 一篇没有上 Vertex 的公告"、"我们重度用 Gemini，但这类发布我直接跳过，因为 Google 生态太碎"。这个抱怨在 Google 的新品评论里出现频率很高，但对实际落地影响很直接：企业用户的网络出口、合规审计和计费都绑在云平台上，AI Studio 里有而 Vertex 里没有，等于生产环境用不上。实际上官方原文明确写了 Gemini for business 走 Google Cloud 上的 Gemini Decisions API，所以这里更像是"不同地区/项目开通节奏不齐"的体感问题——但用户体感本身就是问题。

**关于定价**。"$0.10 每百万输入、输出不收钱，还有免费层"这条在评论区被拆得很细。最尖锐的一条只回了一句：**"如果你不付钱，你就是产品"**。另一条把 Decision 2 和 Jev 摆在一起：分数可以，但价格两倍多，决策流水线又不像写代码那样能复利，划不来。也有人反问"这个类目里有很多不错的开放权重模型"，以及一位在 RTX 上找自托管方案的开发者问"4B 或 9B 有没有能打的"——这几条合在一起说明：决策模型的竞争不只在榜首，也在"够便宜、够好部署"的那一档。

**关于"前沿"的定义**。有评论问得很直接："到底有没有 'frontier model' 的定义？还是只要是大厂发布的都这么叫"。这算是这个品类里少见的一句元问题。答案很难有，但可以看出读者对"并列第一"这类表述已经比较免疫。

**关于这个品类是否被低估**。这是帖子里最乐观的声音：有人认为决策模型才是 AI 真正用来驱动自动化的方式，机器人、computer use、drive-thru 点单、以及一切"动作集合是封闭的"场景都会由决策模型跑，而聊天式模型适合开放任务（比如编程）。另一位补充了反向的边界：**你需要专门去找"决策形状的问题"，才有可能用好它**——他自己用的时候发现，Jev（他判断其底座大概率是 Qwen 3.5 且可能"刷榜"）在分布外任务上表现不佳，这类怀疑促使他同时盯多家模型。还有人提醒："决策模型的可靠性在低成本和低延迟场景的价值，可能比榜单分数更重要。"

**关于实际体验**。评论区有几条具体的使用报告，可信度比抽象争论高：一位用户用自己的硬币鉴定任务（"这枚是什么类型、哪一年"）做对比，给模型 130 个年份候选让它选，结果年份和类型的准确率都到了约 **93%**，说自己"可能用得不太对，但比其他所有模型都好"；另一位在拉丁语有声书项目里用决策模型判断"这个词为什么是某个格"，具体到"到底是哪种夺格"；还有人在自研的 MTG（万智牌）推演引擎里做对比，说在这类小任务上比某个开源 MoE 模型表现更好。这些例子的共性是：**候选集合明确、答案可验证、对"解释"没有要求**——正好是决策模型的甜区。

**关于随机封号这类非技术抱怨**。评论里也有人把话题扯到账号政策上，说"在基本问题解决之前，发这些有什么用"。这跟模型能力无关，但确实会影响一部分开发者的选型情绪。

## 六、总结与观点

Gemini Decision 2 真正值得注意的不是 79 分并列榜首，而是它把这个品类的**成本结构**讲清楚了：答案集合固定，就不需要生成 token；一次输入只计费一次，就可以在一个请求里挂几十道检查；不做自回归解码，延迟就能压到 120–170ms。这套组合拳对"门禁、分拣、核验、重排、合规检查"这几类工作来说，逻辑上是成立的，而且比"训一堆小分类器"和"生成 JSON 再 parse"都省事。

我们的判断是：**它适合当 agent 系统里的判断层，不适合当 agent 本身**。适合的团队是那些已经把流程拆成了明确候选集、痛点在延迟和批量成本上的团队；不适合的是任务本身需要开放式生成、或者答案需要多轮查证的团队。对个人开发者，$0.10/百万输入加免费层意味着试错成本很低，值得拿自己手上的"识别/分拣/分级"任务做一次 A/B——评论区那两位用硬币年份和拉丁语格位做测试的人，其实就给出了最靠谱的验证方法。

保留意见有两条。其一，发布节奏跑在稳定性前面：Decision 1 还挂着 beta，第二代就上了榜，企业客户在 Vertex 侧能不能用、什么时候能用，评论区的抱怨是真实的。其二，"前沿"这个词在这个品类里没有共识，79 分与 Jev、开源权重方案之间的差距，在不同任务上会翻转；有团队公开说自己在 Video-MME 上落后、在别处领先，这种表态反而提醒我们别只看单一榜单。

后续值得盯的三个点：官方有没有放出更细的技术报告（尤其是"一步解码"的实现和多语言/长上下文的评测方法）；Vertex 和 Gemini for business 的 GA 时间；以及那个 256K 上下文下的成本曲线——如果"一次请求挂一百道 rubric 题"真能稳定跑，很多今天还在用人工抽检的合规流程会被重写。

原文：<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/>
讨论：<https://news.ycombinator.com/item?id=50911482>
