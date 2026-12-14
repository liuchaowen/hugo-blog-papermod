---
title: "在一加平板 2 Pro 上跑原生 macOS：把骁龙 8 Elite 变成一台触屏 Mac"
date: "2026-12-15T00:00:00+08:00"
description: "一加平板 2 Pro 移植原生 macOS 的项目解读：不做虚拟化，让 XNU 内核直接驱动 SM8750 硬件，八核全开、支持触屏与压感手写笔，并与 Android、Ubuntu 三系统共存。"
author: "Cheman"
slug: hn-native-macos-on-oneplus-pad-2-pro
source_article: "https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md"
source_name: "Hacker News"
draft: false
tags: ["macOS", "ARM64", "平板", "操作系统移植", "Hacker News", "开源"]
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

本文基于 <https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md> 的解读与延伸，观点归纳自原文及社区讨论。

今天在 Hacker News 上看到一个相当"硬核"的项目：**onepluspad-2pro-macos**（`yzddmr6/onepluspad-2pro-macos`，讨论帖 213 分、97 条评论）。它做的事情一句话就能说完——把 macOS 直接装进一加平板 2 Pro，让 XNU 内核在这台骁龙 8 Elite 的安卓平板上原生运行，而不是跑在虚拟机里。作者的说法很嚣张也很有趣："你的下一台 Mac 不必是 Mac。"

## 一、事件背景

这个项目瞄准的是一加平板 2 Pro（型号 OPD2413，256 GB / 512 GB 存储、12 GB / 16 GB 内存两款）。按 README 的描述，它已经能让设备开机直接进入 macOS 27.3 开发者测试版的桌面，运行 arm64 应用（包括只做了 ad-hoc 签名的应用），八个 CPU 核心全部启用，16 GB 机型可用内存约 14.8 GiB。

它之所以在 HN 上引起讨论，不是因为没有"大新闻"——安卓设备刷 Linux 早就不是新鲜事——而是因为它跨过了一条一般人不觉得能跨过的线：macOS 的授权和二进制都不允许这样用，硬件也不是苹果的，社区却能靠一堆内核补丁把它引导到桌面。更反常识的是，这不是"套壳"：README 明确写着没有虚拟化层（no virtualization layer），是真机原生执行。

项目的热度数据也能说明问题：帖子发出后收敛到 213 分、97 条评论，GitHub 仓库有 29 个 issue、8 个 PR，说明围观者里真的有人动手试。项目当前标为预览版（preview release），版本号 v0.10.1，作者也反复强调"部分功能仍在开发中"。

需要先明确一条边界：仓库里**只有源码，没有可直接下载的镜像**。原因是构建产物里会包含苹果的系统文件，以及 GPL/APSL 链路的代码，分发出去存在法律问题。所以想用的人必须自己在 Linux 主机上从苹果官方获取 Xcode SDK 和 Kernel Debug Kit（KDK），再本地构建系统盘。这条设计贯穿整个项目，后面会反复提到。

## 二、核心观点拆解

把 README 的卖点和逻辑拆开，大致是六层意思。

**第一层：同构红利。** 苹果 2020 年把 Mac 迁到 arm64 之后，macOS 与高通骁龙平台在指令集层面站在了同一片地基上。剩下的不是"翻译指令"，而是"补齐驱动"——XNU 内核本身是开源的（APSL-2.0），只要有人愿意为 SM8750 这颗 SoC 写平台适配、中断控制器、时钟、电源域、显示与输入驱动，理论上就能跑。这跟当年在 Intel PC 上装 macOS 的 Hackintosh 思路同源，但难度不一样：x86 时代是"找兼容的现成硬件"，现在是"在一个没有文档的手机 SoC 上从零写驱动"。

**第二层：原生执行，而非虚拟化。** 作者特意强调没有虚拟化层，八核全开，性能与同一设备上跑 Linux 相当。这一条是整个项目最有分量的地方。如果只是把 macOS 塞进虚拟机，那么 GPU 加速、触屏、手写笔、深度睡眠、充电协议这些都会变成一场灾难——虚拟化能解决"能跑"，但解决不了"好用"。

**第三层：把平板的外设当一等公民。** README 的状态表里，触屏、手写笔、键盘盖、触控板全部是"支持"：13.2 英寸 3.4K 120 Hz 屏幕支持原生多点触控、惯性滚动、捏合缩放、多指手势；拔掉键盘盖且没有外接键盘时自动弹出屏幕键盘，装回去就收起，锁屏和登录窗口也能用；手写笔支持压感和倾斜；键盘盖的键位按 Mac 布局排列（空格两侧都是 Command、外侧是 Option、放大镜键当 fn），触控板支持三指/四指切换桌面与调度中心。换句话说，它不是在平板上"凑合能用 macOS"，而是把平板当成一台带触屏的 MacBook 来对待。

**第四层：一机三系统。** 支持 `macos`、`android-macos`、`linux-macos`、`android-linux-macos` 四种布局，通过双语（EN/ZH）的 UniXNU 触摸启动选择器切换，也可以在 macOS 菜单栏里一键重启进 Ubuntu 或 Android。这一点对开发者很有吸引力：同一块屏幕，需要 macOS 环境时切过去，需要安卓生态时切回来，不用两台设备。

**第五层：合规与法律上的自我约束。** 只发源码、二进制由用户本地构建；系统文件由用户按苹果的软件许可协议自行取得；仓库里不含也不分发苹果二进制。代码许可分层标注：项目原创部分 BSD-2-Clause-Patent，XNU 补丁 APSL-2.0，来自 Linux 的代码 GPL-2.0-only，Mesa/Turnip 补丁 MIT，项目镜像 CC-BY-4.0。这种"把每一层许可写清楚"的做法，在这个灰区项目里算是相当克制。

**第六层：为 AI 编程助手准备的安装契约。** README 里"用 AI agent 安装或升级"是第一顺位的安装方式，给了一段可以直接粘贴的中文提示词，让 agent 先完整读取 `docs/AGENT-INSTALL.md`，逐项确认机型容量、安装还是无损升级、目标系统布局和自定义分区大小，确认后再动手构建刷机。这个细节在 HN 上被单独拎出来讨论，后面细说。

## 三、技术细节

### 启动链：原厂固件一点没动

整个方案最精妙的地方是它没有去动高通的引导链。README 的说明可以画成这样：

```text
XBL → ABL（Gunyah 运行在 EL2）
        └─ boot_a 里的 Stage 0
              ├─ board UEFI
              ├─ UniXNU.efi 启动菜单
              └─ DarwinBoot → EL1 上的 XNU + 原生驱动
```

原厂的 XBL → ABL 引导链，以及运行在 EL2 的 Gunyah hypervisor 保持原样。Stage 0 放在 `boot_a` 分区，负责拉起板级 UEFI 和 UniXNU.efi 菜单，再由 DarwinBoot 把控制权交给跑在 EL1 的 XNU 内核和原生驱动。这个设计的收益是多重的：原厂 bootloader 完好，fastboot 救砖通道一直可用；Android 和 Ubuntu 的引导路径不受破坏，三系统才能共存；升级时只要 Stage 0 或板级 UEFI 有变化，`boot_a` 会被自动无损重挂（re-hooked）。

“不碰原厂引导链”这一点，对刷机失败率极高的设备移植来说，比任何性能指标都重要。README 也提到安装前会把分区表和 boot 分区备份到主机，安装器还有自动回退与续跑（resume）能力。

### 驱动从哪来

README 说驱动"跟随这台设备的主线 Linux 移植 `linux-sm8750`"。这句话信息量很大：SM8750（骁龙 8 Elite）在 Linux 主线里已经有相当多的支持，社区对这颗 SoC 的时钟、电源域、显示控制器、USB、音频等模块早就摸过一遍。项目的做法是复用这套硬件理解，把同一批寄存器语义翻译成 XNU 侧的驱动模型。这比在没有文档的情况下盲猜寄存器要现实得多，也解释了为什么项目能在较短时间里把 Wi-Fi、音频、蓝牙、充电这些"杂项"都填进状态表。

显卡部分，README 的致谢里列出 Mesa（Turnip）和该项目自己的 Mesa/Turnip 补丁。合理推断是图形栈借用了 Mesa 的开源内核态/用户态驱动实现来做 Adreno 830 的硬件加速（这是推断，README 未逐句说明）。可验证的结果是：Adreno 830 提供硬件图形加速，硬件光标、五种 HiDPI 缩放、120 Hz 刷新率都工作。

### 已经跑通的部分

按状态表，几个值得注意的"全绿"项：

- **显示**：120 Hz、硬件光标、五种 HiDPI 缩放、亮度控制、原生自动亮度与四方向自动旋转，触屏坐标跟随旋转。
- **输入**：多点触控、压感与倾斜手写笔、键盘盖按键与触控板手势。
- **网络与音频**：5 GHz WPA2 的 Wi-Fi；六扬声器播放，两个内置麦克风 48 kHz 立体声录音。
- **电源**：电量显示、低电量提醒、断电前自动睡眠；原装 67 W SUPERVOOC 充电器直充，走两个电荷泵；支持 PPS 的 USB PD 充电器，其它 PD/QC 充电器走 9 V；充满即停，充电电压电流随电芯温度调整。README 也如实提醒：电脑 USB 口供电不足，边充边用会掉电。
- **媒体**：VideoToolbox 硬解 H.264、HEVC（8-bit 与 10-bit）、VP9、AV1，最高 4K；硬编 H.264、HEVC 8-bit、HEVC 10-bit Main 10（P010），640×480 到 4K。Safari 默认走硬解，Chrome 159 及之后的 H.264 走硬解，Chrome 158 及更早是软解。
- **账号**：Apple Account 登录、App Store、核心 iCloud 服务（推送通知、日历、查找、iCloud Drive）可用；但需要苹果安全芯片的"高级数据保护"不支持。

### 还差的部分

状态表里的黄色和红色同样清楚了边界：

- 睡眠方面，深度睡眠时芯片核心电源域关闭、显示与链路断电，唤醒后 Wi-Fi 能重连，合盖熄屏；但**只有电源键能唤醒**，系统计划的定时唤醒还不会触发。
- 相机：前后摄可通过 ErhaiCamera 拍照（定焦），**录像不支持**，其它应用也无法访问相机。
- 手写笔：可以写，但 **macOS 下给笔充电不支持**。
- USB-C 外设：外接键盘、鼠标、U 盘、扩展坞（含 5 V OTG 供电和有源扩展坞）可用，但接某些扩展坞或有线键鼠可能触发硬件复位。
- 外部显示输出不支持；在线系统更新不支持；FileVault 不支持；只跑 arm64 应用，x86 应用不行。

### 构建与刷机流程

环境要求写得很直白：一台一加平板 2 Pro（OPD2413，256/512 GB、12/16 GB 内存）、已解锁的 bootloader；一台 **x86_64 的 Linux 主机**（苹果硅 Mac 目前还不能构建系统盘），Docker 至少 8 CPU、75 GiB 空闲工作空间；一个 Apple Account（免费账号即可）用来下载 Xcode SDK 和 KDK；一根 USB-C 数据线。

先把仓库按 release tag 检出（`git clone --branch <release tag>`，dev 分支是开发中的代码，不适合安装），平板进 fastboot 模式连上主机，`DEVICE_SERIAL` 用 `fastboot devices` 看：

```bash
tools/build bundle --inputs /path/to/inputs --output /path/to/build --layout macos --serial DEVICE_SERIAL
```

`--layout` 接受 `macos`、`android-macos`、`linux-macos`、`android-linux-macos` 四种。写盘前先预览，确认无误再加 `--erase-android` 才真正执行：

```bash
python3 tools/install --serial DEVICE_SERIAL --bundle /path/to/build/bundle-macos \
  --layout macos --work /path/to/private-install --erase-android
```

不加 `--erase-android` 时安装器只预览动作、什么都不写——这个设计对"刷砖恐惧症"很友好。首次启动默认进 macOS；多系统布局会显示 UniXNU 菜单，纯 macOS 布局则在开机时按住音量键呼出菜单。默认账号密码在 FAQ 里，首次登录后要改掉。

## 四、实践启示

**给想动手的人：把"预览"当必经步骤。** 安装会抹掉平板上的所有数据（Android、Linux、macOS 一起没），第一件事是备份。真正动手时按 README 的顺序：进 fastboot → 确认序列号 → 构建 bundle → 不带 `--erase-android` 跑一遍看动作 → 加参数执行。README 还提到安装前会备份分区表和 boot 分区到主机，这个备份要留着；要回到原厂 Android 用 `tools/install restore-android`。

**升级和安装走同一个入口。** 后续版本用 `tools/install update`，用户文件和设置保留；如果 Stage 0 或板级 UEFI 变了，`boot_a` 会自动无损重挂。这个"升级不换布局"的设计意味着多系统用户不必每次升级都重新分区。

**对做系统移植的团队：复用主线 Linux 的硬件认知，是最省力的路径。** 这个项目最值得抄的作业不是"怎么给 XNU 写驱动"，而是"驱动信息从哪来"——跟随 `linux-sm8750` 主线移植，把已经验证过的寄存器语义搬到另一个内核。相比之下，Hackintosh 时代那种靠试错找兼容硬件的路子，在手机 SoC 上根本走不通。

**关于 AI 安装契约。** 把安装流程写成 `AGENT-INSTALL.md` 让编程助手去读、去逐项确认参数，是这轮讨论里最有未来感的一点。系统 bring-up 的难点在于参数多、分支多、错一步可能变砖，让 agent 先把机型容量、布局、分区大小这些"不可逆选择"跟人确认清楚，再执行可复现的构建脚本，等于把口头文档变成了可执行的工作流。这个模式对任何"高危、多参数、需要人工确认"的运维流程都适用，不限于刷机。

**适用人群要诚实评估。** 想要一台"便宜的触屏 Mac"的人，得接受几个硬伤：不能外接显示器、不能在线升级系统、不能开 FileVault、摄像头只能拍照不能录像、只有电源键能唤醒、手写笔充不了电。它更像一台"能带出门写代码和写字的实验机"，而不是日常主力机。作者也把计划中的路线图列得很清楚：定时唤醒、外接显示、手写笔充电。

## 五、社区讨论与争议

HN 的 97 条评论里，争论基本围绕三件事：**这事的意义**、**这事的前提**、**macOS 本身值不值得**。

**最集中的感叹是"AI 时代的安装说明变了味"。** 有人注意到 README 里第一顺位的安装方式不是一串 shell 命令，而是一段给 agent 的提示词，感叹"当 GitHub README 上的安装片段不是命令而是一个 agent prompt，真是个奇怪的时代信号"。顺着这条线，另一位评论者问得更技术：这种系统 bring-up 的活儿，AI harness 该怎么搭？显然希望 agent 能在目标硬件上自主测试，但 bring-up 阶段设备随时会挂，怎么闭环？这条问题在讨论区没有得到明确回答，但它指出了这类项目下一阶段的关键——把"可复现构建"再往前推一步，变成"可自动验证"。

**第二类质疑是"为什么要给平板装桌面系统"。** 有人直接问：为什么要在平板上跑桌面 OS？马上有人接：更希望在 OnePlus Pad 2 Pro 上跑原生 Linux。也有人反过来问：为什么不能在 iPad 上跑带完整硬件加速的 Android。还有一个观点认为，这跟人们给电视"去臃肿化"装第三方系统是镜像关系——这次是把"自己爱的操作系统"装进"从未为它设计过的设备"。这类争论没有结论，但反映了一个事实：设备的所有权边界，正在被社区移植项目一点点重新划定。

**第三类是现实门槛。** 有人在美国市场根本找不到这台平板的现货，连带感慨"这项目再好也买不到"；有人说自己连 bootloader 怎么解锁都不知道；也有人对"解锁 bootloader、重新分区、装第三方系统"的风险表示观望。作者在 README 末尾的免责声明里也把风险讲得很直白：数据全丢、变砖、失去保修，后果自负，且不提供售后。

**第四类是对 macOS 本身的争议。** 有评论直言"为什么会有人想把这种对用户不友好的系统装到自己硬件上"，还说它在视觉上（提到 liquid glass）比 Windows 更难看。这条偏情绪化，但它代表了一部分 Linux 社区的态度：技术上惊艳，方向上不认同。也有人半开玩笑地给这类设备取名："Hackintosh + tablet = hackinlet 还是 tabintosh？"

**最后是情绪层面的感慨。** 热评里有一条得到不少共鸣：在"软件随处可跑"的黄金时代反而有点无所适从；过去亲手折腾、修坏东西的过程才是练技术的途径，现在只能旁观。这条评论和项目本身没有技术关系，却解释了为什么这种"明知不实用还要做"的移植项目能持续吸引关注——它的价值一部分在结果，一部分在过程能被看见。

## 六、总结与观点

我的判断是：**这是一个工程意义远大于日用价值的项目，但它的架构选择值得认真学习。**

值得认同的有三点。其一，"不碰原厂引导链"的克制——保留 XBL/ABL 和 Gunyah，把 Stage 0 塞进 `boot_a`，换来救砖通道、三系统共存和无损升级，这是把风险控制写进设计而不是写进文档。其二，驱动来源的务实——跟着 `linux-sm8750` 主线走，等于站在社区已有的硬件认知上，这比"从零逆向"现实得多。其三，法律边界的清晰——只发源码、分层标注许可、系统文件由用户自行获取，让项目在灰区里保持了可辩护的姿态。

需要保留的是那些被"能跑 macOS"这句话掩盖的缺口：外接显示、在线系统更新、FileVault、x86 应用、摄像头录像、手写笔充电、定时唤醒，这些缺失让它离"日常主力"还有相当距离。另外，性能"介于 M2 与 M3 之间"、触屏"目前只有苹果高端 MacBook Pro 才有"这类表述是作者自述，缺少第三方基准验证，阅读时应视为项目方的说法而非结论。

后续值得关注的三个点，作者已经放在路线图里：定时唤醒、外接显示、手写笔充电。如果这三项补齐，这台平板的"可用性"会有质变——尤其是外接显示，它决定了一台"Mac"能不能当工作站用。而对更广的读者来说，这个项目真正的启示或许不在 macOS：**当一个平台的内核、驱动、工具链都开源到一定程度，"能不能跑"的问题就会退化为"愿不愿意写驱动"的问题。** 下一个被这样移植的设备，大概率不会是平板。

项目地址：<https://github.com/yzddmr6/onepluspad-2pro-macos>（安装前请阅读 README 的风险声明与备份要求）
