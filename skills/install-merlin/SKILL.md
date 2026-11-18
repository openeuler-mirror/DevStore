---
name: "install-merlin"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Merlin（NVIDIA Merlin 推荐系统框架，CPU 核心包 merlin-core）（python-registry（PyPI，版本钉死））。当用户要求安装/部署 Merlin（NVIDIA Merlin 推荐系统框架，CPU 核心包 merlin-core） 时使用。"
---

# 安装 Merlin（NVIDIA Merlin 推荐系统框架，CPU 核心包 merlin-core）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（无 NVIDIA GPU）
- 上游仓库：https://github.com/NVIDIA-Merlin/Merlin（PyPI 包 merlin-core 23.8.0）（commit n/a（PyPI merlin-core==23.8.0））

## 前置检查
```bash
python3 --version   # 3.11
# 无 GPU 时不要安装 dask-cuda（GPU-only，且钉死 distributed==2023.3.2.1）
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install --no-deps "merlin-core==23.8.0" && pip install "numpy==1.26.4" "pandas==1.5.3" "pyarrow==14.0.2" "dask==2023.3.2" "distributed==2023.3.2.1" fsspec "numba==0.59.1" "protobuf==3.20.3" tqdm tensorflow-metadata "betterproto<2.0.0" packaging npy-append-array "pynvml<11.5"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv --python 3.11 $COMPAT_STAGE/venv && uv pip install --python $COMPAT_STAGE/venv/bin/python --no-deps "merlin-core==23.8.0" && uv pip install --python $COMPAT_STAGE/venv/bin/python "numpy==1.26.4" "pandas==1.5.3" "pyarrow==14.0.2" "dask==2023.3.2" "distributed==2023.3.2.1" fsspec "numba==0.59.1" "protobuf==3.20.3" tqdm tensorflow-metadata "betterproto<2.0.0" packaging npy-append-array "pynvml<11.5"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ValueError: numpy.dtype size changed ... Expected 96 from C header, got 88` | `uv pip install "numpy==1.26.4"` | merlin-core 23.8 要求 pandas<1.6，而 pandas 1.5.3 是 numpy 1.x ABI 编译的，不能配 numpy 2.x |
| `ImportError: Dask requires version '2.0.0' or newer of 'pandas'` | `uv pip install "dask==2023.3.2" "distributed==2023.3.2.1"` | 2026 年的新版 dask 要求 pandas>=2，必须回退到与 pandas 1.5.3 同期的 2023.3.2 版本线 |
| `ImportError: pyarrow requires NumPy 2.0 or newer, found 1.26.4` | `uv pip install "pyarrow==14.0.2"` | pyarrow>=15 起要求 numpy>=2；14.0.2 是最后支持 numpy 1.26 的版本，补齐这枚钉子后依赖链收敛 |
| `Building rapids-dask-dependency==24.4.0 ... depends on wheel_stub / 解析 dask-cuda==2023.3.2.1 冲突` | `uv pip install --no-deps merlin-core==23.8.0，再显式安装 CPU 运行时依赖（不装 dask-cuda）` | dask-cuda 是 GPU-only 组件且钉死 distributed 版本，CPU 环境不需要；绕过它即消除冲突与 rapids-dask-dependency 源码构建 |

## 验证安装
```bash
cd /tmp && python -c "import merlin.core; from merlin.core import dispatch, utils; print('merlin.core ok')"
```

## 卸载方式
```bash
pip uninstall -y merlin-core dask distributed pyarrow pandas numpy   # 隔离验证时 rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/NVIDIA-Merlin/Merlin（PyPI 包 merlin-core 23.8.0）（commit n/a（PyPI merlin-core==23.8.0））
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
