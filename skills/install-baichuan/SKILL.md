---
name: "install-baichuan"
description: "在 openEuler 24.03 上安装 baichuan（百川大模型 API Python SDK，pip 注册表安装）。当用户要求安装/接入百川大模型时使用。"
---

# 安装 baichuan（百川大模型 API SDK）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/imyizhang/baichuan（当前不可访问，注册表验证 PyPI baichuan 0.0.1）
- 说明：百川模型权重仓库（baichuan-inc/Baichuan2）只提供权重与示例代码，无可安装包；本 SKILL 验证的是百川 API 客户端 SDK。权重推理需 GPU，需另行从 HuggingFace/ModelScope 下载。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system baichuan
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install baichuan
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import baichuan; print('ok')"
# 输出：ok（baichuan 0.0.1）
```

## 卸载方式
```bash
uv pip uninstall --system baichuan
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/imyizhang/baichuan（注册表 PyPI baichuan 0.0.1）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
