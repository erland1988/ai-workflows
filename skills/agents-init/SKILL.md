---
name: agents-init
description: 初始化项目 AI 工具配置，让 Claude Code、Cursor 和 Cline 都能自动读取 AGENTS.md。检查 .gitignore、创建 AGENTS.md、配置 .clinerules、.claude/ 和 .cursor/，并创建 docs 目录结构（docs/、docs/history/、docs/.secrets/）。
---

# AgentsInit

初始化项目 AI 工具配置（AGENTS.md + .clinerules + .claude/ + .cursor/ + docs 目录结构），确保 **Claude Code**、**Cursor** 和 **Cline（VS Code 扩展）** 都能自动读取 `AGENTS.md` 作为项目上下文。**所有操作由 AI 直接执行。**

## 执行步骤

按顺序完成：

### 1. 检查并补全 `.gitignore`

读取项目根目录下 `.gitignore`，确保包含以下条目：

```gitignore
# AI 工具本地配置
.claude/
.cursor/
.clinerules

# 敏感信息（仅本地，不入库）
docs/.secrets/
```

- 若文件不存在 → 创建并写入上面的完整内容
- 若文件存在 → 逐项检查 `.claude/`、`.cursor/`、`.clinerules`、`docs/.secrets/` 是否已包含（不看注释头）：
  - 四项都包含 → 跳过，无需修改
  - 任一缺失 → 只追加缺失条目，不重复写入已有条目，不改动其他内容
  - 追加 `.claude/`、`.cursor/`、`.clinerules` 中任一缺失项时，先确保注释行 `# AI 工具本地配置` 已存在（不存在则先追加）
  - 追加 `docs/.secrets/` 时，先确保注释行 `# 敏感信息（仅本地，不入库）` 已存在（不存在则先追加）
- 追加 `docs/.secrets/` 前先检查 `git ls-files docs/.secrets`：若有输出，说明已有被 Git 跟踪的文件，`.gitignore` 对它们无效 → 停止并向用户说明，由用户决定是否 `git rm --cached`，不要自动执行

> `.gitignore` 只防误提交，不是加密也不是权限控制；`git add -f` 仍可强制加入。不要把真实密钥写进会被提交的文件。

### 2. 创建 `docs` 目录结构

在项目根目录创建：

```
docs/
├── .secrets/          # 敏感信息目录，仅本地（已被 .gitignore 忽略，不入库）
└── history/
    └── .gitkeep       # 空占位文件，让 docs/ 和 docs/history/ 进入 Git 仓库
```

- `docs/`、`docs/history/`、`docs/.secrets/` 不存在则创建（`mkdir -p docs/history docs/.secrets`）
- `docs/history/.gitkeep` 不存在则创建空文件（不要写内容）
- 已存在的目录和文件一律跳过：不清空、不覆盖
- 若同名路径已存在且是文件（不是目录）→ 报错提示，不要删除或改名
- `docs/.secrets/` 已被忽略，不要往里面放任何会被提交的内容

### 3. 创建 `AGENTS.md`

检查项目根目录下 `AGENTS.md` 是否存在：

- 若已存在 → 跳过，提示用户已有 `AGENTS.md`，确认是否覆盖
- 若不存在 → 创建基础模板：

```markdown
# AGENTS.md

## 项目概述

<!-- 简要描述项目是什么、做什么 -->

## 技术栈

<!-- 列出主要技术栈 -->

## 项目结构

<!-- 描述关键目录结构 -->

## 开发规范

<!-- 编码规范、提交规范等 -->

## 常用命令

<!-- 构建、运行、测试等命令 -->
```

> 创建后提示用户根据项目实际情况补充内容。

### 4. 创建 `.clinerules`（Cline 配置）

检查项目根目录下 `.clinerules` 是否存在：

- 若已存在 → 跳过，提示用户已有 `.clinerules`，确认是否覆盖
- 若不存在 → 创建并写入：

  ```markdown
  # 项目规则

  AGENTS.md 是本项目的上下文文件，包含项目概述、技术栈、结构、开发规范和常用命令。
  请先阅读 AGENTS.md 获取项目信息。
  ```

> 此文件让 **Cline**（VS Code AI 编码扩展）在对话中引用 `AGENTS.md` 作为项目上下文。

### 5. 创建 `.claude/CLAUDE.md`

确保 `.claude/` 目录存在（若不存在则创建），写入：

```
@AGENTS.md
```

> 此文件让 Claude Code 自动读取 `AGENTS.md` 作为项目上下文。

### 6. 创建 `.cursor/settings.json`

确保 `.cursor/` 目录存在（若不存在则创建），写入：

```json
{
  "cursor.rules": "AGENTS.md"
}
```

> 此文件让 Cursor 自动引用 `AGENTS.md` 作为项目规则。

### 7. 输出结果

列出已创建/修改的文件清单及状态：

```
✅ 项目 AI 工具配置完成

操作清单：
├── .gitignore             → {已存在/已创建}，{已追加/无需修改}
├── AGENTS.md              → {已创建/已存在（跳过）}
├── .clinerules            → {已创建/已存在（跳过）}  [Cline]
├── .claude/CLAUDE.md      → {已创建/已存在}
├── .cursor/settings.json  → {已创建/已存在}
├── docs/                  → {已创建/已存在（跳过）}
├── docs/history/          → {已创建/已存在（跳过）}
├── docs/history/.gitkeep  → {已创建/已存在（跳过）}
└── docs/.secrets/         → {已创建/已存在（跳过）}  [仅本地，已忽略]

📋 下一步：
   - 在 AGENTS.md 中填写项目概述、技术栈、开发规范
   - 可使用 /agents-init 随时重新执行
```

## 异常处理

| 情况 | 处理方式 |
|------|---------|
| `AGENTS.md` 已存在 | 提示用户并询问是否覆盖，用户确认后才覆盖 |
| `.clinerules` 已存在 | 提示用户并询问是否覆盖，用户确认后才覆盖 |
| `.claude/` 或 `.cursor/` 创建失败 | 提示权限问题，建议手动创建 |
| `.gitignore` 目录层级错位 | 确保在项目根目录操作，非子目录 |
| `docs/.secrets/` 已有被 Git 跟踪的文件 | 停下告知用户 `.gitignore` 对已跟踪文件无效，由用户决定是否 `git rm --cached`，不要自动执行 |
| `docs`、`docs/history`、`docs/.secrets` 路径被同名文件占用 | 报错提示，不要删除或改名 |
| `docs/`、`docs/history/` 或 `.gitkeep` 已存在 | 跳过，不清空、不覆盖已有内容 |
| 重复执行技能 | 已存在的目录/占位文件跳过，`.gitignore` 不重复追加 |
