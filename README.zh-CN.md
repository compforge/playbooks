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

**Skill 沉淀做事的经验，Playbook 沉淀组织工作的经验。**

例如，如何评审一份补丁，可以写成 Skill。
[Shipyard](playbooks/shipyard/PLAYBOOK.md) 则约定哪些改动需要独立评审、
交给谁、发现问题后由谁跟进，以及凭什么判断改动可以交付。

适合分出去的工作，往往也适合有自己的上下文。评审成员可以在自己的会话里
追踪调用链、对照历史改动、复现问题。其他成员可以直接根据它分享的结论、
证据和复现步骤继续工作，需要时再查阅细节。

收拢结果时，Agent 要回到你最初的目标。比如，验收成员确认日期过滤正确，
评审成员却发现老客户端不传日期就无法导出。两份结论都成立，兼容性要求仍未满足。
Agent 可以据此安排修复和复验，无需你在会话之间传话。

## 谁来推进工作？

每次激活 Playbook，实际参与这次工作的成员组成一个 **Team**。
即使只有一位成员，Playbook 中的交付要求和权限规则也照常适用。

- **Role（角色）** 定义职责、Skill、工具和执行配置。
- **Member（成员）** 的全局身份由 Playbook 名、角色名和成员名共同确定。
  例如，`shipyard/developer/api` 可以参与多个 Board，各 Board 分别记录这位成员的参与情况。
- **Main Member（主成员，简称 Main）** 是直接与你对话的 Agent，负责目标和交付，按需邀请其他成员，需要你决定时向你提问。
  **Leader** 是 Main 的默认角色，只有 Main 能担任 Leader 或临时切换角色。顶岗时 Main 仍保留 `<playbook>/leader/main` 身份。
- **Session（会话）** 可以保存对话历史和工作上下文。你与 Main 的对话称为 **Main 会话**。
  Harness 应该尽量让各成员的上下文相互独立，并在再次唤醒同一成员时尽量复用原会话。
- **Board** 保存一段对话中某个 Playbook 的共享上下文，由 Harness、Main 会话 ID 和 Playbook 名共同确定。
- **Harness** 负责启动成员和投递消息。每个成员都可以使用所在 Harness 提供的 Skill 和内置工具。

例如，`roles: [architect, developer]` 声明了两个角色。声明角色不会启动成员。需要分工时，Leader 通常为每个角色复用同一位成员。
当 API 和界面改动可以独立推进时，可以邀请两位开发者，分别取名 `api` 和 `ui`。
Leader 为自己邀请的每位成员取一个有意义的名字，追加任务时沿用原名，即使会话已经切换。

[阅读 0.3 草案](spec/agent-playbooks-spec.zh-CN.md) · [复制模板](template/briefing/PLAYBOOK.md) · [查看研发交付 Playbook](playbooks/shipyard/PLAYBOOK.md)

Shipyard 在 `PLAYBOOK.md` 同级的 [`config.json`](playbooks/shipyard/config.json) 中设置了 `{"maxMembers": 10}`。
各角色合计最多有 10 位成员，恢复 Board 时已有成员仍占名额。Main 即使顶岗也不计入。如果另在 `roles/architect/config.json` 中
设置 `{"maxMembers": 1}`，这 10 人中最多只能有一位架构师。
[人数上限](spec/agent-playbooks-spec.zh-CN.md#成员计数)有助于控制成本，但不限制 token 用量或费用总额。

在 Shipyard 中，哪怕只改一行，也交给开发成员。这位成员正忙时，Leader 可以将追加任务排队。
只有无法委派时，Main 才会[临时顶岗](spec/agent-playbooks-spec.zh-CN.md#leader-顶岗)，
并简要记录不含敏感信息的原因。例如，`maxMembers` 设为 `0` 时，对应范围内不能创建成员。
自查不能替代独立评审。

[角色配置](spec/agent-playbooks-spec.zh-CN.md#角色配置)还可以指定执行环境和模型。

## Board 上有什么？

退出、切换 Playbook 或重启 Harness 后，在同一 Main 会话中再次使用 Shipyard，就能接着查阅原来的记录。
换一段 Main 会话或换一个 Playbook，会使用独立的 [Board](spec/agent-playbooks-spec.zh-CN.md#board)。
重新打开 Board 不会自动执行遗留任务，也不会恢复之前的权限或批准。

所有成员都能查阅两个视图。**Current（现状）** 包含三个分区。

1. **Members（成员名册）** 从激活起就包含 Main。Harness 列出每位成员的当前角色、加入时间和上次唤醒时间。尚未唤醒时，后者可留空。
2. **Goals（在办目标）** 按创建顺序列出目标。再次激活时，同一条在办目标保持原位。
   只有 Main 可以追加目标或显式标记目标完成。每条仅含原文 `text` 和 Harness 记录的创建时间 `createdAt`。
   默认最多同时保留 5 条。新目标不会自动取代旧目标，哪些仍然有效由成员结合上下文判断。
3. **Messages（成员交流）** 保存消息原文，标明发布成员、发布时的角色和时间。
   全员都可以用自由文本报告进度（`progress`），不会唤醒任何人。
   协作消息（`collaboration`）通过当前角色声明的工具发布，会唤醒对应主题的订阅者。

**History（历史）** 记录谁在何时对这个 Board 做了什么。例如，Main 完成一项目标后，
它会从 Goals 中移除，创建和完成记录仍可在 History 中查到。
查阅名册不会改变唤醒时间。更新 Members 或 Goals 本身不会唤醒订阅者。

## 体验一次委托

如果你的 Harness 已支持从 `.agents/playbooks/{name}/PLAYBOOK.md` 发现 Playbook，可以将
[完整的 shipyard 目录](playbooks/shipyard) 复制到项目的
`.agents/playbooks/shipyard/`，然后在聊天中提出请求。

> 用 shipyard 给 CSV 导出增加日期过滤，保持老客户端行为不变，准备一个 PR。

Leader 可以让开发成员追踪查询逻辑，同时让验收成员准备边界用例。
如果项目里没有约定按哪个时区划分日期，Leader 会来问你。你只需回答「按账号时区」，
Leader 将[澄清原文](playbooks/shipyard/tools/record-request.md)记入 Board。验收成员可以直接查阅这条记录，
核对零点附近的测试结果。

[Steward](playbooks/shipyard/roles/steward/ROLE.md) 可以查阅议题历史、准备工作区。
如果 CI 失败，开发成员可以继续追踪查询逻辑，Steward 同时找出失败的运行记录、对应的 commit 和相关日志片段。
Leader 把这些材料转给开发成员，由开发成员诊断原因、决定怎么修。

修复期间，开发成员可以报告「已复现零点记录遗漏」这条进度。准备好待交付的补丁后，调用 [`submit-change`](playbooks/shipyard/roles/developer/tools/submit-change.md)，
只唤醒[验收成员](playbooks/shipyard/roles/verifier/ROLE.md)。如果漏掉了零点的记录，
开发成员会直接收到复现步骤，修复后再次提交验收。已有补丁可以由 Leader 直接交给验收成员。

在 commit 或 push 前，验收成员对候选版本做快速验证，完成项目在该阶段要求的全部检查。
需要创建或更新 MR 时，Leader 确认授权后调用 [`request-delivery`](playbooks/shipyard/tools/request-delivery.md)，
附上验证证据，只唤醒 Steward。
Steward 核对补丁与验证报告一致后，创建或更新 MR。

MR 消息会唤醒[评审成员](playbooks/shipyard/roles/reviewer/ROLE.md)。
Leader 可以直接分享 MR 链接，无需等待[后台评审结果](playbooks/shipyard/roles/reviewer/tools/report-review.md)。
这份报告只唤醒 Leader。项目要求的前置评审仍需按时完成。

这些示例采用 0.3 草案。安装前请确认 Harness 支持 `PLAYBOOK.md`、`ROLE.md` 和声明式协作工具。
[Teamwork](https://github.com/compforge/teamwork) 为宿主提供运行 Playbook 所需的协作机制。
如果工作只需分派任务和问答，可以参考[简报模板](template/briefing/PLAYBOOK.md)。

### 为单个项目定制 Shipyard

如果 Harness 支持[文件覆盖](spec/agent-playbooks-spec.zh-CN.md#文件覆盖)，可以把完整的 Shipyard 放在
`~/.agents/playbooks/shipyard/`。在受信任的项目中，只需把[验收角色文件](playbooks/shipyard/roles/verifier/ROLE.md)
复制到 `.agents/playbooks/shipyard/roles/verifier/ROLE.md`。保留文件头，在正文中增加一条检查要求，
例如「报告验收通过前运行 `make test-exports`」。照常指定 `shipyard` 即可。项目中的角色文件整份生效，
验收工具、[API 检查清单](playbooks/shipyard/references/verifiers/api-compatibility.md)和 `PLAYBOOK.md` 仍取自用户目录。

## 编写一个 Playbook

回顾一次实际交付，想想下次遇到同类工作时，哪些判断值得复用。

- 怎样才算完成了用户的目标？
- 哪些工作适合自己做，哪些可以分出去，交给谁？
- 接手的人需要哪些上下文才能独立推进？
- 哪些信息值得共享，哪些变化需要唤醒其他成员？
- 如何把各方结果放在一起核对，发现遗漏后由谁继续跟进？
- 哪些事需要知会用户，哪些必须等用户做决定？

把这些判断写进 Playbook。

1. 复制[简报模板](template/briefing)，让目录名和 `PLAYBOOK.md` 的 `name` 一致。
2. 说明这个 Playbook 适合哪类工作。在正文中给 Leader 写明交付标准、何时分工、何时询问用户。
3. 为每个成员角色编写 `roles/<id>/ROLE.md`，用 `roles` 列出角色标识，避开保留名 `main` 和 `leader`。由各角色按需引用已有 Skill。
4. 如需[发布协作消息](spec/agent-playbooks-spec.zh-CN.md#board)，在角色定义同级的 `tools/<name>.md` 中声明写工具和数据契约。
   在 `PLAYBOOK.md` 或 `ROLE.md` 中用 `subscribe` 列出需要唤醒该角色的主题。
5. 按需在 `authority/` 下用 `act.md`、`inform.md`、`consult.md` 约定[决策权限](spec/agent-playbooks-spec.zh-CN.md#决策权限)。
   留空文件可清除该级别的规则。省略文件时，优先级较低的同名文件仍可生效。

[规范](spec/agent-playbooks-spec.zh-CN.md) 定义文件布局、激活、问题路由和实现检查。
[何时请人决策](playbooks/shipyard/references/escalation.md)和
[如何验证兼容性](playbooks/shipyard/references/verifiers/api-compatibility.md)等具体经验保存在 Playbook 目录内。
