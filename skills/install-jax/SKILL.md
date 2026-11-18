---
name: "install-jax"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 JAX（python-uv（PyPI CPU wheel））。当用户要求安装/部署 JAX 时使用。"
---

# 安装 JAX

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（jax 0.10.2 + jaxlib CPU）
- 上游仓库：https://github.com/jax-ml/jax（commit 156a80687023）

## 前置检查
```bash
python3 --version
uv --version
lscpu | grep -m1 'Model name'
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/jax --python 3.11
uv pip install --python ~/.venvs/jax/bin/python jax
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-jax-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install -q -p "$COMPAT_STAGE/venv/bin/python" jax
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import jax, jax.numpy as jnp; print(jax.__version__, jax.devices()); print(jax.jit(lambda x: x*2+jnp.ones_like(x))(jnp.arange(4.0)))"
```

## 卸载方式
```bash
rm -rf ~/.venvs/jax   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall jax jaxlib
```

## 来源
- 仓库：https://github.com/jax-ml/jax（commit 156a80687023）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
