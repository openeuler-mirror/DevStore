---
name: "install-sglang"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 SGLang（pip/uv-registry（sglang 0.5.23 wheel，依赖含 CUDA 组件））。当用户要求安装/部署 SGLang 时使用。"
---

# 安装 SGLang

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6
- 上游仓库：https://github.com/sgl-project/sglang（commit f534dba）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
nvidia-smi           # 推理运行时必需；本机无 GPU，仅验证安装/导入
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install sglang==0.5.23
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-sglang-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" sglang==0.5.23
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import sglang; print('sglang', sglang.__version__)"
# 输出：sglang 0.5.23（CPU 机器可安装/导入；启动服务需 NVIDIA CUDA GPU）
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y sglang sglang-router
```

## 来源
- 仓库：https://github.com/sgl-project/sglang（commit f534dba）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
