---
name: "install-wdl"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 WDL（Wide & Deep 模型，以开源实现 DeepCTR 落地）（pip 注册表直装（tensorflow-cpu + deepctr；WDL 为模型概念，DeepCTR 提供 deepctr.models.WDL 标准实现））。当用户要求安装/部署 WDL（Wide & Deep 模型，以开源实现 DeepCTR 落地） 时使用。"
---

# 安装 WDL（Wide & Deep 模型，以开源实现 DeepCTR 落地）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / tensorflow-cpu 2.21.0 / deepctr 0.9.4
- 上游仓库：https://github.com/shenweichen/DeepCTR（commit 1b5fe40e158d）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv pip install tensorflow-cpu deepctr
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-wdl-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" tensorflow-cpu deepctr
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import tensorflow as tf, deepctr; from deepctr.models import WDL; print(tf.__version__, deepctr.__version__)"
```

## 卸载方式
```bash
pip uninstall -y deepctr tensorflow-cpu
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/shenweichen/DeepCTR（commit 1b5fe40e158d）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
