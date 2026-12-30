# 产品流程

只执行当前子阶段。每个编号结束都等明确批准，记录格式见[记录模板](../templates/records.md)。

## explore

先复述场景与痛点，主动提出有实质差异的方向，比较价值、成本与关键假设。再按用户反馈收敛，在 discovery/CONCEPT.md 分开候选、目标用户、共识和未决问题。确认方向后可直接进入 define，无需强制原型。本文业务路径均相对 docs。

## define

1. **PRD**。在 requirements/PRD.md 按 REQ 描述产品能力、目标结果、MVP、后续范围与非目标。对增量保留仍适用的决定。
2. **拆 FR**。先在 PRD 展示提案。每条行为都应可描述、可验收、可独立取舍。技术任务留给工程计划。用编号表达 REQ 与 FR 多对多关系。检查 MVP 覆盖、孤立项、重复、依赖环与延期影响。批准后按[编号与建档规则](feature-request.md)复用草稿或批量创建轻量骨架，首版和后续共用编号。核对映射，用头部关联派生清单替代临时提案。

建档即更新需求总索引。增量只复审受影响的能力或拆分。单条讨论走 [fr](feature-request.md)，版本承诺走 [release](release.md)，两者可交换先后。MVP 表达产品取舍，不自动排期。

## add

在想法池和全部 FR 中查重后，在 requirements/BACKLOG.md 记录场景、价值与已有引用，不创建 FR、不排期。用户要讨论时以原话或条目进入 [fr](feature-request.md)。若方向不清可先 explore。
