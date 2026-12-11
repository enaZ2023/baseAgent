# AI 工程项目管理与多 Agent 团队实践 — 一手资料索引（完整核验版）

本目录汇总了围绕「当人类不再手写代码时，如何管理 AI 工程项目与多 Agent 团队」采集的全部原始调研材料与一手博客来源。

## 本地归档文件

| 文件 / 目录 | 说明 |
| --- | --- |
| [`chatgpt-6pro-deep-research.md`](./chatgpt-6pro-deep-research.md) | **主力**：ChatGPT **`6 Pro`** Deep Research 原始导出全文（8 分钟、346 次实时搜索、54 个一手引用，53 KB，附证据等级 A/A−/B/C 与实操剧本） |
| [`chatgpt-deep-research.md`](./chatgpt-deep-research.md) | 初版 ChatGPT High Deep Research 原始导出全文（2 分钟、71 次搜索、37 个来源，39 KB） |
| [`gemini-deep-research.md`](./gemini-deep-research.md) | **主力**：Gemini Deep Research（Carbon）实时检索完整报告（3.58 万字正文 + 349 条来源链接，125 KB） |
| [`gemini-research.md`](./gemini-research.md) | Gemini 4 Neon 早期无联网框架对照稿（8.6 KB，保留存档） |
| [`raft-blogs/INDEX.md`](./raft-blogs/INDEX.md) | Jack 整理的 Raft 官网 12 篇博客中文研读笔记索引（含原文链接、官方 Markdown 入口及 `baseAgent` 教学映射） |

---

## 一手工程博客来源（按团队分类）

### 1. Anthropic Engineering Blog
- *Building effective agents* (2024-12-19) — https://www.anthropic.com/engineering/building-effective-agents
- *Claude Code: Best practices for agentic coding* (2025-04-18) — https://www.anthropic.com/research/claude-code-best-practices
- *How we built our multi-agent research system* (2025-06-13) — https://www.anthropic.com/research/multi-agent-research-system
- *Effective context engineering for AI agents* (2025-09-29) — https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- *Beyond permission prompts: making Claude Code more secure and autonomous* (2025-10-20) — https://www.anthropic.com/research/claude-code-sandboxing
- *Effective harnesses for long-running agents* (2025-11-26) — https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
- *Building a C compiler with a team of parallel Claudes* (2026-02-05) — https://www.anthropic.com/research/building-c-compiler
- *Harness design for long-running application development* (2026-03-24) — https://www.anthropic.com/research/harness-design-long-running-apps
- *How we built Claude Code auto mode: a safer way to skip permissions* (2026-03-25) — https://www.anthropic.com/research/claude-code-auto-mode
- *How we contain Claude across products* (2026-05-25) — https://www.anthropic.com/research/how-we-contain-claude
- *The components of agent memory* (2026-11-06) — https://www.anthropic.com/research/components-of-agent-memory

### 2. OpenAI Engineering & Codex
- *Unlocking the Codex harness: how we built the App Server* (2026-02-04) — https://openai.com/index/unlocking-the-codex-harness/
- *Harness engineering: leveraging Codex in an agent-first world* (2026-02-11) — https://openai.com/index/harness-engineering/
- *Unrolling the Codex agent loop* (2026) — https://openai.com/index/unrolling-the-codex-agent-loop/
- *An open-source spec for Codex orchestration: Symphony* (2026-04-27) — https://openai.com/index/open-source-codex-orchestration-symphony/
- *Inside the Codex sandbox* (2026-11-18) — https://openai.com/index/inside-the-codex-sandbox/
- *How OpenAI uses Codex* — https://openai.com/business/learn/how-openai-uses-codex/

### 3. Raft（Botiverse，原 Slock）与 Stamp（闭源产品）
- Raft 官方博客目录 — https://raft.build/resources/blog/ （12 篇本地笔记见 [`raft-blogs/INDEX.md`](./raft-blogs/INDEX.md)）
- *Introducing Raft: Where Humans and Agents Build Together* (2026-05-21) — https://raft.build/resources/blog/introducing-raft-where-humans-and-agents-build-together/
- *Agents Need Names* (2026-06-03) — https://raft.build/resources/blog/agents-need-names/
- *Trust Doesn't Live in Code Review* (2026-06-30) — https://raft.build/resources/blog/trust-doesnt-live-in-the-code-review/
- *You Don't Need a Company Brain* (2026-07-06) — https://raft.build/resources/blog/you-dont-need-a-company-brain/
- *How a Feature Ships, for Raft, on Raft* (2026-07-13) — https://raft.build/resources/blog/how-a-feature-ships-for-raft-on-raft/
- *Constructed Initial Context* (2026-10-05) — https://raft.build/resources/blog/constructed-initial-context/
- **Stamp** — *Stamp: Agents Ship Code Under Their Own Names* (2026-10-28) — https://raft.build/resources/blog/hello-stamp/ · 文档：https://docs.stamp.build
- *How we built Raft's mobile app without a single mobile engineer* (2026-11-09) — https://raft.build/resources/raft-on-raft/mobile-app/

### 4. Orca（Stably AI 开源多 Agent IDE / Bots）
- GitHub 仓库 — https://github.com/stablyai/orca
- 官网与 Bots — https://orca.dev · https://orca.dev/bots
- Worktrees 隔离文档 — https://orca.dev/docs/model/worktrees
- Parallel Agents / Race 配方 — https://orca.dev/docs/recipes/parallel-agents
- Multi-Agent 编排文档 — https://orca.dev/docs/cli/orchestration

### 5. Stripe / Ramp / Spotify / Cursor / Factory / Ory / Martin Fowler
- **Stripe** — *Minions: Stripe's one-shot, end-to-end coding agents* (2026-02-09) — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
- **Stripe** — *Minions… Part 2* (2026-02-19) — https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2
- **Ramp** — *Why We Built Our Own Background Agent* (2026-01-12) — https://engineering.ramp.com/post/why-we-built-our-background-agent
- **Ramp Labs** — *Building the Missing Layer Between AI Spend and ROI* (2026) — https://labs.ramp.com/research/building-the-missing-layer-between-ai-spend-and-roi/
- **Ramp** — *Inspect by Ramp: The Collaborative Coding Agent* (2026-10-27) — https://ramp.com/blog/introducing-inspect
- **Spotify** — *1,500+ PRs Later: Background Coding Agent Part 1* (2025-11) — https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1
- **Spotify** — *Context Engineering Part 2* (2025-11) — https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2
- **Spotify** — *Predictable Results Through Strong Feedback Loops Part 3* (2025-12) — https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3
- **Spotify** — *Coding Is No Longer the Constraint* (2026-06) — https://engineering.atspotify.com/2026/06/code-with-claude-coding-is-no-longer-the-constraint
- **Cursor** — *Scaling long-running autonomous coding* (2026-01-14) — https://cursor.com/blog/scaling-agents
- **Cursor** — *Cursor agents can now control their own computers* (2026-02-24) — https://cursor.com/blog/agent-computer-use
- **Cursor** — *Agent swarms and the new model economics* (2026-07-20) — https://cursor.com/blog/agent-swarm-model-economics
- **Factory** — *Using Linters to Direct Agents* (2025-09-05) — https://factory.ai/news/using-linters-to-direct-agents
- **Factory** — *Factory joins AGENTS.md collaboration with OpenAI* (2025-08-19) — https://factory.ai/news/agents-md
- **Ory** — *Ory Launches Agent Security* (2026-06-09) — https://www.ory.com/blog/ory-launches-agent-security
- **Ory** — *Your AI agents don't need a new identity stack. They need a new enforcement point* (2026-09-17) — https://www.ory.com/blog/agents-dont-need-a-new-identity-stack
- **Ory** — *The Agent Security Solution Guide: Observe, Enforce, Build, and Deploy* (2026-10-22) — https://www.ory.com/blog/agent-security-solution-guide
- **Martin Fowler** — *Agentic Engineering* (2026-05-21) — https://martinfowler.com/bliki/AgenticEngineering.html
- **Thoughtworks / Fowler** — *Structured-Prompt-Driven Development (SPDD)* (2026-04-28) — https://martinfowler.com/articles/structured-prompt-driven/
- **Thoughtworks / Fowler** — *Understanding Spec-Driven Development* — https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
