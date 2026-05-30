# PyTorch Transformer 深度探究

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 逐层拆解 `nn.Transformer`，从 API 调用到理论原理。

[English README](README.md)

## 项目简介

本项目通过交互式 Notebook 逐层解剖 PyTorch 的 `nn.Transformer` 实现。每个 Notebook 聚焦 Transformer 架构的一个方面，将可运行代码与理论讲解结合。

```
nn.Transformer
├── TransformerEncoder
│     └── TransformerEncoderLayer
│           ├── MultiheadAttention
│           └── FeedForward (Linear → ReLU → Linear)
└── TransformerDecoder
      └── TransformerDecoderLayer
            ├── Masked MultiheadAttention (self-attn)
            ├── MultiheadAttention (cross-attn)
            └── FeedForward
```

## Notebook 列表

| # | 主题 | Colab |
|---|------|-------|
| 01 | [Transformer 结构探究](notebooks/01_transformer_structure.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Grey-Degree/Pytorch-Transformer/blob/main/notebooks/01_transformer_structure.ipynb) |

> 后续计划：Attention 可视化、Positional Encoding 详解、从零训练 Transformer...

## 快速开始

**方式一：Google Colab（无需配置环境）**

点击上方 "Open in Colab" 徽章，Colab 已预装 PyTorch，直接运行。

**方式二：本地运行**

```bash
git clone https://github.com/Grey-Degree/Pytorch-Transformer.git
cd Pytorch-Transformer
pip install -r requirements.txt
jupyter notebook
```

## 项目结构

```
├── README.md            # 英文 README
├── README_CN.md         # 中文 README
├── requirements.txt     # 依赖
├── LICENSE
├── notebooks/           # 所有 Notebook
│   └── 01_transformer_structure.ipynb
└── assets/              # 图片资源
```

## 环境要求

- Python >= 3.8
- PyTorch >= 2.0

## 每个 Notebook 涵盖内容

### 01 - Transformer 结构探究

- 打印完整模型结构
- 统计参数量（总量 + 按模块）
- 输入输出维度验证
- 逐层拆解 Encoder / Decoder
- MultiheadAttention 内部参数解析
- FeedForward 网络结构
- 论文概念 ↔ PyTorch API 对应关系

## License

[MIT](LICENSE)
