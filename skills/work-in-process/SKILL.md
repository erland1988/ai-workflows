---
name: work-in-process
description: 当用户需要规划、设计、拆解一个开发需求，或提到 wip、技术方案、执行计划时使用。基于 .wip/ 目录管理设计与执行，支持多项目独立管理；支持 wip-auto 全自动执行完整流程。
---

# WorkInProcess

基于 `.wip/` 目录结构，管理从需求设计到编码实现的完整开发流程。

## 核心特性

- **智能命名**：中文描述 → 英文项目/模块名
- **强制模块化**：设计文档 + 执行计划（wip-build 一次性产出）
- **多项目并行**：各自独立目录
- **会话恢复**：`wip-load` 加载项目上下文，决策记录持久化
- **自动账本更新**：进度持久化
- **自动归档**：wip-review 通过后自动写入 `docs/wip/`，飞书上传可选
- **波次并行编码**：唯一编码路径——按依赖深度分层波次，波内无依赖模块后台子代理并行，波间串行（见 wip-code.md）
- **子代理驱动**：全部编码走单个 implementer 子代理（实现 → 自审查 → 自修复 自循环），主会话任 coordinator
- **全自动流水线**：`wip-auto "<描述>"` 一条命令从 init 跑到 wip-doc，仅在阻塞或超限时停下汇报（交互模式保持不变）

## 目录结构

```
.wip/{project-name}/
├── design.md                   # 总体设计（wip-build 生成）
├── modules/
│   └── {module-name}/          # wip-build 按需创建
│       ├── design.md           # 模块设计
│       └── plan.md             # 执行计划（wip-build 生成）
└── ledger.md                   # 进度账本（自动更新）

.wip/worktrees/{project-name}/{module-name}/   # 模块独立工作区（wip-code 管理，与项目目录平级）
.wip/config.json                               # 归档目录配置（wip-init 创建）

docs/wip/                       # 本地归档（wip-doc 产出）
├── 20260707_订单系统重构.md
└── ...
```

## 工作流程:

```
wip-init "订单系统重构"
    ↓
wip-build → 生成分模块设计 + 执行计划
    ↓
wip-check → 一次性全量检查（设计自洽性 + 计划完整性）
    ↓
wip-code → 编码（唯一路径：按依赖波次划分，波内无依赖模块后台子代理并行，波间串行）
    ↺ wip-rollback → 回到 wip-build（编码中需求偏差多需重新讨论时：清理残留 worktree + 丢弃已合并代码 + 清空 modules + 重置 ledger）
    ↓
wip-review → 复核
    ↓ 通过后自动
wip-doc → 本地归档到 docs/wip/
    ↓（可选，询问用户）
wip-feishu → 上传飞书
```

会话中断后:
```
wip-load "订单系统重构" → 加载完整上下文（进度/决策/Git 状态）→ 继续工作
```

## 执行模式

| 模式 | 入口 | 行为 |
|------|------|------|
| 交互模式（默认） | 逐条 `wip-init` → `wip-build` → `wip-check` → `wip-code` → `wip-review` → `wip-doc` | 原有行为不变：每个阶段结束由用户决定下一步，保留文内各确认点 |
| 全自动模式 | `wip-auto "<描述>"`（新需求）或 `wip-auto <project>`（续跑） | 一条命令自动走完 init → build → check → code → review → wip-doc；不问"确认开始"、不问飞书；仅在阻塞或超限时停下汇报，规则见 `wip-auto.md` |

> 全自动模式只覆盖正常路径与本文列出的自动决策；`wip-rollback` / `wip-clear` 的二次确认永远保留，不由 wip-auto 自动执行。

## 子技能

| 子技能 | 功能 |
|--------|------|
| `wip-auto` | 全自动编排 init → build → check → code → review → wip-doc（新入口，交互模式不变） |
| `wip-init` | 初始化项目结构，智能命名 |
| `wip-load` | 加载项目上下文，恢复中断的会话 |
| `wip-build` | 生成设计文档（总体+模块）+ 执行计划 |
| `wip-check` | 设计完整性检查（一次性全量） |
| `wip-code` | 执行编码（唯一路径：波次并行，波内无依赖模块并行，波间串行） |
| `wip-review` | 编码后复核（design/plan/源码 三者一致性校验，先修文档后修代码） |
| `wip-rollback` | 编码中需求变更回退（清理残留 worktree + 丢弃已合并代码 + 清空 modules + 重置 ledger，回到设计阶段） |
| `wip-clear` | 清空 .wip/ 下项目内容（保留 .wip/ 目录 + config.json，不碰 docs/wip/） |
| `wip-doc` | 本地文档归档（review 通过后自动执行） |
| `wip-feishu` | 飞书文档上传（可选） |

## 文件位置

| 类型 | 位置 | 说明 |
|------|------|------|
| 子技能 | `wip-*.md`（11 个） | 按子技能名直接访问，AI 直执行 |
| 子代理提示词 | `subagents/` | `implementer.md`（实现 + 自审查 + 自修复 一体） |
| 飞书上传 | 系统全局 `lark-cli` | AI 直接调用，无脚本 |

各子技能详见对应 md 文件。子代理按模块粒度触发，详见 `wip-code.md`。

**路由约定**：收到 `wip-auto` 时直接进入全自动模式；收到 `wip-doc` / `wip-feishu` 时直接进入对应技能执行，无需额外确认。

### 飞书上传：通用环境要求

`wip-feishu` 走飞书官方 CLI（`lark-cli`），不再使用应用凭据：

```bash
npm i -g @larksuite/cli
lark-cli auth login
lark-cli auth status     # identities.user.available 应为 true
```

- 所有命令显式 `--as user`，文档归属**操作者本人**的飞书云空间；换人使用时各自登录
- 不再需要 `.wip/config.json` 里的 appId/appSecret，也不再需要 Python / requests
- 上传方式：合并后的 `.md` 经 `drive +import` 转为飞书文档，表格、列表、代码块由飞书渲染器处理

**上传内容**：总体设计 + 各模块设计（不含 `plan.md`）。

**配置文件**：`.wip/config.json` 只保留 `feishuFolderName`（默认 `work-in-process`），由 `wip-init` 创建，不提交 Git。目录结构为 `work-in-process/{项目名}/`。

## Ledger 机制（进度账本）

`.wip/{project}/ledger.md` 用于持久化项目进度，防止会话 compact 后丢失上下文。

**自动更新时机**：
| 命令 | 更新内容 |
|------|----------|
| `wip-auto` | 调度全流程；自动决策（标题/命名/假设）记入决策记录，check/review 轮次与 implementer 重派次数记入详细日志；wip-doc 成功后当前阶段 = done |
| `wip-init` | 创建项目，当前阶段 = design |
| `wip-build` | 标记设计+计划完成，更新模块列表，追加决策记录 |
| `wip-check` | 标记检查通过/问题清单，当前阶段 = check |
| `wip-code` | 开始编码时当前阶段 = coding；模块级事件 + 波次事件 + worktree 管理 + 决策记录 |
| `wip-rollback` | 清空 modules 目录 + 重置模块进度列（编码/审查/设计/计划/检查）+ 追加回退决策记录，当前阶段 = design |
| `wip-review` | 开始时当前阶段 = review；标记审查完成；通过后自动调用 `wip-doc`，归档成功则当前阶段 = done（失败保持 review） |
| `wip-feishu` | 用户选择上传时，标记已上传飞书 |

**ledger.md 格式**：

```markdown
# 项目进度账本: {project-name}

## 项目信息
- 名称: {project-name}
- 描述: {description}
- 基分支: {base-branch}        ← wip-init 记录，wip-code 的合并目标（feature 分支从它拉出、合并回它）
- 创建时间: YYYY-MM-DD HH:mm:ss
- 当前阶段: design/check/coding/review/done

## 模块进度
| 模块 | 设计 | 计划 | 检查 | 编码 | 审查 |
|------|------|------|------|------|------|
| data-models | ✅ | ✅ | ✅ | 🔄 | ⬜ |
| business-logic | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## 详细日志
| 时间 | 模块 | 动作 | 详情 | 提交 |
|------|------|------|------|------|
| 10:00 | - | wave_1_start | Wave 1 开始（data-models 并行编码） | - |
| 10:00 | data-models | worktree_created | Worktree 已创建 | - |
| 10:20 | data-models | implementer_done | 子代理完成编码 + 自审查（2 遍修复 3 个） | - |
| 10:30 | data-models | wave_1_complete | Wave 1 完成 | - |
| 10:45 | data-models | worktree_merged | 已合并 | b2c3d4e |

常用动作: `project_init`, `plan_created`, `worktree_created`, `wave_start/complete`, `implementer_done`, `worktree_merged`, `check_passed`, `review_done`, `doc_stored`, `feishu_uploaded`

## 阻塞问题
<!-- 如有 BLOCKED 状态记录这里 -->

## 决策记录

记录各阶段关键决策。按日期分组，每条一行。

### YYYY-MM-DD
- **[wip-build]** 项目拆分为 3 个模块 —— 数据层/业务层/接口层职责清晰
- **[wip-build]** 每 Phase 上限 3 Step
```

## 合并输出规范（wip-doc 与 wip-feishu 共用）

本地归档与飞书上传的合并输出必须遵循同一份格式规范，防止双份实现漂移。

**合并结构**：标题 → 生成时间/项目路径 → 第一部分总体设计 → 第二部分模块设计 → 附录

**附录字段固定为**：

| 属性 | 值 |
|------|-----|
| 项目名称 | {project_name} |
| 模块数量 | N |
| 归档时间 | YYYY-MM-DD |

> `归档时间` 在飞书上传场景下即上传时间。

**模块顺序**：按 `design.md` 模块划分表的依赖顺序排列，**不使用字母序**（避免打乱 data-models → business-logic 的依赖叙事）。

**归档/上传范围**：仅总体设计 + 各模块 `design.md`，`plan.md` 不纳入。

## 通用规则

> 全自动模式（`wip-auto`）同样遵守以下通用规则；仅子技能文档中标注「全自动模式」的确认点差异适用。

### 编码边界（最高优先级）

**在 wip-code 之前，只产出设计文档（`.wip/` 目录），禁止修改任何项目源码。**

| 阶段 | 允许产出 | 禁止 |
|------|---------|------|
| wip-init | `.wip/{project}/` 骨架文件 | 新建/修改源码 |
| wip-build | `.wip/{project}/design.md` + 模块设计 + plan.md | 新建/修改源码 |
| wip-check | 检查报告（口头输出 + ledger 更新） | 新建/修改源码 |
| wip-code | ✅ 按计划写代码（统一波次并行流水线，子代理驱动） | — |
| wip-rollback | 清理 worktree + 丢弃已合并代码 + 清空 modules + 重置 ledger | 新建/修改源码 |
| wip-review | 修正 design/plan 文档、审查结果、直接修正代码 | — |

违反此规则视为流程错误，必须回退。

### 合并铁律（Git Worktree）

**所有 `git merge` / `git checkout` 基分支操作必须在主工作区（项目根）执行，禁止在 worktree 目录内执行 merge。波内多个模块的合并必须逐个串行——所有模块都操作基分支，不能同时 merge。**

本机 Bash 工具 cwd 跨命令持久生效，wip-code 编码时 cwd 常停留在 worktree 内（`.wip/worktrees/{project}/{module}/`）。此时直接 `git merge {base_branch}` 方向是「把基分支合入 feature」——feature 已含基分支全部提交，git 报 `Already up to date`，看似成功实则 feature **并未**并回基分支，是假合并；且 worktree 内 `git checkout {base_branch}` 也会被拒（基分支已在主工作区检出）。

**合并命令模板（对 cwd 免疫）**：

```bash
cd "$(git rev-parse --git-common-dir)/.." \
  && git checkout "{base_branch}" \
  && git merge "feature/$PROJECT-$MODULE"
```

无论 cwd 在主目录还是任意 worktree 内，`git rev-parse --git-common-dir` 都能定位主仓库，`cd "$(...)/.."` 可靠回到主工作区。

### 每个步骤必须可执行

每个步骤缺一不可，禁止放入"仅确认""参考""梳理现有行为"等非执行项：

- **文件**：目标文件路径，标注新建/修改/删除
- **位置**：精确到方法名 + 行号锚点，让改动落点无歧义
- **背景**：为何改（仅在改动原因不直观时需要）
- **操作**：具体代码/SQL，可直接落地
- **验证**：编译/单测/联调的具体方式

### 独立章节要求

执行计划中必须有独立的顶层章节：

- **变更文件汇总**：表格 `# | 文件 | 操作 | 对应阶段`，带阶段回溯列
- **构建顺序**：依赖图 + 阶段内并行链路说明

以下内容必须融入执行计划各步骤，禁止独立成节：

- 数据库变更 → 融入数据层阶段的步骤
- 详细实现方案 → 融入业务逻辑层阶段的步骤

### 自查清单

- [ ] 数据变更涉及事务时已正确处理原子性
- [ ] 常量/枚举定义完整，边界条件已正确处理
- [ ] SQL 或配置替换精确匹配源码（含原有缩进格式）
- [ ] 已规避目标语言的常见陷阱（如变量捕获/作用域、可变默认值、隐式类型转换等）
- [ ] 资源（连接/句柄/锁/事务）已正确释放，无泄漏
- [ ] 查询方法变更后空结果处理正确
- [ ] 新增字段/表/属性与现有命名风格一致
