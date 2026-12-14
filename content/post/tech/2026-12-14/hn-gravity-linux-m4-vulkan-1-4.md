---
title: "Gravity Linux 让 M4 Mac 跑起 Vulkan 1.4：一场用 LLM 加速的逆向工程实验"
date: "2026-12-14T10:05:00+08:00"
description: "Gravity Linux 发布面向 M4 全系 Mac 与 MacBook Neo 的 Alpha 版，带来 Vulkan 1.4、D3D12 与可玩的 3A 游戏，同时把 M5 的逆向工程做完。本文解读它的技术路线、已知缺陷，以及 Hacker News 上关于 AI 辅助逆向工程的激烈争论。"
author: "Cheman"
slug: hn-gravity-linux-m4-vulkan-1-4
source_article: "https://gravitylinux.org/blog/m4-release/"
source_name: "Hacker News"
draft: false
tags: ["Gravity Linux", "Apple Silicon", "Linux", "逆向工程", "Vulkan", "Hacker News"]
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

本文基于 <https://gravitylinux.org/blog/m4-release/> 的解读与延伸，观点归纳自原文及 [Hacker News 讨论](https://news.ycombinator.com/item?id=50880229)。

在 Apple Silicon 上装 Linux，这件事过去几年几乎等同于一个项目名：Asahi Linux。而 2026 年 12 月 13 日，Gravity Linux 发布的一篇进度公告打破了这种默契——它为**全部 M4 级别设备**和 MacBook Neo 放出 Alpha 版，带 Vulkan 1.4、D3D12，能在 M4 Mac mini 上以 1080p 跑出 40–45 帧的《艾尔登法环》，还宣称 M5 的逆向工程已经做完。帖子在 Hacker News 拿到 367 points、169 条评论，但真正让评论区烧起来的不是帧数，而是公告里那句轻描淡写的"我们自己的工程能力加上现代 LLM"。

## 一、事件背景

Gravity Linux 的定位是"Fedora remix"——一个把现代 Linux 桌面带到 Apple Silicon Mac 上的发行版。这次发布覆盖的范围相当大：所有 M4 类设备（MacBook Air、MacBook Pro、Mac mini，以及社区口中的 MacBook Neo）都可以安装，安装方式简单到一行命令：

```bash
curl -fsSL https://install.gravitylinux.org | sh
```

在 macOS 下执行这条命令即可启动安装流程。桌面环境首次提供三选一：KDE（官方称测试最充分）、GNOME、Sway。

公告列出的进展清单本身就很"不克制"：

- **M4 全系 Alpha 支持**，含 MacBook Neo，并支持 USB-C 外接显示器
- **Vulkan 1.4 + D3D12**，官方称大多数现代 3A 游戏"帧率可接受"
- **音频栈整体重写**，新用户态音频守护进程 `beatdropd`
- **安装器从零用 Swift 重写**，GUI 与 TUI 双形态
- **M5 逆向工程全部完成**，包括支持光追与 mesh shading 的 Vulkan 1.4 驱动

对比 Asahi Linux 多年来以"年"为单位的推进节奏，这份公告的时间尺度是"周"。这也是它登上 HN 首页的直接原因：一部分人兴奋，一部分人警惕。

## 二、核心观点拆解

原文没有明说自己的方法论，但通读下来，它其实在主张三件事。

**第一，Linux on Mac 的瓶颈已经从"能不能跑"转移到"体验够不够好"。** 公告的重心不再是"我们点亮了屏幕"，而是外接显示器、音频、安装器、桌面环境选择、Steam 一键安装这些日常细节。作者明确写道，在所有核心团队实际拥有的设备上，"包括显示输出和 Thunderbolt 在内的所有主要功能都能工作并经过测试"。

**第二，逆向工程的成本结构被 LLM 改写了。** 原文那句关键表述是：自己的工程能力结合现代 LLM，让他们"彻底理解了 GPU，从而移除了性能瓶颈"，最终写出一个完全重写的 GPU 内核驱动，性能是"最初发布版本的兩倍以上"。这句话的分量在于，它不是"用 AI 写文档"，而是声称用 AI 加速了对一个闭源 GPU 的行为建模。

**第三，透明度换信任。** 公告用相当长的篇幅列已知缺陷、列出哪些设备被核心团队实测、哪些只有社区实测、哪些完全没测。没测过的设备不是被隐藏，而是被塞进安装器里的 Developer Mode 开关后面。这种"先承认不完美"的姿态，与评论区对"vibe coded 驱动"的普遍不信任形成了一种微妙对冲。

## 三、技术细节

### 3.1 三层翻译栈：Windows 游戏怎么跑到 ARM Mac 上

公告里最有信息量的是那张翻译层表格。一个为 Windows/x86 编译的 3A 游戏，要在 Gravity Linux 上跑起来，需要同时跨越四道鸿沟：

| 层面 | 转换方向 | 解决方案 |
|------|----------|----------|
| 操作系统 / ABI | Windows → Linux | Wine |
| 图形 API | DirectX → Vulkan | DXVK 与 vkd3d-proton |
| CPU 指令集 | x86-64 → ARM64 | FEX |
| 内存页大小 | 4 KB → 16 KB | P3S |

这四层里没有一层是 Gravity 自己发明的。原文脚注坦承：Apple Silicon 上的 3A 游戏方案最早由 Asahi Linux 在 M1/M2 上落地，Gravity 在 M4 与 A18 Pro 上使用的是"修改过的同一套栈"，并相信只要有合适的内核驱动，同一套栈在 M3 上也能工作。这既是致敬，也埋下了评论区最大争议的伏笔。

真正的难点在于叠加开销。四层翻译，每一层都吃性能，而 Apple 还关掉了一个关键开关：原文脚注指出，Apple 禁用了允许开启 TSO（Total Store Order）的系统寄存器，导致 load/store 翻译的代价显著上升。FEX 团队有应对方案，翻译仍然正确，只是比理想状态更慢。作者对动机的猜测是 ARM 的合同要求——保持 ARM 生态一致性、避免碎片化——并明确标注这是"没有确凿证据的推测"。

### 3.2 GPU 驱动：为什么"重写内核驱动"是关键

翻译栈再完美，图形性能最终由 GPU 驱动决定。Apple Silicon 的 GPU 是统一内存架构、TBDR（Tile-Based Deferred Rendering）设计，与桌面 GPU 的 immediately-mode 思路差别很大，且没有任何公开文档。驱动必须靠逆向推断寄存器语义、命令流格式和内存布局。

Gravity 的说法是：借助 profiling 与 LLM 辅助分析，他们重写了 GPU 内核驱动，实测性能翻倍以上。具体数字只有一个可验证的锚点——M4 Mac mini 上《艾尔登法环》1080p 稳定 40–45 fps。这个成绩谈不上惊艳，但考虑到这是四层翻译叠加后的结果，已经足以说明驱动不再是纯粹的瓶颈。

### 3.3 音频：黑盒逆向 + 逐机校准

音频部分大概是全文最能体现"工程洁癖"的段落。`beatdropd` 是一个用户态音频守护进程，通过黑盒方式逆向 macOS 音频栈实现；配套的是重新设计的内核驱动和引导加载器改动。它做的是**按主板、按单机校准**，再走一条完整的 DSP 处理管线，并采用 fail-closed 的安全模型——出问题就静默关闭，而不是把异常数据推给扬声器。

原文作者的评价毫不谦虚："我们相信这是任何 Linux 笔记本上最好的音频栈，没有之一。"

### 3.4 设备支持矩阵与硬边界

公告把设备分成三档，这个划分值得单独拎出来看：

- **核心团队实测**：16 英寸 M4 Max MacBook Pro、13 英寸 M4 MacBook Air、M4 Mac mini、MacBook Neo
- **社区实测**：15 英寸 M4 MacBook Air、M4 Pro Mac mini
- **完全未测**：其余所有设备，包括任何 iMac 和任何 14 英寸 MacBook Pro

未测设备被 Developer Mode 开关挡住，等社区测试足够了再放开。已知缺陷清单也相当具体：指纹识别不可用（M5 Air 上已能用）、MacBook Neo 的 6GHz Wi-Fi 不稳、摄像头噪点偏多、Thunderbolt 4 的 USB 与 PCIe 隧道只在基础版 M4 上可用（显示输出全系可用）、HDR 不可靠（正在重构 DCP 驱动）、功耗略高于 macOS。

### 3.5 M5 / M6：卡在 hardware，不卡在 code

M5 部分是个略带荒诞感的故事：所有逆向工程都做完了，连支持光追和 mesh shading 的 Vulkan 1.4 GPU 驱动都写好了，但发布被"没有硬件"卡住——团队里没人拥有 M5 Pro 或 M5 Max 笔记本，他们不愿意发布一个零硬件验证的版本。13 英寸 M5 MacBook Air 的 Alpha 预计在 macOS 27.3 正式版发布后推出，"可能不到一周"，因为已有镜像在 27.3 beta 上通过了全部集成测试。

公告顺势给出了一个非常直白的募资诉求：大约 1 万美元就能把 M4/M5/M6 全系的体验做扎实；如果能拿到 M5 全系硬件，1–2 周内可以补齐支持。M6 的初步估计是逆向约一周、集成再一到两周——前提同样是先拿到机器。

## 四、实践启示

**想尝鲜的人，先确认自己是不是"已验证设备"。** 如果你手上是 14 英寸 MacBook Pro 或 iMac，即使能通过 Developer Mode 装上，也等于自愿当测试员。公告明确说这些机型的支持是"基于数据外推"，可能存在已验证机型上没有的 bug。

**双系统不是虚拟机，动手前先备份。** 安装脚本从 macOS 侧执行，会改动引导链。虽然 Apple 官方允许第三方操作系统启动，但任何引导层改动都有把自己锁在门外的风险。

**已经在用的用户，升级路径很短：**

```bash
sudo dnf update --refresh
sudo dnf install steam
```

装完 Steam 就能验证 Vulkan 与 DXVK 这条链路是否正常。这是判断一次更新有没有搞坏图形栈最快的方法。

**评估这类项目时，看"未测清单"比看"功能清单"更有价值。** Gravity 的公告之所以可信度较高，恰恰因为它把指纹、HDR、Thunderbolt 隧道这些短板逐条写了出来，而不是笼统地说"基本可用"。

**对做驱动/逆向的团队，这是一个成本结构的信号。** 无论你是否认同其方法，一个极小团队在数月内覆盖 M4 全系 + 完成 M5 逆向，这个速度在 LLM 之前几乎不可想象。它说明"理解闭源硬件行为"这件事的边际成本在快速下降——这会改变哪些项目值得做、哪些只能等大厂施舍的判断。

## 五、社区讨论与争议

169 条评论里，技术讨论只占很小一部分，大部分火力集中在三件事上。

**争议一：标题把 Alpha 藏起来了。** 最高赞的批评来自 LoganDark：文章开头讲"M4 支持"，下一段才说是 Alpha，"把 alpha 提到前面去"。这是个很实在的抱怨——安装命令只有一行，读者很可能在执行完之后才读到限制条款。

**争议二：这算不算"slop"，会不会把生态搞坏。** 评论者 WD-42 直接把这类项目称为 slop，并预言"其中一个（不是 Asahi）会推出把某些 Mac 变砖的代码，最终给 Apple 锁死引导器的借口"。立刻有人反驳：Apple 是**主动**提供了启动第三方操作系统的能力，iPhone 和 iPad 上根本没有这个开关，真想封早就封了。另一位评论者 Zafira 补充，Apple 甚至曾在自己误伤该功能后发布过修复。

**争议三：和 Asahi 的关系，以及 AI 的合法性。** 这是最长的战线。有评论认为 Gravity 本质上是"AI 驱动的 Asahi 分支"：Asahi 已经让 M1/M2 的 GPU 工作得很好，但失去了主要 GPU 开发者，进度放缓；而 Asahi 对 AI 有明确政策，于是出现了路线分裂。

争论焦点之一是"个人分支上的未合并代码"能不能被拿来用。有人指责 Gravity 把 Asahi 开发者个人分支上的半成品喂给 LLM；Gravity 的开发者（账号 ADevWithAnIdea）在评论中否认："我们不是 Asahi 声明所指的那批人，我们非常小心地保留署名，据我所知没有从个人分支拉过代码，而且我们比 Asahi 更早改为 GPL。" 反方则指出，公开仓库里的分支无论是否合并都受其许可证约束，用了就是用了。也有人认为这根本不构成问题："不想让别人用，就别开源。"

更深一层的分歧是 clean-room 逆向工程与 LLM 能否共存。Asahi 的立场（其官网有专门的 LLM 政策）是：一旦模型可能吐出受版权保护的训练数据，clean-room 的法律基础就有被污染的风险。支持者举出 Wine、ReactOS、Haiku 都采取类似立场；反对者则认为这是"听起来比'我不喜欢 AI'更体面的借口"，并反问：如果 LLM 输出算衍生作品，那整个 F/OSS 生态里已经到处是 LLM 代码了。

还有一条容易被忽略的评论，来自 bigyabai，它绕开了道德争论，讲的是工程债：Asahi 的价值在于把改动持续上游进 Linux 内核，下游项目最终都能受益；而 fork 别人的半成品再改，等于把自己绑在一个不稳定的依赖上，最终用户拿到的是"未完成、不可维护、几乎无法上游"的代码。这条批评其实最难反驳，因为 Gravity 自己在公告里也承认："把支持上游化是我们项目的核心目标，而迄今为止我们在这方面做得不够。"

顺带一提，评论区不少人已经在日常使用竞品 Aurora Silicon。一位用户称其在 M1、M4、M5 Max 上都工作良好，支持深度睡眠、Thunderbolt、Touch ID，16 英寸机型亮屏待机实测 21.9 小时。这类一手反馈比任何公告都更有说服力，也说明"Linux on Apple Silicon"已经从单一项目变成了一个小型赛道。

## 六、总结与观点

Gravity Linux 这次发布的实质，不是"又一个 Linux 发行版"，而是一次关于**逆向工程方法论**的公开实验：把 LLM 放进最硬核的驱动开发流程里，看能不能把原本以年计的工作压缩到以周计。从公告给出的证据看，至少在 M4 这一代，他们拿出了可运行、可游玩、有明确缺陷清单的东西。

值得认同的部分很具体：设备分级与 Developer Mode 门控是负责任的做法；把未测机型和已知缺陷写在公告里，比藏着掖着强；一行安装命令 + `dnf install steam` 的路径，把体验门槛降到了普通用户能接受的程度。

需要保留的部分同样具体：性能数字只有《艾尔登法环》一个锚点，缺少横向对比；"音频栈最好"是自我评价；功耗仍高于 macOS；而上游化这个最关键的长期指标，官方自己承认没做到。没有上游，代码就难逃"分支即孤岛"的命运。

后续值得盯的三件事：13 英寸 M5 MacBook Air 的 Alpha 是否真能随 macOS 27.3 落地；拿到硬件后 M5 Pro/Max 的支持能否如约在 1–2 周内补齐；以及最关键的——他们承诺的上游化，会不会真的开始向内核提交补丁。如果第三件事发生，这场实验的意义会远超"Mac 上能打游戏"。

项目与原文：<https://gravitylinux.org/blog/m4-release/>
