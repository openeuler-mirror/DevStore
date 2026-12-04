---
name: "install-nmslib"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 NMSLIB（pip 注册表直装（nmslib 2.1.2 manylinux wheel，含 pybind11 扩展））。当用户要求安装/部署 NMSLIB 时使用。"
---

# 安装 NMSLIB

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（C++ 扩展以 wheel 形式提供）
- 上游仓库：https://github.com/nmslib/nmslib（commit 799c8c0b5fd3）

## 前置检查
```bash
python3 --version
uv --version
gcc --version | head -1
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv pip install nmslib
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-nmslib-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" nmslib
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import nmslib, numpy as np; d=np.random.rand(100,16).astype(np.float32); i=nmslib.init(method='hnsw', space='l2'); i.addDataPointBatch(d); i.createIndex(); print(nmslib.__version__, i.knnQuery(d[0], k=3)[0][:3])"
```

## 卸载方式
```bash
pip uninstall -y nmslib
rm -rf "$COMPAT_STAGE"
```

## 来源
- 仓库：https://github.com/nmslib/nmslib（commit 799c8c0b5fd3）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
