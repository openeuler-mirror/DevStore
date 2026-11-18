---
name: "install-chatglm"
description: "在 openEuler 24.03 上安装 chatglm-cpp（ChatGLM 系列模型 C++ 推理库，pip 源码编译安装）。当用户要求安装/部署 ChatGLM 时使用。"
---

# 安装 chatglm-cpp（ChatGLM）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，gcc 12.3.1，cmake 3.31.12
- 上游仓库：https://github.com/THUDM/ChatGLM3（commit 732294f，仅含模型说明与示例，无可安装包）；实测安装的是 PyPI chatglm-cpp 0.4.2（C++/pybind11 实现）
- 说明：ChatGLM 权重需从 HuggingFace/ModelScope 下载；本 SKILL 验证推理库可安装，CPU 可运行量化模型。

## 前置检查
```bash
python3 --version && uv --version && cmake --version && g++ --version
# 缺失时安装：dnf install -y python3 python3-pip gcc-c++ cmake
```

## 安装方式（已验证）
```bash
CMAKE_ARGS="-DCMAKE_POLICY_VERSION_MINIMUM=3.5" uv pip install --system chatglm-cpp
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" CMAKE_ARGS="-DCMAKE_POLICY_VERSION_MINIMUM=3.5" uv pip install chatglm-cpp
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `CMake Error at third_party/sentencepiece/CMakeLists.txt:15 (cmake_minimum_required): Compatibility with CMake < 3.5 has been removed` | `CMAKE_ARGS="-DCMAKE_POLICY_VERSION_MINIMUM=3.5" uv pip install chatglm-cpp` | cmake 3.31 移除了对 <3.5 的兼容，通过 CMAKE_ARGS 传入策略最低版本，重新编译成功 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import chatglm_cpp; print('ok')"
# 输出：ok（chatglm-cpp 0.4.2，编译耗时约 3.5 分钟）
```

## 卸载方式
```bash
uv pip uninstall --system chatglm-cpp
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/THUDM/ChatGLM3（commit 732294f）；安装包 PyPI chatglm-cpp 0.4.2
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
