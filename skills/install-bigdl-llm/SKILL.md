---
name: "install-bigdl-llm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 BigDL-LLM（ipex-llm）（uv/pip（PyPI ipex-llm 2.2.0 + PyTorch CPU wheel））。当用户要求安装/部署 BigDL-LLM（ipex-llm） 时使用。"
---

# 安装 BigDL-LLM（ipex-llm）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；ipex-llm 2.2.0；torch 2.9.1+cpu；transformers 4.47.1
- 上游仓库：https://github.com/intel/ipex-llm（commit de6bce2）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install ipex-llm "transformers==4.47.1" accelerate sentencepiece
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache ipex-llm
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu" transformers
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache "transformers==4.47.1"
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache accelerate sentencepiece
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'transformers'` | `uv pip install --no-cache --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ "torch==2.9.1+cpu" transformers` | ipex-llm 2.2.0 是 shim 包，未声明 torch/transformers 依赖，导入即失败；同时补上 CPU 版 torch |
| `ImportError: cannot import name 'OffloadedCache' from 'transformers.cache_utils'` | `uv pip install "transformers==4.47.1"` | ipex_llm/utils/benchmark_util_4_47.py 按 transformers 4.47 API 编写，5.x 已移除 OffloadedCache，需锁回 4.47.x |
| `ModuleNotFoundError: No module named 'accelerate'` | `uv pip install accelerate sentencepiece` | ipex_llm.transformers.convert 依赖 accelerate 与 sentencepiece，shim 包未声明 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import torch, transformers, ipex_llm; import ipex_llm.transformers; print('OK torch', torch.__version__, 'transformers', transformers.__version__)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y ipex-llm torch transformers accelerate sentencepiece
```

## 来源
- 仓库：https://github.com/intel/ipex-llm（commit de6bce2）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
