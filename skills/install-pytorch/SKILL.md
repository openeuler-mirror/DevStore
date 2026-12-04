---
name: "install-pytorch"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 PyTorch（python-uv（PyTorch 官方 CPU wheel 源））。当用户要求安装/部署 PyTorch 时使用。"
---

# 安装 PyTorch

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（CPU wheel）
- 上游仓库：https://github.com/pytorch/pytorch（commit 72bb37b076a8）

## 前置检查
```bash
python3 --version
uv --version
dnf info glibc | head -3
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/torch --python 3.11
uv pip install --python ~/.venvs/torch/bin/python torch --index-url https://download.pytorch.org/whl/cpu
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-pytorch-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-cache -p "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torch; print('torch', torch.__version__); a=torch.randn(64,64); print(bool(torch.equal(a@a.T, (a@a.T).clone())), torch.get_num_threads())"
```

## 卸载方式
```bash
rm -rf ~/.venvs/torch   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall torch
```

## 来源
- 仓库：https://github.com/pytorch/pytorch（commit 72bb37b076a8）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
