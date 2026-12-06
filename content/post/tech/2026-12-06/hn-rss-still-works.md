---
title: "RSS 还活着：一份收录 152 个工具的「RSS 宇宙」全景图"
date: "2026-12-06T17:00:00+08:00"
description: "Hacker News 热帖「RSS Still Works」指向一份独立维护的 RSS 工具目录：152 个应用与工具、14 个分类、链接全部人工验证。本文拆解这份生态地图背后的趋势——AI 阅读器崛起、自托管复兴、Newsletter 逃亡潮，并梳理社区里关于全文输出、算法重排、平台关停 feed 的争议。"
author: "Cheman"
slug: hn-rss-still-works
source_article: "https://toolbox.rss.here.now/"
source_name: "Hacker News"
draft: false
tags: ["RSS", "Atom", "RSSHub", "自托管", "信息获取", "Hacker News"]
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

本文基于 [The RSS Universe（toolbox.rss.here.now）](https://toolbox.rss.here.now/) 的解读与延伸，观点归纳自原文及 [Hacker News 社区讨论](https://news.ycombinator.com/item?id=50778105)。

RSS 大概是被「宣告死亡」次数最多的互联网协议。2013 年 Google 关闭 Google Reader 时，无数人给它写了讣告；算法推荐流统治信息分发的这十年里，它更像一个怀旧符号。但 2026 年 12 月初，Hacker News 上一条只有四个词的帖子 **「RSS Still Works」** 拿到了 308 个赞和 108 条评论——它甚至不是什么新产品发布，只是指向一份名叫 *The RSS Universe* 的工具目录。这份目录收录了 **152 个应用与工具、横跨 14 个分类**，自称所有链接都经过人工验证可用，最近一次更新就在 2026 年 12 月 5 日。

一份「链接列表」能在 HN 冲上 300+ 分，本身就说明了一件事：人们不光在用 RSS，而且对这个反算法的信息获取方式怀有相当强的情绪共鸣。本文带你把这份生态地图完整过一遍，看看 RSS 到底活成了什么样子。

## 一、事件背景

先交代清楚「主角」是谁。*The RSS Universe* 是一份独立维护的在线目录，副标题就叫「RSS still works. Here's what's out there.」。它不做排名、不接受竞价排序，定位是「一份实用的索引」：每个条目配一句简短说明、定价信息和直达链接，目标是帮你快速找到趁手的工具。

目录把整个生态切成了 14 个类别，大致可以分为五层：

- **阅读端**：在线托管阅读器、自托管阅读器、桌面与移动客户端、播客客户端；
- **供给侧**：Feed 生成与转换工具——给没有 feed 的网站「造」feed，把困在邮箱里的 Newsletter「解救」出来；
- **管道层**：监控告警、社交平台交叉发布；
- **入口层**：搜索与发现——帮你找到值得订阅的源；
- **地基**：标准规范、解析库、API 与开发工具、浏览器扩展、精选列表。

这个分层结构本身就是一份生态健康报告：一个「死掉」的协议，不会有人为它维护 152 个工具的活水链接。

## 二、核心观点拆解

逐层看这份目录，能读出几个明显的趋势。

**趋势一：AI 正在全面渗入阅读器，但「冷静派」同时崛起。** Feedly 内置了名为 Leo 的 AI 助手做监控与研究；Glanced 提供 AI 摘要和重复报道合并；自托管的 Hotaru 给每条内容打 Signal（信号）、Facts（事实）、Hype（炒作）三种分数；Readfine 允许用户自带 API Key 生成 AI 早报。但目录里同样醒目的是另一派：SereneReader 的卖点是「刻意省略」——无广告、无 AI 摘要、无算法相关性、无跟踪像素；Go 写的 Fusion 更是在项目简介里直接声明「刻意不带任何 AI 功能」。一个生态内部出现如此鲜明的价值观分裂，恰恰说明它活着——死东西不会有路线之争。

**趋势二：自托管长盛不衰。** Miniflux 被称为「极简主义者的梦想」：单个 Go 二进制加 PostgreSQL，内存占用约 100MB；Yarr 更极端，单二进制内嵌 SQLite，零配置；FreshRSS 是最流行的 PHP 自托管方案；用 Nextcloud 的用户装个 News 插件就得到一个完整阅读栈。这条「自己的 feed、自己的服务器、自己的数据」路线，十年来从未中断。

**趋势三：Newsletter → RSS 的「邮件解放」运动。** 这可能是目录里最成规模的品类：Kill the Newsletter! 给你一个邮箱地址，发到那里的每封 newsletter 自动变成 Atom 条目；newsfeed.email 为每份 newsletter 分配专属地址，让订阅不占用真实邮箱；Mailbrew 把 newsletter 和 RSS 合并成定时邮件摘要；连付费阅读器 Feedbin 都会给你生成一个能把邮件转成 RSS 的地址。邮件列表这种「封闭协议」，正在被开放协议从两头渗透。

**趋势四：供给侧高度工程化。** RSSHub 号称全球最大的 RSS 网络，5000+ 实例把数百个平台变成 feed，口号是「Everything is RSSible」；RSS-Bridge 用 PHP 实现了 400+ 座通往 YouTube、Telegram、Reddit 等平台的「桥」；Rust 写的 snugrss 用 TOML 配置里的 CSS 选择器把任意网页刮成 RSS 2.0；feed-mixer 更巧妙——读一份 OPML 订阅列表，并发抓取所有源合并成一个 Atom feed，专为跑在 GitHub Actions 上设计，发布到 GitHub Pages，连服务器都不需要。

**趋势五：互操作依然靠「遗产协议」。** 目录里大量客户端标注着兼容 Google Reader API 或 Fever API——前者是 2013 年就已死去的 Google Reader 的私有接口，被社区逆向实现后活成了事实标准。NetNewsWire、Read You、Capy Reader、Chaski 这些不同平台的客户端，都靠这两个「祖传协议」对接 FreshRSS 或 Miniflux。开放协议的生命力和标准化投入的停滞，在这里体现得同样充分。

## 三、技术细节

对不熟悉 feed 技术栈的读者，补一点必要的背景。

**RSS/Atom 本体。** 两者都是 XML 格式：一个 channel/feed 描述源本身，若干 item/entry 承载每条内容。RSS 的 `enclosure` 标签允许把音频附件挂进条目——这就是为什么目录里播客分类的引言写着「播客就是带音频附件的 RSS」。AntennaPod 这样的开源播客客户端可以直接订阅任意 RSS feed，不需要任何中心化平台。

**同步协议层。** 单机阅读器不需要同步，但跨设备场景需要服务端存状态。如今的方案基本都建立在两个遗产接口上：Google Reader API（原版 2005 年代私有 API 的社区复刻）和 Fever API。FreshRSS、Miniflux、Tiny Tiny RSS 这些服务端都实现了它们，客户端只需实现其一即可接入整个自托管世界。更现代的实时推送则有 WebSub（前身 PubSubHubbub），目录里的 Downread 就靠它做到订阅源近乎实时更新。

**OPML：数据主权的关键。** OPML 是订阅列表的通用交换格式，几乎目录里所有工具都强调「OPML 导入/导出」。它的意义在于：你的订阅清单不属于任何一家服务商，随时可以整体搬家。这是 RSS 生态与「平台锁定」最本质的区别。

**Feed 生成的三条技术路线。** 其一，逆向平台接口：RSSHub 为数百个平台维护路由，平台有接口就调接口；其二，解析 HTML：RSS-Bridge 和 snugrss 这类工具直接按 CSS 选择器抽取页面内容，适合连接口都不开放的站点；其三，借道邮件：Kill the Newsletter! 跑一个收邮件的服务器，把收到的每封邮件转成 Atom 条目——用邮件协议当输入，输出开放 feed。

**内容清洗与运维。** Feed 生态还有不少「看不见的脏活」：FeedSweep 是个 JavaScript 库，专门修 feed 条目里的懒加载图片、相对路径、跟踪像素和失效嵌入；Pintxøs 是个 Docker 服务，用 Claude 把标题党改写成中性标题并附上百词事实摘要，再重新发布一份「干净」的 feed。运维侧，FeedCanary 会每十分钟左右检查你的 feed——注意它检查的是 XML/JSON 能否真正解析，而不是 URL 返回 200 就算数，这才符合 feed 健康监测的真实需求。

## 四、实践启示

看完地图，怎么搭一套自己的信息流？给三步可操作的路径。

**第一步：按场景选阅读器。** 不想折腾，选托管服务：Feedly 免费档支持 100 个源，Inoreader 免费档 150 个源且带规则和关键词告警，愿意付费的话 Feedbin（5 美元/月）胜在干净省心。有服务器，自托管：追求轻量选 Miniflux，追求功能全（过滤器、统计、webhook、扩展）选 FreshRSS。重视隐私纯本地使用：Android 有 Feeder（无账号、无同步后端、完全离线）、iOS 有 Kite RSS（离线、严格按时间排序、无跟踪），终端党直接 Newsboat——Newsbeuter 的活跃维护分支。

**第二步：把散落的内容源变成 feed。** 浏览器装上 RSSHub Radar 扩展（iOS 端有 RSSBud、Android 端有 RSSAid），访问任何网站自动发现可用 feed 和 RSSHub 路由；newsletter 用 Kill the Newsletter! 转 feed；关心的页面但不更新频繁的，交给 changedetection.io 监控，它支持 85+ 种告警渠道；最后用 OPML 把所有订阅导入阅读器——这份清单是你的资产，随时可迁移。

**第三步：控制订阅规模，设计处理流程。** 评论区一位 Feedly 用户分享的工作流颇具参考价值：他每天跟进约 400 篇文章，快速扫标题并随手标已读，感兴趣的先在阅读器里浏览内容，长文存进稍后读，仍然感兴趣的才点回原站。另一个极端案例是位订阅了约 2000 个源的用户，用「一次只看一条、像刷 Tinder 一样滑动」的方式处理。共同点是：订阅可以多，但必须有一套不产生心理负债的 skim 流程。

## 五、社区讨论与争议

108 条评论里有几场值得细看的争论。

**全文输出还是摘要输出？** 一位用户言辞激烈地「敦促」博客作者停止在 feed 里输出全文：「RSS feed 是用来通知更新的，阅读应该发生在网站本身，太多网站在污染我的 feed」。但立刻有人反驳：这是 RSS 用户中的少数派观点——社区里更常见的抱怨恰恰是「被迫点回浏览器」，大家更愿意待在熟悉的阅读环境里读完。这场争论没有标准答案，本质是作者的内容体验主张与读者的阅读习惯之争。

**阅读器会「弄脏」精心设计的排版。** 一位摄影兼技术博主（daniel.lawrence.lu）抱怨他的博客在 RSS 阅读器里严重降级：他的文章提供从缩略图到 1 亿像素原图的多档画质选择并附带 EXIF 信息，而阅读器只呈现降采样版本；他用 KaTeX 服务端排版数学公式，对基线与 x 高度对齐有美学执念，这在阅读器里无从保证。回复同样精彩：有人直言「Web 不是印刷品」，99% 的 RSS 阅读器根本不支持 CSS，读者要的恰恰是跨站点一致的呈现方式；也有人给出工程方案——用 `<details>` 折叠高清图链接（博主反馈在不少阅读器里确实有效）、把行内公式转成 Unicode 字符而非渲染引擎。这条讨论串几乎是「开放协议下内容呈现控制权」的微缩案例。

**AI 重排序：效率工具还是「倒退回 Facebook」？** 有人表示想要基于个人偏好的智能重排——不是每条都有时间看，希望有个高质量子集优先呈现；他叹息 FreshRSS 多年没有积累这样的数据。跟帖立刻热闹起来：NewsBlur 的「trainer」可以通过评分和自然语言描述训练过滤器；一位开发者在写用点击率和停留时长做信号重排的工具。而最高赞的回应是一句精准的讽刺：「再 加上语义邻近算法来发现新内容，然后把它命名为 Facebook。」这句话浓缩了 RSS 社区对算法爱恨交织的集体心理——大家逃离的不是算法本身，而是失去对自己信息流的控制权。

**真正的敌人：源头关停。** 多位评论者指出 RSS 当前最大的困境不在工具端而在供给端：不少平台早已不再提供 feed，有用户提到 Reddit 已于近期关闭了传统 feed 接口。有人已经在考虑用 LLM 爬虫给不提供 feed 的站点生成 feed——如果这条路走通，供给侧的缺口可能被 AI 反过来补上，也算这个生态宿命般的轮回。

## 六、总结与观点

回到标题的问题：RSS 还行吗？这份 152 个工具的目录和 308 分的热度给出了肯定答案，而且我们认为答案的深层原因值得说透——**RSS 是基础设施，不是产品**。它没有公司为它制定路线图，也正因如此没有公司能杀死它；算法推荐流每一次收紧控制，都在为它输送新用户。播客至今整个建立在 RSS 之上，Newsletter 正被工具批量「逃亡」成 feed，自托管阅读器十年来从未断代，这些都是开放协议的复利。

两点保留意见。其一，互操作层至今靠 Google Reader API 这类二十年前的遗产协议撑着，这既证明了开放接口的生命力，也暴露了社区在新标准上的投入不足（JSON Feed 算近年少数尝试，而评论区对其价值的评价也只是「渲染上并无优势」）。其二，AI 功能的涌入是双刃剑：它解决信息过载的潜力真实存在，但「冷静派」的抵抗同样真实——RSS 生态最终能否守住「用户拥有信息流」这条底线，值得持续观察。

对想入坑的读者，这份目录本身就是最好的起点：先挑一个阅读器，装个 RSSHub Radar，导入一份社区维护的 OPML 精选列表（目录第 12 类收录了好几个），今晚就能拥有一条完全属于自己、按时间排序、没有算法插手的信息流。

- 原文目录：[The RSS Universe](https://toolbox.rss.here.now/)
- HN 讨论：[RSS Still Works — Hacker News](https://news.ycombinator.com/item?id=50778105)
