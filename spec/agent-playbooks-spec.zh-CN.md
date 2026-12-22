# Agent Playbooks 规范

**草案 0.3** · [English](agent-playbooks-spec.md)

一个 **Playbook** 是一套可复用的指引，说明怎样把一类工作做完，包括交付标准、
可用的角色、决策权限和需要人参与的时机。作者把这些指引放在同一目录中。
Harness 负责发现 Playbook、在对话中激活它、启动成员和投递消息。

一次激活中实际参与工作的成员组成一个 **Team**。直接与用户对话的 Agent
以 **Main Member（主成员，简称 Main）** 的身份加入，始终对用户目标负责。

**默认委派，顶岗只作兜底。** Leader 负责协调工作，按需将专业任务交给相应角色的成员。
声明角色时无需预先安排人选。
无论谁来执行，都须遵守 Playbook 约定的权限和独立性要求。

下文的「必须」「应该」「可以」分别表示要求、建议和可选行为。

### Role、Member 和 Session

- **Role（角色）** 定义职责、引用的 Skill、协作工具和执行配置。**Leader** 是隐含角色，其他角色各声明一次。
- **Member（成员）** 在一个团队中同一时刻必须只担任一个角色。
  Leader 是 Main 的默认角色，只有 Main 可以担任 Leader，也只有 Main 可以[临时顶岗](#leader-顶岗)再切回 Leader。其他成员必须保持加入时的角色。
  在[团队和角色的人数上限](#成员计数)内，Harness 可以让多位成员同时担任同一角色。
- **Session（会话）** 可以保存对话历史和工作上下文。**Main 会话** 是 Main 与用户的对话。

Harness 必须用 Playbook 名、角色名和成员名共同确定成员的全局身份。即使在顶岗期间，
Main 也必须保持 `<playbook>/leader/main` 身份。同一位成员可以参与多个团队，
每个 [Board](#board) 分别记录参与情况。相同的身份不会授予访问其他 Board 的权限。

切换执行后端或会话不影响成员身份。无论成员在本地还是远程运行，
Harness 都应该尽量让各成员的上下文相互独立，并在再次唤醒同一成员时尽量延续其上下文。
上下文隔离和连续性都不作为激活 Playbook 的前提。

例如，`roles: [architect, developer]` 声明了两个角色。工作可以独立拆分时，两位架构师和四位开发者
可以和 Main 共享一个 Board。无需额外创建六个会话，Leader 也能分别向六位成员分派任务。

## 1. 编写 Playbook

最小的 Playbook 包含两个文件。下面这个例子根据用户提供的资料撰写决策简报。

```text
briefing/
├── PLAYBOOK.md
└── roles/
    └── researcher/
        └── ROLE.md
```

**`PLAYBOOK.md`** 描述什么任务适合这个 Playbook，列出可用的角色。正文指导当前对话中的
Agent 如何担任 **Leader**。Leader 是隐含角色。禁止定义 `roles/leader/ROLE.md` 或在 `roles` 中列出 `leader`。

```markdown
---
spec: "0.3"
name: briefing
description: 根据已有资料准备决策简报，核实有争议的主张。
roles: [researcher]
---

你对最终建议负责。请 researcher 核实可能改变建议的主张。
遇到疑问先查已有资料，再决定是否询问用户。
交付建议、支持它的证据和仍有疑问的地方。
```

**`roles/researcher/ROLE.md`** 定义研究员角色。

```markdown
---
description: 追溯争议主张的原始出处，解释证据之间的冲突。
---

查阅原始资料，指出关键段落及其对主张的影响。
如果缺少的事实会改变比较结果，主动向 Leader 提问。
```

### 文件格式

`PLAYBOOK.md`、`roles/<id>/ROLE.md` 和协作 Tool 定义都必须采用 UTF-8 Markdown。文件首行和头部结束行都只包含 `---`，
两行之间是 YAML 映射，之后是非空的指令正文。键必须唯一，字符串必须包含非空白字符。
对于 YAML 会解析为数字或布尔值的字符串，请加引号。

以下字段适用于 `PLAYBOOK.md` 和 `ROLE.md`。

| 字段 | 位置 | 含义 |
| --- | --- | --- |
| `name` | Playbook 必填 | Playbook 标识，必须与目录名一致。 |
| `description` | 两者必填 | 什么时候使用这个 Playbook，或这个角色负责什么。 |
| `roles` | Playbook 必填 | 可用角色的标识列表，非空且不重复。列表不指定成员数量或调度顺序，列出角色不会自动启动成员。 |
| `subscribe` | 两者可选 | 唤醒该角色的 Board 主题列表，精确匹配，不能重复。默认为 `[]`。 |
| `skills` | 两者可选 | 本角色可按需使用的 Skill 名称列表，名称不能重复。 |
| `spec` | Playbook 可选 | 只支持字符串 `"0.3"`，省略时取该值。 |

Playbook 和角色标识必须匹配 `^[a-z0-9]+(-[a-z0-9]+)*$`。角色名 `main` 和 `leader` 保留。
列表中的每个角色 `id` 必须对应 `roles/<id>/ROLE.md`，角色标识取自目录名。
未列出的文件不定义角色。Playbook 可以附带 `references/` 等资料。
本地链接相对于引用它的文件解析。Harness 必须拒绝解析后越出 Playbook 目录的定义文件路径。

激活前，Harness 必须拒绝格式错误或版本不支持的定义，指出出错文件并保留当前对话。
对未知字段应该给出提示。可移植的行为不能依赖未知字段。

### 决策权限

Playbook 可以在 `PLAYBOOK.md` 同级目录下添加 `authority/`。每份文件都用普通 UTF-8 Markdown
描述规则，由文件名确定级别，无需 YAML 头部，也无需在 `PLAYBOOK.md` 中登记。

| 级别 | 文件 | 规则命中时的行为 |
| --- | --- | --- |
| L1 自行处理 | [`authority/act.md`](../playbooks/shipyard/authority/act.md) | 在职责范围内自行处理，无需为该决定单独知会或请示。 |
| L2 知会 | [`authority/inform.md`](../playbooks/shipyard/authority/inform.md) | 在约定的时机通知指定的人或角色，无需等待回复即可继续。 |
| L3 请示 | [`authority/consult.md`](../playbooks/shipyard/authority/consult.md) | 行动前必须取得人对具体操作和目标的明确批准。其他独立工作可以继续。 |

每条规则写清楚谁在什么条件下做什么。L2 还要写明通知对象和内容。
L3 由 Main 代表团队向人请示，顶岗期间也一样。沉默或 Board 消息都不能代替批准。
批准只覆盖约定范围，目标变化后需要针对新目标重新判断授权。

Harness 必须在每位成员行动前向其提供适用的规则，订阅 Board 事件而启动的成员也一样。
同一动作命中多个级别时，按最高级别判断是否需要等待，同时保留已约定的通知义务。
所有级别都受宿主权限和必需检查约束。

目录和每份文件都可省略。文件缺失、为空或仅含空白字符时，该文件不提供规则。
没有规则命中时，Harness 自行决定如何处理，Playbook 不指定默认级别。

要调整某个动作的级别，把对应规则移到另一份文件即可。例如，随着发布流程成熟，
团队可以把预发布环境的部署从 `consult.md` 移到 `inform.md`，再移到 `act.md`。

### Board

**全员可读、可报进度，协作消息按角色发布和订阅。**

**Board** 是可选的。启用后，Harness、Main 会话 ID 和 Playbook 名共同确定一个 Board。
退出、切换 Playbook 再切回，或重启 Harness 后，只要这三项相同，再次激活时就必须打开原来的 Board。
其中任一项不同，就使用独立的 Board。每次激活决定谁能在何时操作这个 Board。

Harness 必须保留下列两个逻辑视图，供 Board 上的每位成员在本次和后续激活中查阅。展示和存储方式由 Harness 决定。

#### Current（现状）

**Current** 用三个分区呈现 Board 的当前状态。

1. **Members（成员名册）** 列出所有成员，从激活起就包含 Main。Harness 必须为每位成员维护一条记录，
   包含成员标识、当前角色、加入时间和上次唤醒时间。首次唤醒前，上次唤醒时间可以留空。
   Main 切换角色时，Harness 在原记录中更新角色。重新打开 Board 保留加入时间和上次唤醒时间。
2. **Goals（在办目标）** 按创建顺序列出目标。每条仅含原文 `text` 和 Harness 记录的创建时间 `createdAt`。
   只有 Main 可以追加目标，或按原文和创建时间显式标记某一项完成，将其从 Goals 中移除。
   多个目标可以并存，哪些仍然有效由成员结合上下文判断。新目标不会自动取代旧目标。
3. **Messages（成员交流）** 保存两类消息的原文。
   - **`progress`（进度）** 是自由文本。Harness 必须允许包括 Main 在内的每位成员直接报告进度，无需声明工具。进度不得触发订阅或唤醒任何人。
   - **`collaboration`（协作）** 通过发布者当前角色声明的写工具发布。只有协作消息可以唤醒主题订阅者。

首次激活时，激活目标成为 Goals 的第一条记录。再次激活时，如果激活目标与某条在办目标原文相同，
Harness 必须复用该条目，保留创建时间和顺序。否则必须按[目标上限](#playbook-配置)处理新增请求。
达到上限后，Harness 必须允许 Main 进入 Board 处理已有工作。

#### History（历史）

**History** 按顺序记录成员在这个 Board 上的操作，包括加入、唤醒、切换角色、追加和完成目标、
发布消息、列举、搜索和读取。每条记录必须能辨认成员、当时的角色、时间、操作和涉及的分区，
有对应条目时附上引用。例如，目标完成后，仍可通过 History 追溯它的创建和完成。无需保留搜索原文。

查阅任一视图不得改变 Current、订阅主题、唤醒参与者或赋予写权限。只有新发布的协作消息能触发主题唤醒。
Harness 应该按需加载内容，避免把每次更新注入每个会话。

#### 按需查阅原文

Harness 必须允许每位成员列举主题、浏览和搜索两类消息、按 ID 回读完整消息。
即使角色没有写工具或订阅，也可以查阅这个 Board 上加入前的消息和此前激活期间的消息。

团队应该保留适合全员共享的原始证据或来源引用。Board 不得自动公开私有对话历史。
读取 Board 不会授予对外部资料的访问权限。下图节选自 [shipyard](../playbooks/shipyard/PLAYBOOK.md)。

```text
shipyard/
├── PLAYBOOK.md
├── tools/record-request.md
└── roles/
    ├── developer/
    │   ├── ROLE.md
    │   └── tools/submit-change.md
    └── reviewer/
        ├── ROLE.md
        └── tools/report-review.md
```

Playbook 根目录 `tools/*.md` 声明 Leader 的写工具，`roles/<id>/tools/*.md` 声明对应角色的写工具。
Harness 必须为各角色发现并生成各自的工具。目录缺失或为空时，该角色没有发布协作消息的工具。
只靠分派和问答协作的 Playbook 可以省略所有工具和订阅，无需 Board。

#### 写入方定义数据契约

[开发成员的工具](../playbooks/shipyard/roles/developer/tools/submit-change.md)定义每个版本需要共享的信息。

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

Leader 的 `subscribe` 在 `PLAYBOOK.md` 头部声明，各成员角色的订阅在对应的 `ROLE.md` 头部声明。
例如，[评审成员](../playbooks/shipyard/roles/reviewer/ROLE.md)订阅了以下主题。

```yaml
subscribe: [operations.mr_created]
```

`subscribe` 只决定哪些新的协作消息会唤醒该角色。省略或留空列表时，Board 更新不会唤醒该角色。
例如，评审成员可以主动查阅需求原文和设计。只有 `operations.mr_created` 会因订阅唤醒它。
后台评审发布的 `reviews.reported` 对全员可见，只有 Leader 订阅。

### Skill 与执行环境

每个 Member 都可以使用所在 Harness 允许的通用能力。
例如，评审成员可以用 Harness 的内置工具查看代码差异，再用 Board 工具发布评审结果。
`skills` 列出角色需要引用的 Skill，不限制角色使用 Harness 提供的其他 Skill。

`PLAYBOOK.md` 的 `skills` 属于 Leader，各成员角色分别声明自己的 Skill 引用。
Harness 必须按名称从角色的 Skill 目录中解析引用，并让该角色知道解析结果或不可用原因。
需要时再加载 Skill 正文。如果角色指令允许，可以采用等效方式。
必要能力缺失时，向 Leader 说明阻塞原因。引用 Skill 不会授予权限或触发安装。

Harness 可以使用独立 Agent、原生子 Agent 或其他执行后端。
包括远程 Agent 在内，所有后端都必须满足相同的角色、通信和任务路由要求。

### Playbook 配置

可在 `PLAYBOOK.md` 同级放置 `config.json`，例如 [Shipyard](../playbooks/shipyard/config.json)。

```json
{"maxMembers": 10, "maxGoals": 5}
```

文件必须是 UTF-8 编码的 JSON 对象，仅允许以下可选字段。文件或字段缺失时采用默认值。

| 字段 | 上限 | 默认值 |
| --- | --- | --- |
| `maxMembers` | 非负安全整数。统计所有角色的成员总数，不含 Main。 | 团队总人数不限，各角色上限仍生效。 |
| `maxGoals` | 正安全整数。统计在办目标，激活目标在完成前也占一个名额。 | 5 |

达到目标上限时，Harness 必须拒绝新增，向 Leader 说明上限并保留所有原有条目。
Leader 应先完成已有工作，再承接新目标。每移除一个已完成的目标就腾出一个名额。
追加或移除目标都不会唤醒订阅者。

### 角色配置

Playbook 可以在 `ROLE.md` 旁用 `roles/<id>/config.json` 设置该角色的人数上限和默认执行配置。
例如，要让同一位研究员负责一份简报的全部核查，可以添加 `roles/researcher/config.json`。

```json
{"maxMembers": 1}
```

文件必须是 UTF-8 编码的 JSON 对象。所有字段均可省略，文件缺失与 `{}` 等效。

| 字段 | 含义 |
| --- | --- |
| `maxMembers` | 0 到 9007199254740991 之间的安全整数，含两端。限制该角色的成员人数，不含 Main。省略时仍受团队总人数上限约束（如有）。 |
| `profile` | 非空字符串，引用宿主定义的执行环境。不同环境可以对应不同 Harness 或不同版本。`native` 表示宿主原生子 Agent。 |
| `model` | 非空字符串，选择该环境中的模型。 |

Playbook 或角色配置无效、含有未知字段时，Harness 必须在接管对话前拒绝激活。
对于允许启动成员的角色，如果指定的执行环境不可用，也必须拒绝激活。
启动命令、凭据、通信协议、权限和工作区绑定由宿主管理，Playbook 禁止在这两类文件中指定这些内容。

#### 成员计数

无论同时运行多少位成员，Harness 都必须对直接分派和订阅唤醒同时执行团队和角色的人数限制。
两项上限都不得计入 Main，即使正在顶岗。其他成员按身份在团队和所属角色中各计一次。
各 Board 独立计数。恢复 Board 时，即使还没分派新任务，已有成员也必须计入。未启用 Board 时，按本次激活计数。

- 仅声明角色、订阅或上限时，禁止提前启动成员或预占名额。首次给某位成员分派任务时必须立即计入，即使任务还在排队。
  成员空闲或发生故障后仍占用名额。
- 追加任务、答复、故障恢复和切换会话都必须保留成员身份，同一身份只计一次。
  满员时，若发布消息无需新增成员，订阅通知仍必须送达符合条件的接收者。成员正忙时，通知排队。
- 如果直接分派会超出任一正数上限，Harness 必须在任务排队或启动前拒绝分派，
  向 Leader 说明触及了哪个团队或角色的人数上限，禁止将任务转派给其他成员。

#### Leader 顶岗

只有无法委派时，Main 才可以临时顶岗。例如，现有成员中没有合适的人选，团队或角色的人数上限又不允许新增成员，
或执行后端故障导致该角色的成员都无法工作。任务简单本身不能成为顶岗的理由。
合适的成员正忙时，将追加任务排队或等该成员空闲。

`maxMembers` 为 `0` 时，禁止在对应范围内新增成员。Harness 必须校验配置格式，
跳过这些角色的执行后端可用性检查并拒绝创建成员。

Main 在原对话中临时切换角色，不新增成员或预占名额。每次顶岗时，Main 必须简要记录
无法委派的原因，不得包含敏感信息。
Main 可参考 `ROLE.md` 和其中引用的 Skill，自行选择做法，省去向自己汇报等步骤。
其他人需要据此行动、核验或接手时，将必要信息发到 Board，并保留 Playbook 要求的交接。
任务结束后切回 Leader，无需提供切回的原因。

Harness 必须提供角色指引，只启用当前角色的协作写工具。切回 Leader 后恢复 Leader 的工具。
顶岗不得改变其他成员的分工，也不得把后续工作绑定给 Main。

顶岗时仍须遵守决策权限、宿主权限和独立性要求。无法满足要求时，Main 必须报告阻塞，
禁止将自查当作独立验收或代替人作出批准。

#### 默认执行配置

宿主只能覆盖 `profile` 和 `model`。激活时逐字段解析，优先使用宿主针对该角色的显式覆盖，
其次使用文件中的值，最后使用宿主默认值。例如，负责日常交付的
[Steward](../playbooks/shipyard/roles/steward/ROLE.md) 可以使用以下默认配置。

```json
{
  "profile": "delivery",
  "model": "fast-model"
}
```

如果只有启动时才能发现模型不可用，必须向 Leader 报告阻塞原因。禁止静默替换模型或执行环境。
同一次激活内，即使会话发生变化，追加任务、答复和订阅唤醒也必须沿用对应成员的执行环境和模型。

## 2. 使用 Playbook

### 发现与激活

1. Harness 从配置的根目录中发现 `<root>/<name>/PLAYBOOK.md`。
   建议使用项目级 `.agents/playbooks/` 和用户级 `~/.agents/playbooks/`。
   必须提供 Playbook 名称和描述供选择，避免把全部角色的指令提前放进对话。
   遇到同名 Playbook 时，标明来源，激活前确定使用哪一个。禁止合并同名定义。
2. 普通请求可以由当前 Agent 直接处理。用户可以点名使用 Playbook，Harness 也可以根据目标
   匹配 Playbook 的 `description`。仅列举或讨论 Playbook 时不能激活它或创建 Board。
3. 激活时，当前 Agent 必须以 Main 身份加入并担任 Leader。Harness 必须保留用户当前的对话，让 Main 获得
   原请求、相关上下文、`PLAYBOOK.md` 正文及所列各角色的标识和描述。Leader 立即处理触发激活的请求。
   用户应该能看到激活了哪个 Playbook。
4. 在用户退出或切换 Playbook 前，该对话中的后续消息必须送达 Main，顶岗期间也一样。
   其他对话不能继承这次激活。退出或切换后停止向原团队路由新消息。
   迟到的结果必须仍归属于原来的工作。

### 协作

Leader 自行协调工作。属于已声明角色的专业任务，只要能够委派，Leader 就必须交给该角色的合适成员，
即使任务很简单。仅在无法委派时才可[临时顶岗](#leader-顶岗)。

默认情况下，Leader 应该为每个角色复用同一位成员，将相关的追加任务交给原成员。
只有工作可以独立推进时，才可以在人数上限内增加同角色成员。
Leader 必须为自己邀请的每位成员取一个稳定、有意义的名字，追加任务时沿用原名。
同一角色下的成员名字必须唯一。在 Shipyard 中，可以用 `developer@api` 指代 `shipyard/developer/api`，
用 `main` 指代 `shipyard/leader/main`。成员名默认等于角色名时，本地地址 `developer` 指代
`shipyard/developer/developer`。这些地址在当前 Board 范围内解析。

例如，要比较十家公司的财报，人数允许时，Leader 可以为每家公司分派一位研究员，
用公司名称为成员取名，如 `cedar` 和 `willow`。即使原会话已结束，核实 Cedar 营收的任务
仍交给 `cedar`。

如果 Board 订阅触发了某个角色的首次分派，Harness 必须提供稳定的成员身份，供 Leader 后续指定该成员。
若角色已有固定成员，订阅唤醒必须使用已有成员，禁止另起一位。如何指定成员、如何在多位符合条件的
订阅者中选择接收者，由 Harness 决定。

无论直接分派还是订阅唤醒，Harness 都必须提供角色指令、团队目标和行动所需的上下文，
并附上 Leader 的具体任务或触发订阅的消息引用。角色指令只在履行该角色的职责时生效。

即使没有可复用的会话，Harness 也必须把追加任务送达指定成员。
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
2. **绑定工具。** Harness 必须将读取和报告进度的能力绑定到当前激活实例，并只向各角色提供其声明的协作工具、
   说明和正文。Harness 根据绑定确定发布者身份和当前角色，根据协作工具确定主题。每次读写都必须校验激活实例，
   包括列举、搜索和按 ID 回读。原生工具、MCP 或等效适配器均可实现。
3. **发布与读取。** 对两类消息，Harness 都必须返回该 Board 内唯一的 ID，保留完整的原始内容。
   每条消息都必须包含 ID、类型和 Harness 记录的发布时间。消息和引用都必须标明发布成员和发布时的角色，后续切换角色不得改变这些信息。
   协作消息还必须包含绑定的主题。Harness 必须先按写工具的 `input` 校验数据，再追加协作消息。消息必须先可读再唤醒订阅者。
   被拒绝的写入不得保存或唤醒。Board 消息不能授权行动。
4. **唤醒订阅者。** 角色订阅从激活时生效，即使该角色尚无成员加入。新的协作消息只唤醒精确匹配的订阅者。
   发布者不会以发布时的角色收到通知。Harness 必须启动或恢复接收者，若接收者正忙则将通知排队，无需 Leader 中转。
   每条消息对同一接收者最多通知一次，附上发布者、主题和可回读的消息引用。合并通知时必须
   保留每条引用。投递失败必须向 Leader 报告。直接分派任务和答复提问仍可独立唤醒成员。
   遵守[人数上限](#成员计数)，已有成员照常接收通知。尚无固定成员的角色如果正由 Main 顶岗，
   或其人数上限为零，通知 Main。剩余待新增的订阅者如果无法全部容纳，一并通知 Main，
   不按角色顺序分配剩余名额。名额不足时，通知须注明相关角色和触及的上限。通知不得自动切换 Main 的角色。
5. **结束路由。** 激活结束时必须撤销该次激活的工具绑定并停止待投递的通知。
   再次激活时，Harness 必须重新绑定工具和订阅，由 Main 担任 Leader。
   恢复 Current 和 History 不得重放任务、提问或通知，不得唤醒原有成员或恢复权限和批准。
   即使两个 Board 有相同的成员，读写和唤醒也必须限定在当前 Board 内。

### 持续负责

Playbook 激活期间，即使 Main 的上一轮执行已经结束，成员返回结果、执行失败或收到所需答复时，
Harness 也必须能让 Main 继续行动。消息投递失败、执行上下文或历史丢失时，必须向 Main 报告。
另开会话时，即使完整保留了历史，也不得声称已恢复原会话。
后台执行和重启后恢复执行上下文属于可选能力。启用 Board 时，Harness 仍必须保留 Current 和 History。

Main 维护用户目标，向接手的成员提供目标、约束和必要的上下文。Main 跟踪进度、处理阻塞、
协调相互依赖的任务、解决分歧，将决定传达给团队，并向用户报告进度和结果。
Main 整合各方成果，对照用户目标和 Playbook 的验收标准检查证据，决定继续工作、请求决策、说明具体阻塞或交付结果。
一次对话轮次或成员任务结束，不能单独作为目标达成的依据。评审和验收方式由 Playbook 约定。

## 3. 检查实现

| 场景 | 可观察结果 |
| --- | --- |
| Playbook 在 `roles` 中声明 `main` 或 `leader`。 | 激活失败并指出保留的角色名。 |
| Harness 支持同一角色有多位成员，Playbook 和角色均未设置 `maxMembers`，启动两位架构师和四位开发者。 | 可以分别向六位成员分派任务，无需六个独立会话。若启用了 Board，名册列出这六人和 Main。 |
| 角色声明 `maxMembers: 10` 和订阅。 | 新 Board 上只有 Main，担任 Leader。连续分派相关任务时复用同一位具名成员。 |
| Shipyard 只需改一行，可以启动开发成员。 | Leader 将改动交给开发成员，自己保持 Leader 角色。 |
| 团队满员，负责修复的开发成员正忙。 | Leader 给这位开发成员追加任务或等其空闲，Main 不顶岗处理修复。 |
| 唯一可用的执行后端启动失败，Main 临时顶岗。 | Main 简要记录不含敏感信息的顶岗原因，切回 Leader 时无需另给理由。 |
| Leader 将可独立核查的两份公司财报分给研究员 `cedar` 和 `willow`。 | 即使切换会话，给 `cedar` 追加的任务也只送达这位研究员。 |
| 某角色的首项任务由订阅触发。 | Harness 提供成员身份，Leader 可以直接指定该成员。后续通知不会增加成员。 |
| Playbook 或角色的 `maxMembers` 为 `-1`、`1.5`、`"1"` 或 `9007199254740992`。 | 激活失败并指出配置文件路径。 |
| Playbook 的 `config.json` 包含 `profile`、`model` 或其他不支持的字段。 | 激活失败并指出 Playbook 配置文件路径。 |
| 某角色设置 `maxMembers: 0`，且指定的执行环境不可用。 | Playbook 可激活。直接请求创建该角色的成员时，Harness 拒绝并提示 Leader 顶岗，不启动后端。 |
| Playbook 设置 `maxMembers: 0`，Main 以开发者身份向开发和验收角色共同订阅的主题发布消息。 | 消息标明 Main 担任开发角色。Main 只收到验收角色的订阅通知，不自动切换角色。 |
| Playbook 设置 `maxMembers: 0`，Main 完成的改动需要独立验收。 | Main 不启动其他成员，报告缺少独立验收，暂停依赖该验收的操作。 |
| 只有评审角色设置 `maxMembers: 0`，Steward 发布 MR 消息。 | Leader 收到注明评审角色的通知。只有 Steward 占用团队名额。 |
| 除 Main 外团队最多两人，架构师最多一人。 | 首位架构师加入后，第二位架构师被拒绝。开发者仍可加入，随后评审者因团队满员被拒绝。 |
| 执行后端故障期间，Main 顶岗评审后切回 Leader。后端恢复且仍有名额。 | 下一次评审通知启动评审成员。若该成员后来不可用，临时顶岗不影响其订阅。 |
| 仅剩一个名额，一条消息需要唤醒一位已有成员并新增两位成员。 | 已有成员照常收到消息。Leader 收到一条包含两个待分派角色的通知，可自行决定如何使用剩余名额。 |
| Playbook 或角色设置 `maxMembers: 1` 时，Leader 分别在首位成员的任务排队、成员空闲或发生故障时请求第二位成员。 | 每次都报告触及的人数上限，额外任务不会排队、启动或转派。原成员在新会话中恢复后仍能收到追加任务。 |
| Playbook 或角色设置 `maxMembers: 1` 时，订阅触发首次分派。在另一个新 Board 上，先直接分派任务。 | 两种顺序下，订阅通知都送达各自 Board 上的同一位成员。直接请求另一位成员会失败。 |
| 角色配置为 `maxMembers: 2`，宿主覆盖执行环境。 | 两位成员都可在指定环境接收任务，请求第三位成员会被拒绝。其他角色独立计数。 |
| Leader 给两位架构师中的第二位追加任务，原会话仍可用。 | 第二位架构师收到任务，应该在原会话中继续工作。 |
| 远程 Agent 不支持独立上下文和持久会话，所有必需能力均可用。 | Playbook 可以激活，追加任务送达指定成员。 |
| 成员的执行上下文或历史丢失。 | Harness 向 Leader 报告丢失情况。 |
| 成员另开会话，原有历史完整保留。 | Harness 既不声称恢复了原会话，也不声称历史已丢失。 |
| 只有 Steward 角色选择了模型，宿主仅覆盖它的执行环境。 | 每位 Steward 在该环境使用指定模型。其他角色沿用宿主默认值。 |
| 允许启动成员的角色配置中出现启动命令或未知的执行环境。 | 激活失败，保留原对话。 |
| 两位架构师先后加入，一位开发者查阅 Members。 | 名册分别列出两位架构师、各自的加入时间和上次唤醒时间（如有）。查阅不改变唤醒时间。 |
| Main 顶岗开发时报告进度，再切回 Leader。 | 名册中同一条记录依次显示各角色。后来查阅进度时仍能看到 Main、开发角色和原发布时间。不会唤醒订阅者。 |
| 两位开发者在同一主题下发布消息。 | 阅读消息原文或引用都能区分是哪位开发者发布了该消息。 |
| 默认上限下已有 5 条在办目标，Leader 尝试追加第 6 条。 | 原有 5 条保持不变。完成并移除第 2 条后可以追加，其他 4 条的内容和创建时间不变。 |
| 准备发布期间，Leader 追加兼容性检查目标。 | 后加入的成员能按顺序看到两项目标的原文与各自的创建时间。追加目标不会唤醒任何人。 |
| 退出 Shipyard、切换到其他 Playbook 或重启 Harness，再在原 Main 会话中激活 Shipyard。 | 同一个 Board 保留名册、在办目标、原消息 ID 和 History。Main 回到 Leader 角色，旧绑定失效，遗留任务、唤醒、权限和批准均不延续。 |
| 只改变 Harness、Main 会话 ID 或 Playbook 名中的一项。 | 每种组合有独立的 Board。一个 Board 上的消息对其他 Board 不可见，也不会唤醒那里的订阅者。 |
| 两个 Main 会话在 Shipyard 中分别向 `developer@api` 分派任务。 | 两者都指向 `shipyard/developer/api`。各 Board 上的成员名册、唤醒时间、History 和人数限制相互独立。 |
| 在 Shipyard 中，Main 顶岗开发时发帖，评审成员列举、搜索并读取该消息。 | History 能辨认当时担任开发角色的 `shipyard/leader/main`，也能追溯评审成员对 Messages 的操作。查阅不改变 Current。 |
| 重新打开 `maxMembers: 1` 的 Board，除 Main 外已有一位开发成员。 | 即使另开会话，追加任务仍能送达原开发成员。请求第二位成员被拒绝。 |
| 在 `maxGoals: 1` 且已有一条在办目标时，先用原目标、再用不同目标重新进入。 | 原目标保留创建时间。Harness 向 Main 报告上限，Board 仍可访问。Main 可以显式完成原目标再追加新目标，History 保留两次操作。 |
| 询问有哪些 Playbook 能写简报。 | 能看到目录，未激活任何 Playbook。 |
| 请 Agent 使用 briefing 比较两个方案。 | Leader 直接处理这条请求，用户无需重复。 |
| `authority/` 目录缺失、文件留空或没有规则命中。 | Harness 按自身策略处理，Playbook 不指定级别。 |
| 发布报告的规则从 `consult.md` 移到 `inform.md`。 | 指定接收者收到通知，Playbook 不再要求等到回复后才能继续。 |
| Board 事件触发的动作同时命中 `act.md` 和 `consult.md`。 | 该动作等待人批准，其他工作继续。 |
| 成员问该用哪种预算，用户回复「按年度预算算」。 | Leader 将答复送回对应任务，成员继续工作，用户无需再发指令。 |
| 成员发现两份资料中的总数不一致。 | Leader 能让同一成员继续调查并收到更新后的结论。 |
| 已切换到另一段对话或激活了新的 Playbook，旧结果此时才返回。 | 结果仍归属原任务。 |
| 某个角色引用的 Skill 不可用。 | 该角色知道缺少哪项能力，可以报告阻塞或使用允许的替代方法。 |
| 已列出的角色缺少定义文件。 | 激活失败并指出缺失路径，原对话仍可使用。 |
| 没有写工具和订阅的成员接到任务。 | 它可以读取所有分区、查阅历史进度并发布自己的进度。Main 可以查阅这条进度。全程无人被唤醒，该成员也没有获得发布协作消息的工具。 |
| 两个写工具声明同一主题，或角色订阅了没有写入方的主题。 | 激活失败，指出主题与相关文件。 |
| 开发成员提交的改动缺少 `revision`。 | 写入失败，没有消息或唤醒。 |
| 评审成员需要核对用户的澄清。 | 它可以按任务搜索并回读原文，发布澄清时无需唤醒评审成员。 |
| 后台评审发布 `reviews.reported`。 | 只有 Leader 收到通知。开发成员可以主动查看报告，当前任务不受干扰。 |
| Harness 无法唤醒订阅者。 | 可以运行 briefing，在接管对话前拒绝激活 shipyard。 |
| shipyard 的开发成员发布 `changes.ready`。 | 仅唤醒验收成员。评审成员仍可读取该版本。 |
| 开发成员尝试发布 `verification.passed`。 | 发布失败，无人被唤醒。 |
| 评审成员忙碌时 Steward 报告 MR 更新。 | Leader 收到通知，评审成员在当前工作结束后收到新版本的消息引用。 |

完整例子见[简报模板](../template/briefing/PLAYBOOK.md)和[研发交付 Playbook](../playbooks/shipyard/PLAYBOOK.md)。
