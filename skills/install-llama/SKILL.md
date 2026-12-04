---
name: "install-llama"
description: "在 openEuler 24.03 上安装 llama-models（Meta Llama 模型定义/工具库，pip 注册表安装）。当用户要求安装/使用 Llama 模型代码库时使用。"
---

# 安装 llama-models（Llama）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/meta-llama/llama-models（commit 0e0b8c5）
- 说明：该包只含模型定义、tokenizer 与推理/微调脚本，不含模型权重；权重需从 HuggingFace/ModelScope 另行下载（需 GPU）。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system llama-models
# 需要 PyTorch 推理时追加：uv pip install --system torch
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install llama_models
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import llama_models; print('ok')"
# 输出：ok（llama-models 0.3.0）
```

## 卸载方式
```bash
uv pip uninstall --system llama-models
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/meta-llama/llama-models（commit 0e0b8c5）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
