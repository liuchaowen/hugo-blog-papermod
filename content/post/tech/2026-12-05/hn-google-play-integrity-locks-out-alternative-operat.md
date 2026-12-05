---
title: "Google Play Integrity 把第三方操作系统挡在门外：设备认证背后的信任垄断"
date: "2026-12-05T21:00:00+08:00"
description: "Consumer Rights Wiki 一篇条目登上 Hacker News 热榜：Google Play Integrity API 以「设备完整性」之名，把 GrapheneOS、LineageOS 等第三方操作系统挡在银行、政务乃至汽车应用之外。本文拆解其认证机制、真实封锁案例、GrapheneOS 的反驳与社区争议。"
author: "Cheman"
slug: hn-google-play-integrity-locks-out-alternative-operat
source_article: https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems
source_name: "Hacker News"
draft: false
tags: ["Google", "Android", "Play Integrity", "GrapheneOS", "数字权利", "Hacker News"]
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

> 本文基于 [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems)（Consumer Rights Wiki）的解读与延伸，观点归纳自原文及 Hacker News 社区讨论（366 分 / 140 评论，讨论区见 [news.ycombinator.com/item?id=50770970](https://news.ycombinator.com/item?id=50770970)）。

## 一、事件背景

Consumer Rights Wiki（消费者权益维基）新收录的一条目《Google Play Integrity locks out alternative operating systems》近日登上 Hacker News 热榜，拿下 366 分、140 条评论——对一条维基百科式的词条来说，这个热度相当少见，也说明它戳中了一根很敏感的神经：**你自己花钱买的手机，却装不了日常必需的应用。**

条目梳理的时间线并不复杂：

- **2022 年**，Google 宣布弃用 SafetyNet Attestation API，由 Play Integrity API 接任；SafetyNet 已于 2025 年 1 月彻底关停。
- Play Integrity 的判定结果依赖 Google 来认证设备。任何要求 `MEETS_DEVICE_INTEGRITY` 或 `MEETS_STRONG_INTEGRITY` 等级的应用，只可能运行在**Google 允许的操作系统**上；这两个等级也只对 Android 13 及以上的设备开放。
- **2026 年**，多名 GrapheneOS 用户报告：大众汽车（Volkswagen）官方应用不再允许他们控制自己的车。大众客服邮件的回复写得很直白——应用仅支持"操作系统版本受支持的 Android 设备"，不支持"定制 ROM（custom ROM），例如 GrapheneOS、LineageOS"，理由是应用"依赖安全相关的系统组件和经过认证的 Android 标准"。与之相关的另一个变化是大众 Carnet API 的关停：第三方车况数据接入被收编进大众集团的官方应用。
- **政务系统同样在跟进**：欧盟数字身份钱包（EU Digital Identity Wallet）的 Android 应用强制要求 Play Integrity——2025 年 2 月就有用户在其官方 GitHub 仓库提了 issue《Please remove the requirement for Google Play Integrity》，指出这项检查把 LineageOS、GrapheneOS、解锁了 bootloader 的设备以及老旧设备全部挡在自己的数字政府证件之外；2025 年 7 月，欧盟年龄验证应用也因要求"Google 认证的 Android 设备或 iPhone"遭到批评，其开发商 Scytales 回应称该应用是白标（white-label）产品，Play Integrity 只是实现方可选的设备检查之一。

换句话说，这条维基条目记录的不是某个人的抱怨，而是一个正在系统化发生的过程：从银行、政务到汽车，"必须运行 Google 批准的操作系统"正在成为默认门槛。

## 二、核心观点拆解

把原文的论述拆开，大致是四个层次的事实与观点：

**1. "设备完整性"实际是"Google 认证"的别名。** Play Integrity 的三个判定等级里，真正被银行、车企、政务应用普遍要求的是 `MEETS_DEVICE_INTEGRITY` 和 `MEETS_STRONG_INTEGRITY`，而这两个等级的发放权完全在 Google 手里。操作系统是否"完整"，不由设备的实际安全状态决定，而由它是否在 Google 的认证名单里决定。

**2. 排斥已经从假设变成了现实案例。** 大众汽车应用把 GrapheneOS 用户挡在车控功能之外，是最有冲击力的一个：买车时没说要配一部 Google 认证的手机，用几年后 OTA 一升级，车钥匙似的官方 App 就把你拒之门外了。欧盟数字身份钱包和年龄验证应用则说明，这股风气已经蔓延到了"你不装 App 就办不了事"的公共服务领域。

**3. GrapheneOS 的核心反驳：这是商业决定，不是安全决定。** GrapheneOS 的 attestation 兼容性指南指出，应用想支持 GrapheneOS 其实有更好的工具——使用标准 Android 硬件认证 API（hardware attestation），并把 GrapheneOS 官方发布签名密钥加入白名单即可。他们认为这种做法"比 Play Integrity 更强"，因为它可以"把替代操作系统的密钥列入白名单"。至于应用为什么不愿意这么做，GrapheneOS 的原话是：

> "他们不允许它的唯一原因是：我们没有授权 Google 移动服务（GMS），这些应用执行的是 Google 的商业利益，而不是安全。"

2026 年 5 月，Android Authority 报道了同样的立场，并引用 GrapheneOS 的表述："Google 的 Play Integrity API 禁止使用 GrapheneOS，尽管它比 Google 所允许的任何系统都安全得多"；这类检查的目的被描述为"阻止人们使用未经 Apple 或 Google 批准的硬件和软件"。

**4. 替代方案本身也面临"看门人换人"的问题。** 由 Volla Systeme GmbH 主导的 Unified Attestation 自称是"Google Play Integrity 的免费开源替代品"，应用可以把它与 Google 的检查并列运行。但 GrapheneOS 同样反对这一方案——理由是它只是用一个新的厂商管理白名单替换了 Google 的看门人职位，而不是向任何合格加固的系统开放访问。硬件端倒是有一个转机：2026 年 3 月，Motorola 宣布与 GrapheneOS 基金会合作打造一款预装 GrapheneOS 的智能手机，并把部分安全特性带到其他 Motorola 设备上，不过双方都没有给出发布时间。

## 三、技术细节

要理解这场争论为什么在技术社区吵得这么凶，得先看清 Play Integrity 到底"验"的是什么。

### Play Integrity 的工作方式

Play Integrity 的流程是：应用向 Google Play 服务器请求一份完整性判定（integrity verdict），由 Google 综合设备、账号与应用状态给出结论，常见判定标签包括 `MEETS_BASIC_INTEGRITY`、`MEETS_DEVICE_INTEGRITY` 和 `MEETS_STRONG_INTEGRITY`。应用服务端拿到判定后决定放行还是拒绝。前文提到的规律是：`MEETS_DEVICE_INTEGRITY` 与 `MEETS_STRONG_INTEGRITY` 只授予 Google 认证的设备和系统，且仅面向 Android 13 及以上版本。

### 为什么第三方操作系统"永远过不了"

关键在于：判定锚定的不是"这台设备现在是否安全"，而是"这个系统镜像是否出自 Google 认可的供应链"。GrapheneOS、LineageOS 这类第三方系统的签名密钥不在 Google 的白名单里，无论它们把安全做到什么程度，判定结果都不会改变。

这也是 HN 评论区一场经典争论的技术根源。有人打了个比方："这就像 macOS 不能运行 exe 文件，开发者只是选择支持特定操作系统。"立刻有人反驳——两者有本质区别：开发者不给别的系统写支持，别的系统还可以自行补齐（比如 WINE 项目让 Linux 跑起了 exe）；而 Play Integrity 的设计目的，恰恰是**让其他操作系统无法自行添加支持**。exe 不兼容是 ABI 层面的技术鸿沟，Play Integrity 是密码学意义上的门禁：没有 Google 发的"通行证"，任何第三方实现都无法通过验证。正如一位评论者所说，"加密硬件认证和 .exe 文件完全不是一回事，甚至不在同一个量级上"。

### GMS：商业锁的钥匙

第三方系统想进入 Google 的认证生态，理论上有一条路：授权 Google 移动服务（Google Mobile Services，GMS）。但 HN 评论区有人指出，GMS 的授权条款禁止添加某些系统级权限与特性（比如 GrapheneOS 提供的网络与传感器层面的强化控制）。这正是 GrapheneOS 拒绝走这条路的原因——用他们的说法，为了通过 Play Integrity 而削弱自身安全特性，等于本末倒置。

### 更好的工具已经存在

GrapheneOS 强调，Android 标准的硬件认证 API（Key Attestation）信任根在硬件安全芯片里，验证链由设备硬件直接签发，应用可以自行选择信任哪些签名密钥——把 GrapheneOS 官方发布密钥加入白名单即可，不需要经过 Google。在 GrapheneOS 看来，这套机制既给了应用"确认系统真实、未被篡改"的保证，又不需要把信任根外包给 Google。也正因如此，"一台多年不打安全补丁的旧设备可以通过 Play Integrity，一台修补及时、加固远超原厂 Pixel 的第三方系统反而不能"这件事，被 HN 评论区直称为 security theater（安全表演）。

## 四、实践启示

### 对应用开发者：认证等级的选择是一个产品决策，不是勾选项

强制要求 `MEETS_DEVICE_INTEGRITY` 意味着同时把 root 用户、解锁 bootloader 的用户、第三方系统用户全部排除。如果你的威胁模型真的需要防"设备被篡改"，GrapheneOS 给出的路径（标准硬件认证 + 密钥白名单）在技术上更强，也顺手覆盖了愿意为安全投入的高级用户群。如果做不到这么细，至少考虑降级策略：用 `MEETS_BASIC_INTEGRITY` 加服务端风控兜底，而不是一刀切硬拒绝。

### 对政务 / 金融类团队：App-only 就是把用户锁进别人的生态

欧盟数字身份钱包和年龄验证应用的争议是一个预警：公共服务一旦"只做 App"并叠加认证要求，就等于替 Google 和 Apple 完成了用户设备筛选。保留可用的 Web 通道，本质上是在保留用户的退路，也是在保留自己不被单一平台绑架的谈判筹码。大众 Carnet API 关停的案例同样值得企业侧警惕——把第三方数据访问收编进官方应用，再叠加认证门槛，最终伤害的是边缘用户，而边缘用户的投诉最终都会回到品牌自己头上。

### 对普通用户：能做的事比想象中少，但不为零

HN 评论区给出了几条务实的建议：选购设备时把"bootloader 是否可解锁、厂商对第三方系统是否友好"纳入考量（有评论者直接把对解锁不友好的厂商拉入黑名单，转投相对友好的 Motorola）；对确实离不开的银行、政务服务，保留 Web 通道或一台"合规备用机"是无奈但有效的两手准备；遇到封锁时，去官方仓库或社区论坛留下结构化的问题报告——欧盟钱包那个 issue 就是这样诞生的，公共记录是推动改变的第一步。

## 五、社区讨论与争议

这条新闻的评论区之所以精彩，是因为它把一个技术议题逼成了社会议题。几组有代表性的交锋：

**"别把生活全放进手机"被现实反复打脸。** 有人建议"重要的事留到电脑上做"，立刻招来一堆反驳：德国不少银行取消了传统的 TAN 交易确认，必须通过 App 完成；医保实体卡正在被身份 App 取代；巴西的 Santander 更是直接把网银网页版下线了，服务只在 Google Play 和 App Store 的 App 里提供；匈牙利正在把政务服务网站并入 mobile-only 的应用并要求设备认证；荷兰也有银行根本没有网页版。"用电脑"这条退路，正在被服务商一条条拆掉。

**"运营商决定一切"论被当事人否定。** 有评论断言手机 OS 的主流由蜂窝运营商决定，还搬出 Windows Phone 作例子——结果引来一位自称 Windows Phone 项目亲历者的回复：Windows Phone 之死与运营商支持无关，真正的问题是应用生态起不来。这条插话让"谁在决定移动 OS 生态"的讨论回到了更接近事实的层面：是应用，以及控制应用分发与认证的 Google。

**独立认证数据库之争。** 有评论者设想了一个"独立 attestation 数据库"：第三方 ROM 的官方发布密钥由中立机构登记，应用以库的形式接入校验——这会是开源 ROM 阵营的重大胜利。但也有评论指出 GrapheneOS 本身反对这种由任何机构管理的白名单方案，他们更倾向于让每个应用自行决定是否信任其官方签名密钥。这与第二节提到的 Unified Attestation 争议一脉相承：**问题不在"要不要认证"，而在"谁有资格当那个信任根"。**

**政治路线 vs 个人路线。** 一派认为消费者个人行为（换厂商、双机、逆向工程接口）只能影响 0.1% 的用户，厂商和政府不会在乎；只有推动反垄断执法、拆分 Google（以及同样这么做的 Apple）才能改变结构性问题。另一派则用技术手段硬刚——有人坦言会持续逆向这些 App，利用企业内部系统的"组织割裂"寻找防护更松的备用接口。逆向工程建议的合法性与风险在评论区也有争议，属于典型的灰色地带观点。

**悲观预言也有反例。** "终有一天需要绑定实名设备才能上网"的担忧被一些人认为是老生常谈——类似的末日预言在 Slashdot 时代就有；一位评论者举了中国作反例：尽管大多数人生活在微信生态里，开放的个人计算与开放互联网依然存在，"当绝大多数人已经在围墙花园里时，管制者没有动机再往前一步"。

## 六、总结与观点

这条维基条目本身没有立场，但它记录的事实足够有分量：Play Integrity 已经从"反欺诈工具"演变为"操作系统准入牌照"，并且正沿着汽车、银行、政务的路径全面铺开。

我们的判断：

- **GrapheneOS 的反驳在技术上是成立的。** 标准硬件认证加密钥白名单能提供不弱于、甚至强于 Play Integrity 的保证，应用拒绝采用它，主要障碍确实是 GMS 授权所代表的商业利益，而非安全技术本身。Play Integrity 的问题从来不是"认证"这个技术，而是**信任根被单一商业方垄断**——安全与否由竞争者的商业关系决定，这在架构上就埋下了滥用的种子。
- **最值得警惕的不是 Google 做了什么，而是行业正在把它当成默认选项。** 从欧盟数字身份钱包到大众车控，集成方选择 Play Integrity 的理由往往是"省事"，很少有人评估过这对设备多样性意味着什么。等封锁覆盖到足够的日常场景，"换个系统"就不再是个人的自由选择，而是需要付出真实生活代价的对抗。
- **后续值得关注四条线**：欧盟数字身份仓库里那个 remove Play Integrity issue 的走向；DMA 与反垄断诉讼是否会触及设备认证这一层；Motorola 与 GrapheneOS 合作机型的落地情况（以及它能否通过 Play Integrity——这将是检验 Google 态度的试金石）；以及 Unified Attestation 这类替代方案能否获得足够的采用度，又不变成"换一个看门人"。

对开发者而言，这事离我不远：下一次在服务端写下"要求 MEETS_DEVICE_INTEGRITY"之前，值得先问一句——我要防的到底是篡改，还是"不是 Google 亲儿子"。

原文与讨论：

- 原文：[Google Play Integrity locks out alternative operating systems — Consumer Rights Wiki](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems)
- 讨论：[Hacker News — 366 points, 140 comments](https://news.ycombinator.com/item?id=50770970)
- 延伸：[GrapheneOS Attestation Compatibility Guide](https://grapheneos.org/articles/attestation-compatibility-guide)
