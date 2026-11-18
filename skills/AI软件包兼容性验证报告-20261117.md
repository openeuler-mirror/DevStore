# openEuler AI 软件包兼容性验证报告

> 生成时间：2026-11-17 ｜ 数据范围：`data/skills-ai-success`（143 个）与 `data/reports-ai-failed`（39 个）全量产物
> 覆盖清单：182 个 AI 软件包/技术条目

**目录**

1. [执行摘要](#一执行摘要)
2. [验证环境与方法](#二验证环境与方法)
3. [总体统计](#三总体统计)
4. [成功包完整清单（143 个）](#四成功包完整清单143-个)
5. [多轮修复成功案例明细（6 个）](#五多轮修复成功案例明细6-个代表案例)
6. [失败包明细（39 个）](#六失败包明细39-个)
7. [失败根因深度分析](#七失败根因深度分析39-个)
8. [共性问题与经验总结](#八共性问题与经验总结)

## 一、执行摘要

本报告汇总了在 openEuler 24.03 (LTS-SP5) x86_64 纯 CPU 环境下，对 182 个 AI 软件包/技术条目的安装兼容性验证结果。每个条目均经过"上游仓库定位 → 源码获取 → 项目类型探测 → 安装（注册表优先）→ 功能验证 → 最多 4 轮大模型辅助修复 → 固化产物 → 卸载清理"的完整闭环。

**核心结论**

- **143 个条目验证成功（78.6%）**，全部固化为 `install-<slug>/SKILL.md`，包含预检、系统依赖、隔离安装、兼容性修复记录、验证命令、卸载方式和上游来源，可直接复用。
- **39 个条目验证失败（21.4%）**，全部输出兼容性报告，记录逐轮尝试、错误证据、根因分类与替代建议。
- 182 个条目与 143 个成功 skill、39 份失败报告一一对应，**无重叠、无遗漏**。
- 失败并非均匀分布：**闭源厂商栈（17 个，43.6%）与 GPU/CUDA 硬依赖（10 个，25.6%）合计占失败总数的 69.2%**，属于本环境（无 GPU、无厂商 SDK 授权）的客观边界，而非安装流程缺陷。
- 真正可通过技术手段解决、但受依赖链/工具链/资源限制的失败仅 12 个（30.8%），且均已在报告中给出可执行的修复路径。

**本次重跑（2026-11-17）结果**

- 对上一轮遗留的 79 个未完成条目重新分片为 4 个并行批次执行：**65 成功 / 13 失败 / 1 跳过**（跳过项 Intel Neural Compressor 已有 skill）。
- 对 5 个"资源/网络/依赖"类失败条目做二次复核：**flagtree、merlin、dify 转成功**并删除旧报告；**triton-server、mlc-llm** 在证伪旧网络根因后，因 glibc/构建资源等硬约束维持失败，报告已更新。

## 二、验证环境与方法

### 2.1 验证环境

| 项目 | 配置 |
|---|---|
| 操作系统 | openEuler 24.03 (LTS-SP5) |
| 内核 | 6.6.0-181.0.0.160.20261029.417801bef380.oe2403sp5.x86_64 |
| 架构 | x86_64 |
| CPU | 纯 CPU 环境，支持 AVX2，**不支持 AVX-512** |
| 内存 | 7.2 GB |
| 磁盘 | 69 GB（运行结束后剩余 16 GB） |
| GPU | 无 NVIDIA GPU（无 `/dev/nvidia*`、无 `nvidia-smi`、无 `nvcc`） |
| 容器 | 无 docker / Kubernetes 运行时 |
| Python | 3.11.6（按需通过 uv 托管 3.10 / 3.13） |
| 包管理 | uv 0.13.6、pip、npm v24.18.1、cargo 1.99.1、go 1.24.2、gem 3.4.10、dnf |
| 编译工具 | gcc/g++ 12.3.1、cmake 3.31.12、make、ninja、meson（按需安装） |
| glibc | 2.38 |
| 其他 | GITHUB_TOKEN 已注入；使用国内 PyPI / npm / crates / Go 镜像 |

### 2.2 验证流程

1. **上游定位**：优先复用已缓存的上游检索结果；未命中时调用 `find_upstream.py` 按名称、类别、文档链接检索，并用 WebSearch 兜底；对候选仓库做领域相关性校验，拒绝同名无关仓库。
2. **源码获取**：按 `GitHub 直连 → gh-proxy.com → ghfast.top → ghproxy.net → codeload tarball` 多源重试；克隆超时 60 秒、tarball 180 秒；注册表安装时用 `git ls-remote` 获取 commit，避免大仓库占用磁盘。
3. **项目类型探测**：识别语言、构建系统（pip/setuptools、pyproject、npm/pnpm、Cargo、Go、CMake/Make/Autotools、Maven/Gradle）、构建子目录和依赖清单。
4. **安装策略**：**注册表优先，源码构建回退**。所有安装进入隔离前缀（`mktemp -d stage-<slug>-XXXX`），不污染系统 Python / 全局 node_modules；同时注入镜像环境变量（`PIP_INDEX_URL`、`UV_INDEX_URL`、`npm_config_registry` 等）。
5. **功能验证**：Python 包统一在 `/tmp` 下用隔离 venv 解释器验证，避免克隆目录同名包遮蔽；以 import、版本号、最小功能调用（如前向计算、CLI `--version`）为准。
6. **AI 修复**：失败后依据最后 ≤3000 字符错误、项目类型、历史修复和环境生成单条修复命令；命令先经 `validate_fix.py` 白名单校验，被拒则重新生成；同一失败命令不得原样重复；最多 4 轮。
7. **产物固化**：成功生成 `install-<slug>/SKILL.md`（基于实测命令，项目类型与安装方式按实际推导，不套模板、不强加镜像前提）；失败生成 `compatibility-report-<slug>-<日期>.md`（逐轮命令/结果/错误摘要/修复、根因、建议）。
8. **卸载清理**：每个条目结束删除隔离前缀与克隆目录并校验；成功安装的软件必须卸载。条目转为成功后，删除其历史失败报告。

### 2.3 通用兼容性策略

- **镜像加速**：PyPI（阿里云/清华）、npm（npmmirror，必要时切官方）、crates、Go、Maven、Gradle 全链路走国内源。
- **GitHub 加速**：直连失败即切换多个代理前缀；对 CMake FetchContent / git 子模块通过 `GIT_CONFIG_*` 环境变量注入而非修改全局配置。
- **CPU 轮子固定**：torch 系默认会拉取 CUDA wheel（单包 2–3 GB 并连带数 GB `nvidia-*`），统一改用 CPU 索引或 `torch==x.y.z+cpu`，避免磁盘与时间双爆。
- **Python 版本管理**：对版本受限项目（如旧项目需 3.10、dify 需 3.13）使用 `uv python install` 托管解释器。
- **依赖版本锁定**：对老项目按"先装受限依赖、再装主包、最后验证"的顺序收敛版本链。

## 三、总体统计

### 3.1 成功 / 失败总览

| 指标 | 数量 | 占比 |
|---|---|---|
| 清单条目总数 | 182 | 100% |
| 验证成功（已固化 skill） | 143 | 78.6% |
| 验证失败（已出报告） | 39 | 21.4% |

产物时间分布：2026-11-16 产出 78 个 skill、26 份报告；2026-11-17 产出 65 个 skill、13 份报告。

### 3.2 成功包实现语言分布

143 个成功包中，Python 项目占绝对主体，共 127 个（88.8%），典型代表包括 PyTorch、TensorFlow、JAX、vLLM、sglang、DeepSpeed 和 timm。C/C++ 源码构建项目 6 个（4.2%），如 oneDNN、oneCCL、ncnn、Eigen；通过 NVIDIA dnf 源分发的厂商二进制组件 6 个（4.2%），包括 CUDA Toolkit、cuBLAS、cuDNN、cuFFT、cuSPARSE、NCCL；Node.js/TypeScript 项目 3 个（2.1%），如 FastGPT、Dify 前端；Go 项目仅 1 个（0.7%），为 Vald。需要说明的是，语言按实际安装/构建命令推导，"厂商二进制"指仅通过 dnf 源分发的预编译组件，不涉及本地编译。

### 3.3 安装方式分布（成功包）

安装方式高度集中于注册表安装：通过 uv/pip 注册表安装 119 个（83.2%），通过 pip 注册表或源码安装 8 个（5.6%），两者合计 127 个（88.8%）；通过 dnf 厂商源安装 6 个（4.2%）；CMake 源码构建 5 个（3.5%）；npm/pnpm 安装 3 个（2.1%）；make/autotools 源码构建与 go install 各 1 个（各 0.7%）。整体上，源码构建主要出现在 C/C++ 项目和非 Python 生态，Python 包几乎都能通过注册表完成安装。

### 3.4 类别分布（成功 / 失败）

182 个条目共覆盖 16 个类别，分布很不均衡。数量最多的是 AI框架，共 35 个（成功 32、失败 3），其后依次为搜推广 28 个（26/2）、推理服务 22 个（14/8）、加速库 18 个（18/0）、后训练 17 个（14/3）、开发工具链 15 个（11/4）和开发SDK 15 个（2/13）。其余类别规模较小：其他 9 个（6/3）、机器学习库 6 个（6/0）、AI编译器 5 个（5/0）、机器学习 3 个（3/0）、AI训练 3 个（1/2）、大模型 2 个（2/0）、AI应用框架 2 个（2/0）、推理量化 1 个（1/0）、解决方案套件 1 个（0/1）。

从成功率看，加速库、机器学习库、AI编译器、机器学习、大模型、AI应用框架和推理量化均为 100%；开发SDK 失败率最高，15 个中 13 个失败（86.7%），推理服务也有 8 个失败（36.4%），失败主要来自闭源厂商 SDK 和 GPU 专用栈。

### 3.5 兼容性修复轮次分布

143 个成功包中，98 个（68.5%）一次通过，无需任何兼容性修复；27 个（18.9%）经过 1 轮修复后通过，8 个（5.6%）经过 2 轮，6 个（4.2%）经过 3 轮，4 个（2.8%）经过 4 轮压线通过。也就是说，45 个成功包（31.5%）至少需要一次修复，18 个（12.6%）需要两轮及以上，说明"注册表直装 + 大模型辅助修复"对真实环境的适配是必要的。

### 3.6 失败根因分布（39 个）

39 个失败条目中，闭源厂商 SDK / 商业软件（closed-source）17 个，占 43.6%，原因是无公开源码或构建入口；强依赖 NVIDIA GPU / CUDA / nvcc / 特定加速卡或指令集（unsupported-hardware）10 个，占 25.6%；无公开可安装源码、无 wheel、仓库已私有化或仅为部署编排（no-source）5 个，占 12.8%；依赖版本链无法收敛或运行时崩溃（dependency）3 个，占 7.7%；编译器/语言版本不兼容（toolchain）2 个，占 5.1%；构建资源需求超出本机（timeout/resource）1 个，占 2.6%；分发格式与 glibc 不匹配叠加网络与构建资源限制（network + glibc + resource）1 个，占 2.6%。总体看，前两类合计 27 个（69.2%），属于环境或授权边界；剩余 12 个是可通过依赖锁定、工具链调整或资源扩容进一步解决的问题。

## 四、成功包完整清单（143 个）

| 包名 | 类别 | 实现语言 | 安装方式 |
|---|---|---|---|
| accelerate | AI框架 | Python | uv/pip 注册表 |
| acumos | 开发工具链 | Python | uv/pip 注册表 |
| annoy | 搜推广 | Python | uv/pip 注册表 |
| ao | AI框架 | Python | uv/pip 注册表 |
| areal | 后训练 | Python | uv/pip 注册表 |
| axolotl | 后训练 | Python | uv/pip 注册表 |
| baichuan | 其他 | Python | uv/pip 注册表 |
| bigdl | 加速库 | Python | pip 注册表/源码 |
| bigdl-llm | 加速库 | Python | uv/pip 注册表 |
| bitsandbytes | AI框架 | Python | uv/pip 注册表 |
| chatglm | 大模型 | Python | uv/pip 注册表 |
| cnn | 加速库 | C/C++ | CMake 源码构建 |
| colossalai | AI框架 | Python | uv/pip 注册表 |
| comet | 开发工具链 | Python | uv/pip 注册表 |
| cublas | 加速库 | 厂商二进制（dnf） | dnf 厂商源 |
| cuda | 开发SDK | 厂商二进制（dnf） | dnf 厂商源 |
| cudnn | 加速库 | 厂商二进制（dnf） | dnf 厂商源 |
| cufft | 加速库 | 厂商二进制（dnf） | dnf 厂商源 |
| cusparse | 加速库 | 厂商二进制（dnf） | dnf 厂商源 |
| cutlass | 加速库 | Python | pip 注册表/源码 |
| dcn | 搜推广 | Python | uv/pip 注册表 |
| deepspeed | AI框架 | Python | uv/pip 注册表 |
| diffsynth | 其他 | Python | uv/pip 注册表 |
| diffusers | 其他 | Python | uv/pip 注册表 |
| dify | AI应用框架 | Python | uv/pip 注册表 |
| dlrm | 搜推广 | Python | uv/pip 注册表 |
| dlrover | AI框架 | Python | uv/pip 注册表 |
| dnn | 加速库 | C/C++ | CMake 源码构建 |
| dynamo | 推理服务 | Python | uv/pip 注册表 |
| eigen | 搜推广 | C/C++ | CMake 源码构建 |
| executorch | 推理服务 | Python | uv/pip 注册表 |
| faiss | 搜推广 | Python | uv/pip 注册表 |
| fastgpt | AI应用框架 | Node.js/TypeScript | npm/pnpm |
| fixie-ai | 开发工具链 | Python | uv/pip 注册表 |
| flag-gems | AI框架 | Python | uv/pip 注册表 |
| flagscale | AI框架 | Python | uv/pip 注册表 |
| flagtree | AI编译器 | Python | uv/pip 注册表 |
| flashinfer | 推理服务 | Python | uv/pip 注册表 |
| gradio | 开发工具链 | Python | uv/pip 注册表 |
| hnsw | 搜推广 | Python | uv/pip 注册表 |
| infinity | 推理服务 | Python | uv/pip 注册表 |
| intel-extension-for-pytorch | AI框架 | Python | uv/pip 注册表 |
| intel-extension-for-scikit-learn | 机器学习 | Python | uv/pip 注册表 |
| intel-neural-compressor | 推理量化 | Python | pip 注册表/源码 |
| intel-optimization-for-xgboost | 机器学习 | Python | pip 注册表/源码 |
| jax | AI框架 | Python | uv/pip 注册表 |
| jittor | AI框架 | Python | uv/pip 注册表 |
| keras | AI框架 | Python | uv/pip 注册表 |
| ktransformers | 推理服务 | Python | uv/pip 注册表 |
| kubeflow | 开发工具链 | Python | uv/pip 注册表 |
| langchain | 开发工具链 | Python | uv/pip 注册表 |
| lightgbm | 搜推广 | Python | uv/pip 注册表 |
| llama | 大模型 | Python | uv/pip 注册表 |
| llama.cpp | 推理服务 | C/C++ | CMake 源码构建 |
| llamafactory | 后训练 | Python | uv/pip 注册表 |
| llamaindex | 开发工具链 | Python | uv/pip 注册表 |
| lmdeploy | 推理服务 | Python | uv/pip 注册表 |
| megatron | AI框架 | Python | uv/pip 注册表 |
| megatron-lm | AI框架 | Python | uv/pip 注册表 |
| megengine | AI框架 | Python | uv/pip 注册表 |
| merlin | 搜推广 | Python | uv/pip 注册表 |
| milvus | 搜推广 | Python | uv/pip 注册表 |
| mindspeed | AI训练 | Python | uv/pip 注册表 |
| mindspore | AI框架 | Python | uv/pip 注册表 |
| ml-agents | AI框架 | Python | uv/pip 注册表 |
| mlflow | 开发工具链 | Python | uv/pip 注册表 |
| modelscope | 后训练 | Python | uv/pip 注册表 |
| mojo | AI编译器 | Python | uv/pip 注册表 |
| ms-swift | 后训练 | Python | uv/pip 注册表 |
| mxnet | AI框架 | Python | uv/pip 注册表 |
| nccl | 加速库 | 厂商二进制（dnf） | dnf 厂商源 |
| nemo | 开发SDK | Python | uv/pip 注册表 |
| nmslib | 搜推广 | Python | uv/pip 注册表 |
| numpy | 搜推广 | Python | uv/pip 注册表 |
| ollama | 推理服务 | Python | uv/pip 注册表 |
| oneccl | 加速库 | C/C++ | CMake 源码构建 |
| onedal | 加速库 | Python | pip 注册表/源码 |
| onednn | 加速库 | Python | pip 注册表/源码 |
| oneflow | AI框架 | Python | uv/pip 注册表 |
| onemkl | 加速库 | Python | uv/pip 注册表 |
| onnx | AI框架 | Python | uv/pip 注册表 |
| onnxruntime | 推理服务 | Python | uv/pip 注册表 |
| opencl | 机器学习库 | Python | uv/pip 注册表 |
| opencv | 机器学习库 | Python | uv/pip 注册表 |
| opengl | 机器学习库 | Python | uv/pip 注册表 |
| openmmlab | 机器学习库 | Python | uv/pip 注册表 |
| openvino | AI框架 | Python | pip 注册表/源码 |
| paddlepaddle | AI框架 | Python | uv/pip 注册表 |
| peft | 后训练 | Python | uv/pip 注册表 |
| pinecone | 搜推广 | Python | uv/pip 注册表 |
| postgresql-vector | 搜推广 | C/C++ | make/autotools 源码构建 |
| pytorch | AI框架 | Python | uv/pip 注册表 |
| qdrant | 搜推广 | Python | uv/pip 注册表 |
| qwen | 其他 | Python | uv/pip 注册表 |
| ramalama | 推理服务 | Python | uv/pip 注册表 |
| ray | AI框架 | Python | uv/pip 注册表 |
| ray-serve | AI框架 | Python | uv/pip 注册表 |
| resnet50 | 搜推广 | Python | uv/pip 注册表 |
| rl | 后训练 | Python | uv/pip 注册表 |
| rllm | 后训练 | Python | uv/pip 注册表 |
| rnn | 加速库 | Python | uv/pip 注册表 |
| roll | 后训练 | Python | uv/pip 注册表 |
| safetensors | 其他 | Python | uv/pip 注册表 |
| sagemaker | 开发工具链 | Python | uv/pip 注册表 |
| sample-factory | AI框架 | Python | uv/pip 注册表 |
| scann | 搜推广 | Python | uv/pip 注册表 |
| scikit-learn | 搜推广 | Python | uv/pip 注册表 |
| scipy | 搜推广 | Python | uv/pip 注册表 |
| sentence-transformers | AI框架 | Python | uv/pip 注册表 |
| sglang | 推理服务 | Python | uv/pip 注册表 |
| stable-baselines3 | 加速库 | Python | uv/pip 注册表 |
| statsig | 开发工具链 | Python | uv/pip 注册表 |
| svm | 搜推广 | Python | uv/pip 注册表 |
| swarm | AI框架 | Python | uv/pip 注册表 |
| tensorboard | 搜推广 | Python | uv/pip 注册表 |
| tensorflow | AI框架 | Python | uv/pip 注册表 |
| tensorflow-serving | 推理服务 | Python | uv/pip 注册表 |
| tfx | 开发工具链 | Python | uv/pip 注册表 |
| thrust | 加速库 | Python | pip 注册表/源码 |
| timm | 机器学习库 | Python | uv/pip 注册表 |
| torchft | AI框架 | Python | uv/pip 注册表 |
| torchtitan | AI框架 | Python | uv/pip 注册表 |
| torchtune | 后训练 | Python | uv/pip 注册表 |
| transformers | 后训练 | Python | uv/pip 注册表 |
| triton | AI编译器 | Python | uv/pip 注册表 |
| trl | 后训练 | Python | uv/pip 注册表 |
| tvm | AI编译器 | Python | uv/pip 注册表 |
| unsloth | 后训练 | Python | uv/pip 注册表 |
| vald | 搜推广 | Go | go install |
| vectra | 搜推广 | Node.js/TypeScript | npm/pnpm |
| verl | 后训练 | Python | uv/pip 注册表 |
| vescale | AI框架 | Python | uv/pip 注册表 |
| vespa | 搜推广 | Python | uv/pip 注册表 |
| vllm | 推理服务 | Python | uv/pip 注册表 |
| wandb | 机器学习 | Python | uv/pip 注册表 |
| wdl | 搜推广 | Python | uv/pip 注册表 |
| weaviate | 搜推广 | Python | uv/pip 注册表 |
| webgpu | 加速库 | Python | uv/pip 注册表 |
| webnn | 机器学习库 | Node.js/TypeScript | npm/pnpm |
| xdit | 推理服务 | Python | uv/pip 注册表 |
| xgboost | 搜推广 | Python | uv/pip 注册表 |
| xinghuo | 其他 | Python | uv/pip 注册表 |
| xla | AI编译器 | Python | uv/pip 注册表 |

## 五、多轮修复成功案例明细（6 个代表案例）

> 从 18 个需要 2 轮及以上修复的成功包中，选取 4 个最高修复轮次（4 轮）案例与 2 个非 Python 源码构建案例，展示典型修复路径。完整 18 个案例的安装命令见各自 `SKILL.md`。

### colossalai（Python / uv/pip 注册表）

安装命令：
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
git clone https://github.com/hpcaitech/ColossalAI.git
cd ColossalAI
pip install setuptools wheel
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `ModuleNotFoundError: No module named 'setuptools'（build_meta.__legacy__ 失败）` | `uv pip install --python <venv>/bin/python setuptools wheel` | --no-build-isolation 复用当前环境，venv 内没有 setuptools 时无法执行 setup.py |
| `Failed to install torch-2.13.0 ... libtorch_cuda.so: No space left on device` | `uv pip install --python <venv>/bin/python torch --index-url https://download.pytorch.org/whl/cpu && uv pip install --no-build-isolation --no-deps -e <src>` | requirements 限定 torch>=2.5,<2.14，镜像源的 2.13.0 是 CUDA wheel（含 nvidia-* 数 GB）；改用 CPU wheel + --no-deps 避免自动降级覆盖 |
| `ModuleNotFoundError: No module named 'peft'（colossalai.interface.model）` | `uv pip install --python <venv>/bin/python peft` | colossalai.booster 依赖 peft；--no-deps 安装后需补齐可选运行时依赖 |
| `ModuleNotFoundError: No module named 'galore_torch'（colossalai.nn.optimizer）` | `uv pip install --python <venv>/bin/python galore_torch` | colossalai.nn 顶层强制导入 galore_torch（GaLore 优化器） |

### dify（Python / uv/pip 注册表）

安装命令：
```bash
cd api && uv export --frozen --no-dev --format requirements-txt --no-hashes -o /tmp/dify-req.txt && PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/ python3 -m pip install -r /tmp/dify-req.txt
export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://gh-proxy.com/https://github.com/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/
uv venv --python 3.13 $COMPAT_STAGE/venv
cd api && uv export --frozen --no-dev --format requirements-txt --no-hashes -o $WORK/dify-req.txt
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `uv sync --frozen 下载 2000s 超时 / 卡在 files.pythonhosted.org` | `uv export --frozen --no-dev --format requirements-txt --no-hashes 后用 uv pip install -r 走 aliyun 镜像` | uv.lock 内 wheel/sdist 的 url 直连 files.pythonhosted.org，本环境不可达；导出为版本约束后由镜像提供 wheel |
| `error: Distribution not found at: file:///root/dify-agent` | `cd api && uv pip install -r req.txt` | requirements 含 `-e ../dify-agent` 等相对可编辑路径，必须在 api/ 目录执行，否则按 cwd 解析到 /root |
| `No solution found: huggingface-hub==1.33.0 depends on click>=8.4.2, you require click==8.3.3` | `从 requirements 中移除 `click==8.3.3` 钉死，让解析器选择 click>=8.4.2` | 上游 uv.lock 内部不一致（另一个接口依赖旧 click），放开单个钉死即可收敛 |
| `git 依赖 graphon / flask-restx 克隆失败 (github.com 443)` | `export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://gh-proxy.com/https://github.com/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/` | uv 构建 git 依赖时调用 git 子进程，环境变量注入可被继承（临时 global 配置文件在 uv 下不生效） |

### merlin（Python / uv/pip 注册表）

安装命令：
```bash
pip install --no-deps "merlin-core==23.8.0" && pip install "numpy==1.26.4" "pandas==1.5.3" "pyarrow==14.0.2" "dask==2023.3.2" "distributed==2023.3.2.1" fsspec "numba==0.59.1" "protobuf==3.20.3" tqdm tensorflow-metadata "betterproto<2.0.0" packaging npy-append-array "pynvml<11.5"
uv venv --python 3.11 $COMPAT_STAGE/venv && uv pip install --python $COMPAT_STAGE/venv/bin/python --no-deps "merlin-core==23.8.0" && uv pip install --python $COMPAT_STAGE/venv/bin/python "numpy==1.26.4" "pandas==1.5.3" "pyarrow==14.0.2" "dask==2023.3.2" "distributed==2023.3.2.1" fsspec "numba==0.59.1" "protobuf==3.20.3" tqdm tensorflow-metadata "betterproto<2.0.0" packaging npy-append-array "pynvml<11.5"
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `ValueError: numpy.dtype size changed ... Expected 96 from C header, got 88` | `uv pip install "numpy==1.26.4"` | merlin-core 23.8 要求 pandas<1.6，而 pandas 1.5.3 是 numpy 1.x ABI 编译的，不能配 numpy 2.x |
| `ImportError: Dask requires version '2.0.0' or newer of 'pandas'` | `uv pip install "dask==2023.3.2" "distributed==2023.3.2.1"` | 2026 年的新版 dask 要求 pandas>=2，必须回退到与 pandas 1.5.3 同期的 2023.3.2 版本线 |
| `ImportError: pyarrow requires NumPy 2.0 or newer, found 1.26.4` | `uv pip install "pyarrow==14.0.2"` | pyarrow>=15 起要求 numpy>=2；14.0.2 是最后支持 numpy 1.26 的版本，补齐这枚钉子后依赖链收敛 |
| `Building rapids-dask-dependency==24.4.0 ... depends on wheel_stub / 解析 dask-cuda==2023.3.2.1 冲突` | `uv pip install --no-deps merlin-core==23.8.0，再显式安装 CPU 运行时依赖（不装 dask-cuda）` | dask-cuda 是 GPU-only 组件且钉死 distributed 版本，CPU 环境不需要；绕过它即消除冲突与 rapids-dask-dependency 源码构建 |

### vescale（Python / uv/pip 注册表）

安装命令：
```bash
uv venv ~/.venvs/vescale --python 3.11
uv pip install --python ~/.venvs/vescale/bin/python torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python ~/.venvs/vescale/bin/python vescale numpy grpcio protobuf mmh3 optree transformers
export COMPAT_STAGE=$(mktemp -d "$WORK/stage-vescale-XXXX")
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `ModuleNotFoundError: No module named 'numpy'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" numpy` | vescale 0.0.1 wheel 的 requires_dist 为空，checkpoint 子模块却直接 import numpy |
| `ModuleNotFoundError: No module named 'grpc'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" grpcio` | mem_server 依赖 gRPC，未在元数据中声明 |
| `ModuleNotFoundError: No module named 'google'（protobuf 生成代码）` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" protobuf` | gRPC 生成模块 mem_file_service_pb2 需要 protobuf 运行时 |
| `ModuleNotFoundError: No module named 'mmh3'` | `uv pip install -p "$COMPAT_STAGE/venv/bin/python" mmh3 optree transformers` | checkpoint planner 依赖 mmh3，另有 optree/transformers 未声明；一次性补齐 wheel 中扫描出的缺失第三方模块 |

### eigen（C/C++ / CMake 源码构建）

安装命令：
```bash
cmake -S eigen -B build -DCMAKE_INSTALL_PREFIX=/usr/local \
-DEIGEN_BUILD_DOC=OFF -DBUILD_TESTING=OFF \
-DEIGEN_BUILD_BLAS=OFF -DEIGEN_BUILD_LAPACK=OFF
cmake --install build
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `cmake_install.cmake:105 找不到 libeigen_blas_static.a / 全量构建 lapack 静态库耗时过长` | `cmake -S eigen -B build -DCMAKE_INSTALL_PREFIX="$COMPAT_STAGE" -DEIGEN_BUILD_DOC=OFF -DBUILD_TESTING=OFF -DEIGEN_BUILD_BLAS=OFF -DEIGEN_BUILD_LAPACK=OFF` | Eigen 为纯头文件库，使用方只需 include；关闭可选 BLAS/LAPACK 静态库构建，避免 O3 编译 lapack 数十分钟，并使 cmake --install 成功 |
| `cmake --install 在仅 configure 未 build 时因缺 libeigen_blas_static.a 失败` | `cmake --install build` | 在关闭 BLAS/LAPACK 的新 build 目录上执行安装，仅安装 include/eigen3 头文件与 CMake 包配置 |

### oneccl（C/C++ / CMake 源码构建）

安装命令：
```bash
git clone --depth 1 https://github.com/uxlfoundation/oneCCL.git
cd oneCCL && git submodule update --init --recursive --depth 1
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DONECCL_BUILD_CPU_PLUGIN=ON -DONECCL_BUILD_TESTS=OFF -DONECCL_LIBCCL_BUILD_FT=OFF -DONECCL_LIBCCL_BUILD_EXAMPLES=OFF -DONECCL_LIBCCL_BUILD_REG_TESTS=OFF -DONECCL_ENABLE_ITT=OFF -DONECCL_TEST_USE_MPI=OFF
cmake --build build -j4
```

| 报错特征 | 修复命令 | 说明 |
|---|---|---|
| `CMake Error at deps/CMakeLists.txt: Missing files for git submodule 'googletest'` | `git submodule update --init --recursive --depth 1` | oneCCL 依赖 deps/{googletest,benchmark,ittapi} 子模块，--depth 1 克隆不会自动拉取 |
| `CMake Error at examples/cpu/CMakeLists.txt:11 (find_package): Could NOT find MPI (missing: MPI_CXX_FOUND)` | `cmake ... -DONECCL_TEST_USE_MPI=OFF -DONECCL_LIBCCL_BUILD_EXAMPLES=OFF` | 默认 ONECCL_TEST_USE_MPI=ON 会编译 MPI 示例并要求 MPI C++ 编译器；CPU 库本身不依赖 MPI，关闭后用 g++ 即可构建 |


## 六、失败包明细（39 个）

| 包名 | 类别 | 根因分类 | 项目类型 | 结论 |
|---|---|---|---|---|
| bang | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| birensupa | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| caffe | AI框架 | dependency | c-cmake（构建文件 CMakeLists.txt，构建子目录 build/） | 4 轮修复后仍安装失败 |
| cann | 开发SDK | unsupported-hardware | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| clara | 解决方案套件 | closed-source | 闭源解决方案套件（无公开构建文件，无 PyPI 发行包） | 无法在本地环境安装验证（闭源 + 需 NVIDIA GPU + 依赖 NGC 容器运行时） |
| corex | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| dtk | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| dust | 其他 | no-source | node（TypeScript monorepo，`package.json` + Next.js，仓库自述 MIT） | 4 轮修复后仍安装失败（源码获取失败） |
| fastertransformer | 后训练 | unsupported-hardware | c-cmake（构建文件 `CMakeLists.txt`，根目录） | 无法安装验证（依赖 NVIDIA CUDA Toolkit 与真实 GPU，本机为纯 CPU 环境） |
| flash-attention | AI框架 | unsupported-hardware | python（`setup.py` + CUDA 扩展；构建时通过 torch CppExtension 编译 C... | 4 轮内不可安装（CUDA kernel 必须用 nvcc 编译，本机无 CUDA 工具链与 GPU） |
| gbdt | 搜推广 | toolchain | python（setup.py + 预编译 C++ 扩展 `gbdt/lib/linux_x86_64/py27/... | 3 轮修复后仍安装失败（该包仅支持 Python 2.7） |
| gpfs | AI训练 | closed-source | 闭源企业级并行文件系统内核模块 + 用户态守护进程（无构建文件，无公开子目录） | closed-source，非软件包安装类条目，未进入修复轮次（0 轮） |
| hamming | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| intel-extension-for-tensorflow | AI框架 | dependency | python（setup.py / pyproject.toml，绑定 TensorFlow 2.15） | 4 轮修复后仍安装失败 |
| llm-d | 推理服务 | no-source | c-make（构建文件 `Makefile`，实际为容器/Kubernetes 部署编排仓库，无编译型源码） | 不可安装（无源码可构建，需 Kubernetes 集群与容器运行时） |
| mindie | 推理服务 | unsupported-hardware | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mindstudio | 开发工具链 | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mindx-dl | 开发工具链 | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mindx-edge | 开发工具链 | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mindx-sdk | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mlc-llm | 推理服务 | no-source（无 wheel）+ toolchain（源码构建需完整 TVM/LLVM 编译） | python + c-cmake（构建文件 `pyproject.toml` + `CMakeLists.txt`... | 复核重试第 6 轮后仍安装失败。**旧报告中的 network 根因已被证伪并修复**（GitHub 子模块可通过 gh-proxy ... |
| musa | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| mxmaca | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| oceanbase | 搜推广 | timeout | c-cmake（`build.sh` + `CMakeLists.txt`，依赖 `deps/3rd` 预编译 e... | 构建超时（依赖初始化未在预算内完成，全量编译资源需求超出本机条件） |
| openrlhf | 后训练 | unsupported-hardware（同时属 compiler/toolchain：缺 nvcc） | python（构建文件 `setup.py` + `requirements.txt`，包名 `openrlhf`... | 无法安装（硬依赖 `flash-attn==2.8.3`，需 CUDA 工具链与 GPU 编译安装） |
| paddlenlp | 后训练 | dependency | python（构建文件 `setup.py` / `pyproject.toml`，包名 `paddlenlp` ... | 4 轮修复后仍安装失败（依赖版本链未收敛，`import paddlenlp` 仍报错） |
| rocm | 开发SDK | unsupported-hardware | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| smartkit | 开发工具链 | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| tensorrt | 推理服务 | unsupported-hardware | 闭源 SDK（Python meta-package `tensorrt`，wheel 由 pypi.nvidia... | 不可安装使用（需 NVIDIA GPU + CUDA 运行时，且 wheel 体积超出磁盘余量） |
| tensorrt-llm | 推理服务 | closed-source | python + C++（CMake，依赖 TensorRT / CUDA / MPI） | closed-source（无 CPU/开源可用路径，按规则快速判定，未消耗 4 轮） |
| tensorrt-llm-backend | 推理服务 | unsupported-hardware（叠加 closed-source 组件） | Triton backend 配置与启动脚本集合（构建文件：`Dockerfile`、`scripts/`；子目录... | unsupported-hardware（依赖 NVIDIA 专有 GPU 栈），未进入 4 轮修复（0 轮） |
| tgi | 推理服务 | toolchain | rust（Cargo workspace，根 `Cargo.toml` + `backends/*`），含 CUD... | 4 轮修复后仍安装失败 |
| topsrider | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| touchrec | AI训练 | unsupported-hardware | python（构建文件 `pyproject.toml` / `setup.py`，依赖 `fbgemm-gpu`... | 4 轮修复后仍安装失败（CPU 环境不可用） |
| tpu-lang | 开发SDK | closed-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| triton-server | 其他 | network + glibc + resource（三重） | c-cmake（CMake + FetchContent 拉取 triton core/common/backen... | 复核重试后仍**未完成安装**。旧报告的「FetchContent 网络失败」根因**已被证实可绕过**（代理注入后 configur... |
| xfastertransformer | 推理服务 | unsupported-hardware | python（构建文件 setup.py/pyproject.toml，仓库根目录） | 注册表安装成功，但运行时立即崩溃，判定为硬件指令集不兼容 |
| xtdk | 开发SDK | no-source | 闭源 SDK / 厂商工具链（无公开构建文件） | 无法在本地环境安装验证（闭源或需专用加速硬件） |
| yi | 其他 | no-source（上游无可安装软件包/打包元数据错误） | python（构建文件 pyproject.toml，根目录，poetry-core；声明包名 yi-models） | 4 轮修复后仍安装失败（上游仓库不可作为软件包安装） |

## 七、失败根因深度分析（39 个）

### 7.1 闭源厂商栈（17 个，43.6%）

这些条目没有公开源码或构建入口，仅通过厂商渠道/商业许可分发，无法在当前环境完成安装验证：

> 注：`cann`、`mindie` 虽同为闭源厂商栈，但报告中根因归类为 unsupported-hardware，统计时计入 7.2，避免重复计数。

| 包名 | 性质与结论 |
|---|---|
| mindstudio / mindx-dl / mindx-edge / mindx-sdk | 昇腾开发工具链/深度学习组件，闭源分发 |
| dtk | 海光 DCU 工具链，闭源 + 专用硬件 |
| corex | 天数智芯加速卡软件栈，闭源 |
| musa | 摩尔线程 MUSA 软件栈，闭源 |
| mxmaca | 沐曦 MACA 软件栈，闭源 |
| topsrider | 燧原科技软件栈，闭源 |
| tpu-lang | TPU 专用语言/工具链，闭源 |
| bang / birensupa / hamming / smartkit | 厂商闭源 SDK/工具链，无公开构建文件 |
| clara | NVIDIA Clara 医疗 AI 套件，仅通过 NGC 容器分发 |
| tensorrt-llm | 依赖闭源 TensorRT SDK、CUDA 与 MPI，无 CPU/开源路径 |
| gpfs | IBM Storage Scale 企业级并行文件系统（内核模块 + 二进制），需商业授权 |

**判定依据**：无公开仓库或仓库无构建入口；包管理器无对应包；官方分发依赖许可证、容器镜像或专用硬件。
**建议**：此类条目应从"软件包安装验证"清单中拆出，单独标注"需厂商环境/商业许可"；替代方案可考虑 vLLM / llama.cpp（替代 TensorRT-LLM）、Lustre / CephFS（替代 GPFS）、ONNX Runtime（替代厂商推理栈）。

### 7.2 GPU / CUDA / 指令集硬依赖（10 个，25.6%）

| 包名 | 失败原因 |
|---|---|
| flash-attention | 构建强制 `CUDAExtension`，报 `nvcc was not found` / `CUDA_HOME not set`，无 CPU 路径 |
| openrlhf | 硬依赖 `flash-attn==2.8.3`，必须 CUDA 工具链与 GPU 编译 |
| fastertransformer | CMake 构建要求 NVIDIA CUDA Toolkit 与真实 GPU |
| tensorrt | `tensorrt-cu13-libs` 约 3.6 GiB，运行时需 CUDA 13 与 NVIDIA GPU，且超出磁盘余量 |
| tensorrt-llm-backend | Triton backend 模型仓库/配置集合，运行前提是 TensorRT-LLM + TensorRT + NVIDIA 驱动 |
| touchrec | 映射到 TorchRec，其 `fbgemm_gpu_py.so` 仅 CUDA 构建，CPU 无法加载 |
| xfastertransformer | 注册表安装成功，但运行时立即崩溃，判定为 CPU 指令集不兼容 |
| cann | 昇腾 NPU 专用工具链 |
| mindie | 昇腾 NPU 推理服务 |
| rocm | AMD ROCm 软件栈，需 AMD GPU |

**判定依据**：构建脚本强制 CUDA、运行时强制加载 GPU 库、或安装包体积超出环境资源。
**建议**：在清单中增加"硬件前提"字段；对 CPU 环境提供替代实现（flash-attention → PyTorch SDPA；TensorRT-LLM → vLLM CPU/llama.cpp）。

### 7.3 无公开可安装源码 / 分发缺失（5 个，12.8%）

| 包名 | 失败原因 |
|---|---|
| dust | `dust-tt/dust` 已 404，组织下无主仓库，主产品已私有化 |
| llm-d | 仓库为容器/Kubernetes 部署编排（Makefile 仅封装部署），无编译型源码，需 K8s 与容器运行时 |
| mlc-llm | PyPI 无可用包（`mlc-llm` / `mlc_llm` / `mlc-llm-nightly` 均 404，`*-cpu` 为 1.2KB 占位 sdist）；官方 wheel 站不可达；源码安装需完整编译 TVM + LLVM（>60 分钟、峰值 >8 GB），超出本机资源 |
| xtdk | 闭源厂商 SDK，无公开源码 |
| yi | 上游 `pyproject.toml` 声明包名 `yi-models`，仓库元数据与发布包不一致，无法作为软件包安装 |

**建议**：mlc-llm 可在 ≥16 GB 内存、≥20 GB 磁盘的机器上按"预编译 TVM → 编译 mlc-llm"路径复验；llm-d 应转为 Kubernetes 集成测试而非包安装验证。

### 7.4 依赖链 / 运行时兼容性（3 个，7.7%）

| 包名 | 失败原因 |
|---|---|
| caffe | 旧版 protobuf / boost / hdf5 / gflags 依赖链与当前工具链不收敛，4 轮修复后仍失败 |
| intel-extension-for-tensorflow | PyPI 2.15.0.3 系列仅发布 XPU/GPU lib；回退 2.15.0.0 CPU 后 `import` 立即崩溃（`Multiple KernelCreateFunc registration`）；本机无 AVX-512，AVX2 后端存在缺陷 |
| paddlenlp | 与 paddlepaddle 版本链未收敛，4 轮后 `import paddlenlp` 仍报错 |

**建议**：caffe 建议使用容器化旧工具链；ITEX 建议在支持 AVX-512 的 CPU 或官方验证过的 TF 版本组合下复验；PaddleNLP 建议锁定 paddlepaddle 与 paddlenlp 的官方配套版本。

### 7.5 工具链 / 语言版本（2 个，5.1%）

| 包名 | 失败原因 |
|---|---|
| gbdt | 仅提供 Python 2.7 的预编译 C++ 扩展，当前环境无 Python 2.7 |
| tgi | Rust 1.99 编译 `metrics 0.23` 触发 E0521（`~0.23` 锁定无法升级），且无 nvcc；官方仅支持 GPU 部署 |

**建议**：gbdt 需 Python 2.7 容器；TGI 建议改用官方 Docker 镜像（需 GPU）。

### 7.6 资源超限（1 个，2.6%）

| 包名 | 失败原因 |
|---|---|
| oceanbase | `build.sh --init` 在 300 秒内未完成依赖下载；官方构建要求 >16 GB 内存与约 1 小时编译，本机仅 7.2 GB |

### 7.7 网络 + glibc + 构建资源（1 个，2.6%）

| 包名 | 失败原因 |
|---|---|
| triton-server | 旧"FetchContent 网络失败"根因已证伪：注入代理后 CMake configure 成功并编译出 `libtritonserver.so`。但仍受三重限制：① PyPI 轮子要求 `manylinux_2_39`（glibc 2.39），本机为 2.38；② 1.12 GB Release 资产下载约 4 KB/s，各代理均超时；③ 即使关闭 gRPC，third_party 仍会构建 grpc（boringssl/bloaty/opentelemetry），编译超过 50 分钟未产出可执行文件 |

**建议**：在 glibc ≥2.39 的发行版或官方容器中使用预编译包；源码构建需预留 ≥1 小时与 ≥10 GB 磁盘。

## 八、共性问题与经验总结

1. **Python 是绝对主体，但非 Python 条目失败率更高**：143 个成功包中 127 个为 Python（88.8%）；Node/Go/C++/厂商二进制的验证路径更长，失败集中在非 Python 的厂商 SDK 与 C++ 构建项目。
2. **镜像与代理决定成败**：GitHub 直连在验证期间多次出现连接重置；APIs、子模块、CMake FetchContent、cargo git 依赖都需要统一的代理注入机制。本轮已将"直连失败即多代理重试"固化为通用流程。
3. **CUDA 轮子陷阱**：torch 系包默认解析到 CUDA 版本，单包 2–3 GB 并连带数 GB `nvidia-*`，曾直接撑爆磁盘并造成 flagtree 误判失败。后续统一改用 CPU 索引/`+cpu` 轮子，并在复核中纠正了该误判。
4. **glibc 2.38 是分水岭**：越来越多项目只发布 `manylinux_2_39` 轮子，openEuler 24.03 无法直接使用；应在验证前检查 wheel tag 与 glibc 版本。
5. **旧项目依赖地狱**：merlin（pandas/numpy/pyarrow/dask 四方冲突）、caffe（protobuf/boost）、gbdt（Python 2.7）、PaddleNLP（框架版本配套）均需"先锁依赖、再装主包"的专用策略；merlin 的成功案例证明这类问题可通过精确锁定依赖组合解决。
6. **验证深度需要显式标注**：部分包只完成"安装 + import"级验证（如 vLLM 使用 CUDA wheel 仅验证导入，CPU 推理需源码构建；MindSpeed/AReaL/kTransformers 的真实训练/推理还需 NPU/GPU）。建议 skill/报告中增加"验证级别"字段：安装级 → 导入级 → 功能级 → 端到端级。
7. **核心概念条目需要映射到具体实现**：DNN→oneDNN、CNN→ncnn、RNN→PyTorch `nn.RNN/LSTM/GRU`、WDL/DCN→DeepCTR、ResNet50→torchvision、rl→HuggingFace TRL、xla→jaxlib、touchRec→TorchRec。映射关系已写入对应 skill，避免"同名无关仓库"。
8. **资源规划是验证的一部分**：4 批并行时磁盘曾在 0–9 GB 波动，导致工具链下载中断并产生假失败。复核时通过清理缓存、限制下载体积、串行化大构建解决；建议后续批次按"重包分散 + 磁盘水位监控"调度。
9. **闭源条目不应计入"安装失败"**：建议在统计中将 17 个 closed-source 条目单列为"不可验证（需厂商环境）"，真实兼容性问题聚焦于剩余 22 个条目。
