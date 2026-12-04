---
title: "Laravel for COBOL：把 1959 年的 COBOL 包装成 AI 时代的全栈框架"
date: "2026-12-04T20:00:00+08:00"
description: "HN 447 分的恶搞项目 Laravel for COBOL：用 GnuCOBOL 实现了一套完整的 Laravel 式全栈框架，路由、ORM、Blade 模板一应俱全，还附上正经的基准测试。本文拆解它的技术实现，以及它对'AI 时代语言不重要论'的辛辣讽刺。"
author: "Cheman"
slug: hn-laravel-for-cobol
source_article: "https://github.com/pihedy/laravel-cobol"
source_name: "Hacker News"
draft: false
tags: ["COBOL", "Laravel", "AI编程", "开源", "GitHub Trending"]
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

本文基于 [pihedy/laravel-cobol](https://github.com/pihedy/laravel-cobol) 的解读与延伸，观点归纳自项目 README 及 [Hacker News 社区讨论](https://news.ycombinator.com/item?id=50748433)（447 分、155 条评论）。

今天在 GitHub 上看到一个让人绷不住的项目：**Laravel for COBOL**（`pihedy/laravel-cobol`）。它把 Laravel 的全栈开发体验——路由、Eloquent ORM、Blade 模板、中间件、Artisan 命令行——原封不动搬到了 COBOL 上。这是个明面上的恶搞项目（README 自己声明是讽刺作品，与 Laravel 官方无关），但它不是空壳玩笑：代码真的能跑，基准测试真的做了，甚至还有路线图。它在 Hacker News 上拿到 447 分和 155 条评论，笑声之外，评论区还吵出了一场关于"AI 时代编程语言还重不重要"的严肃讨论。

## 一、事件背景

Laravel for COBOL 的自我介绍是："为雄心勃勃的应用而生的 COBOL 框架。自信地上线，选择性理解。"（Ship confidently. Understand optionally.）这句话基本奠定了整个项目的调性——一本正经地胡说八道，但胡说八道得极有技术含量。

项目的核心论点建立在一个当下很流行的叙事上：随着 AI Agent 越来越擅长编写和维护应用代码，编程语言本身正在变得不再重要，开发者不再需要理解应用执行的每一行代码。既然如此，README 顺理成章地发问：既然大家都能接受 Rust 和 Go 版的 Laravel，为什么不能更进一步？

于是它选择了 COBOL——这门 1959 年发布、至今仍在运行全球银行系统的语言。项目给出的对比表充满喜剧效果：PHP 1995 年发布，COBOL 1959 年发布；PHP 运行世界银行系统"偶尔"，COBOL"是的"；PHP 大写关键字"可选"，COBOL"强制，且引以为豪"；PHP 行长"无限制"，COBOL"72 列，天经地义"。

目前仓库有 176 个 star、6 个 fork、8 次提交，MIT 协议。README 底部还留着一句项目哲学："开发者不应该被编程语言的选择、对底层技术的理解、或应用的长期可维护性所限制。"——每一句都是反话，每一句都精准戳中当下 AI 编程营销话术的痛点。

## 二、核心观点拆解

这个项目表面是玩笑，内核其实是一篇结构严谨的讽刺评论。拆开来看，它主要在表达三层意思。

**第一层：讽刺"AI-first"叙事的话术。** README 通篇模仿 AI 编程工具的宣传腔调："你专注想法，Agent 专注实现，其他人负责维护。"在路线图里，大量未实现的功能标注为"Agent 已分配"，而整个路线图最著名的条目是——"理解代码库：🚫 不在路线图上"。这是对某些 AI 编程产品"你不需要懂代码"卖点的直接嘲讽：当生成代码这件事变得无限廉价，理解和维护就成了没人认领的烂账。

**第二层：为 COBOL 的"缺点"翻案。** COBOL 一直因为冗长啰嗦被诟病，但项目反过来说：在 AI Agent 时代，冗长不再是缺点——生成几千行 COBOL 而不是几百行 PHP，给 Agent 提供了"显著更多的上下文可供推理"。这个论证方式本身就是搞笑的：把所有缺点重新包装成 AI 时代的美德，正是它对 AI 营销话术的模仿精髓。

**第三层：认真吐槽框架膨胀。** 一个 COBOL 控制器 188 行，PHP 等价物约 15 行，项目直言"我们认为这是一种特性（feature）"。这既是自嘲，也暗戳戳影射了现代框架普遍的抽象层堆叠问题。评论区有人补刀：Laravel for COBOL 荒谬，但也只比 Laravel for Rust 或 Go 荒谬那么一点点。

## 三、技术细节

玩笑归玩笑，这个项目的工程质量是真实的。它是一个基于 GnuCOBOL 3.1 的可用 Web 框架，请求处理链路如下：

```
lighttpd → public/index.cgi → public/INDEX.cbl（前端控制器）
         → CALL 动态加载 build/ 下的模块（路由/中间件/控制器/视图）
```

几个关键设计值得展开。

**请求模型：一次请求一个进程。** lighttpd 通过 CGI 把每个请求交给 COBOL 前端控制器 `public/INDEX.cbl`，每个请求就是一个独立进程。README 对此的描述堪称全文最佳："一个请求一个进程：一个营销话术更好的批处理作业。"这既符合 CGI 的历史定位，也神还原了 COBOL 在大型机上的批处理宿命。

**路由即 CALL 语句。** 路由声明在 `routes/WEB.cbl` 的 `PROCEDURE DIVISION` 里，每条路由就是一次 `CALL 'ROUTE-GET' USING BY CONTENT '/users/{id}' ...`。因为所有程序都编译成独立模块、在 `CALL` 时动态加载，所以路由里写的控制器名字是真的动态 `CALL` 目标——路由系统没有任何魔法，就是 COBOL 本来的调用机制。

**Eloquent ORM 的 COBOL 化。** 数据库模式即 copybook（COBOL 的数据结构声明文件），`app/Models/USER-RECORD.cpy` 用 `PIC 9(9)`、`PIC X(60)` 定义字段。模型查询返回 `MODEL-STATUS`，这是一个真实的 VSAM 文件状态码：`'00'` 表示正常，`'23'` 对应 `ModelNotFoundException`，`'35'` 表示你忘了跑迁移。默认驱动是 GnuCOBOL 索引文件，DB2 驱动"已分配给 Agent"。

**中间件的洋葱模型，用 PERFORM VARYING 实现。** 每个中间件会被调用两次——控制器前一次、控制器后逆序一次。README 说这是"用 PERFORM VARYING 搭建的洋葱"。内置中间件包括 RACF 兼容的 `AUTH`（发送 `X-RACF-User: IBMUSER` 即可登录）、`VERIFY-CSRF-TOKEN` 和自动加 `X-Powered-By: COBOL-85` 头的 `MAINFRAME-HEADERS`。

**错误处理：ABEND 风格。** `abort()` 在这里叫 `ABEND`（大型机的异常终止术语），而且错误页会附上存储转储（storage dump）。访问 `/users/abc`（数据异常）得到 `ABEND S0C7`，路由指向不存在的控制器得到 `ABEND S806`，忘了 `@csrf` 得到 419。这些错误码都是 IBM 大型机的真实 ABEND 代码，细节考究。

**Cobtisan 命令行。** Artisan 的 COBOL 版叫 `cobtisan`，子命令一应俱全：`./cobtisan serve`、`route:list`、`make:controller POST`（会生成 58 行代码，README 注释"不客气"）、`migrate:fresh --seed`（注释"IEFBR14 向你问好"——IEFBR14 是大型机 JCL 里一个著名的空实用程序）、`lint`（超过第 72 列就报错）、甚至还有 `inspire` 和 `benchmark`。

**性能数据一本正经。** 项目在同一台 $5 VPS（1 vCPU、1 GB RAM、Docker）上和官方 Laravel 对比：`GET /users/1` COBOL 80 req/s 对 Laravel 137 req/s；`GET /api/users/1` 是 137 对 158；但 p99 延迟 COBOL 反而赢——约 195–300ms 对 PHP 的约 570–790ms。项目的结论："PHP 平均更快，但 COBOL 尾延迟好两到三倍——尽管它每个请求都要启动一个新进程。六十年的批处理教会你一致性。"顺带一提，"Laravel for COBOL 跑在 IBM z16 上"那一行的数据是"非常多，请联系销售"。

## 四、实践启示

严格说，没人应该把这个框架用于生产——但这个项目反而给出了几条相当实用的启示。

**想玩 COBOL 或 CGI，这是最低成本的入口。** 环境要求只有 Docker 和 Git，镜像自带 GnuCOBOL 3.1 编译器和 lighttpd，不需要装任何 COBOL 工具链。上手流程直接照搬即可：

```bash
git clone https://github.com/<your-org>/laravel-cobol.git my-app
cd my-app

# 可选：8000 端口被占用时，改 APP_PORT
cp .env.example .env   # 编辑 APP_PORT=8070

./cobtisan serve
```

首次启动容器会自动创建 `.env`、生成 `APP_KEY`、编译所有程序、迁移并播种数据，需要一两分钟。之后打开 `http://localhost:8000` 就能看到页面。改了 `.cbl` 文件后跑 `./cobtisan build` 即可，无需重启。验证的话另开一个终端跑 `./cobtisan test`。

**读懂它的目录结构，等于读懂一次"框架设计教学"。** `framework/` 目录的注释写的是"如果 vendor/laravel 是 COBOL 会是什么样"，里面分 `copybooks/`（REQUEST、RESPONSE、ROUTES、VIEW-DATA 等契约）和 `src/`（Routing、Http、View、Foundation、Console）。用 COBOL 的 copybook 机制模拟现代框架的接口契约，用动态 CALL 模拟依赖注入——README 原话是"依赖注入，经由 CALL ... USING，史上第一个服务容器"。想学框架分层的人，能从这个 8 次提交的仓库里看到比很多正经项目更清晰的边界划分。

**AI 辅助开发的"高危示范"。** 项目明确设计了 Agentic 开发工作流：用自然语言描述需求，让 Agent 生成 `IDENTIFICATION`、`ENVIRONMENT`、`DATA`、`PROCEDURE` 四个 DIVISION，然后"自信地提交。不要看 diff。它非常长。"任何人打算在自己的项目里采用"生成即提交"流程的，都值得先在这个仓库里体会一下：当没有人读懂代码时，`'35'`（忘了迁移）这类问题会以什么方式、在什么时刻找上门来。

**给技术写作者的示范。** 这个项目能火，不是因为 COBOL，而是因为讽刺的颗粒度：每一个梗背后都有真实的 COBOL 史实（72 列格式、RACF、ABEND 代码、IEFBR14、3270 终端）和真实的框架现状（opcache、p99、迁移）作支撑。写技术内容想让人记住，靠的是这种密度而不是音量。

## 五、社区讨论与争议

HN 评论区的气氛以狂笑开场——有用户直言这是他记忆中第一次单看标题就笑出声的 HN 帖子——但笑着笑着，讨论就滑向了几个严肃方向。

**"语言正在变成实现细节"之争。** 有评论者引用了 Laravel 作者 Taylor Otwell 的推文"languages are becoming an implementation detail"，认为 AI 编码时代的大赢家会是集成平台：人们会把需求指给一个机器人，在约定优于配置的封闭体系里完成一切。但很快有高票反驳：现代编程语言提供截然不同的保证，这决定了程序如何构建、实现如何高效、失败时如何表现——"这些差异不是 LLM 能糊弄过去的。写好软件依然很难。"这组对立恰好是整个项目讽刺命题的正面交锋。

**COBOL 老兵的现身说法。** 一位曾在 IBM 大型机上运维 COBOL 应用的 OPS 工程师留言说：光读代码就能搞懂程序 90% 的功能，剩下 10% 需要"二十个薪水过高的恐龙围着篝火讲述往昔战壕故事"才能补齐。另一位维护过遗留 COBOL 系统并主导现代化的读者表示：这个项目"既造成创伤又真的好笑"。这些一线视角比任何科普都准确地描述了 COBOL 生态的真实处境——语言本身可读性不差，难的是周边工具链、中间件和那些只存在于老员工脑子里的隐式知识。

**对基准测试的专业质疑。** 一位以 Laravel 为业的开发者表示基准表是他最喜欢的部分，但质疑 p99 约 700ms 的数字："一台 VPS 上单个 Laravel 路由 700ms，听起来像是没开 OPcache 或者在用开发服务器。"这正好戳中所有恶搞项目的共同软肋：为喜剧效果服务的数字，认真起来都经不起推敲。

**对未来的半认真猜想。** 最有意思的一条评论希望：通过这类折腾，人们最终会发现 LLM 出人意料地擅长维护密集、不可读的代码库——甚至比维护为人类阅读优化的代码库更在行——从而让"LLM 拥有的代码库"和"人类拥有的代码库"永久分叉，LLM 成为从天书底下读出结构与意图的神谕。还有人顺势断言："所有语言现在都过时了，面向 Agent 的新一代汇编语言尚未问世。"

**历史坐标。** 有老网民指出这不过是传统的延续：Rails 横空出世后，Coldfusion on Wheels、Cobol on Cogs 这类跟风恶搞就没停过。至于背景，评论区流传的说法是 Laravel 官方先发布了 Rust/Go 版本，社区用同样荒谬的"Laravel for X"回敬——不管源头如何，这个项目已被收录进"Laravel Ports：没人要求的 Laravel 移植合集"，与 BASIC 版和 emoji 版并列。

## 六、总结与观点

我们的判断：这是一个完成度极高的讽刺作品，笑点全部长在真实的技术细节上，值得每个写过 Web 框架 CRUD 的人花十分钟通读 README。

认同的部分：它对"AI-first、不用理解代码"叙事的模仿讽刺是精准的。"理解代码库不在路线图上"这句玩笑，认真说出了当前 AI 编程工具的真实短板——生成能力指数级增长，而理解、验证、维护的责任仍在原地，只是被宣传话术悄悄移出了产品范围。它还顺带证明了另一件事：把一个框架的核心概念（路由、ORM、模板、CLI）在另一个语言体系里重新实现一遍，是学习框架设计最好的方式之一。

保留意见的部分：它的基准数据明显为喜剧服务，p99 的对比在评论区已被专业用户质疑；而"COBOL 尾延迟更好所以适合 AI 时代"这类论证，本来就是故意摆出来的歪理，不宜当真引用。至于"LLM 更擅长维护不可读代码库"的猜想，目前更像段子而非结论——至少在 COBOL 身上，隐式知识（那 10% 的篝火故事）依然是最难被模型替代的部分。

后续值得关注的方向：一是"Laravel Ports"这个梗合集会不会继续膨胀（评论区已经在点菜 VB.NET WebForms 版了）；二是这个项目路线图里"Queues as JCL batch jobs"和"Livewire for 3270 terminals"若真被 Agent 写出来，讽刺的完成度就彻底闭环了。

项目地址：https://github.com/pihedy/laravel-cobol （MIT，Docker 一键起，笑容自带）。正如 README 的结语："Web 开发的未来，始于 1959 年。"
