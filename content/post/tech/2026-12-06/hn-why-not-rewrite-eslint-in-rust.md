---
title: "为什么不用 Rust 重写 ESLint？13 年维护者的正面回答"
date: "2026-12-06T07:00:00+08:00"
description: "ESLint 作者 Nicholas Zakas 发文回应'为什么不用 Rust 重写'：从志愿者团队、JS 生态、Dogfooding 到 V8 性能优化空间，逐条拆解重写背后的真实代价，并给出 napi-rs 局部引入 Rust 的务实路线。"
author: "Cheman"
slug: hn-why-not-rewrite-eslint-in-rust
source_article: "https://github.com/eslint/eslint/discussions/21626"
source_name: "Hacker News"
draft: false
tags: ["ESLint", "Rust", "JavaScript", "V8", "开源治理", "GitHub Trending"]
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

本文基于 [Why not rewrite ESLint in Rust?（eslint/eslint Discussion #21626）](https://github.com/eslint/eslint/discussions/21626) 的解读与延伸，观点归纳自原文及社区讨论。

## 一、事件背景

Rust 系工具链这两年在 JavaScript 生态里攻势凶猛，从 lint 到格式化到打包，"Rust 重写一切"几乎成了默认叙事。每当一个新的 Rust linter 出现，ESLint 的 issue 区和社交平台上总会出现同一个问题：**为什么不用 Rust 重写 ESLint？**

2026 年 12 月 3 日，ESLint 作者兼核心维护者 Nicholas C. Zakas（网名 nzakas）在 eslint/eslint 仓库的 Discussion 区发了一篇长文《Why not rewrite ESLint in Rust?》，正面回答了这个被问了两年的问题。文章很快被转到 Hacker News，截至成稿拿到 **207 points、199 条评论**；GitHub 讨论区本身也收获了 👍97 / ❤️148 的反应和 14 条回复、16 位参与者——对一个技术讨论帖来说，这个热度相当罕见。

值得一提的是，这篇回答不是情绪化的"拒绝新鲜事物"。Zakas 从团队结构、贡献者构成、Dogfooding、生态兼容、性能本质、项目哲学六个层面逐条论证，最后还给出了一个不完全关上 Rust 大门的折中方案。它本质上是一份**关于开源项目如何做重大技术决策的公开复盘**，值得所有维护者和"隔壁劝重写党"一读。

## 二、核心观点拆解

Zakas 的论证可以归纳为六点，前四点是"为什么不做"，后两点是"更深一层该怎么想"。

### 1. 团队没有带宽

ESLint 团队**全部由志愿者组成**，从未有过全职维护者。产能最高的成员每周大约投入 10 小时，大多数人远低于这个数。而完整重写一个项目，"即便借助 AI"也是巨量工作，还要叠加在项目本身的日常维护之上。Zakas 的原话很直白：团队根本没有带宽承接这种规模的项目。

### 2. 团队和贡献者是 JavaScript 人

ESLint 团队的核心竞争力是**对 JavaScript/TypeScript 的深度理解**——他们每天都在写 JS、研究 JS，这本身就是参与项目的乐趣来源。新贡献者的典型画像也类似：JS 开发者用 ESLint 时发现问题或功能缺口，顺手用已有的 JS 知识直接改，**零上下文切换成本**。

换成 Rust 意味着把现有团队和大部分贡献者挡在门外——懂 Rust 到能实质贡献的人数，比懂 JavaScript 的少一个量级。Zakas 还补了段个人经历：他自己几年前认真学过 Rust，过程"极其艰难"，最终学会了、也欣赏这门语言，但项目结束后很高兴地回到了 JavaScript。

### 3. Dogfooding 是隐形的质量保障

ESLint 用 ESLint 来 lint 自己的代码库，开启尽可能多的规则、用尽可能多的插件和特性。这带来一个常被忽视的反馈回路：每当某个操作太慢、某条报错信息令人困惑、某处发生崩溃，**维护者自己就是第一个受害者**。大量 bug 报告和功能请求正是从这套内部机制里产生的。

全面转向 Rust 等于亲手拆掉这个回路——写 Rust 的维护者，将无法再切身感受 JavaScript 开发者的日常痛点。

### 4. 生态全是 JavaScript

ESLint 的整个生态——自定义规则（custom rules）、解析器（parsers）、插件（plugins）、处理器（processors）——都构建在 JavaScript 之上。一个 Rust 重写版若不想彻底抛弃生态，就必须能运行现有 npm 包。Zakas 指出，**Rust 与 JavaScript 的互操作本身就是难题**，这也是为什么各类 Rust linter 直到发展后期才支持 JS 插件。技术上可行，但仅仅"追平现有基线"就已困难重重。

### 5. 真正的问题是性能，而性能不等于换语言

Zakas 点破了提问背后的真实诉求："你们问为什么不重写，其实是在问'为什么 ESLint 不能更快'。"他给出一个反直觉的判断：**JavaScript 并不慢**。V8 会把 JS 编译成机器码，快得离谱；Node.js 还可以开启 V8 compile cache，避免重复编译未变更的代码。

慢的根源是 JS 里的三类性能陷阱（详见下一节），而这些都是可以通过工程手段规避的——不换语言也能大幅提速。

### 6. 哲学层面：重写之后还是 ESLint 吗？

如果真用 Rust 重写，意味着：换一支团队（不确定现有成员还有多少会留下）、换一个未经检验的核心（丢失多年开发与测试的积累）、经历一场生态动荡（要么花大力气兼容旧包，要么发布一个"中看不中用"的新工具）。Zakas 抛出的问题是：**这样涅槃之后的东西，还能叫 ESLint 吗？** 名字对用户有意义，如果含义被根本改变，是否该另起炉灶做个全新项目？

## 三、技术细节

### JavaScript 的三大性能陷阱

原文对 V8 性能问题的拆解非常扎实，值得单独展开：

**Deoptimization（去优化）**：当代码行为超出 V8 预期（比如对象形状突然变化），JIT 编译的机器码会被丢弃，回退到解释执行。写"让 V8 能持续优化"的代码，是 JS 性能优化的核心功课。

**Garbage Collection（垃圾回收）**：Zakas 认为这才是最大的时间黑洞，也是 Rust 真正的结构性优势——所有权机制让开发者完全不用操心 GC。在 JS 里，每创建一个对象，都在给下一次 GC 循环添砖，所以大规模创建对象时必须格外克制。

**Slow paths（慢路径）**：JS 里做同一件事往往有多条路，不小心就会走最慢的那条。典型例子：遍历数组时，传统 `for` 循环远快于走迭代器协议（iterator protocol）的 `for-of`。小数据量无所谓，大数据量就是灾难。原文给出的对比：

```javascript
// 快：直接索引访问，无协议开销
for (let i = 0; i < items.length; i++) {
    doSomething(items[i]);
}

// 慢：每次迭代经过迭代器协议（next() 调用、对象分配）
for (const item of items) {
    doSomething(item);
}
```

### 优化已有实证：一次遍历改造提速 9-10%

这不是空头支票。Zakas 披露，团队针对这些瓶颈的改造正在推进，其中**新的 AST 遍历方式在他自己针对大型代码库的测试中，将 ESLint 运行时间降低了 9-10%**。他还表示未来几个月会持续上线一系列性能改进，整体速度将有可感知的提升，并且 AI 工具让定位性能问题、并行试验多种方案变得前所未有的容易。

### 折中路线：napi-rs + Rust 解析器实验

重写被否，但局部引入 Rust 的门没有关死。Zakas 给出的方向是通过 [napi-rs](https://napi.rs/) 构建 Node.js 原生模块：**新的 TypeScript 解析器同时用 TypeScript 和 Rust 各写了一版**，用来实测 Rust 版本相比 TS 版本能否带来额外收益。他的逻辑是：解析器（parser）是"已解决的问题"，没人喜欢手写解析器，用 AI 生成 Rust 版来做 A/B 对比，是低成本、高信息量的试验田。如果这条路走通，原生模块的使用范围可以再扩大。

### 顺带一提：关于"从零再创一个项目"

评论区有人会想：那干脆别管旧代码，直接开个新项目不就好了？Zakas 的回答是全文最沉重的部分——他维护 ESLint 已 13 年，而过去十多年一直在与慢性健康问题（chronic health issues）斗争，连全职薪资的稳定性都无法保证，遑论正常生活。**从零启动一个雄心勃勃的项目，需要全职投入和全职的资金支持，而他两者都没有。**这段自白让整篇技术讨论有了人的温度。

## 四、实践启示

这场讨论的价值远超 ESLint 本身，对开发者和团队有几条可操作的启示：

**先问性能问题，再选技术方案。**"Rust = 快，ESLint 慢，所以 Rust 版 ESLint"是一条跳过中间所有推理的捷径。正确路径是：分析瓶颈在哪（GC？去优化？慢路径？），评估现有技术栈内的优化空间，最后才考虑换语言。ESLint 用纯 JS 改造就先拿到了 9-10% 的提升。

**写"对 GC 友好"的 JS。**热路径上减少对象分配，能显著降低 GC 压力；遍历优先用传统 `for` 循环；保持对象形状稳定，给 V8 留出优化空间；Node.js 22+ 可以开启 V8 compile cache 减少启动编译开销。

**重写决策要算生态账。**工具的价值不在代码而在生态——规则、插件、集成、以及用户多年的心智积累。重写前必须回答：现有生态包如何迁移？迁移成本谁承担？答不上来，重写就只是技术上的自我愉悦。

**尊重开源的人力现实。**志愿维护者的时间是最稀缺资源。"你们为什么不用 X 重写"这类建议，隐含假设是维护者有无限时间和新技能储备。提需求前先看看自己能不能成为那个写代码的人。

**渐进优于推倒重来。**napi-rs 这种"在热点模块局部引入更快的语言、用 A/B 实测收益"的路线，让团队可以低风险地验证假设，验证通过再扩大战果——这比一次性重写可控得多。

## 五、社区讨论与争议

GitHub 讨论区的回复呈现了有意思的两极。

**压倒性的感谢与敬意**是主基调。多位用户留言致敬，有人写"你已经做得足够多了，脱帽致敬"，还有中文用户留言"祝身体健康"——Zakas 坦诚的健康状况让许多人动容，🫡 emoji 刷了满屏。

**conartist6 的技术路线之争**是评论区最有实质内容的声音。他表示自己四年来全职无薪投入 JS 工具链底层工作，自称做出了 ESTree 的成熟替代方案，能统一 ESLint、Babel、Prettier 的核心架构，并请求 Zakas 给他机会向 steering committee 汇报。这与原文"用统一数据表示对抗 Rust 生态（如 Biome）"的关注点形成呼应——说明 JS 阵营内部也在积极自救，只是路径是"统一数据表示"而非换语言。

**最不受待见的观点**来自 ChrisWiles："2027 年某个 AI 模型（大概 Opus 7）花不到 1000 美元就能一次性完成 Rust 迁移，不如再等一年让 agent 们代劳。"这条评论收获了 3 个踩——社区显然不买账：重写的瓶颈从来不是写代码的速度，而是后面第二节列出的团队、生态与信任问题，这些没有一个能被"一键迁移"解决。

还有一条略带行为艺术色彩的提问："为什么不用 LEAN 重写？这样不仅能保证内存安全，还能形式化证明 linter 的每一个判断都是正确的。"没人认真接这个梗，但它恰好反衬了原文的观点：**任何语言选择都可以被论证"更快更安全"，真正稀缺的是愿意为此买单的人力与生态迁移成本。**

Hacker News 上 199 条评论的走向与 GitHub 类似：对 Zakas 健康状况的关切占了大量篇幅，同时也有人对"JS 不慢"的论断展开了激烈的技术辩论。

## 六、总结与观点

这场讨论最终回答的不是"Rust 好不好"，而是"**开源项目该如何拒绝一个技术上正确、工程上不可行的提议**"。

我们认同原文的绝大多数判断：ESLint 的护城河是 13 年的测试积累、JS 生态和一支懂 JS 的志愿者团队，重写只会同时清空这三样；而性能问题的短期解药就在 JS 自身——V8 优化、GC 友好编码、热路径改造，9-10% 的实测提升只是开头。napi-rs 局部实验的路线尤其务实：让数据说话，而不是让语言信仰说话。

两点保留：其一，"JavaScript 不慢"的表述略显乐观——ESLint 这类要遍历巨型 AST 的工具，GC 压力是结构性问题，纯 JS 优化能走多远还有待几个月后的实际数据验证；其二，Rust 系工具（oxlint、Biome 等）的迭代速度不会等 ESLint，如果 ESLint 的性能改善不及预期，"换工具"而非"重写 ESLint"仍会是许多团队的选择。

对普通开发者，这轮讨论的余波大概率是善意的：未来几个月 ESLint 会明显变快，而你不需要做任何迁移。对维护者，Zakas 展示范本值得收藏——**用结构化的论证公开说"不"，比沉默或含糊其辞更能赢得社区尊重**。

原文：[Why not rewrite ESLint in Rust? · eslint/eslint Discussion #21626](https://github.com/eslint/eslint/discussions/21626)
