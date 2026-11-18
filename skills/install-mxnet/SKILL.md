---
name: "install-mxnet"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 MXNet（python (pip/uv 注册表安装)）。当用户要求安装/部署 MXNet 时使用。"
---

# 安装 MXNet

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6
- 上游仓库：https://github.com/apache/incubator-mxnet（commit b84609d）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y python3-pip 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv /opt/mxnet-venv && /opt/mxnet-venv/bin/pip install "mxnet==1.9.1" "numpy==1.23.5"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv" && uv pip install --python "$COMPAT_STAGE/venv/bin/python" mxnet "numpy==1.23.5"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `AttributeError: module 'numpy' has no attribute 'bool'`（mxnet 源码 `onp.bool`） | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy==1.23.5` | mxnet 1.9.1 使用 numpy 1.20 起废弃的 `np.bool` 别名，numpy 1.24+ 已移除，需降级到 1.23.x |

## 验证安装
```bash
cd /tmp && /opt/mxnet-venv/bin/python -c "import mxnet as mx; print(mx.__version__); print(mx.nd.ones((2,3)).asnumpy().sum())"
```
实测输出：`1.9.1` 与 `6.0`（在隔离 venv 中执行，避免源码目录遮蔽）。

## 卸载方式
```bash
rm -rf /opt/mxnet-venv  # 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/apache/incubator-mxnet（commit b84609d）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
