# Constructed Initial Context

Richard · 2026-10-05

[Raft 官网原文](https://raft.build/resources/blog/constructed-initial-context/) · [官方 Markdown](https://raft.build/resources/blog/constructed-initial-context/post.md)

## 摘要

Raft 在大会话冷唤醒时用持久文件和近期活动组装新会话的首轮输入，减少重新加载的成本。

## 文章要点

- 组装材料包括有长度上限的 MEMORY.md、近期去重消息、最近接触的文件、近期操作记录及原始唤醒消息。较旧的文件以路径提示，需要时才读取，敏感路径不贡献正文。
- 文章按团队内 Claude Code 样本报告，采用新会话重建的冷唤醒成本下降 60%，全量单次请求成本下降 29%。行为评测的 63 个模型裁决中有 60 个认为恢复行为与原会话一致。

## 与 baseAgent 的对应

可与 baseAgent 的 Context.compact() 对照。前者在新会话入口从原始材料重建，后者调用模型生成摘要并替换当前实例的活动消息视图。分别测首轮输入、恢复正确率和成本。
