# Open Vision Banana Research

这是一个围绕 `Vision Banana` 及相关生成式视觉系统的非官方研究与对比仓库，主要整理公开资料，并记录若干低层视觉/结构化视觉任务上的横向对比结果。

## 声明

- 本项目为非官方研究整理与实验记录，与 `Vision Banana`、`Nano Banana Pro`、`Veo` 及其相关官方团队或机构无关。
- 本仓库仅用于研究、学习、结果整理与讨论，不代表任何官方立场。
- 若仓库中的文字、图片或其他材料涉及侵权或需要删除，请联系作者处理。
- 如需引用本项目，请注明仓库链接与出处。

## 项目范围

当前对比的模型：

- `Vision Banana`
- `ChatGPT`
- `豆包`
- `阿里图片生成`

当前对比的任务：

- `Metric Depth`
- `Referring Segmentation`
- `Surface Normal`

## 快速对比

| 任务 | 提示词 | 输入 | Vision Banana | ChatGPT | 豆包 | 阿里 |
| --- | --- | --- | --- | --- | --- | --- |
| `Metric Depth` | `Predict the metric depth of this scene as an image. Visualized in the rainbow (black-red-yellow-green-cyan-blue-violet-white) color palette.` | <img src="images/depth_in.jpg" width="180"> | <img src="images/vision_banana_depth.png" width="180"> | <img src="images/chatgpt_depth.png" width="180"> | <img src="images/doubao_depth.png" width="180"> | <img src="images/ali_pro_depth.png" width="180"> |
| `Referring Segmentation` | `A segmentation map image. The area that corresponds to the man in pink t shirt is rendered solid white; the other man is rendered in green.` | <img src="images/refseg1.jpeg" width="180"> | <img src="images/vision_banana_seg.png" width="180"> | <img src="images/chatgpt_seg.png" width="180"> | <img src="images/doubao_seg.png" width="180"> | <img src="images/ali_pro_seg.png" width="180"> |
| `Surface Normal` | `Generate a surface normal map of the input image` | <img src="images/sn_1_in.jpg" width="180"> | <img src="images/vision_banana_norm.jpg" width="180"> | <img src="images/chatgpt_norm.png" width="180"> | <img src="images/doubao_norm.png" width="180"> | <img src="images/ali_pro_norm.png" width="180"> |

## 仓库内容

- [英文版 README](README.md)
- [Vision Banana / Nano Banana Pro / Veo 3 对照表](docs/vision-banana-comparison.md)
- [Image Generators are Generalist Vision Learners](docs/Image%20Generators%20are%20Generalist%20Vision%20Learners.html)
- [Is Nano Banana Pro a Low-Level Vision All-Rounder?](docs/Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)
- [Video models are zero-shot learners and reasoners](docs/Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)

## 说明

- 这里展示的是定性样例对比，不是严格受控的 benchmark。
- 仓库尽量保留提示词、输入图和输出图，方便读者直接检查模型行为。
- 文中的判断以公开资料和观察结果为基础，更适合作为研究笔记，而不是最终定论。

## 参考资料

仓库内资料：

- [Vision Banana / Nano Banana Pro / Veo 3 对照表](docs/vision-banana-comparison.md)
- [Image Generators are Generalist Vision Learners](docs/Image%20Generators%20are%20Generalist%20Vision%20Learners.html)
- [Is Nano Banana Pro a Low-Level Vision All-Rounder?](docs/Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)
- [Video models are zero-shot learners and reasoners](docs/Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)

公开来源：

- Vision Banana 项目页：<https://vision-banana.github.io/>
- DeepMind 上的 Vision Banana 论文条目：<https://deepmind.google/research/publications/240658/>
- Google 官方对 Nano Banana Pro 的介绍：<https://blog.google/innovation-and-ai/products/nano-banana-pro/>
- DeepMind Veo 模型页：<https://deepmind.google/models/veo/>
- Video zero-shot 项目页：<https://video-zero-shot.github.io/>

## License

本项目采用仓库内的 [LICENSE](LICENSE) 说明。默认不授予对仓库内容的再分发、再发布、再许可或商业使用权限；如需使用，请先联系作者。
