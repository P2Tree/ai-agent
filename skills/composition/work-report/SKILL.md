---
name: work-report
description: Generate structured Chinese corporate work reports (daily/weekly/monthly/quarterly/annual, probation, promotion). Use when writing 日报、周报、月报、季度报告、年度总结、述职、转正、晋升, work report, or status update.
---

# 中文企业工作汇报

生成符合国内企业汇报规范的结构化报告，覆盖日报到晋升述职全场景。

## 报告类型与模板

| 类型 | 频率 | 核心章节 | 模板 |
|------|------|---------|------|
| 日报 | 每日 | 今日完成/明日计划/需要支持 | [例行报告](examples/routine-reports.md) |
| 周报 | 每周 | 进展+环比/风险点/计划+闭环 | [例行报告](examples/routine-reports.md) |
| 月报 | 每月 | 进展+目标达成/风险/计划+闭环 | [例行报告](examples/routine-reports.md) |
| 季度报告 | 每季 | 核心成果/目标全景/战略重点/资源需求+闭环 | [战略报告](examples/strategic-reports.md) |
| 年度总结 | 每年 | 核心成果/里程碑/反思/来年方向+闭环 | [战略报告](examples/strategic-reports.md) |
| 转正述职 | 一次 | 核心成果/能力成长/不足改进/未来计划 | [职业报告](examples/career-reports.md) |
| 晋升述职 | 一次 | 核心贡献/影响力/能力对标/未来规划 | [职业报告](examples/career-reports.md) |

结构详解见 [report-types.md](references/report-types.md)。

## 核心流程

1. **确定报告类型和受众** — 问清类型和汇报对象；受众决定粒度（直属上级看细节，团队负责人看聚合，高层看结论）。详见 [audience-granularity.md](references/audience-granularity.md)。
2. **收集数据** — 有工具接入（飞书/钉钉等）自动拉取；否则引导用户按清单输入；repo 场景同时检查 `docs/specs/`、`docs/plans/`、`docs/review/`、`docs/adr/`、`docs/out-of-scope/` 中与汇报周期相关的内容（完成事项、审查结论、决策、风险/延后项）；只读相关部分，会话中已加载且未变的内容直接复用。详见 [data-source-strategy.md](references/data-source-strategy.md)。
3. **撰写报告** — 按对应类型加载 examples/ 模板，应用风格规则和受众调整。详见 [style-rules.md](references/style-rules.md)。
4. **自检** — 按下方清单检查。

## 风格要点

- **无 emoji** — 状态用文字标记。
- **数据必须，带对比** — 每个结论有数字，带环比/达成率/行业对比至少一项；孤立数字无意义（如“用户数 12.3 万，环比 +8.2%，目标达成率 103%”）。
- **表格优先** — 指标、进度、对比用表格；段落只用于分析和说明。
- **问题委婉** — 写“风险点/待协调事项/需要支持的方向”，附影响范围+方案。
- **计划闭环** — 责任人+截止日期；上期承诺逐条闭环。
- **语言简洁** — 无修辞、无程度副词，量化替代形容词。

受众调整：直属上级（执行细节/阻塞项，任务级，中等篇幅）；团队负责人（跨团队依赖/整体进度，聚合级，中等偏短）；高层（战略对齐/风险暴露，核心指标+红绿灯，简短）。详见 [audience-granularity.md](references/audience-granularity.md)。

## 自检清单

- [ ] 每个结论有数据支撑并带对比基准（环比/达成率/行业）？
- [ ] 上期承诺逐条闭环？
- [ ] 问题表述为“风险点/待协调/需要支持”且附方案？
- [ ] 计划有责任人+截止日期？数据密集处用表格？无 emoji？

## 注意事项

- **混合受众**：主体按最高决策者粒度，附录供直属上级查细节。
- **数据缺失**：标“待补充”+获取路径，不留空、不编造。
- **跨部门报告**：每个部门独立成表，汇总行放最前。

## 参考文件

- [report-types.md](references/report-types.md) — 7 种报告类型结构
- [style-rules.md](references/style-rules.md) — 汇报风格规则
- [audience-granularity.md](references/audience-granularity.md) — 受众调整
- [data-source-strategy.md](references/data-source-strategy.md) — 数据源双路径
- `examples/` — 例行/战略/职业报告模板
