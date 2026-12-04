---
name: "install-webnn"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 WebNN（Web Neural Network API polyfill）（node-npm（npm 包 @webmachinelearning/webnn-polyfill，浏览器端 polyfill））。当用户要求安装/部署 WebNN（Web Neural Network API polyfill） 时使用。"
---

# 安装 WebNN（Web Neural Network API polyfill）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Node.js v24.18.1 / npm 10.x
- 上游仓库：https://github.com/webmachinelearning/webnn-polyfill（commit 49bcf8b651ba）

## 前置检查
```bash
node --version
npm --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
npm install --prefix "$COMPAT_STAGE" --no-audit --no-fund "@webmachinelearning/webnn-polyfill"
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE=$(mktemp -d "$WORK/stage-webnn-XXXX")
npm install --prefix "$COMPAT_STAGE" --no-audit --no-fund "@webmachinelearning/webnn-polyfill"
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `npm error 404 Not Found - GET https://registry.npmjs.org/webnn-polyfill` | `npm install --prefix "$COMPAT_STAGE" "@webmachinelearning/webnn-polyfill"` | 该项目的 npm 包名为 scoped 形式 @webmachinelearning/webnn-polyfill，直接写 webnn-polyfill 会 404 |

## 验证安装
```bash
cd /tmp && node -e "globalThis.self=globalThis; const w=require('\''$COMPAT_STAGE/node_modules/@webmachinelearning/webnn-polyfill'\''); console.log('MLGraphBuilder', typeof self.MLGraphBuilder, 'MLContext', typeof self.MLContext, 'MLGraph', typeof self.MLGraph)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"   # 隔离 npm prefix
```

## 来源
- 仓库：https://github.com/webmachinelearning/webnn-polyfill（commit 49bcf8b651ba）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
