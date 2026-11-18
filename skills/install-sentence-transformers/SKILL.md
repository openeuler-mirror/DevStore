---
name: "install-sentence-transformers"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Sentence Transformers（pip/uv-registry（sentence-transformers 6.3.0，torch 走 CPU wheel 源））。当用户要求安装/部署 Sentence Transformers 时使用。"
---

# 安装 Sentence Transformers

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6, torch 2.15.0+cpu
- 上游仓库：https://github.com/UKPLab/sentence-transformers（commit 9ac7fdb）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install sentence-transformers==6.3.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-sentence-transformers-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" \
  --index-url https://download.pytorch.org/whl/cpu \
  --extra-index-url https://mirrors.aliyun.com/pypi/simple/ \
  --index-strategy unsafe-best-match torch
uv pip install --python "$COMPAT_STAGE/venv/bin/python" sentence-transformers==6.3.0
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `Failed to copy ... torch/lib/libtorch_cpu.so: No space left on device (os error 28)` | `export UV_LINK_MODE=hardlink` | UV_LINK_MODE=copy 会把上 GB 的 torch 文件复制进每个隔离 venv，磁盘不足；改为 hardlink 与 uv 缓存共享 inode，安装成功且不额外占空间 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import sentence_transformers, torch; print('sentence-transformers', sentence_transformers.__version__, 'torch', torch.__version__)"
# 输出：sentence-transformers 6.3.0 torch 2.15.0+cpu
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y sentence-transformers
```

## 来源
- 仓库：https://github.com/UKPLab/sentence-transformers（commit 9ac7fdb）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
