# Open Vision Banana Research

This repository is an unofficial research and comparison project focused on `Vision Banana` and related generative vision systems. It collects public references, task examples, and side-by-side qualitative results on several low-level and structured vision tasks.

## Disclaimer

- This project is unofficial and is not affiliated with `Vision Banana`, `Nano Banana Pro`, `Veo`, or any related official team or organization.
- The repository is intended for research, learning, comparison, and documentation only.
- If any content in this repository infringes rights or should be removed, please contact the author.
- If you cite this repository, include a clear attribution and a link to the project.

## Scope

Current models compared in this repository:

- `Vision Banana`
- `ChatGPT`
- `Doubao`
- `Alibaba image generation`

Current task categories:

- `Metric Depth`
- `Referring Segmentation`
- `Surface Normal`

## Quick Comparison

| Task | Prompt | Input | Vision Banana | ChatGPT | Doubao | Alibaba |
| --- | --- | --- | --- | --- | --- | --- |
| `Metric Depth` | `Predict the metric depth of this scene as an image. Visualized in the rainbow (black-red-yellow-green-cyan-blue-violet-white) color palette.` | <img src="images/depth_in.jpg" width="180"> | <img src="images/vision_banana_depth.png" width="180"> | <img src="images/chatgpt_depth.png" width="180"> | <img src="images/doubao_depth.png" width="180"> | <img src="images/ali_pro_depth.png" width="180"> |
| `Referring Segmentation` | `A segmentation map image. The area that corresponds to the man in pink t shirt is rendered solid white; the other man is rendered in green.` | <img src="images/refseg1.jpeg" width="180"> | <img src="images/vision_banana_seg.png" width="180"> | <img src="images/chatgpt_seg.png" width="180"> | <img src="images/doubao_seg.png" width="180"> | <img src="images/ali_pro_seg.png" width="180"> |
| `Surface Normal` | `Generate a surface normal map of the input image` | <img src="images/sn_1_in.jpg" width="180"> | <img src="images/vision_banana_norm.jpg" width="180"> | <img src="images/chatgpt_norm.png" width="180"> | <img src="images/doubao_norm.png" width="180"> | <img src="images/ali_pro_norm.png" width="180"> |

## Repository Contents

- [Chinese README](README_zh.md)
- [Vision Banana / Nano Banana Pro / Veo 3 comparison notes](docs/vision-banana-comparison.md)
- [Image Generators are Generalist Vision Learners](docs/Image%20Generators%20are%20Generalist%20Vision%20Learners.html)
- [Is Nano Banana Pro a Low-Level Vision All-Rounder?](docs/Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)
- [Video models are zero-shot learners and reasoners](docs/Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)

## Notes

- The comparisons shown here are qualitative examples, not a controlled benchmark.
- Prompts, source images, and outputs are kept visible so that readers can inspect behavior directly.
- Conclusions in this repository should be interpreted as research notes based on public materials and observed outputs.

## References

Internal repository references:

- [Vision Banana / Nano Banana Pro / Veo 3 comparison notes](docs/vision-banana-comparison.md)
- [Image Generators are Generalist Vision Learners](docs/Image%20Generators%20are%20Generalist%20Vision%20Learners.html)
- [Is Nano Banana Pro a Low-Level Vision All-Rounder?](docs/Is%20Nano%20Banana%20Pro%20a%20Low-Level%20Vision%20All-Rounder.html)
- [Video models are zero-shot learners and reasoners](docs/Video%20models%20are%20zero-shot%20learners%20and%20reasoners.html)

Public sources:

- Vision Banana project page: <https://vision-banana.github.io/>
- DeepMind publication entry for Vision Banana: <https://deepmind.google/research/publications/240658/>
- Google blog post for Nano Banana Pro: <https://blog.google/innovation-and-ai/products/nano-banana-pro/>
- DeepMind Veo model page: <https://deepmind.google/models/veo/>
- Video zero-shot project page: <https://video-zero-shot.github.io/>

## License

This repository follows the terms in [LICENSE](LICENSE). By default, redistribution, republication, sublicensing, or commercial use of repository content is not permitted without prior permission from the author.
