---
name: "install-torchft"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 TorchFT（python-uv（先装 CPU torch，再装 PyPI torchft））。当用户要求安装/部署 TorchFT 时使用。"
---

# 安装 TorchFT

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（torchft 0.3.1 + torch 2.15.0+cpu）
- 上游仓库：https://github.com/meta-pytorch/torchft（commit 3a55d0241c38）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/torchft --python 3.11
uv pip install --python ~/.venvs/torchft/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/torchft/bin/python torchft
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-torchft-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" torchft
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import importlib.metadata as m, torchft; print('torchft', m.version('torchft')); print([n for n in dir(torchft) if not n.startswith('_')][:10])"
```

## 卸载方式
```bash
rm -rf ~/.venvs/torchft   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall torchft torch
```

## 来源
- 仓库：https://github.com/meta-pytorch/torchft（commit 3a55d0241c38）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
