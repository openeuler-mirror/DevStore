---
name: "install-ktransformers"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 KTransformers（pip 注册表直装（ktransformers + sgl_kernel wheel；CPU torch 预装并 --no-deps 避免拉取 CUDA torch））。当用户要求安装/部署 KTransformers 时使用。"
---

# 安装 KTransformers

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / ktransformers 0.7.2
- 上游仓库：https://github.com/kvcache-ai/ktransformers（commit ca198c50de70）

## 前置检查
```bash
python3 --version
uv --version
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install --no-build-isolation --no-deps ktransformers
pip install kt-kernel numpy safetensors transformers gguf
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-ktransformers-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-build-isolation --no-deps ktransformers
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-deps kt-kernel
uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy safetensors transformers gguf
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `Resolved ... torch==2.13.x (858MB wheel) + nvidia-* 依赖，安装超时 / 磁盘占用激增` | `uv pip install --no-build-isolation --no-deps ktransformers（先装 CPU torch）` | ktransformers 依赖声明会解析到镜像源的 CUDA 版 torch；预装 CPU wheel 后用 --no-deps 阻断二次解析 |
| `ModuleNotFoundError: No module named 'numpy' / 'safetensors' / 'gguf'（kt_kernel.utils.loader）` | `uv pip install numpy safetensors transformers gguf` | --no-deps 安装跳过了 kt-kernel 的运行时依赖，需显式补齐 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torch, ktransformers, sgl_kernel; print(ktransformers.__version__, sgl_kernel.__name__, torch.__version__)"
```

## 卸载方式
```bash
pip uninstall -y ktransformers kt-kernel sgl_kernel
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/kvcache-ai/ktransformers（commit ca198c50de70）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
