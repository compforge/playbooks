# Agent Teams 规范

**草案 0.2** · [English](agent-teams-spec.md)

一个 **Team** 是一组放在同一目录中的协作指令。Harness 可以发现它，并在一段对话中激活它。
与用户对话的 Agent 担任 **Leader**，对用户的目标负责，按需邀请成员参与。

团队作者决定如何开展工作。Harness 负责发现团队、启动成员和投递消息。
下文的「必须」「应该」「可以」分别表示要求、建议和可选行为。

### Role、Member 和 Session

- **Role（角色）** 定义职责、引用的 Skill、协作工具和执行配置。每个成员角色只需声明一次。
- **Member（成员）** 是在一次 Team 激活中担任某个角色的参与者。Harness 可以让多个成员同时担任同一角色。
- **Session（会话）** 是 Harness 为一个成员维护的私有对话历史和工作上下文。即使角色相同，不同成员也必须拥有独立的会话。

例如，`members: [architect, developer]` 声明了两个角色。Leader 邀请两位架构师和四位开发者时，
六位成员各自拥有独立的会话。如果团队使用 [Board](#board)，他们共享本次激活的 Board。
Leader 继续在用户原有的对话中工作。

## 1. 编写 Team

最小的 Team 包含两个文件。下面这个团队根据用户提供的资料撰写决策简报。

```text
briefing/
├── TEAM.md
└── members/
    └── researcher/
        └── MEMBER.md
```

**`TEAM.md`** 描述什么任务适合这个团队，列出可用的角色。正文指导当前对话中的
Agent 如何担任 **Leader**。Leader 是隐含角色，无需单独声明，也不列入 `members`。

```markdown
---
spec: "0.2"
name: briefing
description: 根据已有资料准备决策简报，核实有争议的主张。
members: [researcher]
---

你对最终建议负责。请 researcher 核实可能改变建议的主张。
遇到疑问先查已有资料，再决定是否询问用户。
交付建议、支持它的证据和仍有疑问的地方。
```

**`members/researcher/MEMBER.md`** 定义研究员角色。

```markdown
---
description: 追溯争议主张的原始出处，解释证据之间的冲突。
---

查阅原始资料，指出关键段落及其对主张的影响。
如果缺少的事实会改变比较结果，主动向 Leader 提问。
```

### 文件格式

`TEAM.md`、`members/<id>/MEMBER.md` 和协作 Tool 定义都必须采用 UTF-8 Markdown。文件首行和头部结束行都只包含 `---`，
两行之间是 YAML 映射，之后是非空的指令正文。键必须唯一，字符串必须包含非空白字符。
对于 YAML 会解析为数字或布尔值的字符串，请加引号。

以下字段适用于 `TEAM.md` 和 `MEMBER.md`。

| 字段 | 位置 | 含义 |
| --- | --- | --- |
| `name` | Team 必填 | 团队标识，必须与目录名一致。 |
| `description` | 两者必填 | 什么时候使用这个团队，或这个角色负责什么。 |
| `members` | Team 必填 | 可用角色的标识列表，非空且不重复。列表不指定成员数量或调度顺序，列出角色不会自动启动成员。 |
| `subscribe` | 两者可选 | 唤醒该角色的 Board 主题列表，精确匹配，不能重复。默认为 `[]`。 |
| `skills` | 两者可选 | 本角色可按需使用的 Skill 名称列表，名称不能重复。 |
| `spec` | Team 可选 | 字符串格式的规范版本，省略时为 `"0.2"`。 |

团队和角色标识必须匹配 `^[a-z0-9]+(-[a-z0-9]+)*$`。角色名 `leader` 保留。
列表中的每个角色 `id` 必须对应 `members/<id>/MEMBER.md`，角色标识取自目录名。
未列出的文件不定义角色。团队可以附带 `references/` 等资料。
本地链接相对于引用它的文件解析。Harness 必须拒绝解析后越出团队目录的定义文件路径。

激活前，Harness 必须拒绝格式错误或版本不支持的定义，指出出错文件并保留当前对话。
对未知字段应该给出提示。可移植的行为不能依赖未知字段。

### 决策权限

Team 可以在 `TEAM.md` 同级目录下添加 `authority/`。每份文件都用普通 UTF-8 Markdown
描述规则，由文件名确定级别，无需 YAML 头部，也无需在 `TEAM.md` 中登记。

| 级别 | 文件 | 规则命中时的行为 |
| --- | --- | --- |
| L1 自行处理 | [`authority/act.md`](../teams/shipyard/authority/act.md) | 在职责范围内自行处理，无需为该决定单独知会或请示。 |
| L2 知会 | [`authority/inform.md`](../teams/shipyard/authority/inform.md) | 在约定的时机通知指定的人或角色，无需等待回复即可继续。 |
| L3 请示 | [`authority/consult.md`](../teams/shipyard/authority/consult.md) | 行动前必须取得人对具体操作和目标的明确批准。其他独立工作可以继续。 |

每条规则写清楚谁在什么条件下做什么。L2 还要写明通知对象和内容。
L3 由 Member 通过 Leader 向人请示。沉默或 Board 消息都不能代替批准。
批准只覆盖约定范围，目标变化后需要针对新目标重新判断授权。

Harness 必须在 Leader 和 Member 行动前向其提供适用的规则，订阅 Board 事件而启动的成员也一样。
同一动作命中多个级别时，按最高级别判断是否需要等待，同时保留已约定的通知义务。
所有级别都受宿主权限和必需检查约束。

目录和每份文件都可省略。文件缺失、为空或仅含空白字符时，该文件不提供规则。
没有规则命中时，Harness 自行决定如何处理，Team 不指定默认级别。

要调整某个动作的级别，把对应规则移到另一份文件即可。例如，随着发布流程成熟，
团队可以把预发布环境的部署从 `consult.md` 移到 `inform.md`，再移到 `act.md`。

### Board

**全员可读，按职责写入，按需唤醒。**

Board 是可选的，用于在同一对话的一次 Team 激活中共享上下文。启用 Board 时，
Harness 必须允许 Leader 和每位成员读取所有分区。草案定义了三个逻辑分区（Zone）。
可以把这三个分区想成即时通讯群里的群成员列表、群公告和群消息。

1. **Members（成员名册）** 列出当前成员。Harness 为每位成员维护一条记录，包含成员标识、
   担任的角色、加入时间和上次唤醒时间。首次唤醒前，上次唤醒时间可以留空。
   `members` 中声明的角色只有在成员以该角色加入时才会出现在名册中。
2. **Goals（近期目标）** 说明团队接下来要完成什么。Leader 根据用户的最新请求维护一个或多个
   近期目标，确保它们与本次激活的总体目标一致。
3. **Messages（成员交流）** 保存 Leader 和成员之间交流的消息原文。各角色声明用于发布消息的
   写工具，并订阅需要唤醒自己的主题。

更新 Members 或 Goals 本身不得触发主题唤醒。查阅任一分区都不算唤醒，也不会订阅主题、
唤醒参与者或赋予写权限。Harness 应该按需加载内容，避免把每次更新注入每个会话。

未来还可以增加 **Docs（群文档）** 和 **Pins（置顶）** 等分区，置顶条目可以引用消息原文。

#### 按需查阅原文

在 Messages 分区，Harness 必须允许 Leader 和每位成员列举主题与历史消息、跨主题搜索、
按 ID 回读完整消息，例如通过 `board_list`、`board_search` 和 `board_read`。
即使角色没有写工具或订阅，也可以在本次激活中查阅加入前的消息。

团队应该保留适合全员共享的原始证据或来源引用。Board 不公开私有会话历史，
读取 Board 不会授予对外部资料的访问权限。下图节选自 [shipyard](../teams/shipyard/TEAM.md)。

```text
shipyard/
├── TEAM.md
├── tools/record-request.md
└── members/
    ├── developer/
    │   ├── MEMBER.md
    │   └── tools/submit-change.md
    └── reviewer/
        ├── MEMBER.md
        └── tools/report-review.md
```

团队根目录 `tools/*.md` 声明 Leader 的写工具，`members/<id>/tools/*.md` 声明对应角色的写工具。
Harness 必须为各角色发现并生成各自的工具。目录缺失或为空时，该角色没有消息写权限。
只靠分派和问答协作的 Team 可以省略所有工具和订阅，无需 Board。

#### 写入方定义数据契约

[开发成员的工具](../teams/shipyard/members/developer/tools/submit-change.md)定义每个版本需要共享的信息。

```markdown
---
name: submit-change
description: Share a candidate for independent verification.
operation: write
topic: changes.ready
input:
  type: object
  required: [task, base, revision, summary, evidence]
  properties:
    task: {type: string, minLength: 1}
    base: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    summary: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Publish once per immutable revision. Include the agreed behavior in the
summary and the checks run, observed results and gaps in the evidence.
```

| 字段 | 含义 |
| --- | --- |
| `name` | 与文件名去掉 `.md` 后一致，遵循角色标识格式。同一角色内唯一。 |
| `description` | 供角色选择工具的说明。 |
| `operation` | 固定为 `write`。 |
| `topic` | 精确的 `channel.event`，两部分均须匹配 `^[a-z][a-z0-9_-]*$`。 |
| `input` | 描述消息数据的 JSON Schema（2020-12），根类型必须是 `object`，引用限于本 Schema 内部。 |

以上字段均为必填。工具正文说明使用时机和需要提交的证据。每个主题必须恰有一个写工具，
可以没有订阅者。Harness 必须拒绝旧的角色级 `board` 字段、未知工具字段、无效 Schema、
重复的写入方和缺少写入方的订阅。工具定义不得指定可执行代码，Harness 不能将正文当作脚本运行。

#### 角色声明唤醒条件

Leader 的 `subscribe` 在 `TEAM.md` 头部声明，各成员角色的订阅在对应的 `MEMBER.md` 头部声明。
例如，[评审成员](../teams/shipyard/members/reviewer/MEMBER.md)订阅了以下主题。

```yaml
subscribe: [operations.mr_created]
```

`subscribe` 只决定哪些新消息会唤醒该角色。省略或留空列表时，Board 更新不会唤醒该角色。
例如，评审成员可以主动查阅需求原文和设计。只有 `operations.mr_created` 会因订阅唤醒它。
后台评审发布的 `reviews.reported` 对全员可见，只有 Leader 订阅。

### Skill 与执行环境

Team 声明的协作工具用于向 Messages 发布消息。每个 Member 都可以使用所在 Harness 允许的通用能力。
例如，评审成员可以用 Harness 的内置工具查看代码差异，再用 Board 工具发布评审结果。
`skills` 列出角色需要引用的 Skill，不限制角色使用 Harness 提供的其他 Skill。

`TEAM.md` 的 `skills` 属于 Leader，各成员角色分别声明自己的 Skill 引用。
Harness 必须按名称从角色的 Skill 目录中解析引用，并让该角色知道解析结果或不可用原因。
需要时再加载 Skill 正文。如果角色指令允许，可以采用等效方式。
必要能力缺失时，向 Leader 说明阻塞原因。引用 Skill 不会授予权限或触发安装。

Harness 通常在有任务时启动原生子 Agent 担任 Member。只要保持相同的角色、通信和续跑保证，
也可以选择外部 Coding Agent 等其他执行后端。

### Member 配置

Team 可以在 `MEMBER.md` 旁用 `members/<id>/config.json` 设置该角色的默认执行配置。
这些配置适用于担任该角色的每个成员。例如，
[Steward](../teams/shipyard/members/steward/MEMBER.md) 负责日常协助和交付，
可以选用本机某个执行环境里速度更快的模型。

```json
{
  "profile": "delivery",
  "model": "fast-model"
}
```

文件是 UTF-8 编码的 JSON 对象。两个字段均可省略，填写时必须是非空字符串。
`profile` 引用宿主定义的执行环境。不同环境可以对应不同 Harness 或不同版本。
`native` 表示宿主原生子 Agent。`model` 选择该环境中的模型。
启动命令、凭据、通信协议、权限和工作区绑定由宿主管理，Team 禁止在此文件中指定这些内容。

激活时逐字段解析，优先使用宿主针对该角色的显式覆盖，其次使用文件中的值，
最后使用宿主默认值。文件缺失与 `{}` 等效。配置无效、含有未知字段或指定的环境不可用时，
必须在接管对话前拒绝激活。如果只有启动时才能发现模型不可用，必须向 Leader 报告阻塞原因。
禁止静默替换模型或执行环境。同一次激活内，追加任务、答复和订阅唤醒均复用对应成员的原绑定。

## 2. 使用 Team

### 发现与激活

1. Harness 从配置的根目录中发现 `<root>/<name>/TEAM.md`。
   建议使用项目级 `.agents/teams/` 和用户级 `~/.agents/teams/`。
   必须提供团队名称和描述供选择，避免把全部角色的指令提前放进对话。
   遇到同名团队时，标明来源，激活前确定使用哪一个。禁止合并同名定义。
2. 普通请求可以由当前 Agent 直接处理。用户可以点名使用 Team，Harness 也可以根据目标
   匹配 Team 的 `description`。仅列举或讨论 Team 时不能激活它或创建 Board。
3. 激活时，当前 Agent 应该担任 Leader。Harness 必须保留用户当前的对话，让 Leader 获得
   原请求、相关上下文、Team 正文及所列各角色的标识和描述。Leader 立即处理触发激活的请求。
   用户应该能看到哪个团队接手了工作。
4. 在用户退出或切换 Team 前，该对话中的后续消息必须送达当前 Leader。
   其他对话不能继承这次激活。退出或切换后停止向旧 Leader 路由新消息。
   迟到的结果必须仍归属于原来的工作。

### 协作

Leader 可以直接分派任务，Board 订阅也可以触发成员启动。
无论哪种方式，Harness 都必须向成员提供该角色的指令、团队目标和行动所需的上下文。
直接分派时附上 Leader 的具体任务。订阅触发时附上事件对应的消息引用，成员据此读取消息，
按角色指令行动。角色指令只对担任该角色的成员生效。

Harness 必须能向同一成员追加任务，并提供继续工作所需的上下文。
多个成员担任同一角色时，仅凭角色标识无法确定具体接收者。
追加任务、答复或 Board 事件再次唤醒同一成员时，如果原会话仍可用，Harness 应该复用该会话。

成员必须能在任务结束前主动提问或报告阻塞。
Harness 必须把问题、决策和结果送到预期接收者，并让其能区分发送者和对应任务。
成员可以通过 Leader 联系其他成员，成员直接通信是可选能力。

Leader 应该先查已有证据并咨询其他成员。需要用户决策时，提出具体问题，
尽量继续推进独立工作。用户答复后，必须通过 Leader 将答案送回等待中的成员，
用户无需再发指令要求继续。权限请求仍受宿主授权规则约束。

### 绑定工具与投递 Board 事件

1. **检查能力。** 激活前，Harness 必须校验所有角色，确认能提供声明的操作和唤醒能力。
   如果无法提供，必须指出角色和缺失的能力，拒绝激活并保留当前对话。禁止静默改由 Leader 转发。
   如果到启动外部成员时才发现能力不可用，必须向 Leader 报告。
2. **绑定工具。** Harness 必须将通用读取能力绑定到当前激活实例，并只向各角色提供其声明的写工具、
   说明和正文。发布者身份和主题由绑定确定，调用者不能改写。每次读写都必须校验激活实例，
   包括列举、搜索和按 ID 回读。原生工具、MCP 或等效适配器均可实现。
3. **发布与读取。** Harness 必须先按写工具的 `input` 校验数据。有效写入向绑定主题追加一条消息，
   返回本次激活内唯一的 ID。消息包含 ID、发布者、主题及完整的原始数据。消息和引用都必须能
   标明发布者是 Leader，还是哪位成员及其担任的角色，即使多位成员担任同一角色也能区分。
   消息必须先可读再唤醒订阅者。被拒绝的写入不得保存或唤醒。Board 消息不能授权行动。
4. **唤醒订阅者。** 角色订阅从激活时生效，即使尚无成员加入。每条新消息只唤醒精确匹配的订阅者，
   排除发布者。Harness 必须启动或恢复接收者，若接收者正忙则将通知排队，无需 Leader 中转。
   每条消息对同一接收者最多通知一次，附上发布者、主题和可回读的消息引用。合并通知时必须
   保留每条引用。投递失败必须向 Leader 报告。直接分派任务和答复提问仍可独立唤醒成员。
5. **隔离激活实例。** 激活结束时必须撤销工具绑定并停止待投递的通知。下次激活不能继承
   上次的 Board 内容、权限或订阅。即便在同一项目中使用同一个 Team，不同对话也必须拥有独立的
   Board。一个对话中的 Board 内容不能被另一个对话读取或唤醒其中的角色。

### 持续负责

Team 激活期间，即使 Leader 的上一轮执行已经结束，成员返回结果、执行失败或收到所需答复时，
Harness 也必须能让 Leader 继续行动。消息投递失败或执行上下文丢失时，必须向 Leader 报告。
如果需要另开会话继续工作，Harness 必须说明原会话历史已丢失，不能报告原会话恢复成功。
后台执行和宿主重启后的恢复属于可选能力。

Leader 对照用户目标和团队指令判断进度，决定继续工作、请求决策、说明具体阻塞或交付结果。
一次对话轮次或成员任务结束，不能单独作为目标达成的依据。评审和验收方式由各 Team 自行约定。

## 3. 检查实现

| 场景 | 可观察结果 |
| --- | --- |
| Harness 支持同一角色有多位成员，根据两个角色的声明启动两位架构师和四位开发者。 | 六位成员各有独立的会话。若启用了 Board，六人共享同一个 Board。 |
| Leader 给两位架构师中的第二位追加任务，原会话仍可用。 | 第二位架构师收到任务，应该在原会话中继续工作。 |
| 成员的会话丢失，Harness 另开会话。 | Leader 获知原会话历史已丢失。 |
| 只有 Steward 角色选择了模型，宿主仅覆盖它的执行环境。 | 每位 Steward 在该环境使用指定模型。其他角色沿用宿主默认值。 |
| 配置中出现启动命令或未知的执行环境。 | 激活失败，保留原对话。 |
| 两位架构师先后加入，一位开发者查阅 Members。 | 名册分别列出两位架构师、各自的加入时间和上次唤醒时间（如有）。查阅不改变唤醒时间。 |
| 两位开发者在同一主题下发布消息。 | 阅读消息原文或引用都能区分是哪位开发者发布了该消息。 |
| 用户要求交付前先检查兼容性，Leader 更新 Goals。 | 所有成员都能看到这项近期目标。更新本身不会唤醒订阅者。 |
| 同一项目的两段对话分别激活 shipyard。 | 两个 Board 相互独立。一边发布的新版本只唤醒本次激活的订阅者，另一边看不到该消息。 |
| 询问有哪些 Team 能写简报。 | 能看到目录，没有 Team 接管对话。 |
| 请 briefing 团队比较两个方案。 | Leader 直接处理这条请求，用户无需重复。 |
| `authority/` 目录缺失、文件留空或没有规则命中。 | Harness 按自身策略处理，Team 不指定级别。 |
| 发布报告的规则从 `consult.md` 移到 `inform.md`。 | 指定接收者收到通知，Team 不再要求等到回复后才能继续。 |
| Board 事件触发的动作同时命中 `act.md` 和 `consult.md`。 | 该动作等待人批准，其他工作继续。 |
| 成员问该用哪种预算，用户回复「按年度预算算」。 | Leader 将答复送回对应任务，成员继续工作，用户无需再发指令。 |
| 成员发现两份资料中的总数不一致。 | Leader 能让同一成员继续调查并收到更新后的结论。 |
| 另一段对话或新团队已激活，旧结果此时才返回。 | 结果仍归属原任务。 |
| 某个角色引用的 Skill 不可用。 | 该角色知道缺少哪项能力，可以报告阻塞或使用允许的替代方法。 |
| 已列出的角色缺少定义文件。 | 激活失败并指出缺失路径，原对话仍可使用。 |
| 没有写工具和订阅的成员接到任务。 | 它可以读取 Members 和 Goals，查阅 Messages 中的历史消息，读取不会触发订阅或唤醒。 |
| 两个写工具声明同一主题，或角色订阅了没有写入方的主题。 | 激活失败，指出主题与相关文件。 |
| 开发成员提交的改动缺少 `revision`。 | 写入失败，没有消息或唤醒。 |
| 评审成员需要核对用户的澄清。 | 它可以按任务搜索并回读原文，发布澄清时无需唤醒评审成员。 |
| 后台评审发布 `reviews.reported`。 | 只有 Leader 收到通知。开发成员可以主动查看报告，当前任务不受干扰。 |
| Harness 无法唤醒订阅者。 | 可以运行 briefing，在接管对话前拒绝激活 shipyard。 |
| shipyard 的开发成员发布 `changes.ready`。 | 仅唤醒验收成员。评审成员仍可读取该版本。 |
| 开发成员尝试发布 `verification.passed`。 | 发布失败，无人被唤醒。 |
| 评审成员忙碌时 Steward 报告 MR 更新。 | Leader 收到通知，评审成员在当前工作结束后收到新版本的消息引用。 |

完整例子见[简报团队模板](../template/briefing/TEAM.md)和[研发交付团队](../teams/shipyard/TEAM.md)。
