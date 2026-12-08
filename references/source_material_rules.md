# 源程序鉴别材料规则

## 先建立 source manifest

在拼接、分页或排版前创建 `source_manifest.yaml`。每个候选文件至少记录：

```yaml
- path: "src/main.py"
  language: python
  role: entry_point
  provenance: original
  inclusion: included
  reason: "本软件启动入口"
  generated: false
  third_party: false
  order: 10
  evidence: [EV-003]
  review: none
```

`provenance` 可用 `original`、`third_party`、`generated`、`template`、`unknown`；`inclusion` 可用 `included`、`excluded`、`review_required`。

## 原创性判断

综合检查版本控制历史、许可证和版权头、包管理清单、子模块、生成器标记、文件位置、import 来源及用户说明。项目仓库中的文件不自动等于自主开发源码。

对下列内容默认排除：

- 虚拟环境、包缓存和 `site-packages`；
- `node_modules`、vendored 依赖和第三方 SDK；
- 构建输出、压缩包、二进制、模型权重、媒体和测试数据；
- 自动生成客户端、ORM、UI 或协议代码；
- 仅用于开发工具链且不属于登记软件的脚本。

框架脚手架或模板代码需单独判断：若经过实质开发且与自主业务逻辑交织，标记其来源和改造范围；证据不足时 `review_required`，不要假定全部原创或全部删除。

## 多语言和文件类型

只纳入可读、与登记范围直接相关的源程序。多语言项目按执行链或架构关系组织，不按扩展名机械分组。配置、schema、模板和脚本是否纳入，应根据其是否构成程序逻辑及当前官方要求核验；不可执行文档、数据、权重和二进制不得伪装为源代码。

## 排序与连续性

优先呈现能够理解软件运行的连续逻辑：入口 → 框架/路由 → 核心业务 → 算法 → 数据层 → 可视化/界面 → 工具。实际调用关系优先于该建议。

处理文件边界时：

1. 保留文件路径或明确边界标识；
2. 不在语句、函数或类的中间任意截断；
3. 保持原始代码顺序和缩进；
4. 不为凑页数重复代码或插入虚构代码；
5. 记录任何裁剪、拼接和省略决定；
6. 保持软件名称、版本和页眉信息与事实表一致。

## 当前规则核验

不要在本文件硬编码可能变化的页数、每页行数、字号、页眉或提交方式。生成最终鉴别材料前，按 `registration_requirements.md` 从官方当前来源核验，并标注为 `[STATUTORY]` 或 `[PLATFORM]`；代理机构经验只能标为 `[PRACTICE]`。

## 输出检查

- 清单中每个纳入文件都属于冻结范围；
- 第三方、生成和 unknown 文件均有明确处置；
- 文件顺序能够形成真实逻辑；
- 文档描述的核心功能在源码清单中有对应证据；
- 没有测试数据、权重、二进制或构建产物；
- 名称和版本与 `software_manifest.yaml` 一致；
- 所有 `review_required` 已列入交付审计。

