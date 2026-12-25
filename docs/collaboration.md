# 事件驱动的协作

同样是「给 CSV 导出增加日期过滤，准备一个 PR」，团队可能从三处开始。

| 当前情况 | 下一步 | 决定路径的依据 |
| --- | --- | --- |
| 用户已经提供补丁 | Leader 把候选版本交给验收成员 | 实现已经存在，先确认行为 |
| 需求和接口契约都明确 | 开发成员实现，验收成员检查 | 项目已有可沿用的约定 |
| 旧客户端依赖原来的日期语义 | 先请架构师评估兼容性，再确定改动范围 | 需要决定是否改变既有契约 |

这就是 **Event-driven Choreography（事件驱动的协作）**。Playbook 描述角色负责什么、关注哪些变化、完成后共享什么。
成员依据消息和当前上下文作出判断，工作流在运行时形成。作者可以明确交付前提，无需预先枚举每条执行路径。

## 一条消息怎样推动下一步

[Shipyard 的验收角色](../playbooks/shipyard/roles/verifier/ROLE.md)在 `ROLE.md` 中声明了以下订阅。

```yaml
watch: [changes.ready, operations.deployed]
```

两条消息都需要验收成员关注，但检查对象不同。收到 `changes.ready` 时，验收成员核对候选补丁和原始要求。
收到 `operations.deployed` 时，它要核对运行环境、镜像摘要和部署后的实际行为。

以一次出现缺陷的交付为例，下图只展示关键消息。所有箭头都表示通过 Board 传递的消息。

```mermaid
sequenceDiagram
    participant L as Leader
    participant D as Developer
    participant V as Verifier
    participant S as Steward
    L->>D: 分派日期过滤任务
    D->>V: changes.ready · 补丁 A
    opt 零点记录缺失
        V->>D: verification.failed · 复现步骤
        D->>V: changes.ready · 补丁 B
    end
    V->>L: verification.passed · 已验证版本和证据
    opt 已满足前置检查并获得交付授权
        L->>S: delivery.requested · 创建 PR
    end
```

补丁 A 如果已经满足要求，就没有返工这一步。如果失败，验收成员提供最小复现，原开发成员修复后提交新候选版本。
在修复期间，Leader 可以继续处理其他目标。反复出现同一失败或证据相互矛盾时，再由 Leader 协调。

## 什么时候点名，什么时候发主题

| 意图 | 做法 | 例子 |
| --- | --- | --- |
| 已经知道谁负责这件事 | Direct，指定成员地址 | 把某个接口的补充要求交给 `developer@api` |
| 知道发生了什么，需要相应角色判断 | Watch，发布匹配的主题 | 开发成员发出 `changes.ready`，由 Harness 按任务归属和名额选择验收成员 |
| 回答具体问题 | 引用原消息并回复请求人 | 架构师回答开发成员的 `designs.requested`，保留问题和答案的对应关系 |

成员可以先查角色职责、订阅主题和现有成员，再选择合适的沟通方式。
例如，开发成员咨询架构师，架构师通过 `support.requested` 请 Steward 查日志。Steward 把资料回给架构师，架构师再答复开发成员。
在 Teamwork 中，回复原消息可以使用 `replyTo`。这一轮咨询无需 Leader 逐条转发。

Harness 先让消息可读，再通知相关成员。主题精确匹配，`changes.ready.extra` 不会命中 `changes.ready`。
同一成员既是收件人又命中订阅时只收到一次通知。忙碌中的成员稍后处理新引用，完成手头工作便可回到空闲。
Harness 还可以用 **Heartbeat** 提醒成员检查遗漏。成员核对过已有结果后可以继续空闲。

## 多人交付同一个补丁

Shipyard 中，Teamwork 通过 `system.roles.developer.members.changed` 通知架构成员检查分工。
第一位开发成员加入也会触发。架构成员结合任务判断是否需要协调，独立任务可以各自继续。
复用现有成员共同交付时，名单可能没有变化，Leader 要直接邀请架构成员参与。

例如，两人分别修改导出接口和客户端。Leader 明确同一任务下预期的两份成果。
两人可以轮流使用主工作树，也可以一人复用主工作树，另一人从同一提交新建工作树并行开发。
Shipyard 约定谁负责集成，成员自行协调交接。Devloop 的 git-ops Skill 说明交接方法，Hook 在受管写入前检查写入权。

两人沿用同一任务标签，各自汇报工作树路径、分支、基线、分工和实现进展。
切换工作树后，成员重新汇报完整情况，另一人的进度保持不变。
架构成员收到名单变更时，首份汇报可能还没到，可以先查原始分派。
进度汇报中的工作位置是成员的自述，不授予写入权。

以 Teamwork 为例，开发成员发 `kind: progress` 消息，用 `task` 关联共同任务，
用 `where` 标明工作树路径，在 `content` 中说明其余信息。
省略收件人、主题和回复目标即可静默记录。

开发成员冻结各自的成果并发出 `changes.contributed`。架构成员收齐后负责集成和解决技术冲突。
只有完整候选通过 `changes.ready` 进入独立验收。
验收失败或阻塞性评审要求返工时，用 `replyTo` 定向回复这条候选消息。
单人交付时由原开发成员接收，多人集成时由架构成员接收。候选变化后重新验收。

## 哪些决定留给 Leader

**通知只决定谁需要关注。** 是否采取行动，要看原文、发送者的职责、当前版本和[决策权限](../spec/agent-playbooks-spec.zh-CN.md#决策权限)。

- 开发成员自己发布 `verification.passed`，仍然缺少独立验收证据。
- 验收通过后，Steward 仍需核对来自 Leader 的交付请求、授权范围和版本。一次查日志的请求不能授权创建 PR。
- 必需的阻塞性评审发现缺陷时，评审成员可以发布 `reviews.changes_requested`。PR 后的建议性评审通过 `reviews.reported` 汇报结论，是否继续修复由用户决定。

Leader 明确目标和初始分工，处理无人接手、成员无法化解的分歧和需要用户判断的选择。
分派之后，Leader 可以继续做独立的工作。只剩必要的反馈时，可以等待进展，也可以由支持主动唤醒的宿主在有进展时通知它。
等待结束只说明该重新判断下一步。即使全员空闲，Leader 还要核对证据能否证明目标已经达成。

Skill 指导 Agent 如何使用工具完成具体任务，Playbook 指导 Agent 如何按角色分工协作。
Playbook 随团队经验逐步完善，现有分工难免有遗漏。暂时没有角色负责的工作，由 Leader 兜底。

有合适的角色且可以委派时，Leader 专注协调。成员正忙时可以排队。
如果 Shipyard 没有匹配的角色，例如用户单独要求生成一张图片，Main 就在能力和权限范围内直接处理。
如果人数上限或后端故障导致无法委派，Main 也要直接处理，仍以 Leader 身份共享证据。
例如，Main 自己修改了补丁，就把候选版本直接交给验收成员。若无法安排独立验收，必须说明缺口，暂停提交和推送。

参见[规范中的协作规则](../spec/agent-playbooks-spec.zh-CN.md#协作)和 [Shipyard 的交付条件](../playbooks/shipyard/PLAYBOOK.md#delivery)。
