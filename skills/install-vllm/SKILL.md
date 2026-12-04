---
name: "install-vllm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 vLLM（python-uv（PyPI wheel；先装匹配版本 CPU torch，避免拉取 CUDA torch））。当用户要求安装/部署 vLLM 时使用。"
---

# 安装 vLLM

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（vllm 0.33.0 + torch 2.14.0+cpu；无 GPU，仅安装/导入验证）
- 上游仓库：https://github.com/vllm-project/vllm（commit f3f0a014240e）

## 前置检查
```bash
python3 --version
uv --version
nvidia-smi >/dev/null 2>&1 && echo GPU || echo 'CPU-only: 仅安装与导入验证'
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/vllm --python 3.11
uv pip install --python ~/.venvs/vllm/bin/python 'torch==2.14.0' --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/vllm/bin/python vllm
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-vllm-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
cd /tmp && uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" 'torch==2.14.0' --index-url https://download.pytorch.org/whl/cpu
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" vllm
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import vllm; print('vllm', vllm.__version__)"
```

## 卸载方式
```bash
rm -rf ~/.venvs/vllm   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall vllm
```

## 来源
- 仓库：https://github.com/vllm-project/vllm（commit f3f0a014240e）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
