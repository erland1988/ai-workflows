---
name: wip-auto
description: 全自动执行 work-in-process 完整流程（init → build → check → code → review → wip-doc）。用户要求一条命令跑完、全自动执行或调用 wip-auto 时使用；仅在阻塞或超限时停下汇报。
---

# wip-auto

`work-in-process` 的全自动入口：一条命令从需求描述跑到本地归档 `docs/wip/` 完成。**用户发起 `wip-auto` 即视为授权自动执行正常路径各阶段**；交互模式（逐条 `wip-init`、`wip-build`、… 手动调用）保持原有确认与阶段衔接，不受本文影响。

## 用法

```
wip-auto "<需求描述>"      # 新需求：init → build → check → code → review → wip-doc → 汇报
wip-auto <project>         # 续跑：读 ledger 定位断点后继续
```

- 参数是 `.wip/` 下已存在的项目名 → 续跑模式
- 其它参数 → 新需求，`{description}` 由 wip-init 全自动模式提炼标题、自动取推荐的第 1 个英文名
- 缺少参数 → 报错并给出用法，不猜

## 自动模式通用规则

- **不向用户确认下一步**：各子技能原有的「确认开始？(y/n)」「是否上传飞书」「请选择项目名」等询问一律不等待，直接按本文规则决定
- 每完成一个阶段输出 1-3 行进度汇报（不等待回复），立即进入下一阶段
- 所有子技能调用都显式带 `{project}`，不进入多项目选择
- 自动决定写入 `.wip/{project}/ledger.md` 的「决策记录」，标注 `[wip-auto]`；进度事件写入「详细日志」
- 自动模式**不执行** `wip-rollback`、`wip-clear`、`wip-feishu`（用户启动 wip-auto 时明确要求上传飞书的除外）
- 不做 `git push`，不改远端
- 只跑 `wip-code` 的波次流水线，不另写实现；编码边界等通用规则（见 SKILL.md）对自动模式同样适用

## 执行流程

### 阶段 1：init（wip-init 全自动模式）

- 自动提炼标题 `{description}`、自动取推荐的第 1 个项目名
- `.wip/{project}` 已存在 → 停止汇报，不覆盖、不自动换名
- 自动决定写入 ledger「决策记录」，标注 `[wip-auto]`
- 成功 → 进入 build

### 阶段 2：build（wip-build 全自动模式）

- 不向用户发起澄清对话：按描述与仓库现状直接产出总体设计、模块设计、执行计划
- 无法确定的细节作为「假设」写入 ledger「决策记录」（标注 `[wip-auto] 假设`），并在 design.md 中如实体现
- 仅当歧义会改变范围或架构、且无法做出合理假设（阻塞性歧义）时停止，列出需要用户回答的具体问题
- 全部模块的「设计」「计划」标记 ✅ 后 → 进入 check

### 阶段 3：check 循环（最多 3 轮）

- 轮次计数以 ledger 详细日志中的 `check_round_N` 为准，续跑不重置
- 执行 `wip-check`：
  - 通过 → 进入 code
  - 不通过 → `wip-build` 覆盖式修正被点名的问题 → 再次 `wip-check`（计入下一轮）
- 第 3 轮仍不通过 → 立即停止汇报（列出遗留阻塞问题），不得进入 code
- 每轮结果写入 ledger 详细日志

### 阶段 4：code（wip-code 全自动模式）

- 执行计划只作为进度汇报输出，**不停下等「确认开始？(y/n)」**，不接受 `skip N`，直接开始
- 按波次自动执行：波内并行 implementer → 收齐 → 检查状态/顾虑 → 合并 → 批量更新 ledger → 下一波
- implementer 返回失败或带遗留的「完成_有顾虑」→ 同一模块自动重派 **1 次**（注入失败/遗留详情）；重派记录写入 ledger（`implementer_redispatch`）
- 重派后仍失败或仍有遗留 → 停止汇报，不进入后续波次；**不静默接受遗留**（不标记 ⚠️ 通过）
- 硬停条件：基分支与 ledger 不一致、工作区不干净、残留 worktree 无法安全清理、合并冲突
- 全部模块编码并合并完成 → 进入 review

### 阶段 5：review 循环（最多 5 轮）

- 轮次计数以 ledger 详细日志中的 `review_round_N` 为准，续跑不重置
- 按 wip-review 原规则：对照检查 → 先修文档、后修代码 → 重新验证，直到 0 不一致
- 通过 → ledger 标「审查」✅，进入阶段 6
- 第 5 轮结束仍有不一致 → 停止汇报，不得标记通过
- 自动模式**不询问是否上传飞书**（不问、不上传、不写 `feishu_uploaded`）
- 自动模式**不自动调用 wip-doc**：由本编排器统一进入阶段 6（避免重复归档）

### 阶段 6：wip-doc 归档

- 显式调用 `wip-doc {project}`（不触发项目选择询问、不询问上传飞书）
- 成功 → ledger 记录 `doc_stored`，`当前阶段 = done`
- 失败 → 停止汇报，保持原状态，不置 done

### 阶段 7：最终汇报

```
✅ wip-auto 完成

项目: {project}（{description}）
模块: N 个（{module 列表}）
阶段: design → check → coding → review → done
轮次: check {n}/3，review {m}/5，implementer 重派 {k} 次
归档: docs/wip/{YYYYMMDD}_{描述}.md
Git: 基分支 {base_branch} 上已完成合并提交；未 push（需要时手动推送）
飞书: 未上传（wip-auto 默认不上传；需要时手动执行 wip-feishu）
```

## 续跑定位（`wip-auto <project>`）

先按 `wip-load` 的加载流程读取 `.wip/{project}/ledger.md`、设计文档与 Git 状态，再**以模块进度表为主、当前阶段字段为辅**判定断点（wip-build 完成后「当前阶段」仍是 `design`，不能只按它判断）：

| 按顺序匹配的 ledger 状态 | 从哪继续 |
|---|---|
| 当前阶段 = done | 已完成：只汇报，不重复执行 |
| 有模块「设计」或「计划」未 ✅ | wip-build → 后续阶段 |
| 全部设计/计划 ✅，有模块「检查」未 ✅（⬜/❌） | wip-check（不通过则回 build 修正） |
| 全部检查 ✅，有模块「编码」未 ✅ | wip-code |
| 全部编码 ✅，有模块「审查」未 ✅ | wip-review |
| 全部审查 ✅，ledger 无 `doc_stored` 记录 | wip-doc（审查通过后阶段仍为 review，不能因此重跑 wip-review） |
| 全部 ✅ 且有 `doc_stored` | 将当前阶段补置 done 并汇报，不重复执行 |

- 续跑时保留 ledger 已有的轮次计数（`check_round_N` / `review_round_N`）
- 残留 worktree 按 wip-code 的残留检查规则处理：能安全清理则清理后继续，不能则停止汇报

## 停止条件（硬停）

遇到以下任一情况，**立即停止，不再执行后续阶段**：

1. 入口/环境：参数缺失或无法判断入口、不在 git 仓库、新需求的 `.wip/{project}` 已存在、`docs/wip` 是文件、必要权限或工具缺失
2. 需求存在阻塞性歧义，无法合理假设
3. 基分支与 ledger 不一致、工作区不干净、残留 worktree 无法安全清理、合并冲突
4. check 第 3 轮仍未通过
5. implementer 同模块重派 1 次后仍失败或仍有遗留
6. review 第 5 轮后仍有不一致
7. wip-doc 归档失败

停止时保持 ledger 为实际状态（不得写虚假的 ✅ 或 done），按下面模板汇报：

```
⛔ wip-auto 已停止

项目: {project}
停止阶段: {stage}
原因: {具体原因}
已完成: {哪些阶段/模块}
产物: .wip/{project}/（ledger 已更新）
恢复: 处理上述问题后执行 wip-auto {project}（从断点继续）
```
