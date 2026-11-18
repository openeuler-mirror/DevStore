---
name: "install-eigen"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Eigen（cmake（C/C++ 头文件库））。当用户要求安装/部署 Eigen 时使用。"
---

# 安装 Eigen

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：gcc/g++ 12.3.1, cmake 3.31.12
- 上游仓库：https://gitlab.com/libeigen/eigen（commit cc54e1f）

## 前置检查
```bash
cmake --version   # 3.31.12
g++ --version     # 12.3.1
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
cmake -S eigen -B build -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DEIGEN_BUILD_DOC=OFF -DBUILD_TESTING=OFF \
  -DEIGEN_BUILD_BLAS=OFF -DEIGEN_BUILD_LAPACK=OFF
cmake --install build
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-eigen-XXXX)"
cmake -S eigen -B "$COMPAT_STAGE/build" -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" \
  -DEIGEN_BUILD_DOC=OFF -DBUILD_TESTING=OFF \
  -DEIGEN_BUILD_BLAS=OFF -DEIGEN_BUILD_LAPACK=OFF
cmake --install "$COMPAT_STAGE/build"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `cmake_install.cmake:105 找不到 libeigen_blas_static.a / 全量构建 lapack 静态库耗时过长` | `cmake -S eigen -B build -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" -DEIGEN_BUILD_DOC=OFF -DBUILD_TESTING=OFF -DEIGEN_BUILD_BLAS=OFF -DEIGEN_BUILD_LAPACK=OFF` | Eigen 为纯头文件库，使用方只需 include；关闭可选 BLAS/LAPACK 静态库构建，避免 O3 编译 lapack 数十分钟，并使 cmake --install 成功 |
| `cmake --install 在仅 configure 未 build 时因缺 libeigen_blas_static.a 失败` | `cmake --install build` | 在关闭 BLAS/LAPACK 的新 build 目录上执行安装，仅安装 include/eigen3 头文件与 CMake 包配置 |

## 验证安装
```bash
g++ -O2 -I"$COMPAT_STAGE/include/eigen3" /tmp/eigen_verify.cpp -o /tmp/eigen_verify && /tmp/eigen_verify
# 输出：Eigen 3.5.0 => 5 2 3
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产安装对应：rm -rf /usr/local/include/eigen3 /usr/local/share/eigen3 /usr/local/share/eigen3/cmake
```

## 来源
- 仓库：https://gitlab.com/libeigen/eigen（commit cc54e1f）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
