# 面试状态同步：归档原因分列回写（已搁置）

> 状态：**已搁置**（2026-12-01）。需求已与业务确认，但暂不实施。
> 现行实现只按面试状态回写「是否应约」，「未应约原因」列已停写，见`linapro-recruit-report-sync-fields`的 FB-5。
> 重启时新建 OpenSpec 变更，并以本文为输入。

## 背景

`linapro-recruit-pipeline`的面试状态同步任务（`backend/job/interview_sync.go`）在已归档路径中，原先只拉取面试阶段（`105021`），并把`basicInfo.archiveReasons`统一写入「未应约原因」列。

业务希望按归档类型区分归档原因的去向，并把待入职阶段的放弃 offer 原因一并回写，形成三列：未应约原因、淘汰原因标签、放弃offer原因标签。

## 需求规则

### 数据来源

| 项 | 取值 |
|---|---|
| 归档类型 | `basicInfo.archiveReasonId`（共享库`ApplicationBasicInfo`当前未解析，需新增投影） |
| 归档原因 | `basicInfo.archiveReasons`（已有`ArchiveReasonName()`） |
| 面试阶段 | `InterviewStageID`，默认`105021` |
| 待入职阶段 | 新增配置`offer_stage_id`，默认`105023` |
| 时间窗口 | 沿用已归档路径的昨日 0 点至当前时间（北京时间） |

两个阶段在一次`EhrApplications`调用中同时传入`stageIds`，再按`basicInfo.stage.id`区分。

### 面试阶段（已归档），逐条面试行

行定位沿用`applicationId + groupInterviewId`组合键，每行按自身面试条目判定。

| 列 | 写入规则 |
|---|---|
| 是否应约 | `status`为「已取消」写未应约，否则写已应约。「已取消」涵盖未应约与应约后未到场 |
| 未应约原因 | 归档类型为`1`且该行`status`为「已取消」：写归档原因；其余情况清空 |
| 淘汰原因标签 | 归档类型为`2`：写归档原因；其余情况清空 |
| 放弃offer原因标签 | 清空 |

### 待入职阶段（已归档）

| 条件 | 写入规则 |
|---|---|
| 归档类型为`1` | 该申请在表内的**全部**面试行：「放弃offer原因标签」写归档原因，「未应约原因」「淘汰原因标签」清空，「是否应约」不动 |
| 其他归档类型 | 不处理 |

### 共同约束

- 只更新表内已有行，不新建；表内无对应行时跳过。
- 三列互斥：按归档类型只写对应一列，另外两列清空，保证状态一致。
- 三列在飞书中都是**单选**列。
- 未列出的归档类型一律不处理。

## 实现要点

| 位置 | 改动 |
|---|---|
| `linapro-moka-recruit/moka/application.go` | `ApplicationBasicInfo`新增`ArchiveReasonID`投影，补单元测试 |
| `backend/config/config.go` | 新增`offer_stage_id`配置；`field_mapping`恢复`unattend_reason`，新增淘汰原因标签、放弃offer原因标签两个逻辑键 |
| `backend/job/interview_sync.go` | `syncArchived`改为一次拉两个阶段，按阶段和归档类型分派三列写入 |
| `backend/job/interview_sync_test.go` | 覆盖两个阶段 × 归档类型 × 是否已取消的组合，以及三列互斥清空 |

## 待定项

| # | 问题 | 当前倾向 |
|---|---|---|
| 1 | 归档类型`2`的淘汰原因写到哪些行 | 写到该申请的全部面试行（淘汰是申请级结果，不属于某一轮），需业务确认 |
| 2 | 单选列如何清空 | 写空串可能被飞书拒绝，可能要写`null`；需在`linapro-lark-sdk/larkbitable`编码层确认并实测 |
| 3 | 未归档路径是否恢复写未应约原因 | 本次需求只涉及已归档路径，重启时一并确认 |
