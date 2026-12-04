---
name: "install-tvm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 TVM（pip/uv-registry（apache-tvm 0.27.0.post1 manylinux wheel））。当用户要求安装/部署 TVM 时使用。"
---

# 安装 TVM

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6
- 上游仓库：https://github.com/apache/tvm（commit 1bc0ce8）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install apache-tvm==0.27.0.post1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-tvm-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" apache-tvm==0.27.0.post1
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import tvm; print('tvm', tvm.__version__)"
# 输出：tvm 0.27.0.post1
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y apache-tvm apache-tvm-ffi
```

## 来源
- 仓库：https://github.com/apache/tvm（commit 1bc0ce8）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
