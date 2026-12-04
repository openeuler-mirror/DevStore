---
name: "install-swarm"
description: "在 openEuler 24.03 上安装 swarm（OpenAI Swarm，python/pip）。当用户要求安装/部署 OpenAI Swarm 多智能体框架时使用。"
---

# 安装 swarm

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/openai/swarm（commit 6af0b4c）

## 前置检查
```bash
python3 --version
# 缺失时用 sudo dnf install -y python3 python3-pip 补齐
```

## 安装方式（已验证）
```bash
pip install openai-swarm==0.1.1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install openai-swarm
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import swarm; print(swarm.__file__)"
```

## 卸载方式
```bash
pip uninstall -y openai-swarm
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/openai/swarm（commit 6af0b4c）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64，2026-11-16
