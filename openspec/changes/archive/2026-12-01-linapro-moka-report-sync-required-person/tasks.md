## 1. 配置

- [x] 1.1 `backend/internal/config/config.go`的`ReportMapping`新增`RequiredPersonFields []string`（`json:"requiredPersonFields,omitempty"`），中文注释说明语义与仅 flat 生效
- [x] 1.2 `config_test.go`覆盖`requiredPersonFields`的 JSON 解析与缺省为空（`TestReportMapping_RequiredPersonFieldsUnmarshal`）

## 2. 规划阶段跳行

- [x] 2.1 `backend/internal/syncer/plan.go`：`PlanInput`新增`RequiredPersonCols`，`PlanResult`新增`SkippedPersonKeys`；`Plan`在`resolvePersonCols`后经`missingRequiredPerson`检查必填列，缺失或为空集合时跳行
  - 记录：跳行计数直接取`len(SkippedPersonKeys)`，不再单设计数字段。
- [x] 2.2 `plan_test.go`：`TestPlan_RequiredPersonUnresolvedSkipsRow`（解析不到与源值为空都跳过，已有记录不更新）、`TestPlan_RequiredPersonPartialResolveKept`、`TestPlan_NonRequiredPersonUnresolvedKept`、`TestPlan_RequiredPersonNilResolverSkipsAll`；未配置时行为不变由既有用例覆盖

## 3. 服务编排

- [x] 3.1 `backend/internal/service/sync_person.go`新增`requiredPersonCols`：目标表无该字段或非人员类型、不在报表列中、未声明工号或姓名来源时记 warn 并剔除，返回有效必填集合
- [x] 3.2 `backend/internal/service/sync.go`：`syncMappingFlat`把有效必填集合传入`Plan`；`MappingResult`新增`PersonUnresolved`，同步完成日志输出`人员缺失跳过=N`；被跳过行的唯一键经`joinNames`截断后记 info 日志；pivot 形态配置了`requiredPersonFields`时记 warn 并忽略
- [x] 3.3 `sync_person_test.go`新增`TestRequiredPersonCols`覆盖各类无效项、有效项与未配置

## 4. 文档

- [x] 4.1 `CONFIGURATION.md`人员字段一节补充`requiredPersonFields`说明、示例与「不删除已有记录」约束；pivot 约束列表补充该字段

## 5. 验证

- [x] 5.1 `cd apps/lina-plugins/linapro-moka-report-sync && go test ./... -count=1` → config / service / syncer 均`ok`
- [x] 5.2 `make lint dir=apps/lina-plugins/linapro-moka-report-sync` → `0 issues.`，staticcheck U1000 无输出
- [x] 5.3 `openspec validate linapro-moka-report-sync-required-person --strict` → valid
- [x] 5.4 影响面记录
  - `i18n`：无影响，仅新增日志（中文、开发者排障信息）与 sys_config JSON 字段，插件未启用 i18n，无用户可见文案。
  - 缓存一致性：无影响，不新增缓存或派生状态。
  - 数据权限：无影响，定时任务内部写飞书表，无 HTTP 接口与数据可见性变化。
  - SQL：无影响，无表结构与 seed 变更。
  - 开发工具跨平台：无影响，未改脚本与构建入口。
  - `DI`来源：无新增运行期依赖；必填判定复用`RunOnce`已加载的工号解析器，`Plan`内零额外查询，无`N+1`。
  - E2E：不触发，后台定时同步无页面与用户可观察 UI 变化，行为由单元测试覆盖。
