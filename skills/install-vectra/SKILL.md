---
name: "install-vectra"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Vectra（node (npm --prefix 安装)）。当用户要求安装/部署 Vectra 时使用。"
---

# 安装 Vectra

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Node.js v24.18.1 / npm 11.16.0
- 上游仓库：https://github.com/Stevenic/vectra（commit dec2dad）

## 前置检查
```bash
node -v && npm -v
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
npm install -g vectra --prefix /opt/vectra
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> npm install -g vectra --prefix "$COMPAT_STAGE"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
NODE_PATH="$COMPAT_STAGE/lib/node_modules" node -e "require('vectra')"
```

## 卸载方式
```bash
rm -rf /opt/vectra  # 隔离验证产物由 rm -rf "$COMPAT_STAGE" 清理
```

## 来源
- 仓库：https://github.com/Stevenic/vectra（commit dec2dad）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
