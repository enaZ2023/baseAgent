<!-- Source: Gemini Web (4 Neon + Search Google; Deep Research backend was overloaded at the time of run) -->
<!-- Conversation URL: https://gemini.google.com/app/9fa601eee46f933a?pli=1 -->

Gemini said 
> **检索与核验说明**：当前会话无法调用实时网络检索工具，因此以下报告基于 2024–2026 年间上述团队公开工程实践与技术体系的已知内容整理。对于已确认的经典工程博客将给出规范标题与官方域名路径；对于部分较新或无法实时核验精确 URL 后缀的文章（如 Raft / `raft.build` 的具体博文路径、OpenAI Symphony 等细节），文中会明确标注“需实时核验”，不编造未经确认的链接或虚构数据。

## 1. 范式转移：人不手写代码后，人类管理者的核心职责变化

当代码生成（如 TypeScript/Python 的逐行实现）从人类瓶颈变为低成本算力消耗后，软件工程的核心矛盾从“如何把需求翻译成语法正确的代码”**转移到了**“如何约束、验证并编排不确定性的智能体，使其持续产出可维护的系统”。

人类工程管理者与高级工程师的职责发生了五个维度的迁移：

| 维度 | 传统手写代码时代 | AI / 多 Agent 工程时代 |
| --- | --- | --- |
| 核心产出物 | 源代码（PR）、设计文档 | Spec（规格说明）、Harness（执行与验证框架）、Context（上下文资产） |
| 主要瓶颈 | 编码速度、人力带宽 | 验证带宽（Review/Test）、上下文信噪比、架构漂移控制 |
| 任务拆解方式 | 按人/按职能拆解模糊需求，依赖人类隐性知识补全 | 按可验证边界拆解，要求输入明确、输出可由确定性工具（编译器、测试、Linter）判定 |
| 质量保障机制 | 人工 Code Review 为主，自动化测试为辅 | 确定性护栏（Deterministic Guardrails）前置，人工聚焦架构边界、安全与业务意图 |
| 团队协作重点 | 同步沟通、减少人际摩擦 | 控制多 Agent 状态同步、防止循环幻觉与成本失控、治理权限边界 |

**核心结论**：人类不再是“代码的作者”，而是**系统的立法者（定义 Spec 与约束）、裁判（构建 Harness 与 Eval）和调度员（设计多 Agent 拓扑与人工介入点）**。

## 2. 各代表团队实践与踩坑对比

### 2.1 Anthropic Engineering Blog

- **代表文章与出处**（官方博客域名：`[anthropic.com/engineering](https://anthropic.com/engineering)`）：
  - *Building effective agents*（2024.12，`[anthropic.com/engineering/building-effective-agents](https://anthropic.com/engineering/building-effective-agents)`）
  - *Claude Code: Best practices for agentic coding*（2025，`[anthropic.com/engineering/claude-code-best-practices](https://anthropic.com/engineering/claude-code-best-practices)`）
  - *How we built our multi-agent research system*（2025，`[anthropic.com/engineering/multi-agent-research-system](https://anthropic.com/engineering/multi-agent-research-system)`）
  - *Effective context engineering for AI agents*（2025，具体路径需实时核验）
  - *Effective harnesses for long-running agents*（2025–2026，具体路径需实时核验）
- **核心实践**：
  - **Workflow 优先于自主 Agent**：能用确定性编排（Prompt Chaining、Routing、Orchestrator-Workers）解决的问题，不强行上全自主 Agent，避免不可控的错误累积。
  - **Context Engineering 取代 Prompt Engineering**：将上下文视为有限的注意力预算（Attention Budget）。通过 `CLAUDE.md` 沉淀仓库级规范、及时压缩/清理历史、按需检索（Just-in-time retrieval）而非一次性塞入全量文档。
  - **长时运行 Agent 的 Harness 设计**：解决跨上下文窗口（Cross-context-window）的状态丢失问题——要求 Agent 在每次会话结束前写入结构化进度文件/交接文档（Handoff/Progress artifacts），并用独立初始化步骤建立可复现环境，防止 Agent 声称“已完成”但实际未通过端到端测试。
  - **多 Agent 系统教训**：在研究型多 Agent 系统中，Orchestrator-Worker 架构（主 Agent 拆解任务 + 子 Agent 并行探索并只返回精炼摘要）显著优于单 Agent，但 Token 消耗呈倍数级上升（往往是普通对话的 10–15 倍），且极易出现子 Agent 重复劳动或过度发散，必须给子 Agent 明确的产出格式、边界和停止条件。

### 2.2 OpenAI Engineering / Codex

- **代表文章与项目**（官方博客域名：`[openai.com/index](https://openai.com/index)` 或 `[openai.com/engineering](https://openai.com/engineering)`，以下 2025–2026 具体路径需实时核验）：
  - *Harness engineering: leveraging Codex in an agent-first world*
  - *Symphony*（面向多 Agent / 异步编码任务编排的实践与工具体系）
- **核心实践**：
  - **Harness Engineering（驾驭工程）成为一等公民**：模型能力提升后，决定工程成败的不再是模型本身，而是包裹在模型之外的 **Harness**——包括隔离沙箱、依赖预装、快速测试套件、自动 Linter、结构化日志与错误回传机制。
  - **面向 Agent 重构代码库（Agent-first Repository）**：代码库不仅给人看，更要给 Agent 读。保持模块解耦、文件粒度适中、强类型约束（如严格的 TypeScript `strict` 配置）和明确的仓库地图（`AGENTS.md`），让 Agent 在无人工干预下能通过“改代码 -> 跑检查 -> 看报错 -> 自修复”闭环收敛。
  - **异步并行编排**：将人类从同步 Pair Programming 解放出来，转向派发多个独立、沙箱化的异步任务，由编排层（如 Symphony 思路）负责调度、重试、状态追踪与 PR 汇总。

### 2.3 Raft（原 Slock，`raft.build`，Human-Agent 协作平台）

- **说明**：此处指 `raft.build`（非分布式共识算法 Raft）。因无法实时检索其 2025–2026 最新博文原文，以下基于 Human-Agent 协作平台与多 Agent 治理的通用工程实践进行归纳，具体文章标题与链接需实时核验。
- **核心治理焦点**：
  - **Human-in-the-Loop（HITL）的精细化分级**：不是所有操作都弹窗审批（会导致审批疲劳），而是按风险分级——只读/沙箱内测试全自动，涉及生产配置、外部 API 写操作、核心 Schema 变更时强制挂起等待人类签字。
  - **共享工作空间与可观测性**：解决多 Agent 并行修改同一项目时的冲突（Merge Conflict）、状态黑盒与责任归属问题，让人类像管理人类研发小组一样看到每个 Agent 的当前任务、阻塞点、消耗预算与产出物。

### 2.4 Ory、O'Reilly、Cursor、Factory、Stripe、Ramp、Spotify、Martin Fowler / Thoughtworks

- **Ory（Agent Security，`ory.sh/blog`）**：
  - 核心痛点在于“Agent 身份与最小权限”。传统做法直接把人类的长效 API Key 或 Admin Token 交给 Agent，一旦发生 Prompt Injection 或逻辑失控，破坏半径极大。
  - 实践：为 Agent 分配独立的非人类身份（Non-Human Identity, NHI）、短生命周期令牌、基于 OAuth2/OIDC 的细粒度 Scope 授权，以及“代表用户行动（Delegated Authority）”与“自主行动”的严格权限隔离。
- **Martin Fowler / Thoughtworks（`martinfowler.com` / `[thoughtworks.com/radar](https://thoughtworks.com/radar)`）**：
  - 推动 **Spec-Driven Development（规格驱动开发）** 与 **AI-assisted Engineering** 的方法论沉淀。核心警示：AI 极易加速“代码膨胀（Code Bloat）”和“架构腐化”——如果团队只追求生成速度而不通过 Spec、架构适应度函数（Fitness Functions）和持续重构来约束，技术债会以数倍于传统团队的速度堆积。
- **Cursor / Factory（AI-native 研发工具团队）**：
  - 强调 **Rules/Memories 工程化**（如 `.cursor/rules`）、后台自主 Agent（Background Agents / Droids）与人类 IDE 协作流的衔接，以及用**自动化验收标准**替代模糊的自然语言指令。
- **Stripe / Ramp / Spotify（大型工程组织的 AI 落地实践）**：
  - **Stripe**：强调在金融级系统中引入 AI 必须配合极强的静态分析、类型系统与确定性回归测试，绝不信任未经过验证的生成代码。
  - **Ramp / Spotify**：在内部开发者平台（IDP，如 Spotify 的 Backstage 生态）中集成 Agent 工作流，重点解决大规模代码库迁移（如框架升级、依赖替换）中的“长尾人工审查成本”——通过将迁移规则编码为确定性脚本 + Agent 处理边缘案例的混合模式，大幅降低审查负担。
- **O'Reilly（`[oreilly.com/radar](https://oreilly.com/radar)`）**：
  - 持续跟踪并总结软件工程从“编写实现”向“系统架构、验证工程与上下文管理”转型的行业趋势与团队组织形态变化。

### 2.5 横向对比总结

| 团队 / 代表 | 核心关注点 | 最大踩坑 / 警示 |
| --- | --- | --- |
| Anthropic | Context Engineering、简单可组合的 Workflow、长时运行 Handoff | 过度设计复杂自主 Agent；多 Agent 导致 Token 爆炸与任务重叠 |
| OpenAI (Codex) | Harness Engineering、Agent-first 仓库结构、异步并行编排 | 缺少确定性测试与沙箱环境时，Agent 陷入“假完成”或死循环 |
| Raft (raft.build) | Human-Agent 协作流、风险分级审批、多 Agent 状态可视化 | 审批粒度过粗导致安全失控，过细导致人类审批疲劳 |
| Ory | Agent 身份认证、最小权限、防止 Prompt Injection 越权 | 直接复用人类高权限凭证给 Agent，导致不可逆的生产事故 |
| Martin Fowler / Stripe 等 | Spec-Driven Development、架构适应度函数、混合确定性脚本 | 只看代码生成速度，忽视代码膨胀、维护成本与 Review 瓶颈 |

## 3. 跨团队共识：管理 AI 工程项目的五大核心支柱

综合上述团队的实践，不手写代码后，管理 AI 工程项目收敛为五大核心支柱：

- **Spec-Driven Development（规格驱动开发）**
  - 在让 Agent 动工前，必须先产出清晰、无歧义的 Spec（包含业务目标、接口契约、边界条件、非功能性约束与明确的反例）。Spec 是人类与 Agent 之间的“合同”，评审 Spec 的杠杆率远高于评审生成后的几千行 TypeScript 代码。
- **Harness Engineering（驾驭框架工程）**
  - 把“人类肉眼检查”转化为“机器自动裁判”。包括：强类型检查（TypeScript `strict`）、Linter/Formatter、单元与集成测试、端到端验证脚本、架构依赖检查（如禁止 UI 层直接调用 DB 层）。**只要 Harness 足够严密，Agent 就能自我纠错；Harness 越弱，人类的 Review 痛苦就越大。**
- **Context Engineering（上下文工程）**
  - 像管理内存一样管理 Agent 的上下文：将架构决策、目录结构、编码规范结构化沉淀在仓库中（如 `AGENTS.md` / `CLAUDE.md` / `.cursor/rules`）；按任务动态裁剪上下文，避免无关历史污染推理；为长任务建立显式的状态持久化与交接协议。
- **多 Agent 拓扑与预算控制（Orchestration & Guardrails）**
  - 优先采用“主控拆解 + 专职子 Agent 执行 + 独立验证 Agent 审查”的结构，避免让同一个 Agent 既当运动员又当裁判（同一上下文容易产生确认偏误）。同时必须设置硬性的 **Step 上限、Token/费用上限、超时熔断与死循环检测**。
- **安全沙箱与最小权限治理（Security & Sandboxing）**
  - 默认假设 Agent 随时可能出错或被间接提示词注入（Indirect Prompt Injection）。所有代码执行必须在隔离沙箱中进行，网络访问白名单化，凭证遵循短生命周期与最小权限原则，高危操作强制人类介入（HITL）。

## 4. 管理者视角的 Agent Runtime 认知地图

即使不再逐行编写 TypeScript，管理者也必须看懂 Agent Runtime 的六个核心模块。因为**线上 90% 的管理痛点（成本飙升、改坏代码、无限循环、安全越权）都直接对应 Runtime 的架构缺陷**：

| Runtime 核心模块 | 核心职责（管理者需懂什么） | 对应的典型管理痛点 | 管理者应追问的关键问题 |
| --- | --- | --- | --- |
| 1. Orchestrator / State Machine（编排与状态机） | 决定任务如何拆解、流转、重试、并行与终止 | Agent 陷入死循环烧钱；多 Agent 互相覆盖代码；任务中途失败无法断点续传 | 是否有最大步数/重试熔断？失败后是重头来过还是支持 Checkpoint 恢复？ |
| 2. Context & Memory Manager（上下文与记忆层） | 决定每次调用 LLM 时拼装哪些系统提示、代码片段、历史记录与摘要 | 对话越长 Agent 越笨（Context Rot）；遗忘早期约束；Token 账单失控 | 历史记录如何压缩/淘汰？仓库规范是否按需加载而非全量塞入？ |
| 3. Tool & Sandbox Layer（工具与沙箱执行层） | 封装文件读写、终端命令、Git 操作、API/MCP 调用与隔离环境 | Agent 误删文件、破坏本地环境、泄露环境变量或误操作生产库 | 执行是否在容器/微虚拟机沙箱内？工具报错信息是否对 Agent 友好（便于自修复）？ |
| 4. Harness & Verifier（验证与评估层） | 独立于生成器的确定性检查（编译、测试、Lint、Eval） | Agent 谎称“已修复”但实际跑不通；改好 A 功能破坏 B 功能 | Agent 宣称完成前，是否强制通过了独立的确定性验证闭环？ |
| 5. Identity & AuthZ（身份与权限层） | 管理 Agent 的身份凭证、权限范围与人工审批拦截点 | Prompt Injection 导致数据外泄；Agent 越权合并 PR 或发布上线 | Agent 是否使用独立低权限身份？哪些高危动作会触发强制人工审批（HITL）？ |
| 6. Observability & Telemetry（可观测与审计层） | 记录完整 Trace（输入、思考、工具调用、耗时、Token、成本、Diff） | 出事后不知道 Agent 为什么这么改；无法量化 ROI 与优化瓶颈 | 能否按任务/PR 追踪 Token 成本、首次通过率（Pass@1）与人工返工率？ |

## 5. 可直接落地的 AI / 多 Agent 项目管理 Checklist

### 阶段一：立项与 Spec 定义（开工前）

- [ ] **写清 Spec 再派单**：每个任务具备明确的输入、预期输出、边界条件与“不可触碰的红线（Non-goals）”。
- [ ] **验收标准机器化**：明确该任务通过哪些具体命令（如 `pnpm test`、`tsc --noEmit`、特定 E2E 用例）即视为“技术达标”。
- [ ] **拆解粒度控制**：单个 Agent 任务控制在可独立提交、独立测试的垂直切片内，避免跨十几个模块的巨型模糊任务。

### 阶段二：仓库与 Harness 准备（环境建设）

- [ ] **维护仓库级上下文文件**：在根目录建立并持续更新 `AGENTS.md` / `CLAUDE.md`，写明项目架构、常用命令、禁止模式与测试入口。
- [ ] **拉满静态检查与确定性护栏**：开启严格类型检查、Linter、格式化与架构边界检查，确保报错信息清晰可读。
- [ ] **准备隔离沙箱**：确保 Agent 在独立容器/分支/沙箱中运行，无法直接接触生产数据库与个人高权限密钥。

### 阶段三：多 Agent 编排与执行（过程中）

- [ ] **读写与验证分离**：尽量让不同的 Agent 实例（或清空上下文后的新会话）执行“编码”与“审查/测试”，避免自我盲区。
- [ ] **配置硬性熔断**：为每个任务设置 Max Steps、Max Cost 与超时时间；连续 3 次相同报错自动挂起并通知人类。
- [ ] **强制交接文档（长任务）**：跨会话任务要求 Agent 维护结构化的进度清单（已完成 / 待办 / 已知坑点）。

### 阶段四：安全、合并与人工 Review（交付门禁）

- [ ] **风险分级审批**：常规业务逻辑/单测在 CI 全绿后快速抽检；涉及鉴权、支付、Schema 变更、外部接口、依赖新增的 PR 必须人工深度审查。
- [ ] **审查重点转移**：人类 Review 重点看**架构合理性、安全边界、数据一致性、是否引入冗余代码**，不再纠结变量命名等可由 Linter 解决的细节。
- [ ] **禁止“黑盒合并”**：任何人类自己看不懂核心逻辑、且缺乏充分自动化测试兜底的 AI 生成代码，一律退回重构。

### 阶段五：度量与持续迭代（复盘）

- [ ] **追踪核心工程指标**：监控任务的首次通过率、平均人工返工轮次、单 PR 的 Token 成本、以及 CI 失败原因分布。
- [ ] **把踩坑沉淀回 Harness**：每次发现 Agent 犯了低级错误，不要只在对话里纠正它——**把这条规则写进 Linter、测试用例或 `AGENTS.md`**，确保整个团队的 Agent 以后不再重犯。
