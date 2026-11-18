---
name: "install-oneccl"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 oneAPI Collective Communications Library (oneCCL)（c-cmake（源码构建 CPU-only libccl + ccl_legacy_cpu 插件））。当用户要求安装/部署 oneAPI Collective Communications Library (oneCCL) 时使用。"
---

# 安装 oneAPI Collective Communications Library (oneCCL)

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：C++17 / gcc 12.3.1 / CMake 3.31.12（oneCCL 2022.2.0 CPU-only 构建）
- 上游仓库：https://github.com/uxlfoundation/oneCCL（commit 51ce63980991）

## 前置检查
```bash
cmake --version
g++ --version | head -1
git --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/uxlfoundation/oneCCL.git
cd oneCCL && git submodule update --init --recursive --depth 1
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DONECCL_BUILD_CPU_PLUGIN=ON -DONECCL_BUILD_TESTS=OFF -DONECCL_LIBCCL_BUILD_FT=OFF -DONECCL_LIBCCL_BUILD_EXAMPLES=OFF -DONECCL_LIBCCL_BUILD_REG_TESTS=OFF -DONECCL_ENABLE_ITT=OFF -DONECCL_TEST_USE_MPI=OFF
cmake --build build -j4
cmake --install build
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-oneccl-XXXX")
cmake -S oneCCL -B oneCCL/build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" -DONECCL_BUILD_CPU_PLUGIN=ON -DONECCL_BUILD_TESTS=OFF -DONECCL_LIBCCL_BUILD_FT=OFF -DONECCL_LIBCCL_BUILD_EXAMPLES=OFF -DONECCL_LIBCCL_BUILD_REG_TESTS=OFF -DONECCL_ENABLE_ITT=OFF -DONECCL_TEST_USE_MPI=OFF
cmake --build oneCCL/build -j4
cmake --install oneCCL/build
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `CMake Error at deps/CMakeLists.txt: Missing files for git submodule 'googletest'` | `git submodule update --init --recursive --depth 1` | oneCCL 依赖 deps/{googletest,benchmark,ittapi} 子模块，--depth 1 克隆不会自动拉取 |
| `CMake Error at examples/cpu/CMakeLists.txt:11 (find_package): Could NOT find MPI (missing: MPI_CXX_FOUND)` | `cmake ... -DONECCL_TEST_USE_MPI=OFF -DONECCL_LIBCCL_BUILD_EXAMPLES=OFF` | 默认 ONECCL_TEST_USE_MPI=ON 会编译 MPI 示例并要求 MPI C++ 编译器；CPU 库本身不依赖 MPI，关闭后用 g++ 即可构建 |

## 验证安装
```bash
cd /tmp && printf '#include <cstdio>\n#include "ccl.h"\nint main(){int v=0; onecclResult_t r=onecclGetVersion(&v); std::printf("rc=%%d version=%%d\\n",(int)r,v); return r==0?0:1;}\n' > ccl_smoke.cpp
g++ -std=c++17 ccl_smoke.cpp -I"$COMPAT_STAGE/include" -I"$COMPAT_STAGE/include/oneapi" -L"$COMPAT_STAGE/lib" -lccl -Wl,-rpath,"$COMPAT_STAGE/lib" -o ccl_smoke
./ccl_smoke
PKG_CONFIG_PATH="$COMPAT_STAGE/lib/pkgconfig" pkg-config --modversion ccl_cpu
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"   # 隔离安装前缀；克隆目录同样删除
```

## 来源
- 仓库：https://github.com/uxlfoundation/oneCCL（commit 51ce63980991）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
