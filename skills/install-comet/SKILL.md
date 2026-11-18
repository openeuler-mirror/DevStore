---
name: "install-comet"
description: "在 openEuler 24.03 上安装 comet_ml（Comet ML 实验跟踪 SDK，python/pip 注册表安装）。当用户要求安装/部署 Comet 时使用。"
---

# 安装 comet_ml（Comet ML）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：无公开 SDK 源码仓库（PyPI 分发包 comet-ml，官方示例仓库 https://github.com/comet-ml/comet-examples）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system comet_ml
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install comet_ml
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import comet_ml; print(comet_ml.__version__)"
# 输出：3.58.12
```

## 卸载方式
```bash
uv pip uninstall --system comet_ml
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：无公开源码仓库（PyPI comet-ml 3.58.12）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
