# 使用示例

## 从代码仓库建立材料底稿

```text
使用 $chinese-software-copyright 扫描这个项目。先输出项目扫描摘要和带证据的软件事实表，将功能分为 confirmed、uncertain、excluded；冻结本次登记范围后，再规划软件说明书和 source_manifest.yaml。不要把不确定功能写入正式材料。
```

预期产物：`project_scan.md`、`software_manifest.yaml`、`source_manifest.yaml`、文档目录或草稿、`consistency_audit.md`。

## 只做一致性审查

```text
使用 $chinese-software-copyright，只读审查这份说明书、源码材料和代码仓库。按 P0/P1/P2 列出具体位置、原始事实、冲突事实、证据和修改建议，不要修改文件。
```

## GUI 软件

```text
使用 $chinese-software-copyright 核对窗口、菜单、按钮及其事件处理代码，为 confirmed 功能规划操作手册截图；不要从登录界面推断权限体系。
```

## 算法或科研软件

```text
使用 $chinese-software-copyright 核对数据输入、预处理、算法入口、模型加载、结果输出和可视化。区分训练与推理能力，并排除模型权重、测试数据和第三方依赖。
```

