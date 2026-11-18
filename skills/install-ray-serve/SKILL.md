---
name: "install-ray-serve"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Ray Serve（ray[serve]）（uv/pip（PyPI ray[serve] 2.60.0））。当用户要求安装/部署 Ray Serve（ray[serve]） 时使用。"
---

# 安装 Ray Serve（ray[serve]）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；ray 2.60.0（serve 扩展）
- 上游仓库：https://github.com/ray-project/ray（commit c21f70a）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install "ray[serve]"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache "ray[serve]"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "import ray, ray.serve; print('ray', ray.__version__); ray.init(num_cpus=1, include_dashboard=False, log_to_driver=False); print('OK cluster', ray.cluster_resources().get('CPU')); ray.shutdown()"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y ray
```

## 来源
- 仓库：https://github.com/ray-project/ray（commit c21f70a）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
