---
title: "Rex 全面开放：一个没有终端概念的终端多路复用器"
date: "2026-12-04T07:00:00+08:00"
description: "Superlogical 的终端应用 Rex 取消等待名单全面开放。本文解读它的『多路复用器』架构野心、与 tmux 的本质差异、Agent 驱动设计，以及 HN 社区关于闭源、商业模式与 Android 缺位的争论。"
author: "Cheman"
source_article: "https://www.superlogical.com/updates/rex-available-to-everyone"
source_name: "Hacker News"
slug: hn-rex-is-now-available-to-everyone
draft: false
tags: ["Rex", "终端", "tmux", "AI Agent", "Hacker News"]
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

> 本文基于 [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论。

2026 年 12 月 3 日，Superlogical 团队宣布终端应用 **Rex** 取消等待名单，向所有人开放——不需要邀请码，甚至不需要注册账号。这篇发布文在 Hacker News 上迅速冲上热门，拿到了约 530 分、200 多条评论的热度。

一个终端应用凭什么有这么大的声量？原因大概有两个：一是这家公司的背景——联合创始人 Mitchell Hashimoto 是 HashiCorp（Vagrant、Terraform 的缔造者）的创始人之一，Alasdair Monk 也是资深产品工程师，他们对开发者工具的理解在社区有相当的可信度；二是 Rex 的定位不止是"又一个好看的终端"，它自称是**"面向所有工作的多路复用器"（the multiplexer for all work）**，而终端只是它的第一个应用。这篇文章会把官方发布的内容和 HN 评论区的争论拆开来看。

## 一、事件背景

Rex 的发展节奏很典型：先小范围私测，再大规模公测，最后全面开放。

- 私测阶段：约 50 人日常使用数月；
- 2026 年 10 月 5 日开始公测，累计向接近 **14 万** Early Access 报名者发出邀请；
- 12 月 3 日正式对所有人开放，官方称目前它已是"数万人日常主力工具（daily driver）"。

这次开放同步放出了三块拼图：

- **Rex for macOS**：旗舰原生客户端，自带一个本地 Rex Server，也能连接任何其他 Rex Server，可以直接替换你现有的终端或多路复用器组合；
- **Rex for iPhone / iPhone Duo / iPad**：从手机或平板连到任意 Rex Server，查看长时间运行的任务，或回应一个正在等你输入的 Agent；
- **Rex Server**：支持 Linux、Windows、FreeBSD，跑在你的开发机、构建服务器或家庭实验室（homelab）上，Mac 端通过 SSH 或 Tailscale 连接。

平台要求：macOS 客户端需要 macOS 15 及以上，iOS 客户端需要 iOS 18 及以上。价格是"免费，且永远免费"——官方承诺无账号、无遥测、无分析、无任何追踪，支持自托管。

## 二、核心观点拆解

官方发布文有几个值得逐条咀嚼的论点。

**1. "魔法终端" = 原生前端 + 多路复用后端。** Rex 把终端的"前端"（渲染、输入、窗口管理）和"会话本体"（跑在 Server 上的进程）拆开。会话属于 Server 而不是某个窗口，所以断开连接、更新应用、甚至崩溃重启之后，编辑器、REPL、Agent 都能回到中断前的原样，任何设备都能随时接管。这本质上是 tmux 验证过的模型，但 Rex 把它从命令行工具重新做成了带原生 UI 的产品。

**2. 任何机器都该像 localhost。** 这是官方反复强调的体验目标。会话跑在 Rex Server 上，连接方式支持 SSH、Unix socket、Tailscale；跨机器复制粘贴文本甚至图片也是内置能力。你在手机上看到的状态和你在 Mac 上看到的完全一致，因为它们看的是同一个 Server 上的会话。

**3. 为 Agent 和脚本而生。** 这是 2026 年终端产品最有意思的转向。Rex CLI 提供了对终端交互的低层访问：在任意主机的任意面板里启动命令、等待结束、读取屏幕和回滚缓冲、注入输入、流式接收每个事件。官方给出的示例非常直观：

```bash
rex run --label tests --split=below -- make test
rex wait tests ; echo $?
rex capture -b tests | grep -- '--- FAIL'
```

这三个命令串起来就是一条完整的流水线：起一个测试任务、阻塞等它跑完、抓屏找失败信息。这些可以用 shell 脚本串接，也可以用 Lua 通过 `rex do` 编写。更关键的是，程序可以通过开放协议主动告诉 Rex 自己的状态——工作中、等待人工、还是已完成——官方明确说这意味着"用正经 API 取代屏幕刮取（screen scraping）"。这直接命中了当下 Agent 工具链最痛的点：Agent 跑在终端里，外部监控它基本靠轮询输出文本。

**4. Activity Mode。** macOS 客户端里，当你同时管理十几个进程时，Activity Mode 会把它们分组为"运行中 / 等待你 / 已完成"，配合系统级富通知，保证一个被阻塞的 Agent 不会被遗忘。这是把"人机协作调度"做进了产品 UI，而不是让你自己写 watch 循环。

**5. 终端只是第一个应用。** 这是最有野心的一句。Mitchell Hashimoto 在评论区专门发长文澄清：**"Rex Server 里没有任何关于终端的概念（the Rex Server has no concept of a terminal）"**——在 Server 的代码里，你搜不到 terminal、pty、VT 流这些词。终端只是平台上的一个"块（block）"，一种应用类型。他甚至预言：不到 12 个月，我们会看到完全没有终端出现在截图里的 Rex 使用场景。

## 三、技术细节

把官方信息和 Hashimoto 的评论区发言拼起来，Rex 的架构轮廓大致是这样的：

```
┌─────────────┐  ┌──────────────┐  ┌────────────┐
│ macOS 客户端 │  │ iPhone/iPad  │  │ 脚本 / CLI │
│ (原生前端)   │  │ 客户端       │  │ rex run…   │
└──────┬──────┘  └──────┬───────┘  └─────┬──────┘
       │   SSH / Unix socket / Tailscale │
       └───────────┬────┴────────────────┘
                   ▼
          ┌─────────────────┐
          │    Rex Server   │   ← 内部没有"终端"概念
          │  会话/块的宿主   │     只有通用的块与流
          └──────┬──────────┘
                 ▼
     终端块 │ (未来的) 其他类型块
```

**自定义多路复用协议。** 官方称协议"从第一天就是为多路复用设计的，以保持低延迟"。这里有一个值得注意的细节：评论区有人质疑"为多路复用设计"是否真能解决远程输入延迟问题（这是 mosh 这类工具的核心战场），Rex 的答案是协议级优化加上多种传输通道（SSH、Unix socket、Tailscale）可选。本地走 Unix socket 几乎零开销，远程走 Tailscale 的 WireGuard 隧道，至少给了用户把延迟控制在自己手里的选项。

**与 tmux 的架构差异。** Hashimoto 强调 Rex 和 tmux "架构上根本不同，只是实现了部分相似的功能"。tmux 的模型是：pty 由 tmux server 持有，客户端是纯终端渲染器，一切围绕终端会话。Rex 的模型是：Server 持有的是通用的"块"（block），终端块只是其中一种，块的输入输出、状态（working/waiting/done）都是协议层面的一等公民。这个抽象正是它能同时服务人类（原生 UI）和程序（CLI/API）的原因——两者消费的是同一份结构化会话数据。

**底层终端技术。** 评论区有人指出 Rex 底层使用了 libghostty——也就是 Hashimoto 自己开源的终端 Ghostty 的核心库。也就是说渲染这一层的技术栈部分来自开源社区，而 Rex 本身闭源。这个组合成了后面争议的引信。

**渲染与体验细节。** macOS 客户端强调原生：分屏、标签页、切换动画流畅，大量输出流式刷屏时每次按键仍然即时落地；命令面板（command palette）让所有操作几步可达；41 个内置主题；自定义键位绑定。这些是产品层面的打磨，从 beta 用户反馈看确实做到了"丝滑"级别的口碑。

## 四、实践启示

对不同的读者，Rex 这波开放意味着不同的实操价值。

**如果你在多台机器之间穿梭。** 典型配置是：在开发机/构建机/homelab 上装 Rex Server，Mac 装客户端，手机装 iOS 端，全部走 Tailscale 组网。合上笔记本走人，会话不死；路上用手机看构建进度、回答 Agent 的提问；回到工位，Mac 上重新打开，一切原样。评论区用户 ncphillips 的用法更激进：工作本上常驻 6 个带 Rex Server 的沙箱，所有个人设备通过 Rex 互联，称"快、漂亮、UX 极佳"。

**如果你在跑大量 AI Agent。** Rex 的 CLI + 状态协议组合值得认真研究。传统做法里，编排 Agent 要么粗暴地 spawn 子进程拿 stdout，要么 screen scraping 轮询屏幕内容。Rex 把"在任意主机的面板里起任务、等结束、读屏、收事件流"做成了标准命令，程序还能主动上报三态状态。有用户分享的实战：让 Agent 自己开一个面板实时展示"正在做什么、下一步是什么、需要我做什么决策"——Agent 自主管理 UI，人只看仪表盘。这对长时间运行的 eval、多 Agent 并行任务几乎是为场景定制的能力。

**如果你是 tmux 老用户。** 评论区有一场很有代表性的对话。有人问"这不就是 tmux 加手机 App？"，得到的回答是：功能上确实大体重叠，但体验差距明显—— quitting 客户端重开、一切会话原样恢复且"记得哪个窗口干了什么"；tmux 也能做到 detach/resurrect，但需要 TPM、resurrect、continuum 这类插件堆出来的 hack。另一位 5-6 年 tmux 用户的评价很中肯："仅作为终端+mux，Rex 已经比 terminal+tmux 组合更快、更顺滑"，不过他也指出 Rex 目前还没有状态栏。tmux 的学习曲线对新手是硬门槛，Rex 有原生菜单、不需要去 man page 里查快捷键——这决定了两者的目标人群并不完全重合。

**过渡期的现实选择。** Linux 原生客户端还没发布（Server 已可用，官方说 2027 年会补上）；Windows 客户端还在 alpha，约 5000 名用户在测试，公版预计 2027 年初；Android 客户端只在内部测试。所以当前完整的"全家桶"体验是 macOS + iOS；Linux/Windows 用户可以先跑 Server，客户端继续用开源生态凑合。Android 用户评论区里被反复推荐 Paseo，另外 herdr、cmux、orca、bb 这些同类工具也被频繁提及——这个赛道在 2026 年的拥挤程度可见一斑。

## 五、社区讨论与争议

530 分的帖子评论区自然不会只有彩虹屁，几个争论焦点都值得展开。

**闭源之争。** 最高频的争议。有人直白地说："2026 年了你还在用闭源终端应用？"也有人表示"真心希望他们最终开源"。反驳方的观点是：没有义务开源，Claude Code 和 GitHub 也是闭源的，它们有大量开源替代品可供选择；而且既然底层 libghostty 是开源的，愿意折腾的人自有出路——比如开源同类项目 Herdr。这条争论线本质上没有结论，但它揭示了 Rex 的一层信任问题：**你的所有终端会话都经过这个闭源软件**，官方只能用"无遥测、无追踪、可自托管"的承诺来背书。对安全敏感的团队，这会是过不去的坎。

**"它到底是什么"之争。** 评论区获赞不少的一句吐槽来自 ahmedfromtunis："发布一个东西，难道不应该先介绍这是个什么东西吗？为什么我要读完一大堆词藻还是不明白？"官方首页和发布文确实默认了读者懂 tmux、懂 Ghostty、懂多路复用，对圈外人不够友好。还好社区自己补了课："把它当成原生 tmux 就行，只是比终端+tmux 的组合快 10 倍"；还有用户坦承自己 beta 用了几周"还是没完全 get 到，感觉就是个更漂亮的 Ghostty"——期望管理是这类产品叙事的真实短板。

**商业模式之争。** "永久免费、不卖客户端和服务器"自然引出"那怎么赚钱"。有人按 HashiCorp 的历史猜"肯定是 Rex Enterprise 或 Rex Cloud"。Hashimoto 没有正面公布，但给了两个方向性提示：一是企业级的**访问控制与审计**——整个公司的机器都变成 Rex Server 后，谁能在什么时候访问哪台机器是个巨大的产业（他提到自己前公司在该品类做到过九位数美元收入）；二是**弹性机器**——"让每台机器像 localhost"的反面是"不是人人都有一台 Windows 测试机"，如果按需从 macOS 窗口里魔法般分出一个 Windows 面板，机器从哪来、谁付费，想象空间就在这里。翻译成人话：Rex 大概率走"工具免费 + 企业管控/弹性算力收费"的路线，和 HashiCorp 当年的开源商业剧本有血缘关系。

**赛道价值之争。** 也有人质疑整个品类的存在意义：既然编码 Agent 正在从终端进化出 GUI（Claude Code Desktop、Codex Desktop 之类），为什么还要把宝押在终端上？Hashimoto 的回应是把时间线拉开："终端今天不但没死，反而比历史上任何时候都流行"（编码 Agent 确实让终端重新成为主流工作面），先把当下最大的生态吃下来，再谈"不止终端"的未来。至于"12 个月内出现没有终端的 Rex 截图"这个预言，社区普遍持观望态度——有人说得刻薄："换个说法就是，目前唯一的应用恰好是终端。"

## 六、总结与观点

Rex 全面开放这件事，单看是一个质量很高的终端产品结束了公测；往大看，它是 2026 年"Agent 时代基础设施"竞争的一个缩影——终端是 Agent 最主要的工作现场，谁把终端会话做成可编程、可移动、可恢复的基础设施，谁就卡住了人机协作的入口。

我们认同的部分：把会话与前端分离、把 Agent 交互做成正经协议而不是屏幕刮取、Activity Mode 的三态分组，这些都是对真实痛点的回应，产品打磨口碑也确实好。需要保留的部分：闭源加"永久免费"的组合意味着你的工作流深度绑定了单一公司的承诺，商业模式未明之前，把它当作个人工具尝鲜很合理，把整个团队工作流迁上去则需要再等等看；Linux 与 Android 客户端缺位也让它暂时做不了"所有设备"的通用层。

后续值得盯的三件事：一是 2027 年初的 Windows 客户端公版和 Linux 原生客户端能否兑现；二是"非终端的块"什么时候出现——这决定 Rex 是 tmux 的替代品，还是真正的工作操作系统；三是商业模式公布后，"免费且无遥测"的承诺是否依然成立。

- 原文：[Rex is now available to everyone — Superlogical](https://www.superlogical.com/updates/rex-available-to-everyone)
- HN 讨论：[news.ycombinator.com/item?id=50749139](https://news.ycombinator.com/item?id=50749139)
- 产品主页：[superlogical.com/rex](https://www.superlogical.com/rex)
