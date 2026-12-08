# 中国计算机软件著作权登记材料 Skill

`chinese-software-copyright` 是面向真实软件代码仓库的软著材料写作与审查技能。它按“项目扫描 → 软件事实表 → 登记范围 → 说明文档 → 源程序材料 → 一致性审查 → 迭代修改”组织工作，适用于能够读取本地文件并执行命令的 AI 编程助手。

## 直接交给 AI 的安装指令

将下面整段复制给 Codex 或其他支持 Agent Skills 的 AI：

```text
请自主下载并安装软著材料技能，仓库：https://github.com/20020605Zzh1/chinese-software-copyright-skill 。先阅读仓库 README.md 和 SKILL.md。使用 git clone 下载完整仓库；如果没有 Git 或克隆失败，则下载 https://github.com/20020605Zzh1/chinese-software-copyright-skill/archive/refs/heads/main.zip 并解压。对 Codex，安装到用户目录 ~/.agents/skills/chinese-software-copyright，确保该目录直接包含 SKILL.md、agents/、references/ 和 examples/，不要多套一层仓库目录；其他 AI 使用其支持的技能目录。若目标目录已存在，先检查并保留已有内容，不覆盖本地修改。检查 SKILL.md 的 name 为 chinese-software-copyright、配套文件齐全，以及匹配该技能的配置是否将其禁用；如被禁用则报告原因，不擅自覆盖配置。安装后报告实际路径和检查结果，并提示在需要时重启客户端。此任务仅安装技能，不修改业务项目或生成登记材料。
```

Codex 也可使用自带安装器：

```text
使用 $skill-installer 从 https://github.com/20020605Zzh1/chinese-software-copyright-skill 安装技能。仓库根目录就是技能目录，技能名称为 chinese-software-copyright。请下载完整目录并检查安装结果；已有同名技能时保留本地修改。
```

## 一行命令安装

需要已安装 Git。以下命令采用 Codex 当前文档中的用户技能目录 `~/.agents/skills`。如果目标目录已存在且非空，Git 会停止，不会覆盖原有技能。

Windows PowerShell：

```powershell
git clone https://github.com/20020605Zzh1/chinese-software-copyright-skill.git "$env:USERPROFILE/.agents/skills/chinese-software-copyright"
```

macOS / Linux：

```bash
git clone https://github.com/20020605Zzh1/chinese-software-copyright-skill.git "$HOME/.agents/skills/chinese-software-copyright"
```

无 Git 时，可[下载 ZIP](https://github.com/20020605Zzh1/chinese-software-copyright-skill/archive/refs/heads/main.zip)，将解压目录改名为 `chinese-software-copyright` 后放入技能目录。确认最终路径为 `~/.agents/skills/chinese-software-copyright/SKILL.md`。

安装后若未出现，请重启客户端。部分旧环境使用 `~/.codex/skills`；已有旧版安装时先检查原目录和禁用配置，避免重复安装同名技能。目录与配置规则见 [Codex 官方技能文档](https://learn.chatgpt.com/docs/build-skills)。

## 能做什么

- 扫描 README、源码、配置、依赖、GUI、数据库、测试和部署材料。
- 建立统一的 `software_manifest.yaml`，区分 `confirmed`、`uncertain` 和 `excluded` 功能。
- 明确本次登记模块及原创源码范围。
- 规划或起草软件说明书、用户操作手册、功能说明书和设计说明书。
- 建立 `source_manifest.yaml`，区分自主代码、第三方代码、生成代码和构建产物。
- 核对名称、版本、权属、技术栈、功能、界面、文档和源码的一致性。

V0.1 不包含在线申报、自动登录、爬虫、复杂 OCR 或完整 DOCX 自动分页。涉及当前办理规则时，技能要求优先核验官方来源，并区分法定要求、平台要求与实践建议。

## 使用示例

```text
使用 $chinese-software-copyright 扫描这个软件项目，先建立 software_manifest.yaml 和登记范围，再规划说明书与源码材料。功能描述必须来自真实代码和界面，不要补写未实现的功能。
```

只读审查已有材料：

```text
使用 $chinese-software-copyright，只读核对说明书、源码材料与软件项目的一致性。列出名称、版本、功能、界面和源码范围的具体问题及修改建议，不修改文件。
```

## 文件结构

```text
chinese-software-copyright/
├── SKILL.md                 # 技能入口
├── README.md                # 安装和使用说明
├── agents/openai.yaml       # 界面名称与默认提示词
├── examples/usage.md        # 使用示例
└── references/              # 9 份工作规则与模板
```

技能的具体规则按任务从 `references/` 加载；更多调用示例见 [examples/usage.md](examples/usage.md)。
