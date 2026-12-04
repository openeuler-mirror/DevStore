---
name: "install-resnet50"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ResNet50（代表实现：torchvision.models.resnet50）（python-uv（torchvision CPU wheel；ResNet50 为网络结构类条目，落到 PyTorch 官方实现））。当用户要求安装/部署 ResNet50（代表实现：torchvision.models.resnet50） 时使用。"
---

# 安装 ResNet50（代表实现：torchvision.models.resnet50）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（torch 2.15.0+cpu, torchvision 0.29.2+cpu）
- 上游仓库：https://github.com/pytorch/vision（commit 4260301135e3）

## 前置检查
```bash
python3 --version
uv --version
dnf info libgomp | head -3
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/resnet50 --python 3.11
uv pip install --python ~/.venvs/resnet50/bin/python torch torchvision --index-url https://download.pytorch.org/whl/cpu
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-resnet50-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-index --find-links "$WORK/b4-wheels" -q -p "$COMPAT_STAGE/venv/bin/python" torch torchvision
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `No space left on device / 直接 pip 解析 CUDA torch 体积过大` | `python3 -m pip download torch torchvision --index-url https://download.pytorch.org/whl/cpu --extra-index-url https://mirrors.aliyun.com/pypi/simple/ -d "$WORK/b4-wheels" --no-cache-dir` | 预先落地 CPU wheel 后用 --no-index --find-links 离线安装，避免重复下载与 CUDA 依赖占满磁盘 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torch, torchvision; from torchvision.models import resnet50; m=resnet50(weights=None); m.eval(); y=m(torch.randn(2,3,224,224)); print('torchvision', torchvision.__version__, 'resnet50 out', tuple(y.shape))"
```

## 卸载方式
```bash
rm -rf ~/.venvs/resnet50   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall torchvision torch
```

## 来源
- 仓库：https://github.com/pytorch/vision（commit 4260301135e3）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
