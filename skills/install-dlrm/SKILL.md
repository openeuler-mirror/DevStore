---
name: "install-dlrm"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 DLRM（git clone + pip 依赖（研究代码仓库，无 setup.py/无 PyPI 包））。当用户要求安装/部署 DLRM 时使用。"
---

# 安装 DLRM

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11.6, uv 0.13.6, torch 2.15.0+cpu
- 上游仓库：https://github.com/facebookresearch/dlrm（commit 9bc1bc3）

## 前置检查
```bash
python3 --version   # 3.11.6
uv --version         # 0.13.6
git --version        # 2.x
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
git clone --depth 1 https://github.com/facebookresearch/dlrm.git
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install numpy scikit-learn tqdm
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> export COMPAT_STAGE="$(mktemp -d $WORK/stage-dlrm-XXXX)"
export DLRM_SRC="$(mktemp -d $WORK/src-dlrm-XXXX)"
git clone --depth 1 https://github.com/facebookresearch/dlrm.git "$DLRM_SRC"
uv venv --python 3.11 "$COMPAT_STAGE/venv"
uv pip install --python "$COMPAT_STAGE/venv/bin/python" \
  --index-url https://download.pytorch.org/whl/cpu \
  --extra-index-url https://mirrors.aliyun.com/pypi/simple/ \
  --index-strategy unsafe-best-match torch
uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy scikit-learn tqdm
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `requirements.txt 中的 torchrec-nightly、torchx-nightly 无可用发行版，整包 pip install -r 解析失败` | `uv pip install --python "$COMPAT_STAGE/venv/bin/python" numpy scikit-learn tqdm` | DLRM 主流程（dlrm_data_pytorch/dlrm_s_pytorch）只依赖 torch/numpy/sklearn，torchrec-nightly 等仅为扩展实验需要，跳过以免阻塞 |

## 验证安装
```bash
cd /tmp && PYTHONPATH="$DLRM_SRC" "$COMPAT_STAGE/venv/bin/python" -c "import dlrm_data_pytorch, torch; print('dlrm_data_pytorch ok; torch', torch.__version__)"
# 输出：dlrm_data_pytorch ok; torch 2.15.0+cpu
# （mlperf_logging 未安装时打印可忽略的告警）
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE" "$DLRM_SRC"
```

## 来源
- 仓库：https://github.com/facebookresearch/dlrm（commit 9bc1bc3）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
