---
title: "OpenCode 弃用 Electron：换成 Rust + Rune 后，启动快 100 倍、内存降到 40 MB"
date: "2026-12-18T02:05:00+08:00"
description: "OpenCode v2.6.0 把桌面端与内嵌 Web UI 从 Electron/SolidJS 迁到 Rust + Rune，官方称启动最高快 100 倍、任务管理器里 CPU 40 MB / GPU 90 MB、安装包小 40%，同时把 GUI 插件换成 Psychoscript。本文梳理这次迁移的证据、技术细节，以及 Hacker News 上关于 Rust 重写、分发成本和100x 数字的争议。"
author: "Cheman"
slug: hn-opencode-ditches-electron-for-native-rust-up-to-10
source_article: https://opencode.ai/changelog/v2.6.0
source_name: "Hacker News"
draft: false
tags: ["OpenCode", "Rust", "Electron", "桌面应用", "Hacker News"]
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

本文基于 <https://opencode.ai/changelog/v2.6.0> 的解读与延伸，观点归纳自原文及社区讨论（Hacker News 讨论帖 <https://news.ycombinator.com/item?id=50936753>）。

## 一、事件背景

2026 年 12 月 17 日，OpenCode 发布了 v2.6.0 更新日志，标题毫不掩饰态度：**Goodbye Electron: Native Desktop and Web on Rune**。配套的那句摘要数据很扎眼——「启动最高快 100 倍（up to 100× faster），Windows 任务管理器里低至 40 MB CPU / 90 MB GPU，安装包最多缩小 40%」。官方同时强调：启动阶段零 Chromium、动效流畅、从 v2.5.1 自动迁移、浏览器里跑的是同一个应用。

这件事在 Hacker News 上迅速发酵。帖子由用户 `wondersky` 提交，抓取时拿到 435 分、234 条评论——在技术类帖子里属于讨论量相当大的级别，而且评论区的情绪明显分成两派：一派在庆祝「Electron 终于被扔掉」，另一派在追问 100 倍这个数字到底怎么来的。

要理解这次更新的分量，得先看 OpenCode 是什么。它是一个 AI 编程 agent（社区常用 "coding harness" 指代这类工具），日常有三种形态：终端里的 TUI、桌面应用 Desktop、以及通过 `opencode serve` 暴露的内嵌 Web UI。此前桌面端与内嵌 Web 都建立在 Electron + SolidJS 之上——这也是过去十年大量桌面应用的标准答案：用 Web 技术写界面，打包一个 Chromium 进去。问题是，这类 agent 工具的用户几乎全天挂着它，常驻内存、冷启动延迟、安装包体积这些「Electron 税」每天都被真实感知。

还有一个不太好笑但很现实的背景：2026 年 AI 数据中心疯狂吃内存，DRAM 价格一路上涨，于是「省内存」这个十年前的老话题重新变成了产品卖点。评论区里 `slashtom` 的说法很有代表性——内存曾经便宜到让「塞一个浏览器引擎进桌面应用」显得划算，但这批 harness 本来就没有必要用 Electron 写。

## 二、核心观点拆解

这份 changelog 很长，但和「Electron → Rust」这条主线相关的，可以拆成五个相互支撑的判断。

**判断一：Chromium 不该出现在启动关键路径上。** 官方表述是「zero Chromium at launch」。注意措辞：不是「没有浏览器」，而是启动时不加载 Chromium。浏览器能力被降级成一个按需下载的可选组件，这也解释了为什么安装包能小 40%。

**判断二：桌面端和 Web 端应该是同一套实现。** 更新里写着「the embedded Web UI now runs on Rune instead of Electron and SolidJS」，桌面端同样是 Rust on Rune。换句话说，OpenCode 不再维护「一套 TS 逻辑 + 两个宿主」的结构，而是让桌面壳和内嵌 Web 共享同一个 Rune 层。

**判断三：GUI 插件体系要跟着换血。** 官方把 GUI 插件运行时的路线定名为 Psychoscript，主打「零构建的纯 JavaScript（`.js`）插件 + `plugin.toml` 清单」，并且与内置的 browser、terminal、review 插件跑在同一套 contract 上。旧插件通过 `@opencode/plugin/gui*` 引用，新路径是 `@opencode/plugin/gui-experimental/*`。

**判断四：迁移必须是自动的，否则用户会跑。** changelog 明确写了「automatic v2.5.1 migration」。对一个每天开着的工具来说，让用户手动重装、重新登录、重新配插件，等于劝退。这一点比性能数字更能决定更新是否真的被采纳。

**判断五：分发改成增量，而不是每次重下整个应用。** 桌面端更新改为校验过的二进制 delta，Linux 的 AppImage 和 `.tar.zst` 解包安装可以原地升级，Nix 也补上了原生桌面包（`packages.<system>.desktop`）。

把这五条放在一起看，它就不只是一次性能优化了。OpenCode 在做的是把「agent harness 的 UI 层」当成需要长期维护的原生产品，而不是一层随手套上的 webview。同一份 changelog 里还有另一半内容——上下文自动压缩、子代理嵌套层级默认从 1 提到 2、Claude 与 GPT 的上下文上限调整——那部分处理的是「上下文经济性」。一个管 UI 的常驻成本，一个管 token 的边际成本，两条线其实指向同一件事：让这个工具能长时间挂着跑。

## 三、技术细节

### 启动时间：100 倍这个数字的来历

官方没有在 changelog 里列出完整基准。评论区用户 `seizethecheese` 去翻了源码仓库的 PR，找到了一组 Windows 热启动数据（他给出的出处是 Electron 版 PR `anomalyco/opencode#50327` 与 Rust 版 PR `anomalyco/opencode-rune#905`）：

| 指标（Windows 热启动） | Electron | Rune | 提升 |
| --- | --- | --- | --- |
| 首帧绘制（first paint/frame） | 556 ms | 38.1 ms | 14.6× |
| 可编辑/可输入（editable/input ready） | 597 ms | 40.0 ms | 14.9× |

他的结论是：某些指标上 100× 是可能成立的，但他在仓库里找不到完整证据。这个态度值得照抄——**14.9× 和 100× 之间的差距，不是靠一句「up to」就能填平的**。合理的解释是 100× 来自更细粒度的冷路径（例如某个纯 JS 侧的初始化步骤、或极冷启动下的首次可交互），但官方没有公布统计口径。作为读者，把 100× 当成营销上限、把 15× 当成可复现的下限，是更稳妥的读法。

### 内存：40 MB 指的是哪个数

「as low as 40 MB CPU / 90 MB GPU in Windows Task Manager」这句话很容易被误读成「整个应用只占 40 MB 内存」。实际上它说的是任务管理器里两个进程条目的数字：CPU 相关进程 40 MB、GPU 相关进程 90 MB。这是把合成器/渲染进程拆开计费的典型形态。真实的整机常驻开销还要加上 Rune 运行时本身、会话状态、以及可选的浏览器引擎——后者在启用时会后台下载一个约 134～186 MB 的引擎。所以「40 MB」是产品宣传里最漂亮的那个切片，不是全景。

即便如此，从「几百 MB 的 Chromium 进程树」降到「两位数 MB 的原生壳」，量级差异是真实的，这也是评论区一片叫好的原因。

### Web UI 的代价：JSPI 与重新配对

把所有东西搬到 Rust 不是免费的。changelog 的 Breaking changes 里写得很清楚：内嵌的 `opencode serve` Web UI 现在要求浏览器支持 **WebAssembly JSPI**（JavaScript Promise Integration），最低版本是 Chrome/Edge 137+、Firefox 153+、Safari 27+、iOS/iPadOS 27+，WebGPU 则是可选项。

为什么需要 JSPI？WASM 本身是同步执行的沙箱，要在里面调用宿主的异步 API（文件、网络、剪贴板），传统做法是把逻辑拆成状态机回调。JSPI 允许在栈上挂起和恢复，让 Rust 编译到 WASM 之后仍能写出「看起来是同步」的调用。这是把 Web 端也迁到 Rune 的直接技术代价：牺牲了一大批老浏览器的兼容性，换来一套共享实现。这一因果是我的推断，但 JSPI 与「Rune 编译到 WASM」出现在同一条 breaking change 里，指向性很强。

登录态的处理也变了：`opencode_session` cookie 不再签发也不再接受；`GET /auth/connect/:code` 只把浏览器重定向到 `/#pair=<code>`，API 客户端要用 `Accept: application/json` 换取 token，再通过 `Authorization: Basic` 传递（并开始强制校验 `config.username`）。这意味着升级后所有浏览器会话都要重新配对。

### 插件运行时：Psychoscript 想解决什么

旧结构里，GUI 插件跑在 Electron/SolidJS 运行时中，插件作者要跟着打包工具链、React/Solid 版本、以及 Electron 的模块解析规则走。新结构把 contract 收窄成「`plugin.toml` + 一个 `.js` 文件」，安装用 `opencode plugin add`，加 `--plugin-hot` 可以热重载，权限需要显式批准。SDK 里对应的类型也换成了 `Host.Entrypoints.gui` 的联合类型：`{ format: "psychoscript", manifest } | { format: "legacy-cjs", file }`。

这个设计的好处是插件作者不必再碰构建链，改一个文件就能热更新；代价是 legacy GUI 包会打 warning，虽然 server 与 tui 两个入口还能继续加载。另外 `GET /api/plugin/gui` 不再返回代码，只返回本地路径——插件只能从本地 sidecar 加载，这是一次收紧，明显是冲着安全边界去的。

### 那些「顺手」换掉的原生件

几处细节能看出这次不是换壳而是换了整条底层：

- 终端模拟器从 web 实现换成原生 **Ghostty-VT**，支持自定义 leader key、Side/Bottom 布局、Option as Meta，以及 Windows 下的 shell command marks。
- Office（Word/Excel/PPT）预览改为懒下载的原生 GPU 渲染；为防止滥用，新增了「零脚本 HTML 预览」。
- 内嵌 Web UI 里的 Office 与内联 PDF 预览暂时只在桌面端可用。
- 内嵌浏览器改为隔离沙箱，支持 H.264 / AAC / HEVC，首次启动会导入 Electron 版本的 cookie，可听标签页显示喇叭徽标并支持一键静音，agent 打开的页面默认静音。
- 最低平台要求提高：macOS 13.0+、Windows 10 1803+、Linux glibc 2.31+；Linux x64 需要 SSE4.2 + POPCNT，Intel Mac 需要 AVX。装了 `--skip-web-ui` 的 Nix CLI 包是唯一例外，原因是 Rust 的 WASM bundle 还需要单独的 derivation。

## 四、实践启示

**先量化，再重写。** 这次事件里最值得学的不是 Rust，而是它拿出来的指标：首帧、可输入时间、任务管理器里的双进程内存、安装包体积。如果你的产品也在考虑去掉 Electron，先定义 5 个以内的体验基线（冷启动、首帧、可交互、常驻内存、包体），再决定哪些层值得迁。没有基线的重写，最后只能用「感觉快了」汇报。

**拆掉 Electron 不等于自动低内存。** 评论区 `antoineMoPa` 的提醒很到位：他曾在 Rust 项目里踩到 `target/` 目录膨胀、编译缓慢的坑，最后把日常工具换回 TypeScript + Neutralino。他也质疑，省内存到底是因为换了 Rust，还是因为新写的软件本来就更瘦。这个质疑成立——语言不替你 profile。

**分发成本要提前算进预算。** `Lean-Andre` 提出的反方观点很实在：Electron 跨平台分发几乎「无脑」，而 Rust 要给每个目标平台出构建，让非技术用户本地编译是不现实的。OpenCode 这次的应对是 delta 更新 + AppImage 原地升级 + Nix 原生包，等于承认了分发是一等公民问题，而不是打包脚本的边角料。

**插件生态要留迁移窗口。** Psychoscript 是一次协议级变更。官方保留 legacy 入口并打 warning，是相对克制的做法；如果换成直接硬切，第三方插件的流失会比性能收益更快显现。给团队的可操作清单：

1. 在 CI 里同时构建 legacy 与新版插件，跑同一组 smoke test；
2. 插件 API 做版本号，manifest 里写清最低宿主版本；
3. 公告里给出「旧协议还能用多久」，而不是只写「请尽快迁移」。

**对「AI 让重写变便宜」保持冷静。** 这条讨论串里有个隐含前提：因为有 LLM，把 TS/Electron 重写成 Rust 的边际成本大幅下降。但同一家公司（Anomaly）还在做自己的语言和运行时，说明重写仍然是一项有长期维护负担的工程投入，而不是一个下午的 prompt。真正被 AI 降低的是「移植库」的成本，不是「设计和维护一套新运行时」的成本。

## 五、社区讨论与争议

**争议一：100× 的证据在哪里。** 这是讨论串里最高频的质疑。`seizethecheese` 翻出 14.6×/14.9× 的 PR 数据后，`Lethalman` 直接问「为什么需要快 100 倍」。从实用角度看，597 ms 降到 40 ms 已经跨过了「感知不到延迟」的阈值，再往上追求 100× 的边际收益很低；但从传播角度看，「100×」显然比「15×」更适合做标题。这类数字最好附上口径与条件，否则容易被当成夸大。

**争议二：Rust 的工程体验。** `iagooar` 列了两条硬伤——编译占磁盘、编译慢，为了加速还得加缓存，而缓存又进一步吃磁盘，最后他把部分项目迁到 Go。`crossroadsguy` 的措辞更狠：「Rust 已经变成新的 node/npm 依赖地狱」。反方同样有声音：`yoyohello13` 调侃说 Rust 普及的最大障碍其实是难学，`fessguid` 则断言在 AI 时代动态类型和托管语言「好写」的优势正在消失，Rust 和 Zig 会吃掉一切。这场争论没有结论，但它提醒我们：**语言选择是团队约束的函数，不是纯度问题。**

**争议三：这条路是不是赌错了。** `outlore` 提出了一个有趣的替代路径：Ladybird 等浏览器引擎正在用 Rust 重写，等它们成熟到可以像 Chromium 一样被嵌入，桌面应用根本不需要自己写 UI 运行时。这个判断把 Electron 的替代品从「自研原生壳」换成了「更轻的 Rust 引擎」。`xpct` 则从另一个角度不满：这类公告读起来像「web 开发者直到 AI 时代才第一次听说原生程序」，而且「一开始就该用 Rust」。

**争议四：分发与二进制兼容。** `Lean-Andre` 认为 Rust 的跨平台分发是「一场噩梦」；`zerostack` 顺势要求提供 musl 静态二进制，理由是 glibc 的向后兼容「靠不住」。OpenCode 把 glibc 门槛提到 2.31、并对 CPU 指令集（SSE4.2/POPCNT、AVX）设限，某种程度上正验证了这类担忧：发行版碎片化会把「原生」的优势吃回去一部分。

**争议五：产品节奏本身。** `polytely` 说自己在今年春天还在用 OpenCode 的 GUI，后来因为「桌面应用有 bug、而且他们一直在改东西」而转投别的工具。`listic` 追问 1.x 里的 LSP 为什么被砍、还会不会回来；`rramon` 想知道 EffectTS 是否换成了 EffectRS；`coffeeenjoyer` 关心遥测能否关闭；`Mashimo` 则问 CLI 与 Desktop 如何共存安装与卸载。这些碎片问题说明，一次底层重写能上头条，但留住用户靠的是这些细节的连续性。

**争议六：时机与动机。** `brianshaler` 的观察比较宏观：过去每一代框架（JVM、AIR、webkit、Electron）都带来过自己的 IDE、DSL 和部署运行时，而 LLM 能直接产出任意平台的原生代码，这些「为可达性牺牲性能」的中间层必要性正在下降。`ksec` 和 `slashtom` 则把原因归结到 DRAM 价格——AI 把内存吃贵了，才逼着大家重新在意内存。这两种解释并不冲突：一个给了能力，一个给了动机。

## 六、总结与观点

我认同的部分：对每天挂着的 agent 工具来说，UI 层的启动延迟和常驻内存是被反复感知的成本，把 Chromium 从启动关键路径上移走，方向没错。更关键的是配套动作——按需下载的浏览器引擎、经过校验的增量更新、AppImage 原地升级、自动迁移——这些才让「原生」从 demo 变成可分发产品。只换语言不换分发，用户根本感受不到。

我保留的部分有三点。其一，100× 缺少完整基准，可复现的公开数据是 14.6× 和 14.9×，建议把标题和正文的口径对齐。其二，「Rust 必然省内存」是误读，不 profile 就换语言，可能只是换了一种慢法。其三，迁移代价被低估了：JSPI 把浏览器门槛推到 Chrome 137+，插件协议整体换名，最低系统版本和 CPU 指令集都收紧，这些都会真实地淘汰一批用户和第三方插件。

适合谁：长期开着、对常驻内存和启动延迟敏感的开发者工具，以及愿意为「一套实现覆盖桌面与 Web」付出维护成本的团队。不适合谁：需要覆盖极老系统、或依赖廉价跨平台分发的产品——Electron 在这些场景依然是合理选择；把第三方插件生态当护城河的产品也要慎重，Psychoscript 这次迁移一定会有阵痛。

后续值得关注的几件事：Rune 是否会对外文档化或开源（changelog 只说「Rust on Rune」，并没有解释 Rune 本身是什么，从仓库路径 `packages/desktop/apps/web` 和社区提到的「Anomaly 在做自己的语言」来看，它更像自研运行时而非现成框架，此处不做过度推断）；Web 端 WASM 的浏览器支持面能否扩大；被砍掉的 LSP 是否回归；以及这套 Rune 方案会不会被复用到同公司的其他产品上。

原文：<https://opencode.ai/changelog/v2.6.0>
讨论：<https://news.ycombinator.com/item?id=50936753>
