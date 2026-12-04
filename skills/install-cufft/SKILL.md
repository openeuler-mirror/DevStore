---
name: "install-cufft"
description: "在 openEuler 24.03 上安装 cuFFT（dnf，NVIDIA cuda 源）。当用户要求安装/部署 cuFFT 时使用。"
---

# 安装 cuFFT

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
dnf install -y libcufft-13-5
```
> 需要头文件时追加 `libcufft-devel-13-5`。
> 安装到系统路径，验证后立即 `dnf remove` 卸载。

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
rpm -q libcufft-13-5
ls /usr/local/cuda-13.5/targets/x86_64-linux/lib/libcufft.so.12
# 实测版本：libcufft 12.5.0.14
```

## 卸载方式
```bash
dnf remove -y libcufft-13-5
rpm -q libcufft-13-5
```

## 来源
- 仓库：NVIDIA CUDA 官方 dnf 源（闭源）
- 验证环境：openEuler 24.03 / x86_64，2026-11-16
