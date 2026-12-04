---
name: "install-fastgpt"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 FastGPT（pnpm workspace（Node.js 24 + pnpm 10，Next.js 16））。当用户要求安装/部署 FastGPT 时使用。"
---

# 安装 FastGPT

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Node.js v24.18.1；pnpm 10.34.9；next 16.3.6；react 18.3.1
- 上游仓库：https://github.com/labring/FastGPT（commit b725c27）

## 前置检查
```bash
node -v && npm -v && (pnpm -v || echo 'pnpm 未安装，先执行 npm i -g pnpm@10')
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
npm i -g pnpm@10
git clone --depth 1 https://github.com/labring/FastGPT && cd FastGPT
pnpm install --frozen-lockfile --registry=https://registry.npmjs.org
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> git clone --depth 1 https://github.com/labring/FastGPT "$CLONE"
cd "$CLONE" && pnpm install --frozen-lockfile --registry=https://registry.npmjs.org
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ERR_PNPM_FETCH_404  GET https://registry.npmmirror.com/@fastgpt-plugin/sdk-client/-/sdk-client-1.2.0-beta.2.tgz: Not Found` | `pnpm install --frozen-lockfile --registry=https://registry.npmjs.org` | npmmirror 未同步 @fastgpt-plugin 作用域下的私有 beta 包，改用官方 npm registry 后全量 2602 个依赖安装成功 |

## 验证安装
```bash
cd "$CLONE" && pnpm --filter @fastgpt/app exec node -e "console.log('next', require('next/package.json').version, 'react', require('react/package.json').version)"
ls "$CLONE/node_modules/.pnpm" | wc -l
```

## 卸载方式
```bash
rm -rf "$CLONE"
# 生产环境卸载：cd FastGPT && rm -rf node_modules projects/*/node_modules packages/*/node_modules && npm rm -g pnpm
```

## 来源
- 仓库：https://github.com/labring/FastGPT（commit b725c27）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
