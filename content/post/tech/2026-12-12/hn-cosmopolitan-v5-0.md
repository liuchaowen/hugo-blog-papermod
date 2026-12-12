---
title: "Cosmopolitan v5.0 发布：一个二进制跑遍全平台的 C/C++ 野望，又往前挪了一大步"
date: "2026-12-12T21:00:00+08:00"
description: "Cosmopolitan Libc 发布 v5.0.0：errno 改为常量、TLS 改用函数调用实现、malloc 支持线程扩展、Windows 补齐 fcntl 文件锁与真正的 vfork。本文基于官方 release notes 与 Hacker News 讨论，拆解这次更新到底解决了哪些真问题，以及单文件跨平台分发的现实边界。"
author: "Cheman"
slug: hn-cosmopolitan-v5-0
source_article: https://github.com/jart/cosmopolitan/releases/tag/5.0.0
source_name: "Hacker News"
draft: false
tags: ["Cosmopolitan", "libc", "APE", "跨平台", "C/C++", "Hacker News"]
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

今天在 Hacker News 上看到一个热度很高的帖子：Cosmopolitan Libc 发布了 v5.0.0，拿到 327 分、79 条评论。这个项目一直以"一个二进制同时跑在 Linux、macOS、Windows、多个 BSD 甚至 BIOS 上"闻名，过去常被当成技术奇观；而这次更新没有炫技式的新概念，更多是在补历史欠账。本文基于 <https://github.com/jart/cosmopolitan/releases/tag/5.0.0> 的发布说明与 Hacker News 讨论区的观点整理，所有技术判断都尽量落在可查证的原文之上。

## 一、事件背景

Cosmopolitan Libc 由 Justin Tunney（GitHub 账号 jart）主导，核心理念写在 README 第一段：让 C/C++ 变成"一次构建、到处运行"的语言，像 Java 一样，但不需要解释器，也不需要虚拟机。实现方式是改造现有的 GCC 与 Clang，让它们输出一种被 POSIX 认可的 polyglot（多态）格式，从而在 Linux、macOS、Windows、FreeBSD、OpenBSD 7.3、NetBSD 以及 BIOS 上原生执行。

围绕这套思路，项目衍生出几个关键词：

- **APE（Actually Portable Executable）**：同一个文件既是 Windows 的 PE、也是 Linux 的 ELF、macOS 的 Mach-O，还能当作 BIOS 镜像启动。
- **cosmocc**：项目提供的编译器发行包，把上述能力封装成一条普通的编译命令。
- **redbean**：基于同一套 libc 的单文件 Web 服务器，把"二进制同时还是一个 zip 压缩包"这件事变成了实用功能。

v5.0.0 于 12 月 10 日发布，发布 commit 为 `a520dc7`。按发布说明的说法，这个版本"显著提升了 cosmo 的质量"（elevates the quality of cosmo significantly）。在 Hacker News 的讨论里，不少长期围观者给出的评价是：以前的版本每次都很"大"，而 v5 看起来都是零碎修复，反而说明项目进入了可以放心试用的稳定期。

这种观感上的反差，正好是理解这次更新的入口。

## 二、核心观点拆解

把 release notes 逐条读完，可以把 v5 的主张归纳为五条主线。它们彼此不是孤立的，而是在补齐同一件事：让"跨平台"从 Demo 级能力变成工程级能力。

### 1. 把符号换成常量，语言层的 hack 可以退休

发布说明开篇就承认了一个"历史上最尴尬的怪癖"：Cosmopolitan 过去把 `errno` 的值实现为符号（symbol），而不是常量。原因是它需要在链接期对错误码做特殊处理，符号形式更灵活。但副作用很直接——C/C++ 的 `switch` 语句要求 `case` 标签是常量表达式，符号不是常量，于是项目不得不对 C/C++ 语言本身做扩展，才能让人写 `case EINVAL:`。

v5 把这类值全部改成了真正的常量：错误码（如 `EINVAL`）、`open` 的标志位（如 `O_CREAT`）、信号编号（如 `SIGINT`）都变成编译期常量。对应的语言层改动不再必要，并计划在下一个版本中移除。Hacker News 上有评论直接指出，这是 Rust 支持的一块重要绊脚石——绑定生成器最怕的就是这种"看起来是宏、实际是符号"的定义。

### 2. 分配器走向线程可扩展

第二个重点是内存分配。v5 引入了可随线程数扩展的 `malloc()` 与 `realloc()`，实现依赖两个新部件：可重启序列（restartable sequence）之上的 dlmalloc 包装层，以及跨操作系统抽象出来的 `cosmo_mremap()`。发布说明给出的效果是：在 Linux 上借助 restartable sequences，`malloc()` 的速度可以接近 tcmalloc；大块 `realloc()` 在所有平台上做到零成本；同时新增 `cosmo_shard()` API，让分配器在不同平台共享同一套分片逻辑。

对长期跑多线程服务的 C/C++ 程序来说，这一条比任何"支持新平台"都更实际——分配器是每次跨平台移植最先暴露性能差异的地方。

### 3. TLS 不再靠启动时"变形"

TLS 在这里指 Thread-Local Storage（线程局部存储），不是网络协议。过去为了让 `__thread` 变量在某些系统上工作，Cosmopolitan 需要在程序启动时对二进制做一次"morph"（变形），把它改写成目标平台能接受的样子。这种做法能跑，但启动路径复杂、调试困难，也容易被安全软件盯上。

v5 换了思路：直接改写 GCC/Clang 输出的汇编代码，把 TLS 访问替换成对 libc 的函数调用，由 libc 在运行时以很快的速度取到当前线程的 TLS 值。发布说明把这层包装称为 `tlscc`。代价是多了一次函数调用，收益是启动阶段不再需要修改自身镜像，APE 格式在 BSD 上也能写出定义更清晰的 note。

### 4. Windows 从"能跑"升级为"能当一等公民"

这次更新里，Windows 相关条目密度最高：

- 实现了真正的 `vfork()`，并让 `fork()` 更快；
- 补上了可靠的 `fcntl()` 文件锁——发布说明明确说这是 SQLite 需要的能力；
- 大幅改进路径处理，支持多段符号链接，且普通用户（非管理员）也能用；
- 修复 `poll()`/`select()` 在 64 个以上文件描述符时的行为；
- 支持 `WUNTRACED`、`SIGSTOP`、`SIGCONT`；
- 支持 `RLIMIT_CPU`，修复 `RLIMIT_NOFILE`；
- 新增 `$COSMOSDRIVE` 环境变量，方便使用 Windows 11 的 dev drive。

这些条目单看都很琐碎，合起来却决定了一个现实问题：一个跨平台工具能不能在 Windows 上被当作日常工具，而不是"能启动的演示"。

### 5. 标准库与工具链的补课

其余改动分布在一致性与工具链上：`fscanf()` 的 POSIX 一致性被重写，`open_memstream()` 可用，C11 threads API 补齐，`clock_gettime()` 修正了 BSD 把 monotonic clock 当作 boottime 的怪异行为；编译器升级到 GCC 16.2 与 LLVM 23；新增 `-msysv` 与 `-mtinylinux` 编译选项；x86 镜像基址从 `0x400000` 提高到 `0x4200000`；系统调用包装层做了内存安全处理，非法指针会返回 `EFAULT` 而不是崩溃。

此外还有一些看起来"不属于 libc"的东西：纯 DSP 的音频转 MIDI 工具、`fastzip`、`dedupe`、HACL* 密码学实现、`arc4random()`、f2fs 支持。这些正是评论区吐槽的焦点，后面会展开。

## 三、技术细节

### APE 到底是怎么"一份文件到处跑"的

APE 的本质是一个多态文件：文件头满足 Windows 对 MZ/PE 的识别，中间嵌有 POSIX shell 脚本与 ELF/Mach-O 结构，尾部还可以附加 zip 数据。不同系统各自从自己认识的位置开始解析，于是同一个文件在不同平台上都能被加载。

Linux 上的体验取决于 `binfmt_misc`。README 给出的注册方式是把 `ape` 加载器放到 `/usr/bin`，然后向 `/proc/sys/fs/binfmt_misc/register` 写入两条规则（`MZqFpD` 与 `jartsr` 两种魔数）。注册之后不仅兼容性更好，启动还能快约 400 微秒——这个数字来自 README 原文，不是本文的实测。

v5 在 APE 的"zip 侧面"上又推进了一步。HN 评论区里，该特性的作者亲自留言说明：现在可以直接执行内嵌在二进制自带 zip 文件系统里的程序，这样一个依赖多个外部工具的程序，可以打包成单个二进制分发，不再假设宿主机装了什么。在 Linux 上甚至不需要把文件解压到磁盘，用的是 `memfd`。这解释了发布说明里 `fexecve()` 在 NetBSD/Windows 上的实现、以及 Linux 上优先尝试 `execveat` 的一系列改动——它们是同一条能力链上的环节。

### 分配器：restartable sequence 是什么

restartable sequence（rseq）是 Linux 提供的一种用户态机制：一段临界区如果被信号或调度打断，内核会让它从头重放，而不是留下半完成状态。把它用在分配器的快速路径上，可以在不加锁的前提下安全修改每线程的缓存。Cosmopolitan 的做法是在 dlmalloc 之上包一层 rseq 快速路径，再用 `cosmo_mremap()` 抹平各系统 `mremap` 语义的差异。

这也是为什么发布说明敢用"thread scalable"这个措辞：瓶颈不再是全局锁，而是每个线程自己的分片。对多线程服务来说，扩展性来自"没有共享点"，而不是"锁加得更快"。

### TLS ABI 改动的代价与收益

把 TLS 访问从"编译器直接生成段寄存器/特殊寄存器操作"改成"调用 libc 函数"，本质上是一次 ABI 变更。它带来三个后果：

1. 编译器后端需要配套插件或包装器（即 `tlscc`），这意味着用 cosmocc 之外的工具链编译时，行为可能不一致；
2. 每次 TLS 读写多一层调用，但发布说明强调运行时取值"非常快"，说明实现里做了缓存；
3. 启动时不再需要 morph 二进制，安全软件的误报概率和启动失败率都会下降。

这是一次典型的工程取舍：牺牲一点理论上的最优性能，换取可移植性与可调试性。

### 平台矩阵与体积

README 的兼容性表格给出了最低版本：AMD K8（2003）、Intel Core（2006）、Linux 2.6.18（2007）、Windows 8（2012，Vista/7 由社区分支维护）、macOS 23.1.0+、OpenBSD 7.3、FreeBSD 13、NetBSD 9.2。这个矩阵说明它的"跨平台"不是抽象口号，而是有明确下界的。

体积方面，README 提到使用 `m=tiny` 构建模式可以做出小至 12KB 的二进制；`m=tinylinux` 则会裁掉其他操作系统的支持，让 Cosmopolitan 更接近 Musl Libc 的形态。这两档模式很适合需要极致体积的 CLI 工具。

### 快速上手

README 给的路径很直接：从 `https://cosmo.zip/pub/cosmocc/` 下载 `cosmocc.zip`，解压后即可编译。

```bash
mkdir -p cosmocc
cd cosmocc
wget https://cosmo.zip/pub/cosmocc/cosmocc.zip
unzip cosmocc.zip
```

```c
// hello.c
#include <stdio.h>

int main() {
  printf("hello world\n");
}
```

```bash
cosmocc -o hello hello.c
./hello
```

排查跨平台差异时，APE 运行时自带两个很实用的开关：`./hello --strace` 打印系统调用日志，`./hello --ftrace` 打印更详细的函数调用日志；设置 `KPRINTF_LOG=log` 还能把日志落到文件。对于"在 A 平台正常、B 平台崩"的问题，这比在目标机器上装 gdb 快得多。

如果要编译使用 autotools 的现有项目，README 给出的方式是设置环境变量后走标准流程：

```bash
export CC=x86_64-unknown-cosmo-cc
export CXX=x86_64-unknown-cosmo-c++
./configure --prefix=/opt/cosmos/x86_64
make -j
make install
```

## 四、实践启示

### 它真正适合的场景

从 HN 讨论看，已经有几类用法跑通了：

- **单文件 CLI 与运维工具**：一位用户把 6.4MB 的便携编码助手用 `scp` 丢到任意机器上直接运行，甚至在 512MB 内存的老硬件上工作；另一位用户用 cosmocc 构建了 Haskell 解释器，省掉了整套环境安装。
- **应急替换组件**：有人写了一个只支持 HTTP/1.0、不带 TLS 的静态服务器，用来在 nginx 打补丁的窗口期临时顶班。功能很窄，但"一个文件丢上去就能跑"正好匹配应急场景。
- **复古与受限环境**：能进 BIOS、能在低内存机器上跑，这类需求商业工具基本不覆盖。
- **AI 生成的小工具**：评论区多次提到，既然代码是模型写的，不如直接选一种"到处都能跑"的产物形态，省掉分发环节。

### 它不适合的场景

- 需要丰富动态库生态的桌面应用；
- 依赖移动端签名与沙箱模型的分发（评论区设想过把 APE 伪装成 apk/ipa，但立刻有人指出系统签名与沙箱会在原生代码执行前就拦截）；
- 对 POSIX 边缘语义（locale、线程取消、信号细节）要求严格兼容的软件。

### 给工程团队的五条建议

1. **先做基准，再谈迁移**。ClickHouse 团队的工程师在评论里说得很直白：他们评估过 Cosmopolitan 的字符串函数，结论是在真实数据分布上"还远不理想"，建议项目公开 benchmark。性能敏感型项目应自己压测，而不是相信 release notes 的形容词。
2. **把 `--strace`/`--ftrace` 纳入排障手册**。跨平台问题多数是系统调用语义差异，不是业务逻辑错误。
3. **CI 要按目标平台跑冒烟测试**。"能编译"和"能正确运行"之间隔着信号、文件锁、路径大小写这些坑。
4. **Windows 分发预留误报处理流程**。HN 有用户明确提到，Windows Defender 会把这类自解压/自修改特征的二进制判为病毒，逐个版本申请豁免并不现实。
5. **用 SQLite 的项目重点关注 v5**。可靠的 `fcntl()` 文件锁是数据库在同一文件上安全并发的前提，这一条修好之前，Windows 上的 SQLite 场景基本不可用。

## 五、社区讨论与争议

**支持方的代表性观点**：最常被提起的是"分发成本"。一个文件、不需要运行时、不需要包管理器，对内部工具和临时环境意味着实打实的效率。还有人把 GraalVM Native Image 对 Cosmopolitan 的支持视为潜在变量——如果 JVM 语言能借此恢复"一次构建、到处运行"，故事就不止于 C/C++。关于 Rust，评论认为 errno 常量化扫清了一个关键障碍。

**质疑方主要集中在四点**：

其一，**"非厂商支持的 hack"**。有评论认为，Cosmopolitan 能在各平台工作，靠的是一系列操作系统厂商并不背书的技巧；在 Unix 世界里，系统 libc 才是稳定接口，绕开它意味着每次系统升级都可能踩雷。反方则回应：Linux 的系统调用接口本身是稳定的，"永不破坏用户空间"是内核的承诺，真正的麻烦只出现在桌面应用层。

其二，**性能声明缺少公开数据**。这是 ClickHouse 工程师那条长评的核心。他同时给出了"自带 libc"路线的价值清单：在 CI 里随机化时钟为 Y2038 做准备、删除所有非线程安全函数、随机化用户态文件描述符、审计 `getenv` 调用、去掉 locale、加入 BTI/CFI 加固。这些收益是真实的，但也说明"自带 libc"是一门需要持续投入的生意，不是换个编译器就能拿到。

其三，**"跨平台"的含金量**。有评论指出，只支持 AMD64 与 ARM64 就自称跨平台有些勉强，RISC-V 64 只有零散 PR；对照 NetBSD 支持的平台列表，缺口很明显。README 确实没有把处理器架构放在显眼位置。

其四，**范围蔓延与维护节奏**。libc 里出现音频转 MIDI 工具，让不少人困惑"这为什么属于 libc"；`redbean.dev` 长期未更新、社区频道状态不明，也引发了对单人维护项目可持续性的担忧。评论区还夹杂着对作者个人言行的争议，这部分与代码质量无关，本文不做展开。

一个容易被忽略的细节是：正因为它开始"没什么大新闻"，才值得试用。多位长期关注者的判断是，v5 的变更以修复和小改进为主，说明核心 ABI 已经足够稳定，可以承受真实项目。

## 六、总结与观点

Cosmopolitan v5.0 是一次"还债式"发布：errno 常量化清理了语言层的历史包袱，TLS 方案去掉了启动时变形二进制的黑魔法，`fcntl` 文件锁和真正的 `vfork()` 让 Windows 从"能跑"变成"可用"，分配器的线程扩展性则补上了多线程服务最在意的一块短板。这些改动单条都不惊艳，合起来却把"单文件跨平台"从展示品推向了工程选项。

我认同的部分很明确：**可移植性的价值不在跑分，而在分发与排障成本**。当一个工具可以 `scp` 到任意机器直接运行，且自带 `--strace`/`--ftrace`，它在应急、教学、内部工具这些场景里的优势是碾压性的。

保留的部分同样明确：性能声明需要第三方基准验证；动态库、调试器集成、CI 矩阵仍是生态短板；单维护者项目的长期风险不该被技术热情掩盖。如果你的项目对 POSIX 语义要求严格，或者依赖复杂的原生依赖树，现在还不是迁移的时候。

后续值得关注三件事：Rust 绑定在 errno 常量化之后能否顺利推进、GraalVM Native Image 的对接进展、以及社区呼吁的"可移植共享库格式"会不会落地。如果这三件事有实质突破，Cosmopolitan 的故事就不只是"一个很酷的二进制"，而是 C/C++ 分发方式的一次真实分叉。

项目地址：<https://github.com/jart/cosmopolitan>
