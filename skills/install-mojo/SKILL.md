---
name: "install-mojo"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 Mojo（Modular toolchain）（uv/pip（PyPI modular 26.7.0 预编译工具链，Mojo 1.2.0））。当用户要求安装/部署 Mojo（Modular toolchain） 时使用。"
---

# 安装 Mojo（Modular toolchain）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11（pip 包装层）；Mojo 1.2.0（2016d0cd）
- 上游仓库：https://github.com/modular/modular（commit 983d67b）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install modular
mojo --version
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE/venv" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE/venv" uv pip install --no-cache modular
> ```

## 兼容性修复记录
无（首次安装即成功）

> 说明：Mojo 编译器（mojo/max 二进制、mojo-lldb、mojo-lsp-server）**不开源**，`modular/modular`
> 仓库只包含 MAX 的内核源码与示例；预编译工具链由 PyPI 包 `modular` 分发，pip 安装即可获得。
> 本次验证在纯 CPU 环境完成 `mojo run` 与 `mojo build` 编译执行；MAX 的 GPU 推理需 NVIDIA GPU。

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/venv/bin/mojo" --version
cd /tmp && printf 'def main():\n    print("hello from mojo")\n' > hello.mojo && "$COMPAT_STAGE/venv/bin/mojo" run hello.mojo
"$COMPAT_STAGE/venv/bin/mojo" build hello.mojo -o hello_mojo && ./hello_mojo
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y modular && rm -rf ~/.modular
```

## 来源
- 仓库：https://github.com/modular/modular（commit 983d67b）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
