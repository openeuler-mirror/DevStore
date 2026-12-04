---
name: "install-flag-gems"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 FlagGems（uv/pip（PyPI flag-gems 5.0.2 + triton 3.9.0））。当用户要求安装/部署 FlagGems 时使用。"
---

# 安装 FlagGems

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；flag-gems 5.0.2；triton 3.9.0；torch 2.15.0+cpu
- 上游仓库：https://github.com/flagos-ai/FlagGems（commit 5f6202e）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install flag-gems triton
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-flaggems-XXXX") && uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ torch
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache flag-gems
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache triton
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'triton'` | `uv pip install triton` | flag-gems 5.0.2 未把 triton 声明为必需依赖，导入 flag_gems 时需要显式补装（CPU 主机同样能装上 triton 的 linux wheel） |

> 运行限制：纯 CPU 主机可完成安装与 import 验证；执行 `flag_gems.enable()` 时会报
> `RuntimeError: No device were detected on your machine !`（Triton 算子需 NVIDIA/其他加速卡）。
> 实际算子加速需在 GPU/NPU 环境使用。

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import torch, triton, flag_gems; print('OK', flag_gems.__version__, triton.__version__, torch.__version__)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y flag-gems triton
```

## 来源
- 仓库：https://github.com/flagos-ai/FlagGems（commit 5f6202e）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
