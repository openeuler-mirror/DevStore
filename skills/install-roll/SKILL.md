---
name: "install-roll"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 ROLL（Alibaba Reinforcement Learning Optimization for LLMs）（python-uv（源码 pip 安装纯 Python 包；setup.py 未声明 install_requires））。当用户要求安装/部署 ROLL（Alibaba Reinforcement Learning Optimization for LLMs） 时使用。"
---

# 安装 ROLL（Alibaba Reinforcement Learning Optimization for LLMs）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6 / uv 0.13.6（roll 0.3.0，纯 Python 包）
- 上游仓库：https://github.com/alibaba/ROLL（commit 7c0ded3d621a）

## 前置检查
```bash
python3 --version
uv --version
git --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/alibaba/ROLL.git
uv venv ~/.venvs/roll --python 3.11
uv pip install --python ~/.venvs/roll/bin/python ./ROLL
# 完整后训练/推理还需按 ROLL/requirements*.txt 安装 torch、ray、transformers 等（本条目仅验证框架包本体）
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> git clone --depth 1 https://github.com/alibaba/ROLL.git "$WORK/src-roll"
export COMPAT_STAGE=$(mktemp -d "$WORK/stage-roll-XXXX")
uv venv -q --python 3.11 "$COMPAT_STAGE/venv"
cd /tmp && uv pip install --no-cache -q -p "$COMPAT_STAGE/venv/bin/python" "$WORK/src-roll"
> ```

## 兼容性修复记录
无（首次安装即成功）

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import importlib.metadata as m, roll; print('roll', m.version('roll')); print(roll.__file__)"
```

## 卸载方式
```bash
rm -rf ~/.venvs/roll   # 隔离验证产物另由 rm -rf "$COMPAT_STAGE" 清理
# 若装在当前环境：uv pip uninstall roll
```

## 来源
- 仓库：https://github.com/alibaba/ROLL（commit 7c0ded3d621a）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
