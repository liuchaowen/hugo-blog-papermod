---
title: "CVE-2026-143532 深度解读：一个性能优化让 Linux TCP 端口被任意劫持九年"
date: "2026-12-08T10:00:00+08:00"
description: "Linux 内核 TCP bind 冲突检查中的性能捷径忽略了 SO_BINDTODEVICE 与 IPV6_V6ONLY 两个选项，导致 4.11 以来的所有内核上，非特权用户都能劫持他人监听中的端口并接管全部新连接。本文拆解漏洞原理、利用链、修复方案与社区争议。"
author: "Cheman"
source_article: "https://www.openwall.com/lists/oss-security/2026/12/07/3"
source_name: "Hacker News"
slug: hn-unprivileged-users-can-hijack-tcp-ports-on-linux-k
draft: false
tags: ["Linux", "内核安全", "CVE", "TCP", "网络安全", "GitHub Trending"]
categories: ["技术", "安全"]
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

本文基于 [oss-security 邮件列表的漏洞披露](https://www.openwall.com/lists/oss-security/2026/12/07/3) 及作者 [agus.red 的技术 writeup](https://agus.red/writeups/tcp-port-hijack/) 的解读与延伸，观点归纳自原文及 [Hacker News 社区讨论](https://news.ycombinator.com/item?id=50800677)。

2026 年 12 月 7 日，安全研究员 Juan Agustin Niccolini 在 oss-security 邮件列表公开了 CVE-2026-143532：Linux 内核 TCP 实现中的一个端口劫持漏洞。这条消息随后登上 Hacker News 热榜（386 分、85 条评论）。它最扎眼的地方不是利用手法有多精妙，而是时间跨度——问题自 2017 年 4 月的 v4.11 就已存在，潜伏了近九年，且影响任意配置的内核，直到 v7.4-rc4 才修复。

## 一、事件背景

这份披露本身的规格就不低：CVSS 3.1 评分 7.8（High），向量 `AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`，由内核 CNA（错误编号授权机构）直接签发。作者 Juan Agustin Niccolini 在 11 月 6 日发现问题，11 月 11 日把修复方案贴到 netdev 邮件列表，走完了完整的负责任披露流程，并在披露当天同步提供了确定性触发的 PoC 脚本。

漏洞的官方描述只有一句话：**非特权用户、进程或沙箱内应用可以劫持其他用户正在监听的 TCP 端口，并接收其全部流量**。不需要任何特殊内核配置，所有从 v4.11 到 v7.4-rc3 的内核都受影响。修复已进入 v7.4-rc4（2026-11-22）以及五个稳定分支：6.1.194、6.6.164、6.12.121、6.18.67 和 7.3.8（2026-12-06）。

社区第一反应集中在一个事实：这九年里，任何多用户共享主机——堡垒机、跳板机、CI 执行器、大学机房服务器——上的普通账户，理论上都能悄悄接管 root 服务监听的端口。受害者进程不会崩溃、不会重启、甚至不会收到任何错误，客户端只是"换了个对手"继续通信。

## 二、核心观点拆解

把公告拆开，核心论点其实只有三条，但每条都很重。

**第一，bug 出在一个性能捷径上，而这个捷径漏掉了两个判断条件。** 当程序绑定（bind）一个 TCP 端口时，内核会拿新 socket 与该端口上已有的每个 socket 做冲突检查，冲突则拒绝。为了让开启 `SO_REUSEPORT` 的大规模监听服务（如 Envoy、nginx 这类动辄开上千个监听 socket 的进程）绑定得更快，内核会记住该端口上"已经通过检查"的第一个 socket（存在 `inet_bind_bucket` 的 `tb->fast_*` 字段里），后续与它"长得像"的 `SO_REUSEPORT` socket 直接跳过整个冲突扫描。问题在于，"长得像"的判断只比较了地址和 UID，漏掉了两个真正决定两个 socket 是否冲突的选项：绑定到指定网卡的 `SO_BINDTODEVICE`（缓存里根本没记录这个字段），以及 IPv6-only 模式的 `IPV6_V6ONLY`（缓存记录了，但从不比较）。

**第二，利用链只需两步绑定，具有确定性。** 攻击者先绑定一个与受害者"不冲突"的 socket 作为种子——比如目标服务监听在 `0.0.0.0:3306`（纯 IPv4），攻击者就绑一个 IPv6-only 的 `[::]:3306`。两者不共享任何地址，内核老老实实做完检查后放行，并把它记为端口的缓存 socket。接着攻击者再绑一个双栈（dual-stack）的 `[::]:3306`——这个 socket 明明与受害者的 `0.0.0.0` 冲突，但它"长得像"缓存里的种子，于是内核不做任何检查直接放行。此时攻击者已经在受害者的地址和端口上监听了。

**第三，劫持不止于"并存"，而是完全接管流量。** 攻击者再按网卡（`SO_BINDTODEVICE`）和 CPU（`SO_INCOMING_CPU`）各绑一批 socket——连接从哪块网卡进来、由哪个 CPU 处理，绑定项匹配得越具体，内核的查找就越优先命中攻击者的 socket。结果是受害者的所有**新**连接都流向攻击者。公告特别强调：受害服务始终在运行，从未被停止、重启或收到错误；在已修复的内核上，同样的脚本会直接报 bind 被拒绝。

## 三、技术细节

要看懂这个漏洞，得先理解内核的端口冲突检查模型。`inet_bind_bucket` 是内核为每个端口维护的哈希桶结构，端口上所有监听 socket 挂在它的链表里。新 socket bind 时，内核逐个比对：地址是否重叠、是否都开了 `SO_REUSEPORT`、UID 是否一致、绑定的网卡是否一致等。对一个开了几千个 `SO_REUSEPORT` listener 的服务来说，每加一个 listener 都要扫全链表，这就是 2017 年 commit `637bc8bbe6c0` 引入缓存的动机——既然第一个 socket 已经和端口上所有现存 socket 验证过"无冲突"，那么和它同 UID、同地址形态的后续 socket 必然也无冲突，可以免检。

修复前的 `sk_reuseport_match()` 只做两件事：比较 UID，比较地址（根据地址族走 `ipv6_rcv_saddr_equal` 或 `ipv4_rcv_saddr_equal`）。writeup 里点出了那个致命的传递关系：**缓存里一个 IPv6-only 的 `[::]` socket 会"覆盖"双栈 `[::]` socket，而双栈又覆盖 `0.0.0.0`**——`IPV6_V6ONLY` 这个本该参与冲突判断的维度，在快捷路径上彻底失效。

修复（commit `f675070191f2`，v7.4-rc4）的思路是补全缓存键：`inet_bind_bucket` 结构体新增 `fast_sk_reuse` 和 `fast_bound_dev_if` 两个字段，`sk_reuseport_match()` 在走捷径前额外比较地址族、IPv6-only 标志、绑定网卡和 `SO_REUSEADDR` 四项，任何一项不一致就回退到完整冲突检查。原作者给出的性能数据说明这个修复几乎没有代价：批量绑定 16,384 个相同配置的 `SO_REUSEPORT` listener，修复前 9.80 ms，修复后 9.86 ms；而如果每次都走完整检查，同样的操作要 5,874 ms——近三个数量级的差距，这就是当年引入缓存、也是今天修复选择"补键而非删捷径"的原因。

值得注意的影响边界：特权端口（<1024）需要 root 或 CAP_NET_BIND_SERVICE 才能监听，非特权攻击者根本绑不上去，所以 sshd、443 端口的 Web 服务这类最常见的"高价值目标"反而不在直接打击范围内。真正暴露的是非特权用户能绑的端口——数据库的 3306/5432、消息队列、各类应用层明文服务。HN 评论里有人指出，最现实的威胁模型是同机明文流量被同机的低权限账户窃听，比如共享开发机上的 mysql 流量。

## 四、实践启示

**升级内核是唯一被推荐的修复。** 公告明确写了"没有无副作用的通用缓解措施"。各发行版用户应跟进 6.1.194、6.6.164、6.12.121、6.18.67、7.3.8 及之后的版本。有趣的是，有评论者表示自己例行更新内核时"根本不知道这个 bug 存在"就已经修掉了——但 kernel.org 的 changelog 对这条修复的描述非常简短，不太容易让人意识到严重性，这也是这次披露选择直接发 oss-security 的原因之一。

**等补丁期间，可以部署检测。** HN 用户 mzunes 提供了一套完整的 auditd 规则：对非特权 UID（>=1000）的 `setsockopt` 调用按选项号匹配 `SO_REUSEPORT` 和 `IPV6_V6ONLY`，以及成功返回的 `bind` 调用，全部打上 `cve_2026_143532` 前缀的 key，接入 SIEM 后能捕获正在利用此漏洞的进程。这算是社区在"没有通用缓解"结论下给出的最实用的过渡方案。

**从代码层面，这个案例的教训值得写进任何缓存设计的 code review 清单：缓存键必须覆盖所有影响判定结果的输入。** 这里"判定结果"是"两个 socket 是否冲突"，输入包括地址、UID、地址族、`IPV6_V6ONLY`、`SO_BINDTODEVICE`、`SO_REUSEADDR`；缓存只记录了前两项，等于悄悄放宽了冲突的语义。这类 bug 不会崩、不会有日志、不会被 fuzzing 打出来，只有靠人读代码对着语义逐项核对。安全社区常说"性能优化是安全的常见敌人"，这是一个教科书级的注脚。

**对基础设施团队，还应该重新审视多租户边界的假设。** 容器、沙箱、systemd 服务的隔离边界如果在同一内核上，用户态的隔离并不阻止它们共享 TCP 端口空间。沙箱内应用属于公告明确点名的攻击者类型，这意味着某些"应用隔离"方案并不能挡住这个漏洞。

## 五、社区讨论与争议

HN 评论区 85 条评论，讨论大致分三条线。

第一条线是**实际影响范围**。有人认为这更多影响非特权明文服务被同机用户窥探，<1024 特权端口和最常见的 Web/SSH 不受直接影响，且攻击者本来就需要本地 shell，属于"横向移动阶段"的工具而非初始入侵向量。这个判断与 CVSS 向量里的 `AV:L`（本地攻击面）一致。

第二条线是**缓解措施的可行性之争**，这也是评论区最热闹的部分。有人发现如果服务同时监听 IPv6，攻击者就绑不出那个"不冲突的种子"， exploit 自然失效，于是提出三种缓解：让服务监听 v6、在 v6 同端口挂占位服务、干脆禁用 IPv6。随即有人反驳：公告里 `SO_BINDTODEVICE` 是与 `IPV6_V6ONLY` 并列的触发机制，用绑到特定网卡上的 v4 socket 做种子理论上可以达到同样效果，禁用 v6 并不彻底。双方没有完全说服彼此，但"占位服务占用 v6 端口"作为无法升级内核时的临时挡板，被多人认可。

第三条线是预料之中的 **IPv6 部署论战**。从"禁用 IPv6 是在助长 v4-only 垃圾"到"IPv6 是委员会过度设计的垃圾堆"，再到有人分享自己纯 IPv6 家庭实验室的愉快体验、有人抱怨所在国家 ISP 根本不提供 v6，评论区成功地把一个内核漏洞讨论成了协议战争——HN 的经典风景。

## 六、总结与观点

这个漏洞的"含金量"在于它的普通：没有内存破坏、没有提权、没有神秘的黑魔法，只是一个缓存键少记了两个字段，配合一个九年前为性能而做的合理取舍。它提醒我们两件事：一是安全审计中"性能捷径"路径常常是盲区，因为代码审阅者会默认"优化不改变语义"，而这个案例恰恰是优化悄悄改变了语义；二是九年潜伏期意味着任何"我们的内核很老但没人利用过"的侥幸都不成立——利用门槛只是一份 60 行的 Python 脚本。

我们的判断：这是一个真实且易于利用的本地漏洞，多用户主机（堡垒机、共享 CI、教学服务器）应尽快升级到已修复的稳定版本；暂时升不了内核的，可以先用 auditd 规则监控、给 v6 端口挂占位服务过渡。单用户笔记本和纯容器单租户环境风险较低，不必恐慌。后续值得关注的是各发行版 backport 的节奏，以及是否会出现结合容器逃逸场景的公开利用案例。

参考资料：

- oss-security 披露：https://www.openwall.com/lists/oss-security/2026/12/07/3
- 作者 writeup：https://agus.red/writeups/tcp-port-hijack/
- 修复 commit：https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f675070191f202010b010160b509a543dd232ae6
- HN 讨论：https://news.ycombinator.com/item?id=50800677
