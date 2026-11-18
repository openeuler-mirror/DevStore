---
name: "install-llamafactory"
description: "在 openEuler 24.03 上安装 LLaMA-Factory（pip，llamafactory）。当用户要求安装/部署 LLaMA-Factory 微调框架时使用。"
---

# 安装 LLaMA-Factory

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，llamafactory 0.9.5
- 上游仓库：https://github.com/hiyouga/LLaMA-Factory（commit fc4f229）
- 硬件说明：本机无 GPU，仅验证安装/导入/CLI；微调需 NVIDIA/AMD/昇腾等加速卡

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
nvidia-smi            # 可选，训练需要
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/llamafactory && source ~/.venvs/llamafactory/bin/activate
pip install llamafactory
# 可选扩展: pip install "llamafactory[metrics,deepspeed,liger-kernel]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-llamafactory-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" llamafactory
> ```
> 安装体积约 6.2GB（torch/transformers/datasets/accelerate/peft/trl/vllm 依赖链等）。

## 兼容性修复记录
无（首次安装即成功）。

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import llamafactory, importlib.metadata as m; print(m.version('llamafactory')); from llamafactory.model import load_tokenizer; from llamafactory.hparams import ModelArguments; print('OK')"
"$COMPAT_STAGE/venv/bin/llamafactory-cli" version      # 打印 "Welcome to LLaMA Factory, version 0.9.5"
```
实测输出：`llamafactory 0.9.5 torch 2.15.0+cu132` + `core modules OK`，CLI 版本横幅正常。
（`llamafactory-cli` 与简写 `lmf` 均安装到 venv/bin）

## 卸载方式
```bash
pip uninstall -y llamafactory        # 生产环境
rm -rf "$COMPAT_STAGE"               # 隔离验证产物
```

## 来源
- 仓库：https://github.com/hiyouga/LLaMA-Factory（commit fc4f229，v0.9.5）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
