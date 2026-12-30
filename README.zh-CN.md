[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Playbooks

**有了 Playbook，你只需和一个 Agent 对话，就能让一支团队把事情做完。**
你可以随时补充要求、调整方向，团队自己协调分工和交接。

比如，给 CSV 导出加日期过滤，做到一半，你在原来的对话里补一句「按账号时区算」。
开发成员会按这个时区计算日期范围，验收成员也会检查当地零点的记录有没有漏掉。

**Playbook** 把一类工作的交付标准、角色分工、协作方式和决策权限写成一组可复用的文件。
直接与你对话的 Agent 负责最终交付，遇到需要你决定的事再来问你。

[试用 Shipyard](#试用-shipyard) · [编写 Playbook](#编写-playbook) · [阅读规范](spec/agent-playbooks-spec.zh-CN.md)

## 从 Skill 到 Playbook

**Skill 沉淀个体如何做事的经验，Playbook 沉淀组织如何共同做事的经验。**
Playbook Spec 为积累组织经验提供了一个结构化的载体。

**Agent = Model × Harness × Context**

模型负责推理，Harness 提供执行环境和工具，Context 让 Agent 了解目标、约束和进展。
Session 是积累和延续上下文的重要载体。

**Playbook = N × Role + 分工 + 协作**

N 是角色数，包含 Leader，同一角色可以由多位成员（Member）担任。
分工明确各角色负责什么。协作约定说明要汇报哪些进展、何时给谁发什么消息。参见[三条协作原则](docs/collaboration.md#三条协作原则)。

- **计算跟着数据走。** 优先把工作交给已有相关上下文、成果和资源访问权限的成员。
- **问题跟着能力走。** 遇到自己解决不了的问题，直接找有能力或有权解决它的成员。
- **法无禁止即可为。** 在任务和授权范围内，成员自主选择做法。底层工具执行门禁检查，只有拦截操作时才提示原因和可行的下一步。

分工也让团队可以[按角色选择模型](docs/organization.md)。Leader 负责协调和判断交付证据是否充分，
团队可以把推理能力更强的模型用在架构设计等任务上。

## 团队如何协作

你与主成员 Main 的对话称为 **Main Session（主会话）**，承载这次交付意图。Main 始终担任 **Leader**，按需委派专业工作。
在同一主会话中使用同一 Playbook 协作的成员组成一个团队（Team）。他们可以在各自的会话中工作，通过 **Board** 共享目标、消息和证据。
Board 和各成员与本团队工作相关的上下文共同构成 [Playbook Context](docs/context.md)。同一位 Leader 可以在主会话中同时带多支团队，每支团队有自己的 Board。

```mermaid
flowchart TB
    User[用户] <--> Main[Main · Leader]
    Main <--> Board[(Board · 共享上下文)]
    Board <--> A[架构]
    Board <--> D[开发]
    Board <--> V[验收]
    Board <--> S[协作支持]
    Board <--> O[运维]
    Board <--> R[评审]
```

成员可以点名联系同事（Direct），也可以发布消息，由 Harness 通知订阅了该主题的成员（Watch）。
Harness 还可以用心跳提醒（Heartbeat）帮助成员检查遗漏。成员根据目标和当前证据决定下一步，**工作流在运行时形成**。

例如，已有补丁可以直接交给验收成员。需要修改时，开发成员交出补丁后就可以空闲，
验收成员接着检查。遇到技术分歧，成员还可以直接咨询架构师。

多数交接只需一条短消息，写清结论并引用已有证据。团队需要反复查阅或持续更新一份材料时，
例如日期边界用例清单，可以在本团队的 [Board](spec/agent-playbooks-spec.zh-CN.md#board) 上共享 **Artifact（可变的共享工作产物）**。
即使从旧消息查阅，读到的也是当前清单。单独修改清单不会唤醒成员。

在同一 Harness 和主会话中重新打开同一 Playbook，团队可以继续查阅原来的 Board。
Harness 会尽量复用成员会话。旧任务不会自动重放，之前的批准也不会自动恢复。

## 试用 Shipyard

[Shipyard](playbooks/shipyard/PLAYBOOK.md) 是一个软件交付 Playbook。
先在支持的宿主中[安装 Teamwork](https://github.com/compforge/teamwork)，
再将[完整的 Shipyard 目录](playbooks/shipyard)复制到受信任项目的 `.agents/playbooks/shipyard/`，在聊天中提出请求。

> 用 shipyard 给 CSV 导出增加日期过滤，保持老客户端行为不变。

在使用 PR 或 MR 的项目里，你要求实现变更时，Shipyard [默认交付 PR 或 MR](playbooks/shipyard/authority/inform.md)。
你也可以指定只在本地修改。只要求分析或评审时，团队不会发布变更。

1. **明确需求。** 如果项目没有约定时区，Leader 会问你，并把「按账号时区」记入 Board。
2. **实现与验收。** [开发成员](playbooks/shipyard/roles/developer/ROLE.md)发布 `changes.ready`。
   [验收成员](playbooks/shipyard/roles/verifier/ROLE.md)订阅了这个主题，会检查零点边界和老客户端。
   如果遗漏了零点的记录，验收成员把复现步骤发给开发成员，修复后重新验收。
3. **交付。** 补丁通过独立验收和必需的前置评审后，Leader 委托
   [Steward](playbooks/shipyard/roles/steward/ROLE.md) 按需提交、推送并创建或更新 PR。
   目标明确且具备所需权限时，Shipyard 无需另行请示。你会收到链接、目标分支、最新提交和待完成的检查项。
   团队继续跟进检查，合并由你决定和执行。
4. **跟进评审。** [评审成员](playbooks/shipyard/roles/reviewer/ROLE.md)按风险决定如何开展建议性评审，
   并报告结论和未覆盖的范围。你明确要求修复后，团队才会处理这些建议。

不同角色可以拥有相同的**能力（Capability）**，承担不同的**职责（Responsibility）**。
开发成员可以查阅有权访问的 Pod 日志，验证对过滤逻辑的猜测。[Operator](playbooks/shipyard/roles/operator/ROLE.md) 可以用同一份日志排查服务异常。
部署需要 Leader 在获得授权后单独发起，部署后由验收成员独立验证。

多位开发成员共同交付一个补丁时，各自选择工作树，发布 `changes.contributed`。
[架构成员](playbooks/shipyard/roles/architect/ROLE.md)负责集成，统一提交验收。
详见[多人交付同一个补丁](docs/collaboration.md#多人交付同一个补丁)。

如果 Harness 支持，可以为单个项目使用[文件覆盖](spec/agent-playbooks-spec.zh-CN.md#文件覆盖)。
例如，将完整的 Shipyard 放在 `~/.agents/playbooks/shipyard/`，将验收角色文件复制到项目的
`.agents/playbooks/shipyard/roles/verifier/ROLE.md`。保留文件头，在正文增加「验收通过前运行 `make test-exports`」。

## 编写 Playbook

从一次实际交付出发，写下怎样才算完成、谁能做哪些决定、成员需要共享什么。
可以复制[简报模板](template/briefing)，从两个文件开始。

- [PLAYBOOK.md](template/briefing/PLAYBOOK.md) 描述适用场景、交付标准和 Leader 的职责，列出可用角色。
- [roles/researcher/ROLE.md](template/briefing/roles/researcher/ROLE.md) 描述研究员负责核对哪些事实、需要向谁提问、怎样报告证据。

按需补充 [Skill 和订阅主题](spec/agent-playbooks-spec.zh-CN.md#文件格式)、[决策权限](spec/agent-playbooks-spec.zh-CN.md#决策权限)和[角色配置](spec/agent-playbooks-spec.zh-CN.md#角色配置)。
Shipyard 还展示了如何沉淀[需要用户决策的情形](playbooks/shipyard/references/escalation.md)和 [API 兼容性检查方法](playbooks/shipyard/references/verifiers/api-compatibility.md)。

## 规范与实现

[Playbook Spec 0.4 草案](spec/agent-playbooks-spec.zh-CN.md)定义文件格式、协作约定和兼容性检查场景。
[Teamwork](https://github.com/compforge/teamwork) 为支持的宿主实现 Playbook 发现、成员调度和消息投递。

| 设计专题 | 读者问题 |
| --- | --- |
| [从 Agent 到 Playbook](docs/organization.md) | 什么时候值得拆分角色，怎样选择模型？ |
| [会话与共享上下文](docs/context.md) | 怎样让不同成员、不同会话对目标和证据保持一致？ |
| [事件驱动的协作](docs/collaboration.md) | 消息如何驱动工作，哪些事情需要 Leader 介入？ |
