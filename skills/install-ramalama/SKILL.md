---
name: "install-ramalama"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 RamaLama（python-uv（PyPI wheel，CLI 入口））。当用户要求安装/部署 RamaLama 时使用。"
---

# 安装 RamaLama

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（ramalama 0.26.0，CLI）
- 上游仓库：https://github.com/containers/ramalama（commit 58c808965f18）

## 前置检查
```bash
python3 --version
uv --version
command -v podman || echo 'podman 仅运行模型时需要'
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/ramalama --python 3.11
uv pip install --python ~/.venvs/ramalama/bin/python ramalama
~/.venvs/ramalama/bin/ramalama --version
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-ramalama-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install -q -p "$COMPAT_STAGE/venv/bin/python" ramalama
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import ramalama; print(ramalama.__file__)" && "$COMPAT_STAGE/venv/bin/ramalama" --version
```

## 卸载方式
```bash
rm -rf ~/.venvs/ramalama   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall ramalama
```

## 来源
- 仓库：https://github.com/containers/ramalama（commit 58c808965f18）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
