---
name: "install-intel-extension-for-scikit-learn"
description: "在 openEuler 上安装 Intel Extension for Scikit-learn（pip/uv）。当用户要求安装/部署 scikit-learn-intelex 时使用。"
---

# 安装 Intel Extension for Scikit-learn

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64（AMD Ryzen 7 7735H 上实测）
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/uxlfoundation/scikit-learn-intelex（commit HEAD）

## 前置检查
```bash
python3 --version
```

## 安装方式（已验证）
```bash
pip install scikit-learn-intelex==2026.2.0
export ONEDAL_VERBOSE=1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" scikit-learn-intelex
> cd /tmp && ONEDAL_VERBOSE=1 "$COMPAT_STAGE/venv/bin/python" -c "import sklearnex; print(sklearnex.__version__)"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `RuntimeError: Environment not initialized, cannot get processor info, error code: -2147482624` | `export ONEDAL_VERBOSE=1` | 本机为 AMD Ryzen（非 Intel）虚拟机，oneDAL 默认的处理器信息初始化路径失败；开启 verbose 后初始化可正常完成，import/patch_sklearn 均通过 |

## 验证安装
```bash
cd /tmp && ONEDAL_VERBOSE=1 python -c "import sklearnex; print(sklearnex.__version__)"
cd /tmp && ONEDAL_VERBOSE=1 python -c "from sklearnex import patch_sklearn; patch_sklearn(); from sklearn.svm import SVC; print('ok')"
```

## 卸载方式
```bash
pip uninstall -y scikit-learn-intelex onedal daal4py
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/uxlfoundation/scikit-learn-intelex
- 验证环境：openEuler 24.03 (LTS) / x86_64，2026-11-16
