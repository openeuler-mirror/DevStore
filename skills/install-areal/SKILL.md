---
name: "install-areal"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 AReaL（源码（uv_build 后端 editable 安装；CPU 验证：排除 vllm/sglang/flash-attn/flashinfer 等 CUDA 专属依赖））。当用户要求安装/部署 AReaL 时使用。"
---

# 安装 AReaL

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / torch 2.15.0+cpu / areal 2.1.1
- 上游仓库：https://github.com/areal-project/AReaL（commit 7fb167a30e04）

## 前置检查
```bash
python3 --version
uv --version
git --version
nvidia-smi  # 训练/rollout 需 CUDA 12 GPU
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
git clone https://github.com/areal-project/AReaL.git
pip install --no-deps -e AReaL
python -c "import tomllib;d=tomllib.load(open('AReaL/pyproject.toml','rb'));open('reqs.txt','w').write('\n'.join(x for x in d['project']['dependencies'] if not any(k in x.lower() for k in ('flash','vllm','sglang','nvidia','triton','xformers','deepspeed')))+'\n')"
pip install -r reqs.txt
pip install torchdata
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-areal-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torch --index-url https://download.pytorch.org/whl/cpu
git clone --depth 1 https://gh-proxy.com/https://github.com/areal-project/AReaL.git "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" --no-deps -e "$COMPAT_STAGE/src"
python3 -c "import tomllib,sys;d=tomllib.load(open(sys.argv[1]+'/pyproject.toml','rb'));sk=('flash','vllm','sglang','nvidia','triton','xformers','deepspeed');open(sys.argv[1]+'/reqs.txt','w').write('\n'.join(x for x in d['project']['dependencies'] if not any(k in x.lower() for k in sk))+'\n')" "$COMPAT_STAGE/src"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" -r "$COMPAT_STAGE/src/reqs.txt"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" torchdata
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'aiohttp'（areal/infra/workflow_context.py）` | `uv pip install -r reqs.txt（由 pyproject dependencies 过滤 GPU 包生成）` | --no-deps 只装本体，AReaL 依赖全部声明在 pyproject；GPU 专属包在无 GPU 机器上装不上，需过滤 |
| `Failed to extract archive: dashscope-2.1.0 ... No such file or directory (uv cache I/O)` | `UV_NO_CACHE=1 uv pip install -r reqs.txt` | uv 缓存目录并行写入时解包失败，关闭缓存直接落盘可绕过 |
| `ModuleNotFoundError: No module named 'torchdata'（rollout_controller 的 StatefulDataLoader）` | `uv pip install torchdata` | 按名字含 'torch' 过滤时误删了 torchdata，它是 CPU 可用的必需依赖 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import areal, torch, areal.infra; print(areal.__version__, torch.__version__)"
```

## 卸载方式
```bash
pip uninstall -y areal
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/areal-project/AReaL（commit 7fb167a30e04）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
