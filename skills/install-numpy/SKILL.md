---
name: "install-numpy"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Numpy（pip-registry）。当用户要求安装/部署 Numpy 时使用。"
---

# 安装 Numpy

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11
- 上游仓库：https://github.com/numpy/numpy（commit registry）

## 前置检查
```bash
python3 --version
# 缺失时用 sudo dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m pip install -i https://mirrors.aliyun.com/pypi/simple/ numpy
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-numpy-XXXX"); uv venv "$COMPAT_STAGE/venv" && uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import numpy; print(numpy.__version__)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/numpy/numpy（commit registry）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
