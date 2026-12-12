---
title: "jank 改名 ClojureNative：一门 C++ 原生 Clojure 方言的「转正」时刻"
date: "2026-12-12T17:05:00+08:00"
description: "2026 年 12 月 11 日，jank 作者 Jeaye Wilkerson 宣布项目更名为 ClojureNative，Rich Hickey 在 Clojure Conj 上主动把 Clojure 这个名字交给了它。本文拆解改名背后的判断、迁移方案，以及这门跑在 LLVM 与 C++ 之上的 Clojure 方言到底解决了什么问题。"
author: "Cheman"
slug: hn-jank-renamed-clojurenative
source_article: "https://jank-lang.org/blog/2026-12-11-clojurenative/"
source_name: "Hacker News"
draft: false
tags: ["ClojureNative", "jank", "Clojure", "C++", "编译器", "Hacker News"]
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

本文基于 [jank 官方博客公告](https://jank-lang.org/blog/2026-12-11-clojurenative/) 与 [Hacker News 讨论帖](https://news.ycombinator.com/item?id=50857365) 的解读与延伸，观点归纳自原文及社区讨论，技术细节参考 jank 官方文档。

一个开源项目改名，通常算不上什么大事。但当改名这件事发生在 Clojure 社区，并且是 Rich Hickey 亲自把「Clojure」这个名字递过来的时候，性质就完全不同了。2026 年 12 月 11 日，jank 的作者 Jeaye Wilkerson 发布公告：**jank 正式更名为 ClojureNative**。消息在 Hacker News 上拿到 370 分、67 条评论，讨论热度远超一个普通编译器项目的日常更新。

这不是一次品牌包装，而是一次身份确认。对一门已经默默开发了四年的语言来说，「转正」意味着它从此被承认为 Clojure 家族的原生分支，而不再只是某个长得像 Clojure 的野心项目。

## 一、事件背景

先把时间线理清楚。

jank 是一个把 Clojure 跑在 C++ 之上的方言实现。它从 2022 年起正式转向 Clojure dialect 的路线，此后四年全部在公开环境下开发：写了几十篇博客、做了多次演讲、在 Twitch 上直播结对编程，还带出了四名开发者，帮他们磨练 C++ 与编译器相关的技能。项目本身有持续构建，覆盖 macOS、Ubuntu、Arch 等平台，文档站点和社区（Slack、Discord）也都在运转。

转折点发生在 Clojure Conj 2026。按作者的说法，Rich Hickey 主动找到他，提出可以把 Clojure 这个名字给 jank 使用。两人讨论过 ClojureC++、ClojureCPP 之类的方案，但 Rich 的核心意思是：**Clojure 社区统一在 Clojure 这个名称之下，比各自挂一个变体名更好**。加上作者那场演讲反响很好，这一届 Conj 对他而言几乎不能更圆满。

之后作者花了几周时间反复权衡。改名是件大工程，牵扯代码、GitHub 组织、已发布的软件包、网站和社交账号；但如果要做，最佳时机就是现在——尤其是赶在即将到来的 beta 发布之前完成。他参考了 Scala Native、Kotlin Native 的命名方式，提出 ClojureNative，Rich 接受了。

于是就有了这篇公告。标题写得很直白：*jank is being renamed to ClojureNative*。正文最后一句是「jank is dead. Long live ClojureNative!」——一个存在了十一年的名字，被作者自己亲手送走。

## 二、核心观点拆解

原文并不长，但信息密度不低。把作者的论证拆开看，大致是四层。

**第一层：名字是生态入口，不是个人趣味。** 作者明确说，改名会带来「更接近 Clojure、强化品牌信任」的效果，也证明他确实想把项目做成第一梯队的 Clojure 方言。换句话说，技术能力再强，如果名字让人怀疑它是不是「野路子」，采用率就会卡在门口。Rich Hickey 的提议恰好解决了这个信任问题。

**第二层：改名要趁早，尤其要赶在 beta 之前。** 这是很务实的工程判断。项目一旦发布 beta，用户、教程、包管理器条目、CI 配置都会开始沉淀，届时再改，迁移成本会成倍上升。现在改，受影响的主要是早期采用者，而这些人往往也是最愿意配合迁移的群体。

**第三层：迁移要有缓冲，不能一刀切。** 公告给出的方案不是「明天起全部换掉」，而是新旧并存一段时间：`jank` 二进制继续作为 wrapper 保留，`.jank` 扩展名和 `:jank` reader conditional 也会继续支持，直到用户完成过渡。这种做法在基础设施项目里很常见，也说明作者对「改名」和「破坏兼容」做了区分。

**第四层：开源项目的核心是人，不是技术。** 这句话在当下显得格外有意思。作者说，成功的开源项目更多是「人的问题」而不是「技术的问题」，尤其在 LLM 把技术侧大量自动化之后更是如此。四年里他带人、直播、写博客、经营社区，这些投入才是项目真正的护城河。改名之所以能成，靠的也是这四年积累的信任，而不是某一次技术突破。

## 三、技术细节

要理解这次改名的分量，得先知道 jank 到底是什么。

### 一门长在 C++ 上的 Clojure

jank 的定位可以一句话概括：**Clojure on top of C++**。它保留 Clojure 的语言形态——不可变数据结构、REPL 驱动开发、宏、namespace——但把 Java 互操作换成了 C++ 互操作。官方首页的说法是：模板、虚函数、异常、重载决议、RAII 这些 C++ 特性在 jank 里「直接就能用」，不需要写胶水代码，include 头文件即可。

这意味着它不是「又一个 Clojure 实现」，而是把 Clojure 的表达能力和 C++ 的运行时生态接在了一起。对需要在本地代码、嵌入式、机器人、游戏引擎等场景里使用 Clojure 的人来说，这是完全不同的故事。

### 编译器与运行时

jank 的编译器是手写的，运行时基于 LLVM。它提供两条路径：

- **JIT**：基于 Clang 的 C++ JIT 编译器，支撑交互式 REPL 开发，可以配合常用的 nREPL 编辑器插件使用；
- **AOT**：项目最终会编译成 C++，再走原生编译链路。

也就是说，jank 既是解释型的开发体验，也是原生的交付形态。官方还强调它的错误信息做了专门设计：编译器能追踪宏展开的上下文，把源码位置重新映射回去；对 C++ 互操作产生的报错也做了重写，比原生 Clang/GCC 的输出更易读。这类细节对日常开发体验的影响，往往比语言特性更大。

### 工具链与工程化

项目管理走 Leiningen 路线，但构建系统是原生的，可以方便地引入 C 和 C++ 依赖。这对 Clojure 开发者来说学习曲线相对平缓——`project.clj` 那套东西还在，只是底层换成了 C++ 的编译与链接。

安装方式也比较成熟。以 Ubuntu 为例，官方给出的命令是：

```bash
sudo apt install -y sudo curl gnupg lsb-release ca-certificates
curl -s "https://ppa.jank-lang.org/KEY.gpg" | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/jank.gpg >/dev/null
echo "deb [signed-by=/etc/apt/trusted.gpg.d/jank.gpg] https://ppa.jank-lang.org $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/jank.list >/dev/null
sudo apt update
sudo apt install -y jank
```

macOS 走 Homebrew：

```bash
brew install jank-lang/jank/jank
```

Arch 走 AUR：

```bash
yay -S jank-bin
```

需要注意，jank 依赖 C++20，Ubuntu 22.04 及更老的版本因为 libstdc++ 太旧无法运行，官方支持的是 24.04 之后的新版本。这是一个实打实的门槛，不是配置问题。

最小示例就是标准的 Clojure 味道：

```clojure
(println "Hello, world!")
```

```bash
jank run hello.jank
```

输出 `Hello, world!`。文件名后缀是 `.jank`——这也正是本次迁移要改掉的东西之一。

### C++ 互操作长什么样

官方首页给了一个读取文件大小的例子，很能说明问题：

```clojure
(ns my.app.filesystem
  (:include "boost/filesystem.hpp")
  (:refer-global :rename {boost.filesystem.file_size file-size}))

(defn file-info [file-path]
  (try
    (let [bytes (file-size (cpp/cast std.string file-path))]
      {:path file-path
       :size bytes})
    (catch boost.filesystem.filesystem_error e
      {:path file-path
       :error (.what e)})))

(file-info "/etc/passwd")
; {:path "/etc/passwd", :size 4025}
```

`ns` 里直接 `:include` C++ 头文件，用 `:refer-global` 把 C++ 全局符号引进命名空间，`cpp/cast` 做类型转换，C++ 异常可以直接 `catch`。这套设计把「调用 C++」从 FFI 式的繁琐声明，变成了接近原生 Clojure 的写法。这也是 jank 与其它 Clojure 方言最大的差异点。

### 命名体系：从 CLJS/CLJR/CLJD 到 CLJN

公告里有一个容易被忽略但很关键的细节：Clojure 家族已有 `CLJS`（JavaScript）、`CLJR`（CLR）、`CLJD`（Dart）这些缩写，现在多了 `CLJN`（Native）。改名不是孤立的，而是把 jank 塞进了一套已经存在的命名语法里。对生态来说，这降低了理解成本；对项目来说，这是一种「归队」。

## 四、实践启示

这次改名对不同的读者有不同的参考价值。

**如果你在选技术栈**，ClojureNative 值得关注的点不是「它叫 Clojure」，而是「它能让 Clojure 代码直接跑在 C++ 生态里」。适合的场景包括：需要复用现有 C/C++ 库、需要原生二进制交付、需要在资源受限环境里运行、需要与硬件或引擎打交道。不适合的场景也很明确：如果你的目标是 Web 后端、想复用 JVM 生态、或者团队没有 C++ 基础，那 Clojure/JVM 仍然是更稳的选择——jank 的 C++20 依赖和原生工具链会带来额外的运维负担。

**如果你在维护开源项目**，这次公告提供了一份不错的改名模板：

1. **先定身份，再定名字**。作者是先得到 Clojure 社区的认可，才去选具体名字，而不是反过来。名字是结果，不是手段。
2. **赶在里程碑之前动手**。beta 之前改，成本最低；发布之后再改，等于把迁移成本转嫁给用户。
3. **保留兼容层，给出明确弃用路径**。`jank` 二进制、`.jank` 后缀、`:jank` reader conditional 都继续可用，只是标记为 deprecated。用户有缓冲期，项目也不会被旧名字永久绑住。
4. **同步迁移的不只是代码**。公告列的清单包括 GitHub 组织、包管理器条目、网站、社交账号——这些「非代码资产」往往才是改名时最容易漏掉的部分。
5. **把迁移写进 ticket**。作者提到有一张公开 issue 描述全部步骤。把改名当成一个可追踪的工程任务，而不是一次性动作，这是成熟的做法。

**如果你关心生态命名**，还可以看到一个现实问题：`ClojureNative` 作为搜索词并不理想。它由两个通用词组成，容易和「native Clojure」这类泛称混淆。这也是社区讨论里被反复提到的点。

## 五、社区讨论与争议

Hacker News 上的 67 条评论，大致分成几派。

**祝贺派是主流。** 最高票评论来自作者本人，他说这件事「 bittersweet」——他很喜欢 jank 这个名字，但被接纳为官方原生 Clojure 方言的荣誉太大，无法拒绝。下面大量回复是恭喜，有人跟了项目很久，说「在我心里它还是 jank」；也有人提到自己早先在 HN 上贴过 jank 的网站，如今看到它走到这一步很高兴。还有贡献者出来说，Jeaye 是很棒的导师和领导者，这个项目「极具创新性」，这次认可实至名归。

**惋惜派怀念旧名字。** 有评论直言「jank 是我听过最好的语言名字」，甚至说当初吸引他的就是这个名字，占了他兴趣的九成。作者回应得挺坦然：希望这份兴趣能转移到 `cljn` 上，也许几十年后 jank 会以另一个项目的形式回来。也有人调侃周边商品没得做了。

**反对派则认为早该改。** 一条评论说得很不客气：jank 是个糟糕的名字，在严肃场合几乎注定难以被采用，「跟把语言命名为排泄物差不多」。这条下面有争论，但确实代表了一部分人的真实观感——「jank」在英文里本意是「劣质的、不稳的」，对基础设施项目来说是负资产。

**中间派关心可搜索性。** 有人认为 jank 反而更好搜，`ClojureNative` 会和大量不相关的「clojure native」表述撞车。这是个很实际的担忧：包名、issue 检索、搜索引擎结果，都会受影响。作者的选择是用 `cljn` 作为命令行与缩写的抓手，算是部分缓解。

**还有一个有意思的插曲：有人以为是愚人节玩笑。** 因为 2025 年愚人节 jank 官方确实搞过改名成「GRADY」的恶作剧，加上 Clojure 社区有个项目模板工具会拒绝以 `-jure` 结尾的名字，一些读者第一反应是「这次也是段子吧」。作者亲自回复确认是真的，还自嘲「除非你不认为我是真实的」。这大概是改名公告里最难处理的一类反馈——历史玩笑会透支未来的可信度。

**技术侧的问题也有人提。** 有评论问：首页原来那张「各组件进度」的表格去哪了，现在找不到了。这类反馈说明，改名期间文档与站点信息的连续性同样重要，用户会注意到每一个消失的链接。

此外，评论区还跑题跑到了幽默的边界、以及「用 Python 语法 + Rust 内核造语言该怎么命名」之类的话题，和主线关系不大，这里不展开。

## 六、总结与观点

我的判断是：**这是一次正确的改名，也是一次被低估的信号。**

说它正确，是因为 jank 的问题从来不是技术，而是「可信度」。一门语言要在生产环境被采用，光有漂亮的 C++ 互操作不够，还需要生态背书、长期维护预期、以及一个不会让人皱眉的名字。Rich Hickey 主动递出 Clojure 这个名字，等于一次性解决了三件事：身份合法性、社区归属、以及对外沟通成本。作者接受它，是理性选择，而非情怀让步。

说它被低估，是因为很多人只看到「改名」，没看到背后的路线确认。ClojureNative 意味着 jank 不再是一个「实验性的 Clojure-like 项目」，而是 Clojure 官方谱系里的原生分支。这会改变两件事：一是核心社区对它的关注度，二是企业评估它时的风险判断。对一个还在 beta 前的项目来说，这种定位上的变化，价值可能大于接下来几个版本的功能迭代。

需要保留的疑问也有。`ClojureNative` 的搜索友好度确实一般；`cljn` 这个缩写需要时间建立认知；`.jank` 到 `.cljn` 的迁移会不会在工具链里留下长期的分裂（比如编辑器插件、语法高亮、构建脚本），目前还没有答案。作者承诺保留兼容层，但「保留多久」没有给死线，这在实践中容易变成技术债。

对开发者来说，现在是一个不错的观察窗口。beta 还没发，名字刚定，生态正在重组——如果你对「Clojure 的表达力 + C++ 的运行能力」这个组合有兴趣，此时介入的成本最低，也最容易参与到设计讨论里。项目在 GitHub 上开放，Slack 和 Discord 都有社区，邮件列表也已就绪。

jank 死了，ClojureNative 才刚开始。这句话听起来像口号，但对一个走了十一年的项目来说，能有机会重新介绍自己，本身就是一种奢侈。

- 公告原文：<https://jank-lang.org/blog/2026-12-11-clojurenative/>
- 项目仓库：<https://github.com/jank-lang/jank>
- 文档：<https://book.jank-lang.org/>
- HN 讨论：<https://news.ycombinator.com/item?id=50857365>
