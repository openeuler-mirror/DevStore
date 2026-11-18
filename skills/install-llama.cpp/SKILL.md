---
name: "install-llama.cpp"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 llama.cpp（源码 CMake 构建（C/C++））。当用户要求安装/部署 llama.cpp 时使用。"
---

# 安装 llama.cpp

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：GCC 12.3.1 / CMake 3.31.12 / glibc x86_64
- 上游仓库：https://github.com/ggml-org/llama.cpp（commit a946eb5）
- 备注：CMake 构建耗时约 5.5 分钟（6 核），构建产物 36MB；-DLLAMA_CURL=OFF 避免 curl 依赖

## 前置检查
```bash
cmake --version
gcc --version
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DLLAMA_CURL=OFF -DCMAKE_INSTALL_PREFIX="$HOME/.local" && cmake --build build -j"$(nproc)" && cmake --install build
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> cd <repo> && cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DLLAMA_CURL=OFF -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" && cmake --build build -j"$(nproc)" && cmake --install build
> ```

## 兼容性修复记录
<!-- 无修复时写"无"；有修复时用表格 -->
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| error while loading shared libraries: libllama-cli-impl.so | `export LD_LIBRARY_PATH="$COMPAT_STAGE/lib:$COMPAT_STAGE/lib64:$LD_LIBRARY_PATH"` | CMake 安装的共享库位于前缀 lib/lib64，未写入默认加载路径，运行前需注入 |

## 验证安装
```bash
export LD_LIBRARY_PATH="$HOME/.local/lib:$HOME/.local/lib64:$LD_LIBRARY_PATH"
"$HOME/.local/bin/llama-cli" --version   # 实测输出 version: 1.0.0-dev (build 1, commit a946eb5)
```

## 卸载方式
```bash
cd <repo> && rm -rf build && rm -rf "$HOME/.local"/bin/llama* "$HOME/.local"/lib/libllama* "$HOME/.local"/lib/libggml* "$HOME/.local"/include/llama.h
```

## 来源
- 仓库：https://github.com/ggml-org/llama.cpp（commit a946eb5）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
