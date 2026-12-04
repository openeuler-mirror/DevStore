---
name: "install-accelerate"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 HuggingFace Accelerate（python-uv（先装 CPU torch，再装 accelerate））。当用户要求安装/部署 HuggingFace Accelerate 时使用。"
---

# 安装 HuggingFace Accelerate

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（torch 2.15.0+cpu）
- 上游仓库：https://github.com/huggingface/accelerate（commit b17d13aa6276）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/accelerate --python 3.11
uv pip install --python ~/.venvs/accelerate/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/accelerate/bin/python accelerate
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-accelerate-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install -q -p "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install -q -p "$COMPAT_STAGE/venv/bin/python" accelerate
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `torch 解析为 2.15.0+cu132（5.3G，含 nvidia-* CUDA 依赖）` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu` | CPU-only 主机先用 PyTorch CPU 源安装 torch，再装上层包，避免默认索引拉取 CUDA 版 torch 与 nvidia 依赖 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import accelerate, torch; print(accelerate.__version__, torch.__version__)" && "$COMPAT_STAGE/venv/bin/accelerate" env | head -8
```

## 卸载方式
```bash
rm -rf ~/.venvs/accelerate   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall accelerate torch
```

## 来源
- 仓库：https://github.com/huggingface/accelerate（commit b17d13aa6276）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
