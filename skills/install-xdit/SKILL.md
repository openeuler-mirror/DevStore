---
name: "install-xdit"
description: "在 openEuler 24.03 上安装 xDiT（pip，xfuser）。当用户要求安装/部署 xDiT / xFuser 扩散 Transformer 并行推理引擎时使用。"
---

# 安装 xDiT（xfuser）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，安装后 torch 2.15.0+cu132
- 上游仓库：https://github.com/xdit-project/xDiT（commit 49af323，xfuser 0.8.0）
- 硬件说明：本机无 GPU，仅验证安装与配置模块导入；多卡并行推理需 NVIDIA/AMD GPU 与对应通信库
- 网络说明：GitHub 直连被 reset，克隆需走 `https://gh-proxy.com/` 前缀

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
nvidia-smi            # 可选
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/xdit && source ~/.venvs/xdit/bin/activate
pip install xfuser==0.8.0
# 可选（消除 torchvision 缺失告警，CLIP/Siglip 图像处理器走默认后端需要）:
pip install torchvision
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-xdit-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" xfuser==0.8.0
> ```
> 安装体积约 5.5GB（torch/diffusers/transformers/yunchang/distvae 等）。

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `git clone https://github.com/xdit-project/xDiT.git` → `Recv failure: Connection reset by peer` | `git clone --depth 1 https://gh-proxy.com/https://github.com/xdit-project/xDiT.git "$CLONE"` | GitHub 直连被重置，改用 gh-proxy 镜像前缀获取源码（仅影响源码获取，包安装走 aliyun PyPI 镜像正常） |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import xfuser, importlib.metadata as m; print(m.version('xfuser')); from xfuser import xFuserArgs; from xfuser.config import EngineConfig; print('OK')"
```
实测输出：`xfuser 0.8.0 torch 2.15.0+cu132` + `xfuser config import OK`。
注：会打印 `torchao` 缺失（FSDP2 patch 跳过）与 torchvision 缺失告警，均不影响安装成功。

## 卸载方式
```bash
pip uninstall -y xfuser            # 生产环境
rm -rf "$COMPAT_STAGE"             # 隔离验证产物
```

## 来源
- 仓库：https://github.com/xdit-project/xDiT（commit 49af323）
- PyPI：https://pypi.org/project/xfuser/0.8.0/
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
