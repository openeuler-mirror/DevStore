---
name: "install-milvus"
description: "在 openEuler 24.03 上安装 Milvus（milvus-lite 嵌入式向量数据库，pip 注册表安装）。当用户要求安装/部署 Milvus 时使用。"
---

# 安装 Milvus

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6
- 上游仓库：https://github.com/milvus-io/milvus（commit 017e4c9）
- 说明：Milvus 独立服务端为 Go/C++ 分布式系统（需 etcd/MinIO/对象存储，官方推荐 Docker Compose 或 Helm 部署），本机从源码 `go install ./cmd/...` 因 `cmd/tools/migration/legacy/legacypb` 需访问 GitHub 而失败；已验证官方嵌入式发行版 `milvus-lite` 3.2.2 可安装可用。集群版请使用官方 docker-compose.yml。

## 前置检查
```bash
python3 --version && uv --version
# 缺失时安装：dnf install -y python3 python3-pip，或 pip install uv
```

## 安装方式（已验证）
```bash
uv pip install --system milvus-lite
# 客户端/ORM 可另装：uv pip install --system pymilvus
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> STAGE=$(mktemp -d); export COMPAT_STAGE="$STAGE"
> uv venv "$COMPAT_STAGE/venv"
> VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install milvus-lite
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `cmd/tools/migration/backend/etcd210.go:17:2: module github.com/milvus-io/milvus/cmd/tools/migration/legacy/legacypb: git ls-remote ... Connection reset by peer` | `uv pip install milvus-lite` | 服务端 Go 源码依赖 GitHub 拉取 legacy pb，国内网络不可达；改用官方嵌入式 milvus-lite 验证安装 |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/python" -c "import milvus_lite, importlib.metadata as m; print(m.version('milvus-lite'))"
# 输出：3.2.2
```

## 卸载方式
```bash
uv pip uninstall --system milvus-lite
# 隔离验证产物：rm -rf "$COMPAT_STAGE"
# 集群部署卸载：docker compose down -v（在官方 compose 目录执行）
```

## 来源
- 仓库：https://github.com/milvus-io/milvus（commit 017e4c9）；安装包 PyPI milvus-lite 3.2.2
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-16
