---
name: "install-bitsandbytes"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 bitsandbytes（uv/pip（PyPI bitsandbytes 0.50.2 + PyTorch CPU wheel））。当用户要求安装/部署 bitsandbytes 时使用。"
---

# 安装 bitsandbytes

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；bitsandbytes 0.50.2；torch 2.9.1+cpu
- 上游仓库：https://github.com/bitsandbytes-foundation/bitsandbytes（commit a616886）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --index-url https://download.pytorch.org/whl/cpu torch
pip install bitsandbytes
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu"
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache bitsandbytes
> ```

## 兼容性修复记录
无（首次安装即成功）

> 运行限制：本机为纯 CPU，验证覆盖安装与 `import bitsandbytes`；8-bit/4-bit 量化 kernel（LLM.int8、
> NF4）在运行期需要 NVIDIA GPU 与 CUDA 驱动。

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import bitsandbytes as bnb; print('OK bnb', bnb.__version__)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y bitsandbytes
```

## 来源
- 仓库：https://github.com/bitsandbytes-foundation/bitsandbytes（commit a616886）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
