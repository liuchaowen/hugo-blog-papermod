---
title: "为开放权重模型统一 BitTorrent infohash：Pirate Face 确定性打包规范解读"
date: "2026-12-14T20:05:00+08:00"
description: "同一个模型文件夹，用不同工具打包会得到不同的 infohash，导致本可互助的节点分成两个洪流。Pirate Face 的 PACKING_SPEC 把 piece 大小、文件排序、padding 命名、v1/v2 混合布局等自由项全部钉死，并给出参考实现与离线测试向量。本文拆解这套规范的技术细节、设计取舍，以及 Hacker News 上关于 Unicode 规范化、命名与元数据的争论。"
author: "Cheman"
slug: hn-deterministic-bittorrent-infohashes-open-weights
source_article: "https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md"
source_name: "Hacker News"
draft: false
tags: ["BitTorrent", "Pirate Face", "open-weight models", "BEP 52", "打包规范", "Hacker News"]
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

本文基于 <https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md> 的解读与延伸，观点归纳自原文及 Hacker News 讨论（<https://news.ycombinator.com/item?id=50876782>）。

一个几百 GB 的模型文件夹放在那里，字节没变，换一台机器、换一个工具重新做种，结果可能得到一个完全不同的 BitTorrent infohash。两个 infohash 各自成团，互相看不见，种子数被劈成两半——这就是这篇规范想解决的问题。

## 一、事件背景

引发讨论的是 `pirateface/pirateface_cli` 仓库里一份 238 行、约 11 KB 的文档 `docs/PACKING_SPEC.md`，标题直白：Packing Standard。它在 Hacker News 上拿到 307 分、42 条评论，热度不算顶流，但话题很具体——**给开放权重模型（open-weight models）定一套可以逐字节复现的 BitTorrent 打包规则**。

Pirate Face 本身是一个把 Hugging Face 上的模型用 BitTorrent 分发的项目，站点的口号是 "Help keep open-weight models free"，文档开头给的安装与做种命令也是这个口吻：

```sh
uv tool install pirateface
pirateface seed --budget 10GiB
```

按仓库 README，它的 CLI 提供 `pf download org/model`、`pf seed org/model`、`pf submit`、`pf work` 等命令，并且可以装成一个 hook，让 `transformers`、`diffusers`、`hf download` 在拉模型时自动优先从 swarm 取文件，取不到或节点卡住再回落到 Hugging Face。换句话说，它不是又一个网盘，而是试图把模型分发接到 BitTorrent 的 DHT 与 peer 网络上去。

这件事的技术难点不在于"能不能做种"，而在于**做出来的种子是不是同一个**。BitTorrent 的 infohash 是 info 字典的哈希，而 BEP 47（padding files）和 BEP 52（BitTorrent v2）虽然把这个字典的结构标准化了，却在若干细节上留了自由度：piece 大小怎么选、文件按什么顺序排、pad 文件叫什么名字、单文件是否也走多文件布局、v1 和 v2 是否混合。规范开头就把后果写明了：两个都"合规"的工具可以把同一个文件夹打成不同的 infohash，同一 infohash 的节点找不到另一边的节点，swarm 分裂，两边各自的做种者都变少。

模型越大，这个分裂越贵。一个 70 GiB 的模型如果被劈成两个互相不可见的 swarm，意味着双份带宽、双份磁盘、双份做种时间，而且镜像站、缓存、离线校验全都对不上号。于是这份文档选择不再讨论"应该怎么设计协议"，而是直接把自由项焊死，并给出一个可以拿来对答案的参考实现。

## 二、核心观点拆解

原文没有长篇论证，更像一份工程标准。把它的主张拆开，大概是五层意思。

**第一层，infohash 是身份，不是校验和那么简单。** 只要 info 字典里有一个字节不同，v1 的 `btih` 和 v2 的 `btmh` 就同时改变。于是"同一个模型"在协议层面变成了两个不相干的对象。文档里所有规则围绕的都是同一句话：让同一份内容只有一个身份。

**第二层，歧义来自规范没写的地方，而不是写错的地方。** 文档列出的分歧点都很朴素：piece 长度、文件顺序、pad 文件名、布局。它们单独看都不影响数据正确性，合在一起却决定了 infohash。这一点在评论区还被追问过一次——"torrent 本来就是哈希树，为什么还要专门为模型权重搞一套？"回答是：传统 v1 是一张扁平的 SHA-1 摘要表，不是树；BEP 52 才是树，而且普及度有限。更关键的是，即使有树，也只解决"这份数据是否完整"，不解决"两份打包结果是否算同一份"。

**第三层，用"参考实现 + 测试向量"代替口头约定。** 规范的合格标准写得很硬：info 字典必须与参考混合打包器 `seed/hybrid.py @ e1c7dcc` 的输出逐字节一致（byte-identical）。文档甚至附了一段不到 50 行的 Python，构造两个文件 `a/b`（16385 个 `x`）和 `a.txt`（`hello`），断言 info 长度为 442 字节、`btih` 为 `d43217e5...`、`btmh` 为 `d32a8c1e...`。这比"请按此规则实现"有用得多：任何语言、任何工具，只要能对上这三个值，就算实现了同样的东西。

**第四层，确定性是一种经济杠杆。** 把 swarm 合并之后，做种者的上行带宽可以被更多下载者复用；`pf seed --upgrade` 还能把老的 v1 种子重新挂成 v1+v2 混合，让老客户端和新客户端都能连上同一条洪流。作者显然希望这种"1+1>1"的效应成为别人愿意遵守规范的动力，而不是靠行政式呼吁。

**第五层，身份范围被明确限定在 info 内。** `announce`、`announce-list`、`piece layers`、`url-list` 这些字段不进 info，所以换 tracker、加 web seed、换镜像地址都不改变 infohash。这个边界划得很清楚：tracker 是寻路信息，info 才是内容身份，两者不应混为一谈。

不过原文也留下了一个值得追问的缝隙：**文件集合本身由"流程"决定**。文档把选择规则分成三种——staged（`pf submit`、未列出的 `pf seed`）会排除点文件、`__pycache__`、`id_rsa`、`.pem/.key/.incomplete/.lock/.part`；unstaged 包含所有文件，只排除顶层 `.pad` 目录；`pf work` 则严格按站点租约给出的清单打包。三种流程对同一个目录可能得到不同的文件列表，而文件列表进 info。规范统一的是"打包算法"，没有统一"打包哪些文件"，这一点在后面的讨论里会再回到。

## 三、技术细节

### 1. info 字典：六个键，一个都不能多

规范要求 `info` 恰好包含六个键，并按原始 UTF-8 字节的字典序排序：

| 键 | 内容 | 位置 |
|---|---|---|
| `file tree` | v2 文件列表，叶子带 merkle root | Section 5 |
| `files` | v1 文件列表，含 pad 文件 | Section 5 |
| `meta version` | 固定为 2 | Section 1 |
| `name` | 根目录名 | Section 2 |
| `piece length` | piece 字节数 | Section 4 |
| `pieces` | v1 的 SHA-1 piece 摘要串 | Section 5 |

由此得到两个身份：`btih = SHA1(bencode(info))`，40 位小写十六进制；`btmh = SHA256(bencode(info))`，64 位小写十六进制，magnet 里写作 `urn:btmh:1220<v2>`。bencode 也被钉死成规范形式：整数 `i<十进制>e` 不允许前导零，字符串 `<长度>:<字节>`，字典键按原始 UTF-8 字节序排，列表按给定顺序。任何"格式化得更漂亮"的编码都会直接改变哈希，所以这不是风格问题。

### 2. 布局与排序：单文件也走多文件

混合种子（`meta version: 2`）一律采用多文件布局，使用 `files` 加 `file tree`，绝不使用 v1 的单文件 `length` 写法，**即使只有一个文件**。`info.name` 取文件夹或仓库的 basename，例如 `author/model` 取 `model`，而不是 `author--model`。这一条解决了评论区那个"单文件模型要不要套一层文件夹"的疑问：不用套，但也仍然不是单文件 torrent。

排序规则是这份规范里最容易踩坑的细节：路径先按 UTF-8 拆成组件列表，再逐组件按字节比较，而不是把整条路径拼成字符串比较。文档给的例子非常典型：

```text
a/b    -> [b"a", b"b"]
a.txt  -> [b"a.txt"]
```

逐组件比较时 `a/b` 在前；整体字符串比较时反过来，因为 `.`（0x2E）小于 `/`（0x2F）。差一个字符，整个 `files` 顺序变化，两个 infohash 全变。做过跨平台归档的人对这种"看起来无所谓、实际上决定哈希"的规则应该不陌生。

### 3. piece 长度：只由总大小决定

piece 大小不按文件数、不按模型结构、也不按"经验值"，只由未加 padding 的文件字节总和决定：

```python
BLOCK = 16384
MIN_EXP, MAX_EXP, TARGET_PIECES, MAX_PIECES = 18, 26, 2000, 57_000

def piece_length(total_size):
    exp = MIN_EXP
    while exp < MAX_EXP and total_size / (1 << exp) > TARGET_PIECES:
        exp += 1
    while total_size / (1 << exp) > MAX_PIECES and exp < MAX_EXP + 2:
        exp += 1
    return 1 << exp
```

指数从 18（256 KiB）起步，先保证 piece 数不超过 2000 左右，再在极端大小时放宽到 57000 附近，上限可以到 2^28（256 MiB）。按这个函数，1 GiB 模型用 1 MiB piece，8 GiB 用 8 MiB，32 GiB 用 32 MiB，70 GiB 落到 64 MiB；文档表格里 256 KiB 对应的上限是 524,288,000 字节（500 MiB），与算法一致。两个常数原文没有解释来历，但从数字上能看出意图：piece 太少会让每个 piece 过大、单点失败代价高，太多则 v1 的 `pieces` 字符串会变长——57000 个 20 字节摘要约 1.1 MB，正好是 torrent 元数据还愿意传下去的量级。

### 4. BEP 47 padding：v1 才需要，且两边约定不同

当真实文件多于一个时，v1 的哈希流要把每个文件补齐到 piece 边界：`pad = (-size) % plen`，补零字节，并在 `files` 中紧跟该文件插入一条 `{"attr": "p", "length": pad, "path": ...}`。pad 条目只出现在 `files`，不出现在 `file tree`。单文件种子不加 pad，最后一个 chunk 按实际长度哈希。

真正麻烦的是 pad 文件的名字。文档承认线上同时存在两种约定：

- indexed：`[".pad", f"{n}-{pad}"]`，`n` 从 1 开始，这是 `hybrid.py` 的做法；
- bare：`[".pad", f"{pad}"]`，这是 BEP 47 / libtorrent `create_torrent` 的做法。

`files` 在 info 里，所以 pad 名不同，即使 `pieces` 与 `file tree` 完全一样，infohash 也不同。想复现一个已存在的种子，必须匹配它原来的约定。这是规范里罕见的"为了兼容现实而保留两种答案"的地方，也说明作者对生态现状有清醒认识：确定性和向后兼容，有时候只能各让半步。

### 5. BEP 52 merkle：16 KiB 叶子，piece 根，piece layers

v2 给每个非空文件单独建树：

- 叶子是 16 KiB 块的 `SHA-256(block)`，最后一块可以短；
- `merkle(nodes, pad)` 先用 `pad` 补到 2 的幂，再逐层两两拼接哈希，得到 32 字节根；
- 常量 `per_piece = plen // 16384`，`ZERO = bytes(32)`，`piece_pad = merkle([ZERO] * per_piece, ZERO)`。

文件大小决定存什么：

| 文件大小 | `pieces root` | `piece layers[pieces_root]` |
|---|---|---|
| `size == 0` | 不写 | 0 |
| `0 < size <= plen` | `merkle(leaves, ZERO)` | 不写 |
| `size > plen` | `merkle(piece_roots, piece_pad)` | 各 piece 根的拼接 |

超过一个 piece 的文件，先算每个 piece 的根（完整的 piece 直接 `merkle(piece_leaves, ZERO)`，最后一个不足的 piece 先补 `ZERO` 到 `per_piece`），再用 `piece_pad` 归并成文件根。`piece layers` 位于 info 之外，键是原始 32 字节根，值是不加 padding 的 piece 根串——这也是为什么它不影响 infohash，却必须随 torrent 一起传，否则 v2 客户端无法按 piece 校验。

### 6. 测试向量与一次实际复跑

文档给了两组来自线上的真值，可用 `https://api.pirateface.co/api/torrents/<v1>.torrent` 拉取，要求 `User-Agent: pirateface/0.2.50`：

- `DeepNarra/Paham`，9 个文件、9 个 pad，bare 命名，总大小 21,118,717 字节，piece 256 KiB（88 pieces），`btih` 以 `c7675652` 开头，`btmh` 以 `b6f5d19e` 开头；
- `unsloth/Qwen4-35B-A3B-GGUF`，61 个文件、61 个 pad，indexed 命名，总大小 992,164,357,110 字节，piece 64 MiB（14,811 pieces），`btih` 以 `235f158a` 开头，`btmh` 以 `9c770b75` 开头。

我把文档里那段离线校验代码按原样复跑了一遍（`a/b` 为 16385 个 `x`，`a.txt` 为 `hello`，根名 `golden`），输出确实是 442 字节，两个哈希也分别为 `d43217e5af66216a8e48ce8c10d05fd9d2aa1909` 和 `d32a8c1e6387e894af6f1edea849b007500cd690e549a847f52abc1355b2df98`。这说明测试向量不是示意，而是可以直接当单元测试用的断言。

## 四、实践启示

**给做种和镜像的人。** 最直接的动作是别再用各种"顺手"的工具重新打包老模型。`pf seed --upgrade` 提供的是把 v1 种子重新挂成混合种子的路径，这样老客户端拿到的还是原来的 `btih`，新客户端能走 v2 的分片校验；如果自行重打包，必须先确认 pad 命名约定与原始种子一致，否则就是新开一个 swarm。README 还提到按默认开启的 `--per-file`，对 1 MiB 以上的文件分别建 swarm——这对"只缺一个 shard"的场景很实用，但也意味着站点上的 swarm 数量会显著增加，做种者要理解自己到底在给哪个 infohash 供血。

**给写打包/校验工具的人。** 这份文档最值得抄的不是代码，而是工程方法：把模糊空间列出来，逐条定值，给参考实现，给跨实现的测试向量，再给一个"逐字节一致"的验收条件。如果自己团队在定义类似的归档格式，可以照这个骨架做。另外要特别测试排序和 bencode：把 `a/b` 与 `a.txt` 放进用例，把非 ASCII 路径放进用例，把空文件、恰好等于 piece 边界的文件放进用例，否则很容易在"合规"的自我认知里产出不同哈希。

**给下载和验证的人。** infohash 保证的是"这堆字节与打包时一致"，不保证"这堆字节来自官方"。README 明确说，文件在信任之前会用 Hugging Face 的 SHA-256 校验；离线且没有 HF 指纹时，才退回到 torrent 自身的 piece 哈希。这个顺序是对的：piece 哈希只能防传输损坏和中间人替换，不能防"从一开始就打包了另一份权重"。做推理部署的团队应保留一层来源校验，尤其是模型带自定义代码或 `trust_remote_code` 的场景。

**给模型发布者。** 打包范围包括仓库里的 model card、配置、tokenizer 等一切进包文件，所以改一行 README 就会换一个 infohash。这既是特性（内容身份严格），也是负担（文档更新会把 swarm 打断）。实践中可以把权重分片与可变元数据分开分发，或者接受"每次发版就是新 swarm"的事实并保留旧种子。评论区的批评正是指向这里：要不要把 weight、architecture、metadata 拆成不同层级的身份，值得规范下一版考虑。

**给企业内的合规同事。** 名称里的 "pirate" 和站点与 Hugging Face 相似的视觉，确实容易在审计时触发额外解释成本。这是传播问题，不是技术问题，但会实际影响采用。

## 五、社区讨论与争议

**Unicode 规范化。** 讨论里最技术的一条支线：有人提议强制某种 Unicode 规范化形式（NFC/NFD），理由是 precomposed 与 decomposed 字符、以及外观相同的字形（类似 IDN 里的 homograph 攻击）可能造成混淆和碰撞。反方的反驳很直接：归档要保真，原始字节里有差异就应该保留差异，规范的目标是"不一样就哈希不一样"；如果先做规范化，反而可能让两份字节不同的归档得到同一个哈希，等于把攻击面从"看着像"变成"哈希相同"。还有人提出折中：把规范化做成打包前的可选 pass/fail 检查，让作者自己决定要不要拒绝，但不要写进哈希计算本身。这个分歧本质上是"哈希是内容指纹还是规范化标识"的路线之争，短期内不会有共识，但规范选择字节论是有道理的。

**名字与商标。** 多条评论建议改名："pirate" 在雇主、供应商、运营商那里会被当成 AUP 风险；"face" 又像在蹭 Hugging Face。反驳者认为这只是一种戏仿，服务形态不同，而且被讨论本身就是传播；也有人引用商标混淆的判定标准，认为不同服务、明显戏仿不构成侵权。回复里则解释说，这个名字是刻意的，因为它能让人一眼理解"人与人之间共享模型"的概念，是双刃剑但目前利大于弊。顺带还有一条提醒：如果真分发受版权限制的权重，法律风险跟名字无关（这属于社区立场，不是原文观点）。

**"为什么不用海盗湾".** 有人认为 BitTorrent 生态已经足够成熟，缺的只是文化和法律上的正当性，不需要新站点。回应集中在可用性与社区：海盗湾在很多地区被运营商封锁、随时可能下线，而且混杂大量无关内容，"给本地模型用的站点"应该有更干净的讨论环境和更明确的目录；另外同一份 torrent 完全可以同时发到多个站点，不存在二选一。

**"为什么非得有这份规范".** 除了前面"v1 是扁平摘要表"的纠正，还有人问"确定性生成不是还得把整份数据读一遍吗"。这个质疑其实点在成本上：`pf work` 确实要流式读取并哈希全部权重，文档提到它可以把 Hugging Face 的流直接读进内存建种子、不落盘，并按文件保存断点。对 TB 级模型来说，这是一次昂贵的 IO，但如果能让后续所有分发者复用同一个 infohash，这笔前置成本是划算的。规范没有承诺"零成本取得身份"，它承诺的是"一次计算，全网一致"。

**元数据导致 swarm 碎片化。** 有评论指出，把可变的 model card 打进同一个种子，会让"权重完全相同、只有 README 不同"的两个版本变成两个 swarm，建议分离权重、架构、元数据的身份。这个质疑没有被文档直接回应，但它和前面"文件选择随流程而变"是同一类问题：**规范统一了算法，却没有统一"什么算同一个模型"**。

**站点体验与双用途语气。** 也有人不喜欢站点需要账号、README 渲染质量差，认为这类目录本该只是一张表加一堆 `.torrent` 链接；另一些评论则用玩笑语气回应"dual use"的暗示，说自己反正会做种。这些情绪说明项目还处在早期：技术文档的可信度高于站点产品的完成度。

## 六、总结与观点

我认同这份规范的核心判断：在去中心化分发里，**"同一份内容只有一个身份"比"协议支持什么功能"更基础**，而它恰恰是最容易被"各实现各的"悄悄破坏的地方。把 piece 长度写成总大小的纯函数、把路径排序细化到组件、把 bencode 的每个字节约束住、再附上可执行的测试向量——这些工作不炫技，但它们是能让不同团队的结果对上的唯一办法。作者还愿意承认线上存在两种 pad 命名并给出兼容路径，这种务实比追求"唯一正确"更有价值。

保留意见有三点。其一，规范把合格线定在"与某个 commit 的参考实现逐字节一致"，等于把标准的部分定义权交给了一份代码；标准自身的版本演进、以及第二个独立实现出现后如何裁定分歧，文档没有回答。其二，文件集合由流程决定，说明"确定性"目前只在单条流程内成立，跨流程仍可能产生不同 infohash，这和它想解决的 swarm 分裂是同一类风险。其三，社区提出的 Unicode 规范化、元数据分离都是真实存在的边界问题，规范选择"只管字节"在安全上更稳，但用户体验上的混淆并不会因此消失。

如果你在做模型镜像、推理集群的制品管理、或者任何大文件 P2P 分发，这份文档值得完整读一遍，特别是第三节的排序例子和第五节的 merkle 规则——它们能帮你提前避开那些"测试全过、上线哈希对不上"的坑。至于 Pirate Face 这个项目本身，技术上它给出了一个可验证的答案，生态上能否让足够多的工具跟进，则要看接下来的采用情况。

- 规范原文：<https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md>
- 项目仓库：<https://github.com/pirateface/pirateface_cli>
- HN 讨论：<https://news.ycombinator.com/item?id=50876782>
