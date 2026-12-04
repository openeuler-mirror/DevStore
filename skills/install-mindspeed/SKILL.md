---
name: "install-mindspeed"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 MindSpeed（源码（git clone + setup.py editable 安装，纯 Python patch 库；训练运行需 Ascend NPU + torch_npu））。当用户要求安装/部署 MindSpeed 时使用。"
---

# 安装 MindSpeed

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / mindspeed 0.12.1
- 上游仓库：https://github.com/Ascend/MindSpeed（commit 6e01fe53f117）

## 前置检查
```bash
python3 --version
uv --version
git --version
npu-smi info  # 有 Ascend NPU 才可运行训练
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install numpy
git clone https://github.com/Ascend/MindSpeed.git
pip install --no-build-isolation --no-deps -e MindSpeed
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-mindspeed-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy
git clone --depth 1 https://gh-proxy.com/https://github.com/Ascend/MindSpeed.git "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-build-isolation --no-deps -e "$COMPAT_STAGE/src"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `UserWarning: Failed to initialize NumPy: No module named 'numpy'` | `uv pip install --python <venv>/bin/python numpy` | --no-deps 安装跳过了 requirements，torch CPU 运行时也依赖 numpy |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import importlib.metadata as m; import mindspeed, mindspeed.core; print(m.version('mindspeed'))"
```

## 卸载方式
```bash
pip uninstall -y mindspeed
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/Ascend/MindSpeed（commit 6e01fe53f117）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
