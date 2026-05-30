# Spec Workspace

English version: [README.en.md](README.en.md)

`Spec Workspace` 是一个可复制到任意项目中的 `SDD-Lite(规范驱动开发轻量版)` 模板。它用少量 Markdown 文件维护模块说明、任务池、功能提案和跨会话上下文，用来降低 AI 协作中的上下文丢失、任务漂移和关键决策不可追踪问题。

它不依赖 `CLI(命令行工具)`、`Schema(模式)`、`Hook(钩子)` 或 `CI(持续集成)`。核心只有两件事：

- 一套固定入口：`AGENTS.md` -> `spec-workspace/INDEX.md` -> `spec-workspace/WORKFLOW.md`
- 一套固定骨架：`spec-workspace/modules/<module>/SPEC.md` + `CURRENT.md` + 按需创建的 `features/<feature>/`

## 仓库结构说明

本仓库外层是**模板项目**，用于发布和维护这套约定；内层 `spec-workspace/` 才是复制到目标项目里的工作区。

复制到真实项目时，通常只复制项目根的 `AGENTS.md` 和内层 `spec-workspace/`。`README.md`、`README.en.md`、`CHANGELOG.md`、`CONTRIBUTING.md`、`SECURITY.md`、`LICENSE`、`.github/` 和 `.gitignore` 用于维护模板仓库本身，通常不需要复制到目标项目。

## 什么时候适合用

- 项目会被多个 AI 助手、多个会话或多人持续推进。
- 你希望在写代码前先留下关键取舍、影响范围、验证方式和回滚思路。
- 你不想引入额外运行时工具，只想靠文档约定降低上下文丢失。

## 复制到新项目

1. 从 GitHub 下载或克隆本仓库。

2. 把以下内容复制到目标项目根目录：

```text
AGENTS.md
spec-workspace/
```

3. 按「复制后必改清单」替换示例内容和项目偏好。

4. 第一次使用时按这个顺序阅读：

```text
AGENTS.md -> spec-workspace/INDEX.md -> spec-workspace/WORKFLOW.md
```

## 复制后必改清单

- [ ] **项目偏好**：在 `AGENTS.md` 替换「项目偏好」章节，写入真实项目的沟通、测试、构建和提交约定。
- [ ] **模块清单**：在 `spec-workspace/INDEX.md` 替换示例模块，列出真实模块入口。
- [ ] **示例模块**：删除或改写 `spec-workspace/modules/example/`。
- [ ] **验证约定**：把 `AGENTS.md` 的验证约定改成项目实际命令和验收方式。
- [ ] **团队口径**：如需英文文档、特定称呼、分支策略或受保护目录，写入 `AGENTS.md`。

## 目录结构

```text
README.md                  # 中文说明，通常不复制到目标项目
README.en.md               # English README, usually not copied into target projects
CHANGELOG.md               # 模板版本变化
CONTRIBUTING.md            # 贡献指南
SECURITY.md                # 安全报告说明
LICENSE                    # 开源许可证
.github/                   # issue / PR 模板
.gitignore                 # 模板仓库忽略规则
AGENTS.md                  # AI 协作入口，复制到目标项目根目录
spec-workspace/
  INDEX.md                 # 项目心智地图：模块清单与活跃任务索引
  WORKFLOW.md              # SDD-Lite 流程规则：三档判定、状态机、阶段闸门
  _templates/              # 新模块和新 feature 的源模板
  modules/                 # 工作区模块 
    example/               # 示例模块，复制到真实项目后可删除或改写
      SPEC.md              # 示例模块说明书
      CURRENT.md           # 示例模块任务池
      archive/             # 归档文件夹，按需创建
      features/
        example-feature/
          proposal.md      # 提案：背景、目标、非目标、待确认
          requirements.md  # 需求：场景、范围、验收标准
          design.md        # 设计：接口、数据、状态、关键取舍、回滚
          plan.md          # 计划：步骤、验证、风险、收尾清单
```

## 基本用法

把它当成一份“项目协作说明书”，而不是额外工具。日常可以按这个顺序使用：

1. **开新会话**：让 AI 先读 `AGENTS.md`、`spec-workspace/INDEX.md` 和 `spec-workspace/WORKFLOW.md`，再继续当前任务。
2. **定位模块**：在 `INDEX.md(项目索引)` 找到模块入口，再读对应模块的 `SPEC.md(模块说明书)` 和 `CURRENT.md(任务池)`。
3. **推进功能**：先在对话里澄清目标和取舍；简单任务直接做，复杂任务再升级到 `features/<feature>/proposal.md(提案)`。
4. **收尾同步**：完成后把稳定事实写回 `SPEC.md`，把任务池更新到最新状态；已稳定的 feature 可归档到 `archive/<feature>/`。

你可以直接用这些口语命令和 AI 协作：

| 你可以说 | AI 应该做 |
| --- | --- |
| 先按项目入口读一下 | 读取 `AGENTS.md` -> `INDEX.md` -> `WORKFLOW.md`，建立项目上下文 |
| 按任务池继续 | 读取目标模块的 `SPEC.md`、`CURRENT.md` 和相关 feature 文档，再继续推进 |
| 先头脑风暴 | 先澄清目标、场景、边界和取舍，不急着写代码或扩散文档 |
| 记成提案 | 在对应模块的 `features/<feature>/` 下建立 `proposal.md` |
| 按推荐走 | 接受 AI 当前给出的推荐取舍，并更新对应文档 |
| 收尾并同步文档 | 把用户可感知变化沉淀回 `SPEC.md`，更新 `CURRENT.md`，必要时归档 feature |

一个典型用法：

```text
你：先按项目入口读一下，然后按任务池继续。
AI：读取入口文档，找到当前模块和活跃任务，给出下一步建议。

你：这个想法先头脑风暴，不急着实现。
AI：先讨论目标、范围、风险和推荐取舍。

你：按推荐走，记成提案。
AI：把确认后的内容写入对应 feature 的 proposal.md。
```

默认只需要 `proposal.md(提案)`。只有当用户场景复杂、涉及接口/数据/状态变更，或需要跨会话实施时，才继续补 `requirements.md(需求)`、`design.md(设计)`、`plan.md(计划)`。

## 维护原则

- 文档服务于协作，不追求形式完整。
- 能合并到现有入口就不新增文件。
- 项目事实写进模块 `SPEC.md`。
- 当前任务写进模块 `CURRENT.md`。
- 功能讨论、关键取舍和执行计划写进对应 `features/<feature>/`。
- 功能稳定后归档到模块的 `archive/<feature>/`，并把用户可感知变化沉淀回 `SPEC.md`。

## 许可证

本模板使用 MIT License，见 `LICENSE`。贡献方式见 `CONTRIBUTING.md`，安全问题报告见 `SECURITY.md`。
