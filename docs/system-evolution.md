# Skill 系统演进记录

> 记录这套 skill 系统在迭代中形成的判断和取舍，供后续演进时参考。不是 changelog；changelog 看 git 和 README。实际执行时使用 `update-skills` skill，它内置本文的决策测试和维护流程。

## 背景：AI 加速的瀑布式开发

过去的瀑布式开发最大的问题是周期长、文档多、交付慢。AI 把写文档、评审、写代码的成本压下来之后，真正稀缺的不再是产出，而是**想清楚、做决策、审查**。

但这套系统的目标不是「让 agent 多写文档」，而是：

- 用**阶段门禁**逼出关键决策；
- 只保留**承载决策的最小文档集**；
- 让作者和审查者分离，避免自己确认自己；
- 让历史文档和 living docs 各归其位。

一句话：**文档不是交付物，决策才是；文档只是决策的载体。**

## 核心原则

### 1. 阶段门禁

1. 问题/方向清楚之前，不写 spec；
2. spec 批准之前，不写 plan；
3. plan 批准之前，不动代码；
4. 审查通过之前，不提交收尾。

每个门禁都要有一个明确的「通过」条件，而不是「差不多可以了」。

### 2. 最小决策文档集

每个 skill 或文档都必须能回答：**它承载了什么决策？**

- 如果删掉它，会改变「做什么」或「怎么验证」，保留；
- 如果只是复述代码、重复已有文档、或没人会读，删掉；
- 如果几句话就能说清，不要做成独立 skill。

### 3. 作者/审查者分离

- 写代码的 agent 不审查自己的代码；
- spec/plan 的审查尽量用 fresh agent 或独立会话；
- 审查者只拿 diff、brief/spec、约束，不拿实现者的辩解和思考过程。

同一个上下文意味着同一个盲区；独立上下文是审查价值的来源。

### 4. 历史记录 vs Living docs

- `docs/specs/*`、`docs/plans/*`：某一时刻的决策记录，带 `Status` 和 `Date`；过时后只作历史参考。
- README、CLAUDE.md/AGENTS.md、架构文档、用户指南：持续更新的 living docs；每次开发结束检查是否受影响。
- `docs/agents/glossary.md`、`docs/adr/*`：可选、懒创建；只在术语冲突或重要决策出现时维护。

### 5. 单 agent 负责任务，人负责跨任务并行

同一任务通常单 agent 串行；不同任务由人开多个会话并行。subagent 主要用于审查或需要 fresh context 的场景，不是默认编排。

## 关键决策记录

### 删除 `caveman`、`zoom-out`

上游已删除，本地使用率低，能力可由直接读代码和 `improve-architecture` 覆盖。保留会增加维护面。

### 删除 `init-agent-environment`

旧 `init-agent-environment` 一次性生成 `docs/agents/` 配置的成本高于收益；多数仓库不需要这套间接层。issue/label 逻辑并入 `triage`，GLOSSARY/ADR 约定并入 `grill-me` 的 `references/domain-model.md`；后续由 `health-check` 以“检查/整改而非初始化”的方式吸收其配置架构思想。

### 合并 `tdd` 到 `writing-plans` / `implement` / `diagnose` / `code-review`

`tdd` 与 `diagnose` 在 bug 修复阶段重叠；`tdd` 的独立价值主要是 feature 开发的测试优先、seam 确认和测试质量规则。这些规则分别落到：

- `writing-plans`：计划阶段确认 seam、红-绿任务、测试质量；
- `implement`：执行时强制先看失败、再实现、再看通过；
- `diagnose`：bug 修复的回归测试和测试质量；
- `code-review`：审查测试是否验证行为、是否同义反复。

### `finishing-branch` 改名 `finish-work`

原流程不包含 commit 和 issue 更新，无法覆盖真实收尾。`finish-work` 增加：干净状态测试、PR body 风格摘要、按仓库风格 commit、可选 PR（先建 PR 再更新 issue）、issue 评论/关联/关闭。

### 移除内置 `pdf`、`docx`、`pptx`、`xlsx`

这四个是 anthropics/skills 的官方文档 skill，更新频繁、体积大，本地定制很薄。继续内置意味着持续同步中文结构和 vendored 脚本，收益低于维护成本。改为：

- 根 README 和 `docs/external-skills.md` 给出上游安装方式；
- `composition` 桶 README 只保留指引；
- `manage-skills` 增加「安装推荐上游 skill」多选入口，用户可勾选后安装到本地。

### 未单独引入的上游 skill

| 上游 skill | 处理 | 原因 |
|-----------|------|------|
| `verification-before-completion` | 并入 `configs/project/CLAUDE.md`、`implement`、`finish-work` | 是一条律令/习惯，不是多步流程；放在全局配置更可靠 |
| `using-git-worktrees` | 不引入 | agent 本身会处理；执行流程改为默认功能分支，已有 worktree 则留在其中 |
| `domain-modeling` | 并入 `grill-me` 的 `references/domain-model.md` | 一半是文件约定，一半是几个习惯；独立 skill 触发条件太宽 |
| `handoff` | 不引入 | agent 自带压缩/交接能力；spec/plan/issue 已是持久交接物 |
| `grilling` | 并入 `grill-me` | 本地只有 grill-me 一个使用者；将来需要复用时再抽出 |
| `pr` | 并入 `finish-work` | PR body 的 Summary / Evidence / Merge danger 结构并入收尾摘要与 PR 创建流程，避免重复 skill |
| `code-review`（上游两轴审查） | 吸收进本地 `code-review` | 本地已有审查纪律；吸收 Standards/Spec 两轴分离、smell baseline 和未提交变更（含未跟踪文件）范围界定 |

### 引入 `wizard`、`teach`

- `wizard`：只有人类能执行的配置/凭据/第三方后台/迁移步骤，生成为交互式 bash 脚本；本地没有对应能力，触发条件明确。模板库随 skill 提供，默认一次性使用。
- `teach`：跨会话的持久化学习工作区（MISSION / resources / lessons / learning records / assets）；补上个人学习场景，状态和格式都放在工作区内。

### 吸收 mattpocock/skills 2026-11 ~ 2026-12 更新

- **mock drift 反模式**：边界 mock 必须符合真实依赖行为（来自录制的响应、文档/类型或契约测试），并入 `writing-plans`、`implement`、`diagnose`、`code-review` 的测试质量规则。
- **grill-me**：等待子 agent 查证的事实再问依赖问题；完成判据补充“每个事实都已查证”。
- **domain-model 约定**（`grill-me/references/domain-model.md`）：定义中加粗其他 glossary 术语；ADR 决策变化时写新 ADR、在 Considered Options 列出旧方案并删除旧 ADR；引入 bounded context 术语。
- **code-review**：吸收 Standards/Spec 两轴分离、Fowler smell baseline（仓库标准优先、smell 仅作判断提示、工具已强制的不报）、未提交变更包含未跟踪文件并与 merge-base 比较。
- **finish-work**：吸收 PR body 的 Summary（最小视图）/ Evidence（前后证据）/ Merge danger（单向/双向门 + blast radius）结构。
- **decomposing-issues**：Parent 段改为可选，并包含父 issue 标题 + 引用。
- **improve-architecture**：进入 grilling loop 前加载领域模型约定。
- **writing-for-agents 思想下沉**：两轴负载、context pointer、信息层级、完成判据、leading words/正向表述、修剪等原则写入 `create-skill`、`docs/skill-writing-guide.md` 和 `retro`。
- **名称漂移维护**：桶 README 与架构文档中的旧上游名称同步为 `to-spec`、`to-tickets`、`diagnosing-bugs`、`writing-for-agents`。

### 引入 `codebase-design`、`research`、`retro`

- `codebase-design`：深模块词汇和 seam 判断的唯一来源，`tdd` 和 `improve-architecture` 的重复参考文件被删除。
- `research`：后台查一手资料，补上「事实调查」这一环。
- `retro`：复盘 agent 环境，补上「流程改进」这一环。

### 重构 `brainstorming` 与 `writing-spec`，废弃 `writing-prd`

- `brainstorming`：只保留探索和头脑风暴职责（理解意图、开放提问、方案对比、回放确认、调研、spike）；移除写 spec、builder check、HARD-GATE 和 visual companion；结束时建议用户选择 `grill-me` 或 `writing-spec`，由用户自己串联。
- 新增 `writing-spec`（workflow 桶）：整合 `brainstorming` 的 spec 部分、`writing-prd` 和上游 `to-spec/to-prd`。默认写本地 `docs/specs/YYYY-MM-DD-<kebab-case-name>.md`；用户要求或明确需要外部需求文档时，询问是按统一模板发布 PRD/issue 还是更新已有 issue。包含 size the work、测试 seam 确认、builder check、self-review、批准前不进入实施的 gate；写完后建议 `writing-plans` 或直接开发实施。
- `writing-prd`：废弃并移入 `skills/deprecated/writing-prd/`，能力由 `writing-spec` 承接。
- `decomposing-issues` / `triage`：保留条件使用——`decomposing-issues` 在跨会话/多人/并行时需要；`triage` 只管理 GitHub/GitLab issue 和外部 PR，不再支持仓库内私有 issue 文件。

### `executing-plans` 改名 `implement` 并整合上游 `implement` / `implement-spec`

- 输入扩展为 plan 文档、spec 文档、PRD、issue 描述或上下文说明；用户未指定时从上下文推断并声明，遵循权威顺序；小任务可直接从 spec/上下文推导任务清单，需求模糊时建议先走前序流程。
- 吸收上游 `implement`：ticket 与关联 spec 获取、类型检查/单测/全量测试节奏、完成后先 commit 再对本次 session 全部 commit 做 code-review、修复叠加提交。
- 吸收 `implement-spec` 精华：task graph / blocking edges / frontier 任务排序、context pointers、fresh context subagent、exploration subagent 外部笔记等。
- 默认保持串行，并行仅作为用户明确选择的模式；不引入默认并行 worktree/merger 编排。PR、ticket 操作、分支/worktree 清理归属 `finish-work`。

### 引入 `health-check`（不初始化）

- 吸收 `init-agent-environment` / `setup-matt-pocock-skills` 的“探索现状 → 检查配置架构 → 确认后修改”思想和 domain/tracker/label 模型，但**抛弃初始化语义**：不假设仓库需要全套文档，不创建空的 `## Agent skills` 配置块或可选文档。
- 手动触发（user-invoked），只读盘点后按严重度输出问题清单（仅对话输出，不新建报告文件），用户确认后最小化整改并复检。
- 检查范围：路径/结构、跨文档冲突（如 `GLOSSARY.md` 与 `domain.md`、不同文档的路径/命令/约定记录矛盾）、脚本/配置引用、上下文膨胀与幻觉风险、遗留 init/setup 约定。
- 与 `retro` **不合并**：`retro` 负责单次 session 复盘及基于会话证据的 steering 优化，`health-check` 负责仓库级静态文档/配置审计；`retro` 的 Next 指向 `health-check`，`health-check` 明确代码问题交 `improve-architecture`/`arch-doc`、tracker/PR 交 `triage`/`finish-work`。

### 统一目标仓库文档路径与命名

- 根目录只保留 `CLAUDE.md` / `AGENTS.md`，按受众分目录：
  - 用户会审查/浏览的文档放 `docs/`：`architecture.md`、`adr/`、`contexts/<context>/adr/`、`specs/`、`plans/`、`research/`、`review/`、`out-of-scope/`、`teach/`。
  - 只有 skill 和 agent 执行时参考/管理的文档放 `docs/agents/`：`glossary.md`、`glossary-map.md`、`contexts/<context>/glossary.md`；未来如 `CLAUDE.md`/`AGENTS.md` 过长，agent 可把模块说明拆到 `docs/agents/` 下并由 steering file 保留 pointer。
- 全部采用小写 kebab-case 命名；日期文件 `YYYY-MM-DD-<kebab-case-name>.md`，ADR `NNNN-<kebab-case-name>.md`。
- `code-review` 默认将完整审查报告写入 `docs/review/YYYY-MM-DD-<kebab-case-name>.md`，agent 在对话中只输出简明清晰的 review report（结论、各轴摘要、阻塞/重要问题及文件路径）。
- 给用户看的架构设计说明书默认输出到 `docs/architecture.md`（用户指定路径优先）。
- 多 bounded context 项目使用 `docs/agents/glossary-map.md` + `docs/agents/contexts/<context>/glossary.md`，per-context ADR 放 `docs/contexts/<context>/adr/`，仅在确有多个 context 时懒创建。
- 编码规范不设固定文件名：由用户在 `CLAUDE.md`/`AGENTS.md` 中指定，`code-review` 通过探索寻找规范来源，`retro` 不再硬编码 `CODING_STANDARDS.md`。
- 兼容旧路径：仅对原始旧位置（`GLOSSARY.md`、`GLOSSARY-MAP.md`、`src/<context>/GLOSSARY.md`、`src/<context>/docs/adr/`、`.out-of-scope/`、teach 根级文件）兼容读取并提示迁移；新写入一律走新路径，不擅自移动旧文件。
- `docs/agents/` 不再是已废弃的 `init-agent-environment` 那种预生成配置层，而是文档按需懒创建的容器；`implement` 执行细节中的历史 `.superpowers/sdd` 路径说明已删除。
- 文档与 skill 网状关联（P0/P1 已接入）：`brainstorming` 读已有 docs/out-of-scope/architecture/specs 等；`writing-spec`/`writing-plans`/`decomposing-issues`/`implement`/`code-review`/`finish-work`/`triage`/`retro`/`arch-doc`/`research`/`improve-architecture`/`prototype`/`codebase-design`/`project-highlight`/`work-report` 按各自阶段读写对应文档；文档间以路径互链（spec `Sources`、plan `Spec`/`Related docs`、review 记录 spec/plan/standards）。
- 上下文占用控制：skill 只读相关章节，复用会话中已加载且未变化的文档，下游文档链接上游路径而非复制正文；完整关系表和复用原则见 `docs/skill-playbook.md`。

### Subagent 使用策略

Subagent 是独立上下文的新同事，不是“更听话的自己”。因此：

- 派发前征得同意；用户选择 subagent 模式即视为授权。
- 给清目标、必需输入、建议切入点；不限制探索范围和输出条数。
- 输出要求证据、未验证项和“没检查的部分”。
- 软超时到点提醒用户，由用户决定继续等还是终止回退；不自动终止。
- 异步等待时主 agent 做本地工作；同步阻塞时明确告知。
- 默认不嵌套 subagent；同一工作区不并行派多个 implementer。

## 当前默认流程

```
issue intake（GitHub/GitLab/讨论和灵感）
  → triage（可选：issue 整理和更新）
  → brainstorming（探索和头脑风暴）
  → grill-me（收敛决策和边界）
  → writing-spec（写本地 spec，或按需发布/更新 issue）
  → decomposing-issues（可选：大任务拆分和更新 issue）
  → writing-plans（拟定 plan）
  → grill-me（可选：复杂 plan 讨论）
  → implement（识别输入并执行：plan/spec/PRD/issue/上下文）
  → code-review（审查 code）
  → finish-work（收尾）
```

Bug 流程（GitHub/GitLab/问题收集）

```
triage（可选：issue 整理和更新）→ diagnose → code-review → finish-work
```

维护流程（按需，手动触发）

```
health-check（文档/配置/环境一致性体检与整改；仅对话输出）
retro（只针对单次会话复盘）
```
