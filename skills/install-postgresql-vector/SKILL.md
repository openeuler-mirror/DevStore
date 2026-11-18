---
name: "install-postgresql-vector"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 PostgreSQL (vector)（make（PostgreSQL C 扩展，pgvector 0.9.0））。当用户要求安装/部署 PostgreSQL (vector) 时使用。"
---

# 安装 PostgreSQL (vector)

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：PostgreSQL 15.19 (postgresql-server-devel 15.20), gcc 12.3.1, make
- 上游仓库：https://github.com/pgvector/pgvector（commit a036566）

## 前置检查
```bash
pg_config --version   # PostgreSQL 15.19
rpm -q postgresql-server-devel || dnf install -y postgresql-server-devel
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/pgvector/pgvector.git
make -C pgvector with_llvm=no PG_CONFIG=/usr/bin/pg_config
make -C pgvector with_llvm=no install PG_CONFIG=/usr/bin/pg_config
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-postgresql-vector-XXXX)"
make -C pgvector with_llvm=no -j6 PG_CONFIG=/usr/bin/pg_config
make -C pgvector with_llvm=no install PG_CONFIG=/usr/bin/pg_config DESTDIR="$COMPAT_STAGE"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `make: /usr/bin/clang: No such file or directory（生成 src/*.bc 的 LLVM bitcode 阶段失败，exit 127）` | `make -C pgvector with_llvm=no -j6 PG_CONFIG=/usr/bin/pg_config` | 系统无 clang，pgvector 默认 with_llvm=auto 会尝试编译 .bc；关闭 LLVM 位码生成即可只构建 .so |
| `install 找不到 postgresql 头文件 / 无法定位 pkglibdir` | `dnf install -y postgresql-server-devel` | 源码编译 pgvector 需要 PostgreSQL 服务端头文件与 pgxs 构建框架 |

## 验证安装
```bash
test -f "$COMPAT_STAGE/usr/lib64/pgsql/vector.so" && ls "$COMPAT_STAGE/usr/share/pgsql/extension/" | grep -E '^vector--0\.9\.0\.sql$'
# 输出：/.../usr/lib64/pgsql/vector.so 与 vector--0.9.0.sql
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产安装对应：make uninstall PG_CONFIG=/usr/bin/pg_config（或在 $libdir/pgsql 删除 vector.so 及 share/pgsql/extension/vector*）
```

## 来源
- 仓库：https://github.com/pgvector/pgvector（commit a036566）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
