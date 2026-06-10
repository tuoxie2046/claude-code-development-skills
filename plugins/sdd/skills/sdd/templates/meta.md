# SDD Meta · 仓库内 SDD 约定

本仓库采用 SDD（Specs-Driven Development，规约驱动开发）。本文件定义
`specs/` 目录下各类制品的最小模板和命名约定；任何 AI 代理 / 协作者在改动
spec 时请遵守。

## 1. 目录布局

```
specs/
├── meta.md              ← 本文件：SDD 约定（怎么写 spec）
├── map.md               ← 入口导航：项目目标 + 索引
├── decisions/           ← DR（Decision Record，技术/架构决定）
│   └── DR-XXX-slug.md
├── items/               ← 迭代与工程交付清单
│   ├── IR-XXX-slug.md   ← Iteration Record（迭代记录）
│   └── dev/             ← 跨迭代的研发约定（git、release 等）
│       └── git.md
```

## 2. DR · Decision Record（ADR 风格）

适用：技术选型、架构边界、协议格式、范围裁剪——任何「未来需要有理有据回看」的决定。

```markdown
# DR-XXX · <短标题>

- **状态 / Status**: proposed | accepted | superseded-by DR-YYY | deprecated
- **日期 / Date**: YYYY-MM-DD
- **决策者 / Deciders**: <角色 / 人>
- **关联 / Refs**: [[IR-XXX]], 上游文档章节

## 上下文 / Context
说明触发本决定的问题与约束（含 trade-off 维度）。

## 决定 / Decision
明确的选择与边界（应/不应做什么）。

## 后果 / Consequences
正向：…
代价：…
潜在反弹点：…
```

## 3. IR · Iteration Record（迭代记录）

适用：每一轮可独立交付的工程迭代。一个 IR 一段时间窗。

```markdown
# IR-XXX · <短标题>

- **状态**: planned | in-progress | done | abandoned
- **窗口**: YYYY-MM-DD ~ YYYY-MM-DD
- **关联**: 上游规约章节、相关 [[DR-XXX]]

## 目标 / Goal
本迭代要达成的最小可演示目标（1-3 句）。

## 交付清单 / Deliverables
- [ ] 交付物 1（产物粒度，不是任务粒度）
- [ ] 交付物 2

## 任务 / Tasks
- [ ] T1：<动词 + 对象>（≤1 次提交）
- [ ] T2：…

## 验收标准 / Acceptance Criteria
- AC-1：<可观察 / 可测量的判据>（验收打勾时附实测依据：测试名或实测数值）
- AC-2：…

## 备注 / Notes
关键 trade-off、风险、依赖外部资源等。
```

## 4. 命名约定

- DR / IR / AC 编号一旦分配，**只 deprecate 不复用**。
- 文件 slug：`kebab-case`；中文标题写在文件正文 H1，文件名仍用拼音 / 英文。
- 跨文件引用统一写 `[[DR-001]]` / `[[IR-001]]` 方便 grep。

## 5. 与上游契约的关系（可选）

若存在上游规约/需求文档：当本仓库与上游冲突时，由 [[DR-XXX]] 记录裁剪与
偏离原因，并在相关 [[IR]] 中标注。没有上游契约时本节不适用。
