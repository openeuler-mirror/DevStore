---
name: "install-tfx"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 TFX（pip/uv-registry（tfx 1.15.0 wheel））。当用户要求安装/部署 TFX 时使用。"
---

# 安装 TFX

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6, TensorFlow 2.15.1
- 上游仓库：https://github.com/tensorflow/tfx（commit d0064e2）

## 前置检查
```bash
python3 --version   # 3.11.6
ldd --version | head -1   # glibc 2.38（tfx>=1.17 的 ml-metadata 依赖 manylinux_2_39，无法安装）
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
pip install tfx==1.15.0
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-tfx-XXXX)"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" tfx==1.15.0
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ml-metadata==1.21.0 has no wheels with a matching platform tag (e.g. manylinux_2_38_x86_64)；只提供 manylinux_2_39` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" tfx==1.15.0` | openEuler 24.03 为 glibc 2.38，tfx 1.21/1.17 依赖的 ml-metadata、tensorflow-data-validation 仅发布 manylinux_2_39 wheel；降到仍提供 manylinux2014 wheel 的 tfx 1.15.0 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import tfx, tensorflow as tf; print('tfx', tfx.__version__, 'tf', tf.__version__)"
# 输出：tfx 1.15.0 tf 2.15.1
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境对应：pip uninstall -y tfx
```

## 来源
- 仓库：https://github.com/tensorflow/tfx（commit d0064e2）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
