## 通过 ml-exp 来云端执行实验运行的规范

关于代码库和指标报告规范请参考 `repo-requirement.md`。

### 环境镜像构建与国内云内网源

在阿里云 PAI 等国内云端执行器上通过 `ml-exp` 构建环境镜像（如 `Docker/Dockerfile.pai`）时，**不要直接用 `uv sync --locked` 从默认源拉取依赖**：

- **原因**：`uv.lock` 会硬编码 `https://files.pythonhosted.org/packages/...` 的下载 URL；在 PAI 构建器内跨境直连 PyPI 往往只有 ~300 kB/s，导致 `nvidia-*-cu12` / `triton` 等数 GB wheel 下载耗时数十分钟甚至超时。
- **推荐做法**：保留 `pyproject.toml` 与 `uv.lock` 作为唯一依赖真相源，但在云端构建用 Dockerfile 中走内网镜像并保留 SHA256 哈希校验：
  1. 将 `apt` 源切换为云内网镜像（注意 Debian 12+ 使用 `/etc/apt/sources.list.d/debian.sources` 而不仅是 `/etc/apt/sources.list`），安装 `uv` 时指定内网 PyPI 镜像（如 `https://mirrors.aliyun.com/pypi/simple/`）；
  2. 先用 `uv export --locked --no-dev --no-emit-project --no-annotate --no-header -o /tmp/requirements.txt` 导出精确锁定版本与 `--hash=sha256:...`（剥离硬编码的 `files.pythonhosted.org` URL）；
  3. 再用 `uv pip install --require-hashes --default-index https://mirrors.aliyun.com/pypi/simple/ --index <extra-index如PyTorch> --index-strategy unsafe-best-match -r /tmp/requirements.txt` 安装。
- **验收**：构建前先在本地对空 venv 跑一次 `uv pip install --dry-run --require-hashes ...` 验证解析无误；构建日志中观察到下载速度显著异常（如 <1 MB/s）时应立即中止并排查镜像源，不要盲等。

### 数据准备

`ml-exp` 虽然支持手动分片数据上传，但是速度受限于 P2P / 中继链路。可以先测试在代码内直接下载数据到远端存储的可行性与速度，再考虑利用 `ml-exp` 将数据上传到远端存储。
