---
title: "校验和赢了：2026 年末六大文件系统的完整性实测意味着什么"
date: "2026-12-15T11:00:00+08:00"
description: "一篇 Hacker News 高赞文章用真实硬件数据回答了文件系统领域最老的问题：静默数据损坏到底有没有人管。Btrfs、bcachefs、OpenZFS 全部守住了文件，XFS 与 ext4 在普通 md/LVM RAID 上每次都交出坏数据。本文拆解这份基准测试的方法、结论、代价与社区争议。"
author: "Cheman"
slug: hn-checksums-won-filesystems-late-2026
source_article: "https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/"
source_name: "Hacker News"
draft: false
tags: ["文件系统", "Btrfs", "ZFS", "bcachefs", "数据完整性", "Hacker News"]
categories: ["技术", "存储"]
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

今天在 Hacker News 上看到一个很有意思的讨论：**Checksums Won: Btrfs, Bcachefs, OpenZFS, XFS, NTFS and ReFS in Late 2026**（139 分、141 条评论）。它不讲谁跑分高，而是用真实硬件的数据回答了一个被速度叙事压了二十年的问题：当磁盘开始悄悄返回垃圾时，你的文件系统会不会告诉你？本文基于 [原文](https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/) 的解读与延伸，观点归纳自原文及[社区讨论](https://news.ycombinator.com/item?id=50880582)。

## 一、事件背景

过去二十年里，文件系统的争论几乎都是速度比赛：挑一个 benchmark，用默认参数对单块盘跑一轮 fio，然后宣布冠军。原文作者认为这种框架从一开始就有点不诚实——现代文件系统真正为之设计的能力，也就是「在数据出错时告诉你真相」，从来不会出现在那些图表里。

Bartosz Fenski 维护的 `modern-fs-benchmark` 试图改掉这一点。它测的不是单盘顺序吞吐，而是 copy-on-write 文件系统被真正部署时会遇到的东西：冗余布局、快照老化、压缩、reflink、fsync 尾延迟、掉盘后的重建、写满的卷，以及最关键的——磁盘静默返回错误数据时的表现。数据来源包括 GitHub 托管虚拟机上的 618 次 CI 运行，以及三套真实硬件、每套跑三轮的结果。

这篇文章发布于 2026 年 9 月 25 日，恰好赶上一个异常热闹的存储年份：

- **bcachefs** 在 6.18 退出主线内核，改为 DKMS 模块分发，并在 6 月摘掉了实验性标签；
- **Btrfs** 把 Linux 7.2 和 7.3 的精力全花在批评者要求多年的性能改进上；
- **OpenZFS 2.4** 支持把 intent log 放到 special vdev，并引入默认配额，AnyRAID 计划在 2.5；
- **XFS** 获得了一个自主自愈的守护进程 `xfs_healer`；
- **Linux 的新 NTFS 驱动**被 Linus Torvalds 称为「ntfs 复活」；
- **微软**终于允许 Windows Server 从 ReFS 启动，虽然只是预览。

在这个背景下，原文给出的结论只有一句话：**checksum 赢了**。在基准测试的机械硬盘阵列上，每一个带校验和的文件系统在注入静默损坏后都保住了测试文件；而 XFS 和 ext4 跑在普通 md/LVM RAID 上时，每次都把损坏的数据原样交回，退出码还是 0。

## 二、核心观点拆解

### 1. 静默损坏才是主线，不是边角料

原文最硬的一组数据是「注入损坏后文件是否完好」。带校验和的布局在每套硬件上都是 3/3 通过，CI 里累积 50/50 通过。XFS 和 ext4 在普通 md/LVM RAID 上，3 次 HDD 运行全部交出坏数据且不报错，CI 中 XFS on LVM 的成绩是 0/50。

用作者的话说，没有校验和却通过测试只能是「运气」（仪表盘上标为 UNPROVEN），不是修复。这一条把讨论从「性能取舍」拉回了「你要不要知道自己丢数据」。

### 2. 「校验和税」大多是伪命题

很多人反对校验和文件系统的理由是开销。但在这份数据里，机械盘上 ZFS 和 bcachefs 的 fsync 随机写分别是 XFS 与 Btrfs 的 3 到 13 倍。也就是说，在随机同步写这个维度上，带校验和的日志式设计反而更快，原因是它们本来就像日志一样落盘。

真正的代价出现在别处：小文件覆盖、快照密集场景下的调参陷阱、重建之外的运维复杂度。

### 3. 代价集中在「边缘」，但边缘很多

原文并不粉饰。ZFS 默认 128K recordsize，在快照累积到 10 个之后写入速度掉 30%~43%；覆盖一个刚做过块克隆的文件，HDD 阵列上慢 16~28 倍，混合池上慢 87 倍。切成 8K 能修好老化问题，但 NVMe 顺序读从 5032 MiB/s 掉到 857 MiB/s。bcachefs 删除 500 个快照在 NVMe 上要 20 秒、HDD 上要两分半，而 Btrfs 是 0.09 秒。这些都是真实的运维账单。

### 4. 榜单不能当判决书

原文专门警告：不要把仪表盘的 CI 排名当结论。共享虚拟机上的 loop 设备会重排结果，ZFS mirror 在 CI 里只有 69 分，真实硬件上是 122~139 分。测试规模也偏小——16 GiB 分区、2 GiB 工作集、每套硬件只跑三次，20%~30% 以内的差异应当视为噪声。

### 5. 没有全能冠军，只有按场景选型

作者的最终推荐是分场景的：HDD NAS/服务器选 OpenZFS（并调 recordsize、给同步写加重负载配 special vdev）；Linux 桌面与根文件系统选 Btrfs；愿意折腾的分层盘用 bcachefs 加备份，或用 ZFS 加 special vdev；数据库与极限 NVMe 吞吐选 XFS，并由应用层或复制层负责完整性；Windows 客户端与 U 盘用 NTFS；Windows Server 的 VM 与备份用 ReFS 加 Storage Spaces。

## 三、技术细节

### 校验和与「能修」是两件事

原文的对比表把 checksum 分成三档：数据加元数据（Btrfs、bcachefs、OpenZFS）、仅元数据（XFS）、完全没有（NTFS）。另有一列单独问「能否用冗余修好坏数据」：XFS 只能修元数据，NTFS 连元数据都只是「fix-up」——它能检测撕裂写，但不是校验和；ReFS 默认只校验元数据，数据校验需要显式开启，而且修复必须以 Storage Spaces 的镜像或校验为后盾，单盘上的坏文件会被直接删除而不是修好。

这解释了一个常见的误解：很多人以为「日志式文件系统」就等于安全。日志保护的是元数据一致性，不是块内容。你的数据库页写坏了，XFS 会照单全收。

### 把完整性加到 XFS 上要付多少

`dm-integrity` 是最直接的补救：在块层为数据加校验。代价在数据里非常刺眼——NVMe 上顺序写从 3537 MiB/s 掉到 106 MiB/s，降幅最高 97%；整体评分 40~51，全场垫底。这解释了为什么「给 XFS 加 dm-integrity」在生产里很少见：它确实能发现损坏，但性能代价足以让人重新考虑换文件系统。

### 延迟与拥塞：数字最难看的部分

ZFS 的同步写延迟最好：NVMe 上 fsync p99 为 2.7 ms；2.4 新增的 special vdev 托管写日志后，HDD 池能做到 0.74 ms。bcachefs 在 HDD 上 p99 为 25~54 ms。

Btrfs 在这一项上很难看：HDD 上 fsync p99 达 401 ms，大流式写期间小操作 p99 7.1 秒，套上 LUKS 后变成 16.5 秒。这并不否定 Btrfs 的完整性，只是说明它在重压下的响应性仍是短板，而 7.2/7.3 的性能工作恰恰是针对这一块。

快照是另一个分化点。Btrfs 快照 21~25 ms，删除 500 个不到 0.1 秒；ZFS 创建快照 0.25~0.8 秒（NVMe）、1.8~3.6 秒（HDD）；bcachefs 删除 500 个要 20 秒到 2.5 分钟。快照成本不是抽象概念，它直接决定了你能不能用「每小时打一次快照」这种策略。

### 重建与分层

掉盘重建是 RAID 用户最关心的指标。ZFS 在 NVMe 上 4~6 秒、HDD 上 42~59 秒，而 md 需要 83~119 秒。需要注意测试的两个缺口：Btrfs 的掉盘场景只在 loop 设备上模拟过，真实硬件上的修复证据是部分的——ZFS 在 HDD 上报告 scrub 零错误，作者怀疑注入的覆盖没打中它的数据；基准也没有解析 bcachefs 的 scrub 计数。

分层盘部分，bcachefs 内置 tiering 在混合测试里做到 Btrfs + dm-cache 大约 10 倍的 fsync 随机写，顺序速度也最高。这大概是 bcachefs 最有说服力的场景：它把校验、压缩、加密、快照、副本、纠删码、分层都放在同一层里，不需要外挂一堆组件。

### Windows 那半边

NTFS 的问题不是性能，是设计上就没有完整性校验；它的磁盘格式自 Windows XP 以来没有变过。Linux 侧同时存在新 ntfs 驱动、ntfs3 与 ntfs-3g 三套东西，桌面自动挂载仍偏向旧的 ntfs3，`ntfs-3g` 在 2026 年 7 月修了 9 个 CVE、9 月又修了 8 个内存安全问题。

ReFS 是微软的 ZFS 式答案：CoW B+ 树、元数据校验和始终开启、后台 scrubber、基于副本的在线修复、块克隆让大 VM 磁盘秒级创建或合并、上限 35 PB。但它被拴着：只有 Windows 能用，Linux 访问依赖商业驱动；数据校验要手动开；不能缩小卷；多数 Windows 版本不能建 ReFS 卷（Dev Drive 除外）；而且 Windows 会静默升级 ReFS 的磁盘版本，导致旧系统读不了。

## 四、实践启示

**第一，不要在普通 md/LVM RAID 上存放不可替代的数据。** 这份测试里 XFS/ext4 的失败是 100% 复现的。如果要继续用 XFS，完整性必须由上层负责：数据库自己的页校验、应用层校验和、对象存储的 ETag/校验，或者分布式副本。

**第二，把「校验」和「备份」分开看。** 校验只能告诉你坏了，不能变出一份好的；scrub 也只在损坏发生到被读取之间有效。原文与评论区都强调这一点：带校验和的快照备份，才是「我以为我有备份」和「我真的有备份」的分界线。

**第三，按负载调 recordsize，而不是照默认配置报警。** ZFS 的 128K 默认值对顺序吞吐友好，对快照密集的小覆盖极不友好；8K 修好了老化，却牺牲顺序读与压缩率。这类工程决策应该用你自己的数据集跑一遍，而不是抄别人的表格。

**第四，把测试方法学也算进结论里。** 小分区让 HDD 寻道显得特别短，2 GiB 工作集让 ZFS 的 ARC 命中率虚高，CI 的 loop 设备排名不可信。看任何存储榜单，都先找「硬件是什么、工作集多大、跑了几轮、误差范围多少」。

**第五，存储选型可以照着这张表起步。** 原文的推荐是：HDD NAS 用 OpenZFS 镜像或 RAIDZ 加 special vdev；Linux 桌面/根用 Btrfs；分层机愿意折腾用 bcachefs（必须有独立备份）或 ZFS + special vdev；数据库与 NVMe 极限吞吐用 XFS 并把完整性交给应用；Windows 客户端用 NTFS；Windows Server 的 VM 与备份用 ReFS + Storage Spaces。

## 五、社区讨论与争议

Hacker News 上的 141 条评论，争论焦点并不在「要不要校验和」，而在「校验和应该放在哪一层」，以及「这份测试能不能代表现实」。

**「校验和文件系统是在给磁盘擦屁股」派。** `londons_explore` 认为在文件系统层做校验很蠢：磁盘应该被设计成「要么返回有效数据，要么什么也不返回」，一旦你拿掉这个保证，上面就建不起任何可靠的东西。这条评论被大量反驳，理由也很具体：`matheusmoreira` 吐槽存储厂商就是喜欢对操作系统撒谎；`drdexebtjl` 宁愿磁盘老老实实读它读到的东西，自己愿意为此花 CPU；`PhilipRoman` 认为即便要做也该在软件层做，而且必须端到端，`dm-integrity` 就是现成的例子。

**错误概率的算术。** `knorker` 的反驳最有意思：这些概率不是互斥而是相加的。如果 SSD、控制器、线缆各自 99.99% 可靠，RAM 里的位也会翻转，那么没有校验和文件系统时，其中三类可检测的错误就全都留在了暗处。而且现实里不只是随机位翻转——硬盘曾经把正确的块写到错误的位置、固件有 bug、控制器内存没有 ECC。`cedilla` 补了一刀：全球有几十亿块盘，就算只有 0.1% 在三年内出一次错，也是每天成千上万次。

**显存外的另一派是「我自己会校验」。** 有人提出在应用层为静态文件生成校验和、备份时再生成一份、定期两边 scrub。`kalaksi` 说自己也这么管照片，但指出这和文件系统校验不同，因为应用层方案管不到文件的变更语义；`knorker` 追问得很直接：如果你对比备份和原文件发现不一致，你怎么知道哪一份是对的？而且 scrub 只对「损坏发生之后、被读取之前」这个窗口有效。

**外部盘的沉默成本。** `champtar` 提到自己的 Btrfs 数据被怀疑「吃了两次」，最后发现是内存条坏了；`knorker` 补了一句 SSD 断电存放一年可能开始掉数据。这类经历解释了为什么评论区对静默损坏的容忍度很低。

**对基准本身的质疑。** `d3Xt3r` 说文章标的版本已经过时：7.3 在文章发布几周后就稳定了，7.4 一周内也要发；Btrfs 拿到了 reflink/锁竞争加速、更快的 iomap 直接 I/O 和 zstd 解压优化，OpenZFS 也修了 RAID-Z 与设备移除的关键数据问题。`oever` 补充说作者的站点上有 2026-11-24 跑的新数据，内核已经是 7.0.0，并强调这个 benchmark 与 Phoronix 那类测试的区别在于它测的是「可修复的校验和」。原文对此是承认的：两轮真实硬件测试都不包含 Btrfs 7.2/7.3 的性能改进，所以它慢的 NVMe 写和多秒级 HDD 卡顿都有可能好转。

**架构与路线之争。** `poes_caves` 认为整件事的根源是分区模型太老——我们还在像主机时代那样一次性规划存储，LVM 优化错了问题；`mzhaase` 在评论里算 RAIDZ2 与 RAID10 的冗余与 IOPS 取舍；`nextaccountic` 提出 LLM 让形式化验证变得可行，也许能用 Lean/Flux 之类工具证明文件系统不会吃数据；`mjevans` 对 bcachefs 的态度是「有潜力，但需要再稳定 5~10 年」，被踢出主线也不完全是维护者性格的问题。

## 六、总结与观点

这篇文章最有价值的地方，不是给出了谁第一，而是把「数据完整性」重新变成文件系统的第一评价维度。我认同它的核心判断：**校验和是一种便宜的保险，便宜的程度上，它的成本已经低到不该成为拒绝它的理由**——HDD 上 ZFS 和 bcachefs 的 fsync 随机写甚至比 XFS、Btrfs 更快，这条数据足以推翻很多陈旧的「校验和拖慢性能」印象。我也认同它对普通 md/LVM RAID 的评价：把不可替代的数据放在「能发现元数据错误、但发现不了数据错误」的布局上，本质上是在赌。

保留意见有三条。其一，实验规模仍然偏小（16 GiB 分区、2 GiB 工作集、每套硬件三轮），ZFS 的读性能被 ARC 明显美化，Btrfs 的掉盘修复只做过 loop 设备模拟，这些细节决定了结论的置信区间。其二，bcachefs 的设计确实最激进、最自洽，但它现在只有 DKMS 模块、单一主要维护者，删除快照的耗时也说明工程成熟度还在爬坡，把它放进生产需要额外的备份纪律。其三，ReFS 在技术设计上是 Windows 阵营最接近 ZFS 的东西，可它的数据校验默认关闭、单盘坏文件直接删除、磁盘版本静默升级，这些行为说明「完整性优先」在商业生态里仍然要让位于兼容与升级路径。

值得继续关注的有四件事：OpenZFS 2.5 的 AnyRAID 是否真的能解决混合盘容量浪费；Btrfs 7.2/7.3 的性能补丁在真实硬件上的实际收益；bcachefs 会不会回到主线，或者以 DKMS 形态长期存在；以及 Windows Server 从 ReFS 启动的预览什么时候转正——那才是 NTFS 时代真正开始松动的信号。

原文链接：<https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/>
基准测试项目：<https://github.com/fenio/modern-fs-benchmark>
Hacker News 讨论：<https://news.ycombinator.com/item?id=50880582>
