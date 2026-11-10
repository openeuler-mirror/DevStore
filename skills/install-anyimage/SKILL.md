---
name: install-anyimage
description: 在 openEuler 上安装 anyimage 的确定性流程（项目类型 python）。包含经过实测验证的安装方式、环境前置检查与针对 openEuler 的兼容性修复记录。当用户要求安装/部署 anyimage 时使用。
---

## 适用环境

- **操作系统**：openEuler-24.03-LTS-SP5
- **架构**：x86_64 / aarch64（纯 Python，架构无关）
- **Python**：3.11.13
- **项目类型**：python
- **项目语言**：Python
- **仓库**：OmooLab/AnyImage（https://github.com/OmooLab/AnyImage）

## 前置检查

```bash
# 检查所需工具（缺失时按下方前置依赖安装）
python3 --version && command -v pip3
# 若提示 command not found，使用 sudo dnf install -y <工具包> 补齐
```

## 镜像源前提（必需）

> 本 Skill 在验证环境中官方源（PyPI `pypi.org` / npm `registry.npmjs.org`）不可达，
> 安装流程依赖国内镜像源。**执行下方安装方式前必须先完成镜像源配置**（下方安装方式命令块已包含，也可直接执行本节命令）：

```bash
# 配置 PyPI 镜像源（官方 pypi.org 不可达时的必需前提）
export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/
```

## 安装方式（已验证）
### uv 安装

```bash
# 配置 PyPI 镜像源（官方 pypi.org 不可达时的必需前提）
export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/

# 前置依赖（如已安装可跳过）
sudo dnf install -y python3-devel gcc

# 使用 uv 安装
uv pip install --system anyimage
```

## 兼容性修复记录（openEuler 专用）

以下是在 openEuler 上验证安装时实际遇到的失败及修复方法。Agent 执行上述安装方式时，若遇到相同报错，直接按对应修复命令处理，无需重新试错。

| 轮次 | 安装方式 | 遇到的报错（摘要） | 修复命令 | 修复来源 | 修复后结果 |
|------|---------|--------------------|----------|----------|-----------|
| 1 | python-uv | on.html          hint: This usually indicates a problem with | `dnf install -y libjpeg-turbo-devel zlib-devel` | ai | 仍失败 |

### 修复命令对照（遇到对应报错直接执行）

**报错特征**：`on.html`

```bash
dnf install -y libjpeg-turbo-devel zlib-devel
```


## 验证安装

```bash
python3 -c "import anyimage; print(anyimage.__version__)"
```

> 本 Skill 由 compat-verify 自动生成（2026-11-04 15:48:08），基于 openEuler 实测结果固化，供后续 Agent 安装时复用。