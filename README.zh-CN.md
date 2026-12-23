[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Playbooks

**Delegate a goal, not a sequence of prompts.**

Playbook Spec 的目标是帮助 Agent 持续推进一项工作，直到完成。
衡量它有没有用，可以看完成同样的工作时，**人还需要多少次非必要的介入**。
比如，确认老用户的导出数据该按哪个时区计算，需要你做决定。
你回答之后，还得说几次「继续」、在会话之间传几次话、提醒几次「别忘了验证」？

**Playbook** 是一套可复用的指引，说明如何把一类工作做完。它写明交付标准、
可参与的角色和决策权限，明确哪些事能自行决定、哪些要知会你、哪些必须等你批准。
直接与你对话的 Agent 始终对结果负责，默认将专业任务委派给相应角色的成员。

## 从 Skill 到 Playbook

**Skill 沉淀个体如何做事的经验，Playbook 沉淀组织如何共同做事的经验。**

Playbook Spec 为积累组织经验提供了一个结构化的载体。
例如，如何评审一份补丁可以写成 Skill，如何组织评审、修复和复验可以写成 Playbook。

**Agent = Model × Harness × Context**

Model 提供推理能力，Harness 提供工具和执行环境。
Context 让 Agent 知道要做什么、有哪些约束、工作进展到了哪一步。
Session 是积累和延续上下文的重要载体。例如，评审成员在会话里追踪调用链、复现问题。
复查补丁时，评审成员可以沿用原会话，按上次的步骤验证问题是否解决。

**Playbook = N × Agent + 分工 + 协作**

Playbook 可以把原本由一个 Agent 在一个会话里持续推进的工作，按角色分给多位成员。
N 是实际参与的成员数，包含 Leader。同一角色可以有多位成员。

- **分工** 明确每个角色负责什么、能做哪些决定。
  例如，[Shipyard](playbooks/shipyard/PLAYBOOK.md) 约定哪些改动需要独立评审、由谁评审。
- **协作** 约定成员如何交接工作、共享证据和确认结果。
  例如，评审成员把复现步骤交给开发成员，补丁更新后由原评审成员复查。

**Main Session（主会话）** 是你与 Leader 的对话，承载你这次的交付意图。
你可以在这里澄清需求、要求修复，也可以同时推进多个目标。
Leader 负责让大家对目标和约束的理解保持一致。即使在同一主会话中重新激活 Shipyard，
Leader 也会把后续工作交回原成员，成员尽量沿用原会话。
成员通过 Board 共享目标、进展和决策，形成团队的共享上下文。

Leader 汇总结果时，会对照你最新的要求。比如，验收成员确认日期过滤正确，
评审成员却发现老客户端不传日期就无法导出。两份结论都成立，兼容性要求仍未满足。
Agent 可以据此安排修复和复验，无需你在会话之间传话。

**分工也让团队可以按角色选择模型。** Leader 要理解你的意图、协调分工、判断交付证据是否充分。
就像团队负责人未必是技术最强的人，Leader 也未必需要用最强的模型。
例如，迁移一个编译器时，可以让擅长技术推理的模型承担架构分析，
由擅长协调的模型担任 Leader，对最终交付负责。

## 谁来推进工作？

在同一主会话中使用同一 Playbook 协作的成员组成一个 **Team**。
激活 Playbook 后，团队就能收发消息、使用协作工具。
即使只有一位成员，Playbook 中的交付要求和权限规则也照常适用。

- **Role（角色）** 定义职责、Skill、可选的 watch 和执行配置。
- **Member（成员）** 是承担某个角色的 Agent。例如，`shipyard/developer/api` 在不同 Board 上代表同一位成员。
- **Main Member（主成员，简称 Main）** 是直接与你对话的 Agent，负责目标和交付，按需邀请其他成员，需要你决定时向你提问。
  **Leader** 是 Main 的默认角色，只有 Main 能担任 Leader。
- **Session（会话）** 可以保存对话历史和工作上下文。
  在同一主会话中使用同一 Playbook 时，每次唤醒成员都会尽力沿用该成员的原会话。
  如果成员所用的 Harness 不支持按 ID 恢复会话，或找不到原会话，该成员可以在新会话中继续工作。
- **Board** 保存同一 Harness、同一主会话中某个 Playbook 的共享记录。
- **Harness** 负责启动成员和投递消息。每个成员都可以使用所在 Harness 提供的 Skill 和内置工具。

声明角色不会启动成员。Leader 通常为每个角色复用同一位成员。
当 API 和界面改动可以独立推进时，可以邀请两位开发者，分别取名 `api` 和 `ui`，后续按名字分派任务。

在 Shipyard 中，哪怕只改一行，也交给开发成员。这位成员正忙时，Leader 可以将追加任务排队。
只有无法委派时，Main 才会[临时顶岗](spec/agent-playbooks-spec.zh-CN.md#leader-顶岗)。自查不能替代独立评审。

按 [Shipyard 的配置](playbooks/shipyard/config.json)，除 Main 外最多可有 10 位成员。
你还可以[限制每个角色的人数](spec/agent-playbooks-spec.zh-CN.md#成员计数)，
并[指定 Harness 和模型](spec/agent-playbooks-spec.zh-CN.md#角色配置)。

## Board 上有什么？

退出、切换 Playbook 或重启 Harness 后，在同一主会话中再次使用 Shipyard，就能接着查阅原来的记录。
换一段主会话或换一个 Playbook，会使用独立的 [Board](spec/agent-playbooks-spec.zh-CN.md#board)。
重新打开 Board 不会自动执行遗留任务，也不会恢复之前的权限或批准。

每位成员按自己的节奏工作，共同完成一次交付。开发成员交出补丁后可以先回到空闲状态，
验收成员继续检查。Leader 汇总证据，判断共同目标是否达成。

Board 是团队的共享上下文。每位成员都能读取名册、在办目标和所有消息，包括发给其他人的消息。
Main 维护目标。成员把其他人继续工作需要的信息写回 Board。

在 Shipyard 中，开发成员可以用 `designs.requested` 向架构师咨询技术问题，
也可以用 `support.requested` 请 Steward 协助查日志。对方用 `replyTo` 直接回复。
涉及范围变更或授权的问题交给 Leader 处理。

可以直接指定收件人。角色也可以声明 `watch: [changes.ready]`，在消息主题（`msg.topic`）精确匹配时参与工作。
两种方式各自独立，同时命中只通知一次。成员查看当前证据，完成后回到空闲状态。
Harness 负责调度和心跳提醒。

## 体验一次委托

这些示例采用 [0.4 草案](spec/agent-playbooks-spec.zh-CN.md)。
[Teamwork](https://github.com/compforge/teamwork) 为宿主提供运行 Playbook 所需的协作机制。
安装前请确认 Harness 支持 `PLAYBOOK.md`、`ROLE.md`、Board 和协作工具。
如果工作只需分派任务和问答，可以参考[简报模板](template/briefing/PLAYBOOK.md)。

将[完整的 shipyard 目录](playbooks/shipyard)复制到项目的
`.agents/playbooks/shipyard/`，然后在聊天中提出请求。

> 用 shipyard 给 CSV 导出增加日期过滤，保持老客户端行为不变，准备一个 PR。

Leader 可以让开发成员追踪查询逻辑，同时让验收成员准备边界用例。
如果项目里没有约定按哪个时区划分日期，Leader 会来问你。你只需回答「按账号时区」，
Leader 将[澄清原文](playbooks/shipyard/PLAYBOOK.md)记入 Board。验收成员可以直接查阅这条记录，
核对零点附近的测试结果。

开发成员[提交候选补丁](playbooks/shipyard/roles/developer/ROLE.md)后，
[验收成员](playbooks/shipyard/roles/verifier/ROLE.md)会在 commit 或 push 前验证补丁。
如果漏掉了零点的记录，验收成员会把复现步骤发给开发成员。开发成员修复后再次提交验收。

补丁通过验收并获得你的授权后，Leader 会[委托](playbooks/shipyard/PLAYBOOK.md)
[Steward](playbooks/shipyard/roles/steward/ROLE.md) 创建 PR。
你可以先拿到 PR 链接。[评审成员](playbooks/shipyard/roles/reviewer/ROLE.md)会在后台评估风险，
决定直接检查 diff、使用自动化评审工具 CCR，或在风险较低时跳过可选评审。
[评审报告](playbooks/shipyard/roles/reviewer/ROLE.md)会说明决策依据和未覆盖的范围。
用户或项目要求的前置评审仍需按时完成。

### 为单个项目定制 Shipyard

如果 Harness 支持[文件覆盖](spec/agent-playbooks-spec.zh-CN.md#文件覆盖)，可以把完整的 Shipyard 放在
`~/.agents/playbooks/shipyard/`。在受信任的项目中，只需把[验收角色文件](playbooks/shipyard/roles/verifier/ROLE.md)
复制到 `.agents/playbooks/shipyard/roles/verifier/ROLE.md`。保留文件头，在正文中增加一条检查要求，
例如「报告验收通过前运行 `make test-exports`」。照常指定 `shipyard` 即可。项目中的角色文件整份生效，
[API 检查清单](playbooks/shipyard/references/verifiers/api-compatibility.md)和 `PLAYBOOK.md` 仍取自用户目录。

## 编写一个 Playbook

回顾一次实际交付。怎样才算完成，谁来检查结果，哪些决定需要你批准？

可以从[简报模板](template/briefing)开始，看看如何分派任务和跟进结果。
[规范](spec/agent-playbooks-spec.zh-CN.md#1-编写-playbook)介绍了文件格式和[决策权限](spec/agent-playbooks-spec.zh-CN.md#决策权限)的写法。
Shipyard 还展示了如何把[何时请人决策](playbooks/shipyard/references/escalation.md)和
[如何验证兼容性](playbooks/shipyard/references/verifiers/api-compatibility.md)等具体经验写进 Playbook。
