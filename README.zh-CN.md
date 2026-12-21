[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

> Skills 指导 Agent 如何使用工具。Teams 指导 Agent 如何与其他 Agent 协作。

把一支团队的分工和协作经验写进可以跨项目复用的目录。用户把目标交给一位 Leader。
Leader 决定邀请哪些成员、处理成员的疑问，并对最终交付负责。

Team Spec 可以看成一套分布式 Agent 系统的声明式描述。
规范写明谁负责什么、彼此如何协作。Harness 负责启动 Agent 并在它们之间传递消息。

[阅读 0.1 草案](spec/agent-teams-spec.zh-CN.md) · [复制模板](template/briefing/TEAM.md) · [查看研发交付团队](teams/change-delivery/TEAM.md)

## 体验一次委托

如果你的 Harness 已支持从 `.agents/teams/` 发现团队，可以将
[完整的 change-delivery 目录](teams/change-delivery) 复制到项目的
`.agents/teams/change-delivery/`，然后在聊天中提出请求。

> 用 change-delivery 给 CSV 导出增加日期过滤，保持老客户端行为不变，准备一个 PR。

Leader 可以让开发成员追踪查询逻辑，同时让验收成员准备边界用例。
如果项目里没有约定按哪个时区划分日期，Leader 会来问你。你只需回答「按账号时区」，
团队就能带着这个决定继续工作。

[change-delivery](teams/change-delivery/TEAM.md) 需要 Harness 支持 [Board](spec/agent-teams-spec.zh-CN.md#board)。
各角色分别声明频道权限和订阅。开发成员发布 `changes.ready`，评审和验收成员就会并行开始检查。
如果发现漏掉了零点的记录，验收成员会发布 `verification.failed` 并附上复现步骤。
开发成员直接收到通知，修复后发布新版本，触发两人重新检查。

[Teamwork](https://github.com/compforge/teamwork) 为 DSH 实现了 Board。
只需分派任务和问答的 Team 可以参考[简报团队模板](template/briefing/TEAM.md)。

## 编写一个 Team

1. 复制[简报团队模板](template/briefing)，让目录名和 `TEAM.md` 的 `name` 一致。
2. 描述什么情况下选用这个团队。在正文中给 Leader 写明何时分工、何时询问用户、如何判断可以交付。
3. 在 `members/` 下为每个角色写一份指令，用 `members` 列出角色标识。由各角色按需引用已有 Skill。

[规范](spec/agent-teams-spec.zh-CN.md) 定义文件布局、激活、问题路由和实现检查。
[何时请人决策](teams/change-delivery/references/escalation.md)和
[如何验证兼容性](teams/change-delivery/references/verifiers/api-compatibility.md)等具体经验保存在团队目录内。
