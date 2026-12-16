# Engineering

软件开发相关的 skill。

## codebase-design `[自动]`

深模块设计的共享词汇和判断纪律：module / interface / depth / seam / adapter / leverage / locality，删除测试、接口即测试面、一个 adapter 是假 seam。它是**共享 reference，不是独立流程**，供 `writing-plans`、`executing-plans`、`improve-architecture`、`diagnose`、`code-review` 在接口或 seam 决策点调用；单个模块用它，整个代码库扫描用 `improve-architecture`。

**什么时候用：** 设计或改进单个模块接口、决定 seam 位置、让模块更可测试、加深过浅的模块、或比较多个接口方案时。

**触发方式：** 你讨论接口设计、重构模块、或测试该放在哪一层时，agent 自动激活。

**参考：** mattpocock:codebase-design

## diagnose `[自动]`

系统化的调试方法：先建立一个能对该 bug 变红的紧反馈环，再复现、最小化、假设、插桩、修复、清理。不是靠猜，是靠排除法。展示命令和输出前先脱敏；修复前先写回归测试；三次修复失败就回头质疑架构。

**什么时候用：** 遇到难调的 bug、性能回退、或行为不合预期时。

**触发方式：** 你报告 bug、说"有问题""挂了""报错""性能回退"时，agent 自动识别并激活。

**参考：** mattpocock:diagnosing-bugs + superpowers:systematic-debugging + mattpocock:tdd + superpowers:test-driven-development（测试质量部分）

## code-review `[自动]`

做 code review 时的行为准则：不确定的地方多问少断，审查的是代码变更而不是作者，置信度和严重度要匹配。包含四阶段审查流程、Standards（仓库规范 + smell baseline）与 Spec 两轴分离审查、未提交变更（含未跟踪文件）范围界定、严重度标签、困难反馈模式、只读审查纪律、规格作为愿景文档的判断方式、以及接收评审反馈的流程。

**什么时候用：** 审查 PR 或代码变更时。

**触发方式：** 你要求审查代码、review PR、或看 diff 时，agent 自动激活。

**参考：** superpowers:requesting-code-review + superpowers:receiving-code-review + wshobson:code-review-excellence + mattpocock:code-review（两轴审查与 smell baseline）

## improve-architecture `[自动]`

扫描代码库里的架构问题，提出"加深模块"的重构建议。先按 YAGNI 定扫描范围（优先近期热点），再基于项目的领域语言和架构决策记录分析；候选带 Recommendation strength 和 Top recommendation。

**什么时候用：** 代码库变复杂了，想定期做架构健康检查时。

**触发方式：** 当你明确说要改善架构、找重构机会、或解耦模块，agent 就会激活。

**参考：** mattpocock:improve-codebase-architecture

## frontend-design `[自动]`

做有个性的前端界面，不要千篇一律的 AI 风格。从主题素材和受众出发立意，避开生成式设计的同质化套路；先做 design plan 并对照 brief 自审，再写代码，最后做质量底线检查。

**什么时候用：** 做 Web 组件、页面、仪表盘、React 组件、HTML/CSS 布局时。

**触发方式：** 你要求构建 Web 组件、页面、仪表盘等前端界面时，agent 自动激活。

**参考：** anthropic-agent-skills:frontend-design

## wizard `[自动]`

把只有人类才能执行的步骤（配置第三方服务、申请凭据、设置 CI 值、一次性迁移）变成交互式 bash wizard：逐阶段打开 URL、说明每一步操作、捕获并写入 `.env` / CI，带确认门禁和结束摘要。使用自带的 `template.sh` 库，只编排阶段，不手改库。

**什么时候用：** agent 无法自己完成的配置、迁移或切换步骤；agent 自己能做的不要调用。

**触发方式：** 你说要配置凭据、接入第三方服务、设置 CI、或做一次性迁移时，agent 自动激活。

**参考：** mattpocock:wizard

> `tdd` 已废弃，其测试优先、seam 和测试质量规则已并入 `writing-plans`、`executing-plans`、`diagnose` 和 `code-review`。历史版本见 `skills/deprecated/tdd/`。
