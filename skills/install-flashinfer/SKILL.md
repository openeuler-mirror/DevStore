---
name: "install-flashinfer"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 FlashInfer（pip/uv-registry（flashinfer-python 0.7.4 py3-none wheel，torch 走 CPU wheel 源））。当用户要求安装/部署 FlashInfer 时使用。"
---

# 安装 FlashInfer

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6, torch 2.15.0+cpu
- 上游仓库：https://github.com/flashinfer-ai/flashinfer（commit 2666509）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install flashinfer-python==0.7.4
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-flashinfer-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" \
  --index-url https://download.pytorch.org/whl/cpu \
  --extra-index-url https://mirrors.aliyun.com/pypi/simple/ \
  --index-strategy unsafe-best-match torch
uv pip install --python "$COMPAT_STAGE/venv/bin/python" flashinfer-python==0.7.4
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import flashinfer; print('flashinfer', flashinfer.__version__)"
# 输出：flashinfer 0.7.4（CPU 机器可安装/导入；实际 kernel 需 NVIDIA GPU 与 CUDA 编译环境）
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y flashinfer-python flashinfer-cubin
```

## 来源
- 仓库：https://github.com/flashinfer-ai/flashinfer（commit 2666509）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
