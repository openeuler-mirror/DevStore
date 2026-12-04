---
name: "install-ms-swift"
description: "在 openEuler 24.03 上安装 ms-swift（pip，ms-swift）。当用户要求安装/部署 ModelScope Swift 微调框架时使用。"
---

# 安装 ms-swift

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6，uv 0.13.6，torch 2.15.0+cu132，ms-swift 4.6.1
- 上游仓库：https://github.com/modelscope/ms-swift（commit 455cdbd）
- 硬件说明：本机无 GPU，仅验证安装/导入/CLI；训练与推理需 GPU

## 前置检查
```bash
python3 --version     # 需要 3.10+
uv --version
nvidia-smi            # 可选
```

## 安装方式（已验证）
```bash
python3 -m venv ~/.venvs/ms-swift && source ~/.venvs/ms-swift/bin/activate
pip install ms-swift
# 可选扩展: pip install "ms-swift[all]"  (eval / ray / megatron / swanlab)
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> COMPAT_STAGE=$(mktemp -d "$WORK/stage-msswift-XXXX")
> uv venv "$COMPAT_STAGE/venv"
> UV_LINK_MODE=hardlink uv pip install --python "$COMPAT_STAGE/venv/bin/python" ms-swift
> ```

## 兼容性修复记录
无（首次安装即成功）。注意 ms-swift 4.x 模块结构已重构：`swift.llm` 不存在，应使用
`swift.arguments` / `swift.cli` / `swift.infer_engine` 等子模块；`swift --help` 在 4.6.1 会抛
`KeyError: '--help'`（上游 CLI 路由缺陷），改用 `swift sft --help`。

## 验证安装
```bash
cd /tmp
"$COMPAT_STAGE/venv/bin/python" -c "import swift, importlib.metadata as m; print(m.version('ms-swift')); import swift.arguments, swift.cli, swift.infer_engine, swift.model; print('OK')"
"$COMPAT_STAGE/venv/bin/swift" sft --help      # 打印 sft 参数（--tuner_backend 等）
```
实测输出：`swift pkg import OK, version 4.6.1` + `submodules OK`，`swift sft --help` 正常。

## 卸载方式
```bash
pip uninstall -y ms-swift        # 生产环境
rm -rf "$COMPAT_STAGE"           # 隔离验证产物
```

## 来源
- 仓库：https://github.com/modelscope/ms-swift（commit 455cdbd，v4.6.1）
- 验证环境：openEuler 24.03 (LTS-SP5) / x86_64 / Python 3.11.6，2026-11-16
