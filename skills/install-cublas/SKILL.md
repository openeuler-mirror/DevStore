---
name: "install-cublas"
description: "在 openEuler 24.03 上安装 cuBLAS（dnf，NVIDIA cuda 源）。当用户要求安装/部署 cuBLAS 时使用。"
---

# 安装 cuBLAS

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：C/C++ 运行时库（闭源二进制）
- 上游仓库：NVIDIA 闭源；官方源 `https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64`

## 前置检查
```bash
dnf repolist enabled | grep cuda
```

## 安装方式（已验证）
```bash
dnf install -y libcublas-13-5
```
> 需要头文件/静态库时追加 `libcublas-devel-13-5`（约 550 MB，本次未验证）。
> 安装到系统路径，验证后立即 `dnf remove` 卸载。

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
rpm -q libcublas-13-5
ls /usr/local/cuda-13.5/targets/x86_64-linux/lib/libcublas.so.13
# 实测版本：libcublas 13.10.0.20
```

## 卸载方式
```bash
dnf remove -y libcublas-13-5
rpm -q libcublas-13-5   # 未安装软件包
```

## 来源
- 仓库：NVIDIA CUDA 官方 dnf 源（闭源）
- 验证环境：openEuler 24.03 / x86_64，2026-11-16
