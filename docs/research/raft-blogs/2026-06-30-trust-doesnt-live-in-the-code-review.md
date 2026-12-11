# Trust Doesn't Live in Code Review

Tenny · 2026-06-30

[Raft 官网原文](https://raft.build/resources/blog/trust-doesnt-live-in-the-code-review/) · [官方 Markdown](https://raft.build/resources/blog/trust-doesnt-live-in-the-code-review/post.md)

## 摘要

文章把工程信任落在可被证伪的测试、运行信号和持续改进的系统边界上。

## 文章要点

- 作者建议综合观察故障聚集、变异测试未杀死的分支、重复状态、频繁发生的边界冲突和发布后指标。没有报警时，也要确认相关测量能在故障时触发。
- 发现故障后，把原因追到规格、手段、测试环境或模块边界，并用能因实际回归变红的测试固定行为。高风险路径仍依赖强约束、分阶段发布和监控。

## 与 baseAgent 的对应

可将 baseAgent 的工具执行与用户反馈组合成可观察的行为测试，并验证某条 trace 在失败路径确实出现。
