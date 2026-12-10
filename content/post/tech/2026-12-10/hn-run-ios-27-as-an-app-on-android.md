---
title: "把 iOS 27 塞进 Android 应用：iDroid 用 ikernel 冒充 XNU 的硬核实验"
date: "2026-12-10T19:00:00+08:00"
description: "iDroid 在普通 Android 应用里原生运行未修改的 iOS 27 用户态：不模拟 CPU、不用 hypervisor、不需要 root，而是用一个小程序 ikernel 顶替 XNU 内核，把 svc 指令逐条接下来。本文拆解它的实现原理、上手门槛与社区争议。"
author: "Cheman"
slug: hn-run-ios-27-as-an-app-on-android
source_article: "https://github.com/tiann/iDroid"
source_name: "Hacker News"
draft: false
tags: ["iDroid", "iOS", "Android", "系统内核", "Hacker News"]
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

本文基于 <https://github.com/tiann/iDroid> 的解读与延伸，观点归纳自项目 README 及 Hacker News 讨论区（[讨论帖](https://news.ycombinator.com/item?id=50833569)）。

今天在 Hacker News 上刷到一个很难忽略的项目：**iDroid**（`tiann/iDroid`），一句话介绍是「Open an app. You're in iOS.」——打开一个 Android 应用，你就进了 iOS。它不是投屏、不是云手机、也不是把 iPhone 界面画出来的皮肤，而是把 iOS 27.2.1 固件的用户态真的跑在 Android 手机的 arm64 CPU 上，一路跑到 SpringBoard 和主屏幕。

帖子拿到 298 分、113 条评论，争议和技术讨论都很密集。有人说这是「操作系统不可能做成 App」的反例，有人第一反应是查它有没有 AI 代写，也有人装完发现 bug 一堆。但不管立场如何，这个项目在系统层做的事情确实值得拆开看看。

## 一、事件背景

iDroid 由 GitHub 用户 `tiann` 开源，采用 GPL-3.0 许可。仓库当前约 3.2k star、450 fork、108 次提交、35 个 open issue 和 16 个 open PR，README 开头就写明 **Work in progress**——这是一个仍在推进中的实验，而不是成熟产品。项目还带了一个官网 `idroid.run`。

它瞄准的目标非常具体：在**未修改**的 iOS 固件上运行用户态。README 列出的范围是 launchd、大约两百个守护进程（daemon）、backboardd 和 SpringBoard，一直走到 Home Screen。固件版本锁定为 iOS 27.2.1（build `24B156`），对应设备标识 `iPhone14,7`。

真正让它出圈的是实现路线。通常要在非苹果硬件上跑 iOS，选项无非几种：CPU 指令级模拟（慢）、虚拟机 + 半虚拟化（要 hypervisor 权限）、或者改固件（越狱 / 补丁）。iDroid 三者都不是：

- **没有 CPU 模拟**：iOS 的代码就在 Android 设备的 arm64 核心上原生执行；
- **没有 hypervisor**：它只是一个普通 Android 应用，不需要 root；
- **没有改固件**：跑的是苹果原版 IPSW 里的东西。

替代方案是项目自己写的一个小程序 **ikernel**，由它来「扮演 XNU」——也就是 iOS 的内核。所有 iOS 进程发出的内核请求，都被 ikernel 接住并代答。

这里有个容易被忽略的前提：iDroid 应用本身**不包含任何苹果软件**。固件是 App 启动后从苹果的服务器上下载的，用的是苹果自己的 IPSW 分发链路。这也意味着，使用时是否符合苹果的软件许可，责任在用户。

## 二、核心观点拆解

把 README 和讨论放在一起看，这个项目的核心思路可以拆成五条。

**第一，把「内核」和「内核接口」分开。** iDroid 不试图复刻 XNU 的全部实现，它只保证一件事：iOS 用户态发出的每一个内核请求，都能得到一个语义正确的回答。至于回答是查表、是转发、还是在软件里现算，用户态并不关心。这就是为什么一个「小」程序可以顶替一个完整内核——它实现的是 ABI，不是内核的全部功能。

**第二，用 Linux 进程承载 iOS 进程。** 每个 iOS 进程在宿主机上都是一个真实的 Linux 进程，通过 `fork` 创建，拥有自己的 uid，跑在 Android 应用自己的沙箱里。它们共享的内核状态——端口、消息、进程表——放在一块共享内存 arena 里。这个设计把「调度、内存映射、信号」这些脏活交给了 Linux，ikernel 只处理 Darwin 语义的翻译。

**第三，硬件是「描述」出来的，不是「模拟」出来的。** 这句话是 README 里最有信息量的表述之一。iDroid 不模拟一颗 A16 芯片的寄存器行为，而是把 Android 手机真实的设备树读出来，据此构建 IOKit registry。屏幕变成一个 framebuffer 服务，由 Core Animation 的软件渲染器往上画；触摸和侧键变成 HID 事件服务；扬声器则是塞进 iOS 音频服务里的一个第三方驱动。设备「长什么样」，由描述决定；设备「怎么动」，由宿主真实硬件完成。

**第四，Android 应用就是整台手机。** ikernel 以 native library 的形式打包在 APK 里，固件放在应用的数据目录，App 一打开就启动 launchd，然后把画面显示出来、把声音放出来。所有 iOS 进程都是这个 App 进程的子进程——这也解释了为什么它不需要 root：它从头到尾都活在自己的沙箱里。

**第五，这是一个 demo，不是产品。** README 没有回避这一点，社区里实测的人也印证了：能开机、能进主屏，但相机、Wi-Fi、部分手势都还不工作。

## 三、技术细节

### 整体结构

把 README 的描述画成一条链路，大致是这样：

```text
┌─────────────────────────────────────────────────┐
│ Android App (dev.idroid.panel, Java)            │
│  ├─ libikernel.so  (C++20, static, arm64)       │
│  ├─ files/firmware/  (dtree + System + cryptex) │
│  └─ SurfaceView / AudioTrack                    │
└───────────────┬─────────────────────────────────┘
                │ fork + seccomp + shared arena
┌───────────────▼─────────────────────────────────┐
│ Linux 进程（每个 iOS 进程一个）                  │
│  launchd → ~200 daemons → backboardd → SpringBoard│
└─────────────────────────────────────────────────┘
```

### 关键机制一：用 seccomp 接住每一条 `svc`

这是整个项目最巧的一处。iOS 用户态通过 `svc #0x80` 指令进入内核。iDroid 给 guest 进程装上 seccomp 过滤器，**按指令地址**匹配这条 `svc`，命中就抛出 `SIGSYS`，由 ikernel 的信号处理路径接管，再根据寄存器状态分派到对应的实现：BSD 系统调用、Mach trap、Mach IPC（端口、权限、消息、发给内核对象的 MIG 请求）、kqueue/kevent、pthread workqueue、IOKit。

Hacker News 上有人（`apllsjm`）专门点出了这个设计的运气成分：XNU 用了一个独立的 SVC 号，天然会触发 `SIGSYS`，而且和 Android 应用沙箱允许的系统调用不重叠，所以这套「指令级拦截」才能干净地成立。换句话说，这不是一个通用技巧，而是踩中了两个平台 ABI 的一个空隙。

### 关键机制二：预先把 dyld shared cache 改造成「能跑的样子」

iOS 的共享缓存是为苹果自家内核和 arm64e 指针认证准备的，直接拿到 Android 上跑会处处碰壁。iDroid 的做法是在启动前做一次离线准备（`fwprep cache`）：

- 把缓存重定位到 slide 0；
- 重写所有读取线程指针（thread pointer）的指令；
- 关掉 arm64e 的指针认证密钥，让签名指针退化成普通指针；
- 对不支持 RCpc 的处理器，把 LDAPR 改写成 LDAR；
- 对不支持 JSCVT 等特性的指令做等价替换。

这解释了一个看似矛盾的要求列表：README 说 **RCpc、JSCVT、Armv8.3 指针认证都不是必需的**，因为缓存已经被改写过了；但如果处理器缺少这些能力，ikernel 还要在 trap 里用软件补完剩下的语义（README 标注为 experimental）。同理，设备树到 IOKit registry 的转换（`fwprep registry`）也是一次性离线完成的。

### 关键机制三：画面和声音怎么出来

显示走的是 `kernel/hostlink.h` 定义的「面板链路」：backboardd 拥有的 framebuffer 在 `127.0.0.1:27042` 上开一个 TCP socket，画面变化时把帧发出去（最高 30 帧/秒），同时接收触摸和按键事件。Android App 只是其中一个客户端，开发机上的 `tools/panel.py` 是另一个，而且支持多客户端同时连。README 也老实写了坑：如果客户端在 backboardd 起来之前就连（启动大约二十秒时），会连不上并卡住。

声音是第二条链路，端口 `27043`。iOS 音频服务把一个名为 `Speaker` 的 AudioServerPlugIn 当作第三方驱动加载，驱动把每个周期的混音结果写进 `/dev/idroid-audio`，ikernel 再转给链路客户端，格式是 48 kHz、16-bit 立体声，只在有声音时传输。驱动之上的一切——音频会话、路由、音量、混音——都还是固件自己的代码。

想要 GPU 加速则是另一条路：iOS 的 Metal 经过 `reims-vgpu` 翻译到 Vulkan，帧不经过拷贝直接上屏。这需要额外拉取并打补丁的源码（`scripts/gpu-sources.sh`、`scripts/build-gpu.sh`），不支持的话就退回 CPU 软件渲染。

### 关键机制四：启动与固件准备

首次使用的流程比一般 App 复杂得多。`SetupActivity` 会先检查处理器、内核版本、内存和剩余存储，探测 GPU；然后要求用户解除 Android 对「子进程数量」的限制（phantom process，默认 32 个，而一次启动有几百个进程），并允许后台运行。

接下来下载固件的三个成员——设备树、System 卷、OS cryptex，合计约 11 GB——通过 HTTP range 断点续传，并用压缩包里的 CRC 校验。真正的准备工作由 Go 写的 `tools/fwprep` 完成（打包成 `libfwprep.so`）：它直接从 AEA 归档里读出 APFS 镜像（密钥就在苹果放在 URL 里的那一段），解包 System 卷和 OS cryptex，准备共享缓存，写 IOKit registry，再生成 Data 卷。README 说这在手机上大约两分钟。

第一次启动一个新 Data 卷，等同于手机恢复出厂后的首次开机，会在苹果 logo 和进度条上停留数分钟；之后的启动不到一分钟就能进主屏。没有锁屏（锁屏交给 Android 自己），屏幕常亮，侧键不锁屏。App 退到后台 iOS 继续跑，强行停止才会结束。

## 四、实践启示

### 门槛先摆在前面

| 项目 | 要求 |
|------|------|
| CPU | arm64，支持 LSE 原子指令 |
| 内核 | Linux 5.13 及以上（无指针认证的处理器可 5.10） |
| 内存 | 8 GB |
| 存储 | 50 GB 空闲 |
| 固件 | iOS 27.2.1 (24B156)，iPhone14,7 |
| 权限 | 不需要 root，但需放开子进程数和后台运行 |

50 GB 这一条在讨论区直接劝退了一批人（`ThrowawayTestr`）。不过有人（`normcu`）指出，大部分空间是解包 IPSW 和缓存编译产物用的，装完之后删掉原始固件归档能回收不少。这个说法与 README 里「首次准备约 11 GB 下载 + 解包」的描述方向一致，但具体能省多少取决于设备，建议自己看存储占用再决定。

### 从源码构建

README 给出的构建入口是一组脚本，需要 macOS + Xcode（因为有一部分代码要用 iOS SDK 编译）、Android SDK（platform 36、build-tools）、NDK 29、CMake、Ninja、JDK、Go 和 Python 3：

```bash
scripts/build.sh           # ikernel -> build/android/ikernel
scripts/build-audio.sh     # the speaker's driver -> build/guest-audio
scripts/build-dns.sh       # DNS for Network.framework -> build/guest-dns
scripts/build-installer.sh # the IPA installer -> build/guest-installer
scripts/build-apk.sh       # the Android app -> build/apk/idroid.apk
```

`build-apk.sh` 还会顺带用 Go 构建 Android 版的 `tools/fwprep`，并把其余产物打包进去；缺哪个部件，它会告诉你 App 会少什么功能。想开 GPU 渲染，得先跑 `scripts/gpu-sources.sh` 和 `scripts/build-gpu.sh`。

普通用户其实不必编译，直接下 Releases 里的 `iDroid-*.apk`（默认带硬件渲染）安装即可。

### 调试与实验用法

项目的脚本体系对研究用途很友好。`scripts/boot.sh` 可以以 adb shell 用户身份在 App 之外启动同一套系统，日志更好拿，也能传任意 ikernel 选项：

| 选项 | 作用 |
|------|------|
| `--log trap,missing,load,vm,path,enter,caller,frames` | 按类别打开跟踪：trap、未实现调用、镜像、内存、路径、调用栈、帧 |
| `--only PROG,…` | 只跟踪指定程序 |
| `--guest-env K=V` | 给被跟踪程序加环境变量（`OS_ACTIVITY_DT_MODE=1` 可把 os_log 送到 stderr） |
| `--probe ADDR[:HITS[:REG:OFF]]` | 在 guest 地址上打印寄存器 |
| `--poke ADDR=INSN` | 直接改写一条指令 |
| `--scratch DIR` | 给本次运行单独的 arena，便于在已启动的系统旁边再跑一个 guest |
| `--refresh HZ` | 面板刷新率，默认 60 |

这些选项在 App 内则写进 `files/ikernel.args`，一行一个；如果 `files/ikernel.run` 里指定了程序，就会替代 launchd 启动。

### 适合谁，不适合谁

**适合**：想验证多平台应用在 iOS 上行为的前端/客户端团队（讨论区里 `andunie`、`codensolder`、`privacyishuman` 都提到了这个诉求）、做 Darwin 用户态与 Mach IPC 教学的研究者、想观察真实 iOS 守护进程启动序列的安全分析人员。

**不适合**：想拿它当日常第二台手机的人。相机不工作、Wi-Fi 连不上、部分手势被 Android 吃掉，这些在实测反馈里都出现了。它离「可用」还有明显距离。

还有一条硬限制值得单独说：**只有未加密的 IPA 能装**。App Store 下载的包是加密的，自己构建的包不是——所以「在 Android 上跑 iOS 版 App」这件事，目前只对开发者自己的产物成立。

### 可以借鉴的三个工程思路

1. **把兼容层做成 ABI 层，而不是模拟器。** 只要接口语义对，实现可以完全不同。这对做跨平台运行时、老系统兼容层都有参考价值。
2. **离线预处理换运行时性能。** 共享缓存改写、设备树转 registry 都放在安装阶段做一次，启动时就只剩映射和跳转。
3. **用真实硬件替代模拟硬件。** 屏幕、触摸、音频都映射到宿主真实设备，只有「描述」是虚拟的。这比全模拟便宜得多，也更接近可用。

## 五、社区讨论与争议

Hacker News 的 113 条评论大致分成四类。

**第一类：这代码是谁写的。** 最高赞评论（`ideasphere`）是「No Claude in contributors, now I'm really interested!」——半开玩笑，但点出了当下开源社区的普遍敏感。下面立刻有人反驳（`tornikeo`、`jbird99`），认为现在有野心的大项目基本都离不开 AI，而且「让模型不要在 commit 里署名」也很容易。还有人（`colesantiago`、`Narushia`）从 README 和官网文案的行文风格推断这是 AI 辅助产物，并翻出作者另一个项目作为佐证。这场争论没有结论，也不影响技术判断——但它确实反映了一个变化：**读者开始把「是否 AI 生成」当作评估项目可信度的前置信号**。

**第二类：实测体验。** `mfkp` 的反馈最有价值：确实能跑起来 iOS，但 bug 很多，滑动手势不工作导致无法从应用返回（手势被 Android 抢走了），相机不工作，Wi-Fi 连不上，「适合演示，但按现在的形态谈不上可用」。`MinimalAction` 在 Pixel 上遇到两个问题：开了开发者选项但 App 没识别到，以及该机型 GPU 表现太差。这些和 README 自己列出的已知限制基本对得上。

**第三类：法律与衍生风险。** 有人问 iOS 的许可是否限制只能在 iPhone 上运行（`harrouet`）；有人担心这会催生一批「 counterfeit iPhone」（`lgleim`）；也有人畅想会不会有人把 Android 做成薄薄的 runtime，上面套一层 iOS 克隆去卖（`christkv`）。README 的立场很明确：App 不含苹果代码，固件从苹果服务器下载，**遵守苹果许可的责任在用户**。这句话既是免责，也是这个项目始终绕不开的灰色地带。

**第四类：老话题——iOS 的隐藏手势。** 由「手势被 Android 吃掉」引申出去，评论区跑出了一大段关于返回手势的讨论。核心抱怨是 iOS 大量操作依赖不可见手势，缺乏可发现性（`matsemann`、`asgraham`），而 Android 的通用返回在一致性上更好（`Aozora7`、`jeswin`）。这段讨论看似跑题，其实点中了 iDroid 的一个现实难题：**当宿主系统自己也要用手势时，两套手势语义很难和平共处**。

另外还有两条值得记下的技术旁证：`rock_artist` 列举了此前一堆基于 XNU 源码或用户态的项目（Apple TV 跑在小米盒子上、watchOS 跑在老 iPad nano 上、macOS 跑在 Linux 用户态 `xnulinux`），说明「把苹果系统搬到别处」是一条有传承的路线；`apllsjm` 则从内核角度确认了 seccomp 拦截 `svc` 的巧思。反面声音也有，比如 `shubh23456` 直接说「操作系统永远不可能是一个 App」——从目前的能力边界看，这句话有一半是对的：iDroid 跑的是用户态，内核是假的，硬件是借的。

## 六、总结与观点

iDroid 最值得看的地方，不是「Android 上能开 iOS」这个噱头，而是它给出的那条路线：**不模拟、不虚拟化、不越狱，用一个 ABI 兼容层顶替内核，让原版用户态在真实 CPU 上跑起来**。为此它要解决共享缓存改写、指针认证关闭、指令级系统调用拦截、设备树到 IOKit 的映射、显示与音频链路这一整套问题，工程量不小，思路却很克制。

我的判断是：**工程价值远大于实用价值**。现在它是一个出色的技术演示和研究平台，不是能日常使用的系统。相机、Wi-Fi、手势冲突、只支持未加密 IPA，这几条任何一条都足以把它挡在「可用」之外。而苹果的许可问题，注定它只能停留在个人实验的范畴。

但作为学习材料，它很值得读。尤其推荐看三个地方：`kernel/trap.cpp` 与 `kernel/entry.S` 的 trap 分派、`tools/fwprep/cache.go` 里对共享缓存的补丁表、以及 `kernel/hostlink.h` 这条把 framebuffer 变成 socket 的极简链路。如果你在做跨平台运行时、兼容层或者嵌入式虚拟化，这些设计比最终产品更有参考价值。

后续值得关注的是 GPU 路径（Metal → Vulkan）能不能稳定下来，以及网络栈什么时候补上 IPv6 和入站监听——这两块决定它能不能从「能开机」走到「能演示应用」。

项目地址：<https://github.com/tiann/iDroid>
