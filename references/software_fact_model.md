# Software Fact Model

## 单一事实源

使用 `software_manifest.yaml` 保存可追溯事实。不要让说明文档、登记字段和源码材料分别生成名称、版本、功能或技术栈。更新事实时先修改 manifest，再重新派生受影响材料。

## 推荐结构

```yaml
meta:
  schema_version: "0.1"
  generated_at: ""
  project_root: ""
  scope_id: ""
  status: "REVIEW_REQUIRED"

software:
  full_name: {value: "", status: uncertain, evidence: []}
  short_name: {value: "", status: uncertain, evidence: []}
  version: {value: "", status: uncertain, evidence: []}
  category: {value: "", status: uncertain, evidence: []}
  development_status: {value: "", status: uncertain, evidence: []}
  former_names: []

ownership:
  copyright_owner: {value: "", status: uncertain, evidence: []}
  development_mode: {value: "", status: uncertain, evidence: []}
  provenance_notes: []

technical:
  languages: []
  frameworks: []
  databases: []
  operating_systems: []
  hardware_requirements: []
  runtime_dependencies: []

architecture:
  entry_points: []
  modules: []
  data_flows: []
  interfaces: []

functions:
  confirmed: []
  uncertain: []
  excluded: []

source:
  original_source_dirs: []
  third_party_dirs: []
  generated_dirs: []
  excluded_dirs: []
  review_required: []

evidence:
  records: []

registration_scope:
  included_modules: []
  excluded_modules: []
  experimental_features: []
  deprecated_features: []
  freeze_reason: ""

open_issues: []
```

## 通用事实记录

对名称、版本、功能、模块和技术栈等记录使用一致结构：

```yaml
- id: FUNC-001
  value: "数据文件导入"
  status: confirmed
  evidence: [EV-012, EV-018]
  scope: included
  notes: "支持的格式以解析器实现为准"
```

允许状态：

- `confirmed`：至少有直接证据，或用户明确确认且已注明来源；
- `uncertain`：存在迹象但证据不足或互相冲突；
- `excluded`：明确不存在、不再使用或不属于本次登记范围；
- `conflict`：两个以上可信来源给出不同值，尚未裁决。

正式材料默认只消费 `confirmed` 且 `scope: included` 的记录。

## 证据记录

```yaml
- id: EV-012
  type: source
  path: "src/importer.py"
  locator: "ImportService.load"
  supports: [FUNC-001]
  strength: E1_DIRECT
  excerpt_or_note: "实现文件选择、格式校验和解析"
```

证据定位优先使用稳定符号名或配置键；必要时附行号，但不要只依赖会随修改漂移的行号。用户说明使用 `type: user_confirmation` 并记录确认日期和原问题。

## 冲突处理

1. 不覆盖冲突值；分别记录来源。
2. 优先核对正在执行的入口、构建配置和最新用户确认。
3. 将历史文档、废弃配置和未调用代码降为旁证。
4. 名称、版本、权属或项目归属冲突标为 P0；解决前不得定稿。

## 范围冻结

为每次登记生成 `scope_id`，记录纳入/排除模块和冻结依据。新增模块、删除核心功能、改变软件名称/版本或原创源码边界时更新 `scope_id`，并重跑文档、源码和一致性审计。

