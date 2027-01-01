# Harness · 文档驱动研发模板

复制整个模板，保留隐藏目录和相对软链接。在加载 [Harness Skill](.agents/skills/harness/SKILL.md) 的会话里直接输入：

```text
$harness explore
```

也可以带上想法，例如「我想做一个让新玩家也有机会竞争的排行榜」。AI 会先探索不同方向，再和你确认目标。七个主命令和三个辅助命令都由同一个 Skill 解释，也支持自然语言。

从 [AGENTS.md](AGENTS.md) 和 [项目索引](docs/INDEX.md) 进入，按需读[项目工作流](docs/WORKFLOW.md)和业务原文。模板预置空白骨架，具体 FR、模块规格、架构决策和版本计划随工作产生。Claude 通过 `CLAUDE.md → AGENTS.md` 和 `.claude/skills → ../.agents/skills` 共享规则与技能。

- `$harness add 给前三名发奖励` 查重后只记想法。
- `$harness fr 给前三名发奖励` 讨论这条想法，也能用 `$harness fr FR-003` 继续已有需求。见[生命周期](.agents/skills/harness/references/feature-request.md)与[完整模板](.agents/skills/harness/templates/FR.md)。
- `$harness release v0.3` 创建或继续规划。也可以说「规划 0.3 版」。
- `$harness release status v0.3` 只读查询，省略版本号可查看全部版本。
- `$harness release close v0.3` 检查版本验收、偏差和复盘，等待用户批准关闭。
- `$harness resume FR-003` 恢复阻塞与待决项。
- `$harness status` 只读查看进度。

从[需求总索引](docs/requirements/BACKLOG.md)查想法和所有 FR，从[版本总索引](docs/releases/INDEX.md)查承诺、进度和历史。参阅[版本规则](.agents/skills/harness/references/release.md)与[PLAN 模板](.agents/skills/harness/templates/PLAN.md)。

## 测试与验收

按[项目测试规范](docs/testing/TESTING.md)将验收标准关联到用例。采用 PR 时，AI 在授权范围内完成自动化回归，推送分支并提交 PR，附体验入口或复现方法和手测清单。评审人体验后决定是否合并。Harness 核实合并后采纳人工验收结论，按[交付流程](.agents/skills/harness/references/delivery.md)同步文档。版本验收聚焦集成和新增风险。

## 设计评审

`handbook/` 解释 Harness 的设计，示例中的版本、编号和批准记录仅供推演。

| 想评审的问题 | 阅读入口 |
| --- | --- |
| 一句话想法如何变成一次交付？每一步等谁确认？ | [01 · 从想法到交付](handbook/workflow.md) |
| 哪份文档说了算？下次如何恢复上下文？ | [02 · 目录、事实来源与恢复](handbook/structure.md) |
| 周榜改月榜，如何处理临时变化、并行开发和历史？ | [03 · 排行榜演进案例](handbook/leaderboard.md) |

## 一张图看全程

下图展示 PR 流程。fr 和 release 可交换顺序。不使用 PR 时，实施结果与单条验收仍由用户分别确认。

```mermaid
flowchart TD
    E["explore · 发散与收敛"]
    E --> D["define · PRD → 拆 FR"]
    D --> F["fr · 单条需求确认"]
    D --> R["release · 版本范围确认"]
    F --> G{"单条与入版都获批？"}
    R --> G
    G -->|是| S["spec · 架构、增量与验收例、方案、测试计划、工程顺序"]
    G -->|缺需求确认| F
    G -->|缺入版批准| R
    S --> M["implement · 实施与自动化回归"]
    M -->|自动化通过| P["提交 PR · 附手测清单"]
    P --> H["verify · 人工评审与端到端验证"]
    H -->|需要修订| M
    H -->|合并确认人工验收| V["核对证据并同步 · 用户确认同步后冻结"]
    S -->|能力或拆分变化| D
    S -->|需求歧义| F
    S -->|范围调整| R
    V -->|用户发起| C["release close · 版本验收、复盘、批准关闭"]
    A["add · 仅登记"] -->|用户决定讨论| F
```

## 六条设计原则

- **渐进式披露**。Skill 按阶段加载指导，项目索引按关联指路，AI 每轮只问影响当前决定的问题。
- **单一事实来源**。PRD 管产品意图，FR 管一次变化，模块 Spec 管已交付行为。索引只做导航。
- **人拍板**。AI 提候选、讲取舍、写结论。人决定是否过关，沉默不算同意。
- **规格驱动**。先写能验证的行为差异，再定实现。验收逐例对照批准的规格。
- **可追溯**。从版本能找到 FR、需求和验收证据，从模块现状能查到变更原因。
- **最小负担**。按实际进度填写骨架和创建记录。小改动可以几行写完，沿用同一套确认规则。

## 建议评审顺序

先看流程中的确认粒度，再看目录中的事实归属，最后用案例检验两条边界：月榜尚未验收时，能否准确回答当前行为？已经交付的周榜，能否在下一次改动后仍保留原始依据？

本轮聚焦新项目的工作流。老项目如何导入既有事实留待讨论。
