---
title: "RSCode：用 Rust 把 VS Code 重写一遍，启动只要 0.83 秒"
date: "2026-12-14T14:00:00+08:00"
description: "RSCode 把 VS Code 1.150.0 的工作台、编辑器与服务用 Rust + GPUI 重写，扩展仍在官方 extension host 里跑。本文拆解它的移植方法、基准数据、构建流程，以及 HN 上关于可维护性与 AI 生成代码的争论。"
author: "Cheman"
slug: hn-rscode-a-vscode-clone-in-rust
source_article: "https://github.com/rokartur/rscode"
source_name: "Hacker News"
draft: false
tags: ["RSCode", "Rust", "VS Code", "GPUI", "编辑器", "GitHub Trending"]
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

今天在 GitHub Trending 上看到一个有意思的项目：**RSCode**（`rokartur/rscode`），它把 Visual Studio Code 1.150.0 重写成了一套原生 Rust 应用，界面层用的是 Zed 那套 GPUI，扩展却能原样跑在 VS Code 自己的 extension host 上。README 给出的基准里，打开一个两万多文件的工程只要 0.83 秒，峰值内存 199 MiB，而同样场景下 VS Code 是 1.10 秒与 1153 MiB。本文基于 [项目 README](https://github.com/rokartur/rscode) 与 [Hacker News 讨论](https://news.ycombinator.com/item?id=50872936) 做解读与延伸，观点归纳自原文及社区讨论。

## 一、事件背景

RSCode 在 Hacker News 上拿到 175 分、146 条评论，这个热度对"又一个重写项目"来说不算低。它戳中的痛点很具体：Electron 版的 VS Code 功能强大，但冷启动、内存占用和长时间运行后的卡顿一直是老问题，尤其在一台 8GB 内存的笔记本上，一个编辑器吃掉 1~2GB 是常态。

项目作者的定位很克制，README 第一句就是"Visual Studio Code, rebuilt in Rust"。当前抓取到的数据是约 5.6k star、331 个 fork、174,722 次提交，采用 Apache-2.0 许可证，代码托管在 `rokartur/rscode`，官网是 rscode.app，并声明与 Microsoft 无关联。

几个关键事实需要先厘清，否则很容易把它和"VS Code 的 fork"混为一谈：

- **它不是 fork**。仓库里只放移植层（port），上游 VS Code 是以 release tag 的普通 checkout 形式存在，构建过程只读、不修改。这个设计让"对照上游"成为可能，也让许可证边界相对清楚。
- **扩展不是重写的**。扩展运行在 VS Code 原有的 extension host 里，宿主换成了 Bun。也就是说，RSCode 重写了工作台、编辑器和服务，但没有重写扩展运行时和扩展 API。
- **它做了明确的减法**。AI 功能、微软的在线服务、遥测、远程开发与隧道，都被主动排除在外，上游的测试基础设施以及被原生应用替代的 Electron 进程、IPC、DOM 层也不在移植范围内。

热度之外，真正让讨论炸开的是 README 里那张"成本表"：这个移植由 AI agent 在 1,997 个会话里完成，时间从 2026-11-23 到 2026-12-11，共 145,096 次模型调用、187 亿 token，按 OpenRouter 列表价折算约 10,434 美元。一个"用 AI 重写 IDE"的样本，天然会引来技术、成本、伦理三条战线上的争论。

## 二、核心观点拆解

把 README 和讨论区放在一起看，这个项目其实在主张四件事。

**第一，兼容性可以靠"复用边界"而不是"重写一切"来解决。** 很多重写项目死在生态上：编辑器做得再快，插件跑不起来就没人用。RSCode 的选择是把扩展宿主整体保留，让扩展通过原有的 API 与新的 Rust 工作台通信。作者在 README 里的说法是"同样的外观、键盘、鼠标、设置和扩展 API，逐部分对照上游源码检查过"。这个取舍意味着它不需要重新实现几千个扩展所依赖的语义，代价是要把 Bun 和一部分 VS Code 代码一起拖进来——这也是后来争议的一个焦点。

**第二，性能提升主要来自"原生渲染 + 删掉不必要的工作"，而不是"Rust 一定更快"。** 基准数据里最夸张的一项不是窗口打开时间（0.83s 对 1.10s，差距有限），而是"就绪"时间和内存：CPU 稳定下来用了 1.9 秒，VS Code 是 12.6 秒；峰值 footprint 199 MiB 对 1153 MiB。评论区有人（`moron4hire`）指出，启动优势更多来自剔除了 156 个与微软在线服务相关的组件，而不是语言本身的功劳。这个质疑有道理，但它同时也说明了一件事：**很多"慢"并不是渲染慢，而是在等网络、等遥测、等用不到的服务**。

**第三，移植是可以被量化和审计的。** README 给了一张覆盖率表：633 个 work item 全部完成，442 个上游部件逐一对齐，0 个"能跑但有缺口"，156 个部件明确标注为"故意不做"。定义也写得很清楚：一个 part 是上游的一个文件夹（一个功能、一个服务或一个内置扩展），一个 work item 是某个里程碑里的一行工作。判断"1:1 对齐"的标准是上游测试或具名检查通过。这比"我们兼容 VS Code"这种口号可信得多。

**第四，成本可以公开。** 表格里连每种模型调用了多少次、缓存读了多少 token、按什么价格折算都列了出来。Claude Opus 5.5 承担了 135,350 次调用、约 10,055 美元；Claude Mythos 5.2 是 310 美元；GPT-6 Luna 只花了 2 美元。17.4 亿缓存读取 token 按缓存价是 3,452 美元，按全价输入要 70,000 美元——这条注释其实是在告诉后来者：**做这种项目，prompt caching 不是优化项，是可行性前提**。

## 三、技术细节

### 架构：三层拼起来的一个 IDE

从 README 的描述可以还原出这样的结构：

```text
┌─────────────────────────────────────────────┐
│  native/  (Rust + GPUI)                     │
│  workbench / editor / services / window     │
│  terminal (libghostty-vt, Zig)              │
└───────────────┬─────────────────────────────┘
                │  extension API 调用
┌───────────────▼─────────────────────────────┐
│  VS Code extension host (Bun)               │
│  扩展代码原样运行，不改写                    │
└───────────────┬─────────────────────────────┘
                │  扩展来源
        Open VSX / 其它 gallery
┌─────────────────────────────────────────────┐
│  upstream/  VS Code 1.150.0 只读 checkout    │
│  构建时读取，永不修改                        │
└─────────────────────────────────────────────┘
```

工作台（标题栏、活动栏、侧边栏、面板、状态栏）、编辑器（查找、折叠、补全、悬停、多光标）、平台服务（文件、配置、快捷键、窗口、更新）都是 Rust 实现。终端没有自己造轮子，而是用 Zig 0.17 编译 `libghostty-vt`。UI 层用 GPUI，这是 Zed 的 GPU 加速 UI 框架，所以"看起来像 VS Code、跑起来像 Zed"并不矛盾。

Webview 是最容易被问到的部分：没有 Chromium 怎么渲染扩展的 webview？Linux 的依赖列表里明确要求 `libwebkit2gtk-4.1-0`，说明它走的是系统 WebKitGTK，而不是打包一个浏览器内核。README 也标注了这是预览功能，只在 X11 会话下支持 webview，且没有自更新。

### 基准测试：数字要连着方法一起看

README 给的场景是"打开 VS Code 1.148.0 的源码目录，21,627 个文件，热缓存，5 次取中位数"，机器是 Mac Studio（M1 Max、32GB、macOS 27），三者都用 release 构建、默认设置，RSCode 与 VS Code 装同样的内置扩展，VS Code 与 Zed 关闭 AI 功能，测试时机器还有其它负载（1 分钟 load 在 9 到 24 之间）。

| 指标 | RSCode | VS Code 1.150.0 | Zed 1.32.0 |
|------|--------|-----------------|------------|
| 打开含该文件夹的窗口 | 0.83 s | 1.10 s | 1.07 s |
| 就绪（CPU 稳定） | 1.9 s | 12.6 s | 2.7 s |
| 峰值内存（footprint，全进程） | 199 MiB | 1153 MiB | 326 MiB |
| 峰值内存（RSS，全进程） | 339 MiB | 1956 MiB | 564 MiB |
| 90 秒时内存（footprint） | 176 MiB | 747 MiB | 185 MiB |
| 就绪前 CPU 时间 | 1.3 s | 10.0 s | 3.2 s |
| 启动后 60~90 秒空闲 CPU | 0.0 % | 0.3 % | 0.4 % |
| 退出耗时 | 0.14 s | 0.98 s | 0.35 s |

这张表里最值得注意的其实是"内存"和"空闲 CPU"。前者决定了你能不能在开着一堆容器和浏览器的机器上再用它；后者决定了笔记本的续航和风扇。0.0% 的空闲 CPU 不是营销话术，它意味着没有后台轮询、没有遥测心跳、没有扩展市场的心跳请求——这与"主动删掉微软服务"的设计是一致的。

当然，基准也有它的边界：单机、单场景、有背景负载、VS Code 关闭了 AI 功能而 RSCode 本来就没有 AI 功能。把它当成"方向性证据"而不是"绝对结论"更合适。

### 覆盖率与"故意不做"

按领域拆开看，平台服务 69 个对齐、43 个不做；工作台功能 73 对 34；工作台服务 67 对 30；内置扩展 90 对 6；扩展 API 59 对 31；编辑器功能 57 对 3；窗口部件 12 对 2；扩展宿主 7 个全做；基础库 0 对 5，全部不做；整机检查（外观、内存、无遥测、Open VSX gallery）5 个全做；文本编辑器核心 2 对 2；移植专属功能（从 VS Code 导入设置）1 个。

里程碑方面，M23 Linux 的 29 项、M24 Windows 的 36 项、M21 和 M29 两次 uplift 的 54 与 72 项都已清零。这个"uplift"很关键：上游每月发版，移植要跟着走，否则兼容性会慢慢腐烂。README 说 CI 每次 push 和 PR 都会跑 ledger、README 覆盖率、许可证检查，以及在 macOS arm64 与 Linux x64/arm64 上的 `cargo test --workspace`；Windows 的流水线目前是手动触发、处于暂停状态。

### 构建链路

工具链要求写得很死：Rust stable、`cargo-gc` 0.2.0、Bun 1.4.5、Node.js 24、Zig 0.17。命令如下（与 README 一致）：

```bash
git clone --branch 1.150.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.16.0 install && npx -y pnpm@12.16.0 run compile)

cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build-exthost

(cd native && cargo gc build --release -p app)
native/target/release/rscode
```

`cargo-gc` 这个工具名不太常见，从用法看是带缓存/增量能力的 cargo 包装器；`build-exthost` 负责把 extension host 用 Bun 打包出来。整个链路里最重的一步其实是上游的 `pnpm install && pnpm run compile`，这也是"只读 checkout"策略的代价：你得先把上游完整构建一遍。

### 翻译与本地化：48% 的诚实

UI 字符串共 3,162 条，其中 1,534 条（48%）走显示语言，翻译取自 VS Code 1.150.0 自带的 13 种语言包（Open VSX 上的最新版）。剩下 52% 在任何语言下都显示英文。这个数字放在宣传页上不好看，但它是"覆盖率账本"文化的一部分：**没做完就说没做完，而不是用机器翻译凑数**。

## 四、实践启示

### 想试的话，怎么装

macOS 提供 darwin-arm64 与 darwin-x64 两个包，已签名、已公证、支持自更新。Windows 提供 win32-x64 / win32-arm64 的 user setup 和 zip，未签名，首次运行会触发 SmartScreen 警告；user setup 会把 `rscode` 加进 PATH 并支持自更新。

Linux 是 preview，要求 glibc 2.39 以上（Ubuntu 24.04、Debian 13 这个级别），并且需要 WebKitGTK 4.1、GTK 3、OpenSSL 3：

```bash
# Ubuntu / Debian
sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0t64 libssl3t64

# Fedora
sudo dnf install webkit2gtk4.1 gtk3 'libssl.so.3()(64bit)'
```

用 Nix 的话更省事：

```bash
nix run github:rokartur/rscode
```

或者在 NixOS / Home Manager 配置里安装 `packages.<system>.default`。Linux 版目前不支持自更新，有更新时只会提示。

### 该不该换：四个评估维度

对个人开发者，判断标准其实很朴素：**你常用的扩展能不能跑、你的项目需不需要远程开发、你能接受多久不更新**。HN 上有位用户（`DrealForm`）在 Ubuntu 24.04 的 GNOME Wayland 虚拟机里装了 1.150.0.1，从 Open VSX 直接安装自己的扩展，"基本上就是能用"——这个扩展会通过 `child_process` 拉起伴生桌面程序、走本地 IPC、用 workspace trust、文件监听、编辑器装饰、保存钩子和文档符号，甚至 Wayland 下的焦点交接也正常。唯一的坑是虚拟机里没装 `curl`，而 Open VSX 安装扩展需要它，README 的 Linux 依赖里没列。

对团队，远程开发是硬门槛。README 明确把 remote 和 tunnels 列为"故意不做"，而 VS Code 的远程能力恰恰是很多人离不开它的原因。评论区里 `NitpickLawyer` 和 `dofm` 都提到这一点：没有 devcontainer、没有远程隧道，就别谈"替代"。如果你的团队重度依赖 Remote-SSH 或 Codespaces，RSCode 现在不是选项。

对做移植的工程师，这个项目真正可复用的是方法论：

1. **保留一个只读的上游 checkout**，让"对照"成为构建的一部分，而不是靠人肉记忆。
2. **用账本（ledger）管理覆盖率**，把"做了/没做/为什么不做"写成机器可校验的数据，CI 里跑。
3. **先做减法再谈重写**，把网络等待、遥测、用不到的服务摘掉，往往比换语言更能改善启动体验。
4. **把成本打出来**，包括缓存命中和单价，让"能不能复制"变成一个可计算的问题。

对正在用 AI agent 做大型工程的团队，1,997 个会话、协调者加子代理的结构，本身就是一个值得研究的编排样本。但样本的另一面是：**没人逐行读过这 17 万行提交**。这不是 RSCode 独有的问题，而是所有"agent 生成 + 测试验证"项目的共同风险。

## 五、社区讨论与争议

HN 的 146 条评论基本可以分成四派。

**实测派**最友好。除了前面提到的 `DrealForm`，还有 `chilicuil` 在 Windows 11 + WSL2 里日常使用，配合 Claude 插件，认为"这就是我要的"；他也报告了具体 bug：Wispr 的语音输入会重复发送、Windows 侧的 Lightshot 截图没法通过剪贴板送进 WSL2 里的 RSCode。这类反馈比"好用/不好用"有价值得多。

**质疑性能归因派**以 `moron4hire` 为代表：他认为启动优势主要来自删掉 156 个连接微软服务的组件，而不是 Rust；而且"删了什么"只给了高层概览，没说清楚具体删了哪些语言支持，看起来更像是"跑不通所以不做"，而非"对用户无用所以不做"。这个批评成立与否，取决于 ledger 的细粒度，但它提醒我们：**基准测试的比较对象必须等价**。

**可维护性派**是争议的中心。`daakni` 问"这东西能维护多久"，`orbital-decay` 问"移植完了然后呢：放弃、跟随上游、还是独立发展"，`broken-kebab` 更直接：没有维护计划的软件"实际上没用"。反方也有力：`elbear` 说它是一个独立二进制，"你想用多久就用多久"；`Escapade5160` 说这是"个人软件时代"，需要就自己 fork。中间派的 `rekabis` 指出关键：VS Code 是移动靶，如果目标是功能对齐，RSCode 就必须持续跟版，否则"完成"只是幻觉。

**成本与伦理派**最火药味。`PoignardAzur` 调侃"这是富裕开发者的新爱好吗"；`viraptor` 和 `brookst` 算了一笔账：按 API 价 10,434 美元，实际很可能是一个 200 美元/月的订阅跑了一两个月，因为订阅额度按 API 价折算能到 1.1 万~1.5 万美元。`conartist6` 的批评最激烈，用了"slop"之类的词，质疑作者既没有能力也没有资源长期维护，甚至推测会有法律风险——这部分是猜测，没有依据，README 的许可证处理（Apache-2.0 移植层 + 保留 VS Code 的 MIT NOTICE + 商标声明）至少说明作者想过这个问题。也有人替作者说话：`rawsyn` 认为只要在 8GB 笔记本上跑得快、插件兼容，就是净收益；`viraptor` 反问批评者"你了解这个人吗"。

**"为什么不用 Zed"** 是另一条主线。`nf-x`、`suck-my-spez` 都问了这个。回答主要集中在生态：`jswelker` 说 VS Code 插件生态的网络效应"没法靠 vibe coding 补出来"；`pjmlp` 说自己忍受 Electron 就是为了插件，而 RSCode "把 VS Code 的宿主和 Bun 一起拖进来，不算真正的克隆"；`hnlmorg` 反驳说 README 明写了支持插件生态。Zed 自身也有槽点：`nf-x` 认为 Go 的开发体验一般，`monegator` 提起 Zed 的服务条款问题。这场辩论没有赢家，但暴露了一个事实：**编辑器的竞争单位不是"启动速度"，而是"速度 × 生态 × 信任"**。

还有一个细节值得记下：作者 `rokartur` 在帖子里现身说"有问题可以问我"，但后续有人（`eleventen`）指出他几乎没回答。这在 HN 上容易被解读为"发完就跑"，也加重了可维护性的疑虑。

## 六、总结与观点

RSCode 是一个**信号价值大于实用价值**的项目，但这个信号很重要。

它证明了四件事：第一，用"只读上游 + 移植层 + 原样扩展宿主"的方式重写一个大型 IDE 是可行的，兼容性不必从零再造；第二，启动和内存的改善可以非常显著，但其中很大一部分来自"删掉不必要的工作"，而不是语言本身；第三，AI agent 已经能完成过去需要几十人月的大型移植，前提是有参考实现、有测试、有账本；第四，成本可以低到一个人用订阅就能承担，但"能生成"和"能维护"是两件完全不同的事。

我的判断是：**如果你是一个对启动速度敏感、插件需求简单、不需要远程开发的个人开发者，值得下载试半天**——它的 macOS 包已签名公证，Linux 依赖也写得清楚，试错成本很低。如果你所在团队依赖 Remote-SSH、devcontainer、企业代理或需要长期安全更新，现在不应该把它放进生产工具链；README 自己就把 remote 和 tunnels 划在了范围外。

更值得关注的不是"它能不能替代 VS Code"，而是它留下的方法：把"兼容性"变成一张可被 CI 校验的账本，把"成本"变成一张可复现的表格，把"没做"明确写出来。这三件事，比 0.83 秒的启动数字更难，也更有长期价值。接下来几个月真正要观察的指标只有一个：**上游 1.151、1.152 发布后，它跟版的速度和缺口是在缩小还是在扩大**。

项目地址：<https://github.com/rokartur/rscode> ｜ 讨论原帖：<https://news.ycombinator.com/item?id=50872936>
