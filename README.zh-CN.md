[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

**Delegate a goal, not a sequence of prompts.**

Team Spec 的目标是帮助 Agent 持续推进一项工作，直到完成。
衡量它有没有用，可以看完成同样的工作时，**人还需要多少次非必要的介入**。
比如，确认老用户的导出数据该按哪个时区计算，需要你做决定。
你回答之后，还得说几次「继续」、在会话之间传几次话、提醒几次「别忘了验证」？

按需分工是我们现阶段的做法。直接与你对话的 Agent 始终对结果负责，
它可以自己完成整件事，也可以请其他 Agent 一起做。

> Agent Skills 让人积累和复用专业技能，Agent Teams 让人积累和复用组织经验。

**Team Spec 为积累组织经验提供了一个结构化的载体。** 以软件交付为例，如何评审一份补丁，可以写成 Skill。
在 [Shipyard](teams/shipyard/TEAM.md) 中，哪些改动需要独立评审、发现问题后由谁跟进、
何时需要请人决策、凭哪些证据判断可以交付，都有明确的约定。
你可以在每次交付后完善这些约定，并在其他项目中复用。

Agent Teams 提供了一种声明式、事件驱动的多 Agent 协作模型。

- **Team** 在一个目录中声明角色分工、协作规则和决策权限。
- **Leader** 由你正在对话的 Agent 担任。它对目标和交付负责，按需邀请成员，在权限范围内做决策，需要你决定时向你提问。
- **Role（角色）** 定义职责、Skill、工具和执行配置。
- **Member（成员）** 在一次 Team 激活中担任某个角色。无论由独立 Agent 还是子 Agent 执行，成员身份在切换会话后保持不变。
- **Session（会话）** 可以保存对话历史和工作上下文。Harness 应该尽量让各成员的上下文相互独立，
  并在再次唤醒同一成员时尽量复用原会话。
- **Board** 让 Leader 和成员共享上下文。使用 Board 的团队每次激活时都会获得独立的 Board。
- **Harness** 负责启动成员和投递消息。每个成员都可以使用所在 Harness 提供的 Skill 和内置工具。

例如，`roles: [architect, developer]` 声明了两个角色。Leader 通常为每个角色复用同一位成员。
当 API 和界面改动可以独立推进时，可以邀请两位开发者，分别取名 `api` 和 `ui`。
Leader 为自己邀请的每位成员取一个有意义的名字，追加任务时沿用原名，即使会话已经切换。

[阅读 0.3 草案](spec/agent-teams-spec.zh-CN.md) · [复制模板](template/briefing/TEAM.md) · [查看研发交付团队](teams/shipyard/TEAM.md)

Shipyard 在 `TEAM.md` 同级的 [`config.json`](teams/shipyard/config.json) 中设置了 `{"maxMembers": 10}`。
每次激活时，各角色合计最多有 10 位成员，Leader 不计入。如果另在 `roles/architect/config.json` 中
设置 `{"maxMembers": 1}`，这 10 人中最多只能有一位架构师。
[人数上限](spec/agent-teams-spec.zh-CN.md#成员计数)有助于控制成本，但不限制 token 用量或费用总额。

Leader 随工作推进[按需顶岗](spec/agent-teams-spec.zh-CN.md#leader-顶岗)。
这次自己改一行，下次仍可交给开发成员。`maxMembers` 设为 `0` 时，对应范围内不能创建成员。
自查不能替代独立评审。

[角色配置](spec/agent-teams-spec.zh-CN.md#角色配置)还可以指定执行环境和模型。

## Board 上有什么？

本次激活的所有参与者都能查阅 [Board](spec/agent-teams-spec.zh-CN.md#board)。草案定义了三个分区。
可以把这三个分区想成即时通讯群里的群成员列表、群公告和群消息。

1. **Members（成员名册）** 由 Harness 维护，列出当前成员、担任的角色、加入时间和上次唤醒时间。尚未唤醒时，后者可留空。
2. **Goals（在办目标）** 按创建顺序列出目标，第一条来自激活团队时的目标。
   只有 Leader 可以追加目标或移除已完成的目标。每条仅含原文 `text` 和 Harness 记录的创建时间 `createdAt`。
   默认最多同时保留 5 条。新目标不会自动取代旧目标，哪些仍然有效由 Leader 和成员结合上下文判断。
3. **Messages（成员交流）** 保存消息原文，标明发布者是 Leader 或具体成员及其角色。
   各角色通过声明的工具发布消息，新消息会唤醒相应主题的订阅者。

查阅名册不会改变唤醒时间。更新 Members 或 Goals 本身不会唤醒订阅者。

未来还可以增加 **Docs（群文档）** 和 **Pins（置顶）** 等分区，置顶条目可以引用消息原文。
使用前请确认你的 Harness 支持哪些分区。

## 体验一次委托

如果你的 Harness 已支持从 `.agents/teams/` 发现团队，可以将
[完整的 shipyard 目录](teams/shipyard) 复制到项目的
`.agents/teams/shipyard/`，然后在聊天中提出请求。

> 用 shipyard 给 CSV 导出增加日期过滤，保持老客户端行为不变，准备一个 PR。

Leader 可以让开发成员追踪查询逻辑，同时让验收成员准备边界用例。
如果项目里没有约定按哪个时区划分日期，Leader 会来问你。你只需回答「按账号时区」，
Leader 将[澄清原文](teams/shipyard/tools/record-request.md)记入 Board。验收成员可以直接查阅这条记录，
核对零点附近的测试结果。

[Steward](teams/shipyard/roles/steward/ROLE.md) 可以查阅议题历史、准备工作区。
如果 CI 失败，开发成员可以继续追踪查询逻辑，Steward 同时找出失败的运行记录、对应的 commit 和相关日志片段。
Leader 把这些材料转给开发成员，由开发成员诊断原因、决定怎么修。

开发成员准备好待交付的补丁后，调用 [`submit-change`](teams/shipyard/roles/developer/tools/submit-change.md)，
只唤醒[验收成员](teams/shipyard/roles/verifier/ROLE.md)。如果漏掉了零点的记录，
开发成员会直接收到复现步骤，修复后再次提交验收。已有补丁可以由 Leader 直接交给验收成员。

在 commit 或 push 前，验收成员对候选版本做快速验证，完成项目在该阶段要求的全部检查。
需要创建或更新 MR 时，Leader 确认授权后调用 [`request-delivery`](teams/shipyard/tools/request-delivery.md)，
附上验证证据，只唤醒 Steward。
Steward 核对补丁与验证报告一致后，创建或更新 MR。

MR 消息会唤醒[评审成员](teams/shipyard/roles/reviewer/ROLE.md)。
Leader 可以直接分享 MR 链接，无需等待[后台评审结果](teams/shipyard/roles/reviewer/tools/report-review.md)。
这份报告只唤醒 Leader。项目要求的前置评审仍需按时完成。

这些示例采用 0.3 草案。安装前请确认 Harness 支持 `ROLE.md` 和声明式协作工具。
宿主集成见 [Teamwork](https://github.com/compforge/team-plugins)。
只需分派任务和问答的 Team 可以参考[简报团队模板](template/briefing/TEAM.md)。

## 编写一个 Team

1. 复制[简报团队模板](template/briefing)，让目录名和 `TEAM.md` 的 `name` 一致。
2. 描述什么情况下选用这个团队。在正文中给 Leader 写明何时分工、何时询问用户、如何判断可以交付。
3. 为每个成员角色编写 `roles/<id>/ROLE.md`，用 `roles` 列出角色标识。由各角色按需引用已有 Skill。
4. 如需[发布 Board 消息](spec/agent-teams-spec.zh-CN.md#board)，在角色定义同级的 `tools/<name>.md` 中声明写工具和数据契约。
   在 `TEAM.md` 或 `ROLE.md` 中用 `subscribe` 列出需要唤醒该角色的主题。
5. 按需在 `authority/` 下用 `act.md`、`inform.md`、`consult.md` 约定[决策权限](spec/agent-teams-spec.zh-CN.md#决策权限)。
   某一级别没有规则时，留空或省略对应文件即可。

[规范](spec/agent-teams-spec.zh-CN.md) 定义文件布局、激活、问题路由和实现检查。
[何时请人决策](teams/shipyard/references/escalation.md)和
[如何验证兼容性](teams/shipyard/references/verifiers/api-compatibility.md)等具体经验保存在团队目录内。
