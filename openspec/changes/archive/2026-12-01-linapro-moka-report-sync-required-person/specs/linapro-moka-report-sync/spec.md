## ADDED Requirements

### Requirement: 必填人员字段
系统 SHALL 支持在扁平映射上声明`requiredPersonFields`（`Bitable 人员字段名`数组）。规划阶段对每一行，列出的任一人员字段最终解析出的 open_id 集合为空时，系统 SHALL 跳过整行：不新增、不更新，也 SHALL NOT 删除目标表中已有记录。open_id 集合为空包括：源列为空、姓名来源未解析或重名、工号解析不到 open_id、本轮工号解析器不可用。多工号单元格解析出至少一个 open_id 时 SHALL 视为映射成功并按解析结果写入。判定 SHALL 复用规划阶段已有的人员解析结果，不得新增解析或数据库查询。

列出的字段在目标表中不存在、不是人员类型、不在报表列中、或未在`personFieldEmpNoSources`/`personFieldNameSources`中声明来源时，系统 SHALL 记录 warn 并忽略该项，不据此跳行。未配置或为空数组时行为不变。

因必填人员字段跳过的行数 SHALL 计入该映射的同步结果并在同步完成日志中输出，被跳过行的唯一键 SHALL 记录到日志（超出上限时截断并注明总数）。

#### Scenario: 必填人员字段解析不到 open_id 跳过整行
- **WHEN** 映射声明`requiredPersonFields: ["负责人"]`，某行负责人工号解析不到 open_id
- **THEN** 该行不新增、不更新，跳过计数加一，其余行照常同步

#### Scenario: 源列为空视为映射不出来
- **WHEN** 必填人员字段的工号来源列或姓名来源列在某行为空
- **THEN** 该行整行跳过

#### Scenario: 多工号部分解析成功不跳过
- **WHEN** 必填人员字段的单元格含两个工号，只有一个解析出 open_id
- **THEN** 该行不跳过，人员字段按解析出的 open_id 写入

#### Scenario: 未列出的人员字段维持留空写入
- **WHEN** 某人员字段未列入`requiredPersonFields`且解析不到 open_id
- **THEN** 该字段留空，该行其余字段照常写入

#### Scenario: 已有记录不删除
- **WHEN** 某行因必填人员字段被跳过，且目标表已存在同键记录
- **THEN** 该记录本轮不更新、不删除

#### Scenario: 配置的字段无效时忽略该项
- **WHEN** `requiredPersonFields`列出的字段在目标表中不存在、不是人员类型、不在报表列中、或未声明工号或姓名来源
- **THEN** 系统记录 warn 并忽略该项，不因此跳行

#### Scenario: 解析器不可用
- **WHEN** 本轮工号到 open_id 的解析器加载失败，且映射声明了有效的必填人员字段
- **THEN** 该映射全部行被跳过，不写入缺人员的行

## MODIFIED Requirements

### Requirement: 配置分层
Moka 凭证（apiKey/apiCode/entCode/rsaPrivateKey/baseURL）与飞书凭证（appId/appSecret）SHALL 来自`services.HostConfig`静态配置；报表映射列表 SHALL 来自`HostConfig.SysConfig()`的`reportMappings`键（JSON 数组），支持运营态增删。映射配置 SHALL 使用`uniqueFields`表达主键，不再提供单列`uniqueField`字段。

#### Scenario: 映射配置 JSON 结构
每条映射含：`reportId`（int64）、`appToken`（string）、`tableId`（string）、`uniqueFields`（string 数组，缺省`["工号"]`）、`keySeparator`（string，缺省见默认值）、`derivedColumns`（可选，列派生规则数组）、`skipIf`（可选，行过滤规则数组，每项含`kind`/`source`/`format`/`value`）、`personFieldEmpNoSources`（可选，`Bitable 人员字段名 → Moka 工号列名`）、`personFieldNameSources`（可选，`Bitable 人员字段名 → Moka 姓名列名`）、`requiredPersonFields`（可选，必填人员字段名数组）、`remark`（string，仅用于日志辨识）、`enable`（bool，必须显式`true`才同步）、`source`（`hcm`默认或`recruit`）。

#### Scenario: 缺省归一
- **WHEN** 某条映射未提供`uniqueFields`或提供空数组
- **THEN** 归一为`["工号"]`；未提供`keySeparator`时归一为默认分隔符；未提供`skipIf`时不做行过滤；未提供`requiredPersonFields`时不因人员字段跳行

### Requirement: pivot 形态的配置与降级
pivot 映射 SHALL 同时声明`pivotHeaderColumn`（源列名）与`pivotIndexColumn`（输出索引列名）；`pivotIndexColumn` SHALL NOT 回退到`pivotHeaderColumn`。任一未声明、或源报表中不存在`pivotHeaderColumn`列时，系统 SHALL 记录 warn 并跳过该映射本轮同步，不影响其他映射。pivot 形态下 SHALL 不支持`derivedColumns`、`personFieldEmpNoSources`、`personFieldNameSources`与`requiredPersonFields`；若同时出现，系统 SHALL 忽略这些项并记录 warn。

#### Scenario: 缺少 pivotHeaderColumn 或 pivotIndexColumn 跳过
- **WHEN** 某映射`shape: "pivot"`但未声明`pivotHeaderColumn`或`pivotIndexColumn`（或源报表无`pivotHeaderColumn`列）
- **THEN** 系统记录 warn 并跳过该映射本轮同步，其他映射照常执行

#### Scenario: pivot 下忽略不支持的选项
- **WHEN** pivot 映射同时声明了`derivedColumns`、`personFieldEmpNoSources`、`personFieldNameSources`或`requiredPersonFields`
- **THEN** 系统忽略这些项、记录 warn，转置与写入照常进行
