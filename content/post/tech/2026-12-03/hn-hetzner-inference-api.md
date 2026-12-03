---
title: "Hetzner 杀入 AI 推理市场：EU 托管、OpenAI 兼容、零数据保留"
date: "2026-12-03T16:00:00+08:00"
description: "德国主机巨头 Hetzner 正式推出 Inference API：托管在欧洲自家数据中心，兼容 OpenAI 与 Anthropic 接口，主打零数据保留、开放权重模型与透明按量计费。本文拆解其模型阵容与定价体系，并梳理 Hacker News 社区关于数据主权与服务稳定性的讨论。"
author: "Cheman"
slug: hn-hetzner-inference-api
source_article: "https://www.hetzner.com/ai/inference-api/"
source_name: "Hacker News"
draft: false
tags: ["Hetzner", "AI推理", "OpenAI兼容", "数据主权", "GDPR", "Hacker News"]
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

本文基于 [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/)（hetzner.com，2026-11 上线）的解读与延伸，观点归纳自原文及 Hacker News 社区讨论。

> 今天在 Hacker News 上看到一个有意思的讨论：以"性价比 VPS之王"闻名的德国主机商 Hetzner，正式推出了 **Inference API** —— 一个完全托管在欧洲自家数据中心、兼容 OpenAI 与 Anthropic 接口的 AI 推理服务。帖子拿下 560 分、190 条评论，热度不低。对欧洲开发者来说，这是一个"数据主权 + 开放权重 + 透明定价"三合一的新选项；而对整个推理 API 市场来说，又一个重量级玩家下场了。

## 一、事件背景

Hetzner 在开发者圈子里不需要太多介绍：靠廉价而稳定的 VPS 和独立服务器起家，是无数个人项目和小公司的第一台服务器。但这几年他们在 AI 领域的动作明显加快——先上架了 GPU 独立服务器产品线（GPU-Line），随后搞了一个免费的原型实验，让客户试用推理服务来收集反馈。官方的说法很直白：实验期间收到的反馈里，大家一直在喊"给我们一个推理 API"，于是原型转正成了正式产品。

这次正式发布的 Inference API，核心卖点可以概括成四句话：

- **零数据保留（Zero data retention）**：不存储聊天记录和生成结果，不用你的数据训练模型，对所有客户默认生效，无需额外配置；
- **托管在欧洲**：模型无一例外跑在 Hetzner 自己的数据中心，GDPR 合规、ISO 27001 认证；
- **开放权重模型**：模型 openly available，没有供应商锁定；
- **透明计费**：按百万 token 计价，无订阅费，可自设消费上限，还支持 prompt caching 降价。

有意思的是，官方首页还放了一句来自 ChurchTools Innovations GmbH AI 工程师 Jens Grünwald 的证言："我们找了很久的东西。在欧洲处理我们的敏感数据，不受美国或中国公司的影响。"——一句话把目标客户画像说透了。

## 二、核心观点拆解

把官方宣传拆开看，真正值得注意的论点有三个。

**第一，"兼容性即迁移成本"。** Hetzner 没有自造 SDK，而是直接实现了 OpenAI 和 Anthropic 两套接口：`/v1/chat/completions`、`/v1/responses`、`/v1/embeddings`，外加 Anthropic 风格的 `/v1/messages`。官方给的迁移路径只有三步：换 base URL、填 API token、选个模型跑起来。OpenCode、Open WebUI 这类现成的 OpenAI 兼容工具可以直接接上，官方甚至准备了 n8n 工作流自动化的教程。这个策略明显是想从存量市场里"抢人"——你现有的代码一行不用改，改个地址就能把流量切过去试试。

**第二，"零保留"是默认承诺而非可选项。** 很多云厂商的"不训练你的数据"是写在企业合同或某个开关里的，Hetzner 把它做成了全量默认策略：prompt 和响应都不存，日志和账单数据里也不含请求内容。唯一的技术性例外是 prompt caching——为命中缓存，部分 prompt 会短暂存放在内存（RAM）里，服务器自动丢弃，用户无法取回。这个坦白程度在行业里算说得过去的。

**第三，"可控的成本上限"。** 每个 API token 自带消费上限，默认 10 欧元（不含 VAT），可以自己调低——官方建议测试时设 1 欧元。额度用尽后 API 返回 HTTP 429 拒绝后续请求。没有免费试用，但官方的理由是"初始测试通常只花几分钱"。对于要做成本治理的团队，这种"硬上限"设计比"月账单惊喜"友好得多。

## 三、技术细节

### 模型阵容与定价

目前上架四个开放权重模型（截至 2026-11，价格均为不含 VAT 的每百万 token 单价）：

| 模型 | 开发方 | 参数量 | 上下文窗口 | 任务 | 输入价 | 输出价 | 缓存输入价 |
|------|--------|--------|-----------|------|--------|--------|-----------|
| GLM 5.3 Flash | zai-org | 320B | 1,048,576 | 聊天/代码/视觉 | €0.10 | €0.40 | €0.025 |
| GLM 5.3 | zai-org | 753B | 1,048,576 | 聊天/代码 | €0.63 | €2.52 | €0.158 |
| Kolibri 1 | Aleph-Alpha | 78B | 262,144 | 聊天/代码 | €0.07 | €0.28 | €0.018 |
| BGE M3 | BAAI | 0.57B | 8,192 | Embedding | €0.01 | 免费 | — |

几个值得留意的点：GLM 5.3 Flash 是唯一支持图像输入的模型，一百万输入 token 只要 0.1 欧元，缓存命中后低至 0.025 欧元；BGE M3 的输出完全免费，做 RAG 检索的 embedding 成本几乎可以忽略；Kolibri 1 来自德国本土的 Aleph Alpha，官方明确说它面向德语和英语的聊天与 RAG 场景——这显然是给"德语区合规客户"准备的本土化选项。

官方 FAQ 给的选型建议也很实在：复杂编码和 agent 任务用 GLM 5.3，快速回答用 GLM 5.3 Flash，德英双语聊天和 RAG 用 Kolibri 1，向量化用 BGE M3。按量计费意味着"拿自己的场景跑个对比测试"只花几分钱。

### 接入示例

用 OpenAI SDK 只需改 base URL（以下代码来自官方文档原文）：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://inference.hetzner.com/v1",
    api_key="<YOUR_INFERENCE_TOKEN>",
)

r = client.chat.completions.create(
    model="zai-org/GLM-5.3-Flash",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(r.choices[0].message.content)
```

或者裸 curl：

```bash
curl https://inference.hetzner.com/v1/chat/completions \
  -H "Authorization: Bearer <YOUR_INFERENCE_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"model": "zai-org/GLM-5.3-Flash", "messages": [{"role": "user", "content": "Hello!"}]}'
```

### 限制与注意事项

- **速率限制**：每个 token 对每个模型每分钟 100 个请求（并发请求也计入），可在 Console 申请更高额度；官方明确表示在限额内"可持续、自动化地满负荷使用"；
- **消费上限**：per-token 默认 €10，超限返回 429；
- **端点缺失**：`/v1/completions` 和 `/v1/batches` 不可用——如果你还有依赖旧版 completions 接口的脚本，迁过来之前要改造；
- **模型卡信息**：页面标注"as of 11-2026"，模型和价格显然还会变动，生产环境接入前建议再核对一次官方文档。

至于可持续性，官方顺带提了一句：数据中心用 100% 可再生电网电力，采用无水冷却。对某些欧洲企业客户的 ESG 报告来说，这可能不只是营销话术。

## 四、实践启示

**如果你在欧洲做 B2B 或处理个人数据，这个服务值得进候选清单。** GDPR 下的数据出境评估是很多团队的噩梦，"数据不出欧盟 + ISO 27001 + 零保留"三件套能直接砍掉法务流程里的一大段。即便你最终选了别的供应商，Hetzner 的存在也给了采购谈判一个筹码。

**迁移验证成本极低，建议这样试水：** 在 Console 创建一个消费上限设为 €1 的专用 token，把现有应用的 base URL 指向 `https://inference.hetzner.com/v1`，用影子流量跑几天对比质量。1 欧元上限保证了即使出问题，损失也只是一杯咖啡钱。别忘了给 token 单独管理——按官方设计，每个 token 的上限是独立的。

**Prompt caching 是显性省钱点。** 重复前缀（长系统提示词、few-shot 示例、RAG 里的固定上下文）的输入 token 按缓存价计费，以 GLM 5.3 Flash 为例是原价的四分之一。如果你的应用有大量重复 prompt 结构，把公共前缀放在消息序列开头就能吃到这个折扣。

**但要注意两件事：** 一是模型阵容只有四个，如果你的工作流依赖某个特定的闭源模型（比如 Claude 或 GPT 系列），这里没有替代品，只能换模型；二是 embedding 模型 BGE M3 的上下文窗口只有 8,192 token，长文档切分策略要自己处理好。

## 五、社区讨论与争议

HN 评论区的焦点倒不完全是推理 API 本身，而是分裂成了几个话题。

**最大的一派是"欧洲数据主权"的拥护者。** 用户 michaelanckaert 的看法很有代表性：对想要"欧盟境内、可靠推理伙伴"的欧洲公司来说这是好事，Hetzner 多年积累的客户信誉摆在那里；他现在用的 OpenRouter 里不少上游供应商"信誉不太干净"，所以这个新选项对他是不用犹豫的选择。他还希望接下来能看到 DeepSeek 和 Kimi 的模型上架。

**第二类是对 OpenRouter 的集中吐槽。** 用户 jampekka 直言"对很多模型来说 OpenRouter 几乎不可用"——速率限制频繁触发，页面宣称端点成功率 99%，实际使用却可能超过一半的请求失败。另一位用户 CivilisedG 补充：十月份跑两个旧 Mistral 模型的基准测试，被限流整整两小时；目录里列出的供应商，测试调用正常、真实请求却返回 404，因为路由行为取决于你发送的参数。这类抱怨解释了为什么一个"单一供应商、直连、透明"的 API 会有市场——中间层的路由魔法并不总是加分项。

**第三类争论是 Hetzner 自家的稳定性口碑，尤其集中在 Object Storage（S3 服务）上。** 这是评论区最尖锐的部分：luke5441 报告纽伦堡的 S3 在彻底不可访问 15 小时后又降级运行了 6 天，期间还丢了部分对象版本；traceroute66 说自己的使用是"一场噩梦"，因为响应头不匹配导致与 AWS 官方库不兼容，提交调试日志后支持团队再无下文；hit8run 的评价只有一句"Hetzner S3 is a mess"。当然也有人替 Hetzner 说话：locknitpicker 反驳说 Hetzner 的故障公告反而比 AWS/GitHub 透明（"昨天 GitHub 挂了，状态页还是全绿"），而且推理服务和持久化存储根本不是一回事。还有一条支线剧情同样热闹：多位用户抱怨 GCP 大面积封锁 Hetzner 的 IP 段，locknitpicker 用了多年的固定 IP 突然无法从 Kubernetes 镜像仓库拉取镜像，投诉无门。

**最后是经典的 uptime 论战。** trantor 说维护通知太短、宕机比别家多；esskay 晒出手里约 30 台服务器"和其他大厂一样可靠"；dachris 在 Hetzner 跑了 13 年裸金属"没有大问题、成本极低"；anilakar 则指出其内网偶尔有最长 15 分钟的中断。双方都拿不出统计意义上的证据，属于典型的个人经验对轰——但从样本量看，Hetzner 的基础盘口碑依然是正面的。

## 六、总结与观点

我们的判断：**这次发布是 Hetzner 一次相当聪明的产品化，但还不是"换个供应商"级别的迁移理由。**

认同的部分：数据主权 + 零保留 + OpenAI/Anthropic 双兼容的组合，精准打中了欧洲市场真实存在的痛点；价格表透明得近乎"挑衅"，加上 token 级消费上限，对成本敏感的个人开发者和小团队是实打实的友好。迁移成本趋近于零，试错的代价就是几分钟和几分钱。

保留意见的部分：模型阵容太薄——四个开放权重模型覆盖不了需要闭源旗舰模型的场景，也还没有社区呼声很高的 DeepSeek/Kimi；Hetzner 在"新托管服务"上的工程记录喜忧参半（Object Storage 的口碑就是前车之鉴），推理服务的长期稳定性和容量规划还需要时间验证。另外评论区没人提到 SLA 条款，对严肃生产环境这是必须问清的问题。

后续值得关注的：一是模型目录的扩充速度（尤其是 agent 任务相关的模型）；二是是否推出批量推理（batches）等高阶端点；三是欧盟 AI 主权叙事下的政策红利——如果欧盟层面继续推"数据留在欧洲"，Hetzner 这类本土基础设施提供商的位置会越来越舒服。

原文：[Hetzner Inference API](https://www.hetzner.com/ai/inference-api/) · 讨论：[Hacker News](https://news.ycombinator.com/item?id=50712416)
