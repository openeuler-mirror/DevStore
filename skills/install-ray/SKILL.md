---
name: "install-ray"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Ray（pip 注册表直装（官方 manylinux wheel，Python 3.11））。当用户要求安装/部署 Ray 时使用。"
---

# 安装 Ray

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6
- 上游仓库：https://github.com/ray-project/ray（commit 2fb465091645）

## 前置检查
```bash
python3 --version
uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
uv pip install ray
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-ray-XXXX")
uv venv "$COMPAT_STAGE/venv" -p 3.11
uv pip install --python "$COMPAT_STAGE/venv/bin/python" ray
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import ray; ray.init(num_cpus=1, include_dashboard=False, log_to_driver=False); print(ray.__version__, ray.get(ray.put(42))); ray.shutdown()"
```

## 卸载方式
```bash
pip uninstall -y ray
rm -rf "$COMPAT_STAGE" /tmp/ray ~/.ray
```

## 来源
- 仓库：https://github.com/ray-project/ray（commit 2fb465091645）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
