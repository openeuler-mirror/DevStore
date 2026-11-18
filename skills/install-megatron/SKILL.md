---
name: "install-megatron"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Megatron（pip/uv-registry（PyPI megatron 0.5.1 计算图库；与 NVIDIA Megatron-LM 为不同项目））。当用户要求安装/部署 Megatron 时使用。"
---

# 安装 Megatron

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6
- 上游仓库：https://github.com/ntaylorwss/megatron（commit a6c572e）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install megatron==0.5.1 matplotlib ipython
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-megatron-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" megatron==0.5.1
uv pip install --python "$COMPAT_STAGE/venv/bin/python" matplotlib ipython
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'matplotlib'（megatron/layers/explore.py）` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" matplotlib` | 该包 setup.py 未声明 matplotlib，但包 __init__ 直接导入绘图模块 |
| `ModuleNotFoundError: No module named 'IPython'（megatron/visuals.py）` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" ipython` | 包在 import 链路中强制导入 IPython.display.SVG，同样未在依赖中声明 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import megatron; print(megatron.__file__)"
# 输出：.../site-packages/megatron/__init__.py
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y megatron
```

## 来源
- 仓库：https://github.com/ntaylorwss/megatron（commit a6c572e）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
