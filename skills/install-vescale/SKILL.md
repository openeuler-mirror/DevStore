---
name: "install-vescale"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 veScale（python-uv（PyPI vescale wheel；该版本元数据缺失运行依赖，需手工补齐））。当用户要求安装/部署 veScale 时使用。"
---

# 安装 veScale

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（vescale 0.0.1 + torch 2.15.0+cpu）
- 上游仓库：https://github.com/volcengine/veScale（commit d9a2957b9464）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv venv ~/.venvs/vescale --python 3.11
uv pip install --python ~/.venvs/vescale/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/vescale/bin/python vescale numpy grpcio protobuf mmh3 optree transformers
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-vescale-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --no-index --find-links "$WORK/b4-wheels" -q -p "$COMPAT_STAGE/venv/bin/python" torch
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" vescale
uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" numpy grpcio protobuf mmh3 optree transformers
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'numpy'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" numpy` | vescale 0.0.1 wheel 的 requires_dist 为空，checkpoint 子模块却直接 import numpy |
| `ModuleNotFoundError: No module named 'grpc'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" grpcio` | mem_server 依赖 gRPC，未在元数据中声明 |
| `ModuleNotFoundError: No module named 'google'（protobuf 生成代码）` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" protobuf` | gRPC 生成模块 mem_file_service_pb2 需要 protobuf 运行时 |
| `ModuleNotFoundError: No module named 'mmh3'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" mmh3 optree transformers` | checkpoint planner 依赖 mmh3，另有 optree/transformers 未声明；一次性补齐 wheel 中扫描出的缺失第三方模块 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import vescale, torch; print('vescale', getattr(vescale,'__version__','0.0.1'), 'torch', torch.__version__); print([n for n in dir(vescale) if not n.startswith('_')][:10])"
```

## 卸载方式
```bash
rm -rf ~/.venvs/vescale   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall vescale
```

## 来源
- 仓库：https://github.com/volcengine/veScale（commit d9a2957b9464）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
