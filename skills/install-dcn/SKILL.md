---
name: "install-dcn"
description: "在 openEuler 24.03 (LTS-SP5) 上安装 DCN（DeepCTR-Torch）（uv/pip（PyPI deepctr-torch 0.3.0 + PyTorch CPU wheel））。当用户要求安装/部署 DCN（DeepCTR-Torch） 时使用。"
---

# 安装 DCN（DeepCTR-Torch）

## 适用环境
- 操作系统：openEuler 24.03 (LTS-SP5) / x86_64
- 语言/运行时：Python 3.11；torch 2.15.0+cpu；deepctr-torch 0.3.0
- 上游仓库：https://github.com/shenweichen/DeepCTR-Torch（commit 1b5fe40）

## 前置检查
```bash
python3 --version && uv --version
# 缺失时用 dnf install -y <包> 补齐
```

## 安装方式（已验证）
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --index-url https://download.pytorch.org/whl/cpu torch
pip install deepctr-torch requests pip
```
> 验证时使用隔离前缀命令，避免污染系统：
> ```bash
> uv venv "$COMPAT_STAGE" -p 3.11
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache --index-url https://download.pytorch.org/whl/cpu torch
cd /tmp && VIRTUAL_ENV="$COMPAT_STAGE" uv pip install --no-cache deepctr-torch requests pip
> ```

## 兼容性修复记录
| 报错特征 | 修复命令 | 说明 |
|----------|----------|------|
| `ModuleNotFoundError: No module named 'requests'` | `uv pip install requests` | deepctr-torch 未在依赖中声明 requests，跑模型时 import 失败 |
| `ModuleNotFoundError: No module named 'pip'` | `uv pip install pip` | deepctr-torch 运行期通过 pip 模块探测依赖，venv 默认不带 pip |

## 验证安装
```bash
cd /tmp && "$COMPAT_STAGE/bin/python" -c "
import numpy as np
from deepctr_torch.inputs import SparseFeat, DenseFeat
from deepctr_torch.models import DCN
sparse = [SparseFeat('user', 4, embedding_dim=4), SparseFeat('item', 5, embedding_dim=4)]
dense = [DenseFeat('price', 1)]
cols = sparse + dense
x = {'user': np.random.randint(0, 4, (100, 1)), 'item': np.random.randint(0, 5, (100, 1)), 'price': np.random.rand(100, 1)}
y = np.random.randint(0, 2, (100, 1))
m = DCN(linear_feature_columns=cols, dnn_feature_columns=cols, dnn_hidden_units=(8, 8), device='cpu')
m.compile('adam', 'binary_crossentropy')
m.fit(x, y, batch_size=16, epochs=1, verbose=0)
print('OK', m.predict(x, batch_size=16).shape)"
```

## 卸载方式
```bash
rm -rf "$COMPAT_STAGE"
# 生产环境卸载：pip uninstall -y deepctr-torch torch
```

## 来源
- 仓库：https://github.com/shenweichen/DeepCTR-Torch（commit 1b5fe40）
- 验证环境：openEuler 24.03 (LTS-SP5)，2026-11-17
