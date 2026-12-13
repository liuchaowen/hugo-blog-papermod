---
title: "PlainWeb：128 星的 Rust 实验，想把 URL、搜索和域名都变成 P2P 协议"
date: "2026-12-13T10:00:00+08:00"
description: "PlainWeb（pwb）是一个用 Rust 写的去中心化 Web 栈：自带浏览器、自有标记语言、onion 路由、盲签名信用经济与 CRDT 合并。本文拆解它的四层架构、信用与域名定价机制，并结合 Hacker News 121 条评论讨论它的真实边界。"
author: "Cheman"
slug: hn-show-hn-building-a-peer-to-peer-internet
source_article: "https://github.com/plainprince/pwb"
source_name: "Hacker News"
draft: false
tags: ["PlainWeb", "P2P", "Rust", "去中心化", "onion routing", "GitHub Trending"]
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

本文基于 [Show HN: Building a peer to peer "internet"](https://news.ycombinator.com/item?id=50864434) 的讨论与项目仓库 [plainprince/pwb](https://github.com/plainprince/pwb) 的解读与延伸，观点归纳自原文、README、设计文档及社区评论。

12 月中旬的 Hacker News 上出现了一个很久没见过的组合：一个人（或一个极小的团队）不只是发了一篇"我们要去中心化互联网"的宣言，而是把浏览器、标记语言、内容分发、搜索引擎、域名注册和一套信用货币全部写进了同一个 Rust workspace。这个帖子拿到 214 分、121 条评论，评论区从"这不就是又一个 Freenet"一路吵到"匿名网络必然被儿童色情淹没"——几乎把过去二十年 P2P 网络的所有老问题重新过了一遍。

项目叫 **PlainWeb**，仓库名 `pwb`。抓取时仓库有 128 star、12 fork、75 次提交，license 是 GPL-3.0。它的自我介绍密度高得吓人：onion 路由的域名、peer 见证的信用经济、盲签名隐私、基于 CRDT 的 gossip 网络合并，以及一个能打开自定义压缩 `.pwb` 包的浏览器。

## 一、事件背景

这个项目最容易被误读的地方，是它看起来像"又一个区块链浏览器"。实际上它跟链没有关系：没有共识算法，没有全局账本，没有代币发行。PlainWeb 想替换的是更底层的一组东西——URL、DNS、搜索引擎，以及"你必须租一台服务器"这件事本身。

README 的第一段就把立场摆明了：没有中心服务器、没有矿池、没有重复劳动，索引、排序、验证、域名分配全部由网络自身完成并按节点分片。官方命名空间是 `.plain`，里面是一组系统页面：`search.plain`、`register.plain`、`gossip.plain`、`nodes.plain`、`network.plain`、`chat.plain`、`help.plain`、`shortcuts.plain`、`devtools.plain`。用户站点则放在非官方命名空间里，包括 `.pwb`、`.non`、`.yep`、`.lam`、`.arch`、`.vio`、`.meh`、`.son`，甚至还有 `.org`、`.net`、`.com` 这些借用传统后缀的入口。

它火起来的原因大概有两个。第一是完成度：大多数"去中心化 Web"项目止步于一份白皮书或一个 demo 页面，而 pwb 里你能看到 512 字节定长 onion cell 的常量、Ed25519 签名的信封格式、BLAKE3 内容寻址的压缩容器、按 epoch 轮换的见证人选举、以及一套会随供需浮动的域名价格公式。第二是它自带一个"自我审计"文档 `docs/production-readiness.md`，里面用非常不客气的语气列过自己早年的问题，比如"默认配置下网络无法发现 peer、无法保留 peer、无法验证谁发送了什么、无法验证搜索结果、不使用 onion 传输"。一个作者愿意把这种句子写进仓库，反而让技术读者愿意认真看。

## 二、核心观点拆解

把 README 和 `docs/design/` 下的五份设计文档读完，可以把它主张的东西归纳成六条。

**第一，URL 和搜索引擎是历史遗留的中心化接口。** 今天你输入一个域名，背后是 DNS 根、注册商、CDN、爬虫和排名算法。PlainWeb 的做法是把这些都变成协议页面：搜索是 `search.plain?q=...`，域名注册是 `register.plain`，节点发现是 `nodes.plain` 和 `gossip.plain`。它不提供"一个网站"，而是让网络响应这些系统域名。

**第二，域名不是记录，而是需要用信用值竞得的稀缺资源。** `.pwb` 这类非官方域名要花 credits 注册，价格不是固定的，而是按最近 8 个 epoch 的注册流量和全网工作量滚动调整。这个设计的目的很明确：让抢注有成本，让价格随网络规模自动伸缩。

**第三，信用不能自己声明，必须由邻居见证。** 这是整个项目最核心的经济学设计。节点不保存自己的权威余额，而是由 `N` 个确定性选出的 peer 各自维护一份哈希链账本，提现或注册域名时需要 `k` 个见证人签名的 quorum certificate。默认 `k = 5`，邻居变少时阈值会缩小到已知 peer 数。

**第四，赚币和花钱必须解耦。** 如果见证人能看到"谁赚了币"和"谁花币注册了哪个域名"，那隐私就是空话。所以项目在账本之上叠了一层 Chaum 式盲 Schnorr 凭证：提现时用盲化后的挑战换签名，账本只记录金额和盲化证据，不记录凭证本身；赎回时用零知识所有权证明，把域名挂到一个全新的假名公钥上。

**第五，冷启动必须有一个可签名、可替换的入口。** PlainWeb 没有内置的 bootstrap 列表。陌生人加入网络的方式是抓取 `deploy/join.json` 这个签名过的 join descriptor，里面列出一个长期在线的 seed 节点，然后用 `plain://nodes.plain?connect=host:7921/<hex_pubkey>` 拨过去。README 特别强调：一个 seed 就够，加入之后 peer 之间会 gossip peer table，DHT 接管；额外 seed 只是容灾。

**第六，分区合并必须能自动收敛。** 两个孤立的网络集群重新连上时，域名注册表、价格观测窗口、凭证消费日志都要合并。这里用的是 CRDT：价格窗口按字段取最大值，域名记录按 `registered_at_epoch` 做 last-writer-wins，凭证日志取并集，超额授信的记录组按"最早 epoch 先淘汰"修复。

## 三、技术细节

### 四个 crate 的分层

整个 workspace 只有四个成员，边界划得很干净：

```text
pwb-core     共享层：wire 格式、密码学、UDP 传输、onion cell、DHT、系统域名解析
pwb-web      作者层：解析 .pml / .pss / .pjs，打包成 .pwb 产物
pwb-browser  浏览层：打开 .pwb，构建 DOM，跑 PlainJS，原生窗口渲染
pwb-node     节点层：托管站点、建索引、持币、注册域名、转发 onion cell、验证 peer 工作
```

浏览器不是"轻客户端"——它启动时会内嵌一个 node，加入 bootstrap peer 或局域网 peer，只维持到"够浏览"的程度。

### 传输层：先认证，再谈匿名

`pwb-core::net` 的每个 UDP 数据报是 `70 字节头 + 64 字节 Ed25519 签名 + 载荷`，头部带 magic `PWBNET01`、分片序号、总长度、单调递增的 per-sender 序列号和 unix 时间戳。载荷本身再用一次性 X25519 + ChaCha20-Poly1305 封给收件人。超过 1200 字节的消息切成最多 1066 字节的片段重组，限制是单消息 4 MiB、4096 片、30 秒 TTL、全局 8 MiB 预算。重放防护用每个发送者 64 个序列号的滑动窗口，未来时间超过 10 分钟的消息直接拒绝。

值得注意的是它区分了"信封认证"和"载荷签名"：信封只能证明"这个 UDP 包是谁发的"，但中继仍可能改写内容。所以 gossip 公告、分片查询、索引投递、分片响应、域名记录都各自带一层业务签名，而且签名的域分隔前缀都不一样（`PWBSHARDQ1`、`PWBROOMPOST1`、`PWBDOMAIN2` 等）。这是自研协议常漏的一层。

### Onion 层：定长 cell 与假流量

onion 实现是 Sphinx 风格，参数非常具体：`CELL_SIZE=512`、`MIN_HOPS=3`、`MAX_LAYER_SLOTS=6`、`PAYLOAD_MAX=118`。每个 cell 在链路上长得完全一样，所以观察者无法从包长判断查询类型、路径长度、跳数或载荷大小。超过 118 字节的请求会被拆成多个独立封装的 cell，重组时带上 `PON1`/`PON4` 标记、消息 id、总长、序号和计数。

路径规则里有两个细节值得一提。一是每条活跃路径必须有 3 到 6 个不同中继，中间还会随机插入若干 dummy relay，入口和出口保持不变；二是中间节点拿不到"我是不是最后一跳"的标志，只能看到 peel 之后的动作是 `FORWARD` 还是 `DELIVER`。另外它按指数分布发送诱饵包，用普通 `cell_kind 0` 和随机长度载荷，让假流量和真请求在链路上不可区分。

请求还可以带返回路径：发起者把自己出站路径去掉出口后反转，得到一串回程中继和入口跳的拨号地址。这样出口回复时只看到上一跳，永远不知道发起者地址。`chat.plain` 的 `onion` 模式就是先 `seal_message()` 再走三跳电路，中继和出口只能看到密封载荷。

### 内容格式：一个自包含的压缩容器

`.pwb` 产物是单文件，头部 41 字节：magic `PWBZ`、压缩版本、4 字节小端未压缩长度、32 字节 BLAKE3 摘要，后面是 zlib 流。解压上限 64 MiB，并且校验摘要，所以恶意构造的包不会无限膨胀。内容 ID 按"存储时的字节"计算，也就是压缩后的容器；未压缩的旧版 `PWB1` 仍然兼容。

作者签名是可选的，但一旦头部声明了 `author_pubkey`，就必须带 64 字节 Ed25519 签名，签名对象是"移除签名后的规范化 bundle"加上 ASCII 域标签 `PWB-AUTHOR-V1\0`。验证放在 `Bundle::deserialize` 里，意味着浏览器、节点托管、CLI、索引器全都会强制检查，而不是只有显示标题的 UI 检查一下。

### 信用系统：把"工作量"定义成可验证的服务收据

`pwb-node::credit` 里定义四种服务收据：`QueryReceipt`（请求方挑战 nonce，TTL 绑定，一次性领取）、`IndexReceipt`（对 bundle 字节的 BLAKE3 内容 ID，加上从存储词项重新推导的 `canonical_term_hash`）、`RelayReceipt`（窗口号、cell 数、字节数、cell 哈希链头）、`RendezvousReceipt`（窗口号、接纳新节点数、peer table 字节数、事件链头）。

铸造的顺序被写死成：epoch 轮换 → 每服务冷却 → 流量地板 → epoch 上限，然后才记账。`authorize` 会从"未计入信用的已验证字节"里扣掉 `amount × traffic_per_credit`，所以信用永远跑不过实际观测到的流量。默认地板是 64 字节换 1 credit，转发则按整 KiB 结算（默认 1 credit/KiB），保证中继至少能自给自足。

账本这一层更绕。节点不知道自己的余额，余额由 `BLAKE3(NodeID || Epoch)` 决定的分片坐标选出 `N` 个见证人保存，见证人按与分片键的 XOR 距离排序，每个 epoch 轮换，且主体永远不能给自己作证。每份 `AttestorLedger` 是一条按主题哈希链的历史，拒绝自记录、epoch 回退、重复证据和透支。`QuorumCertificate` 聚合 `k` 个对同一陈述的签名，校验 quorum 大小、邻居成员资格、签名者互异、无自我担保。

这里有个很诚实的注脚：默认邻居集合来自"接收方当前的 peer 视图"，对一个新节点来说是循环论证——它唯一的 peer 可以伪造一份自洽的证书。所以提供了 `--trust-anchor` / `PWB_TRUST_ANCHORS`，把 peer 视图替换成运营者钉死的锚点，阈值变成 `min(5, anchors)`。文档也承认：锚点身份必须独立于 seed 链接发布，否则钉住没有意义。

### 域名定价：一个纯整数的滚动平均控制器

`RollingPricing` 保留 8 个 epoch 的观测，每个 epoch 记录 `registrations`、`network_work`、`node_count`。价格每个 epoch 向 `price × demand / supply` 移动 1/4：

- 需求 = 最近注册流 vs 目标值 `TARGET_REGS_PER_EPOCH=4`
- 供给 = 单节点工作容量 × 网络广度，即 `network_work / node_count` 对 `BASELINE_WORK_PER_NODE=1000`，以及 `node_count` 对 `BASELINE_NODES=10`
- 结果夹在 `[MIN_CLAIM_PRICE=10, MAX_CLAIM_PRICE=10_000]`

新引擎从 10 credits 起步。这个数字不是随便定的：托管一个至少 640 压缩字节的 bundle，索引奖励刚好能覆盖第一次注册；更小的 bundle 就得靠回答查询或转发 cell 慢慢攒。

### CRDT 合并

`RollingPricing::merge` 对同一 epoch 的观测按字段取最大值（所以重复 gossip 不会抬高需求），只保留最近 8 个 epoch，基础价格取两侧最大值——一个分区里已经确立的成本不会被另一个分区悄悄降低。

`DomainRegistry::merge` 按 `registered_at_epoch` 做 LWW，平局用 owner 公钥字节打破；对引用同一 `(owner, funding.head)` 的超额授信组，按"最早 epoch 先淘汰、然后按域名"的顺序驱逐，再做一次跨 head 的 per-owner 累计；凭证消费日志取并集，保证同一张 bearer voucher 不能在重新合并的网络里被花两次。这三个操作满足交换律、结合律、幂等性，是标准 CRDT 的要求。

### 最小可运行路径

README 给的四条命令，从打包到浏览到起节点：

```bash
# 把站点目录编译成 .pwb 包（demo_site 不存在会自动生成）
cargo run -p pwb-web -- demo_site demo.pwb

# 浏览系统域名；搜索、取内容、解析 .pwb 默认走 onion 电路
cargo run -p pwb-browser -- "search.plain?q=untrackable"

# 打开内置欢迎页
cargo run -p pwb-browser -- welcome.plain

# 起一个无服务器节点；不带参数会读 deploy/join.json 自动加入公共 seed
cargo run -p pwb-node
```

想手动配对两个节点，就跑第二个终端，把第一个节点打印出来的 `plain://nodes.plain?connect=...` 链接贴进去：

```bash
cargo run -p pwb-node -- --connect "plain://nodes.plain?connect=127.0.0.1:9000/0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

配对之后可以直接在浏览器打开 `chat.plain`，或者用守护进程的 stdin REPL：

```bash
cargo run -p pwb-node -- --connect "<link>" --chat 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef --chat-via direct
```

每条消息都有确认：peer 在 8 秒内回 `ChatAck` 就标 ✓，超时标 ⚠。公共房间则是 flood 模式：

```bash
cargo run -p pwb-node -- --connect "<link>" --room lobby
```

房间消息由作者签名后泛洪，每个持有者向除来源外的所有 peer 转发，消耗作者的 8 跳预算；非成员也会转发，但只有成员存储。去重同时依赖 `(author, id)` 摘要集（上限 4096）和跳数预算，两个机制任意一个都能终止循环。

## 四、实践启示

**第一，做 P2P 先把"身份、寻址、传输"三件事做对，再谈经济激励。** pwb 的 `production-readiness.md` 记录了一次很有价值的事故复盘：早期版本的信封是未认证的明文 JSON，LAN 发现绑了一个实际没监听的端口，peer 五分钟就过期，`send_to` 还会把消息塞回本地队列。这些不是理论缺陷，是"看起来能跑"的 demo 和"真的能连"的网络之间的差距。作者后来把签名信封、分片重组、Ping/Pong 拨号验证、内容 ID 校验逐条补上，测试数从 389 涨到 433。

**第二，把"工作量证明"换成"服务收据"是个值得借鉴的思路。** 不烧算力，而是让节点交出可验证的服务证据：查询有请求方签名的挑战 nonce，索引有内容哈希和词项哈希，转发有哈希链和字节计数，seed 有"从未认证过的新节点"计数。每一类收据的域分隔前缀不同，避免了跨类型重放。这比"质押代币"更贴近真实资源消耗。

**第三，隐私是一串明确的取舍。** 项目把 `--direct` 的后果写得很直白：它会把这台机器的地址暴露给通信对端。反过来，onion 默认开启意味着首屏和搜索会慢一些。社区评论里有人问"这套东西的延迟和开销是多少"，其实文档已经间接回答了——每跳 512 字节定长、载荷上限 118 字节、消息按 4 KiB 或 48 KiB 填充，带宽放大是设计的一部分，不是 bug。

**第四，冷启动方案要承认"有一个种子"这件事。** 很多去中心化项目在这一步含糊其辞，pwb 的处理是：seed 列表放在签名过的 `deploy/join.json` 里，加 seed 必须由维护者用 release key 重签，你自己重签的版本会被钉住旧 signer 的客户端拒绝。这是中心化，但属于"可审计、可轮换、可撤销"的中心化，比假装没有入口更诚实。

**第五，CRDT 不是万能药，它只解决"能收敛"，不解决"收敛得对不对"。** 域名合并的 LWW 会让后注册者胜出，超额授信靠驱逐修复，凭证日志靠并集防双花。这些规则都能保证最终一致，但一致的结果是否符合运营者预期，需要额外的治理层。项目自己也把"开放网络的女巫经济学"列进了"本地 checkout 无法诚实完成"的清单。

## 五、社区讨论与争议

121 条评论里，技术讨论的比例其实不高，大部分火力集中在治理和滥用上。

**最热的一条**是那个经典二选一：要么你做一个对全世界开放的匿名 P2P 网络，那它必然被非法和 immoral 的内容填满；要么你退回到"基于信任网络的小型封闭 VPN"，让朋友之间共享东西。这条评论的潜台词是：问题不在技术，在人。

**反驳也很直接**：一个开放自由的世界本来就允许非法行为存在，关键是有没有足够的调查和起诉工具（比如搜查令）来防止失控。另一位补充得更准确：真正的问题不是"可能"，而是"必然有人故意投毒"——为了把不受控的协议搞臭、推动它被立法禁止。

**"为什么不用现成的"** 是出现频率最高的质疑：I2P、Freenet、ZeroNet、Tor、DN42、Freifunk、BitTorrent，甚至有人提到 Radicle。支持者有个有意思的观点：Radicle 的"opt-in mirroring"其实已经能拼出一个基础 P2P 互联网——每站是一个装满 Markdown/HTML 的 repo，只镜像你认可的内容，不必承担别人塞给你的数据。这恰好对应 pwb 没解决的那个问题：在 Kademlia DHT 或区块链式存储里，你被期望托管未经策展的内容；而在 CRDT 里，你可以把"我认为这个好"绑定到"我的设备会和 peer 一起保证它不消失"。

**"中心化 seed 悖论"** 也被点名：如果你能承诺"不删除别人的内容"，那这个协议到底有多 P2P？更技术的一版是：所有 P2P 覆盖网络都依赖某种 bootstrap，BitTorrent 的 DHT 也需要几十个已知节点；这些服务器不传输内容，只给 IP 列表，但"谁决定列表里放谁"仍然是单点。

**"可读域名"** 是另一个高频痛点。有人指出，对非技术用户来说，公共互联网真正有用的东西是 human-readable DNS——人们需要能读、能对应到某个实体的地址，而这通常需要一个中心化注册机构来保证唯一性，恰好与项目的存在理由冲突。评论里提到 Namecoin 作为前车之鉴，也有人反驳说"搜索比 DNS 重要，标题标签加好搜索就够了"。

**最刺耳的一条**直接冲着工程 credibility 来：README 写得像 LLM 生成的、提交没有签名、"这个仓库不是 AI slop 的倾倒场"这句话本身就很讽刺。紧接着有人补刀："我见过太多 vibe-coded 的加密代码，看起来没问题，实际上很糟，你不是安全专家就看不出来。"这条批评对 pwb 尤其致命，因为它整个卖点就是密码学协议。也有人替它说话：至少它把 `production-readiness.md` 公开了，还把"独立安全审计"明确列为未完成项。

**关于采用门槛**，有一条总结得很到位：一键安装独立程序、可以临时运行而不必长期在线、能穿透 NAT、有主流语言的包。缺任何一条都进不了大众市场。下面立刻有人反驳：Web 已经把门槛抬到"点一下就能启动，不能有安装步骤"——没人会为了看一个网页先装一个 App。这既是 pwb 自带浏览器的最好辩护，也是它最大的推广障碍。

## 六、总结与观点

PlainWeb 不是"马上能用"的产品，更像一份写得非常密的协议设计稿，外加一个能跑起来的参考实现。它的价值在于把去中心化 Web 的每一个硬问题都摆到台面上，并给出了具体的、可检验的答案：512 字节定长 cell 怎么防流量分析、服务收据怎么防止信用通胀、盲签名怎么让"赚"和"花"不可关联、两个分区合并时域名冲突怎么收敛。

我认同的部分是工程态度。愿意公开"我们的 cross-node 功能曾经全是假的"、把 433 个测试和未完成项列成清单、把 seed 的中心化讲清楚，这些在一个充满白皮书的领域里是稀缺品。对中国开发者尤其有参考价值：如果你要设计一套带激励的分布式系统，`credit.rs` 里"流量地板先于记账"的顺序、`ledger.rs` 里"主体不能给自己作证"的约束、`domain.rs` 里"价格每 epoch 只走 1/4 缺口"的保守控制器，都是可以直接借走的模式。

我保留的部分是网络效应与治理。技术上的 P2P 可以靠代码完成，社会层面的 P2P 不行。评论区那场关于匿名与滥用的争论没有答案，而 pwb 目前的回答基本是"把过滤留给客户端"——这在一个有 128 个 star 的仓库里可以接受，在一个有 1 亿用户的网络里不可以。再加上"可读域名"和"零安装"这两个采用门槛没有解决，它短期内更可能停留在技术圈的自娱自乐。

值得继续关注的有三点：盲签名凭证与 k-of-N 见证账本的组合是否会成为其他项目的参考实现；`deploy/join.json` 这种"签名引导描述符"能否演化出更成熟的种子治理流程；以及作者承诺的独立安全审计什么时候落地。在那之前，把它当成一份优秀的分布式系统教材来读，比当成一个可以迁移过去的平台要靠谱。

项目地址：<https://github.com/plainprince/pwb> ｜ 讨论：<https://news.ycombinator.com/item?id=50864434>
