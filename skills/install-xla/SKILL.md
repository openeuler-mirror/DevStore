---
name: "install-xla"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 XLA（开放源码机器学习编译器）（python-uv（jaxlib CPU wheel 承载 XLA 编译器；禁止源码编译 XLA））。当用户要求安装/部署 XLA（开放源码机器学习编译器） 时使用。"
---

# 安装 XLA（开放源码机器学习编译器）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（jax 0.10.2 + jaxlib 0.10.2，XLA 以 jaxlib 形式分发）
- 上游仓库：https://github.com/openxla/xla（commit 52f7bee7f43d）

## 前置检查
```bash
python3 --version
uv --version
dnf info libgomp | head -3
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/xla --python 3.11
uv pip install --python ~/.venvs/xla/bin/python jax jaxlib
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-xla-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" jax jaxlib
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import jax, jax.numpy as jnp, jaxlib; f=jax.jit(lambda x: jnp.tanh(x)@jnp.ones((x.shape[1],4))); hlo=f.lower(jnp.ones((3,5))).compile().as_text(); print('jax', jax.__version__, 'jaxlib', jaxlib.__version__, jax.devices()); print('HLO lines', len(hlo.splitlines()))"
```

## 卸载方式
```bash
rm -rf ~/.venvs/xla   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall jax jaxlib
```

## 来源
- 仓库：https://github.com/openxla/xla（commit 52f7bee7f43d）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
