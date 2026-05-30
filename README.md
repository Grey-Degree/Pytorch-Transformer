# PyTorch Transformer Deep Dive

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Exploring the internals of `nn.Transformer` layer by layer — from API calls to theory.

[中文版 README](README_CN.md)

## Overview

This project dissects PyTorch's `nn.Transformer` implementation through interactive notebooks. Each notebook focuses on one aspect of the Transformer architecture, combining runnable code with theoretical explanations.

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

## Notebooks

| # | Topic | Colab |
|---|-------|-------|
| 01 | [Transformer Structure Exploration](notebooks/01_transformer_structure.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Grey-Degree/Pytorch-Transformer/blob/main/notebooks/01_transformer_structure.ipynb) |

> More notebooks coming soon: Attention Visualization, Positional Encoding, Training from Scratch...

## Quick Start

**Option 1: Google Colab (No setup needed)**

Click the "Open in Colab" badge above — PyTorch is pre-installed.

**Option 2: Local**

```bash
git clone https://github.com/Grey-Degree/Pytorch-Transformer.git
cd Pytorch-Transformer
pip install -r requirements.txt
jupyter notebook
```

## Project Structure

```
├── README.md
├── README_CN.md
├── requirements.txt
├── LICENSE
├── notebooks/
│   └── 01_transformer_structure.ipynb
└── assets/
```

## Requirements

- Python >= 3.8
- PyTorch >= 2.0

## License

[MIT](LICENSE)
