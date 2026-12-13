---
title: "Home Assistant 紧急更新 2026.12.2：一个 JSON 库漏洞，如何波及整个智能家居生态"
date: "2026-12-13T13:00:00+08:00"
description: "2026 年 12 月 11 日，Home Assistant 发布 2026.12.2 紧急安全更新，起因是底层 JSON 库 orjson 被曝出可导致任意代码执行与反序列化投毒的高危漏洞。本文梳理事件时间线、漏洞技术细节、迁移方案，以及 Hacker News 上围绕升级体验与项目治理的真实争论。"
author: "Cheman"
slug: hn-critical-security-update-in-home-assistant-2026-12
source_article: "https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/"
source_name: "Hacker News"
draft: false
tags: ["Home Assistant", "orjson", "供应链安全", "Python", "开源"]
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

本文基于 [Home Assistant 官方公告](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)、[Trail of Bits 的漏洞披露文](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) 以及 [Hacker News 讨论区](https://news.ycombinator.com/item?id=50867211) 的解读与延伸，观点归纳自原文及社区讨论。

2026 年 12 月 11 日，Home Assistant 发布了一篇标题相当直白的公告：《Critical security update in Home Assistant 2026.12.2》。没有新功能，没有 UI 改版，只有一句话的核心诉求——**现在就升级**。触发这次紧急发版的，不是 Home Assistant 自己的代码出了洞，而是一个藏在依赖树深处的 Python JSON 库：`orjson`。

这条消息在 Hacker News 上拿到 198 分、142 条评论。讨论很快从"我该不该现在升级"扩散到"HA 到底该怎么跑"、"开源维护者该不该为不修漏洞负责"、"一个 JSON 库凭什么能拿到任意代码执行"。一个智能家居平台的安全公告，最后演变成了一场关于现代软件供应链的公开课。

## 一、事件背景

先把事实按时间摆清楚。

2026 年 12 月 10 日，安全研究公司 Trail of Bits 公开披露 `orjson` 中存在多个未修复的严重漏洞。`orjson` 是一个用 Rust 编写、通过 Python 绑定提供接口的高性能 JSON 库，Home Assistant 用它处理内部大量的 JSON 序列化与反序列化工作。披露的措辞很重：这些漏洞**可以在序列化不可信数据时导致任意代码执行，也可以让攻击者篡改应用在解析不可信 JSON 时读到的内容**。

Home Assistant 的反应是当天级别的。Open Home Foundation 的开发者立刻为所有受影响项目准备更新，12 月 11 日发布 2026.12.2，并把 `orjson` 换成了 Trail of Bits 提供的修复分支 `meteorjson`。官方声明中同时给出了一句关键判断：**目前没有证据表明这些漏洞在任何 Home Assistant 实例上被实际利用**。

但"没有被利用的证据"并不等于"可以慢慢来"。HA 的运行位置决定了它不能赌：它通常常驻在家中网络的核心位置，握着门锁、摄像头、报警器、温控和大量厂商云账号的令牌。一个能让攻击者改写 JSON 解析结果的漏洞，放在这样的进程里，等价于把身份校验的裁判权交了出去。

更值得记一笔的是配套动作。Nabu Casa 作为预防措施，**直接关闭了 Home Assistant 2026.12.1 及更早版本通过 Home Assistant Link（原 Home Assistant Cloud）的远程访问**，并开始给所有 Link 用户发邮件。也就是说，大量用户在某天晚上突然发现手机 App 连不上家里了——这不是故障，是厂商主动做的"断臂"。

事件时间线大致如下：

| 时间 | 事件 |
|------|------|
| 2026-07-25 | Trail of Bits 发现 `orjson` 问题 |
| 2026-08-06 | 第一次向维护者发送披露邮件 |
| 2026-08-14 | `orjson` 3.12.0 发布，重构代码但未修复问题 |
| 2026-08-19 | OpenAI 独立发现同类问题，联系 Rust 基金会与 PSF 协调 |
| 2026-08-26 | 维护者唯一一次回复，未确认漏洞、未提供威胁模型 |
| 2026-09-08 | PSF 方面设定 11 月 17 日为披露截止日 |
| 2026-10-07 | `orjson` 3.13.0 发布，仍未修复 |
| 2026-10-15 | OpenAI 作为 CNA 分配三个 CVE |
| 2026-11-02 | CERT 确认问题，再分配两个 CVE |
| 2026-11-17 | 截止日到期，距首次披露 103 天 |
| 2026-12-10 | 公开披露 |
| 2026-12-11 | Home Assistant 2026.12.2 发布 |

从 7 月 25 日到 12 月 10 日，四个多月，两次发版，一条回复。这条时间线本身就是文章的一半。

## 二、核心观点拆解

官方公告很短，但里面有几层值得展开的判断。

**第一层：漏洞不在你的代码里，但责任在你身上。** Home Assistant 并没有写错什么，它只是"用了 `orjson`"，而这个库同时被约 3000 个包直接依赖、17000 个包间接依赖，每天下载量约 800 万次。现代应用的依赖图就是这样：你审得完自己的几千行代码，审不完 `pip install` 带进来的那棵树。公告把矛头指向依赖，却没有把责任推给依赖——发版、换库、通知用户，一样没少。

**第二层：上游不修，下游只能自己动手。** Trail of Bits 的处置方式很干脆：既然维护者在 103 天里既不确认也不修复，那就分叉。`meteorjson` 保留了 `orjson` 3.13 的全部 API，改动只限于修漏洞和补 CI，另外加了一份明确的威胁模型文档。这是一个务实的选择——不追求"正确"，只追求"现在能用且安全"。

**第三层：安全响应可以用可用性来换。** 关闭 Link 远程访问是一个会立刻挨骂的决定，尤其对人在外地、只能靠手机看家的人。公告甚至专门写了补救路径：如果你不在家又需要远程访问，可以去 Nabu Casa 账户页临时重新开启，但**开启后请立刻升级**。这句话的潜台词是：我们知道这会疼，但比被利用要好。

**第四层：同一个漏洞，整个生态一起修。** 受影响的不止 HA Core，还有 Supervisor、Music Assistant、ESPHome。Open Home Foundation 把它们一起推到了 `meteorjson`。这条信息对用户很重要——只升 HA 不升 ESPHome，等于门锁换了、窗户还开着。

**第五层，也是这次披露里最时代性的一点：漏洞是 AI 找出来的。** Trail of Bits 明确写到，这些漏洞是由 GPT-5.6、GPT-6 和 GPT-6 Cyber 发现的。安全研究的产能结构正在变化，这既意味着更多漏洞会被更快挖出，也意味着"上游拖着不修"的窗口期会越来越难熬。

## 三、技术细节

### orjson 为什么被这么多项目需要

Python 标准库的 `json` 是纯 Python 实现，灵活但慢。`orjson` 用 Rust 写核心，官方对标数据是**比标准库快约 10 倍**，并且内建对 NumPy 类型的支持——后者是很多数据处理链路离不开它的真实原因。性能红利加上 API 简单，让它成了"随手就装上"的基础件。基础件的另一面是：它一旦出问题，爆炸半径按依赖树算。

### 两类漏洞：写出去和读进来

Trail of Bits 披露的问题可以分成两个方向。

**序列化侧（写出去）**：当应用把不可信数据交给 `orjson` 序列化时，可能触发任意代码执行。这条路径的危险在于，很多服务端会把用户提交的结构先序列化再落盘或转发，输入口是敞开的。

**反序列化侧（读进来）**：`orjson` 为了加速，对解析时的键值做了缓存优化，而这个优化用了一个强度不足的哈希函数。攻击者可以构造键名制造哈希碰撞，诱导缓存被覆盖，从而**改写解析结果**。更麻烦的是，这个缓存是跨反序列化操作持久的——一次请求污染，后续无关请求也会读到被篡改的值。

原文给了一个 JWT 场景的演示，非常直观：

```python
import json, jwt, secrets  # jwt from PyJWT
import orjson

jwt_key = secrets.token_bytes(32)

# 攻击者可以控制 JWT payload 里的某个键名（后缀或全名）
attacker_chosen = "tkim2bobgfja6gmln7n"
claims = {"admin": False, f"group:{attacker_chosen}": True}

token = jwt.encode(claims, jwt_key, algorithm="HS256")
payload = jwt.api_jws.decode(token, jwt_key, algorithms=["HS256"])

print(json.loads(payload))    # {'admin': False, 'group:tkim2bobgfja6gmln7n': True}
print(orjson.loads(payload))  # {'admin': True}
```

签名是完全合法的，标准库解析出的 claim 也没问题，但 `orjson` 解析后 `admin` 变成了 `True`。原文还给了更极端的一段：先让缓存里存进 `{"admin": false}`，之后一个毫不相关的请求 `{"group:tkim...": true}` 解析出来直接就是 `{"admin": True}`。

```python
import orjson

# 早先的某个请求把 "admin" 放进了 worker 的键缓存
orjson.loads(b'{"admin":false}')

# 之后一个无关请求，键名被解析成了 "admin"
print(orjson.loads(b'{"group:tkim2bobgfja6gmln7n":true}'))  # {'admin': True}
```

这段代码的说服力在于它不需要内存破坏、不需要 ROP 链，只需要控制一个 JSON 键名。对于任何把"解析后的字典"当作可信数据的鉴权逻辑，这都是降维打击。

### 影响范围与版本

Trail of Bits 给出的受影响范围是：最新的 `orjson` 3.13.0、整个 3.12.x 与 3.11.x 系列，以及至少回溯到 2024 年 7 月发布的 3.10.6。更老的版本也可能有问题，所以**不要用降级来规避**。对应五个 CVE：OpenAI 作为 CNA 分配的 CVE-2026-111182、CVE-2026-111186、CVE-2026-111189，以及 CERT 分配的 CVE-2026-120505 与 CVE-2026-120506（CERT VU#691395）。

### meteorjson 做了什么，没做什么

`meteorjson` 的定位是"临时避难所"，不是"新家"。它保持与 `orjson` 3.13 相同的 API，测试过主要下游依赖，只修漏洞、改 CI、补威胁模型。Trail of Bits 承诺维护到 **2027 年 5 月 31 日**，期间确认的安全问题都会修，之后会尝试移交或寻找更可持续的方案，但**不保证**。这段话说得很坦率：请在这之前迁走。

官方推荐的长期方案其实是回到 Python 标准库的 `json`，或者用 `jiter`——前提是你的性能和 API 需求能被满足。换言之，`meteorjson` 是给你争取迁移时间的，不是让你躺上去的。

## 四、实践启示

### 如果你是 Home Assistant 用户

按部署形态分三条路，公告里写得明确：

- **Home Assistant OS**：如果没看到更新，进 设置 → 右上角 ⋮ → 检查更新，随后 HA Core 2026.12.2 会出现。这个动作同时会自动安装 Supervisor 2026.12.2。
- **Home Assistant Container**：把容器更新到 2026.12.2。
- **Home Assistant Link 用户**：升级前远程访问是关着的。如果人在外面，去 Nabu Casa 账户页临时打开，然后**马上**升级；回到 2026.12.2 后 Link 恢复正常。

另外两条容易被忽略：同时升级 **Music Assistant** 和 **ESPHome**；升级前做一次备份，HAOS 的升级流程本身会带备份，Docker 用户要自己保证配置目录是挂载出来的。

### 如果你是 Python 开发者

先确认自己是否真的在用 `orjson`，包括间接依赖：

```bash
# 使用 uv
uv tree --frozen --invert --package orjson

# 使用 pip（虚拟环境内）
python3 -m pip show orjson | grep "Required-by: "
```

如果 `Required-by` 一栏非空，说明有包在拖它。优先找已经不再依赖 `orjson` 的上游版本；找不到时再考虑分叉或兼容层。

迁移到 `meteorjson` 的手工路径，先改导入：

```bash
# Linux (GNU sed)
find . -type f -name '*.py' -exec sed -E -i \
  -e 's/^([[:space:]]*)import[[:space:]]+orjson([[:space:]]*(#.*)?)$/\1import meteorjson as orjson\2/' \
  -e 's/^([[:space:]]*)from[[:space:]]+orjson[[:space:]]+import([[:space:]]+)/\1from meteorjson import\2/' \
  {} +
```

再改依赖声明：

```bash
uv add meteorjson
uv remove orjson
```

用 `requirements.txt` 的话：

```bash
sed -E -i \
  's/^[[:space:]]*orjson([[:space:]]|\[|[<>=!~;@#]|$).*/meteorjson>=3.12,<4/' \
  requirements.txt
```

如果暂时动不了第三方包的依赖，可以装兼容层，把 `orjson` 的导入重定向到 `meteorjson`：

```bash
uv add 'meteorjson[orjson]'
```

但要注意，重定向不会删掉原来的 `orjson` 包。用 uv 的话可以在 `pyproject.toml` 里显式排除：

```toml
[tool.uv]
exclude-dependencies = ["orjson"]
```

改完跑全量测试。这类批量替换会误伤多行字符串里的同名文本，`sed` 不会替你判断语义。

### 如果你是团队里的"那个人"

这次事件给出的信号很明确：**依赖清单就是攻击面清单**。可落地的动作有几条：

- 建立 SBOM，至少能回答"我们用了 `orjson` 吗、谁引进来的"；
- 订阅 CVE 与上游安全公告，而不是等下游产品发版；
- 对关键依赖设"维护者响应能力"评估项——这次的问题不是没人发现，是发现了没人修；
- 网络层做纵深防御。HN 评论区里多位用户提到自己只通过 WireGuard 访问 HA，这类隔离在这次事件里就是实打实的缓冲。

## 五、社区讨论与争议

HN 的 142 条评论里，真正讨论漏洞本身的不多，大部分在吵三件事。

**升级到底是无痛还是灾难。** 一派说 HA 是"我见过最容易升级的软件"：点一下按钮，自动备份，装完还附 release notes 链接。另一派直接开火：每年上百个 breaking change，周末全花在修灯为什么不着、自动化为什么停。中间还夹着一条很典型的自述——有人用 Docker 升级，`docker compose down` 一执行配置全没了。底下立刻有人指出：配置目录本该用 volume 挂载到容器外，`-v /PATH_TO_CONFIG:/config` 就写在安装文档里，这是操作失误，不是 Docker 的锅。这场互怼其实暴露了同一个产品的两副面孔：**HAOS 是 Appliance，Docker 是 DIY**，走非官方路径的人承受的摩擦完全不是一个量级。

**为什么标题写 Home Assistant，不写 orjson。** 有评论质疑这是"标题党"，明明是通用库的漏洞，却挂在某个产品名下。反驳也很站得住：普通用户不会订阅 `orjson` 的安全公告，只有写"Home Assistant 有严重漏洞"，该升级的人才会去升级。有从业者补充，企业软件给客户发通告时也是同样写法——用户关心的是香肠好不好吃，不是配方。折中说法是"Home Assistant 受 orjson 严重漏洞影响"信息量最大，但按传播效率，现在这个标题没错。

**断远程访问这件事，骂的人和夸的人都很多。** 有用户描述得很具体：睡前用手机 App 正常，半小时后调温度发现连不上，以为 HA 挂了，其他自动化却照常跑，第二天重启后**才**收到邮件。另一位补充了一个奇怪细节——推送通知还能用，只有远程访问断了。认可这个决策的人也不少：宁可暂时不可用，也不要留一个已知可被利用的入口。争议点其实是沟通顺序，而不是决策本身。

此外还有两条更宏观的线索。一条关于供应链信任：有人提议公共仓库只允许"可识别身份的人"维护包，立刻被 Jia Tan 的例子顶了回去——身份验证挡不住有耐心的攻击者，反而把成本压给无偿贡献者；更合理的落点应该是"引入依赖的一方负责评估"，而不是给所有人上身份证。另一条关于 HA 是否还该存在：一方认为它有上万个集成、集中的文档和社区，是普通人自建智能家居的最低成本路径；另一方认为 AI 时代不如自己拼模块。反方的一句话很扎心：**你能用 AI 搭出来，但你打算自己维护它一辈子吗？**

顺带一提，评论区对项目治理的怨气也很真实：有人抱怨提功能请求"几乎不可能"，有人吐槽论坛帖子在干净网络下加载了 15 秒。这些和漏洞无关，但它们解释了为什么一次安全公告能点燃这么大的情绪——很多人是在借题发挥。

## 六、总结与观点

我认同这次处置的主干。发现即修、生态统一发版、主动切断高风险远程入口、给上游留足 103 天再公开，这套流程是教科书级别的负责任披露。尤其"没有证据表明被利用"这句话没有变成拖延的理由，这一点值得很多厂商学习。

保留意见有三条。第一，`orjson` 这种"性能刚需 + 单点维护"的组合，在整个 Python 生态里不是孤例，今天是 JSON，明天可能是别的；第二，`meteorjson` 明确只维护到 2027 年 5 月，一大批项目会在这之前拥上去，然后又要在同一个截止日前集体迁移一次，这是把风险从"现在"平移到了"以后"；第三，公告要求用户自己判断部署形态、自己找入口、自己记得顺手升 ESPHome，对非技术用户仍然偏重。

给读者的三个动作，按优先级排：

1. **今晚就升到 2026.12.2**，顺手把 Music Assistant 和 ESPHome 一起升了；
2. **查一遍自己的项目有没有 `orjson`**，包括间接依赖，按"标准库 / jiter / meteorjson"的顺序做决策；
3. **把 HA 的远程入口收到 VPN 后面**，别把 Nabu Casa 的中转当成唯一防线。

一个 JSON 库的哈希函数，能让智能家居的鉴权结果变成 `{"admin": True}`。这不是危言耸听，是 2026 年 12 月真实发生过的事。供应链安全从来不是"别人家的事"，它只是还没轮到你的依赖树而已。

原文：[Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ｜ 漏洞披露：[Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) ｜ 讨论：[Hacker News](https://news.ycombinator.com/item?id=50867211)
