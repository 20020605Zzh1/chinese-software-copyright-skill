# 软件项目扫描规范

## 目标与产物

通过真实材料确定软件身份、技术栈、入口、架构、功能、数据流、界面和原创源码边界。输出扫描范围、证据索引、事实候选、冲突和待确认项；不要直接把扫描猜测写入正式材料。

## 读取顺序

1. 读取用户明确指定的项目根目录、模板和最新材料。
2. 读取身份文件：`README*`、版本文件、`pyproject.toml`、`package.json`、`setup.py`、`pom.xml`、`Cargo.toml`、`*.sln`、`*.csproj`、锁文件和配置样例。
3. 定位启动入口：`main`、CLI command、GUI app、Web server、service、desktop launcher、部署入口。
4. 读取核心实现：路由、controller、service、model、algorithm、database、visualization、plugin 和数据处理代码。
5. 读取 GUI：PyQt/PySide、Qt Designer、Tkinter、React、Vue、Electron、HTML、Streamlit、Gradio 等界面定义及事件绑定。
6. 读取数据库 schema、迁移、API 定义、配置、依赖、测试和部署脚本。
7. 读取 DOCX/PPTX/PDF、设计文档和用户手册；按相应文档技能抽取标题、正文、表格、图题、备注和必要图片。

先用 `rg --files`、项目清单和忽略规则建立文件地图；再按证据价值读取。大型项目先扫描入口和依赖关系，不逐文件平铺复述。

## 事实提取规则

### 项目身份

交叉核对软件全称、简称、版本、仓库名、包名、可执行文件名、窗口标题和历史名称。文件名或目录名只能作为线索，不能单独确认为正式名称。

### 技术栈与运行环境

从依赖清单、import、构建配置、容器/部署文件和实际入口确认语言、框架、数据库、操作系统及硬件依赖。区分开发依赖和运行依赖；区分可选后端和实际启用后端。

### 架构与数据流

沿真实调用链记录：输入来源 → 校验/预处理 → 核心模块 → 存储或模型 → 输出/界面。目录名为 `service`、`models` 或 `utils` 不证明其职责；以实现和调用关系为准。

### 功能

从菜单、按钮及槽函数，Web 路由/API，controller/service，CLI command，pipeline，algorithm，测试和用户文档提取功能。每项功能至少记录：

- 名称和状态；
- 入口或触发方式；
- 输入、处理和输出；
- 关键实现位置；
- 是否属于本次登记范围。

存在声明但无实现时标记 `uncertain`；只有测试 mock、待办注释或废弃分支时不得标记 `confirmed`。

### GUI

记录窗口/页面、可见控件、操作路径、状态变化和输出区域。截图只能证明可见界面和当时状态，不能单独证明后台权限、安全、协同或算法能力。

### 源码边界

默认排除 `.venv/`、`venv/`、`node_modules/`、`dist/`、`build/`、`site-packages/`、`vendor/`、`third_party/`、`__pycache__/`、缓存、编译产物和二进制文件。对框架模板、复制代码、子模块、vendored 依赖和生成文件检查许可证、文件头、生成器标记、锁文件和版本控制信息。边界不明时标记 `REVIEW_REQUIRED`，不要自动删除。

## 证据等级

- `E1_DIRECT`：实际实现、配置、schema、界面绑定或用户明确确认，能直接支持事实。
- `E2_CORROBORATING`：README、测试、截图、说明文档等旁证；最好与 E1 交叉验证。
- `E3_HINT`：文件名、待办注释、未调用代码或历史材料，只能进入 `uncertain`。

## 扫描输出模板

1. 扫描根目录与时间；
2. 已读取与未读取范围；
3. 软件身份候选；
4. 技术栈和运行环境；
5. 入口、模块和数据流；
6. `confirmed` / `uncertain` / `excluded` 功能；
7. 原创、第三方、生成和待复核代码边界；
8. 证据索引；
9. 冲突与待确认项；
10. 下一步建议。
