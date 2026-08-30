# 本地模型显存指南

一个帮助你判断“大模型在自己的显卡或 Mac 上能不能运行”的静态网页工具。

在线访问：<https://krisjiang-matrix.github.io/model-device-match/>

## 项目功能

- 选择模型、量化精度和上下文长度。
- 估算本地推理时的实际 VRAM / 统一内存占用。
- 使用模型权重文件的实际大小，而不是只按参数量进行线性猜测。
- 按显存分组展示可运行的 NVIDIA 显卡和 Apple Mac 设备。
- 显示不同设备上的预估推理速度。
- 展示模型在推理、代码、长上下文、视觉和速度方面的能力评分。
- 支持桌面端和手机端浏览。

## 当前模型

目前收录 18 个模型，覆盖 Granite、Ornith、Qwen、Gemma、GPT-OSS、DeepSeek、GLM、MiniMax 和 Kimi 等系列。

其中部分模型的量化文件大小来自对应的 Hugging Face GGUF 仓库，Granite 4.2 的大小参考 Ollama tags 页面。模型列表和量化数据是项目内置的静态快照，不会在浏览器中实时抓取。

## 计算说明

预计总占用由以下部分组成：

```text
模型文件大小 + 上下文缓存估算 + 约 2 GB 运行余量
```

模型文件大小优先使用已核验的 GGUF 文件大小；如果没有找到公开的对应量化文件，页面会明确显示“参数换算估算”。实际使用量还会受到推理框架、批量大小、KV cache、视觉输入、CPU offload 和实现方式影响。

设备匹配会保留一部分可用内存，避免把标称显存或统一内存视为可以 100% 占满。页面中的 tokens/s 是方向性估算，用于比较设备，不代表固定 benchmark 结果。

## 本地运行

这是一个无需构建步骤的纯静态网站，直接打开 `index.html` 即可运行：

```text
index.html
app.js
apple.css
style.css
```

## GitHub Pages 部署

1. 将项目文件推送到 GitHub 仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 `main` 分支和 `/ (root)` 文件夹。
5. 保存后等待 GitHub 完成部署。

## 数据来源

- [Hugging Face](https://huggingface.co/models?sort=trending)
- [Ollama Granite 4.2 tags](https://ollama.com/library/granite4.2/tags)

项目中的模型能力评分、设备推理速度和上下文缓存均属于面向选型的估算数据，不应替代实际部署测试。
