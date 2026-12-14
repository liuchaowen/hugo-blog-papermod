---
title: "Antigravity CLI 每 3.5 小时写 287GB：一个 25MB 任务日志暴露的 O(n²) 写入放大"
date: "2026-12-14T23:00:00+08:00"
description: "Google Antigravity CLI 被实测出严重的写入放大问题：后台任务的输出日志每秒被整文件重写一次，25MB 日志在 3.5 小时内累计写入 287GB。本文梳理事件数据、源码级定位、跨平台复现结果，以及它对 SSD 耐久度和 AI 编码工具工程设计的启示。"
author: "Cheman"
slug: hn-antigravity-cli-287gb-task-log-rewrite
source_article: https://github.com/google-antigravity/antigravity-cli/issues/1641
source_name: "Hacker News"
draft: false
tags: ["Antigravity CLI", "写入放大", "SSD", "SQLite", "AI编码工具", "GitHub"]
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

本文基于 [google-antigravity/antigravity-cli Issue #1641](https://github.com/google-antigravity/antigravity-cli/issues/1641) 的解读与延伸，观点归纳自原文及社区讨论。

在 GitHub 上看到一条很有意思的 issue：**Google Antigravity CLI 的后台任务日志每秒被整文件重写一次，25MB 的日志在约 3.5 小时内累计写入了 287GB**。这不是磁盘计数器算错了，而是一个典型的 $O(n^2)$ 写入放大：每次新增几十字节，都要把已经积累的几 MB、几十 MB 从头再写一遍。这条 issue 有 208 个 Hacker News 点数、101 条讨论，值得每一个做工具链、写日志、管 SQLite 的人读一读。

## 一、事件背景

问题由 FaridSafi 在 2026 年 11 月 18 日提交，版本是 Antigravity CLI（命令名为 `agy`）1.5.11，运行环境 Linux x86_64，模型为 Orchestrator（Carbon）。报告标题写得很直接：一个后台任务的输出文件，在命令运行期间**每秒被完整重写**，25MB 的日志换来 287GB 的写入量。

触发条件并不特殊。一个 `run_command` 步骤转入后台（`WaitMsBeforeAsync` 设为 5000），是一个每秒刷新状态块（status block）的测试运行器；模型回合在一分钟后就结束了，于是没有任何进程去取消或读取这个任务。从那一刻开始，`agy` 进程大约每秒把任务日志 `~/.gemini/antigravity-cli/brain/<conversation>/.system_generated/tasks/task-107.log` 截断并完整重写。文件以约 1KB/s 的速度增长到 25MB，但磁盘写入量以「当前文件大小 × 每秒」的速度增长。

报告给了两点测量证据：以 5ms 间隔采样文件大小，6 秒内观察到文件同一 inode 上大小跌到 0 再爬回 25MB，以 1MB 为台阶重复了 7 次；`/proc/<pid>/io` 的 `write_bytes` 在 10 秒内上升 252MB，累计 287GB。同一台机器上其他 `agy` 进程在最多三天内只写了 0～3GB，对比非常鲜明。

值得注意的是，这个 issue 被打了 `performance`、`bug`、`comp:agent` 等标签，也关联了另一个编号 #1486：会话 SQLite 写入 WAL 时约 80 倍的写放大。报告者明确指出，SQLite WAL 在这里是次要来源（约 0.5MB/s），主要来源就是任务日志的整文件重写。

## 二、核心观点拆解

把 issue 和后续几十条复现评论的核心结论抽出来，大致有五点。

**第一，根因是「整文件重写」而非「追加写入」。** 期望行为很简单：把新产生的输出以追加方式（`O_APPEND` / `FILE_APPEND_DATA`）写到任务日志，而不是清空重写。实际实现是先读全量、拼接、再全量写回，导致每多一行输出，代价等于当前日志总大小。

**第二，写入量随运行时间的平方增长。** 因为每次重写要付出「当前日志大小」的代价，而日志大小又随运行时间线性增长，总写入量就是时间的二次函数。评论里 levinhen 给出了一个直观推算：一个每秒打印约 1KB 的开发服务器，第一小时大约写 6.5GB，8 小时约 400GB。这意味着 bug 的严重程度与「命令跑多久」强相关，短命令几乎无感，长驻进程会被放大到离谱。

**第三，问题不限平台、不限版本。** 报告首发于 1.5.11，随后在 1.5.23、1.5.27、1.5.30 上均被复现，覆盖 Linux、macOS（Apple Silicon）、Windows 11，甚至 Termux/aarch64 移动端。JanYork 还指出 Antigravity.app 2.40.0 的 `language_server` 里存在完全相同的实现。

**第四，它是真实的硬件磨损，不是页缓存假象。** 这是整条讨论里最有分量的补充。3zerevelt 用 cgroup 聚合 + `/sys/block/nvme0n1/stat` 的扇区计数，在 btrfs（`compress=zstd:1`）+ dm-crypt + NVMe 上测量，`cancelled_write_bytes` 始终为 0，不可压缩的内容有约 78% 的 `write_bytes` 真正落到了设备上。也就是说，这些重写会实打实消耗 SSD 的 TBW（Total Bytes Written）。

**第五，目前没有任何配置能限流或关闭它。** 报告者在 12 月 14 日的更新里说，正常使用一周产生了 259 个超过 1MB 的 `task-*.log`，其中 35 个超过 10MB（最大约 20MB）；一个 22 小时会话累计 36GB 写入（约 900 倍放大），活跃会话每天轻松超过 125GB。而 `agy` 没有提供限制、关闭或重定向任务日志持久化的开关。

## 三、技术细节

### 3.1 写入放大是怎么算出来的

写入放大（write amplification）通常指「实际写入介质的数据量 / 应用层想写入的数据量」。这里的极端之处在于分母极小。rendoarsandi 在 1.5.30 上的受控实验很能说明问题：先一次性输出 200KB，然后每秒只打印 8 字节，持续 5 秒，总共新增 40 字节。结果后台任务模式下，进程的 `write_bytes` 增加了 2,781,184 字节（约 543KB/s），对应约 205KB 的 `task-*.log` 被反复重写，放大倍数约 7 万倍；同时 SQLite WAL 还增加了约 1.6MB。

zhaob1n 做了一个更干净的隔离实验：先输出 4.04MB 的突发数据，然后每秒只加 2 字节，持续 20 秒。日志大小在 4,080,036 字节后每 2.2 秒只涨 6 字节，但 `write_bytes` 每 2.2 秒涨约 9MB，稳态斜率 3.9～4.1MB/s，恰好等于「日志大小 × 1 次/秒」。如果改成追加写入，这个阶段理论上只需要约 2 字节/秒。

Windows 上的数据同样吻合。Nordsporer 用 `Win32_Process.WriteTransferCount` 在 `agy.exe` 1.5.30 上采样：512KB 突发之后每秒只输出 45 字节，父进程的写入计数仍以每 tick 约 961KB 的速度上升，接近 525KB 日志的整文件重写量（Windows 上这个计数器还包含管道/IPC 写入）。

### 3.2 源码级定位：两个分支都是全量写

JanYork 给出了最有价值的定位结论：在 `agy 1.5.27` 和 `Antigravity.app 2.40.0` 中反查 `google3/third_party/gemini_coder/framework/task/task.(*taskImpl).LogProgress`，两侧是同一个 544 字节的例程：

- overwrite 分支：转换 buffer 后调用 `fs.Path.WriteFile`，整文件覆盖；
- 非 overwrite 分支：先 `fs.Path.ReadFile` 读回全量，再 `runtime.growslice` + `runtime.memmove` 拼接，最后仍然 `fs.Path.WriteFile` 从第 0 字节写回。

两个分支都没有增量 `O_APPEND` 路径。这也解释了为什么「在文件末尾追加一行」会变成「读 25MB、拷 25MB、写 25MB」。从纯功能角度看，这样写最简单，任何平台都兼容，也不会出现追加与截断交错的状态问题；代价是把复杂度从「与新增字节数成正比」挪到了「与文件总大小成正比」。

### 3.3 为什么是平方级，以及为什么只有长命令暴露

设日志线性增长为 $L(t) = r \cdot t$，每秒重写一次，那么到时刻 $T$ 的累计写入为：

$$W(T) = \sum_{k=1}^{T} L(k) \approx \frac{1}{2} r T^2$$

短命令（几秒、几 MB）下这个值不显眼；长驻进程下它就失控。评论里还提到一个细节：命令静默时不写，但下一行输出到来时会重写整个日志——5.4MB 日志暂停 60 秒后新增一行，立刻触发一次全量重写。另外命令结束时日志还会再被复制一份到 `steps/N/output.txt`，等于同一份输出存了两遍。

### 3.4 与 SQLite WAL 放大的叠加

独立的 issue #1486 描述会话数据库也存在类似问题：32KB 页面、大量小提交、每次提交重写 status/type 索引，导致 WAL 写入量约为数据的 80 倍。虽然 #1641 的主要来源是任务日志，但两者叠加会进一步放大真实磁盘流量，尤其在会话变大之后。社区因此提出了第二个诉求：除了改成追加写入，还应提供可配置的单任务日志上限，或者环形/头尾截断策略，防止失控命令产生无界增长。

## 四、实践启示

这条 issue 对做工程工具的人有几点普遍价值。

**日志写入必须走追加路径。** 「读全量 + 写全量」在数据量小时看起来无害，一旦变成周期性的进度刷新，就会退化成平方级 IO。任何「每秒刷新状态」的持久化都应该默认 `O_APPEND`，只有压缩、轮转这类明确语义才做重写，而且要用临时文件 + rename 原子替换。

**进度渲染和持久化要解耦。** 1KB/s 的进度输出本来只是给人看的，却被原样落盘并触发整文件重写。常见做法是：进度显示放内存或节流到终端，落盘只保留节流后的增量；对高频刷新（例如 `\r` 覆盖）做去抖或只保留最后一个状态块。

**给日志加硬上限是刚需。** 长期运行的后台命令、agent 循环、开发服务器都可能无界输出。单任务日志应该有默认上限，配合截断策略（保留头尾、丢弃中间）与可配置开关，避免把硬件寿命交给一条命令的行为。

**测性能要看块设备，不要只看进程计数器。** 这次讨论里，从 `/proc/<pid>/io` 到 `cancelled_write_bytes`、再到 `/sys/block/.../stat` 和压缩比对照，完整展示了如何排除页缓存和文件系统压缩的干扰。做存储相关性能分析时，这组方法可以直接复用。

**对 SSD 用户的实际建议。** 在该 bug 修复前，如果每天长时间跑 `agy`，可以关注 `task-*.log` 的大小，定期清理历史会话目录，尽量拆分长命令，避免让高频刷新的进程长时间转后台。移动端（UFS/eMMC）用户受的影响更直接。

**对工具开发者的启示。** 「先读回来再拼」是很多实现中默认的偷懒路径（尤其在需要预处理、需要截断、需要跨平台时）。但只要你写的是可能增长到 MB 级的文件，就应该假设它最终会变成几 GB 的总写入量。把复杂度算清楚，比事后优化更省钱。

## 五、社区讨论与争议

讨论区的主要情绪是「为什么还没修」。ZupoLlask 的留言只有一句「How's possible this is still not fixed?」，拿到 21 个赞，代表了相当多人的困惑。

争议点主要有三个。

**其一是主要来源到底是谁。** 一开始社区把矛头指向 SQLite WAL（#1486），Google AI 论坛的帖子也把原因归到 SQLite payload 重写，只是「怀疑日志」。FaridSafi 用测量纠正了这个判断：任务日志的整文件重写是主因，WAL 是次要来源。Krilliac 在 Windows 上的复现进一步支撑了这一点——活跃 `.db-wal` 大小在 6 个 tick 内完全不变，而写入增量与 `task-*.log` 大小逐字节吻合。

**其二是影响是否被夸大。** 反对声音并不是说「不是 bug」，而是质疑 `/proc/<pid>/io` 的数字可能只是页缓存写入。3zerevelt 的设备级测量回应了这一点：不可压缩内容约 78% 真正落到 NVMe，`cancelled_write_bytes` 为 0，btrfs 也不会「帮你省掉」这些重写；压缩率高的内容确实会少落盘，但这是压缩的功劳，不是 bug 不存在。他还补充了一个对照实验，证明即使不做 fsync，文件系统自己也会把每次重写写出去。

**其三是修复方式的选择。** 社区共识是改用 `O_APPEND`，但讨论中也提出了附带诉求：有人建议在修复前先给一个可以限制或关闭任务日志持久化的配置项（levinhen），有人建议加单任务大小上限或环形截断，避免日志无界增长。也有评论指出应该同时处理 `steps/N/output.txt` 的重复存储问题。目前这些建议尚未看到官方回应，issue 上仍标着 1.5.30 相关标签。

## 六、总结与观点

我的判断是：这不是一个「优化 hint」级别的性能问题，而是一个会给用户硬件带来真实损耗的实现缺陷。它的特征很典型——功能完全正确，代码只有几行，单看每一行都合理，但把时间和输出量代入之后，代价变成平方级。287GB / 25MB 这个对比之所以刺眼，正是因为它把「每秒一次的小操作」的真实成本摆到了台面上。

认同的部分：根因定位扎实（源码级、跨平台、块设备级证据齐全），修复方向明确（增量追加 + 可配置上限），而且社区没有停留在抱怨，而是给出了可复现的最小脚本。保留的部分：写作上需要区分「已测量」和「推测」——例如 78% 落盘比例依赖具体文件系统和压缩设置，在无压缩 ext4 上会更高；「每天 125GB」是特定使用模式下的样本，不宜当作普遍值。

后续值得关注的是官方何时合入追加写入的实现。在此之前，任何使用 Antigravity CLI 长时间跑后台流式命令的开发者，都应当把任务日志目录纳入磁盘写入监控。对于整个 AI 编码工具赛道，这也是一个提醒：agent 的每一步都会产生「机器级」的 IO 行为，日志、会话存储、状态轮询这类看似边缘的组件，可能比模型调用本身更早耗尽用户的 SSD。

- Issue 原文：<https://github.com/google-antigravity/antigravity-cli/issues/1641>
- 相关 issue（WAL 放大）：<https://github.com/google-antigravity/antigravity-cli/issues/1486>
- Hacker News 讨论：<https://news.ycombinator.com/item?id=50888073>
