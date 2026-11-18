---
name: "install-rllm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 rLLM（源码安装（git clone + uv pip install .，setuptools/pyproject））。当用户要求安装/部署 rLLM 时使用。"
---

# 安装 rLLM

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；rllm 0.3.0rc0；torch 2.15.0+cpu
- 上游仓库：https://github.com/rllm-org/rllm（commit 4e828c8）

## 前置检查
```bash
python3 --version && uv --version && git --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/rllm-org/rllm && cd rllm
python3 -m venv .venv && . .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install .
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> git clone --depth 1 https://github.com/rllm-org/rllm "$CLONE"
uv venv "$COMPAT_STAGE/venv" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.15.0+cpu"
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install --no-cache "$CLONE"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `error: Failed to install: python_multipart-0.0.34-py3-none-any.whl ... No space left on device (os error 28)` | `uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.15.0+cpu"` | rllm 依赖 tinker/tinker-cookbook 触发 torch 解析，默认源拉到 CUDA 版 torch（>3GB）+ 全套 nvidia-* 依赖，直接撑爆磁盘；先装 CPU wheel 占位，依赖解析即复用该版本 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import rllm, torch; import importlib.metadata as m; print('OK rllm', m.version('rllm'), 'torch', torch.__version__)"
"$COMPAT_STAGE/venv/bin/rllm" --help | head -5
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE" "$CLONE"
# 生产环境卸载：pip uninstall -y rllm
```

## 来源
- 仓库：https://github.com/rllm-org/rllm（commit 4e828c8）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
