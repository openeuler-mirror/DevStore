---
name: "install-dnn"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 DNN 加速库（以 oneDNN 为代表性开源实现）（源码 CMake 构建（DNNL_LIBRARY_TYPE=SHARED，安装到独立 stage 前缀））。当用户要求安装/部署 DNN 加速库（以 oneDNN 为代表性开源实现） 时使用。"
---

# 安装 DNN 加速库（以 oneDNN 为代表性开源实现）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：C/C++（CMake 3.31.12 / gcc 12.3.1 / libdnnl 3.15.0），可选 Python 绑定经 torch 复用
- 上游仓库：https://github.com/uxlfoundation/oneDNN（commit ddb5cf3330a7）

## 前置检查
```bash
cmake --version | head -1
gcc --version | head -1
nproc
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone https://github.com/uxlfoundation/oneDNN.git
cd oneDNN && cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DDNNL_BUILD_TESTS=OFF -DDNNL_LIBRARY_TYPE=SHARED && cmake --build build -j$(nproc) --target install
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-onednn-XXXX")
git clone --depth 1 https://gh-proxy.com/https://github.com/uxlfoundation/oneDNN.git "$COMPAT_STAGE/src"
cmake -S "$COMPAT_STAGE/src" -B "$COMPAT_STAGE/build" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE/install" -DDNNL_BUILD_TESTS=OFF -DDNNL_BUILD_EXAMPLES=OFF -DDNNL_LIBRARY_TYPE=SHARED
cmake --build "$COMPAT_STAGE/build" -j6 --target install
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
g++ -O2 -I "$COMPAT_STAGE/install/include" dnn_test.cpp -L "$COMPAT_STAGE/install/lib64" -ldnnl -o "$COMPAT_STAGE/dnn_test" && LD_LIBRARY_PATH="$COMPAT_STAGE/install/lib64" "$COMPAT_STAGE/dnn_test"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE" /usr/local/lib/libdnnl* /usr/local/include/dnnl.h
```

## 来源
- 仓库：https://github.com/uxlfoundation/oneDNN（commit ddb5cf3330a7）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
