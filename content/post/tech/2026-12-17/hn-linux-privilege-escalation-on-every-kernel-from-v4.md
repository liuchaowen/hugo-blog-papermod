---
title: "Dirty Wrap：一个无人校验的游标，让 2018 年以来的每个 Linux 内核都能本地提权"
date: "2026-12-17T17:00:00+08:00"
description: "CVE-2026-145930 藏在 Linux 内核 kTLS 模块里，任意本地用户只需 splice 与 send 的配合，就能改写只读文件的 page cache 并借 /bin/su 拿到 root。本文拆解漏洞的环形缓冲区机制、2023 年那次没修干净的补丁，以及为什么 SELinux、AppArmor 和容器都挡不住它。"
author: "Cheman"
slug: hn-linux-privilege-escalation-on-every-kernel-from-v4
source_article: https://seclists.org/oss-sec/2026/q4/1214
source_name: "Hacker News"
draft: false
tags: ["Linux", "内核安全", "kTLS", "漏洞分析", "CVE", "Hacker News"]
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

> 本文基于 [oss-sec 公告](https://seclists.org/oss-sec/2026/q4/1214)、作者的技术拆解 [agus.red/DirtyWrap](https://agus.red/DirtyWrap) 以及 Hacker News 上的社区讨论整理，观点归纳自原文与评论区，技术细节以原文为准。

2026 年 12 月 16 日，研究者 Juan Agustin Niccolini 在 oss-sec 邮件列表公开了 CVE-2026-145930，代号 **Dirty Wrap**。这不是一个需要精心布局内存布局的漏洞：一个非特权用户在默认配置的机器上运行一段脚本，不到一秒就能拿到 root，而且不依赖任何磁盘写入。更麻烦的是，受影响的内核区间是 v4.20（2018 年 12 月）到 v7.4-rc6（2026 年 12 月），跨度八年。Hacker News 上的帖子拿到 386 分、142 条评论，讨论却很快从漏洞本身跑到了"内核到底该不该做 TLS"这个 2015 年就吵过一遍的话题上。

## 一、事件背景

漏洞位于 Linux 内核的 **kTLS**（kernel TLS）模块。kTLS 允许应用程序把某个 TCP socket 上的 TLS 加解密工作交给内核：程序把密钥交给内核，之后 write() 进去的明文由内核负责打包成 TLS record 并加密。

Dirty Wrap 的原语非常直接：**任何本地用户都可以改写任意一个"自己只读"的文件的 page cache**。page cache 是内核为文件保留的内存副本，所有进程读文件、执行程序时都走这一份。攻击者选中的目标是 `/bin/su`——它带的 setuid 位让任何用户执行它时都以 root 身份运行。把 su 代码开头 34 个字节在 page cache 里换成一段 `setuid(0)` 加 shell 的代码，再执行 su，root shell 就到手了。整个过程中磁盘上的文件一个字节都没变，`echo 3 > /proc/sys/vm/drop_caches` 或者重启之后，su 会从磁盘重新读回原样。

几个硬信息：

- **CVE**：CVE-2026-145930，CVSS 3.1 评分 7.8。
- **引入**：v4.20（2018-12-23），commit `d829e9c4112b`，把 kTLS 迁移到 sk_msg 接口。
- **修复**：v7.4-rc6（2026-12-06），commit `80a141905909`；稳定版 6.1.195、6.6.165、6.12.122、6.18.68、7.3.9 于 2026-12-14 发布。
- **已验证的发行版**：作者在 Ubuntu 24.04 / 22.04、Debian 13、RHEL 8.10 / 9.9 / 10.3、SLES 16.1 / 15 SP7、openSUSE Leap 16.1、Amazon Linux 2023、Fedora 45 / 43 的默认配置下以非特权用户实测成功。RHEL 7.9 与 SLES 12 SP5 不受影响。值得注意的是 RHEL 8.10 的 4.18 内核本不在受影响区间内，但发行版把相关代码 backport 了进去，所以同样能被打。
- **确定性**：主线 v6.5 之后（具备 `splice_to_socket()`）稳定成功；更早的内核需要赢一次竞态，脚本会先试确定性路径，失败再切到双线程赛跑，输了也不会弄坏系统。
- **容器**：Exploit 只用到 `socket`、`pipe`、`splice` 这些系统调用，全在 Docker 默认 seccomp 白名单内。默认容器本身加载不了 tls 模块，但 Ubuntu 22.04 / 24.04 和 SLES 16.1 在 AWS 上会在启动或登录时自行加载它，作者称因此从"无挂载、无额外 capability"的默认 Docker 容器里拿到了宿主机 root。

## 二、核心观点拆解

### 根因是"没人校验的约定"

kTLS 用 `sk_msg` 这个结构描述一条 TLS record 的内存碎片。它底层是一个固定大小的数组，按环形循环使用：`sg.start` 指向第一个已用槽位，`sg.end` 指向第一个空闲槽位，另有一个游标由 `sg.curr`（槽位）和 `sg.copybreak`（槽内偏移）组成，用来记录"下一次拷贝该从哪儿继续"。

问题在于：这个游标只是记账用的，负责写入的代码在真正下笔之前**不会检查游标指向的内存是不是有写权限**。每段往 record 追加数据的代码都被默认为"上一个调用已经把游标放好了"。这种没有断言、没有校验、全靠调用顺序维持的"一致性"，就是漏洞的全部根因。

### 触发链条只有三步

作者的利用序列可以压缩成三个动作：

1. `splice()` 把目标文件（su）入口处的 34 个字节挂进 record，占到 slot 0，指向文件的 page cache 页；
2. 通过 socketpair 发 16 个字节并把它 `splice()` 进同一个 record，占到 slot 1。这一步结束后，splice 代码把游标推到了 `sg.end`，也就是 slot 2；
3. 调用 `send()` 发送 34 字节载荷。

正常情况下 `send()` 会先在 slot 2 建一个新的 entry，然后往游标处拷贝。但 `sk_msg_clone()` 里有一条捷径：如果 ring 里最后一个 entry 的末尾和新缓冲区片段的开头**地址刚好接上**，它就不新增 entry，而是把最后一个 entry 直接拉长。命中捷径后 `sg.end` 不动，游标停在空着的 slot 2。拷贝循环从游标出发，**先前进再判断是否到达 `sg.end`**，所以从 slot 2 出发不会被拦住，它会绕完整个 ring 回到 `sg.start`，也就是 slot 0，然后从头的地址开始写——把攻击者的字节写进了 su 的 page cache。

### 那个"16 字节"是精密计算的结果

为什么中间要 splice 16 字节？这 16 个字节先经过一次 `send()` 复制进加密缓冲区，而加密缓冲区来自 per-thread allocator，按顺序发放。第一条 record 的缓冲区布局是"TLS 头 + 34 字节数据 + 16 字节认证标签"，块尾正好剩下标签的 16 字节空间。塞进来的 16 字节的加密形态会占掉这块标签空间，于是下一块缓冲区恰好从这 16 字节的末尾开始，和 slot 1 的末尾地址对齐，捷径成立。用 15 或 17 字节，两个地址对不上，内核会老老实实新增 entry，什么都不会发生。

### 2023 年修过一次，没修干净

这个 bug 并非无人发现。2018 年 v4.20 迁移到 sk_msg 后，splice 完全不碰游标，紧跟的 send 会直接覆盖刚 splice 进来的数据，这个问题在 2023 年被报告并分配了 CVE-2024-0646，修复 commit `c5a595000e26`（v6.7）做的正是"splice 之后把游标移到 `sg.end`"那两行。

它堵住了直接覆盖，但没堵住环绕：`c5a595000e26` 的前提是"下一次 send 会新增 entry"，而 `sk_msg_clone()` 的合并捷径从 2019 年（v5.1，commit `fda497e5f5b8`）就存在，命中时槽位根本没被占用。于是 2023 年的修复只是把一个直接越界写，变成了一个绕一圈的越界写。这也解释了为什么"每个自 v4.20 起的内核都受影响，只是路径不同"。

### 修复方式：不再信任游标

`80a141905909` 的修法很干脆：`send()` 在 clone 之前，不再沿用 record 里现成的游标，而是根据 record 已有的数据自己把游标设置到正确位置（有数据就指向最后一个 entry 的末尾，没有就指向 `sg.start` 开头）。这样无论前一个调用把游标留成什么样，拷贝路径都不再受它影响，而是由自己保证不变量。

### 目标不是 su 专属

su 只是最好用的靶子：它总是以 root 运行，且每个用户都执行得动。实际上 exploit 可以选择任意可读文件、文件内任意位置、写入任意字节——读取权限就够了，写权限从来不是前提。

## 三、技术细节

### kTLS 的来龙去脉

把 TLS 放进内核的想法并不新。2015 年 Facebook 的 Dave Watson 提过 RFC，希望把 TLS 处理下沉，理由是性能：配合 `sendfile()` / `splice()` 做零拷贝发送时，用户态 TLS 库必须把数据读出来加密再写回去，多出几次拷贝；内核直接加密则可以顺着 page cache 的页一路走下去。当时 LWN 上的评论多数在质疑"值不值"，而不是"安不安全"。

### sk_msg 的三类内存

TLS record 最多携带 16 KB 数据，加上 5 字节头和认证标签。构建 record 时，内核把组成它的内存片段登记进 `sk_msg` 的环形数组，每个 entry 记录页、页内偏移和长度。这里混着两种性质完全不同的内存：

- **`send()` 路径**：数据被复制进 record 自己的加密缓冲区，这块内存是内核为这条 record 分配的，本来就该被写。
- **`splice()` 路径**：不做复制，直接把数据所在页挂进 ring。如果数据来自文件，挂进来的就是文件的 page cache 页——调用者只需要读权限，但这块内存在语义上是不该被写的。

两种内存共处一个数组，写入位置又只由一个游标决定，这就让"写错地方"的后果从"弄坏自己的 TLS record"升级为"篡改任意只读文件"。作者把这一点称作严重性的来源：bug 本身是记账错误，真正致命的是 ring 里同时存在可写缓冲和只读文件页。

### 一条 record 的完整生命

结合原文，利用时 ring 的演化大致是：

```text
初始： start=0 end=0 curr=0

splice su[34B]  -> slot0 = su page cache (只读, 34B)
                   encryption buffer: [5B hdr | 34B | 16B tag]
 
splice socketpair 16B -> slot1 = 16B page
                   buffer: 16B 占掉上面的 tag 空间
                   curr = end = 2   (slot2 空)

send(34B payload) -> sk_msg_clone 命中捷径, 延长 slot1, end 仍为 2
                     curr=2 出发 -> 绕过 end 检查 -> 回到 slot0
                     su 入口 34B 被 payload 覆盖
```

之后执行 su，内核以 root 身份跑起这段 payload：`setuid(0)`，然后起 shell。作者公布的 bpftrace 录制脚本把整个过程按这条 ring 的变化记录了下来，可以在项目页面上逐帧回放。

修复的核心 diff 只有十来行，逻辑是：

```c
if (msg_pl->sg.size) {
    u32 i = msg_pl->sg.end;
    sk_msg_iter_var_prev(i);
    msg_pl->sg.curr = i;
    msg_pl->sg.copybreak = msg_pl->sg.data[i].length;
} else {
    msg_pl->sg.curr = msg_pl->sg.start;
    msg_pl->sg.copybreak = 0;
}
```

即"有数据时把游标钉在最后一个 entry 的末尾，没数据时钉在开头"，然后再调用 `sk_msg_clone()`。

### 临时的缓解手段

在装不上新内核时，官方给的处置是阻止 tls 模块被加载：

```bash
echo "install tls /bin/false" | sudo tee /etc/modprobe.d/dirtywrap.conf
sudo modprobe -r bonding tls
lsmod | grep -w tls   # 应该没有任何输出
```

这里有两个容易踩的点。第一，单纯把 tls 加进 blacklist 不够，因为 bonding 会以依赖关系把它拉起来，`install tls /bin/false` 才能拦住。第二，这条规则的副作用是 bonding 也一起用不了了，并且依赖 kTLS 的应用（例如开了 kTLS 的 Web 服务器）会失效——所以官方明确说，依赖这两者的主机应该升级内核而不是套用缓解。

## 四、实践启示

**先确认自己的位置。** `uname -r` 看内核版本，`lsmod | grep -w tls` 看模块是否已加载。内核版本落在 6.1.195 / 6.6.165 / 6.12.122 / 6.18.68 / 7.3.9 以下（且没有发行版自己的 backport 修复）就要处理。注意发行版的内核版本号有自己的一套编号，不能只按主线版本号判断。

**打补丁优先，缓解是下策。** 稳定版修复已经在 2026-12-14 全部释出，RHEL、Debian、Ubuntu、Fedora 这类发行版通常会在一两天内跟进。不能重启的机器可以考虑 livepatch / kpatch 类方案，作者也提到这个漏洞的内核补丁很小，现场编译应用并不复杂。

**容器不是安全边界。** 这是这次事件对多租户平台最重要的一条。攻击只用到 socket、pipe、splice，Docker 默认 seccomp 全部放行；只要宿主机加载了 tls 模块（Ubuntu 22.04 / 24.04、SLES 16.1 在 AWS 上是默认行为），容器内的进程就能利用它。根本原因在于容器共享内核，也因此共享 page cache——评论里那句话说得对：这时候要考虑的不是"用户权限"，而是"内存权限"。真正需要隔离的租户之间，得靠虚拟机或 gVisor 这类更强隔离层。

**不要把 SELinux / AppArmor 当保险。** 作者实测 SELinux enforcing 模式拦不住，Ubuntu 的 AppArmor 规则也没用——写入走的是内核自己的合法路径，MAC 策略根本看不到"这个写落到了只读文件的页上"。

**长期是攻击面管理。** 攻击面裁剪（只编译需要的模块、`modules_disabled`）确实能躲开这一类问题，这也是 HN 上一大派观点。但它换来的是运维负担和"自己配错"的风险，未必适合所有团队；更务实的做法是把高风险机器（CI runner、共享宿主、跑不可信负载的节点）单独拿出来做加固。

## 五、社区讨论与争议

**"内核里为什么会有 TLS？"** 讨论最热的分支不是漏洞本身，而是一条 2015 年 LWN 文章的链接——当年 kTLS 的 RFC 下面，多数人质疑的是性能收益是否值得，而不是安全。有人据此说"早该听劝"，也有人指出当时根本没有安全担忧，这是把现在的标准套到 2015 年。延伸到微内核与宏内核的老辩论，支持者认为隔离不足的代价终于开始显性化，反对者则提醒单内核在 1992 年是权衡后的选择，今天的硬件条件虽然变了，"用户态协议栈"也不是白拿的——一个进程接管网卡、独占整条网络路径时，路由、防火墙、QoS 全得自己做。评论区里对性能最有意思的反驳是：真正追求高吞吐的玩家（DPDK、RDMA、SR-IOV）本来就在往用户态搬，"内核代码不会凭空更快，关键是少几次上下文切换"。

**page cache 正在变成主战场。** 有人把 Dirty COW、Dirty Pipe、Copy Fail、Dirty Frag 和这次 Dirty Wrap 排成一列，结论是"同一个家族，不同的 bug"。作者本人也强调：Dirty Wrap 的缓解与其他三个不通用，反之亦然。让人担心的是，这条路线上的原语都特别"廉价"——不需要信息泄露，不需要堆布局，只需要一个合法的、被文档鼓励的零拷贝接口。

**容器逃逸那段被质疑。** 有评论者追问：容器里根本看不到宿主机的 suid 程序，怎么提权到宿主？作者在原文里给出了结论但没有展开细节，社区里则有人用"共享 page cache"来解释，也有人坚持认为这条路径需要额外条件。就目前公开材料看，这是一个值得关注但尚未被第三方复现验证的说法，对待它应保持审慎，同时也不能因此低估多租户环境的风险。

**其他声音。** 有人提议发行版不该让 SUID 程序对所有人可读，让攻击者没机会先读到那 34 个字节；立即有人反驳说执行权限和读权限本来就不该混为一谈，但这会牵动大量软件的假设。也有人调侃"无特权用户"这个词本身该退休了——能在一台机器上执行任意代码，在今天的威胁模型里已经是很大的特权。还有人对"Kyle Zeng 先发了公开补丁，CVE 却记在 Niccolini 名下"的时间线感到奇怪，原文列出的 10-30 到 12-16 的完整时间线其实解释了两人的先后关系：Zeng 的补丁先到，Niccolini 独立发现并做出了利用。关于 Android，评论区有人说 AOSP 内核不暴露 kTLS 模块，因此暂不受影响，这是未经官方确认的说法。

## 六、总结与观点

Dirty Wrap 是那种"看起来像新 bug，其实是老 bug 的残影"的典型案例。根因既不是缓冲区溢出也不是 UAF，而是一个**靠调用顺序维持、从未被校验的不变量**：一个记账用的游标同时决定了写入位置。这类问题在多路径汇聚的代码里极难靠审计发现，因为每条路径单看都"合理"，只有把它们组合起来才越界。2023 年 CVE-2024-0646 的修复尤其有教育意义——它修了现象（splice 后游标指着刚插入的数据），没有修不变量（游标可能指向空槽）。

对个人和小团队，行动项很短：确认内核版本、尽快升级、不能升级就按 `install tls /bin/false` 封模块，并注意会牵连 bonding 和 kTLS 服务。对平台方，值得反复强调的是容器共享 page cache 这件事——把"文件权限"和"内存写入"分开思考，比背十条缓解命令有用。

从设计角度看，这个漏洞真正扎心的地方在于：为了让 `sendfile`/`splice` 这条零拷贝路径跑得快，内核把"本来就该写的加密缓冲区"和"绝对不该写的 page cache 页"放进了同一个 `sk_msg` 数组，再用一个游标决定写哪儿。性能拿到了，但所有权信息在数据结构里消失了。只要这个信息不在类型或结构里写清楚，而靠注释和调用顺序维护，类似的 bug 就还会以别的形式回来。修复把游标的设置收回到写入者自己手里，算是补上了这个洞；但更长期的答案，可能还是评论里那个老问题——哪些代码值得放进拥有全部内存权限的内核里。