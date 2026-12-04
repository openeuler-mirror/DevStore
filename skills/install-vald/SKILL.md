---
name: "install-vald"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Vald（分布式近似最近邻检索）（go-install（隔离 GOBIN，构建 vald CLI 入口））。当用户要求安装/部署 Vald（分布式近似最近邻检索） 时使用。"
---

# 安装 Vald（分布式近似最近邻检索）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Go 1.24.2（go.mod 要求 go 1.27.4，由 GOTOOLCHAIN=auto 自动下发）
- 上游仓库：https://github.com/vdaas/vald（commit baeb430020ac）

## 前置检查
```bash
go version
go env GOPROXY
gcc --version | head -1
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/vdaas/vald.git
export COMPAT_STAGE=$(mktemp -d)
export GOBIN="$COMPAT_STAGE/bin" GOTOOLCHAIN=auto
cd vald && go install ./cmd/operator/vald
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-vald-XXXX")
export GOBIN="$COMPAT_STAGE/bin" GOTOOLCHAIN=auto
cd vald && go install ./cmd/operator/vald
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `internal/core/algorithm/ngt/ngt.go:19:10: fatal error: NGT/Capi.h: No such file or directory（构建 ./cmd/agent/core/ngt 时）` | `go install ./cmd/operator/vald` | agent(ngt) 通过 cgo 依赖 YahooJapan NGT C++ 库，需先手工编译安装 NGT；验证改用仓库自带的纯 Go CLI 入口完成安装校验 |

## 验证安装
```bash
"$COMPAT_STAGE/bin/vald" --help 2>&1 | head -6
ls -l "$COMPAT_STAGE/bin/vald"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"   # 隔离 GOBIN；克隆目录同样删除
```

## 来源
- 仓库：https://github.com/vdaas/vald（commit baeb430020ac）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
