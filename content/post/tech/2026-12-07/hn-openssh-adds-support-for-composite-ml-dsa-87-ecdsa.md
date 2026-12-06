---
title: "OpenSSH 合入 ML-DSA 87 / ECDSA P-384 复合签名：SSH 后量子迁移再进一步"
date: "2026-12-07T05:00:00+08:00"
description: "OpenSSH 主干合入基于 draft-ietf-sshm-composite-sigs-01 的复合签名算法 ssh-mldsa87-p384：一条签名同时携带 ML-DSA-87 与 ECDSA P-384 两个分量，暂不默认启用。本文拆解提交细节、复合签名的设计逻辑，以及 Hacker News 社区关于 NIST 信任、先存后解与 P-384 安全性的争论。"
author: "Cheman"
slug: hn-openssh-adds-support-for-composite-ml-dsa-87-ecdsa
source_article: "https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94"
source_name: "Hacker News"
draft: false
tags: ["OpenSSH", "SSH", "后量子密码", "ML-DSA", "Hacker News"]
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

2026 年 12 月 5 日，OpenSSH 核心开发者 Damien Miller（djmdjm）向 openssh-portable 主干提交了一个体量并不惊人的 commit：`fc6f265`，涉及 19 个文件，新增 110 行、删除 51 行。但它登上了 Hacker News 首页，拿到 387 分与 135 条评论。原因不难理解：SSH 世界里最保守、最讲究向后兼容的软件，正式把安全等级最高的后量子复合签名算法搬进了代码树。

> 本文基于 [commit fc6f265](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) 与 [Hacker News 讨论区](https://news.ycombinator.com/item?id=50781297) 的解读与延伸，观点归纳自原文及社区讨论。

## 一、事件背景

先看 commit message 原文（意译）：

> 新增基于 draft-ietf-sshm-composite-sigs-01 的复合 ML-DSA 87 / ECDSA p384 签名支持，算法名 `ssh-mldsa87-p384`，并附带对应的 `ssh-mldsa87-p384-cert` 证书类型。暂未默认启用。ok markus。

结尾的 "ok markus" 是 OpenBSD 社区的惯例，指另一位核心开发者 Markus Friedl 完成了代码审核。commit message 里有两个词需要展开：

**ML-DSA 87**：Module-Lattice Digital Signature Algorithm，NIST 后量子签名标准 FIPS 204（2024 年定稿，脱胎于 CRYSTALS-Dilithium）。参数集分 44 / 65 / 87 三档，对应 NIST 安全类别 2 / 3 / 5，87 是最高档。

**复合签名（composite signature）**：把一个后量子签名和一个经典签名捆成一条，算法协商时它只是一个普通的名字，对协议而言是单一算法。这正是 IETF SSHM 工作组 draft-ietf-sshm-composite-sigs 草案定义的编码方式，本 commit 实现的就是该草案的 -01 版本。

还有一个背景容易被忽略：这不是 OpenSSH 第一次引入复合签名。代码树里已有 `ssh-mldsa44-ed25519`（ML-DSA 44 + Ed25519 的组合），默认路径 `~/.ssh/id_mldsa44_ed25519` 与 `/etc/ssh/ssh_host_mldsa44_ed25519_key` 就写在本次 diff 的上下文行里。本次的 `mldsa87-p384` 是第二个复合签名算法，也是安全档位更高的一个。再看 Makefile 里的 `kexmlkem768ecdh.o`：密钥交换侧的混合后量子算法早已就位，这次补齐的是身份认证与主机认证——也就是签名这一侧。

## 二、核心观点拆解

把这个 commit 拆开，能读出四个清晰的设计决策：

**一条签名，两把锁。**复合签名的安全性来自"与"组合：验证方要求 ML-DSA-87 与 ECDSA P-384 两个分量同时有效，攻击者想伪造签名必须同时攻破两个算法。只要其中任何一个仍然站得住——哪怕是那个"老旧"的 P-384——伪造就不成立。评论区有人一句话总结："要破坏这个新的、非默认的密码学，你必须同时攻破 ML-DSA 和 ECDSA P-384。"

**经典分量选 P-384 而非 P-256。**P-384 是 NIST 椭圆曲线里安全余量最高、同时在主流硬件与 TLS/SSH 生态里部署最广的一档（P-521 虽然更强但性能与普及度都吃亏）。用 P-384 搭配最高档的 ML-DSA 87，让经典侧不至于成为整条签名的短板。

**默认不启用，opt-in 先行。**commit message 明确写了 "Not yet enabled by default"。代码先进树、有能力的人先测、稳定之后再考虑默认打开——这是 OpenSSH 处理每一个新密码学套件的一贯节奏。

**全链路配套，而非孤立支持。**从 19 个文件的改动面看，这次不是只加一个算法枚举：密钥生成、扫描、agent、客户端、服务端、证书体系全部跟进。一个新签名算法要在 SSH 里活下来，必须贯穿整条链路。

## 三、技术细节

### ML-DSA-87：格签名的高安全档与它的"体积问题"

FIPS 204 规格里，ML-DSA-87 的公钥为 2593 字节，单条签名 4627 字节。对比 Ed25519 的 32 字节公钥、64 字节签名，这不是同一量级的东西。复合之后还要叠加 P-384 分量（公钥约百字节级、签名约百字节级），整体进一步变大。体积会直接作用到 `authorized_keys`、证书链长度、堡垒机与审计日志的兼容性，以及证书认证场景下每次连接的握手开销——这也是后面实践部分强调"先测试再上线"的原因。

### 代码里发生了什么

逐个看关键 diff：

- **`libcrux-mlkem-mldsa.c`**：ML-DSA 的实现文件（顾名思义来自 libcrux 项目），其中 ML-DSA 87 的 keypair/sign/verify 函数此前整个被 `#if 0 ... #endif` 包住——代码早已进树，只是不参与编译。本 commit 摘掉了这对开关，87 档实现正式启用。
- **新增 `ssh-mldsa-ecdsa.c`**（Makefile 同步加入 `ssh-mldsa-ecdsa.o`），承载复合逻辑；此前的 `ssh-mldsa-eddsa.c` 继续服务 44/Ed25519 组合。
- **`sshkey.h`** 新增 `KEY_MLDSA87_P384` 与 `KEY_MLDSA87_P384_CERT` 两个枚举。随后 `sshkey.c`、`authfile.c`、`authfd.c`（ssh-agent 协议，含约束添加路径）、`ssh.c`、`sshconnect.c`、`sshd-auth.c`、`sshd-session.c`、`ssh-keysign.c` 逐个补上 case 分支——这就是"全链路"的含义。
- **默认路径落位**：用户侧 `~/.ssh/id_mldsa87_p384`，主机侧 `/etc/ssh/ssh_host_mldsa87_p384_key`；`ssh-keygen` 的 usage 文本中加入 `-t mldsa87-p384`，"一键生成全部主机密钥"流程（`do_gen_all_hostkeys`）也纳入新类型。
- **`ssh-keyscan`** 的默认探测集合加入 `KT_MLDSA87_P384`——未来全网扫描就能直接发现哪些主机已经部署了后量子主机密钥。
- **编译依赖是双重的**：`USE_MLDSA` 与 `WITH_OPENSSL`。ECDSA P-384 分量离不开 OpenSSL，这也是 `ssh-add.c` 的默认身份文件列表用 `#ifdef WITH_OPENSSL` 包裹新路径的原因。

### 为什么默认关着

SSH 的算法协商按 host key 算法列表进行，老客户端遇到不认识的算法名会直接跳过，但服务端一旦把新密钥写进 `HostKey` 配置，握手的优先级行为就会改变。先让实现进树接受打磨，再观察生态反馈，最后才谈默认启用——OpenSSH 此前引入混合后量子密钥交换时走的也是这条路。对运维来说，"默认关闭"不是缺陷，而是迁移窗口。

## 四、实践启示

**现在能做什么。**从 portable 主干构建即可提前体验（需要 OpenSSL 支持）：

```bash
git clone https://github.com/openssh/openssh-portable.git
cd openssh-portable && ./configure && make

# 生成一把复合身份密钥（默认未启用，属 opt-in 测试）
./ssh-keygen -t mldsa87-p384 -f ~/.ssh/id_mldsa87_p384
```

服务端侧，在 `sshd_config` 中显式添加 `HostKey /etc/ssh/ssh_host_mldsa87_p384_key` 后即可在测试环境验证握手。

**测试什么。**重点就是体积与延迟：用 `ssh -vv` 观察 host key 算法协商顺序，比对新旧密钥在证书认证（`ssh-mldsa87-p384-cert`）下的握手耗时；把 `authorized_keys`、跳板机链、日志系统跑一遍，确认几千字节的签名不会撑爆什么隐藏假设。

**盘点长寿命密钥。**后量子迁移最慢的环节从来不是协议，而是组织。SSH CA 根密钥、host key、员工身份密钥的轮换周期以年计——评论区一位观察者的说法很扎心：多数组织光是把老旧堡垒机和嵌入式客户端清出生产环境就要花好几年。算法今天进树，意味着你今天就可以开始排期，而不是等默认启用那天手足无措。

**硬件钥匙暂时别纳入依赖。**评论区提到 Yubico 上月刚为新一代 YubiKey 开启公测，但支持后量子签名的硬件钥匙生态仍在非常早期，把迁移计划押在尚未发售的硬件上是不可靠的。

## 五、社区讨论与争议

387 分的帖子自然少不了交锋，几条主线都值得记录：

**"opt-in 早期落地是唯一明智的路径"**（高赞评论）：复合密钥早进 OpenSSH，团队才能在被强制迁移之前实测密钥体积与认证延迟。这条几乎无人反对。

**对 NIST/NSA 系算法的信任问题。**有人翻出 SIMON、SPECK、Dual_EC_DRBG 的历史先例，主张"仓促推广的加密技术值得警惕"。反驳者指出 ML-DSA 经过了 NIST 多年公开标准化流程的锤炼；也有人补充了不信任的真正来源——NSA 从不正面回应历史上的后门疑云，这种沉默让它的任何澄清都显得苍白。一位评论者的原话很传神：NSA 对密码学问题的回答，"与一个真的动了手脚的人给出的回答无法区分"。

**"我们现在根本不需要 PQC" vs "先存后解"。**质疑方认为量子计算机遥遥无期，现在换算法不会让流量更安全，不如依赖临时密钥的分层体制；支持方搬出标准叙事——对手可以今天囤积密文、等量子算力成熟再解密（harvest now, decrypt later）。中间派更冷静：对绝大多数人来说，自己的流量不值得国家级算力去囤积解密，威胁模型应该对齐现实；但对必须现在就管好长寿命身份密钥的基础设施团队，混合方案正是对"新旧算法都不完全放心"这一处境的合理回应——这个 commit 本身就是该策略的产物。

**P-384 到底安不安全。**争议最激烈的一段：一方主张 ML-DSA "已有可利用漏洞的论文"（给出 cr.yp.to 上 2026 年 6 月的论文链接），P-384 "已被攻破"，应改用 SLH-DSA。"P-384 被攻破"的说法立即遭到质疑：DJB 的 SafeCurves 项目确实批评 P-384 在 rigid（曲线参数来源不透明）等类别不达标，但"设计过程无法独立验证"与"实际被攻破"是两回事——目前没有任何公开的实际攻击，OpenSSH 也不会去支持一条已知被攻破的曲线。至于 SLH-DSA（FIPS 205，基于哈希的签名），安全假设确实最保守，但签名体积大上整整一个数量级，塞进 SSH 每次握手并不现实。

**AI 辅助密码分析的余波。**多条评论提到前沿实验室的 AI 已在旧密码体制中找到人类未曾发现的漏洞，进而设想用 AI 加速新算法的审计、压缩"信任建立期"；泼冷水的观点则认为当前的 AI 仍高度依赖训练数据与顶尖数学家的引导，远没有到能独立验证密码学的程度。这条支线与 commit 本身关系不大，却折射出社区对"新算法信任窗口期"的普遍焦虑。

**硬件生态的现实成本。**YubiKey 新款公测的消息引来一片算账：个人用户手里五把钥匙已换过两把，企业则要向财务解释 200 人规模的换钥匙预算——而且没人说得准新钥匙一年后会不会又过时。

## 六、总结与观点

我们的判断：

- **方向认同。**复合签名是当前迁移 PQC 风险最低的形态：不押注单一新算法，默认不启用给了运维充分的观察窗口，keygen/keyscan/agent/证书全链路一次配齐说明这不是玩具实现，而是按"终将默认启用"的标准铺的路。
- **对"P-384 已被攻破"的说法持保留态度。**证据不足，SafeCurves 的批评属于设计透明度范畴。真正值得盯的是 ML-DSA 实现层面的安全公告——标准化时间短、代码新，出 bug 的客观概率比跑了二十年的 ECDSA 高，而这恰恰是复合设计用 P-384 兜底的意义所在。
- **对基础设施团队，行动项不是"切换"，而是"盘点 + 测试"**：把 SSH CA、host key、自动化管道里写死 `ed25519`/`rsa` 的位置列出来，等带此功能的稳定版发布后在测试环境实测体积与延迟。参考 OpenSSH 历次后量子功能从进树到默认启用的周期，这次大概率也以年计。

一件值得持续关注的事：draft-ietf-sshm-composite-sigs 草案的版本演进，以及未来某个 OpenSSH 稳定版的 release notes 里，`ssh-mldsa87-p384` 何时从"支持"变成"默认"——那才是后量子 SSH 真正的里程碑。

项目地址：<https://github.com/openssh/openssh-portable>
