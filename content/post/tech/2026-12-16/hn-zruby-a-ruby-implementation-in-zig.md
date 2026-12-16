---
title: "ZRuby：用 Zig 重写一个 Ruby，tenderlove 的语言级取舍实验"
date: "2026-12-16T19:05:00+08:00"
description: "ZRuby 是 tenderlove 用 Zig 实现的 Ruby 解释器，基于 Prism 解析器与 MMTk 垃圾回收器，自带 SSA 优化编译器和寄存器字节码虚拟机。本文解读它的架构、RBS 类型强制、兼容性取舍，以及 Hacker News 上关于「为性能牺牲兼容」的争论。"
author: "Cheman"
slug: hn-zruby-a-ruby-implementation-in-zig
source_article: "https://github.com/tenderlove/zruby"
source_name: "Hacker News"
draft: false
tags: ["ZRuby", "Zig", "Ruby", "编译器", "垃圾回收", "开源"]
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

今天在 Hacker News 上看到一个很有意思的项目：**ZRuby**（`tenderlove/zruby`），一个用 Zig 从头写的 Ruby 实现，挂在 [github.com/tenderlove/zruby](https://github.com/tenderlove/zruby)，269 points、43 条评论。它的作者是 Ruby 圈里几乎无人不识的 tenderlove（Aaron Patterson），仓库已有 1,632 次提交、335 star、Apache-2.0 协议，目标是 Ruby master（目前 4.1）。这不是一个"能跑 hello world"的教学玩具——它带 SSA 优化编译器、寄存器字节码解释器、RBS 类型格（type lattice）、两种可移动垃圾回收器，还有一个能导出 Firefox Profiler 的采样分析器。

本文基于 [github.com/tenderlove/zruby](https://github.com/tenderlove/zruby) 与 Hacker News 讨论 [item?id=50906148](https://news.ycombinator.com/item?id=50906148) 的解读与延伸，观点归纳自原文及社区讨论。

## 一、事件背景

先说清这个东西的来历。按 README 的自述，tenderlove 最初只是想用 ZRuby 当"试验田"，在把某些编译技术落地到 ZJIT（CRuby 内置的 JIT）之前先在这里试一试；结果 Ruby 加 Zig 的组合越玩越有意思，项目就从玩具变成了"我想看看能做到多远"的正式目标。现在的目标被写得非常直白：**做一个在语言层面做取舍的 Ruby 实现，用语言特性换速度或实现复杂度**。

这就解释了为什么它的热度不低，却也不是那种"重新发明轮子"的简单重复。Ruby 实现历来不缺：CRuby、JRuby、TruffleRuby、mruby……但大多数要么背在 JVM/LLVM 上，要么走极简子集路线。ZRuby 的定位卡在一个少见的交叉点上——**用一门内存安全的系统语言（Zig）手写一个寄存器虚拟机 + 优化编译器，同时保留与 CRuby 高度相似的内部对象模型**。

README 对"成熟度"毫不掩饰。已经能跑的是：

- **编译器与虚拟机**：Prism AST → 带类型格的 SSA HIR、常量折叠、线性扫描寄存器分配、LIR、寄存器字节码解释器，外加一个 LIR 回 HIR 的"提升器"（lifter）。
- **内存与并发**：两套可移动 GC（Zig 写的半空间回收器用于测试，以及 MMTk），带 kqueue/epoll 非阻塞 IO 的绿色线程，以及能真正多核并行的 Ractor。
- **静态保证**：强制生效的 RBS 类型注解（方法、实例变量、泛型 Array/Hash）、密封的内置方法（sealed builtins）、类和方法上的 `# @frozen` / `# @final` 指令。
- **扩展与工具**：实验性 C 扩展（`ruby.h` + mkmf）、内置 `zruby fmt` 格式化器、`zruby profile` 采样分析器。
- **测试覆盖**：CRuby 的 bootstrap 套件 btest 只有 7 个已知失败；ruby/spec 约 3,790 个文件中约 2,970 个在 CI 里跑。

所以 HN 上那条"我一开始觉得平平无奇，看到贡献者列表里的 tenderlove 才反应过来"的评论，某种程度上就是这件事的传播逻辑：**项目本身的工程质量 + 作者的个人信用**，两个因素叠加。

## 二、核心观点拆解

把 README 和作者在 HN 上的回复放在一起读，ZRuby 的立场可以归纳成四条。

**第一，不做 100% 兼容，只做"mostly compatible"。** README 写得很清楚：不要指望和 CRuby 完全一致，但可以对"常见代码和惯用法"非常兼容，对"很少使用的特性"不兼容。作者在 HN 上补充了一个不等式：**在 ZRuby 上能跑的程序，应当也能在 CRuby 上跑；反过来目前不成立。** 这个方向很有意思——他把"兼容"定义成"可移植回 CRuby"，而不是"完全替换 CRuby"。

**第二，所有不兼容都要换到东西。** README 说任何不兼容都会由"性能或安全的改进"来正当化，并且希望这些不兼容小到不影响"正常"代码。换句话说，ZRuby 不是在做"标准 Ruby"，而是在做一份**带取舍清单的 Ruby 方言**：删掉的东西，必须能换来编译器可以依赖的静态事实。

**第三，真正的赌注在 AOT 与投机 JIT，而不是解释器本身。** 作者承认今天 ZRuby 比 CRuby 慢，目标则是**大型 Ruby 应用上的高速**：把大编译单元做 AOT 编译，再叠一个面向动态代码的投机 JIT。路线图第 3 阶段写得很具体——整包/整个应用作为单一编译单元（closed-world），跨文件内联、去虚化、全层级优化；对静态已知且有类型的代码直接生成本地码；对仍然解释执行的动态代码用 profiling 反馈做投机编译。

**第四，静态类型是"加在 Ruby 上的注释"，不是另一门语言。** RBS 注释（`#: (Integer) -> String` 这种 Sorbet 风格写法）在 CRuby 里是装饰，在 ZRuby 里会被编译期或运行期真正检查，而且**检查失败是致命错误（fatal error），不能被 rescue**。这一条既是卖点，也是最大的踩坑来源——一个 gem 里写错的注释，在 CRuby 上无感，在 ZRuby 上直接崩。

而为了支撑"编译器敢做假设"，ZRuby 付出的代价是一串明确的删减：不允许给 `eval` / `binding` 起别名（于是可以静态判断某段代码是否用了 eval）；内置方法大多不可被 monkey patch；字符串字面量默认冻结；只允许 binary / UTF-8 两种编码；`Time` 默认不可变；`ruby2_keywords`、`set_trace_func`、`trace_var`、`untrace_var` 不支持。

## 三、技术细节

### 编译流水线：从 AST 到字节码

README 给出的链路是：**Prism AST → HIR（SSA 控制流图）→ 优化 → 寄存器分配 → LIR → 编码成 ISeq → 寄存器字节码解释器**。

几个值得注意的实现选择：

| 环节 | 做法 | 说明 |
|------|------|------|
| SSA 构造 | 借鉴 Braun 等人的 SSA 论文 | AST 直接转成简化的 SSA CFG 高阶 IR |
| 寄存器分配 | Wimmer 线性扫描，带 lifetime holes | 作用在 HIR 上，不是 LIR 上 |
| 指令 | 定宽 64 位整数 | 解释器按"像真实 CPU"的思路设计 |
| 寄存器 | 19 个（16 可分配 + 3 临时），当前全部 caller-saved | 帧之间可复用寄存器，官方注明与 Lua 不同 |
| 类型信息 | 类型格 + 内置类的 RBS 注释 | 内置代码视为"可信"，忽略其 monkey patch |

还有一件容易被忽略但很关键的工具：**LIR 到 HIR 的提升器**，以及构建参数 `-Dlift-round-trip`：把每个编译好的 ISeq 从 LIR 提升回 HIR 再重新降级，用来验证这条反向路径的正确性。这种"双向可验证"的设计，对一个还在快速变动的编译器来说，比多写几个优化要值钱得多。

### 类型格与 RBS 的工程化落地

类型系统不是外挂的 linter，而是编译器的一部分。内置类的源码里直接写 RBS 注释：

```ruby
class Integer
  #: () -> Integer
  def succ
    self + 1
  end
end
```

构建期由 `tool/gentypes/main.zig` 调用 rbs 子模块里的 C 解析器，把这些注释生成为类型格使用的表。用户代码里的类型同样生效：能编译期判定的在编译期判，否则运行期判，失败即 fatal。

实例变量的类型用 Sorbet 的注释语法：写在 `attr_reader` / `attr_writer` / `attr_accessor` 上方，或写在 `initialize` 里赋值的后面；一个实例变量只有一个类型，整个类的所有方法共享这个约束。还有一条细节规则——`initialize` 顶层、第一次写入、且没有别处声明时，实例变量会继承参数类型。核心类名（`Integer`、`String` 等）在类型里永远指核心类，命名空间里定义同名常量会让类型解析产生歧义，ZRuby 直接把"遮蔽"当致命错误。

### 为什么"禁止 eval 别名"这么重要

HN 上有人问：CRuby 难道不能运行期发现有人别名了 eval，再切换慢路径吗？作者的回复给出了一个非常干净的例子：

```ruby
def hello
  x = 1
  y = x + 3
  foo("puts x")
  y * 2
end
```

如果编译期能确认 `+`、`*` 不可被重定义，那么这段代码完全可以折叠成：

```ruby
def hello
  foo("puts x")
  8
end
```

但假如 `foo` 其实是 `eval` 的别名，`puts x` 就需要读到局部变量 `x`——而 `x` 已经被优化掉了，运行时没有"退回去"的机制。所以静态拒绝别名不是洁癖，而是**让局部变量的死代码消除成为合法优化**的前提。这也解释了 sealed builtins 和 monkey patch 限制的存在意义：常量折叠要求 `Integer#+` 在运行时不可能被换掉。

### 内存与并发

ZRuby 有两套 GC：一套 Zig 实现的半空间（semi-space）回收器，主要用于测试；生产向的是 MMTk。README 同时提供了 `-Dgc-stress`（每次分配都触发移动回收，抓 GC rooting bug）和 `-Dgc-verify-barriers`（断言任何引用槽写入都经过写屏障）两个构建参数——这是自研 VM 里最典型的"把内存正确性做成可开关的构建特性"的做法。

并发方面，HN 上有人问 GIL，回答是：**ZRuby 没有 GVL**；它只实现了绿色线程，线程只有在安全点才会切换，行为上接近 CRuby，但不需要全局锁的实现；真正并行靠 Ractor。

### 工具链：把编译器内部做成 CLI

ZRuby 附带的调试能力大概是它最"好用"的部分。`zruby compile` 可以一步步把中间产物摊开：`--parse` 打印 Prism AST，`--hir` / `--lir` 打印两级 IR，`--cfg ascii|iongraph` 输出控制流图，`--types`、`--memory-ssa`、`--origins` 给 IR 加上类型/内存 SSA/源码位置标注，`--live-ranges` 看活跃区间，`--regalloc N` 指定寄存器数看分配结果。再加上 `zruby fmt`（默认 Standard 规则，支持 `--rails`、`--rails-core`、`--tlo`）和 `zruby profile`（可 `--open` 送进 Firefox Profiler），一个有好奇心的人可以在半小时内看清楚"一段 Ruby 是怎么被编译的"。

## 四、实践启示

**对写编译器/虚拟机的人**：ZRuby 给的路径顺序值得抄——先把解释器和 IR 基础设施做扎实（含一个能自我验证的 lifter），再上优化，最后才谈 JIT/AOT。作者还提到，解释器的编译器和未来的 JIT 编译器在设计上对齐（受 ZJIT 架构影响），希望复用同一套基础设施。这比"先写 JIT 再补 IR"的路线省力得多，也更容易做差分测试。

**对语言实现者**：ZRuby 是"把正确性做成构建开关"的范本——`-Dgc-stress`、`-Dgc-verify-barriers`、`-Dlift-round-trip` 都是 CI 能跑的断言，而不是文档里的祈祷。测试覆盖上同时跑 btest 和 ruby/spec，相当于拿 CRuby 的语义当差分基准，这是让"mostly compatible"这句话可度量。

**对应用开发者**：现在不要把它当 CRuby 替代品。README 自己说今天比 CRuby 慢；工具链（C 扩展、默认 gem）仍在补：json 走 `ZRuby::JSON`，psych、strscan、io-console、io-wait 在 Phase 1 清单里，ObjectSpace 和 TracePoint 还没补上。把它当学习材料、当 profiling/IR 观察工具、或者当"如果 Ruby 能有类型会怎样"的实验场，更合适。真要在项目里试，先盯着那几条硬性不兼容：默认冻结字符串、`Time` 不可变、只允许 UTF-8/binary 编码、内置方法不可重定义、RBS 注释被强制执行。

**对语言设计讨论**：ZRuby 抛出的问题比答案更值钱——**如果性能收益足够大，Ruby 社区愿意丢多少"惯用法"？** 它的答案是"丢掉几乎没人用的那一小撮"，并且认为在 AI 辅助迁移的时代，破坏兼容的成本比五年前低得多。这个判断是否成立，本身就是接下来几年 Ruby 生态最值得观察的变量之一。

## 五、社区讨论与争议

43 条评论里主要围绕五组分歧。

**兼容性到底该守到什么程度。** 有评论者（在做 r2rkernel 的开发者）直言自己最大的"背离"是砍掉类和动态元编程，并反问 ZRuby 打算走多远；另一位直接吐槽"你在从 Ruby 里删掉 Ruby，那你到底用 Ruby 干什么"。作者的回答是"mostly compatible"加上一句"ZRuby 能跑的程序应该也能在 CRuby 跑"，以及"语言里阻碍性能或者让实现难受的疣，通常不是大家常用的东西"。

**和 ZJIT 的关系，以及是否算"分叉"。** 有人问 ZRuby 会不会取代 ZJIT。作者澄清两者是不同项目：ZJIT 是 CRuby 里的 JIT，ZRuby 会照着 ZJIT 的架构做自己的 JIT，并且解释器编译器已经参考了 ZJIT 的编译方式。至于是否分叉，他回答"是，这是意图"，但"不是剧烈的分叉"，并举例说禁止给 `eval` 起别名严格说就不向后兼容，可是"我觉得没人这么干"。他还加了一句颇具时代感的话：**在 AI 时代，向后兼容的顾虑已经远不如五年前**。

**10 倍性能的设想被作者泼了冷水。** 有评论问：AI 时代能不能把 Rails 应用静态编译，换来 10 倍性能并把内存压下去？作者说怀疑"光靠静态编译"就能到 10 倍：他在公司参与过把应用重写成 Rust，CPU 部分也只快了约 2 倍；他认为更大空间在投机 JIT，并举了"fibonacci as a service"的例子——如果客户端永远只问第 30 个斐波那契数，JIT 可以投机地把整个函数编译成返回常量，快过静态编译的 Rust 实现。随后有 Rails 开发者补充了另一面的现实：**多数 Rails 应用的瓶颈是 IO，不是 CPU**，十次里有九次是优化数据库查询和减少往返。

**与其他"Ruby 变体"的比较。** 有人问 Crystal 和 Spinel。作者说 Crystal 很酷但没细看其编译器；Spinel 的编译器他看过，认为"全程序类型分析不 scale"——生产级 Ruby/Rails 应用的编译时间会太高，命令行工具（比如给 `gem` 命令发个二进制）倒是合适。这与 ZRuby 选的大编译单元 + 分层（AOT + 投机 JIT）路线形成对照。

**"是不是 AI 写的"这类元讨论。** 评论里有人注意到贡献者列表里的 Claude 标志，直接说"yikes"，随后又被 tenderlove 的名号说服；也有人感叹 Rails 最近开始接纳 RBS、Spinel 和 ZRuby 同时出现，像是 AI 改变了不少人的看法。这些讨论没有技术结论，但它们反映了 ZRuby 所处的时间点：一个老牌 Ruby 开发者、一门较新的系统语言、一套"敢砍特性"的设计，被放进了 AI 辅助编程的语境里被反复审视。

## 六、总结与观点

ZRuby 值得认真看一眼，理由不在于它现在多快——README 明确说它比 CRuby 慢——而在于它把几件通常只在论文和会议演讲里出现的东西做成了可运行的工程：Braun 式 SSA 构造、Wimmer 线性扫描、类型格驱动的常量折叠、RBS 注释的编译期强制、MMTk 与半空间 GC 的开关、以及把 IR 全流程摊开给用户看的 CLI。再加上 btest 只剩 7 个已知失败、ruby/spec 约 2,970/3,790 的覆盖数据，"mostly compatible"至少是被度量过的。

它不适合谁：今天想在生产环境替换 CRuby 的团队；依赖 monkey patch、动态编码、`set_trace_func`、C 扩展生态的代码库；以及不能接受"RBS 注释写错就 fatal"这种严格性的人。它适合谁：研究编译器/运行时的开发者、需要观察 Ruby 编译过程的工具作者、以及想知道"如果 Ruby 敢丢包袱会变成什么样"的人。

我认同的部分是它的方法论：先做可验证的基础设施，再谈优化；把"不兼容"当账本记账，每条都要求换来性能或安全；以及"在 ZRuby 能跑就意味着在 CRuby 能跑"这种把兼容性做成单向保证的务实态度。保留的部分是时间表：Phase 1 还压着一堆默认 gem 和运行时缺口（ObjectSpace、TracePoint、模式匹配、宽重入原生调用），Phase 2 的中端优化（内联、GVN、隐式实例变量类型追踪）才刚开始，Phase 3 的 closed-world AOT 与投机 JIT 更是大工程。以 1,632 次提交的进度看，这不是一年能收尾的事。

后续值得盯的信号有三个：RBS 在 Rails 生态的采纳度会不会真的给类型格提供足够多的静态事实；Phase 3 的大编译单元 AOT 能不能在真实应用上给出可复现的收益；以及社区是否接受"为了速度砍特性"这条路线——毕竟这决定了 ZRuby 最终是一个实验品，还是一门被认真对待的 Ruby 方言。

项目地址：<https://github.com/tenderlove/zruby> · 讨论：<https://news.ycombinator.com/item?id=50906148>
