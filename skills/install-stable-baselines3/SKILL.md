---
name: "install-stable-baselines3"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Stable-Baselines3（uv/pip（PyPI + PyTorch CPU wheel））。当用户要求安装/部署 Stable-Baselines3 时使用。"
---

# 安装 Stable-Baselines3

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；torch 2.15.0+cpu；stable-baselines3 2.9.2
- 上游仓库：https://github.com/DLR-RM/stable-baselines3（commit 0cdcd20）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --index-url https://download.pytorch.org/whl/cpu torch
pip install "stable-baselines3[extra]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --index-url https://download.pytorch.org/whl/cpu torch
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache "stable-baselines3[extra]"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import gymnasium, stable_baselines3 as sb3; from stable_baselines3 import PPO; env = gymnasium.make('CartPole-v1'); PPO('MlpPolicy', env, verbose=0).learn(total_timesteps=32); print('OK', sb3.__version__)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y stable-baselines3 torch gymnasium
```

## 来源
- 仓库：https://github.com/DLR-RM/stable-baselines3（commit 0cdcd20）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
