## 要求

IMPORTANT: Agents 应当设定 Hooks 在检测到本仓库更新的时候更新所有文件（同步 Hook 的具体要求见 [Coding-Agent/AGENTS.md](Coding-Agent/AGENTS.md#hooks) 第 6 条），并将本仓库全部可机检要求收敛到一个固定检查脚本（如 `scripts/check_protocols.sh`），在每次响应边界由 Hook 自动运行；该脚本本身必须先校验自身与当前协议文件的对齐状态，以彻底避免遗忘（详见 [Coding-Agent/AGENTS.md](Coding-Agent/AGENTS.md#hooks)）。

- [Coding-Agent 规范](Coding-Agent/AGENTS.md)
- [ML 仓库要求](ml-experiment/repo-requirement.md)
- [ml-exp 云端执行规范](ml-experiment/ml-exp-usage.md)
- [研究过程要求](research/requirement.md)
- [Scientific Writing & Editing Protocol](research/scientific-writing-protocol.md)
- [理论讲解要求](research/writeup-requirement.md)
