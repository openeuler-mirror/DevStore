---
name: "install-nemo"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 NVIDIA NeMo（nemo_toolkit 开发 SDK）（pip 注册表直装（CPU torch wheel + nemo_toolkit[core]））。当用户要求安装/部署 NVIDIA NeMo（nemo_toolkit 开发 SDK） 时使用。"
---

# 安装 NVIDIA NeMo（nemo_toolkit 开发 SDK）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / nemo_toolkit 3.0.0
- 上游仓库：https://github.com/NVIDIA/NeMo（commit 009a6147a113）

## 前置检查
```bash
python3 --version
uv --version
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install "nemo_toolkit[core]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-nemo-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python "$COMPAT_STAGE/venv/bin/python" "nemo_toolkit[core]"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'hydra'` | `uv pip install "nemo_toolkit[core]"` | nemo_toolkit 基础 wheel 只装 nemo 本体，hydra/lightning/transformers 等运行时依赖在 core extra 中 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import nemo; from nemo.core.classes import ModelPT; from nemo.utils import logging; print(nemo.__version__)"
```

## 卸载方式
```bash
pip uninstall -y nemo_toolkit torch
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/NVIDIA/NeMo（commit 009a6147a113）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
