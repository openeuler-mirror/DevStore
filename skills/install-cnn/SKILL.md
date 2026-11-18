---
name: "install-cnn"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 CNN 加速库（代表实现：Tencent ncnn）（c-cmake（源码构建，CPU-only；CNN 为算子类别条目，映射到开源 CNN 推理加速库 ncnn））。当用户要求安装/部署 CNN 加速库（代表实现：Tencent ncnn） 时使用。"
---

# 安装 CNN 加速库（代表实现：Tencent ncnn）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：C++17 / gcc 12.3.1 / CMake 3.31.12（ncnn 源码构建，CPU 向量化）
- 上游仓库：https://github.com/Tencent/ncnn（commit f5cde446ebe7）

## 前置检查
```bash
cmake --version
g++ --version | head -1
git --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/Tencent/ncnn.git
cmake -S ncnn -B ncnn/build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DNCNN_VULKAN=OFF -DNCNN_BUILD_TOOLS=ON -DNCNN_BUILD_EXAMPLES=OFF -DNCNN_BUILD_BENCHMARK=OFF -DNCNN_BUILD_TESTS=OFF
cmake --build ncnn/build -j4
cmake --install ncnn/build
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-cnn-XXXX")
cmake -S ncnn -B ncnn/build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" -DNCNN_VULKAN=OFF -DNCNN_BUILD_TOOLS=ON -DNCNN_BUILD_EXAMPLES=OFF -DNCNN_BUILD_BENCHMARK=OFF -DNCNN_BUILD_TESTS=OFF
cmake --build ncnn/build -j4
cmake --install ncnn/build
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
"$COMPAT_STAGE/bin/ncnnoptimize" 2>&1 | head -2
ls "$COMPAT_STAGE/lib64/libncnn.a" "$COMPAT_STAGE/include/ncnn/net.h"
```

## 卸载方式
```bash
rm -rf /usr/local/lib64/libncnn.a /usr/local/lib64/cmake/ncnn /usr/local/include/ncnn /usr/local/bin/ncnn*   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/Tencent/ncnn（commit f5cde446ebe7）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
