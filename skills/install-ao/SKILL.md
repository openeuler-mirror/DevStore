---
name: "install-ao"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ao (torchao)（pip/uv-registry（torchao 0.18.0 wheel，torch 走 CPU wheel 源））。当用户要求安装/部署 ao (torchao) 时使用。"
---

# 安装 ao (torchao)

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6, torch 2.15.0+cpu
- 上游仓库：https://github.com/pytorch/ao（commit 566d15e）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install torchao==0.18.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-ao-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" \
  --index-url https://download.pytorch.org/whl/cpu \
  --extra-index-url https://mirrors.aliyun.com/pypi/simple/ \
  --index-strategy unsafe-best-match torch
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torchao==0.18.0
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `Failed to copy ... torch/lib/libtorch_cpu.so: No space left on device (os error 28)` | `export UV_LINK_MODE=hardlink` | torch 体积大，copy 模式在隔离 venv 中重复占用数 GB；hardlink 模式与 uv 缓存共享文件，安装成功 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import torchao, torch; print('torchao', torchao.__version__, 'torch', torch.__version__)"
# 输出：torchao 0.18.0 torch 2.15.0+cpu
# 注意：0.18.0 wheel 内含 cp310 的 _C_mxfp8 扩展，py3.11 下加载该可选扩展会打印警告，核心 API 正常
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y torchao
```

## 来源
- 仓库：https://github.com/pytorch/ao（commit 566d15e）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
