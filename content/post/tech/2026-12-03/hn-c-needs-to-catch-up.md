---
title: "写出 Boost.Beast 的人，为什么用 Rust 交付了新项目：C++ 真正缺的不是内存安全"
date: "2026-12-03T05:00:00+08:00"
description: "Boost.Beast 作者、C++ Alliance 主席 Vinnie Falco 发表长文，坦言自己放弃 C++ 改用 Rust 构建新平台：原因不是 borrow checker，而是 C++ 缺少一个能与现代生态竞争的库栈。本文结合原文数据与 Hacker News 社区争论，拆解这场关于包管理、标准化与 AI 的讨论。"
author: "Cheman"
slug: hn-c-needs-to-catch-up
source_article: "https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast"
source_name: "Hacker News"
draft: false
tags: ["C++", "Rust", "包管理", "标准化", "AI基建", "Hacker News"]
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

本文基于 Vinnie Falco 的文章 [C++ Needs to Catch Up, and Fast](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast) 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论。

## 一、事件背景

2026 年 11 月 30 日，Vinnie Falco 在个人博客发表长文《C++ Needs to Catch Up, and Fast》，副标题是"Memory Safety Won't Build the Missing Stack"（内存安全建不起缺失的技术栈）。这篇文章在 Hacker News 上拿到 353 分、402 条评论，讨论热度相当高。

为什么一篇 C++ 批评文章能激起这么大水花？关键在作者的身份。Falco 不是圈外喷子，而是 C++ 生态里利益最深厚的几个人之一：

- 他是 **Boost.Beast** 的作者——boostorg 组织下获星最多的个人库，使用量在 Boost 全家桶中仅次于 Boost.Asio；
- 他共同创建了 **Boost.JSON** 和 **Boost.URL**；
- 2026 年 9 月，他团队的两个纯 C++20 协程库 **Boost.Capy** 和 **Boost.Corosio** 刚被有条件接受进 Boost；
- 他是 **C++ Alliance** 的主席，雇佣全职的 GCC 和 Clang 编译器工程师，还是 Boost 与 EDG C++ 前端的财政赞助方。

用他自己的话说：他的职业、人脉和资源全都押在 C++ 的成功上。然而 2026 年 7 月 28 日，当他要动手构建 Runvil（`cppalliance/runvil`）——一个开源的 AI 提示词运行时、推理网关、插件 ABI 和桌面 IDE，采用 Boost 软件许可证——他选择了 Rust。

这不是一篇"Rust 吊打 C++"的爽文。恰恰因为作者是最不该"叛逃"的人，这篇文章才值得认真对待。它把 C++ 社区近年围绕内存安全的焦虑，扭转到另一个更少被讨论的方向：**生态与库栈的断层**。

## 二、核心观点拆解

**观点一：让 Falco 选 Rust 的不是 borrow checker，是日历。**

他明确说，自己回避了 Rust 多年，非常希望 Runvil 用 C++ 写。真正逼他改主意的是时间预算：他要同时推进 WG21 标准提案、五本书、编译器招聘和两个 Boost 库的评审。结果是在五十天内，Runvil 的工作区达到了 45 个 crate、21 万行 Rust、严格的 TypeScript UI、横跨 Windows/macOS/Linux 安装器的 3400 个测试，交付了带确定性回放的 Markdown+Lua 提示词 Harness、统一 23 家云厂商并支持本地 GGUF 模型与实时语音的 Gateway、Workshop IDE，以及基于 C99/C++ ABI 的热加载插件边界。工程上还全局禁用了 `unsafe`（只允许审计过的 FFI 边界）和 `unwrap`/`expect`。五十天写出这些，靠的不是编码 agent 打字快，而是"别人的库"。

**观点二：C++ 的差距不在语言特性，在库栈的缺席。**

Runvil 的大部分能力来自 Cargo.toml 里一行行拉下来的现成库。同样的东西在 C++ 里要么不存在，要么没有共同的类型抽象，要么要在三个操作系统上做几周的 CMake 手术。原文的判断很尖锐：就算 C++ 一夜之间解决了内存安全，业界照样会用别的语言构建现代技术栈——因为那些语言的库真正可以组合。

**观点三：现代 API 生态里已经没有 C++ 的座位。**

Model Context Protocol（MCP）官方维护十个一等 SDK：Python、TypeScript、Go、C#、Rust、Java、PHP、Swift、Kotlin、Ruby。OpenAI 和 Anthropic 的官方 SDK 列表同样没有 C++。原文点破：没人是因为"PHP 快"或"Ruby 有借用检查"才选它们的，这十种语言入选是因为每种语言都已经有现成的标准包管理器、异步 HTTP/2 与 SSE、路由、JSON 序列化和 JSON Schema 校验，拿来就能用。

**观点四："通用"是由 MVP 时间衡量的。**

有人会说"C++ 是通用语言，这些都能写"。原文的回答是：有人也上过月球，但土星五号不是通勤车。当基线期望抬升而库栈停留在两层楼高，一门语言不需要修改规范里的一个字，就会从通用滑向小众——"C++ 网站"早已是矛盾修辞，"C++ 云服务"和"C++ AI 应用"正在跟上。唯一建成了完整垂直栈的领域（Unreal Engine 上的 AAA 游戏），工作室依然出货很快。

**观点五：AI 救不了 C++。**

不少 C++ 程序员相信"反正让 LLM 写代码，它不怕样板代码，生态贫瘠无所谓"。Falco 基于自己 2500 小时的 agent 开发经验给出相反结论：**LLM 放大的是宿主语言包生态的丰富度和一致性**。用 axum、reqwest、serde、jsonschema、rmcp 拼起来是 300 行地道胶水代码，午饭前编译通过；让模型从零写一个 HTTP/2 + TLS 1.3 栈，产出的是四万行破碎的状态机和爆掉的上下文窗口。

**观点六：标准化淘金热是症状，不是解药。**

C++ 缺少一行命令拉依赖的通用工作流，导致作者们把 `std::` 当成唯一可行的分发渠道——于是抢先进标准成了职业奖杯。原文以 P2300（`std::execution`）为标本做了完整解剖（详见下一节）。

## 三、技术细节

### 一组天然的对照实验：C++ MCP 库 vs 一行 Cargo 依赖

原文选的样本很聪明。`hkr04/cpp-mcp` 是 GitHub 上星标最高的独立 C++ MCP 库——问题不在作者水平，而在没有标准包工作流时你能做什么：它被迫把 1.27 MB 的 `httplib.h` 和 `json.hpp` vendor 进仓库，在 Windows 上退化为阻塞式 `WSASocketW` 线程、TLS 默认关闭，用 `std::thread` 加 10 毫秒 `sleep_for` 轮询 Win32 管道，协议头冻结在 2025-03-26 版本，落后两个 spec 世代，且缺少 Streamable HTTP 客户端。

对照 Rust 侧，Runvil 的 `plugin-mcp/Cargo.toml` 加上当前 Streamable-HTTP MCP 支持只花了一行：

```toml
rmcp = { workspace = true, features = ["client", "transport-streamable-http-client-reqwest", "reqwest"] }
```

rmcp 在 crates.io 上有 5600 万次下载，首次构建就在三大操作系统上干净通过。原文说：把这一行的差距在整个架构上重复五十次，你就明白为什么 Runvil 今天存在，而纯 C++ 的 Runvil 不存在。

### lockfile 比营销页更能说明交付方式

Runvil 的 `Cargo.lock` 锁定了精确版本和 SHA-256 校验：runvil-workshop 785 个包、runvil-gateway 591 个、runvil-harness 300 个。沙箱化 agent shell 执行用一行引入 bashkit——一个内存中的 POSIX/Bash 解释器，带 230 个内置命令、虚拟文件系统和 CPU/内存上限，微秒级启动，无需 fork/exec 即可确定性回放。网络层三行搞定：tokio + reqwest + axum，经由 tower 中间件组合，rustls 链接 aws-lc-rs 直接对接各操作系统的原生证书库——没有 OpenSSL 的 CMake 参数，不用捆绑 cacert.pem。再往上是 serde/schemars/jsonschema/utoipa 把普通结构体变成 JSON、Draft 2020-12 校验器和 OpenAPI 文档；tauri 包装原生 WebView 做桌面壳，既没有 Electron 的 200 MB 包体，也没有 Qt 的 LGPL/商业授权问题。

### 生态规模的悬殊数字

crates.io 上 39 万个 crate 中，37.3% 直接依赖 serde，8.5 万个共享 tokio，9500 个共享 http——陌生人敢在陌生人的 crate 上叠五层，因为大家共享同一套"词汇类型"。C++ 侧：vcpkg 2877 个 port，ConanCenter 1983 个 recipe，在 CMake、Autotools、Meson、MSBuild 和各种 ABI 三元组之间打补丁；依赖摩擦严重到"header-only、零依赖"成了宣传徽章，而 libcurl、Drogon、Boost.Asio、Qt 互相之间既不能 `co_await` 也没有共享的 HTTP 请求类型。原文的总结句很妙：**带着 785 个钉死的包出货，好过带着零个依赖永远出不了货。**

调查数据同样一边倒。JetBrains《The State of C++ 2025》里只有 11% 的受访者用 vcpkg、6% 用 Conan，35% 直接把第三方源码编进自己的构建，37% 完全不写单元测试，C++17 占比自 2020 年起钉在 43% 左右；2026 年 5 月的 C++ 开发者调查中 56.5% 仍在自己的构建里编译第三方源码、33.3% 用 Git submodule，横跨 19 种构建工具；2024 年 ISO C++ 调查里 81.9% 的人把"库依赖"列为痛点，其中 45.4% 列为 Major——排全场第一，是越界安全（20.5%）和 use-after-free（20.0%）的两倍多。Cargo 式包管理工作流连续两年是开放式提问的第一诉求，同时还有 37% 的开发者被挡在 C++20 之外。

### AI 基准：差距被测量放大

Zero2Repo 基准屏蔽现有实现、强迫 18 个前沿 agent 配置从零构建目标库：56.2% 的运行没过隐藏验收套件，没有一个配置完成全部 17 个任务；agent 的准确率在补丁超过 600 token 后大约掉一半。SWE-bench Multilingual 上，SWE-agent 在 Rust 仓库得分最高（58.1%）、在 C/C++ 最低（28.6%）——C/C++ 仓库让 agent 编译失败的比率高达 60%~74%，从零配置出可用构建容器的成功率只有 2.2%~18.9%。反面例证是 GitHub 83.2 万行的 Copilot 运行时移植和 Bun 53.5 万行的移植（11 天完成），borrow checker 报错只占 `cargo check` 诊断的 1.7%。

### "C++ 是 AI 之语"在仓库语言统计面前站不住

GitHub Octoverse 2025：C++ 新增 AI 仓库约 7800 个，是 Python（582,196 个）的 1.3%，不到 TypeScript（85,746 个）的十分之一；Octoverse 2026 里 Rust 同比翻倍。就算在旗舰推理引擎内部，C++ 也被围在地下室：llama.cpp 和 whisper.cpp 对外暴露纯 `extern "C"` 头文件；Ollama 75.3% 是 Go、0.8% 是 C++；PyTorch 66.2% Python（C++ 26.5%）；TensorRT-LLM 77.3% Python（15.5% C++）；vLLM 的 Rust（6.9%）比 C++（2.5%）和 CUDA（3.8%）加起来还多。再往上一层——OpenAI 重写的 Codex CLI（97.5% Rust、0% C++）、Zed、Goose、Hugging Face tokenizers、Claude Code、LangChain、MCP 服务器、LiteLLM——C++ 全部是 0%。原文用科学计算史作类比：SciPy 1.0 有四分之一是久经考验的 Fortran（BLAS、LAPACK、QUADPACK、MINPACK），但 2015 年的 Fortran 委员会代表就算指着全球 OpenBLAS 流量宣布"Fortran 统治数据科学"，也改变不了年轻物理学家和 ML 工程师早已迁往 Python 的事实。一旦一门语言退守成 FFI 包装之下的叶子数学内核，毕业生学的是包装语言，协议库长在包装语言里，内核语言的招聘枯竭，最后连新的原生扩展也写到别处去了。

### 标准化淘金热与 P2300 案例

原文引用 Stroustrup《The Design and Evolution of C++》4.2 节的架构规则：C++ 是一门语言，不是完整系统——核心语言只保留只有语言才能做的事，领域库留在用户空间竞争成熟。有趣的是，Rust 把这条 C++ 的家法执行得很到位：1.36/1.39 只把一个极小的、无分配器的"窄腰"塞进 core——`core::future::Future`，给 `async`/`.await` 一个编译器目标，然后就停手了。运行时留在用户空间：tokio 与 async-std、smol 公开竞争，在 0.1→0.2→0.3 期间根据生产反馈破坏性重构，才有了 1.0。即便 8.5 万个 crate 已收敛到 tokio，官方仍然不让它进 std——理由是 2030 年若内核 I/O 变化，tokio 2.0 可以与 1.x 共存于同一进程。

C++ 则相反。2005 年的 N1925 提议标准网络库，二十一年后的今天 C++ 依然没有标准 socket。2018 年 WG21 本已产出凝聚 Boost.Asio 二十年生产经验的 Networking TS（N4771），2020 年 C++20 又交付了栈式协程——C++ 自己的编译器窄腰。但 2021 年 9 月的 P2464R0 呼吁停止标准化 Networking TS、全面转向 Senders/Receivers；尽管 Kohlhoff 和 Falco 等五人提交 P2469R0 反对，LEWG 仍以 17-11-10-4-6 的弱共识投票决定标准网络必须构建在 P2300 之上，SG4 以 5-5-1-0-1 剥掉 Networking TS 的 executor 模型，最终 2025 年 2 月 N5007 正式撤回 Networking TS。原文引 P4098R1 指出：截至 2026 年，全行业不存在任何 sender 网络的生产部署。

更难堪的是 P2300 的作者花了五年贬低 C++20 自己的协程：P2300R10 的 1.9.2 节明确写道"协程是所有标准异步的糟糕基础"（理由是编译器常常无法内联协程帧，热路径上的分配和间接跳转不可接受），4.16 节说"回调比协程更有表达力"，4.17 节规定 sender 在一个普通协程里取消、而 promise 缺少 `unhandled_stopped` 时直接调用 `std::terminate`。与此同时 C++26 冻结了三十个 sender 组合子（P4014R2）却没有标准循环算法，模板诊断长到 stdexec 官方推荐安装自定义 VS Code 扩展来阅读，上线前还靠 P3175R3 的最后一刻补丁修复 `std::execution::on` 把 continuation 跑错调度器的问题。而 P2300 本身是 100% 普通库代码，没有任何编译器魔法——任何人本来就可以从 GitHub 拉 stdexec 用，每月按硬件和真实用户的反馈改 API，根本不需要把几百页的客户化点和完成签名元编程浇筑进 C++26。

历史早有预演：C++11 把 `std::regex` 浇进了 ABI 混凝土——P2028R0 实测它比 Python 和 PHP 慢 2 倍、比 Rust 和 Go 慢 10~100 倍，P2130R0 判定无法修复；节点式设计同样冻住了 `std::unordered_map`，而用户空间的 re2、fmt、boost::unordered_flat_map 一路进化。标准之外，18 位编译器与标准库实现者联名签署 P3962R0 恳请 WG21 放慢速度，WG21 还经历了 36 年历史上第一次未通过的 DIS 投票。原文也给了 C++ 应得的公道：它仍握着二进制 ABI 王冠（Itanium ABI、MSVC 二进制兼容），这正是 Rust 用 `repr(Rust)` 主动放弃的东西——所以连 Runvil 自己的热加载插件边界，最后还是落回 C99 和 C++ ABI 上。

## 四、实践启示

**做技术选型时，把"生态交付速度"当一等指标。** 评估一门语言别只看语言特性对比表，先问：目标领域的"标准栈"在不在？包管理器、异步 HTTP、序列化、Schema 校验、身份认证，是 `cargo add` 一行，还是一个月的 CMake 手术？lockfile 是否可审计？原文那句"MVP 时间衡量通用性"可以直接抄进选型文档。

**让 AI agent 干活的团队，优先选生态词汇表统一的语言。** agent 的产出质量强烈依赖它能否引用现成的、惯用的组合方式。在库栈统一的语言里，agent 写的是 300 行胶水；在库栈荒漠里，agent 会试图从零重造轮子，然后给你四万行没人能审的状态机。同样重要的是：机器可读的依赖图（如 Cargo.lock）让你能在 CI 里跑 cargo-audit/cargo-deny 这类供应链审计，这是散落在 CMake 条件分支、FetchContent 压缩包和 Git submodule 里的依赖永远做不到的。

**C++ 团队的事实现代化路线。** 等标准是等不来的，能做的是把 vcpkg（manifest 模式）或 Conan 用到位、钉住版本、做依赖审计；新库尽量走 header 库 + CMake FetchContent 之外的正规渠道；异步统一在一个生态里（比如 Boost.Asio 系或作者新推的 Corosio），别让 libcurl、Drogon、Qt 各自为政。目标不是完美，是把"785 个钉死的包"的纪律学过来。

**对标准化保持冷静。** Rust 的经验说明：一个极窄的语言级抽象（`Future`）加上活跃的用户空间竞争，比把巨型库浇筑进标准更能形成事实标准。下次看到"某某库进标准了"的新闻，先问它在用户空间被生产验证过没有——`std::regex` 的教训就在那里。

## 五、社区讨论与争议

HN 评论区的质量很高，争论大致围绕几条线。

**"标准库太少"还是"流程不认包管理器"？** 高票的 pjmlp 回忆了 90 年代 C++ 框架的黄金期——Turbo Vision、Object Windows Framework、MacApp、PowerPlant、Motif++、Tools.h++——然后指出 ISO C++ 当年选择了极简标准库（iostreams 加最后时刻塞进来的 STL），至今社区还在为把字符串、网络协议、UI 框架这些"1990 年代编译器框架就有的东西"塞进标准库而战斗。在他看来，包管理器其实已经存在，只是 ISO 不承认它们，各公司于是各搞一套。有人反问"为什么要把库固化进标准"，他的回答很现实：在很多公司，进标准是第三方依赖过采购关的唯一通道，而且"固化的库也比没有强"。另一些人把矛头对准 iostreams，称它是"C++ 失败的预兆"——不过 pjmlp 替 iostreams 辩护了几句。

**vcpkg/Conan/Nix/Bazel：包管理器路线之争。** filipdobro 认同原文，但觉得 vcpkg 需要更多改进和采用；mort96 则代表另一派："我对用一个微软的 C++ 包管理器毫无兴趣"，主张要的是一个体面的标准构建系统加 submodule。simonask 立刻指出原文的重点：submodule 在共享传递依赖上会灾难性崩溃，没有统一构建就诞生不了标准库之外的"词汇类型"；duped 更直接："构建系统和包管理器是同一件事，你越拒绝这一点就越受苦。"嵌入式/主机方向的 whizzter 补充了一个常被忽视的盲区：大多数 *nix 工具只关心"在我机器上构建"，真正认真对待 Windows 多配置、嵌入式和主机多目标的只有 vcpkg。还有评论者提议让社区采纳 Nix 当非官方包管理器，认为 AI 降低了 Nix 的上手门槛——但马上有人指出 Windows 原生包构建是硬伤。

**C 语言躺枪与"标准化 API 而非库"。** nly 指出 C 有一模一样的问题——所有第三方 SDK 列表里同样没有 C——但他的立场很有代表性：应该标准化的是 API 和行为，而不是库本身；他觉得 C++ 为统一异步 I/O 所做的努力"高尚且无人能及"，只是 Sender-Receiver 从未让他"开窍"——"陌生且过度抽象"，而协程本身是优雅的。这条马上遭到 whizzter 反驳：协程表面优雅，生成器（`co_yield`）的对象生命周期非确定，实际用起来一地鸡毛；这也部分解释了为什么 `std::execution` 显得混乱。这条子串算是全场技术浓度最高的争论。

**"过时技术谁在乎？"与从业者的情绪。** 一条"谁在乎过时技术"的挑衅评论引出了两极回应：rapsey 认为很多人的激烈反应源于几十年功力在新项目里迅速贬值的苦涩；adev_ 则反驳——所谓"过时技术"正驱动着你房间里的设备和头顶的飞机，未来二十年仍有巨大动力去现代化和支持 C++，"世界比'用 Rust 重写'复杂得多"。mk89 分享的观察很有意思：LLM 默认生成的后端是 Rust、前端是 JS、脚本是 Python——"新软件都在被 vibe code，追赶谈何容易"。

**作者亲自下场。** Falco 本人在评论区推广了他的团队新做的 Corosio（corosio.org）：为 C++20 开发的协程原生网络库，零外部依赖、不要求 Boost，目标是成为事实标准——这恰好呼应了原文"解药在用户空间自下而上"的立场。另外 jayd16 和 bluGill 的交锋也值得一提：前者认为根本不存在"简单通用的包管理方案"，而且这是个自我实现的预言——没法轻松拉库，就没人关心库之间的兼容；后者则回应"能随便换实现就意味着没人敢动 API"，并说这恰恰说明 Rust 太年轻、还没撞上 API 演进这堵墙——这一条算是给原文泼了最有价值的冷水。

## 六、总结与观点

我们的判断：**这篇文章最大的价值，是把 C++ 的讨论焦点从内存安全拉回了生态与分发。**内存安全是过去五年 C++ 批评的主旋律，而 Falco 用自己的 50 天交付记录和大量可核查的数据说明：就算 `unsafe C++` 明天变安全，MCP、OpenAI、Anthropic 的 SDK 列表上也不会自动多出 C++。依赖痛点在 ISO 调查里连续几年排第一、远超内存问题，这个事实本身就说明从业者早就知道伤口在哪里。

对原文的论证我们可以认同大半：数据翔实、立场诚实（作者先交代了自己的一切利益绑定，反而增加了可信度）、"AI 放大生态而非替代生态"的观察与一线体感吻合。但也要保留三点：其一，Runvil 是单一样本，50 天 21 万行的速度有团队全职投入和作者个人工程能力的加成，不能完全归因于语言；其二，C++ 在游戏、嵌入式、HPC、交易系统等垂直领域仍有不可替代的位置，二进制 ABI 兼容这顶王冠是真实资产而非遗迹；其三，作者毕竟是 C++ Alliance 的主席，他的"恨铁不成钢"兼有救场成分——他同时在评论区推销自家的 Corosio，这是立场的一部分，读者应心里有数。

后续值得盯的点有三个：C++26 的 sender 生态会不会出现第一个生产部署（P4098R1 至今答案是"没有"）；Boost.Capy/Corosio 能否长成 C++ 自己的"tokio 时刻"；以及 WG21 会不会终于把"包管理工作流"当成第一优先级——毕竟这已经是开发者调查连续两年的头号诉求。对个人开发者，行动建议很简单：新项目选栈时先看生态词汇表是否统一，无论那门语言名字里有没有加号。

---

**参考链接**

- 原文：[C++ Needs to Catch Up, and Fast — Vinnie Falco](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast)
- Hacker News 讨论：[news.ycombinator.com/item?id=50712143](https://news.ycombinator.com/item?id=50712143)
- 文中提及的项目：[cppalliance/runvil](https://github.com/cppalliance/runvil)、[corosio.org](https://corosio.org)、[NVIDIA/stdexec](https://github.com/NVIDIA/stdexec)、[hkr04/cpp-mcp](https://github.com/hkr04/cpp-mcp)
