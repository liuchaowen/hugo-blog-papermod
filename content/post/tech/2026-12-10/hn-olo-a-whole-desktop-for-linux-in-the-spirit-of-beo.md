---
title: "Olo Desktop：用 Rust 重造一个 BeOS 灵魂的 Linux 桌面，还顺手把 AI Agent 请进了窗口系统"
date: "2026-12-10T14:05:00+08:00"
description: "Olo 是一个用 Rust 从零实现的 Wayland 桌面：自研窗口服务器加 24 个原生应用，复刻 BeOS 的标签页窗口与 Deskbar，并把每个窗口变成 Agent 可读的控件树。本文拆解它的架构、性能数字，以及 HN 上关于 AI 写代码的激烈争论。"
author: "Cheman"
slug: hn-olo-a-whole-desktop-for-linux-in-the-spirit-of-beo
source_article: "https://olo-desktop.com/"
source_name: "Hacker News"
draft: false
tags: ["Olo", "Linux 桌面", "Wayland", "Rust", "BeOS", "AI Agent"]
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

本文基于 <https://olo-desktop.com/> 的解读与延伸，观点归纳自原文及 Hacker News 讨论区（330 points / 161 comments）。

最近在 Hacker News 上刷到一个挺特别的项目：**Olo Desktop**，作者 Ben Myles。它的自我介绍只有一句话——"一个 BeOS 灵魂的 Linux 桌面"。再往下看细节，事情就没那么简单了：从 Wayland 窗口服务器到 24 个原生应用，全部用 Rust 写在同一套 UI kit 上；而每一个窗口同时是一棵带名字和坐标的控件树，AI Agent 可以按名字去读、去点，不需要碰你的鼠标。

一个 90 年代审美的桌面，配上一套 2026 年的 Agent 基础设施——这个组合本身就值得我们认真看一眼。

## 一、事件背景

Olo 的定位很明确：它不是发行版，不是 GNOME 的替代品，而是一个**可以装在 Fedora 44/45 旁边、登录时二选一的桌面环境**。安装器会装依赖、下载并校验程序，全部落在用户 home 目录里；GNOME 原封不动，不满意删掉即可。MIT 协议，源码在 GitHub 的 `benmyles/olo`，目前是 beta，主要开发测试机是一台跑 Fedora 44/45 的 ThinkPad P1 Gen 9。项目在今年 10 月之前叫 Tabula。

它为什么能在 HN 上火起来，大概有三个原因叠加：

- **审美击中怀旧点**。左上角黄色标签页、每个窗口自己的菜单栏、Deskbar、空间式文件夹浏览，全是 BeOS / Haiku 那一代的东西。评论区一片"我 1997 年在叔叔的 Windows 95 上玩扫雷"式的回忆。
- **技术栈够硬**。不是 GTK 主题包，不是 KDE 脚本，而是一个自己写的 Wayland compositor 加一整套应用，渲染器还是从 Zed 的 GPUI fork 出来的。
- **AI 味够冲**。官网文案被评论区毫不客气地指认为 LLM 生成，作者本人也承认整个项目是"我提需求、agent 写代码"迭代出来的。这直接把讨论从"桌面好不好看"拽到了"AI 写的系统你敢不敢用"。

这三个话题叠在一起，161 条评论几乎必然吵起来。但抛开情绪，Olo 的工程选择本身有不少值得拆的地方。

## 二、核心观点拆解

原文没有长篇论述，它的"观点"是直接体现在产品形态里的。我把它归纳成五条。

**第一，桌面应该是一套 kit，而不是一堆应用。** Olo 反复强调"24 native apps, all on one kit"。蓝牙电话配置、SSH、Telegram 的 MTProto、CalDAV、PDF、OCR、视频解码、压缩包，全部 in-process 用 Rust 实现。好处不是省依赖，而是**控件、快捷键、主题、菜单行为天然一致**——你在 DeskCalc 里学到的交互，在 StyledEdit 里同样成立。这与今天"每个应用自带一套 Web 技术栈"的路线是正相反的。

**第二，BeOS 的窗口模型值得被重新拿起来。** 具体是三个东西：窗口标题在左上角的标签页上，激活时高亮成黄色；每个窗口内容上方保留自己的菜单栏，而不是把菜单吞到屏幕顶栏；文件管理器 Tracker 用"空间"方式打开文件夹，每个文件夹记住自己的视图。再加上 `⌃⌘/` 的 Fan Out 把同组标签全部并排摊开，避免窗口被埋。这些设计的目标是一致的：**让"窗口在哪、属于谁、能干什么"始终可见**。

**第三，性能的定义是"不做无用功"，不是跑分。** 官网专门有一节叫 Measured，列的指标全是"从多少降到多少"，而且都对应到具体的 commit。核心原则两条：不做后台轮询（no background polling），内容不变就不画帧（skip drawing frames when nothing has changed）。衡量基准是硬件预算——120Hz 下每帧 8.3ms——而不是"比某个 toolkit 快多少"。

**第四，Agent 应该是桌面的一等公民，而不是外挂。** 这是 Olo 最不像"复古玩具"的地方。每个窗口暴露一棵控件树，节点有角色、名字、屏幕坐标；Agent 在自己的虚拟屏幕上通过 `olo-screen` CLI 按名字操作，并且每次动作返回更新后的屏幕状态，避免基于过期的 UI 决策。它不抢你的指针，也不靠截图猜坐标。

**第五，分发要"零成本可反悔"。** 装在 GNOME 旁边、不接管系统、升级可以原地完成、卸载就是删目录。这个策略对 beta 软件非常重要——它把"试试看"的心理成本降到了接近零。

## 三、技术细节

### 架构：一个 compositor、一套 kit、二十四个应用

从公开信息能拼出的结构大致是这样：

```
┌─────────────────────────────────────────────┐
│  Apps: Tracker / Terminal / Viewer / ...    │  24 个原生应用
├─────────────────────────────────────────────┤
│  Shared UI kit（控件树 / 主题 / 快捷键）      │
├─────────────────────────────────────────────┤
│  Renderer（fork 自 Zed GPUI）                │
├─────────────────────────────────────────────┤
│  Wayland window server（基于 Smithay）       │
├─────────────────────────────────────────────┤
│  Linux / Fedora 44-45 / DNF5 / UDisks2 ...  │
└─────────────────────────────────────────────┘
```

第三方组件在 About 里写得很清楚：Smithay（Wayland compositor 库）、Noto 与 Sora 字体、Haiku 的鼠标指针、从 Zed GPUI fork 的渲染器。

值得注意的是"共享 kit"带来的连锁效应。因为控件是自己画的，Olo 才能做到五套外观（Classic / Platinum / BeOS R5 / AmigaOS Workbench 3 / Aqua）加 23 套配色，并且在 1×、1.25×、1.5×、1.75×、2× 五档缩放下像素精确、不做位图重采样。也正因为控件是自己的，它才能给每个控件一个稳定的名字——这是后文 Agent 能力的地基。

### 控件树：把 GUI 变成可编程接口

官网给的例子很直观。跑 `olo-screen tree agent window 1 "DeskCalc"`，会输出类似：

```
Window "DeskCalc" at 53,66 266x238
Button "7" at 69,134 42x34
Button "8" at 117,134 42x34
...
TextInput "Expression" value="1000/120" at 75,82 222x36 focused
```

然后：

```bash
olo-screen click agent --role Button --name "="
olo-screen tree agent --role TextInput
# TextInput "Expression" value="8.33333333333333" ...
```

这里有两个设计决定值得说。其一，**动作后立即回读状态**，所以 Agent 不需要 sleep 加截图轮询，也不会在 UI 已经变了之后继续点旧坐标。其二，这棵树不只覆盖 Olo 自己的控件，还通过 AT-SPI 覆盖 GTK、Qt 窗口以及网页里的文本和输入框——评论区有人专门夸了"olo-screen 讲 AT-SPI"这一点，这意味着它不是只对自己的生态有效。

隔离性同样关键。每个 Agent Screen 是一个独立的 Olo 桌面实例，有自己的 session bus 和独立的 Chrome profile；屏幕可以录制、可以按"只保留变化帧"的方式存历史、可以导出 MP4，按 `⌘K` 可以接管输入再交还。远程主机上可以跑软件渲染的屏幕，不需要 GPU、不需要 root，空闲时接近零 CPU，Agent 标签关闭就停。

### 性能：几个可核对的数字

官网把优化记录和 commit 绑定了，这在同类项目里算比较少见的诚实做法：

| 场景 | 优化前 | 优化后 | 备注 |
|---|---|---|---|
| 日历空闲重绘 | 4–10 帧/10s | 0 | 0.0% CPU、0 wakeups/s；翻月 0.71ms/帧（预算 8.3ms） |
| Agent Screen 空闲 CPU | 1.9% | 0.1% | wakeups 90/s → 8/s，点击到首帧 37–42ms |
| 未变化图表重绘 | 200 次/10s | 0 | CPU 8.60% → 0.90% |
| 全屏 5K 窗口显存 | 244 MiB | 44 MiB | 失焦 30s 后收缩，切回 1.4–3.1ms 恢复 |
| 命令面板空闲 CPU | 3.9% | ~0 | 监控 36,873 个文件夹，增删只更新受影响条目 |

`0 wakeups/s` 这个指标比"CPU 0%"更能说明问题：它意味着进程真的在睡，而不是靠空转把占用摊薄。对笔记本来说，这直接换算成续航。

### 其他值得一提的实现选择

**终端与 shell 分离。** shell 跑在独立守护进程 `olo-termd` 里，所以重载桌面、原地升级都不会杀掉正在跑的任务。终端按仓库和 Git worktree 分组标签，用 libgit2 在进程内创建 worktree，每个标签上直接显示 PR 的检查状态徽章。

**密码学选择比较新。** 本地密码库用 XChaCha20-Poly1305 加密，支持从 1Password 导入、可选同步且每次变更需人工确认；SSH agent 只在会话内存在；给 Agent 的密码是"一次一个条目"地投放到它的屏幕上，避免出现在 transcript 里。

**协议实现自己写。** 电话走原生蓝牙 MAP / PBAP / ANCS / HFP，不需要手机端 companion app；Telegram 用纯 Rust 实现 MTProto；日历用无损 iCalendar 存储，保证别的日历应用写入的字段能原样往返。这类"自己实现协议"的做法维护成本高，但换来的是不依赖外部守护进程、行为可控。

**Agent 编排层。** Agent Armada 可以在本地或远程 Linux 主机上跑常驻的多 Agent 树（Claude Code、Codex、Antigravity、Pi），走 CNSA 2.0 的 QUIC；每次 resume 前会校验活的 conversation ID 才发 prompt，`/fork` 出来的分支默认只读，需要点 Adopt Tree 才接管。Token Pool 则在多个订阅之间挑"最快过期"的额度用，同时遵守每模型限额。

## 四、实践启示

**对做桌面/客户端的开发者**，Olo 提供了一个反例式的提醒：把控件自己画，短期成本高，长期换来的是主题、缩放、可访问性、自动化四件事的统一。尤其"控件有稳定名字"这一条，在今天等于免费获得一套 UI 自动化接口——Web 世界靠 DOM，原生世界一直缺这个，AT-SPI 补了一部分但体验参差。

**对在推 Agent 工作流的团队**，它的两个设计可以直接抄：

1. **结构化读取优先于像素猜测**。给 Agent 一棵带语义的树，比给它截图加视觉模型便宜、稳定、可测试。
2. **动作后回读状态**。所有 CLI 动作返回新状态，天然形成"感知—动作—再感知"的闭环，不需要靠固定 sleep。

**对开源维护者**，"装旁边、可回退、MIT、原地升级"这套分发姿势值得借鉴。beta 阶段最怕的不是 bug，是用户不敢装。

**自己上手的话**，路径很短：

```bash
curl -LO https://github.com/benmyles/olo/releases/latest/download/olo-installer-x86_64
chmod +x olo-installer-x86_64 && ./olo-installer-x86_64
```

或者从源码构建（Fedora 44/45，含 Silverblue 这类 atomic 桌面）：

```bash
git clone https://github.com/benmyles/olo
cd olo && tools/setup.sh
```

前提要认清：目前只针对 Fedora 44/45、x86_64 验证过，aarch64 还在推进；作者明说在未测试硬件上要预期"功能键没映射、触摸板没调、显示模式缺失"这类粗糙边缘。想省事的话，可以先单独试 Agent Armada 的 Wayland AppImage，不装整个桌面。

## 五、社区讨论与争议

评论区大致分成三条战线。

**第一条：AI 文案。** 这是火力最集中的地方。多位评论者指出官网句子有明显的"Claude 腔"，举例是那句描述图表优化的文案，被吐槽"完全读不懂在说什么"。作者回应得算坦率——承认反馈有道理，随后推了文案修改。反方观点也很有代表性：一位用户说，文案是别人接触项目的第一个界面，如果连五句话都不愿意自己写，很难让人相信代码被认真打磨过；另一位补充，"这些工具让产出任何东西都变得极其廉价，那至少应该付出过去所需努力的一小部分来做抛光"。也有辩护者认为，只要信息准确，模型带点口音无所谓。这条争论其实是当下开源社区的普遍张力，Olo 只是撞在了枪口上。

**第二条：AI 写的系统能不能信。** 质疑很具体：一个单人项目，用 Agent 生成代码，却要求拿到屏幕读取和输入控制的权限，出了安全问题谁负责？"我迁到 Linux 就是为了躲开这套东西"是一条高赞评论的基调。反驳者则指出，这里没有重写 TCP 或内核，只是一个跑在 Fedora 上的桌面环境，源码公开、MIT、可以自己审。讨论没有结论，但它提了一个真问题：**Agent 集成带来的攻击面，和它带来的便利，应该在架构层面被显式隔离**——Olo 的"独立 session bus、独立 Chrome profile、密码逐条投放、屏幕历史可回放"其实正是在往这个方向走，只是官网没把它当作安全叙事来讲。

**第三条：长期维护与血统。** 有评论直言"vibecoded 项目最大的问题是长期支持"。有意思的对照来自一位 Haiku 开发者：Haiku 有明确的"不接受 LLM 生成代码"政策，只采纳 LLM 发现的 bug、修复一律手写，并坦言"我们不是为了抢先"。他还顺带纠正了关于"没有合成器就必然撕裂"的说法——撕裂可以通过绘制与垂直回扫同步来避免，只是 Haiku 尚未实现。这类技术性纠偏比情绪化对喷有价值得多。

**正向反馈也很实在**：截图被反复称赞、原生控件被称"pure class"、有人用 Agent 把 Olo 移植到 Arch 并提交了修复鼠标卡顿的 PR、有人请求打 Debian 包、有人问 aarch64 进度（作者答：买了 aarch64 构建机，Apple Silicon 上已在测）。作者对贡献的态度是"欢迎上游 PR，我有时间就 review"，同时鼓励别人 fork 成自己的梦想桌面。

顺带一提，评论区还冒出竞品：`aizome.computer`，另一个受 Haiku/BeOS 启发的 Linux 桌面，配套 `sekka.computer` 发行版。这说明"复古桌面 + 现代 compositor"正在变成一个小赛道，不是孤例。

## 六、总结与观点

Olo 最打动我的不是黄色标签页，而是它把**"界面即接口"**这件事贯彻到了架构层：控件是自己画的，所以能被命名；能被命名，所以 Agent 能按语义操作；Agent 操作在自己的屏幕上，所以不干扰人。这条链路是完整的，不是营销话术。性能上"不做无用功"的原则和那一串带 commit 的数字，也说明作者确实在按帧预算做事，而不是堆特效。

保留意见同样明确。第一，**平台覆盖太窄**：Fedora 44/45 + x86_64，beta，主力机只有一台 ThinkPad，普通用户上手大概率要踩硬件坑。第二，**单作者 + Agent 生成模式的可持续性存疑**，24 个应用加一个 compositor 的维护量不是一个人加几个 Agent 能长期扛住的，除非社区真的接盘。第三，**AI 集成越深，安全边界越需要正式文档**——现在的能力清单很漂亮，威胁模型却还没看到。

所以它适合谁？适合愿意折腾、用 Fedora、对 BeOS 有情怀、并且已经在用编码 Agent 的人——对这群人，Olo 可能是今年最值得试的桌面项目。不适合谁？想要稳定生产力环境、用 NVIDIA 或新硬件、或者对"AI 参与写的系统"有天然抵触的人，建议再等一两个版本。

后续值得盯的三件事：aarch64 是否落地、Arch/Debian 的移植能不能进上游、以及它会不会把 Agent Screen 的隔离模型写成一份正经的安全文档。如果这三件都成了，Olo 就不只是"一个好看的复古桌面"，而可能是"Agent 时代桌面该长什么样"的一个早期答案。

项目地址：<https://github.com/benmyles/olo> ｜ 官网：<https://olo-desktop.com/>
