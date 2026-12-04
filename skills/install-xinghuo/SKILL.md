---
name: "install-xinghuo"
description: "在 openEuler 24.03 上安装 sparkdesk-api（讯飞星火大模型 API SDK，pip 注册表安装）。当用户要求接入星火大模型时使用。"
---

# 安装 sparkdesk-api（讯飞星火大模型）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：无官方开源仓库（讯飞星火为闭源云服务，模型不可本地部署）
- 说明：本 SKILL 验证的是社区 Python API SDK（PyPI sparkdesk-api 1.5.0）；实际调用需讯飞开放平台 app_id/api_key/api_secret，联网访问云端服务。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system sparkdesk-api
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install sparkdesk-api
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import sparkdesk_api; print('ok')"
# 输出：ok（sparkdesk-api 1.5.0）
```

## 卸载方式
```bash
uv pip uninstall --system sparkdesk-api
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：无（闭源云服务；PyPI sparkdesk-api 1.5.0）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
