---
name: "install-flagtree"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 FlagTree（python-registry（FlagOS 官方 wheel 索引））。当用户要求安装/部署 FlagTree 时使用。"
---

# 安装 FlagTree

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6（cp311 轮子）/ uv 0.13.6；glibc 2.38、libstdc++ GLIBCXX_3.4.31
- 上游仓库：https://github.com/flagos-ai/FlagTree（官方 wheel 索引 https://resource.flagos.net/repository/flagos-pypi-hosted/simple）（commit wheel 0.4.0+3.3（Triton 3.3 分支）；源码 main 实测 4fb8973）

## 前置检查
```bash
python3 --version   # 需 3.11（cp311 wheel）
ldd --version | head -1   # glibc 需 >= 2.35
strings /usr/lib64/libstdc++.so.6 | grep -c GLIBCXX_3.4.31
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m pip install --index-url https://resource.flagos.net/repository/flagos-pypi-hosted/simple "flagtree==0.4.0+3.3"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-flagtree-XXXX")
> uv venv --python 3.11 $COMPAT_STAGE/venv && uv pip install --python $COMPAT_STAGE/venv/bin/python --no-cache "https://resource.flagos.net/repository/flagos-pypi-hosted/packages/flagtree/0.4.0+3.3/flagtree-0.4.0+3.3-cp311-cp311-linux_x86_64.whl"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `Could not find a version that satisfies the requirement flagtree (PyPI)` | `uv pip install --index-url https://resource.flagos.net/repository/flagos-pypi-hosted/simple "flagtree==0.4.0+3.3"` | PyPI 无 flagtree 包，官方发布在 flagos 私有 PyPI 索引（User Manual 的 Source-free Installation） |
| `ImportError: libstdc++.so.6: version `GLIBCXX_3.4.32' not found` | `改用 flagtree==0.4.0+3.3（cp311）wheel` | 0.7.x 轮子在 Ubuntu 24.04（glibc 2.39 / GLIBCXX_3.4.33）构建，openEuler 24.03 的 gcc 12.3 仅提供 GLIBCXX_3.4.31，无法加载 |
| `downloading cuda_nvcc-...-archive.tar.xz: handshake operation timed out（源码构建）` | `不采用源码构建，改用官方 0.4.0+3.3 wheel` | 本机无法访问 developer.download.nvidia.com，源码构建强依赖 9 个 CUDA 12.8/12.9 组件与 1.2GB LLVM 包，网络层被阻断 |

## 验证安装
```bash
cd /tmp && python -c "import triton; print(triton.__version__, triton.__file__)"   # 实测输出 3.3.0
```

## 卸载方式
```bash
python3 -m pip uninstall -y flagtree triton   # 隔离验证时 rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/flagos-ai/FlagTree（官方 wheel 索引 https://resource.flagos.net/repository/flagos-pypi-hosted/simple）（commit wheel 0.4.0+3.3（Triton 3.3 分支）；源码 main 实测 4fb8973）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
