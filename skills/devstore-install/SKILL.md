---
name: devstore-install
description: 自动在 DevStore 仓库（gitcode.com/openeuler/DevStore）的 skills 目录中查找指定项目的安装 skill（install-xxx），并按该 skill 的实测流程完成安装。当用户要求"帮我安装/安装/部署 xxx"时使用。
---

# DevStore 安装编排 Skill（devstore-install）

本 Skill 是 DevStore 软件商店的安装编排入口。当用户请求安装某个项目时，先在 DevStore 仓库的 `skills/` 目录中找到该项目对应的安装 skill（命名模式 `install-<项目名>`，如 `install-dify`），再严格按该 skill 的实测流程完成安装与验证。

## 触发条件

用户提出安装/部署请求，典型表述：
- "帮我安装 dify"
- "安装 llamafactory"
- "部署 vllm"
- "怎么安装 xxx"

## 执行流程

### 第 1 步：提取项目名

从用户请求中提取要安装的项目名（不含 `install-` 前缀）。例如："帮我安装 dify" → 项目名 `dify`。

### 第 2 步：查找对应安装 skill

**本地优先**：检查本地仓库工作副本 `/tmp/devstore-repo/skills/`：

```bash
ls /tmp/devstore-repo/skills/install-<项目名>/SKILL.md
```

**远程兜底**：本地不存在时，从 gitcode 远程仓库获取（公开仓库，默认分支 `master`）：

```bash
# 首次获取
git clone --depth 1 https://atomgit.com/openeuler/DevStore.git /tmp/devstore-repo
# 已有副本时更新
git -C /tmp/devstore-repo pull
```

再检查 `/tmp/devstore-repo/skills/install-<项目名>/SKILL.md`。

**项目名归一化与匹配规则**：
1. 项目名转小写，去除空格与特殊字符
2. 精确匹配 `install-<归一化项目名>`
3. 无精确匹配时，允许子串/别名模糊匹配（如用户说 "factory" → `install-llamafactory`）
4. 仍无法确定时，列出 `skills/` 下全部 `install-*` 目录让用户选择

### 第 3 步：按安装 skill 执行安装

找到 `SKILL.md` 后，严格按其中指示顺序执行：

1. **前置检查**：确认所需工具（`node`/`npm`、`python3`/`pip3`、`uv` 等），缺失时按说明用 `sudo dnf install -y <工具包>` 补齐
2. **镜像源前提（必需）**：验证环境官方源（pypi.org / registry.npmjs.org）不可达，必须先执行该 skill 中的国内镜像源配置（例如 `export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/`、npm registry 设为 `https://registry.npmmirror.com`）
3. **安装方式（已验证）**：执行该 skill 列出的安装命令（uv / pip / npm / 源码安装等）
4. **兼容性修复记录**：若遇到相同报错，直接按"兼容性修复记录"处理，无需重新试错
5. **验证安装**：执行该 skill 的验证命令，确认安装成功，并向用户汇报结果

### 第 4 步：未找到时的处理

若本地与远程仓库中均没有对应安装 skill：
- 明确告知用户"未在 DevStore 仓库中找到 `<项目名>` 的安装 skill"
- 列出 DevStore skills 目录中已有的安装 skill 供用户选择
- 说明该项目安装 skill 上传至仓库后即可直接安装

## 注意事项

- 安装环境为 openEuler（`dnf` 包管理），遵循目标 skill 中标注的操作系统与 Python 版本
- 安装过程中官方源不可达是预期现象，不要因此中断，务必先配置镜像源
- 不擅自改动目标 skill 中的安装命令；如需调整，先向用户说明
- 各 `install-xxx` skill 均由 compat-verify 基于 openEuler 实测生成，优先完整复用其命令
