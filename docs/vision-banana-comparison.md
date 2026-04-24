# Vision Banana / Nano Banana Pro / Veo 3 对照表

本文整理截至 `2026-04-24` 当前可公开确认的信息，区分三类来源：

- 论文或项目页明确写明的信息
- 官方产品页公开披露的信息
- 基于公开材料的审慎推断

结论先行：

- `Vision Banana` 的方法论公开最完整
- `Veo 3` 的能力叙事和实验现象公开较多，但底层实现仍不透明
- `Nano Banana Pro` 的公开信息主要停留在产品能力层，核心技术细节最少

## 总览对照

| 对象 | 定位 | 当前最可靠的公开信息 | 方法公开程度 | 目前不能确认的部分 |
| --- | --- | --- | --- | --- |
| `Vision Banana` | 基于图像生成底座改造出的通用视觉模型 | 在 `Nano Banana Pro` 上做轻量 instruction-tuning，将视觉任务统一改写为图像生成 | 高 | 具体训练配比、完整数据规模、底座内部细节 |
| `Nano Banana Pro` | 闭源图像生成/编辑底座 | 官方确认其为 `Gemini 3 Pro Image`，强调 reasoning、编辑、多图一致性、文本渲染等能力 | 低 | 架构、训练数据、loss、采样、后训练 recipe |
| `Veo 3` | 闭源视频生成底座 | 公开材料支持其展现零样本感知、建模、编辑和初步视觉推理能力 | 中低 | 网络结构、训练数据构成、训练流程、推理机制 |

## 方法与能力对照

| 维度 | Vision Banana | Nano Banana Pro | Veo 3 |
| --- | --- | --- | --- |
| 核心问题 | 图像生成器能否变成通用视觉模型 | 图像生成器/编辑器能做到多强 | 视频生成器是否会涌现通用视觉理解与推理 |
| 底座类型 | 图像生成模型的后训练版本 | 图像生成与编辑模型 | 视频生成模型 |
| 核心方法 | 在 NBP 上做轻量 instruction-tuning | 官方未公开 | 公开论文主要是能力评估，不是完整方法披露 |
| 统一接口 | 将分割、深度、法线等输出编码为 `RGB image` | 主要仍表现为图像生成、编辑、控制接口 | 通过生成视频完成感知、建模、操作、推理类任务 |
| 训练范式 | `generative pretraining -> instruction tuning` | 可合理推测也是大型生成式预训练加后训练，但官方未细讲 | 论文叙事强调 `web-scale generative training` 与 `text/video continuation` |
| 代表能力 | 语义分割、实例分割、指代分割、深度、法线、图像生成与编辑兼容 | 多图融合、一致性控制、文本渲染、多语言、局部编辑、高分辨率生成 | 边缘检测、分割、编辑、对象抽取、迷宫、对称、视觉类比 |
| 论文核心主张 | `image generators are generalist vision learners` | 没有同级别官方技术论文系统公开其实现 | `video models are zero-shot learners and reasoners` |

## Vision Banana：目前公开最清楚的部分

### 已知

根据 [Image Generators are Generalist Vision Learners](./Image%20Generators%20are%20Generalist%20Vision%20Learners.html)：

- `Vision Banana` 基于 `Nano Banana Pro`
- 通过轻量 `instruction-tuning` 得到
- 训练数据由两部分构成：
  - `Nano Banana Pro` 原始训练分布
  - 少量视觉任务数据
- 视觉任务统一改写为输出 `RGB 图像`
- 生成结果可再反解码为：
  - semantic segmentation
  - instance segmentation
  - referring segmentation
  - metric depth
  - surface normals
- 论文强调低比例混入视觉数据，目标是尽量不损伤底座原有生成能力
- 论文报告其在多个 2D/3D benchmark 上可匹配或超过专用模型，同时保留生成和编辑能力

### 关键方法论

这篇论文最重要的不是某个网络结构创新，而是三点：

1. 把图像生成底座视为视觉领域里的 `base model`
2. 用 `instruction-tuning` 对齐输出格式，而不是给每个任务单独加 head
3. 用 `RGB image` 作为统一视觉任务接口

### 研究意义

它对应一个非常强的研究命题：

- 生成式预训练本身已经学到了通用视觉表征
- 视觉任务可以像语言任务那样，通过统一生成接口来调度

### 未知

即便 Vision Banana 论文本身讲得较清楚，以下内容仍未公开完整细节：

- `Nano Banana Pro` 底座的内部结构
- 具体训练数据规模与配比
- 完整训练超参数
- 全量后训练流程

## Nano Banana Pro：公开能力多，公开方法少

### 已知

基于官方公开介绍和外部评测材料 [Is Nano Banana Pro a Low-Level Vision All-Rounder.html](./Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)：

- 官方将其定位为 `Gemini 3 Pro Image`
- 官方强调的公开能力包括：
  - 更强 reasoning
  - 更强 world knowledge
  - 搜索 grounding
  - 更好的文本渲染和多语言
  - 多图输入与融合
  - 人物或对象一致性控制
  - 局部编辑与更强的可控性
  - 高分辨率输出
- 外部评测表明它在 low-level vision 任务上具备强零样本迁移潜力
- 其优势主要体现为主观质量和语义细节补全
- 其弱点主要体现为像素级 fidelity 不稳定，且可能出现 hallucination

### 审慎推断

从公开现象看，可以合理推断：

- 它不是传统 restoration 模型，而是强生成先验驱动的视觉合成系统
- 它具备较强的多模态理解与世界知识对齐
- Vision Banana 能在其上被少量视觉任务数据“解锁”，说明其底座内部大概率已经有较强视觉表示

这些都属于推断，不等于官方披露。

### 未知

目前没有公开、可核实的系统技术细节来回答以下问题：

- 它的 backbone 或整体架构是什么
- 是否是 diffusion / autoregressive / hybrid，或如何组合
- 训练数据如何构成
- 使用了哪些对齐、偏好优化或后训练方法
- 采样、解码和编辑控制的底层机制是什么

## Veo 3：能力现象公开较多，实现细节仍不透明

### 已知

根据 [Video models are zero-shot learners and reasoners.html](./Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)：

- 论文主张视频模型会像 LLM 一样，从大规模生成式训练中涌现通用视觉能力
- 作者将能力划分为四类：
  - `perceive`
  - `model`
  - `manipulate`
  - `reason`
- 论文展示 Veo 3 在零样本条件下可以完成多类任务：
  - edge detection
  - segmentation
  - object extraction
  - image editing
  - maze solving
  - symmetry solving
  - visual analogy
- 论文用 `chain-of-frames (CoF)` 描述其初步视觉推理现象
- 研究主张的核心是：
  - 视频生成不只是内容合成
  - 视频生成模型可能正在成为统一视觉 foundation model

### 这篇论文真正提供了什么

它提供的是：

- 能力证据
- 任务组织方式
- 零样本实验叙事
- “视频模型可通向通用视觉智能”的研究立场

它没有提供完整的 Veo 3 实现说明。

### 未知

公开材料目前仍不足以确认：

- Veo 3 的网络结构
- 数据来源和训练规模
- 是否使用特殊的推理时控制机制
- 视觉推理能力到底来自预训练、后训练，还是 prompt 设计与采样策略的共同作用

## 三者关系

当前最合理的关系图可以概括为：

- `Nano Banana Pro`：图像生成底座
- `Vision Banana`：在 NBP 之上做轻量视觉任务指令微调后的通用视觉模型
- `Veo 3`：视频域里的对应现象，即生成式视频模型本身开始表现出通用视觉能力

换句话说：

- `Vision Banana` 是一个显式“改造结果”
- `Nano Banana Pro` 是这个改造所依赖的闭源底座
- `Veo 3` 则是视频侧对“生成模型即视觉学习器”这一路线的并行证据

## 研究上最稳妥的表述

如果后续你要写综述、笔记或报告，建议使用下面这种保守表述：

- `Vision Banana` 公开证明了：通过轻量 instruction-tuning 和统一 RGB 输出接口，可以把强图像生成底座转成高性能通用视觉模型。
- `Nano Banana Pro` 公开展示了很强的图像生成、编辑和跨任务迁移能力，但核心实现仍是闭源黑盒。
- `Veo 3` 的公开论文展示了视频生成模型的零样本视觉理解与推理迹象，但这些结果更多说明“能力现象”，而不是完整披露“底层做法”。

## 参考来源

- Vision Banana 项目页: <https://vision-banana.github.io/>
- DeepMind Vision Banana 论文介绍: <https://deepmind.google/research/publications/240658/>
- Nano Banana Pro 官方介绍: <https://blog.google/innovation-and-ai/products/nano-banana-pro/>
- Veo 官方模型页: <https://deepmind.google/models/veo/>
- Veo 零样本研究项目页: <https://video-zero-shot.github.io/>

