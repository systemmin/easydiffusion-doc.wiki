`ControlNets` 允许您选择图像来引导 AI，使其更紧密地跟随您的控制图像。您可以选择一个过滤器来预处理图像，以及已知（或自定义）控制网络模型之一。

虽然这听起来与图像到图像相似，但 ControlNet 允许人工智能从图像中提取有意义的信息，并以相同的风格制作完全不同的图像。例如，遵循与初始图像相同的身体姿势，或者相同的颜色风格或图像构图。

| 原始图像                                                     | 生成图像                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![图像](https://github.com/easydiffusion/easydiffusion/assets/844287/517c43a6-2253-4f92-a75b-b7f18a1e8581) | ![图像](https://github.com/easydiffusion/easydiffusion/assets/844287/d871616f-a3fc-470e-84b6-219443494db2) |

# 在 Easy Diffusion 中使用 ControlNet 的快速指南

1. 在`Image Settings`面板中，设置一个`Control Image`. 这可以是您希望 AI 遵循的任何图像。例如，下载[这幅画](https://user-images.githubusercontent.com/844287/257520525-517c43a6-2253-4f92-a75b-b7f18a1e8581.png)并将其设置为控制图像。
2. 然后设置`Filter to apply`为`Canny`. 这也将自动选择`Canny`作为 controlnet 模型。
3. `Emma Watson`在提示框（顶部）中键入内容，并用作`1808629740`种子，并`euler_a`使用 25 个步骤和`SD 1.4`模型（或任何其他稳定扩散模型）。
4. 制作图像。

第一个图像需要一段时间，因为它将为 canny controlnet 下载大约 1.3 GB 的模型。

## 图像中的姿势：

您还可以设置一个人处于特定姿势的照片，并让人工智能跟随该姿势。例如

1. 下载[这张男人的照片](https://user-images.githubusercontent.com/844287/257520603-46783770-a596-4708-9821-1152c0c3c63a.png)，并将其设置为控制图像
2. 设置`Filter to apply`为`Open Pose`（第一个）。这将自动选择`OpenPose`作为 controlnet 模型。
3. `Knight in black armor`在提示框（顶部）中键入内容，并用作`1873330527`种子、`euler_a`25 个步骤和`SD 1.4`模型（或任何其他 SD 模型）。
4. 制作图像。

## 自定义姿势图像：

您还可以使用以 OpenPose 格式生成的图像，例如来自 civita 姿势类别的图像。例如

1. 下载[这张 openpose 照片](https://user-images.githubusercontent.com/844287/257520652-08d1c52c-7455-49fc-9651-352d062de7b9.png)（简笔画），并将其设置为控制图像。
2. 设置。`Filter to apply``None`
3. 设置`Model``Open Pose`
4. `Knight in black armor`在提示框（顶部）中键入内容，并用作`1873330527`种子、`euler_a`25 个步骤和`SD 1.4`模型（或任何其他 SD 模型）。
5. 制作图像。

# 资源：

- **姿势图像集合**： https: [//openposes.com/](https://openposes.com/)
- **制作您的自定义姿势图像**：https://app.posemy.art/或https://openposeai.com/