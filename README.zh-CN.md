[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

> Skills 指导 Agent 如何使用工具。Teams 指导 Agent 如何与其他 Agent 协作。

把一支团队的分工和协作经验写进可以跨项目复用的目录。你可以一直和同一个 Agent 对话。
遇到适合团队协作的任务，当前 Agent 担任 Leader，按需邀请成员并对交付负责。
如果团队使用 Board，每段对话都有自己独立的 Board。

Team Spec 可以看成一套分布式 Agent 系统的声明式描述。
规范写明谁负责什么、彼此如何协作。
Harness 负责启动 Agent 并在它们之间传递消息。

一个 Member 拥有哪些协作 Tool，就决定了它能以什么方式参与团队协作。
Board 全员可读，按职责写入，按需唤醒。Harness 提供通用读取工具，角色声明自己能写入什么、
哪些更新需要唤醒自己。每个 Member 都可以通过所在 Harness 的 Skill、内置工具等获得通用能力。

[阅读 0.2 草案](spec/agent-teams-spec.zh-CN.md) · [复制模板](template/briefing/TEAM.md) · [查看研发交付团队](teams/shipyard/TEAM.md)

可以通过 [Member 配置](spec/agent-teams-spec.zh-CN.md#member-配置) 为各角色选择执行环境和模型。省略的选项沿用宿主默认值。

## 体验一次委托

如果你的 Harness 已支持从 `.agents/teams/` 发现团队，可以将
[完整的 shipyard 目录](teams/shipyard) 复制到项目的
`.agents/teams/shipyard/`，然后在聊天中提出请求。

> 用 shipyard 给 CSV 导出增加日期过滤，保持老客户端行为不变，准备一个 PR。

Leader 可以让开发成员追踪查询逻辑，同时让验收成员准备边界用例。
如果项目里没有约定按哪个时区划分日期，Leader 会来问你。你只需回答「按账号时区」，
Leader 将[澄清原文](teams/shipyard/tools/record-request.md)记入 Board。验收成员可以直接查阅这条记录，
核对零点附近的测试结果。

Shipyard 按需选择成员。已有改动只需委派 [shipper](teams/shipyard/members/shipper/MEMBER.md)
提 MR。简单改动可以由开发成员直接交回补丁。MR 创建后，Leader 可以启动后台评审，
继续和你讨论下一个问题。[后台评审结果](teams/shipyard/members/reviewer/tools/report-review.md)对全员可见，只唤醒 Leader。

需要同时评审和验收时，开发成员调用 [`submit-change`](teams/shipyard/members/developer/tools/submit-change.md)。
Harness 校验写入的数据，并行唤醒[评审成员](teams/shipyard/members/reviewer/MEMBER.md)和
[验收成员](teams/shipyard/members/verifier/MEMBER.md)。
如果发现漏掉了零点的记录，验收成员会报告复现步骤。开发成员直接收到通知，修复后发布新版本，
触发两人重新检查。项目要求的检查仍需完成。

这些示例采用 0.2 草案。安装前请确认 Harness 支持 `MEMBER.md` 和声明式协作工具。
宿主集成见 [Teamwork](https://github.com/compforge/team-plugins)。
只需分派任务和问答的 Team 可以参考[简报团队模板](template/briefing/TEAM.md)。

## 编写一个 Team

1. 复制[简报团队模板](template/briefing)，让目录名和 `TEAM.md` 的 `name` 一致。
2. 描述什么情况下选用这个团队。在正文中给 Leader 写明何时分工、何时询问用户、如何判断可以交付。
3. 为每个角色编写 `members/<id>/MEMBER.md`，用 `members` 列出角色标识。由各角色按需引用已有 Skill。
4. 如需[共享上下文](spec/agent-teams-spec.zh-CN.md#board)，在角色定义同级的 `tools/<name>.md` 中声明写工具和数据契约。
   在 `TEAM.md` 或 `MEMBER.md` 中用 `subscribe` 列出需要唤醒该角色的主题。
5. 按需在 `authority/` 下用 `act.md`、`inform.md`、`consult.md` 约定[决策权限](spec/agent-teams-spec.zh-CN.md#决策权限)。
   某一级别没有规则时，留空或省略对应文件即可。

[规范](spec/agent-teams-spec.zh-CN.md) 定义文件布局、激活、问题路由和实现检查。
[何时请人决策](teams/shipyard/references/escalation.md)和
[如何验证兼容性](teams/shipyard/references/verifiers/api-compatibility.md)等具体经验保存在团队目录内。
