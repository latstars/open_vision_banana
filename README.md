# Open Vision Banana Research

这个仓库用于整理 `Vision Banana` 相关研究材料，并记录对主流图片生成模型在几个视觉任务上的直接对比结果。

## 声明

- 本项目为非官方研究整理与实验记录项目，与 `Vision Banana`、`Nano Banana Pro`、`Veo` 及其相关官方团队或机构无关。
- 本项目仅用于研究、学习、结果整理与讨论，不代表任何官方立场。
- 若本项目中的文字、图片或其他内容涉及侵权，请联系作者删除。
- 如需引用本项目内容，请注明项目仓库链接。

当前对比的模型：

- `Vision Banana`
- `ChatGPT`
- `豆包`
- `阿里图片生成`

当前对比的任务：

- `Metric Depth`
- `Referring Segmentation`
- `Surface Normal`

## 任务对比

| 任务 | 提示词 | 输入 | Vision Banana | ChatGPT | 豆包 | 阿里 |
| --- | --- | --- | --- | --- | --- | --- |
| `Metric Depth` | `Predict the metric depth of this scene as an image. Visualized in the rainbow (black-red-yellow-green-cyan-blue-violet-white) color palette.` | <img src="images/depth_in.jpg" width="180"> | <img src="images/vision_banana_depth.png" width="180"> | <img src="images/chatgpt_depth.png" width="180"> | <img src="images/doubao_depth.png" width="180"> | <img src="images/ali_pro_depth.png" width="180"> |
| `Referring Segmentation` | `A segmentation map image. The area that corresponds to the man in pink t shirt is rendered solid white; the other man is rendered in green.` | <img src="images/refseg1.jpeg" width="180"> | <img src="images/vision_banana_seg.png" width="180"> | <img src="images/chatgpt_seg.png" width="180"> | <img src="images/doubao_seg.png" width="180"> | <img src="images/ali_pro_seg.png" width="180"> |
| `Surface Normal` | `Generate a surface normal map of the input image` | <img src="images/sn_1_in.jpg" width="180"> | <img src="images/vision_banana_norm.jpg" width="180"> | <img src="images/chatgpt_norm.png" width="180"> | <img src="images/doubao_norm.png" width="180"> | <img src="images/ali_pro_norm.png" width="180"> |

## 相关文档

- [Vision Banana / Nano Banana Pro / Veo 3 对照表](docs/vision-banana-comparison.md)
- [Image Generators are Generalist Vision Learners](docs/Image%20Generators%20are%20Generalist%20Vision%20Learners.html)
- [Is Nano Banana Pro a Low-Level Vision All-Rounder?](docs/Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)
- [Video models are zero-shot learners and reasoners](docs/Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)

## License

本项目采用仓库内的 [LICENSE](LICENSE) 说明。默认不授予对仓库内容的再分发、再发布或商业使用许可；如需引用，请注明项目仓库链接。
