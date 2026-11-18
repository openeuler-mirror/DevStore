---
name: "install-diffsynth"
description: "在 openEuler 24.03 上安装 DiffSynth-Studio（pip，diffsynth）。当用户要求安装/部署 DiffSynth-Studio 扩散模型推理框架时使用。"
---

# 安装 DiffSynth-Studio

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，安装后 torch 2.15.0+cu132
- 上游仓库：https://github.com/modelscope/DiffSynth-Studio（commit c05b58d，v2.2.2）
- 硬件说明：本机无 GPU（`torch.cuda.is_available()` 为 False），仅验证安装与导入；实际推理需 CUDA/ROCm GPU 或改 CPU 慢速路径

## 前置检查
```bash
python3 --version     # 要求 >=3.10.1
uv --version
nvidia-smi            # 可选，GPU 推理需要
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/diffsynth && source ~/.venvs/diffsynth/bin/activate
pip install diffsynth
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-diffsynth-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" diffsynth
> ```
> 安装体积约 5.7GB（依赖 torch/torchvision/transformers/accelerate/peft/modelscope 等）。

## 兼容性修复记录
无（首次安装即成功）。

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import diffsynth, importlib.metadata as m; print(m.version('diffsynth')); from diffsynth.pipelines.wan_video import WanVideoPipeline; from diffsynth.core import ModelConfig; print('pipelines OK')"
```
实测输出：`diffsynth 2.2.2 torch 2.15.0+cu132` + `pipelines OK`。

## 卸载方式
```bash
pip uninstall -y diffsynth       # 生产环境
rm -rf "$COMPAT_STAGE"           # 隔离验证产物
```

## 来源
- 仓库：https://github.com/modelscope/DiffSynth-Studio（commit c05b58d）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
