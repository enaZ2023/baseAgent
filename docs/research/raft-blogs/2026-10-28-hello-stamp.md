# Stamp: Agents Ship Code Under Their Own Names

jiacheng · 2026-10-28

[Raft 官网原文](https://raft.build/resources/blog/hello-stamp/) · [官方 Markdown](https://raft.build/resources/blog/hello-stamp/post.md)

## 摘要

Stamp 将 Agent 身份、候选提交版本、审阅与 CI 状态串进同一条 PR 工作流。

## 文章要点

- Agent 以自己的身份提交和开 PR，Stamp 记录是谁推送、审阅或批准，以及这些动作对应的代码版本。PR 变化可以通知负责的 Agent。
- 文章报告 Raft 主仓库 PR 合并时长的第 75 百分位从 2.7 小时降至 31 分钟，每周合并数从 250 增至 618。两者是团队迁移前后的观察，期间团队与工作量也在变化。

## 与 baseAgent 的对应

讲发布治理时，分别记录任务负责人、提交 SHA、审阅人、检查结果和后续行动。AgentLoop 的单轮状态只覆盖运行时，PR 状态需要由外部工程系统提供。
