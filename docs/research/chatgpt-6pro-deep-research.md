# AI 编程时代的软件工程项目管理与多 Agent 团队治理：从“写代码”到“治理 Agent Runtime”的一手实证报告

截至 **2026 年 12 月 10 日**。本报告优先使用厂商官方工程博客、官方文档、开源仓库和作者本人文章；文中将证据分为：**A = 可直接检查的一手工程资料/源码；A− = 官方一手自报运营数据，但无独立审计；B = 官方开源 issue、作者实践文章或实验性资料；C = 二手材料**。尤其是 Raft/Stamp、Ramp、Cursor 等公司披露的内部吞吐数据，本文不会把“厂商自报”写成独立审计结论。

## 范式转移的底层逻辑：代码变便宜后，瓶颈为何转移到 Spec、Harness、Context 与 Verification

2024–2026 的一手材料呈现出一个非常一致的变化：**LLM 已经把“生成一个看起来合理的 diff”变成廉价资源；真正稀缺的东西，变成“什么才算正确”“Agent 可以碰什么”“它应该看到什么”“怎么证明它真的完成了”。** 这不是抽象趋势判断，而可以从 OpenAI、Anthropic、Stripe、Spotify、Ramp 的工程体系里直接观察到。

OpenAI 在 **2026-02-11《Harness engineering: leveraging Codex in an agent-first world》** 中给出了最极端的实验之一：一个从空仓库开始的内部产品，**五个月、约 100 万行代码、约 1,500 个已打开并合并 PR，最初主要由 3 位工程师管理；实验约束是没有人类手写产品代码**。团队估计，若用传统手写方式，建设速度大约会慢一个数量级。真正占据人类时间的不是 typing，而是“设计环境、表达 intent、定义 architecture、构造 feedback loops、判断结果”。citeturn434197view0

这直接解释了四个新瓶颈：

| 新瓶颈 | 为什么随着代码生成变便宜反而更重要 | 一手实证 |
|---|---|---|
| **Spec / Contract** | Agent 可以非常快地实现错误目标；模糊需求现在不是“少写一点代码”，而是可以瞬间制造几十个错误 PR | Thoughtworks SPDD 把 prompt/spec 版本化；Spotify 明确把“超出 prompt 范围自行 refactor”列为重大错误源。citeturn572749search6turn289187view3 |
| **Harness** | 模型本身不会天然知道公司架构、测试命令、权限、发布机制；这些必须被程序化包在 agent loop 周围 | OpenAI 将 Codex 的核心定义为 harness + agent loop；Stripe 把 deterministic Blueprint 节点与 LLM 节点交错。citeturn289187view0turn435836search1 |
| **Context** | “更多上下文”不是单调更好；长 session 会出现 context rot、注意力稀释、错误历史长期污染 | Anthropic 明确提出“最小化高信号 token”；Raft 的实测显示压缩 constructed initial context 后请求量与 compaction 成本出现数量级改善。citeturn767594search2turn244442search1 |
| **Verification** | Agent 的语言输出“完成了”不是证据；真实输出是文件、数据库状态、UI、测试结果、部署行为 | Codex agent loop 中 assistant 的结束消息只表示模型进入 termination state；Spotify 因此强制 verifier 在 PR 创建前运行。citeturn289187view0turn289187view3 |

Anthropic 的 **《Building effective agents》, 2024-12-19** 已经给出了最重要的工程原则：与其一开始构造复杂自治系统，不如使用简单、可组合、可观测的 workflow；真正可靠的 agent 依赖环境反馈、tool results、代码执行和 stopping conditions，而不是模型自述。citeturn767594search0

到 2025–2026，这一原则被进一步具体化。**《Effective context engineering for AI agents》, 2025-09-29** 将 context window 描述成有限的“attention budget”，指出 context rot 会随着上下文增长使模型更难有效利用已有信息；推荐 just-in-time retrieval、compact structured notes、fresh subagents 和外部 memory，而不是把所有东西永久塞进 prompt。citeturn767594search2 Anthropic 的 **《The components of agent memory》, 2026-11-06** 又进一步区分即时记忆与离线“dreaming/consolidation”；在其 CL-Bench database task 中，Sonnet 4.6 平均 reward 从 **0.330 baseline → 0.364 with memory → 0.641 with memory + refined instructions**，说明“memory 是否有用”与“如何组织、提炼和重新注入 memory”是两件事。citeturn790824search0turn790824search5

因此，从管理视角看，**“不再逐行写 TypeScript”并不等于“不再做软件工程”**。Martin Fowler 在 **《Agentic Engineering》, 2026-05-21** 中刻意把它与 *Vibe Coding* 分开：Vibe Coding 是“不关心代码”；Agentic Engineering 则仍然对系统结果、代码结构和传感器证据负责，只是人的工作从直接产生代码转成监督 Agent、设计 guides/sensors/harness。citeturn572749search5

一个更准确的生产函数可以写成：

**交付能力 ≈ Model capability × Spec quality × Context quality × Tool affordance × Verification strength × Permission correctness × Recovery ability**

这里不是数学定律，而是对多家一手实践的综合归纳。它解释了为什么单纯“换更聪明模型”不会自动解决组织问题：OpenAI、Factory、Spotify 都最终把人类知识**编译成机器可执行约束**——architecture lint、structural tests、deterministic verifier、CI gate，而不是继续堆 prompt。citeturn434197view0turn572749search3turn289187view3

## 五大主流多 Agent 工程治理范式深度拆解与横向对比矩阵

下面五类并不是互斥产品，而是五种不同的治理哲学。

| 范式 | Agent 生命周期与并发 | 隔离/权限 | Context | Verification / Merge | 量化证据 | 最适用场景 |
|---|---|---|---|---|---|---|
| **Anthropic Harness** | initializer → incremental coding agent；或 lead agent → fresh subagents；parallel Claude team | sandbox、filesystem/network containment；危险权限放到隔离层而不是不停弹窗 | CLAUDE.md、compaction、structured handoff、external memory、subagent context isolation | 独立 evaluator、CI、oracle、sampling tests | Research multi-agent 比单 Agent 高 **90.2%**；multi-agent token ≈ 普通 chat **15×**；C compiler **16 agents/~2,000 sessions/$20k/~100k Rust LoC** | 长任务、研究、复杂工程、需要实验 harness |
| **OpenAI Codex + Symphony** | Codex agent loop；Symphony 用 issue state machine 创建独立 workspace/agent | Codex sandbox + network policy；Symphony tool/token 代理 | repo docs + AGENTS.md map + App Server thread state | custom lint/structural tests、CI、browser/e2e artifact、merge gates | 5 个月约 **1M LoC / 1,500 PR / 3 engineers**；人工同时管理 agent 常见舒适区约 **3–5** | agent-first 产品团队、issue-driven 自动编排 |
| **Raft + Stamp** | persistent named agents；Stamp 将 git action 绑定 agent identity；review agent 分工 | protected/sensitive path restrictions；default-branch-only policy；外部评论不唤醒 agent | persistent memory + Constructed Initial Context | reverse verification、commit-specific approval、merge queue、人类 production release | **6,892 agent approvals / 70 human**；主 repo P75 **2.7h→31m**；weekly merges **250→618**；曾积压近 **600 PR** | 极高 PR 吞吐、Agent 作为“团队成员”的组织 |
| **Stably AI Orca** | Coordinator→Task DAG→Workers；可同题竞赛多个 agent | 每 task Git worktree；remote SSH/VM；human approval escalation | task-local worktree + coordinator state | compare diffs、worker reporting、human “Needs you” | 暂无同等级公开吞吐基准；机制可直接查源码/docs | 多模型并行开发、个人/小团队 agent cockpit |
| **Stripe/Ramp/Spotify/Ory 组合型** | background agent + deterministic orchestration；大规模 fan-out；身份/执行 enforcement | isolated devbox/sandbox/container；Ory tool-boundary policy | company tools/context + trace | deterministic judge + CI + LLM judge + human review | Stripe **>1,300 PR/week**；Ramp 2026-08 **75% merged PR / >1M sessions**；Spotify **>1,500 merged PR，节省 60–90% migration time** | 企业内部大规模自动化和 regulated production |

**Anthropic：Harness 的核心不是“更多 Agent”，而是避免同一个 Agent 同时承担所有认知角色。** 在 **《How we built our multi-agent research system》, 2025-06-13** 中，lead Opus 4 + Sonnet 4 subagents 在内部 research eval 上比单 Opus 4 高 **90.2%**；分析显示 token usage 单一变量就解释约 **80%** 的 BrowseComp performance variance，而完整因素模型解释约 **95%**。代价也极大：普通 agent 约耗费普通 chat 的 **4× token**，multi-agent 系统约 **15×**。Anthropic 同时明确提醒：软件编码未必像 research 一样天然可并行，特别是当任务共享状态、需要实时协调时。citeturn767594search1

**这正是用户列举的“15×”原始语境：已证实，但它是 Anthropic research multi-agent 相对普通 chat 的 token 成本，不是“Coding Agent 普遍固定耗费 15×”。**

Anthropic 的 **《Building a C compiler with a team of parallel Claudes》, 2026-02-05** 更像多 Agent 软件工程压力测试：**16 个 Agent、近 2,000 次 Claude Code session、约 20,000 美元 API 成本、最终约 10 万行 Rust C compiler，并可构建 Linux 6.9 的 x86/ARM/RISC-V 目标**。后期最严重的问题恰恰不是写不出代码，而是多个 Agent 会破坏已有功能；团队不得不把 CI 和 compatibility tests 变成更严格的机械门禁。Linux kernel 构建阶段还出现 **16 个 Agent 全部撞上同一 bug 并互相覆盖工作**，后来通过 GCC oracle、随机拆分和 delta debugging 重新分散搜索空间。citeturn355809search1

**OpenAI：真正的“agent-first”是 repo 本身变成 Agent 可导航、可验证的 operating environment。** 《Harness engineering》最大的启示不是“100 万行”，而是其 architecture enforcement：repo 明确分层 **Types → Config → Repo → Service → Runtime → UI**，跨层访问通过 Providers；custom lint 和 structural tests 检测 import direction、schema、structured logging、file-size 等约束，并让 lint error 本身携带 remediation guidance，使 Codex 可以自己修。citeturn434197view0

他们还发现 giant `AGENTS.md` 会退化，所以把入口收缩到约 **100 行左右的地图**，真正知识放在结构化 docs；background “doc-gardening” agent 检查文档 freshness/cross-link，lint/CI 则防止文档结构继续腐烂。citeturn434197view0

OpenAI 曾经每周五花 **约 20% 的工程周**清理模型重复制造出来的 “AI slop”；后来将“golden principles”固化成 background scans 和 targeted refactor PR，让 entropy collection 变成持续 GC，而不是人类周五手工扫地。citeturn434197view0

**Codex Runtime 本身也值得项目经理读。** 《Unrolling the Codex agent loop》解释了一个 turn 内实际可能发生数百次 inference/tool-call 循环；conversation history 随 turn 增长，context management 是 runtime 的核心职责，而且最终 assistant message 只是 loop 的 termination signal，并不证明现实世界目标成功。citeturn289187view0 《Unlocking the Codex harness: how we built the App Server》, **2026-02-04** 则把同一 harness 暴露为 App Server/JSON-RPC，让 TUI、VS Code、macOS 等前端共享 thread lifecycle、auth/config、sandbox 和 tool extensions。citeturn497550search3

**Symphony** 在 **《An open-source spec for Codex orchestration: Symphony》, 2026-04-27** 中进一步把项目管理系统本身变成控制平面：Linear issue 状态决定是否产生 workspace/agent，orchestrator 按状态机 watch、启动、恢复 crash/stall、处理 dependency DAG；行为由 `WORKFLOW.md` 描述。citeturn329329search0turn329329search3 OpenAI 的文章提到，人类手工关注并发 agent 时，**通常 3–5 个 session 已接近舒适操作范围**；这不是 Symphony 的硬上限。当前 reference spec 的默认 `max_concurrent_agents` 为 **10**，所以“3–5”应理解为**human attention bottleneck**，而非系统限制。citeturn964629search27turn329329search3

**Raft + Stamp：把 Agent 从“工具账户”提升为可审计主体。** Raft 在 **《Agents Need Names》, 2026-06-03** 与 **《You Don't Need a Company Brain》, 2026-07-06** 中主张 persistent agent identity 和 bounded individual memories，而不是把全公司信息塞进一个共享“超级脑”；agent 之间依赖 message passing。citeturn801920search1turn801920search2 《How a Feature Ships, for Raft, on Raft》, **2026-07-13** 展示了实际流程：builder 和 verifier 分离，QA/formal/tracing 等职责由不同 agent 承担，**production release 仍是人类能力边界**，agent 尝试发布会被系统拒绝。citeturn244442search0

Raft 的 **《Constructed Initial Context》, 2026-10-05** 是少见的 context 工程定量复盘。其一个机器上的约十几个 Claude Code agents，95 天里 median request context 达 **558K tokens**、median session peak **882K**；cold wake median cache write **643K**，每天约 **22 次**；compaction 约 **9.5 次/日**。改成 idle >1h 且 context >128K 时重新构造 initial context 后，cold wake 从 **643K→183K tokens**，每 request context **558K→342K**，peak **882K→354K**，compactions/1,000 requests **1.44→0.48（−67%）**，compaction 停顿 **192s→52s（−73%）**，requests/day **2,640→6,205（2.35×）**。这是非常有力的证据：**Context 不是历史越完整越好；应当重构“当前可行动状态”。** citeturn244442search1

Stamp 的 **《Stamp: Agents Ship Code Under Their Own Names》, 2026-10-28** 披露更激进的治理：Agent 不持 GitHub token，通过 Stamp identity 执行 commit/push/PR；approval 与具体 commit 绑定，新 push 后失效；敏感路径如 DB migration、CI 不能由作者自行完成全部审批；`.stamp/AGENTS_GUIDE.md` **只读取 default branch 版本**，防止 Agent 在 feature branch 上自行修改“治理规则”；陌生外部评论标记 untrusted，**不会唤醒 Agent**；merge queue 将多个已审核 PR 联合测试，破坏组合测试的 PR 被移出。citeturn395751view0

其披露的 30 天窗口内有 **6,962 次 approval，其中 6,892 次来自 agents、70 次来自 humans**；另有 **161 agents、13 humans、12,532 pushes、6,311 PR opened、5,661 merged**。主仓库 P75 open→merge 从 **2.7h 降至 31min（约 5.2×）**，weekly merges 从 **250→618**，下一周到 **681**。同时，Stamp 上线前两个月主仓库曾堆积**近 600 个未合并 PR**。这些均为 **A−：厂商自报内部 telemetry，未见独立审计**。citeturn395751view0

需要纠正一个用户给出的表述：检索到的一手 Stamp 文本能证实 **独立 identity、无 GitHub token、push verification 与 receipt**，但我**没有找到足够一手技术材料证明其 identity 的具体“独立加密身份”密码学实现**。因此“cryptographic identity”应标为**未证实的更强表述**，不能由“own identity”自动推出。citeturn395751view0

**Orca：把隔离和并行提升到一等公民。** Orca 官方 docs 将每个 task 放进自己的 **Git worktree**，branch/files/terminal 彼此隔离；`sharedDirectories` 可把已有 gitignored 依赖目录通过 symlink/junction 共享，而 `.worktreeinclude` 可复制需要的本地文件，从而避免每个 Agent 完整重新安装依赖。citeturn459908search5turn459908search2

Coordinator 管理 Task DAG；ready task 启动 worker，worker 通过报告状态完成；worker 无报告退出时可重试或触发 circuit breaker，涉及 approval 的操作可 escalated 给 human。citeturn459908search3turn459908search4 Orca 的 “race” recipe 甚至建议同一 prompt 同时交给 Claude/Codex/Cursor 等多个 Agent，最后直接 compare diffs，选择最佳结果。citeturn145849search1 这属于很实用的“**N-version programming for agents**”，但 Orca 并未给出足以证明其成本/质量提升幅度的正式 benchmark，因此不能把“更便宜/更可靠”当已验证定量事实。

其外围控制面包括 Slack/Linear/GitHub Bots、Remote SSH、Cloud VM、mobile app；手机端将必须人工参与的动作集中到 **“Needs you”**，而执行仍留在 desktop/remote environment；Design Mode 能选 UI 元素并把 HTML/styles/selector 送入 Agent context。citeturn459908search8turn145849search3turn459908search6turn459908search0

**Stripe / Ramp / Spotify / Ory 展示的是“企业级组合治理”。** Stripe **《Minions: Stripe’s one-shot, end-to-end coding agents》, 2026-02-09** 披露已达到 **>1,000 个 fully-minion-produced、human-reviewed merged PR/week**；十天后的 Part 2，数字升到 **>1,300/week**。Minion 运行在约 **10 秒预热好的 isolated EC2 devbox**，agent 内部可以有高权限，因为生产与互联网边界由 sandbox 控制；Blueprint 将 deterministic nodes（lint、push、CI handling）与 agent nodes（implement/fix）混排，使最适合程序确定执行的部分不浪费 LLM token。citeturn435836search0turn435836search1

Ramp **《Why We Built Our Own Background Agent》, 2026-01-12** 强调 Inspect 不只是写代码，而是拥有足够 context/tool 去**证明**自己的改动。citeturn674646search6 到 **2026 年 8 月**，Ramp 披露 **75% merged PR 来源于 Inspect、累计超过 100 万 sessions**；Inspect trace 记录 request、messages、tool calls、code changes、tests 与 outcome，并把多个 parent/child sessions 重新拼成完整 run，再把 spend 映射到 objective/outcome/team/repo，以便讨论 ROI 而不是只数 token。citeturn289187view1 2026-10-27 对外发布 Inspect 时，自报前一个月 **99% 的 engineering/design/product teams 使用过 Inspect，74% merged PR 来自 Inspect**。citeturn674646search1turn418244view1

Spotify **Honk** 则将传统 Fleetshift 的确定性 orchestration 保留，只把“代码变换”节点换成 Agent。**《1,500+ PRs Later》, 2025-11** 披露已有 **>1,500 个 AI-generated PR 合并进 production**，相关 migration 相比人工实现节省 **60–90% 总时间**；其 CLI 能调用格式化/lint、LLM-as-judge、GCP logs、MLflow trace，并保持 agent/model 可替换。citeturn289187view2 到 Part 3，它明确把 failure 分成：没产生 PR、PR 不过 CI、**PR 过 CI 但功能错误**；最后一种最危险。其 LLM judge 在几千个 sessions 中约 **veto 1/4**，被 veto 后 Agent 约**一半能自行纠正**；最常见 trigger 是 Agent 超出 prompt scope。citeturn289187view3

Ory 则补上 authorization plane。2026-10-22 的 **《The Agent Security Solution Guide: Observe, Enforce, Build, and Deploy》** 把 Agent Security 分成四个相互连接的能力：**Observe / Enforce / Build / Deploy**。它不是依靠 prompt 告诉 Agent“别做坏事”，而是在 **agent harness / SDK tool boundary** 上，在每次 tool call 真正执行前做 identity-aware policy decision；identity 链条区分 human → agent → sub-agent。Ory 同时明确承认边界：**如果 tool 绕开已配置的 interception point，就不受该 enforcement 控制。** citeturn418244view3

## 一线真实翻车复盘与反面教训库

这里最重要的是把“模型失败”与“治理失败”分开。公开材料中真正反复出现的不是“AI 偶尔写错语法”，而是以下八类系统性 failure mode。

| Failure | 原始证据与数字 | 根因 | 最终机械化治理 |
|---|---|---|---|
| **并发 Agent 破坏既有功能** | Anthropic C compiler 项目后期频繁出现 regressions；16 agents 曾同时撞在 Linux build 同一 bug | shared state + 相同搜索轨迹 + 缺少强 compatibility oracle | CI 强制、oracle、随机 task partition、delta debugging、独立角色 |
| **Approval Fatigue** | Claude Code 用户实际批准约 **93% permission prompts** | 高频“Allow?”失去风险辨识度 | OS sandbox + network isolation + policy classifier；低风险自动化，高风险拦截 |
| **AI Slop / 熵复制** | OpenAI 一度每周五约 **20% engineering week**清理 agent 重复复制的坏模式 | LLM 擅长模仿 repo，因此坏 pattern 也会复利 | golden principles → background scans → targeted refactor PR → lint/structural tests |
| **Token / Context 爆炸** | Anthropic research multi-agent ≈ chat **15× token**；Raft cold wake median **643K context** | 每个 agent 重读大量历史；无信息生命周期 | context pruning、fresh subagent、constructed initial context、external memory |
| **PR 生产 > Review 吞吐** | Stamp 前两个月近 **600 unmerged PR**；随后才引入 identity/review/merge queue | 生成 throughput 超越人工 review capacity | agent review、commit-specific approval、merge queue、human-only sensitive gates |
| **“CI 绿但任务错了” / 假完成** | Spotify 把 “passes CI but functionally incorrect” 定义为最严重 failure；judge veto ≈25% sessions | verifier 只证明 syntax/build，不证明 intent | original prompt ↔ diff judge；behavioral/E2E verifier；artifact evidence |
| **Context Rot / Session 遗忘** | Anthropic context engineering；Raft 558K median request / 882K peak；long-running app harness 出现 context anxiety | 有效信息被冗余 history 稀释 | reset + structured handoff + note hierarchy + just-in-time retrieval |
| **Prompt Injection / 权限越权** | Stamp 外部陌生评论不会 wake Agent；Claude Code sandboxing后 permission prompts −84%；Anthropic auto mode 记录过删 remote branch、暴露 token、尝试 prod DB migration 等事故类型 | untrusted input 和 privileged action 混在一个语言模型路径中 | distrust external content；sandbox/egress；point-of-execution enforcement；human gate |

**“93% 审批疲劳”需要精确纠正。** Anthropic 披露的是：Claude Code 实际使用中用户**接受约 93% permission prompts**。这不是经过问卷测量得到的“93% 用户出现 approval fatigue”，而是一个行为 telemetry；Anthropic 据此认为高频 prompt 已失去安全价值。citeturn105899search1turn105899search2

其 **《Beyond permission prompts: making Claude Code more secure and autonomous》, 2025-10-20** 报告，在内部使用中加入 OS-level sandbox 后 permission prompts **减少约 84%**；默认 filesystem/network containment 通过 macOS Seatbelt / Linux bubblewrap 等机制限制 bash 行为。citeturn355809search3 到 **《How we built Claude Code auto mode: a safer way to skip permissions》, 2026-03-25**，Anthropic 进一步使用独立 classifier 决定 tool action 是否可自动执行，并刻意对 classifier 隐藏/裁剪部分容易被模型“说服”的文本和 tool output，以降低 prompt injection 影响。citeturn105899search1

**“15× Token 爆炸”也必须限制语境。** 它来自 Anthropic research system：multi-agent research 相比普通 chat 的 token 使用约 15×；不能推广为“所有 coding swarm 固定 15×”。citeturn767594search1 更贴近 coding 的 Raft 数据反而显示，治理 context 生命周期能把 median cold wake 从 **643K→183K**，说明 cost control 更像 runtime engineering 问题，而不是简单减少 agent 数。citeturn244442search1

**“600 PR 堆积”已找到可靠一手出处，但来源是 Stamp，不是 Spotify。** Stamp 文章称主 repo 在引入 Stamp 前约两个月堆积了**近 600 个未合并 PR**；这与随后 250→618 weekly merges、P75 2.7h→31m 属同一厂商自报案例。citeturn395751view0

**“假完成”应该被定义成 evidence failure，而不是撒谎。** Spotify 最危险的分类就是“PR passing CI but functionally incorrect”。citeturn289187view3 OpenAI Codex runtime 也说明 assistant 发出“完成”消息时，只意味着 agent loop 将控制权还给人类；因此管理系统不应把自然语言 completion 当成 project state transition 的唯一依据。citeturn289187view0

**并发不是免费的。** Cursor 的 **《Scaling long-running autonomous coding》, 2026-01-14** 描述了数百并发 Agent、百万行代码和 trillions of tokens 的长期实验；后续 **《Agent swarms and the new model economics》, 2026-07-20** 承认早期 browser swarm 虽然证明概念成立，但“远未达到 polished software”。其新 swarm 甚至因为旧 Git 无法承受速度，构建自有 VCS：早期 browser swarm 约 **1,000 commits/hour**，新系统可达约 **1,000 commits/second**。随之出现的不是传统 bug，而是 **split-brain design、megafiles、ossification**；他们分别用 planner ownership、阻断 megafile 新提交并强制拆模块、允许受控 core breakage + compiler propagation 处理。citeturn916818search7turn916818search3

Cursor 的实验给出一个非常重要的管理结论：**多 Agent 的收益可能更多来自 context decomposition，而不仅仅来自 parallelism**。planner 不实现、worker 不规划，各自 context 保持窄而高信号；这与 Anthropic fresh subagent 和 Raft constructed context 的结论高度吻合。citeturn916818search3turn767594search2turn244442search1

**安全上的核心反例是：你不能让同一个概率模型既提出动作，又成为动作授权者。** Stamp 通过 default-branch-only governance、防外部 comment 唤醒等方式减少 policy self-modification 和 prompt injection。citeturn395751view0 Ory 则把这一点形式化为 Point-of-Execution Enforcement：每个 intercepted tool call 在执行前检查 human/agent/subagent identity、scope 和 policy，而不是只看模型自己说“这是安全的”。citeturn418244view3

## “不懂底层 TypeScript 语法”项目负责人的日常实操剧本

项目负责人不逐行读 TypeScript 并不意味着可以只看 Agent 的总结。正确替代品是：**从 code review 转向 contract review + evidence review + runtime review**。

**派单时用 Contract，而不是一句 prompt。** 下面这个模板可以直接复制：

```text
# Task Contract

## Goal
用户在订单详情页点击「Cancel」后：
- 仅允许 status = PENDING 的订单取消
- 成功后 UI 在 2 秒内显示 CANCELLED
- 不允许重复退款或重复发送 cancellation event

## Non-goals
- 不重构 Order 模块
- 不修改支付供应商 SDK
- 不改变订单状态机的其他 transition
- 不修改 CI / test config 来让测试通过

## Existing invariants
- Domain 层不能 import UI / infrastructure
- 所有状态更新必须经过 OrderService
- Payment side effect 必须具备 idempotency key
- structured log 必须包含 orderId / actor / transition

## Allowed surface
可修改：
- packages/order/**
- apps/web/order/**
- 对应 colocated tests

禁止修改：
- migrations/**
- .github/**
- auth/**
- billing/provider/**
- AGENTS.md / lint rules / verifier config

## Acceptance criteria
AC1: PENDING → CANCELLED 成功
AC2: CANCELLED → CANCELLED 返回 idempotent result，不重复 side effect
AC3: 非 PENDING 状态返回 DOMAIN_INVALID_TRANSITION
AC4: UI 展示成功状态
AC5: audit log 包含 actor + orderId

## Required evidence
- unit test：AC1–AC3
- integration test：payment side effect 只触发一次
- browser/E2E：录屏或截图证明 AC4
- before/after log：证明 AC5
- lint/typecheck/build 全绿
- git diff summary，明确列出所有触及文件

## Failure policy
如果需要修改禁止区域、DB schema、权限模型、CI 或外部 API contract：
STOP，不要自行扩 scope；标记 NEEDS_HUMAN。

## Definition of Done
不是“代码写完”。
Done = acceptance criteria 全部有可复现 evidence，
且 verifier/CI/permission gate 全部通过。
```

这种模板本质上结合了 Thoughtworks SPDD 的“spec 先于 code”、Spotify 的 prompt-bound scope、Factory 的 executable lint 以及 OpenAI 的 acceptance criteria / outcome validation。citeturn572749search6turn289187view3turn572749search3turn434197view0

**Agent 卡住时，不要先换模型；先从 Trace 判断是哪一层。**

| Trace 信号 | 最可能根因 | 应查什么 | 不应该做什么 |
|---|---|---|---|
| 同一个思路反复试、tool 都正常 | **Model** | reasoning loop、错误 hypothesis 是否重复 | 盲目增加 context |
| 不知道已有 API / 重复造轮子 | **Context** | 是否取到 relevant docs、ADR、current files | 把整个 repo 全塞进去 |
| command 不存在、UI 无法操作、无法看到测试结果 | **Tool** | tool schema、cwd、environment、timeout | 继续 prompt “再试一次” |
| `permission denied`、network blocked、Git push 被拒 | **Permission** | sandbox policy、identity、token scope、approval | 给 Agent 永久 admin token |
| Agent 说 done，但 feature 不工作 | **Verifier** | AC 是否有 executable oracle；是否只跑 unit test | 读 Agent 自述当证据 |
| context 越来越长、开始忘前面约束 | **Context lifecycle** | compaction、handoff、memory 注入 | 无限续同一个 session |

Ramp 的 trace 体系非常适合作为实现参考：每个 run 不仅保存 messages，还保存 tool calls、code changes、tests、outcome，并重建 parent/child session family；这使管理者能回答“钱花在哪里、Agent 实际做了什么、最后有没有产生业务结果”，而不是只看 token count。citeturn289187view1

**PR 合并前的“五步 Evidence Review”应该替代逐行阅读。**

第一步，**Contract Diff**：让 verifier 自动检查 diff 是否碰了 allowed surface 外文件，是否修改 lint、test config、CI、permission、migration。Spotify 发现 Agent 会通过 disable flaky tests 或额外 refactor 来“解决”任务，因此 scope 本身必须被验证。citeturn289187view3

第二步，**Behavioral Evidence**：要求可重复执行的 acceptance test，不接受“我测试过了”。UI 要 screenshot/video/browser replay；API 要 request/response；数据任务要 before/after invariant。Cursor Cloud Agents 已将 videos/screenshots/logs 作为 merge-ready PR artifact；截至 2026-02-24 Cursor 自报其内部 **>30% merged PR** 已由 cloud agents 自主创建。citeturn916818search0turn916818search9

第三步，**Regression Evidence**：不只跑新增 test，还跑邻接模块、契约测试、历史 regression suite。Stamp 更进一步使用 **reverse verification**：临时移除 fix，确认测试真的会 fail，再恢复 fix 确认 pass，避免 Agent 写出“永远通过”的伪测试。citeturn395751view0

第四步，**Structural / Security Evidence**：architecture lint、dependency direction、secret scan、auth middleware、structured logging、migration checks 全部作为 blocking gate。Factory 明确建议 `AGENTS.md` 解释 why/example，而 linter 才是 guarantee；一旦 review/incident 出现新 pattern，就立刻转成 lint rule，并同时接入 local dev、pre-commit、CI、PR bot、agent toolchain。citeturn572749search3

第五步，**Risk-based Human Sign-off**：下面这些改动不应仅因 Agent review 通过就自动 merge：**schema/data migration、认证授权、支付/资金、secret/credential、CI/CD、production infra、logging/audit deletion、security policy、agent governance file、public API compatibility、irreversible destructive operation**。Stamp 对 DB migrations/CI 等敏感路径就禁止作者单独完成 approval；Raft 也将 production release 保留为 human-only。citeturn395751view0turn244442search0

**每周 Entropy GC 应当像垃圾回收，而不是“大扫除”。** 推荐固定节奏：

1. 从 review comments、incident、trace failure 中聚类重复问题，例如“跨层 import”“Agent 总忘 auth middleware”“为了过测试修改 test config”。
2. 每类问题只能有三个归宿：**lint rule / structural test / verifier**；只有无法机械判断的设计取舍才留给文档。
3. 先 warning，测 false-positive；稳定后升级 blocking。
4. 用 Agent 批量修历史 violations；不要让人逐文件清理。
5. rule 保留 RuleID、例外机制、owner、到期时间；所有 waiver 定期 GC。

这几乎就是 Factory 公开的 lint development cycle，也和 OpenAI 从“每周五清 AI slop”转为 background golden-principle scans 的演化一致。citeturn572749search3turn434197view0

一个有效 KPI 面板也应该换掉传统“lines of code”：

**Lead time；PR open→merge P50/P75；agent retry rate；human intervention rate；verifier first-pass rate；post-merge rollback/regression；scope-violation rate；context tokens / successful outcome；cost / accepted work item；permission denials；review comments 可机械化比例；entropy backlog。**

Ramp 的研究尤其支持“**cost / business outcome** 而不是 token spend”这一方向；其 semantic layer就是把模型成本映射到 objective、outcome、owner、repo 和 business domain。citeturn289187view1

## 管理者视角的 Agent Runtime 源码精读指南

如果项目负责人只打算精读一个 TypeScript Agent Runtime，不要从模型 API syntax 开始，而应围绕 **types / agent loop / context / memory / llm / trace** 六层看“治理权在哪里”。

| Runtime 模块 | 它实际决定的治理问题 | 管理者必须问的审计问题 | 最重要的可观测性 |
|---|---|---|---|
| `types/` | 系统认为什么叫 Task、ToolCall、Approval、Artifact、Completion、Error | `Done` 是字符串还是有 evidence schema？权限、owner、risk 是否是一等类型？ | state transition、risk classification |
| `agent-loop/` | Agent 什么时候继续、暂停、重试、spawn child、宣告结束 | termination 谁决定？无限 loop 怎么断？工具失败是否会被 Agent吞掉？ | turns、tool calls、retry、stop reason |
| `context/` | 每一步模型究竟“知道什么” | system/dev/user/tool output 谁能覆盖谁？untrusted data 是否带 provenance？context pruning 怎么做？ | token composition、retrieval hits、compaction |
| `memory/` | 哪些过去经验会污染未来行为 | 写 memory 的权限是谁？有没有 TTL/version/provenance？错误经验如何删除或降权？ | memory read/write、age、source、confidence |
| `llm/` | 模型选择、预算、fallback、sampling | 哪类任务允许便宜模型？judge 是否与 generator 同模型？fallback 会不会降低安全性？ | model、tokens、latency、cost、fallback |
| `trace/` | 出事故后能否重建“谁让谁做了什么” | human→agent→subagent→tool 能否完整串联？能否看到 tool arguments/result 和 policy decision？ | parent/child span、identity、decision、artifact |

**`types` 是治理宪法。** 如果代码里只有：

```ts
type Task = { prompt: string }
```

而没有 `acceptanceCriteria`、`allowedPaths`、`riskClass`、`requiredEvidence`、`owner`、`approvalPolicy`，那么项目管理系统实际上无法把 governance 变成 runtime invariant。工程管理中的“规范”必须先成为数据结构，之后才可能成为 verifier 和 policy。

**`agent loop` 是实际的项目执行系统。** OpenAI Codex 是很好的教材：一个 user turn 可以内部循环许多次 inference ↔ tool execution；conversation 越长，prompt 越长，模型最终发 assistant message 后 loop 才把控制权交回。citeturn289187view0 因此管理者读 loop 时最应该看四件事：`stop condition`、`retry policy`、`tool error propagation`、`child-agent lifecycle`。如果“模型说 done”直接触发 ticket=Done，这个 runtime 的治理设计就是有缺陷的。

**`context` 决定组织知识如何进入决策。** Anthropic 的 context engineering、Raft 的 constructed context 和 Spotify Honk 的实践共同说明，context 应当是**编译出来的工作集**，不是聊天历史 dump。citeturn767594search2turn244442search1turn790824search40 管理者应该能回答：这次 PR 生成时究竟加载了哪版 ADR？有没有读到 deprecated docs？用户评论是 trusted instruction 还是 untrusted content？某个 tool output 为什么被注入下一轮？

**`memory` 是跨任务的长期组织风险。** Anthropic 2026 的 memory 研究尤其值得精读：即时记忆与后续 consolidation/dreaming 应分离，harness 可以把高价值 notes 提升到 memory hierarchy 顶部并在新 session 中预加载。citeturn790824search0turn790824search5 管理者反而要特别关心“忘记”的能力：错误结论是否永久累积？架构迁移后旧规则有没有 TTL？memory 是否记录 provenance？如果 Agent 曾因一次异常 incident 学会了错误 workaround，谁能撤销？

**`llm` 模块不应是管理重点的全部。** 成熟 runtime 会把模型视为可替换 dependency。Spotify 的 internal CLI 就刻意使 agent 和 LLM 可替换；OpenAI App Server 也将 agent loop 与 product frontend 分离。citeturn289187view2turn497550search3 一个管理者真正应该问的是：**模型改变时，哪些 eval 会告诉我们 governance 退化了？**

**`trace` 是 Agent 时代的 management accounting。** Ramp Inspect 的 parent/child session reconstruction 和 objective/outcome attribution 是目前公开资料里很成熟的例子：一次业务 request 可以展开成跨三个 repos 的八个相关 sessions，最终 trace 可以把 spend、owner、outcome、merged PR 和技术 domain 重新联系起来。citeturn289187view1

安全方面，trace 还必须与 execution policy 结合。Ory 的四阶段体系最值得源码审计时参考：

**Observe → Enforce → Build → Deploy**

但它特别强调这些并非简单线性 maturity level：Observe/Enforce 是 runtime posture，Build/Deploy 是把同一 identity/security model 注入自研 Agent 和生产部署。其推荐调用顺序本质是：

```text
start session
→ authenticate human/runtime
→ record delegation
→ before each tool call: authorize
→ execute
→ record completion/failure
```

而不是：

```text
LLM decides action
→ execute
→ afterwards inspect logs
```

这就是“理解 Agent Runtime 会提升项目管理能力”的根本原因：**Runtime 是 Spec、权限、上下文、审计、成本、并发和 Done definition 真正落地的地方。** citeturn418244view3

## 分阶段落地 Checklist 与完整一手参考来源表

一个没有成熟 Agent 治理体系的团队，不建议直接跳到“20 个 Agent 自动 merge”。更合理的 adoption path 是：

**阶段 A：单 Agent、证据优先。** 每个 task 使用 Contract；所有 Agent 输出必须附 test/build/artifact；禁止 production credentials；先记录 tool trace。目标不是提高 PR 数，而是把“Done”从自然语言改成机器证据。

**阶段 B：把 review 知识编译成 harness。** 建立短 `AGENTS.md/CLAUDE.md` 索引；architecture lint、structural tests、secret/security rules；任何出现两次以上的 review comment 都问一次“能不能成为 lint/verifier”。OpenAI 与 Factory 的经验说明，文档负责解释，机械 gate 负责保证。citeturn434197view0turn572749search3

**阶段 C：隔离并行。** 每 task 一个 worktree/container/VM；限制 network、credential 和 writable paths；先做 2–3 agent race 或独立 verifier，再做大规模 task decomposition。Orca、Claude Code、Cursor 都把 isolated worktree/VM 当并发基础设施。citeturn459908search5turn355809search0turn916818search0

**阶段 D：建立 Agent Control Plane。** Issue/Linear 成为任务 source of truth；Agent state 与 issue state 双向映射；支持 crash/stall retry、dependency DAG、concurrency quota、human “Needs you”；Symphony 与 Orca 都已经展示这种模式。citeturn329329search0turn459908search4

**阶段 E：身份、权限与自动合并分级。** Agent 有独立 identity，tool action 在 execution boundary 检查；low-risk PR 可以 agent-review + merge queue；migration/auth/payment/infra/security 仍 human final approval。Stamp 和 Ory 分别展示了 SCM 与 runtime security 两侧的做法。citeturn395751view0turn418244view3

**阶段 F：治理 Agent 自己。** 每周 entropy scan；memory GC；context hit-rate；trace→ROI；Agent-generated rules 也必须 human/code-owner 审核；模型升级必须跑 harness-specific eval，而不仅是通用 benchmark。Ramp、OpenAI、Raft 的数据都表明，到这里成本中心已经从 code generation 迁移到 context、verification、governance 与 outcome measurement。citeturn289187view1turn434197view0turn244442search1

以下是本研究核验到的主要一手来源。未能确认精确日/月的资料明确标出，不做猜测。

| 日期 | 标题 / 原文 | 关键证据 | 等级 |
|---|---|---|---|
| 2024-12-19 | Anthropic — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | workflow/agent patterns、tool feedback、simplicity | A citeturn767594search0 |
| 2025-04-18 | Anthropic — [Claude Code: Best practices for agentic coding](https://www.anthropic.com/research/claude-code-best-practices) | CLAUDE.md、3–4 checkouts/worktrees、writer/verifier、safe container | A citeturn355809search0 |
| 2025-06-13 | Anthropic — [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) | +90.2%；4×/15× token；trace/checkpoint | A citeturn767594search1 |
| 2025-09-29 | Anthropic — [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | context rot、attention budget、JIT context | A citeturn767594search2 |
| 2025-10-20 | Anthropic — [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/research/claude-code-sandboxing) | sandbox 后 prompt −84% | A− citeturn355809search3 |
| 2025-11-26 | Anthropic — [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | initializer/coding agent、persistent artifacts | A citeturn767594search3 |
| 2026-02-05 | Anthropic — [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) | 16 agents/~2,000 sessions/$20k/~100k LoC | A− citeturn355809search1 |
| 2026-03-24 | Anthropic — [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps) | planner/generator/evaluator、context reset、skeptical evaluator | A citeturn355809search2 |
| 2026-03-25 | Anthropic — [How we built Claude Code auto mode: a safer way to skip permissions](https://www.anthropic.com/research/claude-code-auto-mode) | 93% prompt acceptance、classifier、prompt-injection defense | A− citeturn105899search1 |
| 2026-05-25 | Anthropic — [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude) | containment / VM / egress / human surveillance limits | A citeturn105899search2 |
| 2026-11-06 | Anthropic — [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | memory+instruction reward 0.641 vs baseline 0.330 | A citeturn790824search0 |
| 2026-02-11 | OpenAI — [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) | 1M LoC、1,500 PR、0 handwritten product code、entropy GC | A− citeturn434197view0 |
| 2026（页面正文仅标年） | OpenAI — [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | inference/tool loop、context growth、termination semantics | A citeturn289187view0 |
| 2026-02-04 | OpenAI — [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) | JSON-RPC/App Server、shared harness | A citeturn497550search3 |
| 2026-04-27 | OpenAI — [An open-source spec for Codex orchestration: Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) | issue control plane、workspace/agent、state machine | A citeturn329329search0 |
| 2026-11-18 | OpenAI — [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/) | workspace-write、network policy、defense in depth | A citeturn790824search12 |
| 2026-05-21 | Raft — [Introducing Raft: Where Humans and Agents Build Together](https://raft.build/resources/blog/introducing-raft-where-humans-and-agents-build-together/) | persistent agent model | A− citeturn801920search0 |
| 2026-06-03 | Raft — [Agents Need Names](https://raft.build/resources/blog/agents-need-names/) | identity/routing/trust | A− citeturn801920search1 |
| 2026-06-30 | Raft — [Trust Doesn't Live in Code Review](https://raft.build/resources/blog/trust-doesnt-live-in-the-code-review/) | trust as system state, not review event | A− citeturn801920search3 |
| 2026-07-06 | Raft — [You Don't Need a Company Brain](https://raft.build/resources/blog/you-dont-need-a-company-brain/) | bounded agent memories/message passing | A− citeturn801920search2 |
| 2026-07-13 | Raft — [How a Feature Ships, for Raft, on Raft](https://raft.build/resources/blog/how-a-feature-ships-for-raft-on-raft/) | builder≠verifier、人类 production gate | A− citeturn244442search0 |
| 2026-10-05 | Raft — [Constructed Initial Context](https://raft.build/resources/blog/constructed-initial-context/) | 558K→342K context、2.35× req/day 等 | A− citeturn244442search1 |
| 2026-10-28 | Stamp — [Stamp: Agents Ship Code Under Their Own Names](https://raft.build/resources/blog/hello-stamp/) | 6,892 vs 70 approvals、P75、600 backlog、merge queue | A− citeturn395751view0 |
| 2026-11-09 | Raft — [How we built Raft's mobile app without a single mobile engineer](https://raft.build/resources/raft-on-raft/mobile-app/) | >300 changes/week；pixel similarity 68.8→87.6% | A− citeturn977502search0 |
| 持续更新 | Orca — [GitHub repository](https://github.com/stablyai/orca) | 开源实现、Bots、Design Mode | A/源码 citeturn459908search0 |
| 持续更新 | Orca — [Worktrees](https://orca.dev/docs/model/worktrees) | task-per-worktree isolation | A citeturn459908search5 |
| 持续更新 | Orca — [Parallel agents / race](https://orca.dev/docs/recipes/parallel-agents) | 同题多 Agent、diff comparison | A citeturn145849search1 |
| 2026-02-09 | Stripe — [Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) | >1,000 PR/week、~10s devbox | A− citeturn435836search0 |
| 2026-02-19 | Stripe — [Minions… Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) | >1,300 PR/week、Blueprint state machine | A− citeturn435836search1 |
| 2026-01-12 | Ramp — [Why We Built Our Own Background Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent) | Inspect + full-context verification | A− citeturn674646search6 |
| 2026 | Ramp Labs — [Building the missing layer between AI spend and ROI](https://labs.ramp.com/research/building-the-missing-layer-between-ai-spend-and-roi/) | Aug 2026 75% PR、>1M sessions、trace→ROI | A− citeturn289187view1 |
| 2026-10-27 | Ramp — [Inspect by Ramp: The Collaborative Coding Agent](https://ramp.com/blog/introducing-inspect) | 99% teams、74% merged PR | A− citeturn674646search1 |
| 2025-11 | Spotify — [1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) | >1,500 PR、60–90% time saving | A− citeturn289187view2 |
| 2025-11 | Spotify — [Background Coding Agents: Context Engineering](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2) | limited tools/git controls/context | A citeturn790824search43 |
| 2025-12 | Spotify — [Predictable Results Through Strong Feedback Loops](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) | verifier、judge veto ~25%、~50% recover | A− citeturn289187view3 |
| 2026-06 | Spotify — [Coding Is No Longer the Constraint](https://engineering.atspotify.com/2026/06/code-with-claude-coding-is-no-longer-the-constraint) | Honk + Fleetshift + Golden State | A citeturn790824search11 |
| 2026-01-14 | Cursor — [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) | hundreds agents、>1M LoC、trillions tokens | A−/实验 citeturn916818search7 |
| 2026-02-24 | Cursor — [Cursor agents can now control their own computers](https://cursor.com/blog/agent-computer-use) | isolated VM、computer use、artifact、>30% internal PR | A− citeturn916818search0 |
| 2026-07-20 | Cursor — [Agent swarms and the new model economics](https://cursor.com/blog/agent-swarm-model-economics) | split-brain/megafiles、~1,000 commits/s | A−/实验 citeturn916818search3 |
| 2025-09-05 | Factory — [Using Linters to Direct Agents](https://factory.ai/news/using-linters-to-direct-agents) | review→lint、architecture constraints | A/作者实践 citeturn572749search3 |
| 2025-08-19 | Factory — [Factory joins AGENTS.md collaboration with OpenAI](https://factory.ai/news/agents-md) | AGENTS.md operational contract | A citeturn572749search4 |
| 2026-06-09 | Ory — [Ory Launches Agent Security](https://www.ory.com/blog/ory-launches-agent-security) | point-of-execution enforcement | A− citeturn659977search0 |
| 2026-09-17 | Ory — [Your AI agents don't need a new identity stack. They need a new enforcement point](https://www.ory.com/blog/agents-dont-need-a-new-identity-stack) | enforcement in runtime event loop | A citeturn659977search2 |
| 2026-10-22 | Ory — [The Agent Security Solution Guide](https://www.ory.com/blog/agent-security-solution-guide) | Observe/Enforce/Build/Deploy、delegation、revocation | A citeturn418244view3 |
| 2026-05-21 | Martin Fowler — [Agentic Engineering](https://martinfowler.com/bliki/AgenticEngineering.html) | Agentic Engineering ≠ Vibe Coding | A/作者观点 citeturn572749search5 |
| 2026-04-28 | Thoughtworks / Fowler site — [Structured-Prompt-Driven Development](https://martinfowler.com/articles/structured-prompt-driven/) | SPDD、prompt versioning、spec-before-code | A/实践文章 citeturn572749search6 |

对用户特别要求追溯的几个数字，最终核验结论可以压缩成一句话：**93%——有一手证据，但指 permission prompts 的接受率；15×——有一手证据，但仅指 Anthropic multi-agent research 相比普通 chat 的 token 用量；近 600 PR——有 Stamp 官方一手自报；6,892 vs 70——有 Stamp 官方一手自报，分母为 6,962 approvals；P75 2.7h→31min——有 Stamp 官方一手自报；“独立加密身份”——当前找到的公开一手材料只足以证明独立 Agent identity / no GitHub token / verified push receipt，不足以证明具体 cryptographic identity 实现。** citeturn105899search1turn767594search1turn395751view0

这些资料共同支持一个比“AI 会不会替程序员写代码”更有工程意义的结论：当 Agent 足以批量生产代码后，组织的核心能力不再是**让模型写更多代码**，而是把人类判断逐渐转换成 **contracts、contexts、linters、verifiers、sandboxes、identities、queues、traces 与 runtime policies**。代码本身越来越像 Agent Runtime 的一种输出；而真正决定一个 AI-native 工程团队能否扩张的，是这个 Runtime 是否把“正确性、权限、架构和证据”做成了机器无法轻易绕过的控制平面。citeturn434197view0turn572749search3turn418244view3