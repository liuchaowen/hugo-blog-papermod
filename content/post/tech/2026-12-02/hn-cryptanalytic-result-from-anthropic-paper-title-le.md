---
title: "论文标题被 AI「猜」了出来：Anthropic 格密码突破事件的荒诞一周"
date: "2026-12-02T18:10:00+08:00"
description: "Anthropic 宣布其内部 AI 模型发现了针对格密码的拟多项式时间量子攻击算法，引发持续一周的「加密末日」传言。戏剧性的是，两位密码学家用来封存论文标题的无盐哈希，被另一个人用 Gemini 等 LLM 做字典枚举直接还原。本文梳理事件全貌、技术细节与安全启示。"
author: "Cheman"
source_article: "https://scottaaronson.blog/?p=10405"
source_name: "Hacker News / Scott Aaronson Blog"
slug: hn-cryptanalytic-result-from-anthropic-paper-title-le
draft: false
tags: ["密码学", "后量子密码", "Anthropic", "哈希攻击", "AI安全", "Hacker News"]
categories: ["技术"]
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

> 本文基于 [Scott Aaronson 博客文章](https://scottaaronson.blog/?p=10405)（经 [Hacker News 讨论](https://news.ycombinator.com/item?id=50701252)区转述）的解读与延伸，观点归纳自原文及社区讨论。需要说明：原文页面有 Cloudflare 防护无法直接抓取，本文的事实依据来自三处交叉验证——HN 讨论区高票评论及其转述的原文片段（558 分 / 772 条评论）、[CIRG 于 11 月 30 日发布的官方技术评估](https://cirg.org/statements/1/)、以及 [Anthropic 论文仓库 anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices) 的公开 README。

这个 HN 帖子的标题叫 "Cryptanalytic result from Anthropic: paper title leaked"，558 分、772 条评论，讲的是一出持续一周、结局荒诞到近乎喜剧的密码学大戏：AI 实验室憋出一个密码分析大结果，圈子外传言满天飞，结果最先被"破解"的既不是 RSA 也不是格密码，而是两位密码学家用来"封存"论文标题的那串哈希——被人用 Gemini 等大语言模型做字典枚举，直接还原出了明文。

## 一、事件背景

先理时间线。根据 CIRG 声明，Anthropic 早在 11 月 16 日就向一批密码学家通报了一批关于格密码（lattice cryptography）的数学结果——四篇论文，附带 Lean 4 形式化证明，仓库现已公开在 GitHub 的 anthropics/formal-math 下。README 里写得很清楚：结果由一个内部研究用的 Claude 模型发现，形式化证明也是由 AI 撰写的。

随后一周是传言的发酵期。从 HN 评论区转述的 Aaronson 博客原文看：周三（11 月 25 日）他在博客上说"AI 实验室现在坐着一个或多个该领域的重磅炸弹"，"其中某些算法将打破当前部署的密码系统"；周五（11 月 27 日）话锋一转，改成"重大理论密码分析突破即将发布，但不会对任何当前部署的密码系统构成迫近危险"。中间还有传闻升级为"RSA-2048 已被破解"的版本——评论区用户 humblefly 指出，这一版谣言在推特上由马斯克及其跟随者传播，后来被证明完全错误。11 月 30 日，卫报报道 Anthropic 即将宣布"破解了旨在抵御量子计算机的加密技术"。

然后是这篇帖子本身。据评论区大段转述的博文内容：被提前通报结果的人里，Charles Hoskinson（原文称其为"被通报的众多密码学家之一"）在推特上发布了论文标题的哈希值，用意是做出"承诺"（commitment）——既不泄露标题，又证明自己提前知情。另一位知情者做了同样的事，两人一个用 SHA3，一个用 SHA2-256。

结果翻车了。Michael DeBono 用 Gemini 和 Fable 两个模型，"基本上就是把所有可能的合理解释都猜了一遍"（原文语，经评论区转述），对"一篇格密码论文的标题可能长什么样"做了穷举式的字典攻击，命中了哈希。论文标题就此泄露：

> Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings

（即"2 次幂分圆环上小秩整格与模格的拟多项式时间量子算法"；论文正式发布时标题略有调整，仓库中论文 1 的标题为 "Galactic quasi-polynomial quantum algorithms for integral and module lattices"。）

一件事同时踩中了四个热门话题——Anthropic、AI 做数学、后量子密码安全、外加一次教科书级的密码学实践翻车——想不火都难。HN 站长 dang 随后把相关讨论合并成了三个热帖：Aaronson 的后文 "Now It Can Be Told"、CIRG 声明（243 条评论）、以及论文 PDF 本体（94 条评论）。

## 二、核心观点拆解

把各方信息归拢起来，这场风波的事实层面可以拆成五点。

**第一，结果本身是什么。** 论文给出了针对某些模格（module lattice）问题的量子拟多项式时间（quasi-polynomial time）攻击算法，覆盖 Ring-LWE 和 Module-LWE 的部分版本。注意两个限定词：量子，意味着它需要一台尚不存在的大规模容错量子计算机才能运行；拟多项式，意味着它比多项式时间慢、比指数时间快，是一个"渐近改进"而非"实用破解"。

**第二，它没有做什么。** 按 CIRG 的转述：Anthropic 自己说，对任何主流格密码系统，经典（非量子）攻击没有任何改进；对非结构化格（unstructured lattices）的量子攻击也没有改进；报告中的其他结果反而加强了基于非结构化格的密码学的理论基础。

**第三，对现役标准的影响是"银河级"的远。** CIRG 的原话：对 NIST 的结构化格标准（ML-KEM、ML-DSA），该攻击算法所需的计算量远超已知最好的攻击——而那些已知攻击本身早就远超实用范围——新攻击的规模是"galactic"（银河级）。声明脚注给了一个量级感：即便对最小参数集 ML-KEM-512 和 ML-DSA-44，且按对攻击者最有利的假设算，2^1000 次量子操作都远低于该攻击的成本。

**第四，真正的意义在渐近层面。** 通俗地说：如果这些标准按某种方式扩参，其量子安全性的增长速度会比此前认为的慢得多。具体数学是：对秩为 k、次数为 n 的 2 次幂分圆环上的模格，攻击的渐近运行时间为 n^poly(k)·log(n)——固定秩 k 时即 n^O(log n)。提速体现在"每个结构化分量的次数 n 增大"的方向上；而现实里 ML-KEM 和 ML-DSA 提升安全等级靠的是增大秩 k（n 固定为 256），恰好绕开了这条路径。

**第五，标题泄露事故的技术本质。** 对低熵（low-entropy）秘密发布裸哈希，等于把字典攻击的答案选项打印在了哈希旁边。论文标题是自然语言句子，领域狭窄、句式有限、术语高度可预测——候选空间小到 LLM 枚举就能覆盖。这是密码存储领域"加盐"（salting）原则的又一次反面教材，只不过这次栽跟头的是专业人士，而字典生成器恰好换成了大语言模型。

## 三、技术细节

### 格密码：结构化与非结构化之争

后量子密码（post-quantum cryptography, PQC）的主流路线基于格问题。格有两类：结构化格（如模格，module lattices）利用代数结构换取效率——密钥小、运算快，NIST 标准里的 ML-KEM（Kyber 系）和 ML-DSA（Dilithium 系）都建在这上面；非结构化格没有这些代数捷径，效率差但攻击面可能更少。

HN 用户 operation_moose 给了一个相当精辟的类比：标准委员会为了密钥尺寸选择了结构化格的"弱化版"，"有点像把 RSA 限制为只能用梅森素数而不是全部素数"——这个选择开辟了新的攻击面。Anthropic 的结果恰恰落在这个结构上：攻击利用的正是 2 次幂分圆环的代数结构。

这也是为什么评论区立刻有人问 "So DJB was right?"——DJB（Daniel J. Bernstein）等密码学家多年来一直警告不要把后量子安全的宝全押在格密码上。用户 twothreeone 总结：hash 树、NTRU Prime、McEliece 等非格方案此番都未受波及，而"几位重量级密码学家过去就指出过过度依赖格方案的危险"。

### 形式化：这次 AI 产出为什么可信度较高

GitHub 仓库显示，四篇论文的 132 条主定理和 190 条中间定理全部用 Lean 4 形式化并机器验证。几个细节值得展开：

- 算法定义在约 1000 行代码描述的"量子字 RAM"（quantum word RAM）计算模型上，运行时间就是该机器的步数；
- 定理"不假设任何猜想、不引用任何未形式化的已发表定理"——用到的引理连证明一起形式化；
- 验证只依赖三个公理（propext、Classical.choice、Quot.sound），由 Comparator 在 Lean 内核和独立内核 nanoda 中重放全部证明。

换句话说，"结果是否真的成立"这个层面已被机器证明接管，剩下的争议只在"结果意味着什么"。这是 AI 产出数学研究里少见的高标准交付。README 同时坦率承认：所有结果都是渐近性的，"对 ML-KEM 和 ML-DSA 的实际参数集，这些算法并不实用"。

### 哈希承诺的正确姿势：加 nonce，或者用 HMAC

事故的技术核心值得单独讲。发布 `SHA256(title)` 想证明"我提前知道标题"，隐含假设是标题不可猜测——但哈希函数的抗原像性（preimage resistance）只对高熵输入有效。标题这种低熵文本，安全性实际取决于候选空间大小：只要枚举所有"听起来像格密码论文"的句子，逐一哈希比对即可。

LLM 改变了这个游戏的成本结构。以前构造领域字典需要人力，现在一句 prompt 就能让模型生成成千上万个符合学术命名规范的候选标题。评论区用户 i2talics 的总结一针见血：发现密码漏洞的密码学家，"没有采用一项抵抗暴力破解的标准安全实践（也就是加盐）"，在现实里被"攻破"——堪称本次事件最有代表性的讽刺。

正确的构造有两种。第一种是隐藏盐值（nonce）承诺：

```bash
# 承诺阶段：nonce 用密码学安全随机数生成，且绝不提前泄露
nonce=$(openssl rand -hex 32)
echo -n "${TITLE}${nonce}" | sha3sum   # 公布这个哈希

# 揭示阶段：论文公开后，公布 TITLE 和 nonce
# 验证者重算哈希即可确认你提前知道标题
```

想事后伪造，就必须为给定的哈希值找一个能撞上的 nonce——在 SHA3 上等价于找碰撞，对足够长的随机 nonce 不可行。第二种是直接用 HMAC（带密钥的哈希消息认证码），Cloudflare 的 colmmacc 在评论区重申了他多年前的观点："校验和是一种糟糕的密码学知识承诺工具，应该用 HMAC"。

### 先行工作：这不是孤例

评论区用户 dhx 补充了背景：今年 5 月就有论文（Ming-Xing Luo 的 "Module Lattice Security (Part IV)"）声称对 ML-KEM-1024 存在多项式时间量子攻击，代价约 140 万物理量子比特 / 1400 逻辑量子比特；另一篇论文提出用猫量子比特（cat qubits）编译 Shor 算法，22593 个物理量子比特可在 3.14 天内分解 RSA-2048。CIRG 的脚注也澄清：Anthropic 的结果与近期利用 OpenAI 反证指数时间假说（ETH）得出的经典亚指数攻击是两条独立的线。换句话说，"格密码的渐近安全边际在收窄"是近两年多个独立工作共同指向的方向，Anthropic 只是最新、且因 AI 出身而最抓眼球的一个。

## 四、实践启示

**启示一：永远不要对低熵数据发布裸哈希。** "密码存储要加盐"的教训在这里以另一种形式重演。任何人类可读、有语义结构的"秘密"——文件名、标题、口令短语、API 描述——都应视为低熵数据，对其哈希前先拼接高熵随机 nonce。

**启示二：LLM 是字典攻击的完美引擎。** 传统字典攻击的上限是词表覆盖，LLM 的上限是"领域内合理文本的分布覆盖"。这次被还原的是论文标题，同样的手法对代码注释里的密钥提示、commit message 里的敏感词、错误信息里的内部主机名都适用。语义泄露面（semantic leakage surface）值得纳入威胁建模。

**启示三：承诺协议不要自己发明。** 想证明"我提前知道 X"，用 `H(X || nonce)` 并在揭示期公布 nonce，或直接用 HMAC。自造承诺方案是密码学工程里和自造加密算法同级别的禁忌。

**启示四：PQC 迁移照旧，按 CIRG 建议执行。** CIRG 的建议非常明确：继续推进向后量子密码的迁移——因为推迟迁移只会延长对 RSA/ECC 的依赖，而它们可被量子计算机用远少于新攻击所需资源的方式破解；采用现役标准时尽量选应用能承受的最高安全等级；部署混合方案（hybrid），把不同数学基础的算法组合使用（例如 ECDH + ML-KEM，评论区有人讨论换成 ECDH + HQC，公钥约大 4 倍）；做好密码敏捷性（crypto-agility），让单个算法可以快速替换；同时敦促 NIST 优先标准化更多非格方案（HQC 已是现成备选，另有 McEliece、基于哈希的 SLH-DSA 等多样化路线）。

**启示五："先存后解"（store now, decrypt later）的威胁模型没变。** 当前所有已知攻击——包括这个新的——都需要不存在的量子计算机。真正紧张的只有保密周期极长（十年以上）且不排斥赌上算力预期的对手。对企业而言，该迁移继续迁移，不必恐慌。

**启示六：敏感结果的披露机制需要专业流程。** Anthropic 提前两周向专家通报、配合第三方评估（CIRG 声明对此明确表示欢迎）是负责任披露的正面样本；但"预告的预告"式的预热、加上 Aaronson 那些标题党式的模糊博文，制造了一整周的 FUD。评论区用户 cmovq 的质问很有代表性："一家如此关注安全的公司，披露机制怎么这么差。"

## 五、社区讨论与争议

772 条评论大致分裂成几个阵营。

**"虚惊一场"派。** 用户 meindnoch 的总结获得不少共鸣："所以……这是个 nothingburger，RSA 依然坚挺。"用户 oh_no 进一步认为这是"LLM 用于安全"的一次胜利——毕竟结果由 AI 发现，而且顺带证明了它发现的不是致命漏洞。还有人调侃标题泄露本身："It wasn't leaked; it was computed"（不是泄露，是被算出来的）；"Can you pass the salt?"（把盐递我一下）；用户 jMyles 指出最深的讽刺："他们基本上把论文标题做成了工作量证明（PoW）"。用户 israrkhan 则贡献了全场最佳黑色幽默："如果后量子密码先于量子计算机破坏传统密码之前被打破，那可太好笑了。"

**"怒其不争"派。** 对 Anthropic 的批评集中在披露方式上：seydor 认为让谣言发酵多日而不做权威澄清"对 Anthropic 来说是可耻的"；damsta 更激进，"这种模糊帖该判刑"。对 Aaronson 的批评更尖锐：humblefly 列了三条——这是个遥远且被过度关注的理论结果；RSA-2048 谣言已被证伪；整个新闻周期由 Aaronson 不负责任地传播"AI 末日论"八卦而起。还有人往阴谋论方向猜：number78 注意到 Anthropic 股价下跌后突然爆出"惊人突破"；mpaepper 甚至怀疑这次公布的是个"调虎离山"的次级结果。

**技术争论派。** 除了前述 DJB 之辩和结构化格之争，还有几个实质问题：aphysically 关心 NTRU Prime 是否受影响、"small rank"限定词是否意味着 ML-KEM 只是安全边际缩水而非被破解（从 CIRG 声明看，后者是对的）；insanitybit 指出一个现实困境——ML-KEM 目前没有 FIPS 合规的替代品，合规体系内的迁移没有 Plan B；cryptoalex 则在评论区认真征询混合签名选型，倾向 ECDSA + SLH-DSA（基于哈希的签名被认为抗结构性攻击的能力更强）。

**-meta 派的自我反思。** 用户 redwood 抱怨满屏都是对人和公司品行的评论，"没人谈技术本身"——他的问题其实最要紧：Cloudflare 前一天刚发布的后量子就绪报告，是不是建立在一种可能不再"后量子就绪"的算法假设上？答案（从 CIRG 声明看）是：暂时不是。用户 idlewords 留下了一句流传很广的人物评语："Aaronson 是个悲剧人物——他有着完美适配这个时代的智力，却有着完全错误的脾气。"

## 六、总结与观点

这出戏其实是三个故事叠在一起。

第一个是正经的学术故事：一个 AI 系统发现了有意义的渐近密码分析结果，并且以"全部定理机器验证、仅依赖三个公理"的高标准交付——这是 AI 参与严肃数学研究的里程碑，值得记下来。

第二个是人的故事：两位真正的密码学家在最基础的"加盐"问题上栽了跟头，攻击工具恰好是 LLM。它提醒所有人：密码学实践的错误从来不是知识问题，而是习惯问题——专家知道 commitment scheme 的定义，但顺手写下的还是裸哈希。

第三个是传播的故事：从"实验室坐着炸弹"到"RSA 被破了"再到"标题被猜出来"，一周的 FUD 曲线里，唯一的权威信息源是最后才出现的 CIRG 声明和论文本体。这个教训属于所有 AI 实验室和研究传播者。

我们的判断：认同 CIRG 的核心结论——继续推进 PQC 迁移、选最高参数等级、上混合方案、保持密码敏捷；对"Anthropic 破解了加密"这类说法保持距离——渐近结果不等于实用威胁；但对"结构化格的长期安全边际正在收窄"这个方向性信号给予重视。后续值得盯三件事：攻击常数会不会从"银河级"逐步降下来、NIST 多样化标准（尤其非格 KEM）的推进速度、以及前沿 AI 实验室与密码学社区之间能否建立起不靠模糊帖运转的披露机制。

至于那两位发布裸哈希的知情者——用评论区的一条高票短评结束本文再合适不过：

> "It wasn't leaked; it was computed."

### 参考来源

- HN 讨论区（本篇主要依据，含原文转述）：https://news.ycombinator.com/item?id=50701252
- 原文（Scott Aaronson 博客，有 Cloudflare 防护）：https://scottaaronson.blog/?p=10405
- CIRG 技术评估声明（2026-11-30）：https://cirg.org/statements/1/
- Anthropic 论文仓库（Lean 4 形式化）：https://github.com/anthropics/formal-math/tree/main/lattices
- 卫报报道（2026-11-30）：https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers
