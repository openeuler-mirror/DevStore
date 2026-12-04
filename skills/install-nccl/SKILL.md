---
name: "install-nccl"
description: "在 openEuler 24.03 上安装 NCCL（dnf，cuda 厂商源）。当用户要求安装/部署 NCCL 时使用。"
---

# 安装 NCCL

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：C/C++ 运行时库，无 Python 依赖
- 上游仓库：https://github.com/NVIDIA/nccl（源码；本环境采用 NVIDIA cuda dnf 源的预编译包）

## 前置检查
```bash
dnf repolist enabled | grep cuda
rpm -q libnccl libnccl-devel
```

## 安装方式（已验证）
```bash
dnf install -y libnccl libnccl-devel
```
> 本环境已预装 `libnccl-2.32.6-1+cuda13.5` / `libnccl-devel-2.32.6-1+cuda13.5`，
> 经 `rpm -q` 校验存在，按“已预装”记为 skipped，未重复安装、未卸载。

## 兼容性修复记录
无（系统已预装可用版本）

## 验证安装
```bash
rpm -q libnccl libnccl-devel
ls /usr/lib64/libnccl.so* /usr/include/nccl.h
```

## 卸载方式
```bash
dnf remove -y libnccl libnccl-devel
```
（本环境为预装组件，未执行卸载。）

## 来源
- 仓库：https://github.com/NVIDIA/nccl
- 验证环境：openEuler 24.03 / x86_64，2026-11-16
