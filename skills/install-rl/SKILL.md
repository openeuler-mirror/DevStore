---
name: "install-rl"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 RL 后训练（代表实现：HuggingFace TRL）（python-uv（RLHF/GRPO 后训练框架 TRL；先装 CPU torch 再装 trl））。当用户要求安装/部署 RL 后训练（代表实现：HuggingFace TRL） 时使用。"
---

# 安装 RL 后训练（代表实现：HuggingFace TRL）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（trl 1.18.0 + transformers 5.23.0 + torch 2.15.0+cpu）
- 上游仓库：https://github.com/huggingface/trl（commit 511f0dfb96ac）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/trl --python 3.11
uv pip install --python ~/.venvs/trl/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/trl/bin/python trl
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-rl-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-index --find-links "$WORK/b4-wheels" -q -p "$COMPAT_STAGE/venv/bin/python" torch
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" trl
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ImportError: cannot import name 'PPOTrainer' from 'trl'` | `python -c "from trl import GRPOTrainer, SFTTrainer, DPOConfig"` | trl 1.x 起 PPOTrainer 已移除，验证改用 GRPOTrainer/SFTTrainer 等现有 RL 训练器（安装本身无需改动） |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import trl, transformers; from trl import GRPOTrainer, SFTTrainer, DPOConfig; print('trl', trl.__version__, 'transformers', transformers.__version__)"
```

## 卸载方式
```bash
rm -rf ~/.venvs/trl   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall trl
```

## 来源
- 仓库：https://github.com/huggingface/trl（commit 511f0dfb96ac）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
