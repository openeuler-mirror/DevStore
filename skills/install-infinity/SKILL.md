---
name: "install-infinity"
description: "在 openEuler 24.03 上安装 Infinity 推理服务（pip/uv，infinity-emb）。当用户要求安装/部署 infinity、infinity-emb 嵌入推理服务时使用。"
---

# 安装 infinity（infinity-emb）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6（要求 >=3.11,<3.14），uv 0.13.6
- 上游仓库：https://github.com/michaelfeil/infinity（commit f25b808）
- 说明：文档中"infinity"指 embedding/rerank 推理服务 michaelfeil/infinity，不是 PyPI 上的同名 `infinity` 工具库

## 前置检查
```bash
python3 --version      # 需要 3.11 ~ 3.13
uv --version           # 缺失时: python3 -m pip install uv
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/infinity && source ~/.venvs/infinity/bin/activate
pip install "infinity-emb[all]" requests
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-infinity-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" "infinity-emb[all]" requests
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| 仅装 `infinity-emb` 基础包后 `import infinity_emb` 报 `ModuleNotFoundError: No module named 'requests'`（`infinity_emb/transformer/quantization/interface.py`） | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" "infinity-emb[all]" requests` | 上游把运行时被 import 的 `requests` 只列为 test 依赖（打包缺失）；同时基础包不含 torch/transformers，引擎无法导入，需装 `[all]` extras（本次安装约 6GB，含 torch 2.15.0+cu132） |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import infinity_emb, importlib.metadata as m; print(m.version('infinity-emb')); from infinity_emb import AsyncEmbeddingEngine, AsyncEngineArray; print('ok')"
"$COMPAT_STAGE/venv/bin/infinity_emb" --help    # 显示 v1/v2 子命令
```
实测输出：`0.0.80` + `engine import OK`。

## 卸载方式
```bash
pip uninstall -y infinity-emb      # 生产环境（venv 内）
rm -rf "$COMPAT_STAGE"             # 隔离验证产物
```

## 来源
- 仓库：https://github.com/michaelfeil/infinity（commit f25b808，v0.0.80）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
