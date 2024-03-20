SDXL 模型经过训练可以创建具有更好图像质量的更大图像。它们还可以拍摄 512x512 分辨率的优质图像，因此就图像质量而言，它们通常是 SD 1 或 2 型号的良好替代品。

但是，它们确实会消耗更多 GPU 和系统 RAM，因此请在使用 SDXL 型号时尝试图像大小和 VRAM 使用级别设置（在“设置”选项卡中）。

![图像](https://github.com/easydiffusion/easydiffusion/assets/844287/e736bd91-f3ab-4eb9-98e5-5e5d60d227c1)

### 如何使用 SDXL：

1. 下载您想要的 SDXL 型号：

- 基础模型（适用于文本到图像、图像到图像和修复）：[基础模型下载链接](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/sd_xl_base_1.0_0.9vae.safetensors)
- Refiner 模型（仅限图像到图像）：[Refiner 模型下载链接](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/resolve/main/sd_xl_refiner_1.0.safetensors)

1. 将模型保存到`models/stable-diffusion`文件夹中。

最后，在 Easy Diffusion UI 中，单击“模型”下拉列表旁边的“刷新”图标，然后选择下载的模型并生成图像。

![图像](https://github.com/easydiffusion/easydiffusion/assets/844287/7425c9e7-c35a-489e-bcf5-c80ca83dd175)

# 使用技巧：

1. 如果出现“内存不足”错误，请尝试在“设置”选项卡中将设置设置`VRAM Usage Level`为，然后按。`"low"``Save`
2. `Prompt Strength`使用“Refiner”模型时使用较小的值。例如0.2
3. “Refiner”模型支持文本提示和图像。您可以使用文本来描述应如何完善您的图像。