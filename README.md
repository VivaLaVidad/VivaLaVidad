# Hi, I'm Yuan Yuehui (袁跃辉) 👋

**AI Agent Engineer for Game R&D Toolchain & Automated QA (AI 测开)**

聚焦游戏研发管线的 **受控 AI Agent 运行时（Deterministic Harness）**、**UE5 编辑器自动化工具链**、**分层评测基准（Agent Eval）** 与 **蒙特卡洛数值平衡仿真**，致力于用可复现、可审计、Fail-Closed 的工程底座约束大模型不确定性。

---

### Featured Open-Source Projects

> **三端架构矩阵（Golden Triangle）**：`生产端 AegisForge`（研发工具链与自动化评测） · `玩法端 DualBrain-NPC`（60FPS 双脑 NPC 内核与实时沙盒） · `服务端 OpsPilot`（受控多智能体与 CAS/MCP 后端）

- **[AegisForge](https://github.com/VivaLaVidad/AegisForge)** ([![CI](https://github.com/VivaLaVidad/AegisForge/actions/workflows/ci.yml/badge.svg)](https://github.com/VivaLaVidad/AegisForge/actions/workflows/ci.yml) · `v1.2.0-verified` · **455 tests passed** · **[Live Interactive Web Console (`vivalavidad.github.io/AegisForge`)](https://vivalavidad.github.io/AegisForge/)**)
  - **定位**：UE 5.9 游戏 AI Agent 研发工具链、自动化评测平台与国风水墨卡牌肉鸽垂直切片（《聊斋志异·五行铸剑》）。
  - **核心亮点**：SQLite WAL 7 表事务状态机、双桶原子预算预留与物理证据对账、Git Worktree 沙盒隔离、10/10 越权红队拦截、UE 5.9 `MCP + PythonScriptPlugin + AssetRegistry` 实机 PIE 自动化、40 题 `GameBench`（严格 `pass^3 = 75.0%`）、400 局 CRN 成对数值平衡闭环、SSIM 视觉回归（12/12 检出）及 10 份真实故障复盘（`FC-001`~`FC-010`）。

- **[DualBrain-NPC](https://github.com/VivaLaVidad/DualBrain-NPC)** ([![CI & Live Pages Arena](https://github.com/VivaLaVidad/DualBrain-NPC/actions/workflows/ci_and_pages.yml/badge.svg)](https://github.com/VivaLaVidad/DualBrain-NPC/actions/workflows/ci_and_pages.yml) · `v1.0.0` · **18 tests passed** · **[Live Playable Web Arena (`vivalavidad.github.io/DualBrain-NPC`)](https://vivalavidad.github.io/DualBrain-NPC/)**)
  - **定位**：60FPS System-1 / System-2 双脑游戏 NPC 决策引擎（`生产端 AegisForge` · `玩法端 DualBrain-NPC` · `服务端 OpsPilot` 三端协同）。
  - **核心亮点**：`<0.2 ms` 纯血快脑 Utility/动作掩码/滞回防抖反射环、异步慢脑非阻塞战略规划（`1200ms+` 推理零掉帧）、5 规则 `WorldFactGuard` 反吃书防幻觉拦截、艾宾浩斯遗忘记忆流及零依赖实时 Web 战术竞技场。

- **[OpsPilot](https://github.com/VivaLaVidad/OpsPilot)** ([![CI](https://github.com/VivaLaVidad/OpsPilot/actions/workflows/ci.yml/badge.svg)](https://github.com/VivaLaVidad/OpsPilot/actions/workflows/ci.yml) · `v1.0.0` · **328 unit tests passed**)
  - **定位**：企业级受控多智能体协同与标准化 MCP（HTTP JSON-RPC 2.0）服务后端。
  - **核心亮点**：FastAPI + LangGraph `Triage → Diagnostic → Action` 分权状态图、四态 `ToolExecutionLedger` 与 `Idempotency-Key` 调用前落盘、SQLAlchemy 2 `version_id` CAS 乐观锁与租约自愈、Fail-Closed 单事务对账恢复及 SOP 证据溯源。

---

### Core Tech Stack

- **Agent & Eval**: Python 3.12 · LangGraph · MCP (JSON-RPC 2.0) · Tool Calling · Agent Eval (`pass^3`) · Reflexion · AST/Rule Guardrails · OpenTelemetry
- **Game Engine & AIGC Pipeline**: Unreal Engine 5.9 (`PythonScriptPlugin`, `AssetRegistry`, Unreal MCP) · Headless & PIE Automation · ComfyUI Idempotent Workflows · Zero-LLM Texture QA
- **AI QA & Reliability**: Pytest (801 tests across flagship repos) · Paired CRN Monte Carlo Simulation · SSIM Visual Regression · Playwright · FastAPI · SQLAlchemy 2 · PostgreSQL / SQLite WAL

📫 **Contact**: `2977130755@qq.com`
