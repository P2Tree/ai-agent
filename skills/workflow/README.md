# Workflow

工作流操作相关的 skill。

## writing-plans `[自动]`

把需求拆成一步步可执行的计划，每步都有可检查的完成判据。包含任务规模界定、Global Constraints、Review Focus、Interfaces 块和 Execution Handoff；不留 TBD、TODO 之类的占位符。

**什么时候用：** 有多步任务要实施，动手写代码之前。

**触发方式：** 你描述了一个多步骤任务的需求或 spec 时，agent 自动激活。

**参考：** superpowers:writing-plans + mattpocock:tdd + superpowers:test-driven-development

## implement `[自动]`

执行已确定的工作：输入可以是 plan、spec、PRD、issue 描述，或对话中的需求说明；未指定时从上下文推断并说明来源。默认 inline 或 subagent-driven 串行执行（可选并行仅当用户明确选择），支持 task graph/frontier 排序、ledger 跨压缩恢复、ruling 处理歧义、测试优先、完成契约和最终 review。PR、ticket 操作、分支/worktree 清理交给 `finish-work`。

**什么时候用：** 需要实现一个功能/修复/任务，且已有 plan、spec、PRD、issue 或足够清楚的上下文说明时；需求仍模糊时先走 brainstorming/grill-me/writing-plans。

**触发方式：** 你说“实现……”“执行这个计划”“按 spec/PRD/issue 实现”等时，agent 自动激活。

**参考：** superpowers:executing-plans + superpowers:subagent-driven-development + superpowers:dispatching-parallel-agents + mattpocock:implement + mattpocock:implement-spec（task graph/context pointers 等精华；默认并行编排不引入）+ mattpocock:tdd + superpowers:test-driven-development

## finish-work `[自动]`

开发完成后的一站式收尾：在干净状态运行项目测试、生成 PR body 风格的摘要（Summary 最小视图、Evidence 前后对比、Merge danger 单向/双向门与影响范围）、按仓库风格生成 commit message 并等你批准后提交、按需创建 PR（先建 PR 再更新 issue，便于关联）、更新 issue 的评论/标签/关闭状态。普通 repo 跳过 worktree 步骤；每一步都可以由你接手。

**什么时候用：** 实现和审查完成，需要提交、开 PR、关闭 issue 时。

**触发方式：** 实现完成、测试通过后，agent 自动激活。

**参考：** superpowers:finishing-a-development-branch（已扩展 commit、PR、issue 更新）+ mattpocock:pr（PR body 的 Summary / Evidence / Merge danger 结构）

## writing-spec `[自动]`

把已收敛的讨论、调研或原型结论整理成 spec/PRD：默认写入本地 `docs/specs/YYYY-MM-DD-<kebab-case-name>.md`；如果用户要求或明确需要外部需求文档，则询问是按统一模板发布新 PRD/issue，还是更新已有 issue。包含判断规模（短 spec / 完整 spec）、确认测试 seam、builder check、self-review，以及批准前不进入实施的 gate；写完后建议 `writing-plans` 或直接开发实施。

**什么时候用：** 决策已收敛，需要把结论落成 spec、PRD 或更新 issue 时；若仍有关键问题未决，先用 `grill-me`。

**触发方式：** 你提到写 spec、整理成 spec、写/更新 PRD 或按需求更新 issue 时，agent 自动激活。

**参考：** mattpocock:to-spec/to-prd + superpowers:brainstorming（spec 部分）

## decomposing-issues `[自动]`

把计划或 PRD 拆成一个个可独立认领、独立执行的 issue，每个是一条完整的垂直切片。

**什么时候用：** PRD 写好了，要拆成可执行的任务时。

**触发方式：** 当你明确说要把计划拆成 issue、或输入 `/decomposing-issues` 时会激活。

**参考：** mattpocock:to-tickets

## triage `[自动]`

只管理 GitHub/GitLab issue 和外部 PR 的分诊流程：先分 bug 还是 enhancement，再走五个状态（待分诊 → 需补充信息 / 可交给 agent / 需人工处理 / 不修）。label 优先复用 tracker 已有字符串，否则用默认五角色并先确认。包含冗余实现检查、历史拒绝检查、claim 验证、追问细节、写 agent brief、out-of-scope 知识库和恢复既有会话。

**什么时候用：** 需要创建、审查、管理 issue 时。

**触发方式：** 你创建、查看或管理 issue 时，agent 自动激活。

**参考：** mattpocock:triage

## retro `[手动]`

对一次编码会话做复盘，但复盘对象是 **agent 的工作环境**，不是这次的产品代码。按严重程度列出改进项：导航指针、自动检查（lint/typecheck/test/CI）、编码规范、AGENTS.md/CLAUDE.md 体量、工具调用经济性、无效指令、信息获取渠道。

**什么时候用：** 一次不顺利的会话之后，或每月一次；典型信号是同类错误反复出现、agent 反复找文件、工具调用异常昂贵、review 抓到本可由自动检查抓住的问题、CLAUDE.md/AGENTS.md 膨胀、或信息不足导致任务中断。

**触发方式：** 需要你明确说要复盘（如 `/retro`）才会激活。

**参考：** mattpocock:retro

## health-check `[手动]`

对当前项目的 agent 环境做系统性体检与整改：只读盘点文档、配置、脚本和遗留约定，检查路径/命名、内容冲突（如 `GLOSSARY.md` 与 `domain.md` 不一致）、脚本配置可用性、上下文膨胀和幻觉风险；在对话中输出按严重度排序的问题清单，用户确认后做最小化整改并复检。不是初始化 skill，不因缺少可选文档而创建文件。

**什么时候用：** 接入 ai-agent skills、文档约定迁移后、怀疑文档互相矛盾或陈旧、需要定期保持 agent 文档精简时；不是每次 session 复盘（用 `retro`），也不是代码架构审查（用 `improve-architecture`）。

**触发方式：** 需要你明确要求做 agent 环境健康检查、文档一致性检查或 agent 文档整理时（如 `/health-check`）才会激活。

**参考：** ai-agent:init-agent-environment + mattpocock:setup-matt-pocock-skills（吸收其配置架构与 domain/tracker 模型思想，抛弃初始化语义）

