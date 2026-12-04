---
name: "install-paddlepaddle"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 PaddlePaddle（pip/uv-registry（paddlepaddle 3.3.1 CPU manylinux wheel））。当用户要求安装/部署 PaddlePaddle 时使用。"
---

# 安装 PaddlePaddle

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6
- 上游仓库：https://github.com/PaddlePaddle/Paddle（commit 10a9990）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install paddlepaddle==3.3.1
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-paddlepaddle-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" paddlepaddle==3.3.1
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'setuptools'（paddle.utils.cpp_extension 导入时）` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" setuptools` | uv venv 默认不安装 setuptools，而 paddle 的 cpp_extension 在 import 阶段直接 import setuptools；补装后 import paddle 成功 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import paddle; print('paddle', paddle.__version__)"
# 输出：paddle 3.3.1
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y paddlepaddle
```

## 来源
- 仓库：https://github.com/PaddlePaddle/Paddle（commit 10a9990）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
