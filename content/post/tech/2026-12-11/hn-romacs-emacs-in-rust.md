---
title: "Romacs：用 Rust 重写 Emacs，180 倍加速与迟到四十年的多线程"
date: "2026-12-11T20:00:00+08:00"
description: "一位老 Emacs 用户用 Rust 重写了 Emacs 的运行时与渲染层，把语法分析、模糊搜索、大文件打开等操作提速 15 到 1000 倍，并让 Lisp 语义留在单线程 VM 上。本文拆解它的架构取舍、基准数据，以及 Hacker News 上关于「社区比代码更难重写」的争论。"
author: "Cheman"
slug: hn-romacs-emacs-in-rust
source_article: "https://thanosapollo.org/posts/romacs-intro/"
source_name: "Hacker News"
draft: false
tags: ["Emacs", "Rust", "编辑器架构", "多线程", "Hacker News"]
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

本文基于 <https://thanosapollo.org/posts/romacs-intro/> 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论（[讨论帖](https://news.ycombinator.com/item?id=50823234)，246 分、127 条评论）。

2026 年 12 月 6 日，开发者 Thanos Apollo 发布了一篇题为《Romacs: Emacs in Rust, 180x Faster and Finally Multi-threaded》的文章，同时放出了 Romacs 0.1.0。这不是又一个「用 Rust 重写编辑器」的周末项目——作者在 Emacs 里住了很多年，直到有一天发现自己花在 T3 Code（一个多智能体编码界面）里的时间超过了 Emacs，才决定动手。

他的判断很直接：GNU Emacs 的问题不是某个函数写得慢，而是四十年积累的架构已经装不下 2026 年的工作负载。Romacs 的目标不是复刻 Emacs，而是保留 Elisp 这层「可编程皮肤」，把底下那台已经转不动的机器换掉。

## 一、事件背景

Romacs 的定位是「一台 Rust 写的 Emacs Lisp 机器」（a Rust Emacs Lisp machine）。注意这个措辞：它没说自己是编辑器，说的是 Lisp 机器。在作者的设想里，代码、网页浏览、PDF、邮件、终端、笔记、智能体编排都应该在同一个可编程环境里完成，中途不需要跳出去。

0.1.0 的现状可以用几条硬信息概括：

- **平台**：仅 x86_64 Linux，要求 Wayland 或 X11 加 Vulkan；libcef 只在用浏览器时需要，属于可选项。
- **安装**：一条 `curl | bash`，或者自己 `cargo` 构建。
- **兼容性**：作者明确表示不追求与 GNU Emacs 100% 兼容，「想要 GNU Emacs 就用 GNU Emacs」。他砍掉了 60 多万行遗留 Elisp，也砍掉了 TTY 模式（`-nw`）。
- **底线**：核心 Elisp 仍然跑 GNU 那套钉死的 ERT 测试套件，保证 Org、Dired 这类包能用。

这个取舍很关键。它不是 Neomacs 那条「零配置迁移、100% 兼容」的路线，而是「语义兼容到能跑常用包，其余全部重做」。作者自己的说法是：不背着四十年的博物馆架构走路。

为什么这篇文章能冲到 246 分？一半是因为数字漂亮——180x、144x、1120x 这种量级在编辑器领域很少见；另一半是因为它踩到了 Emacs 社区最敏感的那根神经：到底该不该为了性能放弃兼容，以及一个「用 LLM 辅助写出来的重写版」算不算对社区的贡献。

## 二、核心观点拆解

原文的论证链条可以拆成四层，每一层都在回答「为什么不能只改 GNU Emacs」。

**第一层：单线程不是疏忽，是血统。** 作者回溯到 James Gosling 1981 年的重绘算法（A Redisplay Algorithm），那套动态规划是为了在串口终端上省字节。GNU Emacs 1985 年继承了这条血脉，用 glyph matrix 做重绘，然后一层层往上叠现代 UI，但重绘、GC、语法扫描、Lisp 求值始终锁在同一个线程上。Monnier 和 Sperber 在《Evolution of Emacs Lisp》里论证过：四十年的语义沉积，几乎没有留下改动的空间。

**第二层：编译更快救不了架构。** 作者实测，native-comp 相对字节码 `.elc` 在真实负载上只有约 1.2 倍提升。原因和 Python 类似：Elisp 大部分时间花在运行时原语上，而不是那圈分发循环。他自己也承认，在紧凑的纯 Elisp 循环上，GNU 的 native-comp 仍然比 Romacs 快约 3 倍，而且他没打算加 JIT。这一点很重要——它说明作者并不相信「把 Elisp 编译得更快」是正确方向。

**第三层：现代 Emacs 会话本来就是并行的。** 一个真实的工作现场同时跑着半个操作系统：巨大的 fontified Org 缓冲区、代码、媒体、聊天、终端，还有一堆通过 Elisp WebSocket 猛敲 MCP 的智能体。把这些全塞进一个线程，一次同步调用或一轮重度 font-lock 就能冻住整台机器，而 GNU 给出的答案是 `C-g` 和 `so-long-mode`。作者的原话很难听：这在 2026 年是「架构上的渎职」。

**第四层：xi-editor 的教训是「留数据结构，丢 RPC」。** Raph Levien 的 xi-editor 复盘里已经说清楚了：持久化 rope 和可组合的文本摘要是对的，把插件和 UI 状态推过异步 JSON-RPC 是错的，后者直接把项目拖死了。Romacs 照抄前半句、扔掉后半句——数据结构和索引留在 Rust，控制流不跨进程。

这四层合起来，就是那句贯穿全文的口号：**更少的 Elisp，更多的 Rust**。命令、模式、钩子、实时定制留在 Elisp；每一次按键、每一次编辑、每一帧渲染、每一个列表项的处理搬到 Rust，并且数据也留在 Rust，直到 Lisp 主动来取值。

## 三、技术细节

### 3.1 缓冲区与语法索引

缓冲区状态放在 Rust 侧的 `romacs-store` 里，快照是 O(1) 的。真正有意思的是 `syntax_index.rs`：它维护一棵 B 树，每个 chunk 挂一份语法摘要，参照的是 Mytkowicz 等人关于数据并行有限状态机（Data-Parallel Finite-State Machines）的思路——按「进入状态」缓存惰性摘要，于是解析可以按 O(log n) 折叠，而不用从头重扫。

效果体现在 `syntax-ppss` 上：对 4 万行的 `xdisp.c`，GNU Emacs 需要 108 ms，Romacs 是 594 µs，约 181 倍。这也是标题里「180x」的来源。

其余几组数据同样来自原文的 `doc/benchmarks.md`：

| 场景 | GNU Emacs | Romacs | 倍数 |
|---|---|---|---|
| `syntax-ppss`（4 万行 xdisp.c） | 108 ms | 594 µs | 181x |
| 5000 文件模糊查找 | 88.2 ms | 2.51 ms | 35x |
| 打开 15 MB C 头文件 | 1.84 s 卡顿 | 12.8 ms | 144x |
| 在 4 万行文件中输入 | 15.4 ms | 1.04 ms | 15x |
| 6.5 MB 文件 `keep-lines` | 11.6 s 卡顿 | 10.3 ms | 1120x |

最后一行是在 2011 年的 ThinkPad X220 上测的。作者用它的用意很明显：不是在顶配机器上刷分，而是在老硬件上证明「界面永不冻结」这个目标可达。

### 3.2 渲染与并发模型

Elisp 保留顺序语义，跑在主 VM 上；它把不可变的 frame 快照交给一个 wgpu 渲染线程。这里的边界划得很清楚：Lisp 不直接碰 GPU，渲染线程也永远不回头看可变状态，双方只通过快照交接。这是把「共享可变状态」这个并发万恶之源从设计里删掉，而不是靠锁去管它。

重活则被搬到子 worker VM（`isolate.rs`）和长生命周期的 session owner（`owner/`）里，参考的是 Erlang 和 Racket 的 Places 模型：在冻结快照和密封的 memfd 值上运算，到批次边界才提交回来。`owner_turn.rs` 实现的是「按缓冲区轮转」——某个缓冲区忙的时候先把它挂起，其它缓冲区照常活着。

这套设计其实回答了一个长期质疑：Lisp 的动态绑定遍地都是，怎么可能并发？Romacs 的答案是「不并发 Elisp 的语义」——顺序语义只在一个 VM 里成立，并行发生在 VM 之间，靠消息和不可变数据通信。作者也把「跨核并行 Elisp」列为下一步，但设了一个很保守的门槛：只有当 fork 的暂停时间低于一帧时才启用。

### 3.3 一台上什么都能干的 Lisp 机器

`romacs-browser` 把 libcef 放到进程外跑，内置广告拦截，帧数据通过 DMA-BUF 直接送给 wgpu。所以 YouTube 和真实 Web 应用可以活在普通的 Emacs 窗口里。此外还有原生 PDF 阅读器、嵌入式终端 `romacs-term`、内置邮件 `romacs-mail`（冷索引比 notmuch 快 8.1 倍）、tree-sitter、模糊补全，全部可以从 Lisp 编程。

扩展边界也重新画了。GNU Emacs 出于政策原因不提供 FFI，原生扩展必须走声明为 GPL 的 C 动态模块，等于人为提高调用外部库的门槛。Romacs 直接从 Lisp 暴露 libffi，不写 C 胶水。作者的说法是「信任用户在自己的机器上拥有真正的自由」。任何自带运行时或崩溃面的东西，则通过 Unix socket 作为进程外服务接入——这样吸收新工具时既不会撑大 VM，也不会拖住它。

智能体不是外挂，而是被放在机器中央。`romacs-agent-host` 在进程外通过 Unix socket 上的 NDJSON supervising 各个 harness（Claude Code、Codex、agy 等），会话可以跨越重启存活；Romacs 自身暴露 MCP 工具，让智能体操作缓冲区、窗口、打开的 PDF 和活着的 Lisp。作者甚至可以让 Claude 把任务派给 Codex/agy，在不同的 worktree 上跑子智能体。

### 3.4 live image

整套东西跑在一个 Smalltalk 风格的活镜像上。空闲时，Romacs 把已加载的堆以亚毫秒级步骤快照进 `/dev/shm`，形成一个 live zygote，worker VM 可以从中热 fork。`romacs-live-update` 原地热加载改过的 Lisp；`romacs-keeper` 把子进程、缓冲区、窗口、正在跑的智能体搬过受监管的重启，进入新的 Rust 构建，启动自检不过就回滚。

最能说明野心的一句是：一个智能体可以给 Romacs 打补丁、热加载、或者重启进新构建，而它自己的对话不会断。这把「编辑器」和「开发环境」的边界彻底抹掉了。

## 四、实践启示

对不写 Emacs 的人，Romacs 的价值主要在架构层面，有几条可以直接搬走。

**用不可变快照切断并发耦合。** 渲染线程只读快照、Lisp 只写自己的世界，比任何锁策略都简单。UI 与计算分离的项目都可以照这个模式做：计算侧产出不可变结果，渲染侧按帧消费，中间不共享指针。

**索引要按「进入状态」做增量。** 语法高亮的本质是有限状态机，全量重扫是浪费。把每个 chunk 的入口状态当缓存键，才能把 O(n) 变成 O(log n)。这个思路对日志高亮、diff 渲染、代码搜索都成立。

**别把插件推到 RPC 对面。** xi-editor 的死因值得反复看：数据结构可以跨语言，控制流不行。进程内边界要划在「数据所有权」上，进程外边界才用消息。

**性能优化要先看分布，不要只看均值。** 这一点在社区讨论里被反复提起，下一节展开。

对想尝试的人，现实的建议是：准备一台 x86_64 Linux，确认 Vulkan 可用，先不装 libcef 跑纯文本工作流，把 Org 和 Dired 当 smoke test。别指望配置能直接迁移——作者明说了不追求兼容，你的 60 万行配置里大概有一半要重写。

## 五、社区讨论与争议

Hacker News 上的 127 条评论，几乎没有人在纯技术上否定这套架构，火力集中在三个地方。

**第一，也是最集中的：社区比代码难重写。** 最高票评论说得很清楚——如果前沿 LLM 还没法一次性重写 Emacs，那也快了；真正的难题是「带着社区和生态一起走，同时保住 Emacs 作为无限可定制、自文档化程序的内核」。这被作者定性为**社会问题而非技术问题**，代码解决不了。

底下有人反驳：「如果 LLM 能重写 Emacs，它也能现造你需要的任何插件，为什么还需要社区？」这条立刻被围剿。一位用户解释了 Emacs 包的真实用法：他要能在不碰源码的前提下改掉包的任意行为，而且改法是**按缓冲区条件化**的——同一个包在这个 buffer 一种行为，在那个 buffer 另一种；还要让多个互不相识的包以作者没预料到的方式协作。这不是「装个插件」，这是在运行时重写系统。另一位补了一刀：Emacs 更像 Common Lisp 或 Smalltalk，程序本身就是一个 VM，你把代码加载进 Lisp 镜像；而别的编辑器的扩展只是对着不透明 API 说话的独立软件。

也有人把话说得更狠：「社区就是一切，代码很便宜。」以及那句很扎心的观察——99.99999% 的 vibe-coded 项目活不过半年，用户也不会替它写补丁。

**第二，基准数据的呈现方式被质疑。** 一条高赞评论直接算账：中位数是 2.4 倍，均值却是 180 倍，因为 `keep-lines` 这类特例被加速了 1200 倍；如果看日常的文件 I/O、滚动、光标移动，其实接近 1.4 倍。「工具这样展示数据，我会失去信任。」另一位补充：很多东西本来只要 10 ms，快 5 倍也没意义，真正的慢往往来自你装的 LSP 插件。

这个批评是成立的，而且作者自己在原文里也没藏——他明确写了纯 Elisp 循环上 GNU 快 3 倍、没有 JIT 计划。但标题选 180x 而不是 2.4x，确实是一种叙事选择。

**第三，关于「AI 生成」的指控。** 相当一部分评论在骂文章是 LLM 腔调的「技术胡话」（techno-gibberish），有人要求版主删帖，也有人反驳说「这次我读到了真实的思路和知识，不是新手段子的浅层总结」。还有人对「vibe-coded 项目洗版权」表达了不满。这部分属于社区情绪与判断，原文并未回应，把它当作讨论氛围的记录更合适，不宜当成事实结论。

技术侧的争议也有几条值得记下来：

- **多线程在 UX 上到底有没有必要？** 一方认为 Emacs 的交互本质是同步的，像 shell 一样，异步支持已经够用；另一方指出自动补全和 font-lock 会让整个 UI 抖动，正因为如此社区才造出 `emacs-lsp-booster`、`eglot-booster` 这些绕路方案，而多线程能让这套舞蹈直接消失。还有人从功耗和复杂度角度反对：大多数时候没这个需求，为什么要浪费。
- **FFI 那段被指为误解。** 有人指出 Emacs 的 Lisp VM 本来就是 C 写的，动态模块用 C 再正常不过，CPython、Ruby、Perl 都这样，把它描述成「政策上刻意刁难」并不准确。
- **并行 Elisp 的语义障碍。** 有评论认为 Elisp 代码默认自己跑在同步进程里，比如开一个 Magit buffer 时，它不会考虑另一个线程正在改 frame 尺寸；要真并行，等于重写内核，那已经是另一个编辑器了。这与作者「只在 VM 之间并行」的设计其实是同一个判断，只是结论相反。
- **Neomacs 的对照。** 有人提到 Neomacs 能在不改配置的情况下跑通他的全部包，走的是 100% 兼容路线。这条信息对读者有用：Romacs 和 Neomacs 代表了两条完全不同的重写哲学。

## 六、总结与观点

Romacs 最值得看的地方，不是那几个倍数，而是它把「哪些东西必须留在 Lisp、哪些必须搬到 Rust」这条线画得非常自觉。命令和定制留在 Lisp，按键、编辑、渲染、索引搬到 Rust，重活扔进隔离 VM，跨进程一律走 Unix socket 加不可变快照。这套分层如果成立，它解决的问题远不止编辑器卡顿。

我的判断分三块。

**认同的**：单线程把重绘、GC、语法扫描、求值捆在一起，确实是 Emacs 在现代工作负载下的结构性瓶颈；「编译得更快」救不了它，作者用 1.2x 的实测把这条路堵死了，这个论证很扎实。live image 加 keeper 那套热更新、跨重启搬运会话的设计，也比大多数「Rust 重写」项目想得深。

**保留的**：180x 是选择性叙事，日常操作接近 1.4x 的中位数才是普通用户能感知的部分。0.1.0 只支持 Linux + Vulkan、不支持 TTY、不兼容既有配置，这决定了它现阶段是「值得读架构」而不是「值得迁移」的项目。另外，「社区是社会问题」这条批评没有被回应，而它可能比任何性能问题都致命——Org-mode 那套可计算表格、多语言代码块传值、column view、导出器，是 Lisp 运行时长出来的东西，不是重写一遍语法就能有的。

**值得关注的**：跨核并行 Elisp 何时落地，以及 fork 暂停能否压到一帧以内；把 jabber.el 换成 Elixir/BEAM 后端这个实验，能不能证明「Unix socket 服务边界」是可复用的扩展范式。如果这两件事成了，Romacs 就不只是一个更快的 Emacs 替代品，而是一份关于「老 Lisp 系统如何在多核时代活下去」的可行答案。

项目与原文：<https://thanosapollo.org/posts/romacs-intro/>（源码在 GitHub，另有自建镜像；0.1.0 安装脚本见原文）。
