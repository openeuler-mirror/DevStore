---
name: "install-torchtune"
description: "在 openEuler 24.03 上安装 torchtune（pip，torchtune）。当用户要求安装/部署 PyTorch torchtune 微调框架时使用。"
---

# 安装 torchtune

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，torchtune 0.6.1，torchao 0.9.0
- 上游仓库：https://github.com/pytorch/torchtune（commit ef542e4）
- 硬件说明：本机无 GPU，仅验证安装/导入/CLI；训练需 GPU 或 CPU 慢速路径

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/torchtune && source ~/.venvs/torchtune/bin/activate
pip install "torchao==0.9.0" torchtune
```
> 关键：`torchtune` 未把 `torchao` 列为必需依赖（只在其文档里要求），且必须用 0.9.0 这一代，
> 新版 torchao（0.18）已移除 `torchao.dtypes.nf4tensor`。
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-torchtune-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" torchtune
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" "torchao==0.9.0"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `torchtune/__init__.py` → `ModuleNotFoundError: No module named 'torchao'`（安装时仅告警 "does not have an extra named hf-transfer ... to install torchao"） | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" torchao` | torchao 是 torchtune 的隐式运行依赖 |
| `ModuleNotFoundError: No module named 'torchao.dtypes.nf4tensor'`（torchao 0.18.0） | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" "torchao==0.9.0"` | torchao 新版本移动/删除了 nf4tensor 模块，torchtune 0.6.1 需 torchao 0.9.x |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import torchtune, torchao, importlib.metadata as m; print(m.version('torchtune'), torchao.__version__); from torchtune.models.llama3 import llama3_8b; print('OK')"
"$COMPAT_STAGE/venv/bin/tune" --help
"$COMPAT_STAGE/venv/bin/tune" ls      # 列出 full_finetune_single_device / lora_finetune_* 等 recipe
```
实测输出：`0.6.1 0.9.0` + `OK`，`tune ls` 正常列出配置。

## 卸载方式
```bash
pip uninstall -y torchtune torchao     # 生产环境
rm -rf "$COMPAT_STAGE"                 # 隔离验证产物
```

## 来源
- 仓库：https://github.com/pytorch/torchtune（commit ef542e4，v0.6.1）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
