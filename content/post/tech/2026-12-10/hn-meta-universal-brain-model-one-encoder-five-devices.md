---
title: "Meta 的通用大脑模型：一个编码器读懂五种脑信号，113k 小时预训练"
date: "2026-12-10T21:05:00+08:00"
description: "Meta FAIR 开源 Universal Brain Model，用同一个编码器处理 EEG、MEG、iEEG、fMRI、fNIRS 五种脑记录设备，在 113k 小时数据上预训练，并在 NeuralBench 的 74 个任务上刷新成绩。本文拆解它的 token 化设计、预训练目标、模型规模与工程细节，并整理 Hacker News 上的争议。"
author: "Cheman"
slug: hn-meta-universal-brain-model-one-encoder-five-devices
source_article: "https://github.com/facebookresearch/universal-brain"
source_name: "Hacker News"
draft: false
tags: ["脑机接口", "基础模型", "神经科学", "Meta", "开源"]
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

本文基于 <https://github.com/facebookresearch/universal-brain> 的解读与延伸，观点归纳自项目 README、论文摘要信息及 Hacker News 讨论区（<https://news.ycombinator.com/item?id=50832741>）。

2026 年 12 月，`facebookresearch` 放出了 **Universal Brain Model**（通用大脑模型）。它做的事情可以一句话说完：把 EEG、MEG、颅内 EEG、fMRI、fNIRS 这五种原理完全不同的脑记录数据，切成同一种 token，喂进同一个 Transformer 编码器。预训练用了 113k 小时的人脑记录，目标是掩码信号重建加刺激预测。仓库上线当天在 Hacker News 拿到 265 分、153 条评论，GitHub 上 888 star、97 fork——但整个仓库只有 1 个 commit，v0.1 权重还是"预训练研究子集"训练的版本。这种"论文先行、代码刚落地"的状态，本身就值得聊一聊。

## 一、事件背景

脑信号的基础模型这两年并不稀缺。EEG 方向有 LaBraM、Brant 之类的专用模型，fMRI 有各家的体素级编码器，语音和视觉的神经编码也各有专攻。问题在于：**每换一种采集设备，就得换一套预处理、一套 tokenizer、一套模型、一套评测**。一个实验室同时有 EEG 和 fMRI 数据，基本等于养两个互不通话的技术栈，数据没法合并，结论没法比较。

Universal Brain Model 的切入点就是把这个"设备墙"拆掉。README 的 Highlights 写得很直白：

- **一个模型，五种设备**：EEG、MEG、iEEG、fMRI、fNIRS，每种设备走自己的输入层，之后共享同一个编码器主干。
- **113k 小时预训练**：通过重建被掩码的脑信号、同时预测被试当时接收的刺激（文本、语音、图像、视频）来学习表征。
- **NeuralBench 全设备第一**：74 个任务、60 个对比模型，作者声称在每个设备分组上都排第一，并且性能随模型规模和算力增长。
- **权重开放**：xtiny 到 base 四个尺寸可以直接从 Hugging Face 拉取，代码 MIT，权重 CC BY-NC 4.0（禁止商用）。

这里的"第一"需要打个括号：NeuralBench 的评分方式是"每个任务上，模型得分相对该任务最佳模型得分的比值，再按设备内任务取平均"，这是作者自己搭的评测口径。榜单是不是经得起第三方复现，是另一回事——后文会展开。

值得注意的背景是作者名单。引用信息里出现了 Hubert Banville、Stéphane d'Ascoli、Bruno Aristimunha、Jean-Rémi King、Arnaud Delorme 这些名字，分别对应 Meta FAIR 的脑机接口团队、MNE-Python 生态、以及此前 EEG 基础模型（如 Brain2Qwerty 一类工作）的核心作者。`pip install universal-brain` 会顺带装上 `neuroai` 0.5.0 系列包，说明它不是孤立的一次性仓库，而是长在既有神经 AI 工具链上的一环。

## 二、核心观点拆解

抛开营销词汇，这篇工作其实只主张了四件事，每一件都可以单独检验。

### 1. 统一表征的关键不在模型，在 token 化

五种设备的物理量纲完全不同：EEG 是头皮电极的微伏级电位，MEG 是磁场，iEEG 是直接插在皮层上的电极，fMRI 是 1 Hz 的血氧信号，fNIRS 是近红外光的吸收差。它们的时间分辨率差两个数量级，空间定义方式也完全不一样（传感器坐标 vs 脑区 vs 灰度坐标）。

如果直接把这些信号塞进同一个 Transformer，模型只会学到"这是哪种设备"而不是"大脑在做什么"。所以这项工作的重心其实落在输入管线上：**每种设备用各自的采样率、滤波、归一化和窗口长度，但最终都被切成"时间块 × 通道"的 token 序列，通道位置统一投影到 MNI305 标准空间（fMRI 用 fs_LR 的 91k 灰度坐标）**。位置信息以坐标形式注入，而不是靠固定通道编号。这样一来，同一个模型看到 64 导 EEG 和 200 导 MEG，理解方式是"一堆带三维坐标的时间序列"，而不是"第 17 号通道"。

这是全文最值得学的一点：跨模态统一，先统一"索引坐标系"，再谈模型结构。

### 2. 预训练目标是"重建 + 对齐"，不是分类

多数脑信号模型是判别式的：给一段信号，预测被试在看什么、想动哪只手。这类目标的上限被标注数据量死死卡住，而脑数据的标注极其昂贵。

Universal Brain Model 走的是自监督路线：遮住一部分脑信号让模型还原（masked signal reconstruction），同时要求模型从脑信号预测刺激的嵌入表示。刺激侧的嵌入不是随便找的，而是三个成熟模型拼起来：

- Llama-3.2-3B 的文本嵌入（3,072 维）
- w2v-BERT 2.0 的语音嵌入（1,024 维）
- DINOv2-large 的图像嵌入（1,024 维）

拼成 5,120 维的"刺激特征"，时间粒度 50 ms。这就把脑信号拉到了一个和语言/视觉模型共享的语义空间里——**脑信号不再只是"一段波形"，而是"一段可以被文本和图像解释的表示"**。这也是为什么论文标题强调 "unified architecture to scale"：规模律要成立，前提是有一个足够通用的学习信号，而重建 + 跨模态对齐恰好提供了这个信号。

### 3. 性能确实随规模增长

README 给了一张 scaling 图，声称从 xtiny 到 base 再到未发布的 large，各设备的相对得分单调上升，且没有明显饱和。这一点比"拿了几个第一"更重要——**如果一个架构只是在某个尺寸上刷了榜，它大概率是调参调出来的；如果 scaling 曲线干净，才说明架构本身有承载力**。

不过要注意，已发布的 v0.1 checkpoint 只在预训练研究的一个子集上训练过，官方明确说"更新的 checkpoint 和 large 模型即将发布"。换句话说，现在能下载到的权重，并不是论文里那条曲线的最右端。

### 4. 评测口径统一到 NeuralBench

NeuralBench 把 74 个任务按设备分组，60 个模型同台，用"相对最佳模型"的归一化分数比较，避免不同任务的绝对指标（AUC、准确率、相关系数）不可比的问题。这个做法在跨领域评测里很常见（类似 GLUE/SuperGLUE 的相对分），好处是能横向看"这个模型离 SOTA 差多少"，坏处是榜单被单一团队维护时，任务选择和预处理细节会强烈影响排名。

## 三、技术细节

### 输入管线：五种设备，五套参数

README 给了一张非常实在的预处理表，这是复现时最容易踩坑的地方：

| 设备 | 采样率 | 滤波 | 归一化 | 窗口 | 一个 token | 通道描述 |
|------|--------|------|--------|------|-----------|----------|
| EEG | 200 Hz | 0.1–75 Hz 带通，50/60 Hz 陷波 | 逐通道 robust scaling，截断 ±20 | 8 s | 单通道 0.5 s | MNI305 三维坐标（米） |
| MEG | 200 Hz | 同 EEG | 同 EEG | 8 s | 单传感器 0.5 s | MNI305 位置(3) + 方向(3) + 磁强计/梯度计 one-hot(2) |
| iEEG | 500 Hz | 0.1–200 Hz 带通，50/60 Hz 陷波 | 同 EEG | 8 s | 单触点 0.5 s | 头坐标系三维坐标（米）× 4.348，可选脑区与类型 |
| fMRI | 1 Hz | 去趋势 | 逐灰度 z-score | 16 s（刺激后 5 s 起） | Glasser 分区 2 s | 91k fs_LR CIFTI 灰度坐标，标准顺序 |
| fNIRS | 5 Hz | 0.01–0.5 Hz 带通 | robust scaling，截断 ±5 | 16 s（刺激后 5 s 起） | 源-探测器对 2 s | 对中点 MNI305 坐标（米），可选脑区/类型；间距 <15 mm 的通道丢弃 |

几个细节值得单独说：

**iEEG 坐标乘了 4.348**。这不是随手写的魔数，而是把个体头坐标系下的物理坐标缩放到与 MNI 空间可比的量级（成人脑半径与单位球半径的比例关系）。这种"物理量纲对齐"在跨被试建模里非常关键，很多模型失败的原因就是坐标尺度不一致。

**fMRI 和 fNIRS 的窗口从刺激后 5 秒起算**。因为血氧响应（BOLD / hemodynamic response）有 4–6 秒延迟，取刺激瞬间的信号等于取了个寂寞。这两个设备的窗口都是 16 秒，token 长度 2 秒——正好对应血流动力学的时间尺度。

**fNIRS 把同一对源的 HbO 和 HbR 当成连续两个通道**。这是 fNIRS 领域的惯例，因为氧合与脱氧血红蛋白的变化方向相反，成对输入能让模型直接学到这种反相关。

**fNIRS 丢弃间距小于 15 mm 的通道对**。太近的源-探测器对测到的是浅层头皮血流而不是脑皮层信号，属于噪声源而非信息源。

### 编码器与模型规模

主干是标准的 Transformer，尺寸分五档：

| 模型 | 编码器结构 | 参数量 | 含输入投影的参数量 |
|------|-----------|--------|-------------------|
| xtiny | 6 层，宽 128 | 1.6M | 46M |
| tiny | 12 层，宽 192 | 5.3M | 50M |
| small | 12 层，宽 384 | 21M | 66M |
| base | 12 层，宽 768 | 85M | 130M |
| large（未发布） | 24 层，宽 1024 | 308M | 354M |

注意"编码器参数量"和"总参数量"差了 30–45M，这部分就是**每个设备专属的输入投影层**。五种设备各有一套，把不同维度的通道描述（坐标、方向、类型 one-hot）投影到统一宽度。这也是"一个模型"说法的技术前提：主干共享，入口分离。

### 推理接口

安装与最小示例（与 README 逐字一致）：

```bash
pip install universal-brain
```

要求 Python 3.12 或更高。首次使用时权重自动从 Hugging Face Hub 下载，无需登录。

```python
import mne
import torch
from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # 三个 8 秒窗口

with torch.no_grad():
    tokens = encoder(**inputs)      # (3 windows, 60 channels x 16 patches, 768)
    embedding = tokens.mean(dim=1)  # 每个窗口一个向量，可接线性探针
```

`device` 支持 `"eeg"`、`"meg"`、`"ieeg"`、`"fnirs"`、`"fmri"`；模型尺寸支持 `"xtiny"`、`"tiny"`、`"small"`、`"base"`；`revision=` 可以锁定 Hub 上的版本，也可以直接传本地 checkpoint 路径（已下载的权重，或自己预训练的结果）。

如果不走 `load_processor`，直接传张量也可以：形状是 `(windows, channels, samples)`，除 fMRI 外都需要 `channel_positions`；iEEG 和 fNIRS 在已知脑区和类型时，分别放进 `channel_regions` 和 `channel_types`。

### 预训练基础设施

训练用 Slurm 调度，`universal_brain/launch.py` 是入口：

```bash
python -m universal_brain.launch --devices eeg meg --size base --print  # 打印配置
python -m universal_brain.launch --grid scaling                          # 跑发布的几个尺寸
```

配置在环境变量里（`universal_brain/config_utils.py`）：

| 变量 | 默认值 | 用途 |
|------|--------|------|
| `NEURALSET_STUDY_FOLDER` | `~/studies` | 数据集目录，一个 study 一个文件夹 |
| `UNIVERSAL_BRAIN_DIR` | `~/universal-brain` | 缓存（`cache/`）与运行结果（`results/`） |
| `NEURALSET_PRESETS_CACHE_FOLDER` | NeuralSet 默认 | 预设特征提取器的缓存 |
| `SLURM_PARTITION` / `SLURM_QOS` / `SLURM_ACCOUNT` / `SLURM_CONSTRAINT` | 集群默认 | 训练作业 |
| `EXTRACTOR_PARTITION` / `EXTRACTOR_QOS` | 集群默认 | 刺激特征提取（GPU/CPU 作业） |
| `CPU_PARTITION` / `CPU_QOS` | 集群默认 | 脑信号预处理、study 时间线、NeuralBench 启动器 |
| `WANDB_HOST` / `WANDB_ENTITY` | 默认 | W&B 日志 |

一个工程细节：**没有安装 study 类的数据集会被自动跳过**，公开数据集通过 NeuralFetch 提供；NeuralBench 的测试数据在预训练时被显式排除。这条约束很重要——如果测试集泄漏进预训练，榜单数字就没有意义了。官方声称做了隔离，但外部无法直接验证。

### NeuralBench 评测

```bash
pip install neuralbench
neuralbench eeg lite -m universal_brain_eeg -w frozen_no-agg_attentive lpft_no-agg_attentive \
  --checkpoint hf://facebook/universal-brain-small
```

两种评测模式：`frozen` 是冻结编码器只训线性头（衡量表征质量），`lpft` 是线性探针加微调（衡量上限）。`--checkpoint` 可以换成任意尺寸。这种"冻结 + 微调"双轨评测，是基础模型该有的自证方式。

### 教程与数据

五个 notebook，都能在 CPU 上几分钟跑完（用 tiny 模型）：

- `eeg_meg_decoding.ipynb`：从 1 秒 MEG 判断 4 种刺激（左/右，音调/棋盘格），然后换 EEG；数据是 MNE sample（1.6 GB）。
- `ieeg_decoding.ipynb`：从每秒 ECoG 预测左手握力；Merk et al., 2022，单个病人（33 MB）。
- `fnirs_decoding.ipynb`：从 30 秒 fNIRS 判断被试是 18–35 岁还是 69 岁以上，模型在其它 dyad 上训练；InterGenSynchrony，31 对（170 MB）。
- `fmri_decoding.ipynb`：从 4 秒 fMRI 判断图像里有没有动物；NOD，单被试 6 个 run（560 MB）。
- `fmri_volumetric.ipynb`：从最初几秒的 fMRI 体积判断儿童/成人，MNI 空间投影到 fs_LR，用 Connectome Workbench；nilearn 开发数据集，66 人（400 MB）。

注意这些 notebook 大多是**单被试或小样本**，定位是"跑通管线"，不是"证明泛化"。

## 四、实践启示

### 对神经科学研究者的直接价值

最有用的不是那个"第一名"，而是**冻结表征 + 线性探针**这条低成本路径。以前比较两个脑区、两种任务、两批被试，需要各自设计特征和分类器；现在可以把信号丢进同一个编码器，取出 token 均值，跑同一个线性分类器，差异就直接可比了。跨设备比较尤其如此——同一个被试的 EEG 和 fMRI 数据，第一次能落在同一个向量空间里做对齐分析。

### 对 ML 工程师的范式迁移

这套设计对任何"多传感器时序"场景都成立：

1. **入口分离、主干共享**：不同传感器用各自的 tokenizer 和投影层，主干共享参数。这比"把所有通道拼成一个大矩阵"稳健得多。
2. **坐标即位置编码**：不要用通道索引做位置编码，用物理坐标。设备一换，索引全乱，坐标不变。
3. **采样率归一化到统一 token 时长**：EEG 200 Hz、iEEG 500 Hz、fMRI 1 Hz，最后都变成 0.5 s / 2 s 的 patch，序列长度可控。
4. **自监督目标要带"外部语义"**：单纯重建只能学到波形统计，加上刺激嵌入预测，才学到语义。工业场景里对应的是"重建 + 与业务标签空间对齐"。

### 对 BCI 产品的意义

xtiny 只有 1.6M 参数（含输入投影 46M），而 8 秒 EEG 窗口切出 16 个 patch、60 通道，序列长度 960。这个规模在边缘设备上不是天方夜谭。如果消费级 EEG 头环（Muse、Neurosity 一类）能提供可用的信噪比，一个轻量编码器做"注意力状态 / 意图粗分类"是有想象空间的。当然，从"分类四种刺激"到"稳定解码语言"，中间隔着好几个数量级的工程难度。

### 合规提醒

代码 MIT，**权重 CC BY-NC 4.0，禁止商业使用**。想拿它做产品原型，先看清楚这条。另外脑数据本身在多数司法辖区属于敏感个人信息，GDPR 和国内《个人信息保护法》都按敏感类别处理，训练和部署时的知情同意、去标识化不是可选项。

## 五、社区讨论与争议

Hacker News 上 153 条评论，大致分成四派，争论焦点不在技术，而在"谁在做"和"做来干什么"。

**第一派：这东西到底能干嘛。** 最高票的提问来自 `androiddrew`，只有一句"Ok, what can we do with this?"。回复从务实到荒诞都有：`mgrandl` 认为最有价值的是**thought-to-text**——给无法使用慢速输入设备的残障人士一条通路，Neuralink 演示过类似能力，但如果开源模型 + 非侵入设备也能做到，"那就是巨大的突破"。`fionaswarovskij` 则指出仓库里的 EEG/MEG notebook 实测过：单被试、1 秒记录、四分类，CPU 两分钟跑完，属于"能跑通"而非"能用"。另一头，`tintor` 直接贴 Neuralink 的机械臂演示，说可以拿来拼积木、画画、开冰箱。

**第二派：隐私恐慌。** `flying_sheep` 一句 "Meta Glasses V8? Ship with mind monitoring LOL" 拿到了不低的位置。`sailfast` 的长评把这个逻辑推到底：如果能用商用硬件找到脑信号与五种传感器之一的映射，那"你在看什么、听什么、想打什么字"都可被推断，"真正意义上的测谎仪、真正意义上的读心器"。`gabmartini` 的吐槽更刻薄："我这辈子不会用 Meta 眼镜，因为我没法给大脑装 uBlock Origin。" 还有人反复引用 qntm 的科幻短篇《MMAcevedo》（人脑被扫描上传、成为可无限复制的数字奴隶的设定），把讨论拉向赛博朋克。

**第三派：消费级硬件可行吗。** `reddmachine` 问得实在：这些信号消费级硬件能采吗，还是必须医疗级设备？`kowalej` 给了具体答案：Muse S Athena、Neurosity Crown 这类设备的 EEG 和 fNIRS 质量"相当不错"。`neodypsis` 提出一条更现实的路径：用医疗级设备采高质量数据训练，再蒸馏出适配消费级硬件的替代模型。这其实正是这套架构的潜在用法——**统一表征让"贵的设备教便宜的设备"成为可能**。

**第四派：技术质疑与资本质疑。** `m11a` 有 EEG 癫痫检测的研究背景，他说得很中肯：脑信号信噪比是老大难，模型泛化很差，这直接限制了实际部署，"大模型可能是让它们终于能泛化的路子"——这是支持，但前提是承认现状很差。`duncangh` 则从投资角度开炮：在当前利率环境下，Meta 投这种"Jimmy Neutron 式"的远期货，IRR 怎么算都算不过来，除非有政府拨款或 Chan Zuckerberg 基金兜底。`hora` 补刀："Meta 有没有在任何一条新研究方向上真正赚到过钱？" 反方 `sneak` 认为脑科学是世界上最值得投的领域之一，基础问题一大片空白，AI 加速理解的价值不该用短期 ROI 衡量。

**争议中的共识**：几乎没人质疑"统一多种脑记录 modality"这件事本身的价值。分歧集中在三点——数据从哪来、谁来用、出了事谁负责。

## 六、总结与观点

我的判断分三层。

**技术上，这是对的方向。** 脑信号领域的碎片化程度，和 2018 年之前的 NLP 很像：每个任务一套模型，每个实验室一套预处理，结论无法互相验证。Universal Brain Model 给出的答案——统一 token 化 + 共享主干 + 多模态刺激对齐 + 统一 benchmark——是目前最接近" foundation model 该有的样子"的方案。尤其是把通道位置投影到标准空间、把不同采样率对齐到统一 patch 时长这两招，是真正解决"设备墙"的工程手法，不是包装。

**证据上，要留三分余地。** 三个保留意见：其一，"每个设备都第一"是作者自建 benchmark 自评的结果，NeuralBench 的任务选择和预处理细节会显著影响排名，需要第三方独立复现；其二，v0.1 权重只在一个预训练子集上训练过，现在下载到的不是论文里那条 scaling 曲线；其三，教程全是单被试小样本，跨被试泛化这个脑机接口最硬的骨头，README 没有给出让人信服的证据。等 large 模型和完整 checkpoint 放出，这些问号才可能被拉直。

**伦理上，讨论区的焦虑不是杞人忧天。** 一个能跨设备读脑信号的编码器，能力上是中性的，但 Meta 的商业模式让"数据会被怎么用"这个问题无法回避。技术社区真正该推动的，不是"别做"，而是三条硬约束：脑数据的知情同意与可撤回、模型权重的商用边界（这次是 CC BY-NC，算克制）、以及"解码意图"类应用的明确禁用清单。开源代码 + 非商用权重，是目前比较务实的平衡点。

**适合谁**：做 EEG/fMRI 表征学习的研究者、需要跨设备对齐数据的实验室、想快速搭脑信号 baseline 的 ML 工程师。**不适合谁**：想直接做商用 BCI 产品的团队（权重许可不允许），以及期待"开箱即用读心"的人（教程级别离产品还差很远）。

仓库地址：<https://github.com/facebookresearch/universal-brain>，演示与论文入口在 <https://aidemos.atmeta.com/universal-brain/>。引用格式：

```bibtex
@misc{banville2026universal,
  title  = {{Universal Brain Model}: A unified architecture to scale with human brain activity},
  author = {Banville, Hubert and d'Ascoli, St{\'e}phane and others},
  year   = {2026},
  url    = {https://aidemos.atmeta.com/universal-brain/}
}
```
