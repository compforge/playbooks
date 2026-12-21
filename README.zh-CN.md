[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

> Agent Skills 让人积累和复用专业技能，Agent Teams 让人积累和复用组织经验。

**Team Spec 为积累组织经验提供了一个结构化的载体。** 以软件交付为例，如何评审一份补丁，可以写成 Skill。
在 [Shipyard](teams/shipyard/TEAM.md) 中，哪些改动需要独立评审、发现问题后由谁跟进、
何时需要请人决策、凭哪些证据判断可以交付，都有明确的约定。
你可以在每次交付后完善这些约定，并在其他项目中复用。

Agent Teams 提供了一种声明式、事件驱动的多 Agent 协作模型。

- **Team** 在一个目录中声明角色分工、协作规则和决策权限。
- **Leader** 由你正在对话的 Agent 担任。它对目标和交付负责，按需邀请成员，在权限范围内做决策，需要你决定时向你提问。
- **Board** 让成员共享成果、自主协作。使用 Board 的团队每次激活时都会获得独立的 Board。
  全员可读，各角色通过声明的工具写入。新消息会唤醒订阅相应主题的角色。
- **Harness** 负责启动成员、管理各自的会话并投递消息。每个成员都可以使用所在 Harness 提供的 Skill 和内置工具。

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

[Steward](teams/shipyard/members/steward/MEMBER.md) 可以查阅议题历史、准备工作区。
如果 CI 失败，开发成员可以继续追踪查询逻辑，Steward 同时找出失败的运行记录、对应的 commit 和相关日志片段。
Leader 把这些材料转给开发成员，由开发成员诊断原因、决定怎么修。

开发成员准备好待交付的补丁后，调用 [`submit-change`](teams/shipyard/members/developer/tools/submit-change.md)，
只唤醒[验收成员](teams/shipyard/members/verifier/MEMBER.md)。如果漏掉了零点的记录，
开发成员会直接收到复现步骤，修复后再次提交验收。已有补丁可以由 Leader 直接交给验收成员。

在 commit 或 push 前，验收成员对候选版本做快速验证，完成项目在该阶段要求的全部检查。
需要创建或更新 MR 时，Leader 确认授权后调用 [`request-delivery`](teams/shipyard/tools/request-delivery.md)，
附上验证证据，只唤醒 Steward。
Steward 核对补丁与验证报告一致后，创建或更新 MR。

MR 消息会唤醒[评审成员](teams/shipyard/members/reviewer/MEMBER.md)。
Leader 可以直接分享 MR 链接，无需等待[后台评审结果](teams/shipyard/members/reviewer/tools/report-review.md)。
这份报告只唤醒 Leader。项目要求的前置评审仍需按时完成。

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
