# The Metric That Finally Counts Your Agent Teammates: Introducing DAA

Wenyi · 2026-06-15

[Raft 官网原文](https://raft.build/resources/blog/dau-was-never-counting-half-your-team/) · [官方 Markdown](https://raft.build/resources/blog/dau-was-never-counting-half-your-team/post.md)

## 摘要

Raft 提出每日活跃 Agent 指标，并用 Agent 间的交接信号补充对团队协作的观察。

## 文章要点

- DAA 让统计能体现实际参与软件的 Agent。作者同时观察同一讨论里是否发生 Agent 之间的工作接力，因为多名 Agent 活跃也可能只是并排的单人工作。
- 文中活跃工作区与交接占比都是 Raft 自己的样本结果。文章把它作为使用形态的观察，不以消息量直接衡量工作质量。

## 与 baseAgent 的对应

如果教学演示后续扩成多 Agent，trace 可把一次有效交接和对应的完成证据连起来。
