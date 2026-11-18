---
name: "install-dlrover"
description: "在 openEuler 24.03 上安装 dlrover（python/pip）。当用户要求安装/部署 DLrover 分布式训练框架时使用。"
---

# 安装 dlrover

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6
- 上游仓库：https://github.com/intelligent-machine-learning/dlrover（commit 4cdbdb3）

## 前置检查
```bash
python3 --version
# 缺失时用 sudo dnf install -y python3 python3-pip 补齐
```

## 安装方式（已验证）
```bash
pip install dlrover==0.6.1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install dlrover
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import dlrover; print('ok')"
```

## 卸载方式
```bash
pip uninstall -y dlrover
# 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/intelligent-machine-learning/dlrover（commit 4cdbdb3）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64，2026-11-16
