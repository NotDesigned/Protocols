## 通过 ml-exp 来云端执行实验运行的规范

关于代码库和指标报告规范请参考 `repo-requirement.md`。

### 会话更新和反馈

- 会话启动时由 SessionStart 钩子执行一次 `ml-exp session-start`，把非空输出原样交给 Agent。仓库钩子只转交上下文，不解析终端输出，不自行安装版本，也不在 UserPromptSubmit、PostToolUse 或实验命令之间触发更新。没有钩子的环境由 Agent 在会话开始时执行一次。
- 阅读更新说明，检查其中的反馈编号。确认对应修复已覆盖当前场景后，停止使用旧的绕行办法。需要固定客户端时，在启动会话前设置 `ML_EXPD_PIN_VERSION=1`。
- **遇到命令返回成功但行为不符合预期，或不得不采取绕行办法时，必须当场执行** `ml-exp feedback "预期行为、实际结果和绕行办法" --kind bug --run PROJECT/RUN`。使用障碍选 `friction`，改进建议选 `suggestion`，无关具体运行时省略 `--run`。不要粘贴令牌、原始日志、数据样本或带签名的地址。
- 将返回的 `FB-` 编号记入实验记录。无法上报时明确说明，保留脱敏摘要，恢复连接后补报。维护者修复后在对应版本的更新日志中引用该编号，并说明哪些绕行办法可以移除。

### 环境镜像构建与国内云内网源

在阿里云 PAI 等国内云端执行器上通过 `ml-exp` 构建环境镜像（如 `Docker/Dockerfile.pai`）时，**不要直接用 `uv sync --locked` 从默认源拉取依赖，也不要把公网 `mirrors.aliyun.com` 当成内网源使用**：

- **原因（实测）**：
  1. `uv.lock` 会硬编码 `https://files.pythonhosted.org/packages/...` 的下载 URL；在 PAI 构建器内跨境直连 PyPI 往往只有 ~300 kB/s。
  2. `mirrors.aliyun.com` 走的是**公网 NAT**，在 PAI DSW 上总带宽可能被限在 ~1.8 MB/s（3.1 GiB 依赖需 ~28 分钟，容易撞 42 分钟 DSW 构建超时）；而 **`http://mirrors.cloud.aliyuncs.com`** 才是**阿里云 VPC 内网源**（实测 15+ MB/s，17 MiB 依赖仅 1.16s）。
  3. 若混用 `--index https://download.pytorch.org/whl/cu128 --index-strategy unsafe-best-match`，`uv` 会把 `nvidia-*-cu12` 重定向到 `https://pypi.nvidia.com/...` 导致超时。
- **推荐做法**：
  1. **优先使用真正的 VPC 内网源**：`apt`（含 Debian 12+ 的 `/etc/apt/sources.list.d/debian.sources`）和 PyPI 优先探测 **`http://mirrors.cloud.aliyuncs.com`**，不可达再回退 `https://mirrors.aliyun.com`。
  2. **从零构建时拆分 `torch` 与其余依赖（保留 `--require-hashes`）**：用 `uv export --locked --no-dev --no-emit-project --no-annotate --no-header` 剥离硬编码 URL，拆出 `torch`（单独走 PyTorch 源 `--no-deps`）与其余全部依赖（严格只走内网 PyPI `--no-deps`，绝不触碰 `pypi.nvidia.com`）。
  3. **增量分层复用**：如果仓库同项目已有发布在目标 registry（如 `docker.io/adscn/ml-exp@sha256:...`）且包含相同 CUDA/PyTorch/Triton 大层的已验证镜像，优先 `FROM` 该 digest 仅安装差异小包，既避免重下数 GB CUDA wheel，也让 `docker push` 命中 `Layer already exists`。
  4. **构建末加 import 冒烟检查**：在 Dockerfile 最后执行 `python -c "import torch, triton, ..."`，第一时间暴露子依赖版本冲突（例如 `transformers` 对 `huggingface-hub` 的版本约束）。
- **验收**：构建前在本地对空 venv 跑 `--dry-run` 验证；构建日志中观察到下载速度显著异常（如 <1 MB/s）或指向 `pypi.nvidia.com` 时应立即中止并排查。

### 数据准备

- **优先检查共享数据集目录 `/public/datasets/`**：在准备下载或上传数据之前，先在远端运行环境内扫描 `/public/datasets/` 查看已经可用的公共共享数据集（如预训练语料、评测集或已处理分片）；若已有现成数据则直接读取复用，避免重复拉取与占用个人工作区存储。
- **远端直连下载 vs `ml-exp` 上传**：若 `/public/datasets/` 中没有目标数据集，`ml-exp` 虽然支持手动分片数据上传（`ml-exp data`），但速度受限于 P2P / 中继链路；可以先测试在代码内直接下载数据到远端存储的可行性与速度，再考虑利用 `ml-exp` 将数据上传到远端存储。

### 资源调度与闲时算力（PAI `--allocation`）

在阿里云 PAI 等集群上提交多组实验时，应主动利用**闲时资源**提高并行吞吐，避免因配置写死 `guaranteed` 让集群空转：

- **个人角色配额上限**：即使 `ml-exp backend --refresh <executor>` 显示整个 quota 仍有大量空闲卡，PAI 账号本身可能受角色上限约束（如 `Role PAI.AlgoDeveloper.GPU: 8`）。若在实验文件（如 `run.scheduling.allocation`）中写死 `"guaranteed"`，超出个人上限的任务就会一直卡在 `QUEUED`。
- **三种分配模式选择**：
  1. **`allow_idle`（推荐默认）**：同时使用保底配额与闲时资源，可突破单人保底卡数上限实现大规模并行；存在被抢占风险，因此**必须定期保存 checkpoint 并支持通过 `RESUME_DIR` 断点续训**。
  2. **`idle_only`**：仅使用闲时资源，不占用保底配额，适合非紧急扫参和大批量消融。
  3. **`guaranteed`**：仅用于不可接受抢占、且在个人保底卡数上限内的关键长程任务；**不要**在通用实验模板里默认写死 `guaranteed`。
- **实操提示**：
  - 提交前用 `ml-exp backend --refresh <executor>` 查看集群实时余量，按需申请多卡（如 4× H200 配合 `torchrun` DDP）缩短实验迭代周期。
  - CLI 参数 `--allocation allow_idle` 优先级高于 `--file` 中的 `scheduling.allocation`；非交互式取消任务需加 `--yes`（`ml-exp cancel --yes ...`）。

### 提交前的算子优化与吞吐预检

在向云端多卡集群提交新的模型结构或中大规模训练配置前，**先在本地单卡做几步 `fwd+bwd` 吞吐与显存剖析，检查是否存在明显的算子或实现优化空间后再提交配置**，避免把云端算力浪费在低效原型上：

- **重点排查项**：
  1. **消除 Python 逐块／逐槽位循环**：排查热点路径中可向量化（如 `scatter_reduce`、4D 批量矩阵乘）或可合并更新粒度的 Python 内层循环。
  2. **精度与 Tensor Core / Cube 对齐**：确认核心读写与 GEMM 走 `bf16`/`fp16` 矩阵引擎而非意外退化为 `fp32` 向量计算，仅在数值敏感的小维度（如小矩阵求逆、归一化、softmax 归约）保留 `fp32`。
  3. **消除冗余投影与巨型中间张量**：检查是否可复用已有低秩投影、裁剪冗余通道，或用融合／分块算子（如 Triton/FLA kernel、分块交叉熵、融合 RMSNorm/SwiGLU）替代显式展开巨型中间张量。
  4. **显存与 `micro_batch_size` 对齐**：在严格保持 `global_batch_size` 与 `tokens_per_step` 不变的前提下，结合目标卡显存容量调优 `micro_batch_size`，避免大显存卡（如 H200）因过小 micro-batch 受限于 kernel launch 开销。
- **验收**：以同参数规模基线为锚点，本地实测 5–10 步 `fwd+bwd` 的 `step_time`、`tok/s` 与 `peak_mem_gb`；若新结构明显慢于基线且仍有算子优化空间，先完成优化并通过数值等价性单测后再提交云端正式训练。
