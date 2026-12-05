---
title: "9.3 MB 的 Rust 重写出 99.93% 的 Pandoc：Weavon 的效率野心与 GPL 争议"
date: "2026-12-05T20:00:00+08:00"
description: "Show HN 热帖 Weavon 宣称用安全 Rust 实现了 Pandoc 3.13 的 99.93% 兼容性，二进制体积缩小 20 倍、速度快 15-50 倍，还能不装 TeX 直接出 PDF。本文拆解其技术实现、基准数据，以及评论区激烈争论的 GPL 许可证洗稿问题。"
author: "Cheman"
slug: hn-weavon-pandoc-in-rust
source_article: "https://github.com/weavon/weavon"
source_name: "Hacker News"
draft: false
tags: ["Weavon", "Pandoc", "Rust", "文档转换", "GPL", "开源", "GitHub Trending"]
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

本文基于 <https://github.com/weavon/weavon> 的解读与延伸，观点归纳自原文及 Hacker News 社区讨论（[讨论帖 #50762625](https://news.ycombinator.com/item?id=50762625)）。

今天 Hacker News 上一个 Show HN 帖子火了：**Weavon**，一个用安全 Rust（safe Rust）写成的 Pandoc 3.13 直接替换品（drop-in replacement）。标题里的三个数字就把人钉住了——99.93% 兼容、9.3 MB 体积、快 15-50 倍。帖子发布约 19 小时拿到 316 分和 137 条评论，作者 deyvium 一个人站在评论区回应了几十轮提问。但让它冲上热榜的除了工程数字，还有一场关于 AI 时代 GPL 许可证边界的激烈争吵：一个重写过 GPL 项目的"干净室实现"，如果主要由 LLM 完成，还算干净吗？

## 一、事件背景

Pandoc 是文档转换领域的事实标准，由哲学教授 John MacFarlane 开发维护近二十年，Markdown、HTML、Word、LaTeX 之间互转几乎都靠它。但它有两个老毛病：官方发布的二进制有 195 MB，而且生成 PDF 通常要求装上好几个 GB 的 TeX Live。对 CI 流水线和轻量容器来说，这套依赖一直是个负担。

Weavon 的卖点正打在这两处：

- **体积**：macOS ARM64 上剥离后的二进制仅 9,256,784 字节（约 9.26 MB），除 libSystem 外无运行时依赖；
- **免 TeX 出 PDF**：v0.2.0 内置纯 Rust 的 PDF 引擎，`--pdf-engine=embedded` 一个参数直接产出 PDF 1.7，不调外部程序；
- **兼容性**：官方基线测试 65,937 个单元通过 65,891 个（99.93%），其中 65,776 个输出与 Pandoc 逐字节一致；
- **速度**：作者给出的基准测试显示比 Pandoc 3.13 快 15.3 到 49.7 倍，峰值内存低 5.6 到 19.2 倍。

仓库目前 478 star、12 fork，共 39 个提交，双许可 MIT / Apache-2.0，当前版本 v0.2.0。项目定位是"独立实现"，支持 52 种输入格式和 77 种输出格式，覆盖 Lua 5.4 过滤器、citeproc 引文处理和 194 种语言的语法高亮。

## 二、核心观点拆解

**兼容性声明是这份工作的核心。** README 给出的合规数据相当细：输入格式 52 项中 50 项通过，输出格式 77 项中 75 项通过，扩展（extensions）90 项全过，Lua 5.4 API 名称 468 项完全一致，230 份真实文档的语料测试 690 项全部相等。连 Pandoc 3.13 自带测试套件也跑了 2,231 项中的 2,228 项——仅有的 3 个失败项是 shell 补全脚本测试，因为那些脚本是 GPL 文本，作者主动排除了它们。46 个"有意保留差异"的单元单独列在已知差异清单里。这种把每个数字都给出处的写法，在 Show HN 项目里并不多见。

**"免 TeX 的 PDF"有明确的边界。** 内嵌引擎不做的事说得很直白：它不重新实现 TeX Live。如果文档依赖 TikZ 或自定义宏包，仍要走 `--pdf-engine=lualatex` 等 15 种外部引擎之一。内嵌引擎的路径是跳过生成 `.tex` 中间文件，直接把 Pandoc AST 排版成 PDF 1.7，支持书签、链接、表格、脚注、图片嵌入、Unicode 字体子集化和无障碍标签（PDF tags），配合 `SOURCE_DATE_EPOCH` 可实现逐字节可复现输出。

**Beyond Pandoc 的原生模式是另一条增长曲线。** 以 `weavon`（而非 `pandoc`）身份运行时，它会解锁一批 Pandoc 没有的能力：面向 RAG 场景的 `weavon chunk`（输出带标题面包屑和 token 估算的 JSON Lines）、`-t llm-markdown` 一键提取网页正文、`weavon diff` 输出 Word 修订格式（原生 `<w:ins>`/`<w:del>`）的语义对比、沙箱化的 WebAssembly 过滤器、内置 LSP 和 MCP 服务器、Mermaid/Graphviz/D2 的纯 Rust SVG 渲染，以及面向 Hugo、MkDocs、Docusaurus、Starlight、MyST 的五种静态站点 Markdown 写出器。

## 三、技术细节

**兼容是怎么"考"出来的？** 作者在评论区说明了流程：仓库不含 Pandoc 的 Haskell 源码和测试文件，项目规则禁止阅读 Pandoc 源码，行为开发对照的是 Pandoc 手册、文档化接口和作为黑盒测试预言机（black-box oracle）运行的 Pandoc 3.13 二进制。测试基建在 `spec/` 目录下有完整的基线 JSON 记录，一个测试单元"相等"的定义是输出、警告和退出码三者都与 Pandoc 一致。这本质上是把兼容性当成一个持续回归问题来管理，而不是一次性口号。

**性能数字长这样。** 官方基准（Apple Silicon ARM64、安静系统、1 MB 文本输入、毫秒中位数）里几个代表性条目：

- `md-html`：Weavon 62.61 ms vs Pandoc 2300.01 ms（36.7 倍）
- `docx-json`：54.65 ms vs 1805.26 ms（33.0 倍）
- `html-json`：19.53 ms vs 807.27 ms（41.3 倍）
- `md-html-nohl`（关语法高亮）：44.82 ms vs 2227.26 ms（49.7 倍）

这些数字来自项目自己的 benchmark 表，尚未见独立第三方复现，但量级差距（一到两个数量级）与"Haskell 运行时 + 重型依赖 vs 静态 Rust 二进制"的常识一致。

**嵌入能力是选 MIT/Apache 的直接动机。** 项目提供了 C ABI（`weavon-c` crate）、PyO3 Python 绑定、Node-API 绑定和浏览器 WASM 模块，每次调用跑在无文件、无网络、无进程的沙箱里，输入输出上限 64 MiB。作者解释许可证选择时提到：进程内嵌入（embedding）是主要目标之一，而 GPL 会阻碍这种使用方式；这与 Pandoc 生态里 pandoc-types、citeproc 等伴侣库本身采用 BSD/MIT 的事实也是一致的。

**Docker 场景特别值得一提。** 官方镜像 `ghcr.io/weavon/weavon` 没有 shell、没有 TeX，照样能写 PDF——"空气隔离（air-gapped）CI 里一个 9.3 MB 二进制直接出 PDF"这个画面，就是整个项目最直观的卖点。

## 四、实践启示

安装极其简单，一条命令装进 `~/.local/bin`（命令均出自 README）：

```bash
curl -fsSL https://weavon.org/install.sh | sh
```

想立刻把现有 Pandoc 脚本无缝切过去，加 `--as-pandoc`，安装器会把 `~/.local/bin/pandoc` 链接到 Weavon，此后每个 `pandoc` 命令都以 Pandoc 3.13 兼容模式运行：

```bash
curl -fsSL https://weavon.org/install.sh | sh -s -- --as-pandoc
```

最小可运行示例，第一条就是无 TeX 出 PDF：

```bash
# Markdown 转 HTML
weavon notes.md -o notes.html

# 不装 TeX 直接写 PDF
weavon notes.md -o notes.pdf --pdf-engine=embedded

# 整个目录按 web profile 并行转换
weavon build docs/ --output-dir site/ --profile web

# 两个版本文档对比，输出 Word 修订格式
weavon diff contract-v1.docx contract-v2.docx -o redline.docx
```

包管理器用户走 Homebrew（`brew install weavon/tap/weavon`）、Scoop 或 `cargo binstall`；GitHub Actions 官方 action 支持 `as-pandoc: true`，让现有的 Pandoc/Quarto/Make 步骤零改动切到 Weavon。

谁最该关注这个项目？三类场景：一是 CI 里做批量文档转换的团队，15-50 倍的速度差和 20 倍的体积差直接转化成构建时长和镜像大小；二是搭 RAG 管道的工程师，`weavon chunk` 和 `llm-markdown` 把"文档到检索分块"这条脏活变成了标准命令；三是想在 Python/Node/浏览器里进程内嵌转换能力的开发者，之前这条路在 Pandoc 上基本只能靠子进程调用。

需要保持清醒的一点来自评论区（HN 用户 kccqzy）：如果你用 LaTeX 是为了它的排版质量——断行算法、microtype——那 Weavon 的内嵌 PDF 引擎替代不了 TeX 的排版水准，这条路上 `--pdf-engine=typst` 或 `lualatex` 仍是正解。kccqzy 自己的结论很务实：PDF 场景继续用老方案，但"下次转 Markdown 到 HTML 会试试 Weavon"。

## 五、社区讨论与争议

**与 Typst 的关系是最常见的疑问。** 好几位评论者（kleinicke、AIShill101）第一反应是"这和 Typst 比怎么样"。作者的回答把定位切清楚了：Typst 是排版语言和布局引擎，Weavon 是 52 格式的 Pandoc 替代品，两者不竞争而是配套——Weavon 既能读写 Typst 格式，也支持 `--pdf-engine=typst`。用户 jwr 佐证了这种组合的真实用法：Markdown 进 Pandoc、Typst 做渲染引擎，出软件设计文档的 PDF，用得很满意。

**真正的风暴中心是 GPL 问题。** 用户 cobbal 开了第一枪：网站看起来"像 Claude 吐出来的"，一个由在 Pandoc 源码上训练过的模型写成的实现，凭什么叫干净室（clean-room）？"自动化的 GPL 洗白让人反胃。"用户 genxy 说得更狠："你没有构建 Weavon，你构建的是用 LLM 构建 Weavon 的系统。这是把 GPL 代码洗成 Apache+MIT 的恶劣操作。"

作者 deyvium 的回应值得逐句看。他承认重度使用了 AI 编码工具，承认"没有一个独立开发者能在发布日证明四五年的维护寿命"，但同时说明：仓库里没有 Pandoc 的 Haskell 源码和测试文件，一切行为对着 Pandoc 二进制黑盒测出来；从 Pandoc 生态复用的只有 BSD/MIT 许可的伴侣库，版权声明全部保留在 `third_party/licences/`。

社区没有一边倒。反方（dofm、coldpie、riedel）认为这本质上是"用 LLM 复制了别人毕生的工作，却抹掉了原作者的许可选择"，是对作者署名权的侵犯；用户 q4y2u35uk 的对比很扎心："八年、600 位贡献者、两万次提交的历史，对阵一个三天的低投入 slop 项目。"正方 haberman 则搬出几十年的先例：Wine、Samba、ReactOS、FreeDOS 都是对专有软件的重新实现，开源世界为"以自己的条款许可互操作实现"争了很多年——难道这些都该在道德上归属于微软？

有意思的是这场争论当场改变了项目。用户 paaloeye 发现作者根据反馈改了 README：删掉了"clean room"这个说法，改为如实描述"AI 辅助、黑盒测试、禁止阅读 Haskell 源码"的流程，并新增了致谢（Acknowledgements）章节，直接致敬 John MacFarlane 和 Pandoc 贡献者。无论立场如何，"帖子发出去 19 小时内，社区压力转化成了仓库里的两个 commit"，这本身就是开源治理还在运转的证据。

第三条支线是可持续性质疑。用户 bscphil 的问题很代表性："vibecode 一个满足你所有需求的东西太容易了，热度过去后弃置在 GitHub 上烂掉也太容易了——你有长期维护计划吗？"作者没有给出漂亮话，只给了两个降险理由：drop-in 模式意味着随时可以切回 Pandoc，没有私有格式锁定；以及承认"谁在发布日承诺 Debian 级稳定性都是在猜"。还有一条温暖的插曲：好几位评论者跑去夸作者的个人网站做得漂亮，与许可之争形成了奇妙的情绪对冲。

## 六、总结与观点

我们的判断分三层。

工程层面，这份工作是认真的。99.93% 不是一个营销数字——它的背后是 65,937 个有 JSON 记录的基线单元、230 份真实文档语料、对每个失败项的归因说明。即便你不用 Weavon，这套"把兼容性做成持续回归测试体系"的方法论也值得借鉴。

伦理层面，GPL 之争没有赢家也没有定论。作者的工程隔离（黑盒预言机、禁读源码、第三方许可审计）符合传统干净室实践的字面要求，但"模型在 GPL 语料上训练过"这一点让"干净"二字失去了传统含义——正如评论区指出的，这在今天的法律和技术条件下都无法证明或证伪。值得肯定的是作者对批评的即时响应；值得警惕的是，如果这种模式成为常态，GPL 阵营二十年的 copyleft 实践确实面临被技术性架空的风险，而 smartmic 评论里那句"FOSS 许可证正在变得无关紧要"恐怕不是危言耸听。

实用层面，建议按场景分流。CI 批量转换、RAG 管道、进程内嵌入、无 TeX 环境出 PDF——这四个场景 Weavon 现在就能创造真实价值，试错成本几乎为零（装上试试，不合适一条 `weavon setup --unlink` 退回）；而依赖 TikZ、microtype 级排版质量的出版级 PDF，以及看重 Pandoc 社区和二十年底蕴的团队，留在原处也完全合理。项目只有 39 个提交、发布不到两个版本，长期维护能力尚待时间验证——不妨把 v0.3.0 能否按时交付、基线测试能否跟上 Pandoc 新版本，作为观察它是否值得长期投入的两个信号。

项目地址：<https://github.com/weavon/weavon>，在线试玩：<https://weavon.org/playground>。
