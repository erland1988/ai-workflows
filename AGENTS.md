# AGENTS.md

## 项目概述

个人 AI 工具配置仓库：存放自研的 Claude Code / DeepSeek Harness 技能（skills/），通过复制或 junction 安装到用户级技能目录，供多个项目复用。仓库只包含技能定义与辅助脚本，不包含业务代码。

## 技术栈

- Markdown：技能主体是 `SKILL.md`（YAML frontmatter 的 `name` / `description` + 指令正文），配 `README.md` 面向使用者
- Bash：`skills/*/scripts/*.sh`（Git Bash / Linux 环境执行）
- PowerShell：Windows 下的辅助命令与仓库维护
- JSON：技能内的配置文件、插件清单
- 无构建系统、无包管理、无测试框架

## 项目结构

```
ai-workflows/
├── skills/                     # 技能源，每个技能一个目录
│   └── <skill-name>/
│       ├── SKILL.md            # 技能定义（frontmatter 必填 name / description）
│       ├── README.md           # 使用说明，面向使用者
│       └── scripts/            # 可选：脚本
├── AGENTS.md                   # 本文件
├── README.md                   # 仓库说明与安装方式
└── .gitignore                  # 忽略 .claude/ .cursor/ .clinerules .wip/
```

本机安装链路：`skills/<name>`（源）→ `~/.agents/skills/<name>`（安装副本）→ `~/.claude/skills/<name>`（指向安装副本的 junction）。改完仓库里的技能后需手动同步安装副本，否则 agent 加载的仍是旧版本。

## 开发规范

- 新增技能：建 `skills/<skill-name>/SKILL.md` 与 `README.md`，frontmatter 的 `description` 要写清「什么场景触发」，它决定 agent 能否自动选中该技能
- 技能内不写死具体项目的分支名、路径、远端名；这类信息放使用方仓库的配置文件，由技能读取
- 涉及不可逆操作（合并、打 tag、删分支、推送）的技能，在 SKILL.md 里写成「先停下确认」
- 文档用中文；命令示例用 bash 风格，Windows 特例单独标注
- 提交信息格式 `<type>: <描述>`，type ∈ feat / fix / refactor / chore / docs / style / perf / test / ci
- 分支：本仓库自 2026-11 起直接在 `main` 上提交（`dev` 已删除），不使用 git-flow 分支流转；不要在本仓库执行 `git-flow init`

## 常用命令

```bash
git status -sb                  # 当前分支与同步状态
git add -A && git commit -m "feat: ..."
git push origin main            # Windows 下若报 ssh signal pipe 错误，需放宽沙箱

# 校验技能 JSON / 查看技能清单
Get-ChildItem skills | Select-Object Name

# 同步到本机安装副本（改完技能后必做）
Copy-Item -Recurse -Force skills\<name> C:\Users\$env:USERNAME\.agents\skills\
```
