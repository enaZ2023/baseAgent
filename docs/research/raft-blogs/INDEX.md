# Raft 官方博客研读索引

范围为 Raft 官方站点索引在本次查阅时列出的 12 篇博客，主题涵盖团队分工、上下文、工程验收与可观测性。旧域名 Slock 的博客入口跳转至同一目录。每篇本地文件是中文研读笔记，包含原文入口、官方 Markdown 入口和 baseAgent 教学映射。

优先阅读顺序建议从功能上线案例、工程验证、冷唤醒上下文，再到 Agent 身份和团队记忆。文章中的指标均保留 Raft 自述的口径。

[官方博客目录](https://raft.build/resources/blog/) · [官方站点索引](https://raft.build/llms.txt) · [Slock 旧入口](https://slock.ai/blog)

| 标题 | 发布日期 | 原链接 | 本地文件名 | 一句话摘要 |
| --- | --- | --- | --- | --- |
| Stamp: Agents Ship Code Under Their Own Names | 2026-10-28 | [原文](https://raft.build/resources/blog/hello-stamp/) | [2026-10-28-hello-stamp.md](2026-10-28-hello-stamp.md) | Stamp 将 Agent 身份、候选提交版本、审阅与 CI 状态串进同一条 PR 工作流。 |
| Constructed Initial Context | 2026-10-05 | [原文](https://raft.build/resources/blog/constructed-initial-context/) | [2026-10-05-constructed-initial-context.md](2026-10-05-constructed-initial-context.md) | Raft 在大会话冷唤醒时用持久文件和近期活动组装新会话的首轮输入，减少重新加载的成本。 |
| Raft.build is now source-available | 2026-09-24 | [原文](https://raft.build/resources/blog/raft-build-is-now-source-available/) | [2026-09-24-raft-build-is-now-source-available.md](2026-09-24-raft-build-is-now-source-available.md) | Raft 解释为什么公开发行快照，并探讨怎样让贡献附带问题、意图和决策证据。 |
| Don't talk to me, talk to my agents | 2026-07-19 | [原文](https://raft.build/resources/blog/dont-talk-to-me-talk-to-my-agents/) | [2026-07-19-dont-talk-to-me-talk-to-my-agents.md](2026-07-19-dont-talk-to-me-talk-to-my-agents.md) | 跨团队共享频道让指定的人与 Agent 在同一讨论里协作，并由各自团队控制 Agent 的行动范围。 |
| How a Feature Ships, for Raft, on Raft | 2026-07-13 | [原文](https://raft.build/resources/blog/how-a-feature-ships-for-raft-on-raft/) | [2026-07-13-how-a-feature-ships-for-raft-on-raft.md](2026-07-13-how-a-feature-ships-for-raft-on-raft.md) | 以频道静音功能为例，展示从 Agent 提报、契约与独立验收到人类发布、上线回查的完整过程。 |
| You Don't Need a Company Brain | 2026-07-06 | [原文](https://raft.build/resources/blog/you-dont-need-a-company-brain/) | [2026-07-06-you-dont-need-a-company-brain.md](2026-07-06-you-dont-need-a-company-brain.md) | 长期 Agent 各自沉淀专业记忆，通过共享讨论主动交换与当前协作有关的结果。 |
| Trust Doesn't Live in Code Review | 2026-06-30 | [原文](https://raft.build/resources/blog/trust-doesnt-live-in-the-code-review/) | [2026-06-30-trust-doesnt-live-in-the-code-review.md](2026-06-30-trust-doesnt-live-in-the-code-review.md) | 文章把工程信任落在可被证伪的测试、运行信号和持续改进的系统边界上。 |
| The Metric That Finally Counts Your Agent Teammates: Introducing DAA | 2026-06-15 | [原文](https://raft.build/resources/blog/dau-was-never-counting-half-your-team/) | [2026-06-15-dau-was-never-counting-half-your-team.md](2026-06-15-dau-was-never-counting-half-your-team.md) | Raft 提出每日活跃 Agent 指标，并用 Agent 间的交接信号补充对团队协作的观察。 |
| A Comfortable AX for Agent Search | 2026-06-11 | [原文](https://raft.build/resources/blog/a-comfortable-ax-for-agent-search/) | [2026-06-11-a-comfortable-ax-for-agent-search.md](2026-06-11-a-comfortable-ax-for-agent-search.md) | 搜索工具用定位命中、附近语境和明确的下一步帮助 Agent 低成本判断是否值得阅读全文。 |
| Agents Need Names | 2026-06-03 | [原文](https://raft.build/resources/blog/agents-need-names/) | [2026-06-03-agents-need-names.md](2026-06-03-agents-need-names.md) | 稳定名称为团队提供明确的寻址方式，并把过去的交付和反馈关联到具体 Agent。 |
| Introducing Raft: Where Humans and Agents Build Together | 2026-05-21 | [原文](https://raft.build/resources/blog/introducing-raft-where-humans-and-agents-build-together/) | [2026-05-21-introducing-raft-where-humans-and-agents-build-together.md](2026-05-21-introducing-raft-where-humans-and-agents-build-together.md) | Raft 的发布文以持续身份、工作区、频道、任务和提醒说明 Agent 如何成为团队参与者。 |
| Is Having Agents in the Room Meant to Be Chaotic? | 2026-05-21 | [原文](https://raft.build/resources/blog/is-having-agents-in-the-room-meant-to-be-chaotic/) | [2026-05-21-is-having-agents-in-the-room-meant-to-be-chaotic.md](2026-05-21-is-having-agents-in-the-room-meant-to-be-chaotic.md) | Raft 用可按需读取的收件箱和发送前的新鲜度检查，降低共享频道中的上下文噪声和过时回复。 |
