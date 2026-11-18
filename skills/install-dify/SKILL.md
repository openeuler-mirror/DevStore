---
name: "install-dify"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Dify（后端 API，langgenius/dify）（python-registry（uv.lock 导出 requirements + aliyun 镜像））。当用户要求安装/部署 Dify（后端 API，langgenius/dify） 时使用。"
---

# 安装 Dify（后端 API，langgenius/dify）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.13.18（uv 托管）/ uv 0.13.6
- 上游仓库：https://github.com/langgenius/dify（commit ff576882）（commit ff576882）

## 前置检查
```bash
python3 --version   # 3.13 由 uv 托管
curl -sI https://files.pythonhosted.org   # 本环境不可达，必须走镜像
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
cd api && uv export --frozen --no-dev --format requirements-txt --no-hashes -o /tmp/dify-req.txt && PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/ python3 -m pip install -r /tmp/dify-req.txt
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://gh-proxy.com/https://github.com/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/
uv venv --python 3.13 $COMPAT_STAGE/venv
cd api && uv export --frozen --no-dev --format requirements-txt --no-hashes -o $WORK/dify-req.txt
# 删除 click==8.3.3 一行（与 huggingface-hub 1.33 冲突）
cd api && uv pip install --python $COMPAT_STAGE/venv/bin/python -r $WORK/dify-req.txt
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `uv sync --frozen 下载 2000s 超时 / 卡在 files.pythonhosted.org` | `uv export --frozen --no-dev --format requirements-txt --no-hashes 后用 uv pip install -r 走 aliyun 镜像` | uv.lock 内 wheel/sdist 的 url 直连 files.pythonhosted.org，本环境不可达；导出为版本约束后由镜像提供 wheel |
| `error: Distribution not found at: file:///root/dify-agent` | `cd api && uv pip install -r req.txt` | requirements 含 `-e ../dify-agent` 等相对可编辑路径，必须在 api/ 目录执行，否则按 cwd 解析到 /root |
| `No solution found: huggingface-hub==1.33.0 depends on click>=8.4.2, you require click==8.3.3` | `从 requirements 中移除 `click==8.3.3` 钉死，让解析器选择 click>=8.4.2` | 上游 uv.lock 内部不一致（另一个接口依赖旧 click），放开单个钉死即可收敛 |
| `git 依赖 graphon / flask-restx 克隆失败 (github.com 443)` | `export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://gh-proxy.com/https://github.com/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/` | uv 构建 git 依赖时调用 git 子进程，环境变量注入可被继承（临时 global 配置文件在 uv 下不生效） |

## 验证安装
```bash
cd /tmp && $COMPAT_STAGE/venv/bin/python -c "import flask, sqlalchemy, pydantic, graphon, flask_restx, gunicorn, celery; import importlib.metadata as m; print('deps ok', len(list(m.distributions())))"   # 实测 464 个发行版
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"   # uv venv 无 pip；如需清理全局缓存：uv cache clean
```

## 来源
- 仓库：https://github.com/langgenius/dify（commit ff576882）（commit ff576882）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
