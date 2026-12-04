---
name: "install-keras"
description: "在 openEuler 上安装 Keras 3（pip/uv + JAX 后端）。当用户要求安装/部署 Keras 时使用。"
---

# 安装 keras

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/keras-team/keras（commit 50be564）

## 前置检查
```bash
python3 --version
```

## 安装方式（已验证）
```bash
pip install "keras==3.15.1" jax scipy
export KERAS_BACKEND=jax
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" keras jax scipy
> KERAS_BACKEND=jax "$COMPAT_STAGE/venv/bin/python" -c "import keras; print(keras.__version__, keras.backend.backend())"
> ```

Keras 3 本身不含计算后端，必须额外安装 tensorflow / jax / torch 之一；
本环境选择 CPU 版 JAX 作为后端。

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'tensorflow'` | `export KERAS_BACKEND=jax`（或 numpy） | Keras 3 默认 TF 后端，需显式指定后端 |
| numpy 后端 `No module named 'scipy'` | `pip install scipy` | numpy 后端依赖 scipy.linalg |
| 后端初始化 `No module named 'jax'` | `pip install jax` | 安装 JAX 后端并设置 KERAS_BACKEND=jax |

## 验证安装
```bash
cd /tmp && KERAS_BACKEND=jax python -c "import keras; print(keras.__version__, keras.backend.backend())"
```

## 卸载方式
```bash
pip uninstall -y keras jax jaxlib
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/keras-team/keras（commit 50be564）
- 验证环境：openEuler 24.03 (LTS) / x86_64，2026-11-16
