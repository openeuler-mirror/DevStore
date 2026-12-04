---
name: "install-ml-agents"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Unity ML-Agents（python-uv（uv 自动下载 CPython 3.10，满足 mlagents 的 requires-python<=3.10.12））。当用户要求安装/部署 Unity ML-Agents 时使用。"
---

# 安装 Unity ML-Agents

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.10.22（uv 托管 CPython）/ uv 0.13.6 / mlagents 1.1.0 + numpy 1.23.5
- 上游仓库：https://github.com/Unity-Technologies/ml-agents（commit 4649106d0908）

## 前置检查
```bash
uv --version
uv python list | grep -m1 3.10 || echo 'uv 将自动下载 CPython 3.10'
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/mlagents --python 3.10
uv pip install --python ~/.venvs/mlagents/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/mlagents/bin/python mlagents
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-ml-agents-XXXX")
uv venv -q --python 3.10 "$COMPAT_STAGE/venv"
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" 'torch>=2.1.1' --index-url https://download.pytorch.org/whl/cpu
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" mlagents
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `mlagents 1.1.0 requires_python <=3.10.12（系统仅 Python 3.11.6），pip 拒绝解析` | `uv venv -q --python 3.10 "$COMPAT_STAGE/venv"` | uv 自动下载独立的 CPython 3.10 解释器创建 venv，无需污染系统 Python 3.11，numpy 1.23.5 也有 cp310 wheel |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import mlagents, numpy; from mlagents_envs.environment import UnityEnvironment; from mlagents.trainers.trainer_controller import TrainerController; print('mlagents ok', numpy.__version__)"
```

## 卸载方式
```bash
rm -rf ~/.venvs/mlagents   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall mlagents mlagents-envs
```

## 来源
- 仓库：https://github.com/Unity-Technologies/ml-agents（commit 4649106d0908）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
