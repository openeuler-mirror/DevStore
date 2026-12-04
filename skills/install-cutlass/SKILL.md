---
name: "install-cutlass"
description: "在 openEuler 24.03 上安装 CUTLASS（pip 包 nvidia-cutlass）。当用户要求安装/部署 CUTLASS 时使用。"
---

# 安装 CUTLASS

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11（C++ 头文件 + cutlass_library 生成器）
- 上游仓库：https://github.com/NVIDIA/cutlass（注册表验证，未克隆源码）

## 前置检查
```bash
python3 --version
python3 -m venv --help >/dev/null && echo venv-ok
```

## 安装方式（已验证）
```bash
python3 -m venv /opt/cutlass-venv
/opt/cutlass-venv/bin/pip install nvidia-cutlass
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d "$WORK/stage-cutlass-XXXX")
> python3 -m venv "$STAGE"
> "$STAGE/bin/pip" install nvidia-cutlass
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
"$STAGE/bin/python" -c "import cutlass_library; print(cutlass_library.__file__)"
"$STAGE/bin/pip" show nvidia-cutlass   # Version: 4.2.0.0
```

## 卸载方式
```bash
rm -rf /opt/cutlass-venv
# 隔离验证产物：rm -rf "$COMPAT_STAGE"（已执行，目录不存在）
```

## 来源
- 仓库：https://github.com/NVIDIA/cutlass（注册表安装 nvidia-cutlass 4.2.0.0，未记录 commit）
- 验证环境：openEuler 24.03 / x86_64 / Python 3.11.6，2026-11-16
