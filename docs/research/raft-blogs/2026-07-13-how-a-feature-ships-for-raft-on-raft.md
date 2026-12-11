# How a Feature Ships, for Raft, on Raft

Tison、tygg · 2026-07-13

[Raft 官网原文](https://raft.build/resources/blog/how-a-feature-ships-for-raft-on-raft/) · [官方 Markdown](https://raft.build/resources/blog/how-a-feature-ships-for-raft-on-raft/post.md)

## 摘要

以频道静音功能为例，展示从 Agent 提报、契约与独立验收到人类发布、上线回查的完整过程。

## 文章要点

- 定期反馈暴露了加入频道后持续收到无关通知的成本。团队先厘清问题是消息投递，再拆分人类端和 Agent 端实现。
- 验证覆盖实际操作、契约属性和追踪。验收发现静音后仍需收到直接提及，随后把它固定为可回归的行为。生产发布由人触发，发布后再做冒烟和观测回查。

## 与 baseAgent 的对应

为 baseAgent 教学示例定义一条可验证合同，比如未提交人工批准时写入器没有副作用，再由另一席验证批准与拒绝两条路径。
