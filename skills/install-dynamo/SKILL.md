---
name: "install-dynamo"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ai-dynamo（NVIDIA Dynamo）（uv/pip（PyPI ai-dynamo 1.6.2 + ai-dynamo-runtime））。当用户要求安装/部署 ai-dynamo（NVIDIA Dynamo） 时使用。"
---

# 安装 ai-dynamo（NVIDIA Dynamo）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；ai-dynamo 1.6.2；ai-dynamo-runtime 1.6.2
- 上游仓库：https://github.com/ai-dynamo/dynamo（commit 40a014d）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install ai-dynamo
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install --no-cache ai-dynamo
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import dynamo; import importlib.metadata as m; print('OK ai-dynamo', m.version('ai-dynamo'), 'runtime', m.version('ai-dynamo-runtime'))"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y ai-dynamo ai-dynamo-runtime
```

## 来源
- 仓库：https://github.com/ai-dynamo/dynamo（commit 40a014d）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
