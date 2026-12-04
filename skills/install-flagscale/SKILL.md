---
name: "install-flagscale"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 FlagScale（源码（git clone + pip editable 安装，setuptools>=77 构建；CPU torch wheel））。当用户要求安装/部署 FlagScale 时使用。"
---

# 安装 FlagScale

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / flagscale 1.0.0
- 上游仓库：https://github.com/flagos-ai/FlagScale（commit c58085a8e371）

## 前置检查
```bash
python3 --version
uv --version
git --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
git clone https://github.com/flagos-ai/FlagScale.git
pip install -e FlagScale
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-flagscale-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
git clone --depth 1 https://gh-proxy.com/https://github.com/flagos-ai/FlagScale.git "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" -e "$COMPAT_STAGE/src"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import flagscale, torch; print(flagscale.__version__, torch.__version__)" && "$COMPAT_STAGE/venv/bin/flagscale" --help | head -3
```

## 卸载方式
```bash
pip uninstall -y flagscale
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/flagos-ai/FlagScale（commit c58085a8e371）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
