---
name: "install-unsloth"
description: "在 openEuler 24.03 上安装 Unsloth（pip，unsloth）。当用户要求安装/部署 unsloth 高效微调库时使用。"
---

# 安装 Unsloth

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.14.1+cu130，unsloth / unsloth-zoo 2026.11.4，xformers 0.0.36
- 上游仓库：https://github.com/unslothai/unsloth（commit 45ba586）
- 硬件说明：本机无 GPU，unsloth 自动降级为 CPU 训练模式（"no GPU found, training on CPU"），可完成文本 LoRA/SFT 但速度慢

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
nvidia-smi            # 可选，GPU 加速训练
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/unsloth && source ~/.venvs/unsloth/bin/activate
pip install unsloth
# 指定 CUDA 版本示例: pip install unsloth  （PyPI 默认轮子已带 xformers/triton）
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-unsloth-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" unsloth
> ```
> 安装体积约 6.0GB。

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `git clone https://github.com/unslothai/unsloth.git` → `Failed to connect to github.com port 443` | `git clone --depth 1 https://gh-proxy.com/https://github.com/unslothai/unsloth.git "$CLONE"` | GitHub 直连不可达，改用 gh-proxy 镜像前缀（安装走 aliyun PyPI 正常） |

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import unsloth, importlib.metadata as m; print(m.version('unsloth'), m.version('unsloth-zoo')); from unsloth import FastLanguageModel; print('OK')"
```
实测输出：`unsloth 2026.11.4 unsloth_zoo 2026.11.4 torch 2.14.1+cu130`、`Unsloth ... no GPU found, training on CPU`、`FastLanguageModel OK`。

## 卸载方式
```bash
pip uninstall -y unsloth unsloth-zoo xformers    # 生产环境
rm -rf "$COMPAT_STAGE"                           # 隔离验证产物
```

## 来源
- 仓库：https://github.com/unslothai/unsloth（commit 45ba586，v2026.11.4）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
