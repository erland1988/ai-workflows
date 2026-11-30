# GitFlow

分支流转发布流水线：从 prd 切开发分支，用 `merge <stage>` 按分支类型逐级流转 dev / test / prd，并按配置打 alpha / beta / rc 预发布 tag；另提供 `commit`（只提交）与 `push`（提交并推送）。

## 快速开始

```
git-flow init                      # 初始化配置（首次使用时执行）
git-flow start feature 用户中心    # 从 prd 切出 feature/user-center（中文自动转英文）
git-flow commit                    # 只提交到本地，不推送
git-flow push                      # 一键提交并推送当前开发分支
git-flow merge dev                 # 合并到 dev  +（按配置）打 v26.9.2-alpha.1
git-flow merge test                # 合并到 test +（按配置）打 v26.9.2-beta.1
git-flow merge prd                 # 合并到 prd  +（按配置）打 v26.9.2-rc.1
git-flow status                    # 查看当前卡在流水线哪一步
```

不带子命令时：配置不存在则引导执行 `init`，已配置则等价于 `git-flow status` 并引导下一步。

## 流转图

```
prd ──start──> feature/xxx
                  │
                  ├──合──> dev  ──打──> v26.9.2-alpha.1
                  ├──合──> test ──打──> v26.9.2-beta.1
                  └──合──> prd  ──打──> v26.9.2-rc.1

prd ──start──> hotfix/xxx
                  │
                  ├──合──> prd  ──打──> v26.9.4-rc.1
                  ├──合──> test ──打──> v26.9.4-beta.1
                  └──合──> dev  ──打──> v26.9.4-alpha.1
```

| 类型 | 流转顺序 | 说明 |
|------|---------|------|
| feature | dev → test → prd | 常规需求：dev 联调 → test 验收 → prd 上线 |
| hotfix | prd → test → dev | 紧急修复：先上 prd，再逐级回灌 |
| bugfix | dev → test → prd | 常规缺陷修复 |

hotfix 先合 prd 再逐级回灌 test / dev，是为了让下游分支不缺失线上修复，避免下次 feature 合并时把旧 bug 带回来。

## 子命令

| 子命令 | 作用 | 副作用 |
|--------|------|--------|
| `init` | 初始化配置，自动探测 prd / test / dev / 远端，并检查 `.gitignore` | 写入 `.agents/git-flow.json`，必要时追加 `.gitignore` |
| `start <type> <name>` | 从 prd 切 `<type>` 类型分支，中文名自动转英文，同名历史分支先判后清 | 创建分支、可选推送远端，确认后删除同名已完成分支 |
| `commit` | 当前开发分支一键 `add → commit`，提交信息自动生成中文描述，不推送 | 仅本地提交；阶段分支上会被拦截 |
| `push` | 当前开发分支一键 `add → commit → push`；工作区干净但有未推送提交时跳过提交直接推送 | 提交、推送；阶段分支上会被拦截 |
| `merge <stage>` | 当前分支 → 指定阶段（`dev` / `test` / `prd`），按配置决定是否打 tag | 合并、push、（按配置）打 tag、切回原分支 |
| `status` | 报告流水线进度 | 无（只读） |

配置文件只有 `init` 会写，其余子命令不改配置；配置缺失时会提示先执行 `git-flow init`。

`commit` 与 `push` 可以接力使用：先 `commit` 把改动存档到本地，需要发布时再 `push`，此时工作区已干净，`push` 会自动跳过提交步骤、直接推送已有的本地提交。

`merge <stage>` 完成或中止后都会切回发起时所在的分支，不会把你留在阶段分支上。旧的 `git-flow dev/test/prd` 写法已移除，请改用 `git-flow merge <stage>`。

## 分支命名

`start` 的 `<name>` 可用中文，会自动转为简洁的 kebab-case 英文 slug：

| 输入 | 分支名 |
|------|--------|
| 高校 | `feature/university` |
| 用户中心 | `feature/user-center` |
| 订单系统重构 | `feature/order-refactor` |
| 支付超时修复 | `feature/payment-timeout` |

英文输入直接规范化：转小写、空格与下划线转 `-`、剔除特殊字符。翻译取核心语义，不做逐字直译，控制在 3 个词以内。

若生成的同名分支已存在，`start` 会先判断它是否已完成使命（flow 目标全部合入，或相对 prd 无独有提交）：已完成则展示删除命令、确认后删除重建；仍有未合并提交则不动它，提示先推进流水线或换个名字。

## tag 规则

是否打 tag 由 `.agents/git-flow.json` 的 `tag` 配置决定：`enabled: false` 时全部阶段都不打 tag；`enabled: true` 时只给 `stages` 中列出的阶段打（例如只保留 `["prd"]`）。旧配置没有 `tag` 字段时，默认开启且全部阶段打 tag。

| 目标分支 | 格式 | 示例 |
|---------|------|------|
| dev | `v{YY}.{M}.{N}-alpha.{k}` | `v26.9.2-alpha.1` |
| test | `v{YY}.{M}.{N}-beta.{k}` | `v26.9.2-beta.1` |
| prd | `v{YY}.{M}.{N}-rc.{k}` | `v26.9.2-rc.1` |

- `{YY}.{M}` 取自当前日期，`{N}` 为该年月已有核心的最大值 +1
- `{k}` 同核心内按阶段递增，换阶段重置为 1
- 同一分支的 dev / test / prd tag 核心一致
- prd 的 `rc.N` 即终态，不打裸版本号

版本核心由**开发分支**锚定：分支首次进入流水线时分配，此后该分支全程复用——改多少轮、跨不跨月都不变。

```
feature1 首次合 dev   → v26.9.1-alpha.1
同一 feature 改完再合 → v26.9.1-alpha.2   （核心不变，alpha 递增）
该 feature 合 test    → v26.9.1-beta.1
该 feature 合 prd     → v26.9.1-rc.1
新 feature2 合 dev    → v26.9.2-alpha.1   （新分支才占新核心）
```

判定依据是 tag message 中的分支名（格式 `merge <branch> into <target>`），与 HEAD 位置无关，因此分支改完代码、或同步过上游分支后再合并，都能正确复用核心。

打 tag 前会展示推导结果与依据，并给出三个选项：推荐的 tag 名、为本次改动开新版本核心、自定义 tag 名。不选则用推荐值。

## 配置

`.agents/git-flow.json`，由 `git-flow init` 创建，其余子命令只读：

```json
{
  "devBranch": "dev",
  "testBranch": "test",
  "prdBranch": "main",
  "remote": "origin",
  "tagPrefix": "v",
  "tag": {
    "enabled": true,
    "stages": ["dev", "test", "prd"]
  },
  "tagStage": { "dev": "alpha", "test": "beta", "prd": "rc" },
  "branchTypes": {
    "feature": { "prefix": "feature/", "flow": ["dev", "test", "prd"] },
    "hotfix":  { "prefix": "hotfix/",  "flow": ["prd", "test", "dev"] },
    "bugfix":  { "prefix": "bugfix/",  "flow": ["dev", "test", "prd"] }
  }
}
```

- 分支名通过 `devBranch` / `testBranch` / `prdBranch` 配置，不写死；`prdBranch` 的值可以叫 `main`，也可以叫 `prd`
- `flow` 与 `tagStage` 的 key 是阶段名，也是 `merge <stage>` 的参数；阶段名对应 `<阶段名>Branch` 字段
- `tag.enabled` 全局开关，`tag.stages` 指定哪些阶段打 tag；元素必须是 `tagStage` 中存在的阶段
- 缺省 `tag` 字段时视为 `{ "enabled": true, "stages": <tagStage 全部阶段> }`，老项目无需改动
- `branchTypes` 可自行增删类型，`flow` 数组决定该类型的流转顺序
- 跳步会被拦截：如 feature 未合 test 直接执行 `merge prd`，会提示应先合 test
- 配置文件是本地约定，`init` 会检查并提示将其加入 `.gitignore`；团队成员需各自执行 `git-flow init`
- 旧版本放在 `.claude/git-flow.json`，`init` 会自动搬到 `.agents/git-flow.json`；新路径优先，旧文件可删

## 安全约束

技能内置以下硬约束，违反即中止：

1. 绝不用阶段分支当合并源，dev / test 上的无关提交不能被直连带上线
2. 合并到 dev/test/prd、推送 tag、删除同名历史分支各自停下确认
3. 工作区不干净或未同步远端时先停
4. 合并冲突中止，不自动解
5. 同名 tag 拦截
6. 打 tag 的阶段，tag 创建后必须 push；`tag` 关闭或阶段不在白名单时不打 tag
7. dev / test / prd 上不直接提交，`commit` 与 `push` 在这些分支上都会被拦截
8. 失败时报告「停在哪、副作用是什么、如何退回」
9. 同一阶段重复执行会被拦截，不重复合并、不重复打 tag
10. 旧子命令 `git-flow dev/test/prd` 已移除，提示改用 `git-flow merge <stage>`

## 技能内部结构

```
skills/git-flow/
├── SKILL.md               # 主技能定义 + 子命令规则 + 红线
└── README.md              # 本文件
```
