---
name: "install-svm"
description: "在 openEuler 上安装 SVM 支持向量机（scikit-learn 的 sklearn.svm）。当用户要求安装/部署 SVM 时使用。"
---

# 安装 svm（scikit-learn）

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/scikit-learn/scikit-learn（commit 063e1bf）
- 说明：文档给出的地址为 Ubuntu `python3-sklearn` 包，对应上游 scikit-learn

## 前置检查
```bash
python3 --version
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
无（官方 wheel 首次安装即成功）

## 验证安装
```bash
cd /tmp && python -c "from sklearn.svm import SVC; print('svm ok')"
```

## 卸载方式
```bash
pip uninstall -y scikit-learn
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/scikit-learn/scikit-learn（commit 063e1bf）
- 验证环境：openEuler 24.03 (LTS) / x86_64，2026-11-16
