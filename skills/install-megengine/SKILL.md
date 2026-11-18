---
name: "install-megengine"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 MegEngine（uv/pip（PyPI MegEngine 1.13.0 wheel，Python 3.10））。当用户要求安装/部署 MegEngine 时使用。"
---

# 安装 MegEngine

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.10.22（uv 托管解释器）；MegEngine 1.13.0；numpy 1.26.4
- 上游仓库：https://github.com/MegEngine/MegEngine（commit 47952c0）

## 前置检查
```bash
uv --version && uv python find 3.10
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3.10 -m venv .venv && . .venv/bin/activate
pip install setuptools==80.9.0 numpy==1.26.4
pip install megengine==1.13.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.10
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache setuptools==80.9.0 numpy==1.26.4
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache megengine==1.13.0
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ERROR: Could not find a version that satisfies the requirement megengine（Python 3.11）` | `uv venv --python 3.10 "$COMPAT_STAGE"` | PyPI 仅提供 cp36-cp310 wheel（1.13.0 最新 cp310），Python 3.11 无可用轮子，改用 uv 托管的 CPython 3.10.22 |
| `ModuleNotFoundError: No module named 'pkg_resources'` | `uv pip install setuptools==80.9.0` | MegEngine 1.13.0 运行期 import pkg_resources，需显式补 setuptools（并锁定 80.x 以保留 pkg_resources） |
| `ValueError: numpy.core.multiarray failed to import` | `uv pip install numpy==1.26.4` | MegEngine 1.13.0 针对 numpy 1.x ABI 编译，numpy 2.x 下 C 扩展加载失败 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import megengine as mge; import megengine.functional as F; a = mge.tensor([[1.0, 2.0], [3.0, 4.0]]); print('OK', mge.__version__, F.matmul(a, a).numpy().tolist())"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y megengine
```

## 来源
- 仓库：https://github.com/MegEngine/MegEngine（commit 47952c0）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
