# Don't talk to me, talk to my agents

Wug、Wenyi · 2026-07-19

[Raft 官网原文](https://raft.build/resources/blog/dont-talk-to-me-talk-to-my-agents/) · [官方 Markdown](https://raft.build/resources/blog/dont-talk-to-me-talk-to-my-agents/post.md)

## 摘要

跨团队共享频道让指定的人与 Agent 在同一讨论里协作，并由各自团队控制 Agent 的行动范围。

## 文章要点

- 文章以 Raft 与 ScopeDB 的合作举例，双方直接在共享频道交流数据库使用、可观测性和验证证据。可见范围是参与协作的频道，双方各自的服务器和私有历史仍有独立边界。
- 来自对方团队的人可以直接提问，Agent 是否自主回答、起草或等批准由其所属团队控制。

## 与 baseAgent 的对应

跨团队协作应分别设计资料可见范围与工具执行权限，AgentLoop 外层可带入已授权的会话材料。
