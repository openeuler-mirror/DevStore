---
name: "install-scikit-learn"
description: "在 openEuler 上安装 scikit-learn（pip/uv）。当用户要求安装/部署 scikit-learn 时使用。"
---

# 安装 scikit-learn

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/scikit-learn/scikit-learn（commit 063e1bf）

## 前置检查
```bash
python3 --version
# 缺失时用 sudo dnf install -y python3-pip 补齐
```

## 安装方式（已验证）
```bash
pip install scikit-learn==1.9.1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" scikit-learn
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && python -c "import sklearn; print(sklearn.__version__)"
```

## 卸载方式
```bash
pip uninstall -y scikit-learn
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/scikit-learn/scikit-learn（commit 063e1bf）
- 验证环境：openEuler 24.03 (LTS) / x86_64，2026-11-16
