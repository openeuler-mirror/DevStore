---
name: "install-executorch"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ExecuTorch（pip 注册表直装（executorch 官方 wheel + CPU torch wheel））。当用户要求安装/部署 ExecuTorch 时使用。"
---

# 安装 ExecuTorch

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu
- 上游仓库：https://github.com/pytorch/executorch（commit ef93dd827be7）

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
pip install executorch
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-executorch-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --index-url https://download.pytorch.org/whl/cpu torch
uv pip install --python "$COMPAT_STAGE/venv/bin/python" executorch
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torch, executorch; from executorch.exir import to_edge; print(torch.__version__)"
```

## 卸载方式
```bash
pip uninstall -y executorch torch
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/pytorch/executorch（commit ef93dd827be7）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
