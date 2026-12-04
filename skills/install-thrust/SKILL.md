---
name: "install-thrust"
description: "在 openEuler 24.03 上安装 Thrust（pip 包 nvidia-cuda-cccl-cu12）。当用户要求安装/部署 Thrust 时使用。"
---

# 安装 Thrust

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11（仅用于分发 CCCL/Thrust 头文件）
- 上游仓库：https://github.com/NVIDIA/cccl（Thrust 已并入 CCCL；注册表验证，未克隆源码）

## 前置检查
```bash
python3 --version
python3 -m venv --help >/dev/null && echo venv-ok
```

## 安装方式（已验证）
```bash
python3 -m venv /opt/thrust-venv
/opt/thrust-venv/bin/pip install nvidia-cuda-cccl-cu12
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d "$WORK/stage-thrust-XXXX")
> python3 -m venv "$STAGE"
> "$STAGE/bin/pip" install nvidia-cuda-cccl-cu12
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
grep -m1 "define THRUST_VERSION" "$STAGE/lib/python3.11/site-packages/nvidia/cuda_cccl/include/thrust/version.h"
# 实测：THRUST_VERSION 200802（包版本 12.9.27）
```

## 卸载方式
```bash
rm -rf /opt/thrust-venv
# 隔离验证产物：rm -rf "$COMPAT_STAGE"（已执行，目录不存在）
```

## 来源
- 仓库：https://github.com/NVIDIA/cccl（注册表安装 nvidia-cuda-cccl-cu12 12.9.27，未记录 commit）
- 验证环境：openEuler 24.03 / x86_64 / Python 3.11.6，2026-11-16
