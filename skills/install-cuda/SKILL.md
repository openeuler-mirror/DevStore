---
name: "install-cuda"
description: "在 openEuler 24.03 上安装 CUDA Toolkit（nvcc + cudart，dnf 厂商源）。当用户要求安装/部署 CUDA 时使用。"
---

# 安装 CUDA

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：无需 Python；gcc 12.3 可用于 nvcc 宿主编译
- 上游仓库：NVIDIA 闭源，官方 dnf 仓库 `https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64`

## 前置检查
```bash
cat /etc/yum.repos.d/cuda-rhel8.repo 2>/dev/null || echo "需要先配置 cuda-rhel8 仓库"
dnf repolist enabled | grep cuda
# 缺仓库时（NVIDIA 官方脚本会写系统 repo 文件，需管理员确认）：
#   dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64/cuda-rhel8.repo
```

## 安装方式（已验证）
```bash
dnf install -y cuda-cudart-13-5 cuda-nvcc-13-5
```
> 完整 SDK 用 `dnf install -y cuda-toolkit-13-5`（约 7.5 GB，本环境未实装，仅验证组件级安装）。
> 验证时同样直接安装到系统（dnf 方式无隔离前缀），验证完成后立即 `dnf remove` 卸载，未污染环境。

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
rpm -q cuda-cudart-13-5 cuda-nvcc-13-5
/usr/local/cuda-13.5/bin/nvcc --version
# 实测输出：Cuda compilation tools, release 13.5, V13.5.37
```

## 卸载方式
```bash
dnf remove -y cuda-cudart-13-5 cuda-nvcc-13-5
rpm -q cuda-cudart-13-5 cuda-nvcc-13-5   # 应报“未安装软件包”
```

## 来源
- 仓库：NVIDIA CUDA 官方 dnf 源（闭源，无公开 Git 源码）
- 验证环境：openEuler 24.03 / x86_64，2026-11-16
