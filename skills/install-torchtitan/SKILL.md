---
name: "install-torchtitan"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 TorchTitan（源码（git clone + pip editable 安装，setuptools 构建；torch 用 CPU wheel））。当用户要求安装/部署 TorchTitan 时使用。"
---

# 安装 TorchTitan

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / torchtitan 0.2.2
- 上游仓库：https://github.com/pytorch/torchtitan（commit 4a7c17c9caec）

## 前置检查
```bash
python3 --version
uv --version
git --version
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone https://github.com/pytorch/torchtitan.git
cd torchtitan
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install --no-build-isolation -e .
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-torchtitan-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
git clone --depth 1 https://gh-proxy.com/https://github.com/pytorch/torchtitan.git "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-build-isolation -e "$COMPAT_STAGE/src"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torchtitan, torch; print(torchtitan.__version__, torch.__version__)"
```

## 卸载方式
```bash
pip uninstall -y torchtitan
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/pytorch/torchtitan（commit 4a7c17c9caec）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
