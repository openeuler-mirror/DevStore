---
name: "install-ollama"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ollama（Python 客户端）（pip 注册表安装）。当用户要求安装/部署 ollama（Python 客户端） 时使用。"
---

# 安装 ollama（Python 客户端）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6
- 上游仓库：https://github.com/ollama/ollama-python（commit 35d9667）
- 备注：验证的是官方 Python 客户端 PyPI 包（服务端本体为 Go 程序，随发行版 RPM/二进制分发）

## 前置检查
```bash
python3 --version
uv --version   # 或 python3 -m pip --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv pip install --system ollama   # 或 python3 -m pip install ollama
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv" && VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install ollama
> ```

## 兼容性修复记录
<!-- 无修复时写"无"；有修复时用表格 -->
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import ollama; print(ollama.__version__)"   # 实测 0.6.3
```

## 卸载方式
```bash
uv pip uninstall --system ollama || python3 -m pip uninstall -y ollama
```

## 来源
- 仓库：https://github.com/ollama/ollama-python（commit 35d9667）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
