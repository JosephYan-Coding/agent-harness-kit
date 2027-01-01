---
name: harness
description: 使用 Harness 推进文档驱动研发。适用于共创产品、拆解需求、用 fr 澄清单条需求、用 release 规划和关闭版本、制定增量规格、规划测试、按规格实施、回归验证和验收同步，以及登记想法、恢复进度或查询状态。普通代码问答无需启动流程。
---

# Harness

识别 `$harness <子指令> [对象]` 或自然语言意图。下面是同一个 Skill 的路由，均非原生斜杠命令。资源相对本文件解析，业务路径相对用户指定的项目根解析。

| 指令 | 意图与执行入口 |
| --- | --- |
| explore | 一起探索产品方向，读[产品流程](references/product.md) |
| define | 写 PRD、拆 FR，读[产品流程](references/product.md) |
| fr | 讨论想法、Backlog 条目或 FR 编号，按[单条需求生命周期](references/feature-request.md)使用[FR 模板](templates/FR.md) |
| release | 规划或调整版本、release status 只读查询、release close 检查封版，读[版本生命周期](references/release.md)和[PLAN 模板](templates/PLAN.md) |
| spec | 为已确认且已入版的 FR 定架构、行为与实施顺序，读[规格流程](references/spec.md) |
| implement | 按批准的计划开发，读[交付流程](references/delivery.md) |
| verify | 验收或同步已验收结果，读[交付流程](references/delivery.md) |
| add | 仅登记想法，读[产品流程](references/product.md) |
| resume | 恢复指定工作或上次停点，按下文恢复 |
| status | 只读报告当前阶段、已批准内容、证据、阻塞与下一步。发现过期索引只报告，不写文件、不启动流程 |

## 读取与恢复

默认只从项目 AGENTS.md 和 docs/INDEX.md 进入。按当前任务读 docs/WORKFLOW.md 相关规则及原文。handbook/ 是 Harness 设计资料，不作为业务上下文。空表、标题、填写提示和示例都不构成业务事实、批准或交付。

新项目直接执行 `$harness explore`，读取 docs/discovery/CONCEPT.md，结合用户想法开始共创。没有想法描述时先询问目标用户或希望解决的问题。空项目 status 报告待探索，resume 提示从 explore 开始。

按需从 docs/requirements/BACKLOG.md 查全部 FR，从 docs/releases/INDEX.md 查 PLAN，再到 FR，再沿 REQ、模块 SPEC、依赖、ADR、Infra 查原文。涉及变化时搜代码、测试、接口与业务同义词，找未显式引用的影响。索引仅供导航。

涉及版本停点或跨版调整时读[版本规则](references/release.md)。涉及 FR 状态、阻塞或冻结时查[生命周期](references/feature-request.md)。resume 核实最近批准的阶段、当前草案、失败证据、未决 CHG、阻塞范围和恢复条件。多个可能目标无法区分时请用户选择。给出下一步并回到对应流程的首个未通过环节。恢复 PR 评审时，先按[验收规则](references/delivery.md#验收)核实合并记录。其他需要批准的环节缺少记录时，停下确认。任何指令都不能跳过前置确认。

制定测试计划、实施、验收、规划版本回归或检查封版时，按需读项目 docs/testing/TESTING.md 与[测试执行规则](references/testing.md)。只读查询不执行测试。

## 逐步决策

- 先自行查证能从项目回答的事实，分开事实、假设与候选。按决策依赖优先解决会改变后续选项的问题。每轮只问当前阶段最关键的 1–3 个问题，给出推荐、理由、代价与备选。收到回答后重算剩余问题，去掉已失效分支。没有分歧时直接提交阶段结果供确认。
- 逐阶段展示结果、待决项和下一步。除以下 PR 流程外，各子阶段仍须用户明确批准。采用 PR 时按[交付流程](references/delivery.md)连续完成已授权的实施、自动化回归和提 PR。verify 或 resume 核实合并后，直接采纳所覆盖需求的人工验收结论，无需在对话中重复确认。只回答问题、沉默或选择局部方案均不代表过关。被拒则修订，暂缓则标明恢复条件。只阻塞相关工作。
- 用[记录格式](templates/records.md)就近写 Decisions 和 Open Questions。版本范围变更按 release 审批，修改已批 FR 约定先按[变更分级](references/delivery.md)处理。每次写入后刷新受影响的派生索引并核对链接。不要写入虚构批准、测试结果或部署状态。
