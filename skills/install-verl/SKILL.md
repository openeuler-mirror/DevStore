---
name: "install-verl"
description: "在 openEuler 24.03 上安装 verl（pip，verl）。当用户要求安装/部署 verl 强化学习训练框架（RLHF/GRPO）时使用。"
---

# 安装 verl

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，verl 0.9.1
- 上游仓库：https://github.com/volcengine/verl（commit 622cd6c）
- 硬件说明：本机无 GPU，仅验证安装/导入；RL 训练/rollout 需 GPU（vLLM/SGLang 后端）

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
nvidia-smi            # 可选，训练需要
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/verl && source ~/.venvs/verl/bin/activate
pip install verl
# 可选: pip install "verl[vllm]" / "verl[sglang]" / "verl[math]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-verl-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" verl
> ```
> 安装体积约 5.9GB（torch/transformers/ray/wandb 等依赖链）。

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `git clone https://github.com/volcengine/verl.git` → `Failed to connect to github.com port 443` | `git clone --depth 1 https://gh-proxy.com/https://github.com/volcengine/verl.git "$CLONE"` | GitHub 直连不可达，改用 gh-proxy 镜像前缀（安装走 aliyun PyPI 正常） |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import verl, importlib.metadata as m; print(m.version('verl')); import verl.utils, verl.trainer; from verl import DataProto; print('OK')"
```
实测输出：`verl 0.9.1 torch 2.15.0+cu132` + `verl imports OK`。

## 卸载方式
```bash
pip uninstall -y verl           # 生产环境
rm -rf "$COMPAT_STAGE"          # 隔离验证产物
```

## 来源
- 仓库：https://github.com/volcengine/verl（commit 622cd6c，v0.9.1）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
