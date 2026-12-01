## Context

扁平映射的处理顺序为：`Flatten → 列派生 → 行过滤(skipIf) → Coalesce → Normalize → preparePersonFields → Plan`。人员字段在`preparePersonFields`中换成工号（姓名来源先经员工目录换工号，失败置空），再由`Plan`内`resolvePersonCols`统一解析为`open_id`集合；解析结果为空的列不进`Persons`，整行照常写入。

## Goals / Non-Goals

**Goals:**

- 按映射声明「必填人员字段」，任一必填字段解析不出`open_id`时整行跳过。
- 判定复用`Plan`内已有的逐行解析结果，不新增解析与数据库查询。

**Non-Goals:**

- 不删除目标表中已有记录，不清空已写入的人员列。
- 不为 pivot 形态提供该能力。

## Decisions

### D1：独立配置字段，不复用`skipIf`

新增`requiredPersonFields: []string`，而不是给`skipIf`注册新`kind`。

- `skipIf`在`Coalesce`之前执行，此时人员尚未解析，无法判定。
- `skipIf`的失败语义是「无法判定即保留」，与本需求「映射不出来即跳过」相反，合在一个配置项里会出现两套语义。

### D2：判定放在`Plan`内，复用`resolvePersonCols`结果

`PlanInput`新增`RequiredPersonCols map[string]struct{}`，`PlanResult`新增`SkippedPersonKeys []string`。`Plan`在算出`personIDs`后、查已有记录前检查：任一必填列在`personIDs`中缺失或为空集合，把该行唯一键追加到`SkippedPersonKeys`后`continue`，跳行数即其长度。

- 身份解析仍只发生一次，判定零额外开销，不引入`N+1`。
- 解析器为`nil`（本轮 employee-core 加载失败）时`resolvePersonCols`返回空，配置了必填字段的映射全部行被跳过。宁可本轮不写，也不写入缺人员的行；`RunOnce`已对解析器加载失败记 warn。

### D3：「映射不出来」的口径

- 源列为空算映射不出来（只看最终有没有写进人）。
- 多工号单元格解析出至少一个`open_id`即算成功，按解析结果写入，不跳行。

### D4：配置错误按忽略处理

在`syncMappingFlat`拿到`fieldTypes`后，对`requiredPersonFields`逐项校验：目标表无该字段、字段不是人员类型、报表列中没有该字段（人员列只在报表列与表字段的交集中写入）、或该字段未在`personFieldEmpNoSources`/`personFieldNameSources`中声明来源时，记 warn 并从必填集合中剔除。字段名写错属于配置问题，若按跳行处理会让整张表静默不同步，排查成本高。

### D5：可观测性

`MappingResult`新增`PersonUnresolved int`，映射完成日志输出`人员缺失跳过=N`；`PlanResult`回传被跳过行的唯一键，`syncMappingFlat`按`maxListedNames`截断后记一条 info 日志。不新增告警：跳行是配置声明的预期行为，姓名重名已有既有告警。

## Risks / Trade-offs

- 表内已有的、以前带空人员写入的行不会被清理 → 由运营手工清理一次（用户已确认）。
- employee-core 短时不可用时，配置了必填字段的映射本轮整表不写 → 下一轮自动恢复，同步无状态幂等。
