# A Comfortable AX for Agent Search

Tenny · 2026-06-11

[Raft 官网原文](https://raft.build/resources/blog/a-comfortable-ax-for-agent-search/) · [官方 Markdown](https://raft.build/resources/blog/a-comfortable-ax-for-agent-search/post.md)

## 摘要

搜索工具用定位命中、附近语境和明确的下一步帮助 Agent 低成本判断是否值得阅读全文。

## 文章要点

- 返回消息标识、命中周围预览以及读取相邻讨论的入口，让 Agent 先判断相关性，再拉取决定所需的前后文。
- 搜索高亮和截断提示属于工具输出结构。测试既检查 Agent 会按结构选择下一步，也检查对人汇报时不会把标记当作原文。

## 与 baseAgent 的对应

如果为 baseAgent 加搜索工具，可让结果分开表示证据指针与可读摘要，再验收按需读取和引用保真。
