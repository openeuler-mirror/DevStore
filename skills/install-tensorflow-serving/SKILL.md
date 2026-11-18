---
name: "install-tensorflow-serving"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 TensorFlow Serving（Python 客户端 API）（pip 注册表直装（tensorflow-serving-api 2.21.0 + tensorflow-cpu；服务端二进制走官方 apt/docker，源码 bazel 构建不在本验证范围））。当用户要求安装/部署 TensorFlow Serving（Python 客户端 API） 时使用。"
---

# 安装 TensorFlow Serving（Python 客户端 API）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6 / tensorflow-cpu 2.21.0 / grpcio 1.85.1
- 上游仓库：https://github.com/tensorflow/serving（commit 41f612f2f8d8）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv pip install tensorflow-cpu tensorflow-serving-api
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-tensorflow-serving-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" tensorflow-cpu tensorflow-serving-api
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import grpc; from tensorflow_serving.apis import predict_pb2, prediction_service_pb2_grpc, model_pb2; req=predict_pb2.PredictRequest(model_spec=model_pb2.ModelSpec(name='demo')); print(grpc.__version__, prediction_service_pb2_grpc.PredictionServiceStub, req.model_spec.name)"
```

## 卸载方式
```bash
pip uninstall -y tensorflow-serving-api tensorflow-cpu
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/tensorflow/serving（commit 41f612f2f8d8）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
