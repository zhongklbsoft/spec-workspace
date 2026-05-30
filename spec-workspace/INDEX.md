# specs 项目索引

本目录是当前项目的 `SDD-Lite(规范驱动开发轻量版)` 工作区，承载模块文档、功能提案与任务池。AI 协作入口在项目根 `../AGENTS.md(AI 协作约定)`；详细流程与判定规则在 `WORKFLOW.md(协作流程规则)`。

本文只承担**项目心智地图**职责：列出当前模块与活跃任务索引。流程、状态机、判定规则和常用口令不在本文重复维护。

所有模块统一放在 `modules/(模块容器)` 下，不做语义分组。需要按业务、技术、状态等维度分类查看时，由本文的视图表格承担，物理结构保持扁平以避免归类决策成本。

## 1. 怎么读这个目录

| 想做什么 | 看哪里 |
| --- | --- |
| AI 启动入口 | `../AGENTS.md(AI 协作约定)` |
| 详细协作流程 | `WORKFLOW.md(协作流程规则)` |
| 看当前都在做什么 | 本文第 3 节「活跃任务索引」 |
| 推进某个模块 | `modules/<module>/SPEC.md(模块说明书)` -> `modules/<module>/CURRENT.md(任务池)` |
| 新建一个模块 | 从 `_templates/` 复制 `SPEC.md` 和 `CURRENT.md` 到 `modules/<module>/` |
| 新建一个功能 | 从 `_templates/features/` 复制需要的文件到 `modules/<module>/features/<feature>/` |

## 2. 模块清单

> 复制到真实项目后，用项目自己的模块替换示例模块。示例模块可删除。

| 模块 | 状态 | 说明 | 入口 |
| --- | --- | --- | --- |
| `example(示例模块)` | `active(推进中)` | 演示 `SPEC.md(模块说明书)`、`CURRENT.md(任务池)` 与 `features(功能目录)` 的写法 | `modules/example/SPEC.md` |

## 3. 活跃任务索引

跨模块快速一览，**仅列出当前推进中（`active(推进中)` 或 `blocked(阻塞)`）的高优任务**。详细任务池见各模块的 `CURRENT.md(任务池)`。

| 模块 | 任务 | 状态 | 入口 |
| --- | --- | --- | --- |
| `example` | 示例功能提案 | `active(推进中)` | `modules/example/features/example-feature/proposal.md` |

> 不需要在本文维护完整任务池快照。新会话只需先读 `../AGENTS.md` 与本文，必要时再读 `WORKFLOW.md`，然后跳到目标模块的 `CURRENT.md` 即可。

## 4. 维护边界

- 项目通用约定（语言、commit 风格、验证类型、特殊偏好）只在 `../AGENTS.md(AI 协作约定)` 维护。
- 流程、状态机、判定规则、阅读顺序和口令只在 `WORKFLOW.md(协作流程规则)` 维护。
- 本文只维护**项目心智地图**：模块清单、活跃任务索引。
- 模块事实（定位、架构、变更）只在各模块 `SPEC.md` 维护。
- 任务进度只在各模块 `CURRENT.md` 维护。
- 功能级讨论、提案、设计和计划只在对应 `features/<feature>/` 维护。

