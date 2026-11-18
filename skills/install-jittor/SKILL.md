---
name: "install-jittor"
description: "在 openEuler 24.03 上安装 Jittor（python/pip）。当用户要求安装/部署 Jittor 深度学习框架时使用。"
---

# 安装 Jittor

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，g++ 12.3.1（Jittor 首次导入时 JIT 编译，需要 C++ 编译器）
- 上游仓库：https://github.com/Jittor/jittor（commit ab31f57）

## 前置检查
```bash
python3 --version
g++ --version
# 缺失时用 sudo dnf install -y python3 python3-pip gcc-c++ 补齐
```

## 安装方式（已验证）
```bash
pip install jittor==1.3.11.0
# 首次导入会在 ~/.cache/jittor 下 JIT 编译 jittor_core（约 2 分钟）
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install jittor
> ```

## 兼容性修复记录
无（首次安装即成功；首次导入自动编译 CPU 内核）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import jittor as jt; print(jt.__version__)"
# 输出：1.3.11.0，示例在 CPU 上通过
```

## 卸载方式
```bash
pip uninstall -y jittor
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理；JIT 缓存可删 ~/.cache/jittor
```

## 来源
- 仓库：https://github.com/Jittor/jittor（commit ab31f57）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64，2026-11-16
