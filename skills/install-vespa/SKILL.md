---
name: "install-vespa"
description: "在 openEuler 24.03 上安装 pyvespa（Vespa 向量/搜索平台 Python 客户端，pip 注册表安装）。当用户要求安装/接入 Vespa 时使用。"
---

# 安装 pyvespa（Vespa）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/vespa-engine/pyvespa（服务端 https://github.com/vespa-engine/vespa，Java，官方以容器镜像发布）
- 说明：已验证 pyvespa 1.2.10 客户端可安装；Vespa 服务端需 `docker run vespaengine/vespa`（本机无 docker 时仅能用 `Vespa()` 本地部署模式并需 Java/容器支持）。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system pyvespa
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install pyvespa
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import vespa; print('ok')"
# 输出：ok（pyvespa 1.2.10）
```

## 卸载方式
```bash
uv pip uninstall --system pyvespa
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
# 服务端容器卸载：docker rm -f vespa
```

## 来源
- 仓库：https://github.com/vespa-engine/pyvespa（PyPI pyvespa 1.2.10）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
