---
name: "install-colossalai"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ColossalAI（源码（git clone + pip editable，setuptools；CPU-only：预装 CPU torch 并 --no-deps 避免拉到 CUDA torch））。当用户要求安装/部署 ColossalAI 时使用。"
---

# 安装 ColossalAI

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / colossalai 0.5.0
- 上游仓库：https://github.com/hpcaitech/ColossalAI（commit 297c8cf6d91c）

## 前置检查
```bash
python3 --version
uv --version
git --version
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
git clone https://github.com/hpcaitech/ColossalAI.git
cd ColossalAI
pip install setuptools wheel
pip install --no-build-isolation --no-deps -e .
pip install numpy packaging psutil tqdm einops safetensors rich click peft galore_torch
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-colossalai-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python "$COMPAT_STAGE/venv/bin/python" setuptools wheel
git clone --depth 1 https://gh-proxy.com/https://github.com/hpcaitech/ColossalAI.git "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-build-isolation --no-deps -e "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy packaging psutil tqdm einops safetensors rich click peft galore_torch
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'setuptools'（build_meta.__legacy__ 失败）` | `uv pip install --python <venv>/bin/python setuptools wheel` | --no-build-isolation 复用当前环境，venv 内没有 setuptools 时无法执行 setup.py |
| `Failed to install torch-2.13.0 ... libtorch_cuda.so: No space left on device` | `uv pip install --python <venv>/bin/python torch --index-url https://download.pytorch.org/whl/cpu && uv pip install --no-build-isolation --no-deps -e <src>` | requirements 限定 torch>=2.5,<2.14，镜像源的 2.13.0 是 CUDA wheel（含 nvidia-* 数 GB）；改用 CPU wheel + --no-deps 避免自动降级覆盖 |
| `ModuleNotFoundError: No module named 'peft'（colossalai.interface.model）` | `uv pip install --python <venv>/bin/python peft` | colossalai.booster 依赖 peft；--no-deps 安装后需补齐可选运行时依赖 |
| `ModuleNotFoundError: No module named 'galore_torch'（colossalai.nn.optimizer）` | `uv pip install --python <venv>/bin/python galore_torch` | colossalai.nn 顶层强制导入 galore_torch（GaLore 优化器） |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import colossalai, torch; from colossalai.booster import Booster; from colossalai.booster.plugin import TorchDDPPlugin; print(colossalai.__version__, torch.__version__)"
```

## 卸载方式
```bash
pip uninstall -y colossalai
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/hpcaitech/ColossalAI（commit 297c8cf6d91c）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
