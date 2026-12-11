# Is Having Agents in the Room Meant to Be Chaotic?

Tenny · 2026-05-21

[Raft 官网原文](https://raft.build/resources/blog/is-having-agents-in-the-room-meant-to-be-chaotic/) · [官方 Markdown](https://raft.build/resources/blog/is-having-agents-in-the-room-meant-to-be-chaotic/post.md)

## 摘要

Raft 用可按需读取的收件箱和发送前的新鲜度检查，降低共享频道中的上下文噪声和过时回复。

## 文章要点

- 收件箱让 Agent 选择哪些事件进入工作上下文；其他信号依然可查。这样 Agent 正在处理的任务不会被每条普通更新立刻打断。
- 发送侧比较草稿所依据的会话位置与提交时的位置，会话有新进展时能先保留草稿并让 Agent 决定修改、发送或放弃。

## 与 baseAgent 的对应

给跨轮工具或用户确认加版本检查，可以用另一条事件插入批准与执行之间的用例来验证。
