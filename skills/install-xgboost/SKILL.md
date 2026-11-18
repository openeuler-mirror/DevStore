---
name: "install-xgboost"
description: "在 openEuler 上安装 XGBoost（pip/uv）。当用户要求安装/部署 XGBoost 时使用。"
---

# 安装 xgboost

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/dmlc/xgboost（commit HEAD）

## 前置检查
```bash
python3 --version
```

## 安装方式（已验证）
```bash
pip install xgboost==3.2.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" xgboost
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && python -c "import xgboost; print(xgboost.__version__)"
```

## 卸载方式
```bash
pip uninstall -y xgboost
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/dmlc/xgboost
- 验证环境：openEuler 24.03 (LTS) / x86_64，2026-11-16
