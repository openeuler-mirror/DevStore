---
name: "install-oneflow"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 OneFlow（pip/uv-registry（oneflow 0.9.0 cp310 manylinux wheel + nvidia-cudnn-cu11））。当用户要求安装/部署 OneFlow 时使用。"
---

# 安装 OneFlow

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.10.22（uv 托管）, uv 0.13.6, oneflow 0.9.0
- 上游仓库：https://github.com/Oneflow-Inc/oneflow（commit 25c8978）

## 前置检查
```bash
uv --version   # 0.13.6
# 说明：oneflow 0.9.0 仅发布 cp37–cp310 wheel，Python 3.11 无 wheel，必须使用 3.10
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3.10 -m pip install oneflow==0.9.0 "numpy==1.26.4" nvidia-cudnn-cu11==8.9.6.50
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-oneflow-XXXX)"
uv venv --python 3.10 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" oneflow==0.9.0
uv pip install --python "$COMPAT_STAGE/venv/bin/python" nvidia-cudnn-cu11==8.9.6.50
uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy==1.26.4
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ImportError: libcudnn_cnn_infer.so.8: cannot open shared object file: No such file or directory` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" nvidia-cudnn-cu11` | oneflow 0.9.0 wheel 依赖系统 cuDNN 8，容器内无系统 CUDA；用 pip 版 cuDNN 提供 .so |
| `nvidia-cudnn-cu11 默认解析到 9.10.2.21（libcudnn.so.9），仍缺 libcudnn_cnn_infer.so.8` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" nvidia-cudnn-cu11==8.9.6.50` | oneflow 0.9.0 编译期绑定 cuDNN 8，必须固定 8.x 版本 |
| `oneflow.ErrorProto.check_failed_error: Unable to import Numpy array, try to upgrade Numpy version!` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy==1.26.4` | oneflow 0.9.0 的 numpy C-API 仅兼容 NumPy 1.x，默认安装的 NumPy 2.x 触发初始化失败 |

## 验证安装
```bash
cd /tmp && export LD_LIBRARY_PATH="$COMPAT_STAGE/venv/lib/python3.10/site-packages/nvidia/cudnn/lib:${LD_LIBRARY_PATH:-}" && \
  "$COMPAT_STAGE/venv/bin/python" -c "import oneflow; print('oneflow', oneflow.__version__)"
# 输出：oneflow 0.9.0
# 无 GPU 时会打印 'CUDA driver version is insufficient for CUDA runtime version' 警告，导入仍成功
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y oneflow
```

## 来源
- 仓库：https://github.com/Oneflow-Inc/oneflow（commit 25c8978）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
