---
name: "install-timm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 timm（PyTorch Image Models）（uv/pip（PyPI timm 1.0.24 + 固定 torch/torchvision CPU wheel））。当用户要求安装/部署 timm（PyTorch Image Models） 时使用。"
---

# 安装 timm（PyTorch Image Models）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；torch 2.9.1+cpu；torchvision 0.24.1+cpu；timm 1.0.24
- 上游仓库：https://github.com/huggingface/pytorch-image-models（commit d90ea08）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --index-url https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu" "torchvision==0.24.1+cpu"
pip install timm==1.0.24 pyyaml huggingface_hub safetensors
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu" "torchvision==0.24.1+cpu"
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache "timm==1.0.24" pyyaml huggingface_hub safetensors
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `默认 PyPI 解析出 CUDA 版 torch（安装体积 >5GB，磁盘打满）` | `uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu" "torchvision==0.24.1+cpu"` | 改用 CPU 轮子（阿里云 pytorch-wheels 镜像，torch 2.9.1+cpu），避免拉入全套 nvidia-* CUDA 依赖 |
| `RuntimeError: operator torchvision::nms does not exist` | `uv pip install --no-cache "timm==1.0.24" pyyaml huggingface_hub safetensors` | timm 依赖解析会把 torchvision 升到与 torch 不匹配的版本；改为先固定 torch/torchvision 的 CPU 版本，再显式安装 timm 及其运行依赖，交由 uv 保持二者一致 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import torch, torchvision, timm; print('ver', torch.__version__, torchvision.__version__, timm.__version__); m = timm.create_model('resnet18', pretrained=False); print('OK params', sum(p.numel() for p in m.parameters()))"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y timm torch torchvision
```

## 来源
- 仓库：https://github.com/huggingface/pytorch-image-models（commit d90ea08）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
