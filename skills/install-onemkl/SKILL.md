---
name: "install-onemkl"
description: "在 openEuler 上安装 Intel oneMKL（pip 运行库）。当用户要求安装/部署 oneMKL 时使用。"
---

# 安装 OneMKL（oneMKL）

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6（本包是运行库，无 Python 模块）
- 上游仓库：https://github.com/oneapi-src/oneMKL（commit HEAD）

## 前置检查
```bash
python3 --version
```

## 安装方式（已验证）
```bash
pip install mkl==2026.2.1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" mkl
> ```

`mkl` pip 包只提供 oneMKL 动态库（`libmkl_rt.so.3` 等），不提供可 `import mkl` 的
Python 模块；验证方式为 ctypes 加载运行库并读取版本串。

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && LD_LIBRARY_PATH="$COMPAT_STAGE/venv/lib" "$COMPAT_STAGE/venv/bin/python" -c \
"import ctypes;l=ctypes.CDLL('libmkl_rt.so.3');b=ctypes.create_string_buffer(200);l.mkl_get_version_string(b,200);print(b.value.decode())"
```

## 卸载方式
```bash
pip uninstall -y mkl tbb tcmlib umf
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/oneapi-src/oneMKL
- 验证环境：openEuler 24.03 (LTS) / x86_64（AMD Ryzen 7 7735H），2026-11-16
