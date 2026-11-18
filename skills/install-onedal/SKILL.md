---
name: "install-onedal"
description: "在 openEuler 24.03 上安装 oneDAL（pip/系统预装）。当用户要求安装/部署 oneDAL 时使用。"
---

# 安装 oneDAL

## 适用环境
- 操作系统：openEuler 24.03 (LTS) / x86_64
- 语言/运行时：Python 3.11.6
- Python 模块：`onedal`
- 上游仓库：https://github.com/oneapi-src/oneDAL

## 前置检查
```bash
python3 --version
```

## 安装方式（已验证）
```bash
pip install onedal
```
> 本环境该包已预装（版本 20260924（daal 2026.2.0 发行包）），按规则记为 skipped（preinstalled），未重复安装。
> 隔离前缀验证写法：
> ```bash
> STAGE=$(mktemp -d "$WORK/stage-onedal-XXXX")
> python3 -m venv "$STAGE" && "$STAGE/bin/pip" install onedal
> ```

## 兼容性修复记录
无（系统预装可用，无需修复）

## 验证安装
```bash
python3 -c "import onedal;print(onedal.__version__)"
```

## 卸载方式
```bash
pip uninstall -y onedal
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
```
（本环境为预装组件，未执行卸载。）

## 来源
- 仓库：https://github.com/oneapi-src/oneDAL
- 验证环境：openEuler 24.03 / x86_64 / Python 3.11.6，2026-11-16
