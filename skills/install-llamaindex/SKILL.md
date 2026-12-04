---
name: "install-llamaindex"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 llamaindex（python (pip/uv 注册表安装)）。当用户要求安装/部署 llamaindex 时使用。"
---

# 安装 llamaindex

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6
- 上游仓库：https://github.com/run-llama/llama_index（commit 99d7433）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv /opt/llamaindex-venv && /opt/llamaindex-venv/bin/pip install llama-index
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv" && uv pip install --python "$COMPAT_STAGE/venv/bin/python" llama-index
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && python3 -c "import llama_index"  # 在隔离 venv 中执行
```

## 卸载方式
```bash
rm -rf /opt/llamaindex-venv  # 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/run-llama/llama_index（commit 99d7433）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
