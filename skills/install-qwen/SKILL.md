---
name: "install-qwen"
description: "在 openEuler 24.03 上安装 dashscope（通义千问/阿里云百炼官方 Python SDK，pip 注册表安装）。当用户要求安装/接入通义千问 Qwen 时使用。"
---

# 安装 dashscope（通义千问 Qwen）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：无公开官方 SDK 源码仓库（PyPI dashscope 2.1.0，阿里云百炼官方包）
- 说明：Qwen 本体为模型权重（QwenLM/Qwen2.5），本地部署需 GPU；本 SKILL 验证云端 API SDK，调用需要 DASHSCOPE_API_KEY。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system dashscope
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install dashscope
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import dashscope; print(dashscope.__version__)"
# 输出：2.1.0
```

## 卸载方式
```bash
uv pip uninstall --system dashscope
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：无公开 SDK 源码仓库（PyPI dashscope 2.1.0）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
