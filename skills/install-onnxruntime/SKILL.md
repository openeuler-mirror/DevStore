---
name: "install-onnxruntime"
description: "在 openEuler 24.03 上安装 ONNX Runtime（pip，onnxruntime wheel）。当用户要求安装/部署 onnxruntime、onnxruntime CPU 推理运行时使用。"
---

# 安装 ONNX Runtime

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/microsoft/onnxruntime（commit 14a22c4）
- 说明：采用官方预编译 wheel（onnxruntime 1.32.0）；源码构建需完整 C++ 工具链 + cmake，耗时 30 分钟以上，本项目验证以注册表安装为准

## 前置检查
```bash
python3 --version
uv --version        # 缺失时: python3 -m pip install uv
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/ort && source ~/.venvs/ort/bin/activate
pip install onnxruntime onnx
# GPU 场景改为: pip install onnxruntime-gpu（需匹配 CUDA 12/13 驱动）
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-onnxruntime-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> uv pip install --python "$COMPAT_STAGE/venv/bin/python" onnxruntime onnx
> ```

## 兼容性修复记录
无（首次安装即成功）。`onnx` 仅用于验证阶段构造测试模型，非运行时必需。

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import onnxruntime as ort; print(ort.__version__, ort.get_available_providers())"
# 实测: 1.32.0 ['AzureExecutionProvider', 'CPUExecutionProvider']
```
实测用 `onnx.helper` 构造 2x2 MatMul 模型并 `InferenceSession(..., providers=['CPUExecutionProvider'])` 推理，
输出 `[[1.0, 2.0], [3.0, 4.0]]`（与预期一致）。

## 卸载方式
```bash
pip uninstall -y onnxruntime onnx     # 生产环境
rm -rf "$COMPAT_STAGE"                # 隔离验证产物
```

## 来源
- 仓库：https://github.com/microsoft/onnxruntime（commit 14a22c4）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
