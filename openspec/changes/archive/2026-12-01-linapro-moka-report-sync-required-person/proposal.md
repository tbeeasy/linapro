## Why

`linapro-moka-report-sync`同步扁平报表时，人员字段映射不出来（工号查不到`open_id`、姓名找不到唯一在职员工、源列为空）只会把这一格留空，整行照常新增或更新。部分目标表的人员字段是这一行的核心归属信息，缺了人员的行写进去就是脏数据，业务要求这类表在人员映射不出来时整行不同步。是否需要这样做因表而异，不能改成全局行为。

## What Changes

- 映射配置新增可选字段`requiredPersonFields`（`Bitable 人员字段名`数组），只对`shape=flat`生效。
- 规划阶段逐行检查：列出的任一人员字段最终解析出的`open_id`集合为空（含源列为空、姓名未解析或重名、工号解析不到`open_id`、本轮解析器不可用），该行整行跳过，既不新增也不更新。
- 多工号单元格只要解析出至少一个`open_id`即视为映射成功，按解析结果写入。
- 跳过只影响本轮写入，**不删除**目标表中已有记录。
- 配置错误不跳行：列出的字段在目标表中不存在或不是人员类型、不在报表列中、或未在`personFieldEmpNoSources`/`personFieldNameSources`中声明来源时，记 warn 并忽略该项。
- 本轮因此跳过的行数计入`MappingResult`，在映射同步完成日志中输出，并记录被跳过行的唯一键（截断列出）。
- pivot 形态不支持该字段，配置了则忽略并记 warn。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `linapro-moka-report-sync`：新增「必填人员字段」要求；「配置分层」映射 JSON 结构增加`requiredPersonFields`；「pivot 形态的配置与降级」把`requiredPersonFields`列入不支持项。

## Impact

- 插件代码：`apps/lina-plugins/linapro-moka-report-sync/backend/internal/config/config.go`（新增字段）、`backend/internal/syncer/plan.go`（规划阶段跳行）、`backend/internal/service/sync.go`与`sync_person.go`（必填字段校验、计数与日志、pivot 忽略）、对应单元测试。
- 文档：`apps/lina-plugins/linapro-moka-report-sync/CONFIGURATION.md`人员字段一节。
- 无`lina-core`改动、无 API、无 SQL、无前端变更。
