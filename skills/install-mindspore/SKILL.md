---
name: "install-mindspore"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 MindSpore（pip/uv-registry（mindspore 2.11.0 CPU manylinux wheel））。当用户要求安装/部署 MindSpore 时使用。"
---

# 安装 MindSpore

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6
- 上游仓库：https://github.com/mindspore-ai/mindspore（commit 1687357）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install mindspore==2.11.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-mindspore-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" mindspore==2.11.0
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import mindspore; print('mindspore', mindspore.__version__)"
# 输出：mindspore 2.11.0
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y mindspore
```

## 来源
- 仓库：https://github.com/mindspore-ai/mindspore（commit 1687357）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
