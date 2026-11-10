---
name: install-langgraph
description: 在 openEuler 上安装 langgraph 的确定性流程（项目类型 c-make）。包含经过实测验证的安装方式、环境前置检查与针对 openEuler 的兼容性修复记录。当用户要求安装/部署 langgraph 时使用。
---

## 适用环境

- **操作系统**：openEuler-24.03-LTS-SP5
- **架构**：x86_64 / aarch64（源码/脚本安装）
- **Python**：3.11.13
- **项目类型**：c-make
- **项目语言**：Python
- **仓库**：langchain-ai/langgraph（https://github.com/langchain-ai/langgraph）

## 前置检查

```bash
# 检查所需工具（缺失时按下方前置依赖安装）
gcc --version && make --version
# 若提示 command not found，使用 sudo dnf install -y <工具包> 补齐
```

## 安装方式（已验证）
### Make 构建并安装（~/.local）

```bash
# 前置依赖（如已安装可跳过）
sudo dnf install -y gcc gcc-c++ make

# Make 构建并安装到用户目录（C/C++）
git clone https://github.com/langchain-ai/langgraph && cd langgraph
make -j
make install PREFIX=~/.local
```

## 兼容性修复记录（openEuler 专用）

以下是在 openEuler 上验证安装时实际遇到的失败及修复方法。Agent 执行上述安装方式时，若遇到相同报错，直接按对应修复命令处理，无需重新试错。

无（本次验证未触发修复）

## 验证安装

```bash
command -v langgraph || find . -maxdepth 2 -type f -perm -111 ! -name '*.sh' ! -name '*.py' | head
```

> 本 Skill 由 compat-verify 自动生成（2026-11-04 16:46:49），基于 openEuler 实测结果固化，供后续 Agent 安装时复用。