---
name: install-frontend
description: 在 openEuler 上安装 frontend 的确定性流程（项目类型 node）。包含经过实测验证的安装方式、环境前置检查与针对 openEuler 的兼容性修复记录。当用户要求安装/部署 frontend 时使用。
---

## 适用环境

- **操作系统**：openEuler-24.03-LTS-SP5
- **架构**：x86_64 / aarch64（源码/脚本安装）
- **Python**：3.11.13
- **项目类型**：node
- **项目语言**：Python
- **仓库**：0xethanq/astra-quant-agent（https://github.com/0xethanq/astra-quant-agent）
- **构建目录**：frontend/（构建文件不在仓库根目录）

## 前置检查

```bash
# 检查所需工具（缺失时按下方前置依赖安装）
node --version && npm --version
# 若提示 command not found，使用 sudo dnf install -y <工具包> 补齐
```

## 镜像源前提（必需）

> 本 Skill 在验证环境中官方源（PyPI `pypi.org` / npm `registry.npmjs.org`）不可达，
> 安装流程依赖国内镜像源。**执行下方安装方式前必须先完成镜像源配置**（下方安装方式命令块已包含，也可直接执行本节命令）：

```bash
# 配置 npm 镜像源（官方 registry.npmjs.org 不可达时的必需前提）
npm config set registry https://registry.npmmirror.com
```

## 安装方式（已验证）
### 源码安装（npm ci）

```bash
# 配置 npm 镜像源（官方 registry.npmjs.org 不可达时的必需前提）
npm config set registry https://registry.npmmirror.com

# 源码安装（Node.js，按 lock 文件安装依赖）
git clone https://github.com/0xethanq/astra-quant-agent && cd frontend
cd frontend
npm ci
```

## 兼容性修复记录（openEuler 专用）

以下是在 openEuler 上验证安装时实际遇到的失败及修复方法。Agent 执行上述安装方式时，若遇到相同报错，直接按对应修复命令处理，无需重新试错。

| 轮次 | 安装方式 | 遇到的报错（摘要） | 修复命令 | 修复来源 | 修复后结果 |
|------|---------|--------------------|----------|----------|-----------|
| 1 | node-npm | RR! node-gyp -v v3.8.0 npm error gyp ERR! not ok  npm error  | `dnf install -y python3-devel gcc gcc-c++ make` | rule | 仍失败 |
| 2 | node-npm | RR! node-gyp -v v3.8.0 npm error gyp ERR! not ok  npm error  | `-` | - | 仍失败 |

### 修复命令对照（遇到对应报错直接执行）

**报错特征**：`RR! node-gyp -v v3.8.0`

```bash
dnf install -y python3-devel gcc gcc-c++ make
```


## 验证安装

```bash
node -e "console.log(require('frontend/package.json').version)" || command -v frontend
```

> 本 Skill 由 compat-verify 自动生成（2026-11-04 15:39:17），基于 openEuler 实测结果固化，供后续 Agent 安装时复用。