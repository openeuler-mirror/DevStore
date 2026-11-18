---
name: "install-deepspeed"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 DeepSpeed（pip/uv（PyPI 注册表 wheel））。当用户要求安装/部署 DeepSpeed 时使用。"
---

# 安装 DeepSpeed

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11（PyPI torch 2.15.0+cpu 依赖自动解析）
- 上游仓库：https://github.com/deepspeedai/DeepSpeed（commit e35282b）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version        # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv /opt/deepspeed/venv
uv pip install --python /opt/deepspeed/venv/bin/python deepspeed
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d $WORK/stage-deepspeed-XXXX)
uv venv "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" \
  --find-links https://mirrors.aliyun.com/pytorch-wheels/cpu/ deepspeed
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && /opt/deepspeed/venv/bin/python -c "import deepspeed; print(deepspeed.__version__)"
```

## 卸载方式
```bash
rm -rf /opt/deepspeed
```

## 来源
- 仓库：https://github.com/deepspeedai/DeepSpeed（commit e35282b）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
