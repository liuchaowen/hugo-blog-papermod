---
title: "CleanYourTV：一段提示词当安装包，把智能电视的广告和臃肿软件清干净"
date: "2026-12-05T10:00:00+08:00"
description: "Hacker News 上 416 分热议：CleanYourTV 不 root、不刷机，把一份巨型提示词粘贴进 Claude Code 或 Codex，让 AI 助手通过 ADB 帮你关闭智能电视的广告与臃肿软件，并换上 Apple TV 风格的干净桌面。本文拆解它的技术机制、安全设计，以及社区关于『提示词 vs 脚本』的争论。"
author: "Cheman"
slug: hn-cleanyourtv-remove-ads-and-bloat-from-android-tv-a
source_article: "https://cleanyour.tv"
source_name: "Hacker News"
github_repo: Gathin23/cleanyourtv
draft: false
tags: ["CleanYourTV", "Android TV", "LLM Agent", "ADB", "GitHub Trending"]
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

> 本文基于 <https://cleanyour.tv> 及其 Hacker News 讨论区（[item?id=50762368](https://news.ycombinator.com/item?id=50762368)）的解读与延伸，观点归纳自原文及社区讨论。

今天在 Hacker News 上看到一个热度很高的讨论：**CleanYourTV**（GitHub 仓库 `Gathin23/cleanyourtv`），拿下 416 分、154 条评论。这个项目上线仅六周就冲到 63,000+ GitHub Star、8,300+ Fork、440+ 贡献者，号称覆盖 147 个品牌的 537 款电视实测，还拿过当周 Trendshift 榜首。它做的事情说来简单：**把 Android TV / Google TV 上的广告和臃肿软件关掉，换上一个 Apple TV 风格的干净桌面**——但它的"安装包"不是脚本，而是一段要粘贴给 AI 编程助手的超长提示词。

## 一、事件背景

作者的起点很有画面感：项目页第一屏写着"我父母家的电视，在我动手那天下午"（My parents' TV, the afternoon it started）——父母的电视被厂商塞满了广告和推荐位，于是有了这个项目。

CleanYourTV 的定位有三条硬边界，这也是它能在社区快速积累信任的原因：

- **不 root**：全程走 ADB（Android Debug Bridge，安卓调试桥），只在用户权限层操作；
- **不卸载任何东西**：所有系统组件只是被"停用"（disable），随时可以恢复；
- **一条命令撤销**：提供了完整的还原路径，而不是"改完就跑"。

它的适用范围也划得很清楚：只支持 Android TV / Google TV（小米、TCL、海信、索尼、一加、Realme、NVIDIA Shield 等），**不支持三星 Tizen、LG webOS 和 Fire TV**。对非安卓电视，项目另外提供了一个"用遥控器关掉追踪开关"的网页指南，不越系统半步。

真正让它登上 HN 头条的，是它的分发形态：三步上手——电视上打开无线调试；电脑上把仓库里的 PROMPT.md 粘贴给 Claude Code（或任意有 shell 权限的编程助手）；跟着 AI 的节奏在电视上点确认。**安装器本身，就是一段提示词。**

## 二、核心观点拆解

把项目页的内容归纳下来，有几个核心主张：

**1. 设备差异化太碎，静态脚本覆盖不了。** 作者没有把工具做成 `bash clean.sh`，原因在 PROMPT.md 里处处可见：不同品牌固件的 ADB 端口不同（有的投影仪走 5877 端口）、macOS 的本地网络隐私机制会拦 adb、部分国产电视拒绝安装任何声明 HOME intent 的第三方包、Fire OS 5 直接对 `pm disable-user` 抛 SecurityException……这些分支拼起来是一张无法枚举的组合爆炸网，交给一个能读输出、能随机应变的 Agent 反而是务实的解法。

**2. 停用而非卸载，是可逆性的关键。** 项目反复强调用 `pm disable-user --user 0` 停用包，从不 `pm uninstall`。停用只是让组件对用户不可见，系统分区原封未动；配合操作前导出的完整包列表、属性快照和自动生成的还原脚本，"一条命令撤销"才有底气。

**3. 提示词本身就是一份安全操作规程。** PROMPT.md 不是一句"帮我去广告"，而是一份几百行的运维手册：什么时候必须先备份、哪些包碰都不能碰、动手前要问用户哪些问题、每一步怎么验证。它把人类老手的经验编码成了自然语言的护栏。

**4. 电视不是唯一的对象。** 项目同时给出非安卓电视的"遥控器去追踪"指南和 Tailscale 远程操作文档（docs/REMOTE.md），覆盖"给远方父母修电视"这个真实高频场景——这也是它出圈的传播点。

## 三、技术细节

这是整份 PROMPT.md 最值得细读的部分，整个流程分成五个阶段。

**连接层。** 目标是通过 ADB 的 5555 端口连上电视。坑位密集：macOS 的 Local Network 隐私机制会让 adb 报 "No route to host"（解法是改用 Python 的 `adb-shell` 包）；Google TV 机型往往只开"无线调试"，要走 mDNS 发现（`_adb-tls-connect._tcp`）加 `adb pair` 配对码流程；沙箱环境连不上局域网时，可以在用户终端跑 `tools/relay.py` 做中继。每种故障都给了明确的绕行方案，而不是让 AI 自己瞎试。

**备份层。** 动手前先导出完整包列表、已停用包列表、`getprop` 输出和全部设置，并生成还原脚本。这一步是强制项。

**去臃肿层。** 先把包分类：厂商遥测/分析、厂商内容和广告服务（如小米 PatchWall 和推荐位）、可疑后台服务、预装应用、流媒体应用。前几类直接停用；流媒体、语音助手、Chromecast、系统更新服务这些"用户可能在用"的，必须先列清单问用户。红线清单写得很细：

- `com.android.*`、`com.google.android.*` 核心组件（权限控制器、SystemUI、Play 商店与服务等）碰不得，否则电视可能再也起不来；
- 电视中间件也不能动——海尔某机型停掉 `com.cltv.mal` 后陷入重启循环（issue #1578），一台初代小米电视盒子被某个去臃肿清单干掉前六个包后彻底变砖（issue #884）；
- 有个阴间陷阱：**不要为了"看看它是干嘛的"去启动任何名字带 factory/fac 的包**——海尔/CVTE 主板上打开工厂菜单会翻转一个工厂模式标志位，直接废掉输入键和 CEC，重启后还会禁用 Play 服务，shell 都救不回来。正确姿势是用 `dumpsys package <包名>` 只读地检查。

批次控制也有讲究：小批量停用、每批之间截图确认（一批出问题时才定位得到元凶）；最后一批之后等约 15 秒再重启——Android 的包状态写入磁盘有约十秒延迟（`WRITE_SETTINGS_DELAY`），改完立刻重启等于白改；部分固件（TCL Android 9）每次开机还会按自己的清单重新启用某些包，这类"拉锯战"包要记录而不是反复对抗。

**桌面层。** 先验资历：能否侧载 APK（部分国行机器一律返回 `INSTALL_FAILED_VERIFICATION_FAILURE`）、SDK 版本是否够（参考 launcher 的 minSdk 26，即 Android 8.0）。然后自己构建一个原生 Android TV 桌面（Java + AndroidX RecyclerView，debug 签名即可），用 `cmd package set-home-activity` 设为默认，再停用原桌面。Google TV 有个著名陷阱：开机设置向导 `com.google.android.tungsten.setupwraith` 也声明了 HOME intent，停用原桌面后它会接管；而它在首次开机时保存的 Wi-Fi 配置属于它自己——**停用它的一瞬间电视会忘掉 Wi-Fi，连 ADB 一起失联**，所以动手前要先让用户在设置里重新连一次 Wi-Fi。原桌面还接管着遥控器的 Netflix/YouTube 快捷键和输入键，停用后要用项目提供的按键映射服务逐个补回。Android 11+ 还要求桌面声明 `<queries>` 查询 `LEANBACK_LAUNCHER`，否则包可见性过滤会让应用网格一片空白。

新桌面的设计规格也写在提示词里：纯黑背景、底部 dock 栏、一块"玻璃"高光在磁贴间滑动、右上角毛玻璃胶囊按钮、大字时钟和问候语、D-pad 导航严格确定性（上下一格是一格，焦点不漏到不该去的地方）——并且明确约束"电视只有约 1GB 内存，不要模糊效果、不要视频背景、不要网络轮询"。

**验证层。** 每次改动后，用 `tools/tv.py --screenshot shots/01-after.png DPAD_RIGHT` 这类命令向电视注入按键、抓取屏幕截图拉回本地查看。AI 不是盲改，而是"改一步、看一眼"的闭环。

**收尾。** 全部完成后必须关闭网络 ADB：关掉调试开关、撤销授权，重启后用 `tools/adb-closed.py` 实测 5555 端口拒绝连接才算数——提示词特意强调"只有工具说端口关了才算关，开关的样子和连接断开都不算"。这个谨慎有据可依：5555 是明文端口，固件若带 `ro.adb.secure=0`，局域网内任何设备都能拿到 shell。

## 四、实践启示

**提示词正在成为一种新的分发格式。** 我们习惯了 `curl | bash`，而现在出现了 `paste | agent`。当目标环境高度异构（成百种电视型号 × 成千种固件版本）时，静态脚本要么覆盖不全、要么分支地狱，而一个能读命令输出、能截图观察结果、能向用户提问的 Agent，天然适合这种"探索式运维"。这个项目是目前把这套范式做得最认真、最完整的公开样本之一。

**护栏要写进流程，而不是写在免责声明里。** PROMPT.md 的安全设计值得所有写 Agent 工作流的人抄作业：先备份、停用优于卸载、危险包黑名单、小批量+每步验证、结束强制收尾并实测验证。这些规则用自然语言写进提示词，约束的正是那个"不确定的执行者"。

**局域网里的设备比想象中好操作。** 评论区有人用同样的思路让 Claude 盯着一台蓝牙食物温度计，定时用音响播报"该调几度"。只要设备在局域网内暴露了调试接口（ADB、mDNS、各种私有协议），LLM Agent 都能成为那个"会看说明书的高手"。反过来这也是安全提醒：**给家里所有智能设备默认拒绝出站联网、只在局域网内可控，是更稳的姿态。**

**风险同样具体。** 操作完成后彻底关闭 ADB 不是仪式感，是安全底线；给父母远程修电视若走 Tailscale，也要清楚这条路等于把电视 shell 交给了远端。

## 五、社区讨论与争议

评论区最大的争论点是那个形状本身：**"为什么是一段提示词，而不是一个 shell 脚本？"** 高赞评论直言这是自己见过最奇怪的"安装器"，并追问"确定性的 shell 脚本怎么了"。

反对"提示词化"的理由集中在三点：一是成本与规模——百万人各自驱动一轮 LLM 会话，钱和算力都不划算；二是非确定性——脚本每次运行行为一致，LLM 两次执行可能路径不同，出问题难复现；三是把不适合的人放进了不适合的局——没有技术底子的人，出了故障根本无法排障。

辩护方的论点则更贴近实战。一位用户说他试过旧版 CleanYourTV，因为"要不停地粘贴 adb 命令、把输出贴回去"而放弃；新版提示词会自己读输出、自己截图验证、缺什么问什么，"正因为这个，LLM 提示词可以真正取代 bash 脚本"。另一位用户点破关键：安卓电视型号数百、固件变体数千，仓库作者不可能逐一测试，"让 Agent 拿着提示词现场适应"反而是最稳的覆盖方式。还有人给出了更实用的视角："普通人读不懂代码，但读得懂提示词"——自然语言的可读性本身就是一种信任机制，还能在同一会话里继续追问和调整。

第二个争议是**平台政策风险**。有用户提醒：让 Codex 或 Claude 干这类活可能被封号，此前 OpenAI 和 Anthropic 曾阻止过辅助逆向工程的行为；一位用户自述在 root 安卓手机的过程中 Claude 直接终结了会话、拒绝继续 ADB 操作，最后切到 DeepSeek 才干完。但也有不少人报告顺利：有人用 Claude Haiku 5.5 一周内清了三台设备（海信电视、ONN 机顶盒、2017 款 NVIDIA Shield），"顺利得出乎意料"；有人用 Codex 在一台 Android 9 的老 TCL 上完成，账号无事。真实结论大概是：各家的安全策略在"改自己家的电视"这个场景上尺度不一，且随时可能变化——这也构成这个范式的系统性风险：**你的"安装器"依赖的第三方服务，随时可以拒绝为你服务。**

第三类讨论偏安全审慎。有人让 Claude 扫描一个同类 Android TV 项目的代码查恶意逻辑，Claude 扫到约 20% 时"明显不喜欢看到的东西"，拒绝继续且不给理由——评论区对此的解读分歧很大，但至少说明一点：信任 ANY 一个"一键去广告"仓库之前，让 AI 帮你审一遍代码成本很低。这条对 CleanYourTV 同样适用。

## 六、总结与观点

CleanYourTV 是过去一年"Agent 化"浪潮里一个几乎完美的标本：任务真实（智能电视广告泛滥）、环境异构（脚本覆盖不了）、收益明确（可逆、不 root）、且把全部工程智慧压缩进了一份可审计的自然语言文档。它的走红不只是因为"能去广告"，而是因为它演示了一种新的软件分发形态——**安装器即提示词，执行者即 Agent**。

我们认同的部分：在高方差环境里，读输出的 Agent 比静态脚本更务实；把安全护栏写进提示词的做法，比散落的 README 警告有效得多。保留态度的部分：非确定性和平台政策依赖是真实风险，"人人可用"的说法要打折——前提是你得有一个 AI 编程助手的订阅，并且出了问题有人兜底；评论区关于"以后会不会是'确定核心脚本 + Agent 兜底'的混合形态"的讨论，可能是更稳的演进方向。

如果你家里正好有一台广告不断的 Android TV / Google TV，这个项目值得读一读它的 PROMPT.md——哪怕你最后选择自己敲命令而不是让 AI 敲，那也是一份罕见详尽的电视去臃肿运维手册。项目地址：<https://github.com/Gathin23/cleanyourtv>，官网与设备兼容性查询：<https://cleanyour.tv>。
