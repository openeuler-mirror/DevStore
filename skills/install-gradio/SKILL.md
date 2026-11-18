---
name: "install-gradio"
description: "在 openEuler 24.03 上安装 gradio（python/pip 注册表安装）。当用户要求安装/部署 Gradio 时使用。"
---

# 安装 gradio

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/gradio-app/gradio

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
# 系统已预装 gradio 6.31.0，可直接使用
```

## 安装方式（已验证）
```bash
uv pip install --system gradio
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install gradio
> ```

## 兼容性修复记录
无（系统已预装 6.31.0，import 验证通过）

## 验证安装
```bash
cd /tmp && python3 -c "import gradio; print(gradio.__version__)"
# 输出：6.31.0
```

## 卸载方式
```bash
uv pip uninstall --system gradio
# 注意：本机为系统预装包，验证流程未卸载；仅在生产环境按需执行
```

## 来源
- 仓库：https://github.com/gradio-app/gradio
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16（preinstalled 6.31.0）
