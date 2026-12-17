---
name: arch-doc
description: "Write, update, or align a project's architecture design document from code. Use when asked to create/update architecture docs or mentions 架构说明文档、架构设计说明书、补充/对齐架构文档."
---

# 架构设计说明书

系统性地编写、更新或对齐架构设计说明书（Markdown），使文档准确反映代码实际状态、结构完整、有据可查。默认输出 `docs/architecture.md`（用户指定路径优先）。

## 核心原则

1. **代码即真相** — 事实性陈述必须源于读代码；类名、函数签名、数据结构布局等关键声明标注源文件路径。无法确认的标“待确认”，不猜。
2. **先全量阅读，后结构化输出** — 探索完成再写，不边读边写。
3. **文档要活** — 与代码模块结构对齐并标注源文件路径；第一版走完整流程，后续小改直接更新，明显漂移或大改才走对齐模式。
4. **具体优于笼统** — 适配方案明确“用什么替换什么”，差异用表格，性能/精度写实际数值，不留占位符。

## 输入与复用

| 输入 | 必需 | 说明 |
|---|---|---|
| 代码库路径 | 是 | 默认当前工作目录 |
| PRD / SPFS | 否 | 需求范围与优先级；冲突时以 SPFS 为准并用脚注标注；均缺时从代码推断并标“推断来源，请确认” |
| 已有架构文档 | 否 | 默认 `docs/architecture.md`；在其他位置时继续更新原位置并提示迁移 |
| 外部知识库 | 否 | Confluence/Wiki 等，用于交叉验证 |
| 输出路径 | 否 | 默认 `docs/architecture.md` |

**已有文档复用：** 开始前检查并复用 `docs/architecture.md`、`docs/adr/`、`docs/agents/glossary.md`、相关 `docs/specs/` 与 `docs/research/`；只读相关章节，已加载且未变的内容不重复读取。架构文档引用相关 ADR 路径和模块源文件，不复制 ADR 全文。

## 流程

1. **Explore（只读）** — 先探索完代码库再写：入口文件、目录结构、核心接口、数据流、设计模式、模块关系、已有架构文档与决策资料。详见 [step1-explore.md](references/step1-explore.md)。
2. **Parse inputs** — 解析 PRD/SPFS 与外部文档。详见 [step2-parse-inputs.md](references/step2-parse-inputs.md)。
3. **Load template** — 严格按章节顺序与格式生成。详见 [step3-template.md](references/step3-template.md)。
4. **Generate** — 必选/可选章节与编写规范详见 [step4-generate.md](references/step4-generate.md)。
5. **Cross-validate** — 对比已有文档：补缺失、以代码修正矛盾、吸收独有上下文；自查完整性（模块、外部依赖、数据结构、CLI/API、缩写）和一致性（命名、数据流图与文字、章节编号）。
6. **Review and output** — 写到 `docs/architecture.md`（或用户指定路径，已有则更新），末尾给出 3 条以内**风险摘要**。

## 对齐模式（更新已有文档）

用于“对齐架构文档 / 根据代码更新架构文档”：

1. **先读文档，再读代码**：默认从 `docs/architecture.md` 读取（找不到问用户），列出每章关键声明。
2. **逐一验证**：在代码中搜索验证，标注 **过时 / 缺失 / 矛盾** 三类差异。
3. **精准更新**：只改差异部分，用最小编辑，不重写全文；新增模块/功能按现有风格补章节。
4. **输出差异报告**：列出修改点（章节、类型、具体变更）。

## 质量检查

- [ ] 每个模块章节标注源文件路径；架构图等宽可读；表格对齐
- [ ] 术语表覆盖所有缩写；公开 CLI/API/环境变量完整
- [ ] 不支持功能、已知限制、性能/精度实际数值已记录，无空话/占位符
- [ ] 同类系统对比用表格；修订历史已填写

## Next

- 小范围更新直接改文档，不必走完整流程。
- 架构变更后用 **code-review** 检查 living docs 是否漂移；需要落地计划用 **writing-plans**。
