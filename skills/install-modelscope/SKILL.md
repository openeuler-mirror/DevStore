---
name: "install-modelscope"
description: "在 openEuler 24.03 上安装 modelscope（python/pip）。当用户要求安装/部署 modelscope 时使用。"
---

# 安装 modelscope

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/modelscope/modelscope（commit 987d79f）

## 前置检查
```bash
python3 --version
# 缺失时用 sudo dnf install -y python3 python3-pip 补齐
```

## 安装方式（已验证）
```bash
pip install modelscope==1.40.3
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install modelscope
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import modelscope; print(modelscope.__version__)"
```

## 卸载方式
```bash
pip uninstall -y modelscope
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/modelscope/modelscope（commit 987d79f）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64，2026-11-16
