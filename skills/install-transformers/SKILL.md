---
name: "install-transformers"
description: "在 openEuler 24.03 上安装 HuggingFace Transformers（pip，transformers）。当用户要求安装/部署 transformers 模型库时使用。"
---

# 安装 Transformers

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，transformers 5.23.0
- 上游仓库：https://github.com/huggingface/transformers（commit e6028c5）
- 硬件说明：本机无 GPU，验证走 CPU（`LlamaForCausalLM` 前向）

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/transformers && source ~/.venvs/transformers/bin/activate
pip install transformers torch
# 可选: pip install "transformers[sentencepiece]" accelerate
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-transformers-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" transformers torch
> ```

## 兼容性修复记录
无（首次安装即成功）。注：torch 为可选后端，按需安装；本机无 GPU，PyPI 默认装 cu132 版 torch，CPU 前向可正常运行。

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "
import transformers, torch, importlib.metadata as m
print(m.version('transformers'), torch.__version__)
from transformers import LlamaConfig, LlamaForCausalLM
cfg = LlamaConfig(vocab_size=64, hidden_size=32, intermediate_size=64, num_hidden_layers=1, num_attention_heads=4)
print(model(torch.tensor([[1,2,3,4]])).logits.shape)"
```
实测输出：`transformers 5.23.0 torch 2.15.0+cu132`、`forward OK (1, 4, 64)`。

## 卸载方式
```bash
pip uninstall -y transformers           # 生产环境
rm -rf "$COMPAT_STAGE"                  # 隔离验证产物
```

## 来源
- 仓库：https://github.com/huggingface/transformers（commit e6028c5，v5.23.0）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
