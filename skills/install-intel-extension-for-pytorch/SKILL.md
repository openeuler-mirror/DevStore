---
name: "install-intel-extension-for-pytorch"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Intel Extension for PyTorch (IPEX)（python-uv（PyPI ipex CPU wheel，需匹配 torch==2.8.0））。当用户要求安装/部署 Intel Extension for PyTorch (IPEX) 时使用。"
---

# 安装 Intel Extension for PyTorch (IPEX)

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（ipex 2.8.0+cpu + torch 2.8.0+cpu）
- 上游仓库：https://github.com/intel/intel-extension-for-pytorch（commit 6d3ba89cf9c4）

## 前置检查
```bash
python3 --version
uv --version
lscpu | grep -m1 'Model name'
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/ipex --python 3.11
uv pip install --python ~/.venvs/ipex/bin/python 'torch==2.8.0' --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/ipex/bin/python intel-extension-for-pytorch setuptools
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-intel-extension-for-pytorch-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" 'torch==2.8.0' --index-url https://download.pytorch.org/whl/cpu
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" intel-extension-for-pytorch
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" setuptools
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'setuptools'（ipex.xpu.cpp_extension）` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" setuptools` | uv venv 默认不预装 setuptools，而 ipex.xpu.cpp_extension 在 import 阶段依赖它 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torch, intel_extension_for_pytorch as ipex; print('ipex', ipex.__version__, 'torch', torch.__version__)"
```

## 卸载方式
```bash
rm -rf ~/.venvs/ipex   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall intel-extension-for-pytorch torch
```

## 来源
- 仓库：https://github.com/intel/intel-extension-for-pytorch（commit 6d3ba89cf9c4）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
