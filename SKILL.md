---
name: chinese-software-copyright
description: 面向真实软件代码仓库建立中国计算机软件著作权登记材料工程。用于扫描 README、源代码、配置、依赖、数据库、GUI、文档、测试和部署材料，建立可追溯的软件事实表与登记范围，规划或生成软件说明书、用户操作手册、功能说明书、设计说明书和源程序鉴别材料，并执行名称、版本、权属、技术栈、功能、界面和源码边界的跨材料一致性审计。适用于用户提出软著、软件著作权、计算机软件著作权登记、软件说明书、操作手册、源码材料、source manifest 或登记材料审查等任务；不得凭常识补全软件功能，也不得把第三方或生成代码默认认定为自主开发源码。
---

# 中国计算机软件著作权登记材料工程

## 核心约束

1. 先读取用户指定的最新项目和材料，再形成任何正式表述。
2. 将 `software_manifest.yaml` 作为统一事实源；让说明文档、登记字段、源码清单和审计结果从同一事实源派生。
3. 只把有项目证据或用户明确确认支撑的事实写入正式材料。
4. 将功能分为 `confirmed`、`uncertain`、`excluded`；正式材料默认只使用 `confirmed`。
5. 将证据定位到文件、章节、符号、路由、界面控件或配置键。不要只写“见代码”。
6. 将第三方、生成、虚拟环境、构建产物和二进制内容排除在自主源码之外；边界不明时标记 `REVIEW_REQUIRED`，不要擅自删除。
7. 将法规和办理规则按 `[STATUTORY]`、`[PLATFORM]`、`[PRACTICE]` 分层。对当前页数、行数、格式和平台字段等易变化要求，先核验官方来源；无法核验时标记 `UNVERIFIED_RULE`，不要虚构强制要求。
8. 用户只要求审查时保持只读；用户授权生成或修改时才写入交付文件。保留原始材料，重大范围变化另存版本。

禁止根据常见软件特征推断不存在的能力。例如，登录页面不证明存在 RBAC、审计日志或多用户协同；数据库不证明存在备份恢复或安全管理；神经网络不证明存在在线训练、自适应学习或自动优化。

## 七步工作流

### 1. 扫描项目

读取 `references/project_scan.md`。扫描 README、项目清单、启动入口、核心源码、配置、依赖、GUI、路由/API、数据库定义、文档、测试和部署脚本。先确定软件实际是什么，不要按目录名猜测。

输出项目扫描摘要和证据索引。将无法读取、冲突或缺失的材料记录为问题，不要用常识填空。

### 2. 建立软件事实表

读取 `references/software_fact_model.md`。创建或更新 `software_manifest.yaml`，记录软件身份、权属、技术栈、架构、功能、源码边界、证据和未决事项。

为每项重要事实记录 `status`、`value`、`evidence` 和 `notes`。事实冲突时保留冲突双方，标记 `CONFLICT`，等待证据或用户裁决。

### 3. 冻结本次登记范围

从事实表明确纳入模块、排除模块、原创代码范围、第三方代码、生成代码、实验性或废弃功能及实际完成状态。给范围生成版本标识或时间戳；范围发生变化时重新执行后续步骤。

涉及当前办理要求时读取 `references/registration_requirements.md`。不要把实践建议写成法定要求。

### 4. 生成软件说明文档

读取 `references/documentation_rules.md`。根据软件类型和用户模板选择软件说明书、用户操作手册、功能说明书或设计说明书，不机械套用固定目录。

将功能写成“功能目的 → 输入 → 操作/处理 → 输出 → 与其他模块关系”，并让截图、按钮、路由、接口和源码证据相互对应。涉及截图时同时读取 `references/screenshot_guidelines.md`。

### 5. 整理源程序鉴别材料

读取 `references/source_material_rules.md`。建立 `source_manifest.yaml`，逐文件记录原创性判断、语言、逻辑顺序、纳入状态、排除原因和证据。

优先按真实执行关系组织源码，例如“入口 → 核心框架 → 核心业务 → 算法 → 数据层 → 可视化 → 工具模块”；实际项目关系优先，不硬编码目录顺序。V0.1 只规划和整理内容，不承诺自动完成 DOCX 分页。

### 6. 执行跨材料一致性审计

读取 `references/consistency_check.md` 和 `references/audit_checklist.md`。比较事实表、登记字段、说明文档、源码清单、README、GUI 和项目代码。

按 P0/P1/P2 输出问题。每条问题必须包含文件/章节/字段、原始事实、冲突事实、证据、风险和建议修改方向。存在未解决 P0 时不得声称材料已就绪。

### 7. 迭代修改

读取 `references/iteration_policy.md`。区分小修、内容纠正、范围变化和大版本重构。修改后至少重跑受影响事实、源码边界和一致性检查；范围变化时从步骤 2 或 3 重新开始。

## 默认工作产物

- `software_manifest.yaml`：统一软件事实源。
- `source_manifest.yaml`：源程序文件纳入与排除清单。
- `project_scan.md`：扫描范围、证据索引和未决事项。
- 软件说明文档：按用户模板或软件类型生成。
- `consistency_audit.md`：P0/P1/P2 审计记录。

不要把内部状态词、证据 ID 或审计清单原样写入面向登记的正文；在交付材料中使用经确认的自然语言事实。

## 状态与停止条件

- `READY_FOR_DRAFT`：身份、版本、登记范围和核心功能均有证据，可起草说明文档。
- `REVIEW_REQUIRED`：证据不足但不阻断其他工作；正式材料排除相关事实。
- `BLOCKED_P0`：存在名称、版本、权属、项目混用、虚构功能或大规模第三方源码混入等严重冲突；停止定稿并列出所需确认。
- `AUDIT_PASS`：没有未解决 P0，P1 已处理或有明确接受说明，材料间核心字段一致。

## 参考文件路由

- 项目扫描与证据抽取：`references/project_scan.md`
- 事实模型与 YAML 字段：`references/software_fact_model.md`
- 规则来源和当前要求核验：`references/registration_requirements.md`
- 源码边界、排序和清单：`references/source_material_rules.md`
- 各类软件文档写法：`references/documentation_rules.md`
- 截图选择与对应关系：`references/screenshot_guidelines.md`
- 跨材料字段映射：`references/consistency_check.md`
- P0/P1/P2 审计：`references/audit_checklist.md`
- 修改强度与版本处理：`references/iteration_policy.md`

