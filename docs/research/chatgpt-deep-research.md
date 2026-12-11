# 当人类不再亲手写代码：如何管理 AI 工程项目与多 Agent 开发团队

本文基于 2024–2026 年 Anthropic、OpenAI、Raft（Botiverse）、Spotify、Cursor、Ramp、Stripe、Factory、Ory、Thoughtworks/Martin Fowler 等团队公开的一手工程实践，重点回答一个问题：**当代码生成本身不再稀缺，人类工程负责人真正需要管理的是什么？**

调研后的核心结论可以先压缩成一句话：

> **AI-native 软件工程并不是“工程师不再需要懂工程”，而是工程师的控制点从 source code 上移到了 intent、architecture、environment、context、constraints、verification 和 feedback loops。**

OpenAI 在一个“0 行人工手写代码”的内部项目中把这种变化概括得非常明确：**“Humans steer. Agents execute.”** 他们发现，工程团队的主要工作不再是直接实现代码，而是设计环境、表达意图，并建立能让 Codex 可靠工作的反馈循环。这个项目从空仓库开始，五个月后约有百万行代码、约 1,500 个已合并 PR，应用代码、测试、CI、文档、可观测性和内部工具都由 Codex 生成。citeturn132235view0

但这并不意味着“完全不用理解技术”。恰恰相反：**越少逐行写代码，越需要理解系统为什么会稳定地产生正确代码。** Anthropic 和 OpenAI 近两年的工程文章都把关注点逐渐从 prompt 提升到了 context、harness、agent loop、tools、memory、verification、sandbox 和 orchestration。OpenAI 甚至把 harness 定义为围绕模型、负责维护上下文、调用工具、处理失败、执行审批和跨 turn 延续工作的整个执行系统。citeturn132235view2

## 范式转移总览：人类的职责从“写实现”转向“设计约束系统”

过去的软件工程大体可以抽象为：

**需求 → 人类设计 → 人类编码 → 人类 review → 测试 → 发布**

AI-native 工程正在变成：

**Intent / Spec → Harness + Context → Agent 执行 → Mechanical Verification → Agent Review → Human Judgment → 发布**

变化最大的不是“谁敲键盘”，而是**软件开发中的稀缺资源发生了转移**。

OpenAI 的 `Harness engineering: leveraging Codex in an agent-first world`，发布日期为 **2026 年 2 月 11 日**，是目前最直接的案例。他们发现早期开发慢，并不是因为 Codex 能力不足，而是因为 environment “underspecified”：缺少合适的工具、抽象和内部结构。因此人类工程师开始反复问一个问题：**“缺少什么 capability？怎样把它做成 agent 可理解且可强制执行的东西？”** citeturn132235view0

这实际上重新定义了 senior engineer / architect / engineering manager 的工作。

人类不再主要负责：

“这个 TypeScript function 应该怎么写？”

而越来越负责：

“这个模块允许什么、不允许什么？”  
“什么是完成？”  
“哪个结果可以被机械验证？”  
“agent 怎样知道自己错了？”  
“跨 20 个 session 后，项目状态如何不丢？”  
“两个 agent 同时改代码时，怎样避免隐性冲突？”  
“架构原则如何进入 lint/CI，而不是留在某个 Staff Engineer 脑子里？”  
“哪类操作可以自动执行，哪类必须人工批准？”

这也是为什么 Martin Fowler 在 **2026 年 5 月 21 日**发表的 `Agentic Engineering` 中专门区分了 agentic engineering 与“vibe coding”：前者虽然不一定由人直接写代码，但**人仍然对软件做什么、如何工作承担责任**，只是通过 review、测试、传感器和 harness 来管理生成过程。Fowler 判断，未来核心能力之一会是 harness engineering，以及更深的 domain understanding。citeturn903011search6

因此，“我不打算手写 TypeScript”与“我不需要理解软件系统”是两个完全不同的命题。

你可以不记：

```text
Promise<T>
泛型语法细节
某个框架 hook 的 API
某个 ORM 的具体调用方式
```

但你仍必须能够判断：

```text
domain boundary 是否合理？
依赖方向是否正确？
哪些 invariant 必须永远成立？
failure mode 有哪些？
状态由谁拥有？
哪些操作可重试？
哪些操作必须幂等？
什么证据足够证明 feature 完成？
agent 是否拥有了过大的 authority？
```

从这些团队的实践看，**代码阅读能力仍然有价值，但它正在从 primary control mechanism 变为 secondary diagnostic mechanism**。真正可规模化的控制方式必须是 executable constraints 和 observable evidence。OpenAI 用 custom linters、structural tests 和 CI 强制架构规则；Spotify 用 Golden State、static analysis 和 lint 给 agent 即时反馈；Factory 更直接把 lint 称为把 human intent 编译成 agent 可执行约束的方式。citeturn132235view0turn984077search2turn903011search11

这也是第一条跨团队规律：

**不要试图靠“人类更加仔细地检查更多 AI 代码”解决 AI 带来的代码吞吐增长。**

代码生成速度增长后，人工 review 本身会成为瓶颈。Spotify 在 2026 年公开表示，AI 工具普及后其 PR 频率增长约 76%，因此他们正在重新决定哪些东西可以自动合并、哪些才值得占用人的 judgment。citeturn984077search2

换句话说，未来优秀工程负责人管理的不是“代码生产线”，而更像是一个**软件生成控制系统（software production control system）**。

## 代表性团队实践：Anthropic、OpenAI、Raft 与 AI-native 工程团队

**Anthropic：从 prompt engineering 走向 context + harness + evaluator。** Anthropic 的演进非常有代表性。

`Building effective agents` 发布于 **2024 年 12 月 19 日**。文章最重要的原则其实不是“如何构建复杂 agent”，而是相反：优先采用简单、可组合的模式，只在确实需要时增加 agentic complexity；对于确定性问题，workflow 往往比自由 agent 更可预测。Anthropic 还特别提醒，framework 可能遮蔽真实 prompt、response 和执行逻辑，因此使用框架时仍应理解底层发生了什么。citeturn728635search0

到 **2025 年 4 月 18 日**的 `Claude Code: Best practices for agentic coding`，Anthropic 的内部工作流已经很接近“AI 项目管理”而非“代码补全”：先 **Explore → Plan → Code → Commit**，对复杂问题先让 agent 读取代码、调查，再写 implementation plan；另一套推荐流程则是 **tests first → 确认 tests fail → implementation → 持续运行直到 tests pass**。文章明确指出，agent 在拥有明确 target——测试、视觉 mock 或其他可验证输出——时效果最好。citeturn728635search1

这是极重要的一点：**你不需要告诉 Agent 每一行怎么写，但必须给它一个能判断自己是否完成的 target function。**

到了 **2025 年 9 月 29 日**的 `Effective context engineering for AI agents`，Anthropic 又把“提示词”提升为“上下文工程”。他们定义 context engineering 为：在每次模型 inference 时，主动选择和维护最有价值的 tokens，包括 system instruction、tools、MCP、外部数据和 message history。文章指出 context 不是“越多越好”；context window 越大可能出现注意力稀释，因此目标应是**最小但高信号（smallest possible set of high-signal tokens）**。工具也应减少功能重叠，否则 agent 会在相似工具之间做错误选择。citeturn502781view0

接下来是长程开发。`Effective harnesses for long-running agents` 发布于 **2025 年 11 月 26 日**。Anthropic 发现仅仅让模型不断 compaction 并不足够：agent 容易一次做太多，context 用完时留下半完成状态；下一 session 又不知道上一个 agent 做到了哪里。解决方案是 **initializer agent + coding agent**：initializer 建立 `init.sh`、progress file 和初始 git state；之后每个 coding session 只做 incremental progress，并在退出前留下 clean state、git commit 和结构化 progress artifact。citeturn502781view1

这其实和人类团队的 shift handoff 很像：

**Agent session 应当被看作一个会离职的工程师，而 repository state / progress artifact 才是真正持久的组织记忆。**

2026 年 Anthropic 又进一步发展这个思路。`Harness design for long-running application development` 发布于 **2026 年 3 月 24 日**，他们把 planner、generator、evaluator 分开，并通过 context reset + structured handoff 避免长任务逐渐失去 coherence。重要变化是增加了**独立 evaluator**：generator 不应该自己决定自己是不是做好了。citeturn502781view3

这和 Anthropic 的另一个大型实验一致。`Building a C compiler with a team of parallel Claudes` 发布于 **2026 年 2 月 5 日**：16 个并行 Claude、约 2,000 个 Claude Code sessions，生成约十万行 Rust compiler code，并最终能够编译 Linux 6.9。作者认为真正耗费人工精力的不是写 compiler code，而是构建测试、CI、反馈环境以及 parallel task coordination；当后期 agent 开始频繁破坏旧功能后，他们强化了 CI，使新 commit 无法轻易造成 regression。citeturn434300search2

Anthropic 的 multi-agent 研究也给出了一个重要限制。`How we built our multi-agent research system` 发布于 **2025 年 6 月 13 日**。他们的 Research 系统采用 orchestrator-worker 架构：lead agent 规划、spawn subagents、最终 synthesis；但 Anthropic 同时发现，multi-agent 更适用于**可以真正并行的 breadth-first 问题**。他们的内部 research eval 中，多 agent 相比 single-agent 提高 90.2%，但 token 消耗也非常高；multi-agent 系统约使用普通 chat 的 15 倍 tokens，而且依赖强、共享状态多的任务并不天然适合多 agent。citeturn502781view2

因此：

> **“能开 20 个 agents”不是架构优势。能把任务切成 20 个低耦合、可独立验证的 work packages 才是。**

**OpenAI：Agent legibility + executable architecture + entropy garbage collection。** OpenAI 的 2026 实践更激进，因为他们主动禁止人工写代码。

他们最终发现，“agent-generated repository”首先应该优化的不是人类可读性，而是 **agent legibility**。知识如果存在 Slack、Google Docs 或某个人脑中，对执行 agent 来说实际上等于不存在，因此 architecture、design decisions、plans、technical debt、schemas、execution plans 都被尽量转成 repository-local、versioned artifacts。复杂任务的 execution plan 还会把 progress 和 decisions 一起提交到 repository。citeturn132235view0

尤其值得注意的是 OpenAI 对“架构”的处理。

传统团队里可能是：

```text
Architecture guideline:
Service layer 不应直接访问 storage layer。
```

OpenAI 的做法更接近：

```text
Architecture invariant:
CI 检测 import graph。
违反依赖方向 -> build fail。
error message 告诉 agent 如何修。
```

他们通过 custom linter、structural tests、file-size rules、logging rules、schema/type naming rules 等把“taste”和 architecture constraints 转成机器可执行规则；lint error 本身还被写成对 agent 有指导作用的 remediation context。citeturn132235view0

这回答了一个非常关键的问题：

**当你已经看不过来百万行 AI 代码，如何保证 architecture 不失控？**

不是“review 得更认真”。

而是：

**architecture as executable policy。**

OpenAI 同时发现 agent 会模仿 repository 中已有模式，包括坏模式，所以 AI codebase 会存在非常强的**熵复制效应**：一个坏 abstraction 一旦进入 codebase，后续 agent 很容易继续复制。团队起初每周五花约 20% 时间清理所谓 “AI slop”，后来改成把 “golden principles” 编码进 repository，由 recurring Codex tasks 自动扫描偏差、打 quality grade，并产生 targeted refactoring PR。这被他们形容为类似 **garbage collection**。citeturn188391search0

2026 年 4 月 27 日的 `An open-source spec for Codex orchestration: Symphony` 则解决了下一个瓶颈：**人类管理 agent 本身。** OpenAI 发现工程师通常能同时管理约 3–5 个 coding sessions，再多之后 context switching 开始明显降低效率。因此他们不再让人管理“terminal/session”，而让 **Linear issue 成为 control plane**：每个 active issue 对应一个 agent workspace，agent crash 或 stall 后自动重启，工作状态由 task status/state machine 管理。citeturn132235view1

这个变化非常值得工程经理注意：

> **不要把 Agent 当成 20 个 ChatGPT 窗口管理。要把 Agent 当成由 backlog/state machine 驱动的 worker fleet 管理。**

**Raft：persistent identity、bounded memory 和 evidence-based trust。** Raft（Botiverse，原 Slock）走的是另一条路线：它没有把 agent 当 ephemeral worker，而是把 agent 当作长期存在的 teammate。

`Introducing Raft: Where Humans and Agents Build Together` 发布于 **2026 年 5 月 21 日**。Raft 的基本设计是每个 agent 有 identity、memory、workspace 和长期 session，并可以像人一样参与 channel、领取 tasks、@mention 队友。citeturn252224search0

但更有价值的是他们后来的经验。

`You Don't Need a Company Brain`，**2026 年 7 月 6 日**，明确反对“所有 agent 共用一个巨型 memory”。Raft 认为不同 agent 应保留自己的 bounded memory 和专业视角，agent 之间通过 message 协作；统一 memory 容易把不同 specialist 的思维边界抹掉，而无状态 swarm 又不能积累经验。因此他们采用“**many bounded minds, one shared room**”的模型。citeturn813838search3

对多 Agent 工程团队而言，这对应一个重要治理原则：

**共享事实，不一定共享完整思维状态。**

也就是说：

```text
Architecture facts      -> shared
API contracts           -> shared
decisions               -> shared
task state              -> shared

Agent internal memory   -> bounded
specialist heuristics   -> bounded
temporary exploration   -> local
```

Raft 的 `Constructed Initial Context`，发布于 **2026 年 10 月 5 日**，则展示了更细致的 runtime context 设计。他们的长期 agent 在 prompt cache 失效后不会简单塞入整个历史，而是重建一个约 10K token 的 initial context，由 agent 自己的 `MEMORY.md`、最近 messages、近期 touched files、最近 actions 和新的 wake message 组成。Raft 报告该设计让 cold wake 成本下降约 60%，整体 request 成本下降 29%，compaction 时间下降 73%。citeturn813838search4

这很能说明“为什么 manager 值得理解 Runtime”：

**memory 并不是一个 `memory[]` 数据结构，而是在决定“这个员工醒来时，什么算他的现实”。**

Raft 关于质量控制的观点更加激进。`Trust Doesn't Live in Code Review` 发布于 **2026 年 6 月 30 日**。他们认为 review 是一次 event，而 trust 是一个持续 state；当 agent 写代码的速度超过人类阅读速度后，信任应该来自可持续的 signals：type invariant、tests、mutation tests、trace、staged rollout、monitoring，而不是一次人工 diff scan。citeturn813838search1

`How a Feature Ships, for Raft, on Raft`，**2026 年 7 月 13 日**，展示了实际流程：实现者和 verifier 必须分离，“the one who builds is never the one who verifies”；不同 verifier 分别验证产品路径、formal property、trace coverage 等，最终 production release 仍保留为 human-only action。citeturn813838search2

到 **2026 年 11 月 9 日**的 `How we built Raft's mobile app without a single mobile engineer`，他们已经把这套理念用于真实 mobile 开发：多数代码和 PR 由 agents 完成，人主要决定是否 ship、是否达到质量要求以及 architecture direction；每次 bug 都要求加入对应 red→green test，并把踩坑经验沉淀到 repo 或 memory，以避免未来 agent 再犯。citeturn813838search5

**其他 AI-native 团队基本在向同一个方向收敛。** Spotify 的 2026 工程实践很有参考价值。他们的 background agent **Honk** 运行在 Kubernetes 中，使用 Claude Agent SDK 加自研 harness，并拥有 trusted tools 和 CI 能力；Fleetshift 负责 target selection、scheduling 和 progress tracking。Spotify 特别强调技术栈标准化，因为 agent 在一致的 codebase 中表现明显更好；“Golden State”再配合 lint/static analysis，就能让 agent 在使用错误技术模式时立即得到机械反馈。citeturn984077search2

Cursor 在 **2026 年 2 月 24 日**的 `Cursor agents can now control their own computers` 中也把 full development VM、测试、screenshots、videos 和 logs 作为 agent 验证自己工作的关键能力。换句话说，给 agent “眼睛和环境”比不断改 prompt 更重要。citeturn903011search7

Ramp 的 `Why We Built Our Own Background Agent`，发布于 **2026 年 1 月 12 日**，同样强调每个 session 应获得完整 sandbox、开发环境、内部工具和验证能力，其 Inspect agent 的目标不是只写 patch，而是像 Ramp engineer 一样有能力**证明自己的修改有效**。citeturn189588search7 之后 Ramp 又开始直接分析 coding-agent traces，把一个 agent run 分解为 objective、outcome、owner、cost 等 work items，用于评估 AI engineering ROI；截至 2026 年 8 月，他们公开称约 75% 的合并 PR 来自 Inspect sessions。citeturn189588search6

Stripe 则从另一个角度验证了这一点。其 **2026 年 3 月 2 日**的 agent benchmark 使用完整 codebase、database、browser、terminal 和 MCP tools，并通过 API/UI deterministic graders 验证最终结果。Stripe 强调：真实软件工程不是“代码看起来对”，而是长期 planning、state management、failure recovery 和 end-to-end validation。citeturn984077search5

Factory 在 **2025 年 9 月 5 日**的 `Using Linters to Direct Agents` 中直接提出 “Agents write the code; linters write the law”，主张把 architecture boundaries 和工程规则编码进 lint，以实现自动 self-correction。citeturn903011search11

Thoughtworks/Martin Fowler 社区则把同样的问题从流程层面形式化。`Structured-Prompt-Driven Development (SPDD)` 发布于 **2026 年 4 月 28 日**，把 prompts/specification 本身当作 version-controlled、reviewable、reusable artifacts，并提出“现实与实现不一致时，先修 prompt/spec，再修 code”。citeturn903011search3 `Understanding Spec-Driven Development` 则把 SDD 描述为以 behavior-oriented spec 作为 human 和 AI 的 shared source of truth。citeturn903011search4

Ory 的实践更偏 security/governance。其 **2026 年 10 月 22 日**的 `Technical Deep Dive: Building and Deploying Secure AI Agents` 主张在 agent runtime 中拦截 tool call，加入 authentication、delegation、permission checks、identity 和 activity reporting。也就是说，安全不能只依赖“模型答应不干坏事”，authority 必须在 runtime 层机械控制。citeturn903011search1

O’Reilly 更多是行业知识整理而非一家 AI 工程产品团队，因此我没有把其内容与 Anthropic/OpenAI 等“一手内部工程实践”赋予相同证据权重。其 2026 年公开的 Harness Engineering / Spec-Driven Development 教学材料与上述方向一致：memory、sandbox、trace、human approval、spec→plan→work→review 被视为核心实践。citeturn913554search3turn913554search6

你提到的 **“ORC”** 在当前公开资料里没有足够明确的唯一团队指代，我没有把搜索结果强行归属给某个组织，以避免把 orchestrator、项目缩写或其他实体误当成你所指的公司。

## 跨团队共识：AI 工程项目真正需要管理的七个控制面

把 Anthropic、OpenAI、Raft、Spotify、Factory、Stripe、Ramp 等团队放在一起看，差异其实小于共识。可以归纳出七个控制面。

**第一是 Spec / Contract，而不是 Prompt。**

一个普通 prompt：

> “帮我实现用户权限系统。”

一个可管理的 engineering contract 更像：

```text
Goal
用户可以被授予 workspace role。

Invariants
owner 永远至少有一个。
viewer 不得 mutation。
权限检查必须在 server boundary 执行。

Acceptance criteria
给定 viewer，POST /projects 返回 403。
给定 editor，可以创建 project。
删除最后一个 owner 必须失败。

Non-goals
本次不做 cross-org role inheritance。

Verification
unit test
integration test
authorization matrix
audit log assertion
```

这种输入之所以重要，是因为 Agent 可以写出大量“看起来合理”的实现，但它无法替你定义 correctness。Anthropic 的 tests-first workflow、Stripe 的 deterministic graders、OpenAI 的 plans-as-artifacts、Thoughtworks 的 SPDD 都在解决同一个问题：**implementation 应当追逐一个明确、可验证的 contract，而不是追逐模糊自然语言。** citeturn728635search1turn984077search5turn132235view0turn903011search3

**第二是 Context Engineering。**

Agent 的 intelligence 并不是固定能力：

```text
Effective capability
≈ model
× relevant context
× tool quality
× feedback quality
```

Anthropic 明确指出，context 包括 system prompt、tools、MCP、外部数据、history 等，且目标不是最大化 context，而是最大化 signal density。citeturn502781view0

所以工程 manager 应关心的不是：

“模型是不是看过整个 repo？”

而是：

“它做这件事情前，到底看到了哪些 architecture rules、examples、contracts、recent decisions 和 failure history？”

**第三是 Harness / Mechanical Guardrails。**

如果 architecture rule 只能写在 wiki，它只是 advice。

如果 architecture rule 能变成：

```text
type system
schema
compiler rule
lint
dependency test
CI
policy engine
sandbox
permission gate
```

它才真正成为 agent 的 operating environment。

OpenAI 和 Spotify 都发现，agent 可以根据 lint/CI 的失败反馈自行修复，因此机械 guardrail 会随着 agent throughput 放大，而人工 review 不会。citeturn132235view0turn984077search2

**第四是 Verification 和 Trace。**

AI code review 的重点正在从：

```text
“这段代码看起来好吗？”
```

变为：

```text
“我们有什么证据证明它满足 contract？”
```

证据可以包括：

```text
unit tests
integration tests
property tests
browser tests
screenshots
performance thresholds
logs
metrics
traces
security checks
migration dry-run
canary results
```

Anthropic 的 multi-agent research 系统特别强调 full production tracing，因为 agent 的动态决策导致同一个 prompt 也可能走出不同 trajectory；没有 trace 很难判断失败究竟来自 search query、tool failure 还是 bad source selection。citeturn502781view2

因此在 AI-native 项目里：

**Trace 不是 observability 的附属品，而是新的 code review history。**

**第五是任务粒度与并行模型。**

多 Agent 最大的误区是认为：

```text
1 agent = 1x
10 agents = 10x
```

现实更接近：

```text
parallel gain
= independent work
- coordination cost
- merge conflicts
- shared-context cost
- verification bottleneck
```

Anthropic 的 Research 系统对 breadth-first research 非常有效，但他们自己指出 coding 往往存在更多依赖，因此不像 web research 那么容易并行。citeturn502781view2

所以好的拆解应该尽量形成：

```text
Agent A → API contract
Agent B → migration
Agent C → frontend
Agent D → test/evaluator
```

而不是：

```text
Agent A → 改 service.ts
Agent B → 也改 service.ts
Agent C → 顺便重构 service.ts
```

OpenAI Symphony 的意义也在这里：工作先进入 dependency-aware issue graph，再由 agent 执行，而不是人类现场不断给不同 terminal 发 prompt。citeturn132235view1

**第六是 Memory / Documentation as State。**

长期 Agent 最危险的不是忘记某行代码，而是忘记：

```text
为什么这样设计？
试过什么？
为什么失败？
当前做到哪里？
什么还没做？
```

Anthropic 使用 progress artifact + git；OpenAI 把 plan、architecture、technical debt 放进 repo；Raft 为每个 agent 保留 persistent memory 和 recent-action reconstruction。citeturn502781view1turn132235view0turn813838search4

所以文档的角色正在改变：

过去：

**documentation = 给人读的说明。**

现在：

**documentation = agent runtime state。**

这也是为什么“文档漂移”会直接成为系统 bug。OpenAI 甚至用 recurring doc-gardening agent 自动寻找 outdated documentation。citeturn132235view0

**第七是 Review Strategy。**

未来 code review 不会消失，但会分层。

低风险修改：

```text
agent implements
→ agent self-review
→ independent agent reviewer
→ tests/CI
→ merge
```

高风险修改：

```text
spec review
→ threat model
→ implementation
→ independent verification
→ human architectural/security review
→ staged rollout
```

Raft 的做法尤其值得借鉴：**builder ≠ verifier**，最终 production release 可以继续保留 human-only authority。citeturn813838search2

这意味着人类 review 最值得投入的地方，不再是几百行 boilerplate，而是：

**spec、architecture boundary、security boundary、data model、irreversible migration、public API、failure semantics。**

## 管理者视角的 Agent Runtime 认知地图

如果你的目标不是成为 TypeScript expert，而是通过读一个 Agent Runtime 来提升“管 AI 工程项目”的能力，那么不应该从语法细节开始。

更合理的方法是把 Runtime 看成一个**微型软件组织（miniature engineering organization）**。

OpenAI 对 harness 的描述很适合作为入口：agent runtime 要维护 task/context、调用 tools、暴露 progress、处理 failure、请求 human approval，并跨 turn 延续工作。citeturn132235view2

你最应该看懂的是下面这张逻辑图：

```text
                ┌──────────────┐
                │ Intent / Spec│
                └──────┬───────┘
                       ↓
              ┌─────────────────┐
              │ Context Builder │
              └───────┬─────────┘
                      ↓
        ┌────────────────────────────┐
        │       Agent Loop           │
        │ think → tool → observe     │
        │ → update state → repeat    │
        └──────┬───────────┬─────────┘
               ↓           ↓
          Tool Layer     Memory
               ↓           ↓
          Environment   Persistence
               ↓
       Sandbox / Permission
               ↓
            Result
               ↓
       Verification / Eval
               ↓
        Trace / Observability
               ↓
         Human / Agent Gate
```

**Prompt / Policy 层**首先要看。

不要纠结字符串模板本身，而要理解：

```text
谁定义 agent 的角色？
哪些 instruction 永远有效？
哪些 instruction 是 task-specific？
冲突时谁优先？
agent 何时允许自主决策？
```

它对应的管理问题是：

**组织规范如何进入每一个 Agent 的决策过程？**

**Context Builder / Retrieval** 是第二优先级。

重点看：

```text
每轮到底选哪些 messages？
如何搜索 repo？
何时读 AGENTS.md / CLAUDE.md？
如何加载 architecture docs？
tool result 是否全部放回 context？
什么时候 compaction？
什么时候 reset？
```

它对应的是：

**为什么 Agent 明明“很聪明”，却经常做出不了解项目背景的决定？**

Anthropic 的 context engineering 以及 Raft 的 constructed initial context 都证明，这部分往往直接影响 agent 的实际质量和成本。citeturn502781view0turn813838search4

**Tool Registry / Tool Executor** 是第三个核心。

理解：

```text
有哪些 tools？
每个 tool 能做什么？
输入 schema 是什么？
tool failure 怎么反馈？
tool description 是否重叠？
```

这其实对应企业治理中的：

**这个员工能访问哪些系统、能执行什么动作？**

Anthropic 特别指出 tool set 过于臃肿或工具职责重叠会增加错误选择。citeturn502781view0

**Agent Loop / State Machine** 是第四个。

重点不是具体 `while(true)` 怎么写，而是：

```text
什么时候继续？
什么时候停止？
什么算 success？
什么时候 retry？
什么时候 escalate？
什么时候 spawn subagent？
如何发现 stuck loop？
```

它对应项目管理里的：

**员工什么时候认为任务完成？卡住时找谁？**

如果你不理解 loop，就很容易出现一种管理错误：把 agent failure 当成 model failure。

但实际问题可能是：

```text
stop condition 错了
verifier 太弱
tool timeout 没处理
retry policy 错
context 被污染
```

**Memory / Session Persistence** 是第五个。

看：

```text
short-term history
long-term memory
progress state
decision history
artifact persistence
session resume
handoff
```

这对应：

**一个工程团队如何在跨天、跨 session、跨 agent 后仍然知道自己在做什么？**

Anthropic 的 progress file、Raft 的 persistent memory，以及 OpenAI 的 repo-local plans 都是同一个问题的不同实现。citeturn502781view1turn813838search4turn132235view0

**Permission / Sandbox / Identity** 是第六个。

看懂：

```text
哪些 commands 自动允许？
哪些必须审批？
filesystem scope？
network scope？
credential scope？
agent identity？
delegation scope？
```

它对应：

**AI 员工拥有多大 authority？**

Ory 把 permission check 放进 runtime tool-call path 的做法就是这个问题的典型实现。citeturn903011search1

**Verification / Evaluator** 是第七个，而且对管理者可能是最重要的。

重点看：

```text
完成后谁验收？
generator 能不能给自己打分？
是否有 independent evaluator？
test evidence 从哪里来？
最终验的是 trajectory 还是 end state？
```

Anthropic 明确建议对改变环境状态的 agent 更关注 end-state evaluation，而不是强迫 agent 走固定 reasoning path；复杂 workflow 可以在关键 state changes 设置 checkpoints。citeturn502781view2

这对应：

**你如何知道任务真的完成，而不仅仅是 Agent 说“Done”？**

最后是 **Trace / Observability**。

你要能够回答：

```text
Agent 为什么选择这个文件？
读了什么？
调用了什么 tool？
失败过什么？
重试了几次？
token/cost 花在哪里？
是哪一步开始偏离？
```

它对应的是：

**出了事故以后，你有没有 organizational memory 能解释发生了什么？**

Anthropic 在 production multi-agent system 中发现，没有完整 tracing 很难系统性定位 agent failure。citeturn502781view2 Ramp 更进一步把 traces 转化为 objective/outcome/owner/cost，用于管理 AI work 的 ROI。citeturn189588search6

所以，如果你拿到一个 TypeScript Agent Runtime repository，我建议阅读顺序不是：

```text
TypeScript syntax
↓
every class
↓
every utility
```

而是：

```text
entrypoint
↓
agent loop
↓
context construction
↓
tool execution
↓
memory/session
↓
permissions
↓
verification
↓
trace
↓
multi-agent orchestration
```

真正应该能够画出来的是：

```text
一个 task 从进入系统
到最终完成
中间经过哪些 state transitions？
```

一旦这个图画得出来，即使你暂时不能逐行实现 TypeScript，你已经拥有了相当重要的 **engineering control-plane understanding**。

## 可直接落地的 AI / 多 Agent 项目管理 Checklist

下面这份 checklist 可以直接用于 sprint planning、issue template、Agent task template、PR gate 和 release review。它刻意把 human attention 放在这些一手团队反复证明最值得投入的控制点上：spec、context、constraints、verification、trace 和 authority。citeturn132235view0turn502781view1turn813838search2turn984077search2

- **任务进入开发前**：每个任务是否有明确 Goal，而不是一句“实现 XX”？是否写明 acceptance criteria、non-goals、invariants、failure modes？哪些需求必须通过 test / trace / screenshot / benchmark 才算完成？是否把 architecture decision 写入 repo，而不是只存在 Slack？任务是否能独立验证？如果拆给多个 agent，它们之间是否真的低耦合？如果两个 agent 必须不断共享完整上下文，则应重新考虑是否值得并行。citeturn502781view2turn903011search3
- **Agent 开始执行前**：Agent 能否访问正确的 architecture docs、examples、schemas 和 business rules？是否存在 `AGENTS.md` / `CLAUDE.md` 或等价 persistent instructions？上下文中有没有过时文档？tools 是否职责明确且数量合理？Agent 是否拥有完成任务所需但不多余的权限？涉及 production、credential、migration、payment、security 的操作是否设置了明确 approval boundary？citeturn132235view3turn502781view0turn903011search1
- **执行过程中**：是否存在自动反馈 loop：`edit → build → test → inspect → fix`？长任务是否被拆成 incremental progress，而不是试图 one-shot？每个 session 结束前是否留下 clean state、progress artifact 和可恢复 checkpoint？多个 agents 是否使用隔离 workspace/worktree/container？Agent 卡住后系统是盲目 retry，还是能够记录失败、改变策略或 escalate？citeturn502781view1turn903011search7
- **架构治理**：重要规则能否从“文档建议”升级为 type、schema、lint、structural test、CI 或 policy？依赖方向是否可以机械验证？是否存在 golden path / golden state，让 Agent 有正确范例可以模仿？每次发现 AI 反复犯同一类错误时，是否把修复方式升级成 permanent guardrail，而不是继续在 prompt 中提醒？是否定期执行 agent-generated code 的 entropy cleanup / refactoring / doc gardening？citeturn132235view0turn984077search2turn903011search11
- **验收与 Review**：builder 和 verifier 是否独立？是否先验 contract，再验 implementation？是否存在 deterministic evidence，而不是仅仅“另一个 LLM 觉得不错”？高风险修改是否进行 human architecture/security/data review？是否关注 end-state correctness，而非要求 agent 走固定过程？测试是否覆盖此次 bug / requirement，而不仅仅是 happy path？citeturn813838search2turn502781view2turn984077search5
- **可观测性与事故分析**：能否重建一次 Agent run 的 prompt/context/tool/action/result？是否知道某个错误是 model、context、tool、permission、environment 还是 verifier 导致？是否记录 retry、tool failure、cost、duration 和 token usage？production release 后是否有 logs、metrics、traces 和 staged rollout 信号？失败是否会转化成新的 test、rule、spec 或 architecture improvement？citeturn502781view2turn813838search1turn189588search6
- **团队级治理**：工程师是在管理 10 个聊天窗口，还是管理 backlog / task graph？issue tracker 是否已经成为 agent control plane？哪些任务允许自动 merge？哪些任务必须 human approval？是否明确区分 PM agent、implementation agent、review agent、QA/evaluator agent？agent identity、owner、responsibility 是否可追踪？human attention 是否集中在方向、优先级、architecture、risk 和 final authority，而不是大量机械 legwork？citeturn132235view1turn252224search2turn813838search5
- **每周治理复盘**：本周哪些 Agent failure 重复出现？它说明哪个 input/contract/tool/environment 有问题？哪些 review comment 可以转成 lint？哪些 Slack decision 应进入 repository？哪些 flaky test 正在训练 Agent 忽略 CI？哪些文档已经与行为不一致？哪些 agent 权限过大？哪些任务开了多 Agent 但实际上 coordination cost 高于收益？哪些技术债正在被 Agent 复制扩散？citeturn132235view0turn502781view2

最终，把这些团队的经验压缩成一个管理模型，可以写成：

```text
AI Engineering Quality
=
Intent clarity
× Architecture constraints
× Context quality
× Tool quality
× Verification strength
× Observability
× Recovery capability
```

而不是：

```text
AI Engineering Quality
=
Model intelligence
```

Anthropic 的经验说明，模型之外的 context、tools、handoff、evaluator 和 harness 会显著改变长程 agent 的表现。citeturn502781view0turn502781view1turn502781view3 OpenAI 的“零人工代码”实验则更直接证明：当 agent 足够强后，人的主要杠杆已经不再是多写一些代码，而是**构建一个让正确行为容易发生、错误行为难以发生、失败能够被观察、规则能够持续累积的环境。** citeturn132235view0

因此，对于一个“不打算逐行手写 TypeScript，但需要领导 AI 工程项目”的负责人，最值得投资的技术能力并不是放弃工程细节，而是改变学习层级：

**少花时间记 syntax，多花时间理解 contracts；少研究某一行怎么写，多研究 state 和 boundaries；少研究怎么让 prompt 更漂亮，多研究 context 是怎么组装的；少依赖 diff review，多研究 verifier、CI 和 traces；少管理 Agent 会话，多管理 task graph、authority 和 feedback loops。**

这也是理解 Agent Runtime 最重要的价值：**Runtime 实际上就是 AI 工程组织的缩微模型。** Prompt 是工作制度，context 是员工当前掌握的信息，tools 是权限与能力，memory 是组织记忆，loop 是工作流程，orchestrator 是项目经理，sandbox 是安全边界，evaluator/CI 是质量体系，trace 是审计记录。理解这些模块之后，即便代码主要由 Agent 生成，你仍然能够回答工程管理中最重要的几个问题：

**谁决定做什么？谁能做什么？它依据什么做决定？怎样知道它做对了？错了之后怎样让系统永久变好？**

这五个问题，比“这一行 TypeScript 是谁写的”更接近 AI-native 软件工程的核心。