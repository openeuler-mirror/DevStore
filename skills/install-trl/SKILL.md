---
name: "install-trl"
description: "在 openEuler 24.03 上安装 TRL（pip，trl）。当用户要求安装/部署 TRL 强化学习微调库（SFT/DPO/GRPO）时使用。"
---

# 安装 TRL

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，trl 1.18.0
- 上游仓库：https://github.com/huggingface/trl（commit b700de8）
- 硬件说明：本机无 GPU，仅验证安装与 Trainer 导入；训练需 GPU

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/trl && source ~/.venvs/trl/bin/activate
pip install trl
# 可选加速: pip install "trl[deepspeed,vllm,peft]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-trl-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" trl
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `git clone https://github.com/huggingface/trl.git` → `Recv failure: Connection reset by peer` | `git clone --depth 1 https://gh-proxy.com/https://github.com/huggingface/trl.git "$CLONE"` | GitHub 直连不稳定，改用 gh-proxy 镜像前缀（安装本身走 aliyun PyPI 无问题） |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import trl, importlib.metadata as m; print(m.version('trl')); from trl import SFTTrainer, SFTConfig, DPOConfig, GRPOTrainer, RewardTrainer; print('OK')"
```
实测输出：`trl 1.18.0 torch 2.15.0+cu132` + `trainers OK`。

## 卸载方式
```bash
pip uninstall -y trl            # 生产环境
rm -rf "$COMPAT_STAGE"          # 隔离验证产物
```

## 来源
- 仓库：https://github.com/huggingface/trl（commit b700de8，v1.18.0）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
