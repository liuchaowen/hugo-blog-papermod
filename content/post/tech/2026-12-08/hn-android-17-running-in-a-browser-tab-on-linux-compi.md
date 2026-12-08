---
title: "一个浏览器标签页装下整个 Android 17：wasmdroid 与把 Linux 编译进 WebAssembly 的 unkernel"
date: "2026-12-08T16:05:00+08:00"
description: "Hacker News 热帖：Android 17（LineageOS 24）完整跑在浏览器标签页里。它不是又一层模拟器，底座是 unkernel——把真实 Linux 内核编译成 WebAssembly、用户态按原样运行 arm64 二进制并按需 JIT 的新路线。本文拆解其架构设计、性能数据与社区讨论。"
author: "Cheman"
slug: hn-android-17-running-in-a-browser-tab-on-linux-compi
source_article: "https://wasmdroid.dev/"
source_name: "Hacker News"
draft: false
tags: ["Android", "WebAssembly", "Linux 内核", "浏览器", "Hacker News"]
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

> 本文基于 <https://wasmdroid.dev/> 相关讨论（[Hacker News 帖子](https://news.ycombinator.com/item?id=50792971)）的解读与延伸，观点归纳自原文、项目仓库（[wasmdroid](https://github.com/Aditya1404Sal/wasmdroid)、[unkernel](https://github.com/pithings/unkernel)）及社区讨论。

2026 年 12 月 7 日，Hacker News 上出现一个标题相当"赛博"的帖子：**Android 17 running in a browser tab on Linux compiled to WebAssembly**。截至本文成稿，它拿到了 318 分和近 70 条评论。打开帖子指向的 [wasmdroid.dev](https://wasmdroid.dev/)，过一个人机验证、等一阵下载，一个能滑动、能装应用、甚至能上网（受限制）的 Android 桌面就在浏览器标签页里亮了起来。

这个演示的底座是另一个更值得深挖的项目：**unkernel**——把真实的 Linux 内核直接编译成 WebAssembly 模块。评论区有网友（zhouzhao）总结得很到位："unkernel is the real foundation while wasmdroid is just the demo on top of it"。本文把两层都拆开来看看：它到底是怎么做到的，性能到了什么程度，以及社区吵了些什么。

## 一、事件背景

先交代主角。演示项目 wasmdroid 的作者是一位叫 Aditya 的开发者（GitHub [@Aditya1404Sal](https://github.com/Aditya1404Sal/wasmdroid)，HN 用户名 Helios_Nova），仓库 README 开宗明义：**Android 17（LineageOS 24）完全运行在一个浏览器标签页里**。它没有用任何后端虚拟机串流——所有计算都发生在访客自己的浏览器中。

底座项目 unkernel 出自 Pooya Parsa（@pi0）之手，官网 [unkernel.dev](https://unkernel.dev/) 的一句话定位是："A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second."（一个真实的 Linux 内核，编译为 WebAssembly，一秒内启动到 shell。）按其 README 的说法，这是 Linux 7.x 被构建成单个 wasm 模块，内核的系统调用、调度器、内存管理、ext4、TCP/IP 都是编译出来的原生 wasm 代码，而不是被模拟的对象。

为什么这个帖子能火？因为在"浏览器里跑 Linux/Android"这个赛道上，此前所有方案都在"忠实"与"速度"之间二选一：要么完整模拟一台机器（慢），要么用运行时重新实现系统调用（快但残缺）。而这次演示给出的答案是：内核编译进 wasm 跑到接近原生速度，用户态的二进制一个字节都不改。验证码背后是货真价实的 LineageOS，不是套壳演示。

## 二、核心观点拆解

unkernel 的 README 里有一张很有信息量的对比表，把"Linux in browser"的既有路线分成了四类，正好可以借来理解它的差异化定位：

- **整机模拟**（v86、JSLinux、container2wasm、QEMU 的 wasm 版本）：内核也被模拟，忠实但慢——每次系统调用、缺页中断都要穿过模拟出来的硬件。
- **系统调用模拟器**（WebVM / CheerpX）：没有内核，由一个运行时重新实现系统调用。速度快，但 Linux 的覆盖面取决于运行时实现了多少。
- **面向 wasm 的 POSIX 运行时**（Wasmer WASIX、WebContainers、BrowserPod）：没有内核，程序要重新编译成 wasm，`fork` 这类依赖 MMU 的机制直接缺失或被近似。
- **无 MMU 的 Linux 移植**（linux-wasm、tombl/linux、WasmLinux 等 LKL 路线）：内核是原生 wasm，但程序同样要重编译，而且没有 MMU。

unkernel 的选择是把三条路的优点拼在一起：**内核是编译成 wasm 的真实 Linux 代码（跑原生速度），用户态是不加修改的 aarch64 二进制（跑在模拟器上），中间有真实的页表（真 MMU）**。

这个组合的直接后果是：Alpine、Debian 的软件包原样能跑，`fork`、`mmap`、写时复制、线程、信号的行为和真机一致；而内核路径——恰恰是"系统手感"（进程启动、系统调用、页错误、文件和网络 I/O）的来源——完全运行在 wasm 原生速度上。wasmdroid 则证明了这套东西的承载上限：一个完整的 Android。

另一个值得记住的观点来自评论区：这个演示其实由两层独立的价值构成。wasmdroid 是"惊喜"，unkernel 是"基础设施"。后者提供了 npm 包和 TypeScript SDK，任何人都能把一个 Linux 嵌进自己的网页或 Node 应用里，这部分的生命周期很可能远长于 Android 演示本身。

## 三、技术细节

### 内核侧：Linux 编译成 wasm，配真实 MMU

unkernel 不是 NOMMU 移植。它在 `arch/wasm` 实现了带 **Sv48 页表** 的真实 MMU，所以 `fork`、写时复制、共享内存、线程、信号都是硬件级的语义。文件系统用的是 Linux 自己的 ext4、overlayfs、tmpfs、FUSE、9p；根文件系统是一个 overlay：只读的发行版镜像压底，改动落在可持久化的 ext4 磁盘上。TCP/IP 栈也是内核原生的，带 DHCP 和 DNS。README 甚至声称 cgroups、namespaces、userfaultfd、fanotify、TUN 这些机制齐全到"足以让 systemd 把 Ubuntu 26.10 启动到 multi-user.target"。

### kwemu：嵌进内核的 aarch64 模拟器

用户程序跑在 **kwemu** 上——一个用 Zig 写的 aarch64 CPU，作为库直接链接进内核。它的妙处在于直接走内核自己的页表，内存管理由真实 Linux 代码完成。程序发起系统调用时，kwemu 把控制权交回内核，内核以原生 wasm 代码处理——中间不存在"模拟的陷阱"和"模拟的内核态"。任务切换靠 JSPI（`WebAssembly.Suspending`）实现，让内核拥有可以挂起、恢复的真实栈。

执行分两层：一层是解码成紧凑操作的参考解释器（实测约每秒 2.5~3 亿条 guest 指令），热点代码进入第二层的运行时 JIT——把基本块动态编译成 wasm 模块，且输出与解释器逐位一致，保证行为可预期。支持的指令覆盖 ARMv8.0-A 基础指令加 FP、AdvSIMD，以及 AES、PMULL、SHA1/2/3、CRC32、LSE 原子操作这些扩展，所以 OpenSSL 的硬件加速路径也能跑。

### 性能数字：系统调用接近原生，fork 比"真机"还快

按 unkernel README 披露的基准数据（2026 年 11 月中，Node 环境下测得）：

- `getppid` 约 **170ns**（原生约 110ns，qemu-system 约 1.7µs）；
- 64 字节 `read` 约 **170ns**（原生约 160ns）；
- `fork` + `exit` + `wait` 约 **60µs**——比原生（约 70µs）还快，而 qemu-system 要约 1.2ms；
- Alpine 从 `node` 启动到出现 shell 提示符约 **0.3 秒**，页面只需下载约 10MB，Alpine 跑在 48MiB 的客户机内存里；
- JIT 生效后，shell 循环比纯解释器快 1.6 倍、`sort` 快 2.3 倍；guest 里 OpenSSL 的 AES-128-GCM 约 100MB/s、SHA-256 约 160MB/s。

纯计算仍然明显慢于原生，作者也如实标注了这一点。这套数字的可信之处在于口径完整：原生、qemu-user、qemu-system、unkernel 四条曲线放在一起比，没有只挑对自己有利的对手。

### Android 侧：wasmdroid 做了什么增量

wasmdroid 的仓库给出了 Android 版本的关键工程细节：

- **内核变体**：在 unkernel 的 fork（分支 `wasmdroid/v3`）里给内核加上了 **binder、BPF 和触摸屏**支持——binder 是 Android IPC 的命根子，没有它 AOSP 用户态根本起不来。
- **图形**：Android 用 OpenGL ES 通过 Mesa 的 virgl 驱动画图；virglrenderer 被编译成 WebAssembly，在宿主侧把绘制指令重放到 WebGL2 上。
- **快照恢复**：冷启动一个 Android 大约要一分钟，所以页面直接恢复一张"已经开机"的快照。按下 Start 前先下载快照加上 900MB 系统镜像中被最先读取的部分（合计约 620MB），其余内容在启动后按需流入。所有数据存在浏览器的 **OPFS** 里，SHA-256 校验，二次访问不再下载。
- **多核**：4 或 8 个 CPU（各自跑在一个 Web Worker 里）共享同一份内存。
- **网络**：手机里的网卡通过 **Wisp** 协议（TCP over WebSocket）连到一个小代理，只有通过 Turnstile 人机验证的访客放行；仅限 TCP、仅限 web 端口、无 UDP、每位访客限速约 1MB/s。
- **成本**：标签页大约吃 **3GB 内存**（4 CPU 配置）；整站部署在 Cloudflare Worker + R2 上。作者在评论区透露，最初只是挂在免费套餐上，被 HN 流量冲爆后才升级。

## 四、实践启示

**对普通开发者：现在就能玩，但有门槛。** 硬门槛是 JSPI——WebAssembly 的栈切换提案。unkernel 标注的兼容矩阵是 Chrome/Edge 137+、Firefox 153+、macOS Safari 27+（iOS/iPadOS 27），不支持的浏览器页面会明确告知缺什么。移动端只有 Chrome on Android 能跑 wasmdroid，iPhone/iPad 暂不支持。

**unkernel 本身是拿来就能用的工具，不只是演示。** 几条上手路径：

```bash
# 终端里直接启动一个 Alpine，网络走宿主机 socket
npx unkernel

# 换 Debian 13、挂载目录、端口转发、脚本化输入
npx unkernel --distro debian --mount .:/work --forward 8000:80
npx unkernel --timeout 60 --input '{8}uname -a\n{2}poweroff\n'
```

CLI 的退出码语义化得像为 CI 设计的：0 正常关机、1 挂起或启动失败、124 超时、253 内核恐慌、254 wasm trap。也就是说，"在 CI 里启动一个 Linux、灌入命令、检查退出码"这件事，今天就可以不依赖任何虚拟机完成。嵌入自己应用的路径是 npm 包 `unkernel`（MIT 协议），SDK 支持 OPFS/IndexedDB 持久盘、http(s) range 拉取的磁盘镜像、机器快照的保存与恢复，甚至能从 Node 或页面里加入 tailnet。

**几个评论区内被反复提及的落地场景**：软件保存与复旧——能在一个 URL 里复现历史版本的操作系统，对数字档案工作者价值巨大（HN 用户 markostamcar 明确表达了这层需求，评论区还顺带考古了 aemulator.fun 这个跑老版本 Android 的站点）；跨设备应用测试——有人直言现有云端真机平台"贵得离谱"，这类技术可能催生便宜的替代品；教学与demo——零安装、可分享、可重置。

**对 Web 平台观察者**：这是 JSPI 第一个"不跑不行"的重量级应用案例。一位 Google 的内核/工具链开发者（ndesaulniers）在评论区感叹：KBuild 至今还没有 `ARCH=wasm`，并给 [unkernel 仓库提了 issue #245](https://github.com/pithings/unkernel/issues/245)。上游 Linux 构建体系会不会正式接纳 wasm 作为架构目标，值得持续关注。

## 五、社区讨论与争议

**性能是最大的落差点。** 多位试过的用户反馈一致：内核快得惊人，但整体"慢得像 1999 年"。cchance 的评论概括得最准："amazing that the kernel can work so well, sad that we still can't fully accelerate the app space side"。瓶颈结构其实 README 里写得明白：Android 的用户态是 arm64 代码，走解释器 + JIT；浮点和 AdvSIMD 目前即使在 JIT 化的代码里也走解释器路径，启动阶段这类低频代码也留在解释器上。内核路径的奇迹数字救不了 ART 虚拟机里的应用层。

**GPU 兼容性一片狼藉。** Pixel 10 Pro XL（ARM Mali）直接提示"此设备的 GPU 尚不能运行 wasmdroid"；有人 RTX 5080 笔记本 + Edge 失败，GTX 1650 失败，Apple M1 卡死在开场；Brave 的 Shields 因为改写了浏览器上报的 GPU 信息而触发兼容性提示，关掉也不一定能解决。相对能跑通的是 Firefox（Linux 桌面和 Android 手机上均有成功报告）和部分 Chromium 系浏览器。对一个依赖 WebGL2 重放图形指令的系统来说，GPU 驱动生态成了实际上的准入门槛。

**流量与分发的老问题。** 这是个 1.2GB 级的网页（用户实测体感；README 口径是 900MB 镜像 + 约 620MB 首次下载）。上线第一天就触发了免费额度限制（"wasmdroid is resting until 00:00"），作者紧急升级了 Cloudflare 套餐。由此评论区延伸出一串关于大文件分发的讨论：有人怀念二十五年前 elinks 就有的 torrent 支持，有人推荐 WebTorrent、IPFS，甚至有人提出"insert coin"式的持久化托管付费模型——顺带吐槽 Filecoin "分心去当金融资产了"。这些讨论与项目本身无关，但很真实地折射出单点 CDN 承载病毒式流量的脆弱性。

**一个高质量的悬而未决问题。** lxgr 问：Android 用户态是否也被编译成了 wasm（Dalvik 是解释还是 AOT）？答案藏在 wasmdroid 的 README 里：用户态不编译——LineageOS 24 的 arm64 代码原样跑在 kwemu 模拟器上，靠运行时 JIT 转译成 wasm。这正是它慢的原因，也是它能不改动任何 APK 的原因。

**网络能力的口径混乱值得一提。** README 描述了受限但存在的网络（Wisp 代理、仅 TCP web 端口、限速 1MB/s），但有用户报告站内信息提示无网络、装上 PipePipe（YouTube 第三方客户端）也无法使用。以站方实际状态为准吧——这种"仓库说有、线上说无"的差异在快速迭代的演示项目里很常见。

**彩蛋级验证。** 有人真的在 Android 手机浏览器里打开 wasmdroid 跑起了 Android（套娃成功），还有人在这台"浏览器里的 Android"里加载了正在讨论它的那个 HN 帖子。互联网找到了自己的乐趣。

## 六、总结与观点

我们的判断：**unkernel 是这次事件里真正值得关注的东西，wasmdroid 是它最响亮的一次广告。**

值得认同的是路线本身。"内核编译而非模拟 + 用户态原样运行 + 真 MMU"这个三角组合，在"浏览器里的 Linux"这个纠缠了十年的问题上给出了第一个同时不牺牲正确性和内核路径速度的答案，且基准口径诚实（fork 快过原生的数据敢放出来，纯计算慢于原生也敢写）。npm SDK、CLI、语义化退出码说明作者想交付的是基础设施，不是烟花。

需要保留态度的是 Android 演示本身的实用性：600MB 级下载、3GB 内存占用、糟糕的 GPU 兼容面、残缺的网络和"1999 年式"的应用层速度，让它目前更像技术宣言而非可用产品。想在标签页里日常刷 YouTube 的朋友，短期内还是省省。

后续值得跟踪的三件事：JSPI 在各浏览器的落地节奏（它决定这个方案的受众面）；`ARCH=wasm` 会不会进入上游 KBuild（issue #245 是个观察窗口）；kwemu 的 JIT 对浮点/SIMD 路径的覆盖进度——这一项直接决定 Android 演示能不能从"能跑"进化到"能忍"。

最后附上全部链接：演示站 [wasmdroid.dev](https://wasmdroid.dev/) · [wasmdroid 仓库](https://github.com/Aditya1404Sal/wasmdroid)（MIT） · [unkernel 官网](https://unkernel.dev/) · [unkernel 仓库](https://github.com/pithings/unkernel)（GPL-2.0，JS SDK 为 MIT） · [HN 讨论帖](https://news.ycombinator.com/item?id=50792971)。
