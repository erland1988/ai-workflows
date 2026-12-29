# AgentsInit

一键初始化项目 AI 工具配置，让 **Claude Code**、**Cursor** 和 **Cline（VS Code 扩展）** 都能自动读取 `AGENTS.md`。

## 快速开始

```
agents-init        # 一键初始化：.gitignore + AGENTS.md + .clinerules + .claude/ + .cursor/ + docs/
```

## 功能清单

| 步骤 | 操作 | 说明 |
|------|------|------|
| 1 | 检查/补全 `.gitignore` | 确保 `.claude/`、`.cursor/`、`.clinerules` 和 `docs/.secrets/` 被忽略 |
| 2 | 创建 `docs` 目录结构 | 创建 `docs/`、`docs/history/`、`docs/.secrets/`，并写入占位文件 `docs/history/.gitkeep` |
| 3 | 创建 `AGENTS.md` | 项目概述/技术栈/结构/规范/常用命令模板 |
| 4 | 配置 `.clinerules` | Cline 读取 `AGENTS.md` 作为项目上下文 |
| 5 | 配置 `.claude/CLAUDE.md` | 写入 `@AGENTS.md` 引用 |
| 6 | 配置 `.cursor/settings.json` | 设置 `cursor.rules: "AGENTS.md"` |
| 7 | 输出结果清单 | 展示已创建/修改的文件及状态 |

## 产出物

```
项目根目录/
├── AGENTS.md              # 项目上下文（需手动填充）
├── .clinerules            # Cline → 指示先读 AGENTS.md（不提交）
├── .gitignore             # 追加 AI 工具配置忽略 + docs/.secrets/ 忽略
├── .claude/
│   └── CLAUDE.md          # → @AGENTS.md
├── .cursor/
│   └── settings.json      # → cursor.rules: AGENTS.md
└── docs/
    ├── .secrets/          # 敏感信息目录，仅本地（被忽略，不入库，克隆后不存在）
    └── history/
        └── .gitkeep       # 占位文件，让 docs/ 和 docs/history/ 进入 Git 仓库
```

> `docs/.secrets/` 被 `.gitignore` 忽略、不会入库，克隆后需重跑 agents-init 才会存在；`docs/history/.gitkeep` 提交后 `docs/` 与 `docs/history/` 随仓库分发。

## 技能内部结构

```
skills/agents-init/
├── SKILL.md               # 主技能定义 + 详细执行规则
└── README.md              # 本文件
```
