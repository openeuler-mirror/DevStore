---
name: "install-rnn"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 RNN（循环神经网络，PyTorch 代表性实现）（uv/pip（PyTorch CPU wheel））。当用户要求安装/部署 RNN（循环神经网络，PyTorch 代表性实现） 时使用。"
---

# 安装 RNN（循环神经网络，PyTorch 代表性实现）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；torch 2.9.1+cpu（CPU 后端，oneDNN/MKL）
- 上游仓库：https://github.com/pytorch/pytorch（commit 0a2c15a）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu"
> ```

## 兼容性修复记录
无（首次安装即成功）

> 说明：RNN/LSTM/GRU 是算法概念而非单一上游软件包，上游无同名独立仓库；此处以 PyTorch 官方实现
> （`torch.nn.RNN/LSTM/GRU`）作为代表性实现在 CPU 上验证。NVIDIA cuDNN 的融合 RNN kernel 属闭源
> 驱动组件，仅 NVIDIA GPU 可用；CPU 环境由 oneDNN/MKL 路径执行，本次验证即为该路径。

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import torch, torch.nn as nn; x = torch.randn(16, 10, 8); print('torch', torch.__version__); print('OK', nn.RNN(8, 16, batch_first=True)(x)[0].shape, nn.LSTM(8, 16, batch_first=True)(x)[0].shape, nn.GRU(8, 16, batch_first=True)(x)[0].shape)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y torch
```

## 来源
- 仓库：https://github.com/pytorch/pytorch（commit 0a2c15a）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
