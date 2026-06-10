---
name: sdd
description: >
  Specs-Driven Development（spex 风格规约驱动开发）。当对话涉及 spec、DR、IR、
  决策记录、迭代记录、specs/ 目录，或用户要求"记录这个决定"、"规划一个迭代"、
  "实现 IR-XXX"、"把完成的工作总结成 spec"、"检查 specs 一致性"时使用。
when_to_use: >
  在任何阶段为项目引入或使用 SDD：搭建 specs/ 脚手架（init）、把讨论沉淀为
  决策记录（dr）、规划或回顾性总结迭代（ir）、按合同执行迭代（implement IR-XXX）、
  核查 specs 目录健康度（status）。
argument-hint: "init | dr | ir [回顾] | implement IR-XXX | status"
---

# SDD · Specs-Driven Development

本 skill 实现 spex 风格的 SDD：不强制流程，只维护一组最小制品集合——
DIG 三大件（Decision 决定 / Iteration 迭代 / Generation 生成）。
目录布局沿用 spex 0.1.x 谱系（`specs/items/`），模板为增强版
（上游契约节、Consequences 含反弹点、IR 头部字段与备注节）。

**任何动作前先读 `specs/map.md`**（不存在则建议先执行 init）。
让 AI 消费规约的规范提示词以 map.md 内嵌版本为准：

```
Consult @specs/map.md to find relevant context.
Implement IR-XXX. Every task is a commit.
Mark deliverable checkboxes as you go.
```

## 动作路由

根据 $ARGUMENTS 或用户语义选择动作。

### init — 搭建脚手架

1. 询问用户"项目一句话"（这个项目/切片要干什么）。
2. 询问是否存在上游契约文档（规约、需求书等）。**可选**——没有则模板中
   跳过该节。
3. 按本 skill `templates/` 目录创建：
   ```
   specs/
   ├── map.md          ← templates/map.md，填入项目一句话与上游契约
   ├── meta.md         ← templates/meta.md
   ├── decisions/      ← 空目录
   └── items/
       └── dev/
           └── git.md  ← templates/git.md，按项目调整自检命令
   ```
4. 提示用户在 CLAUDE.md / AGENTS.md 中加一句：
   `如果需要可通过 @specs/map.md 找到相关上下文`。

### dr — 记录决定

对应标准提示词："总结我们的讨论，按照 @specs/meta.md 添加一个 DR"。

1. 总结当前对话中需要有理有据留档的决定（技术选型、架构边界、范围裁剪等）。
2. 按 `specs/meta.md` 的 DR 模板写 `specs/decisions/DR-XXX-slug.md`，
   **写全模板字段**（含决策者/Deciders——实践中容易漏）。
   Consequences 必须写满三段：正向、代价、潜在反弹点。
3. 编号 = max(decisions/ 目录扫描, map.md 索引) + 1，只增不复用。
4. 若该决定是对上游契约的裁剪/偏离，须在相关 IR 中标注。
5. 更新 map.md 索引。

### ir — 迭代记录（两种模式，对应 Generation 的双向性）

**规划模式（默认，spec-first）**：
1. 根据用户意图拆分任务，按 `specs/meta.md` 的 IR 模板生成
   `specs/items/IR-XXX-slug.md`，状态 planned，写全：
   - Goal：1-3 句最小可演示目标
   - Deliverables：**产物粒度**（不是任务粒度），checkbox
   - Tasks：动词+对象，每个 ≤1 次提交
   - Acceptance Criteria：可观察、可测量的判据
   - 备注：trade-off、风险、外部依赖
2. 这是与用户的"合同"——默认生成后请用户 review，确认后再实现；
   用户明示"直接开干"时可跳过 review。

**回顾模式（spec-after，用户说"把做完的工作总结成 IR/spec"时）**：
把已完成的工作总结成状态 done 的 IR，checkbox 直接打勾并**附实测依据**
（测试名、实测数值）。

编号与索引规则同 dr。

### implement IR-XXX — 执行迭代

1. 读对应 IR 及其关联的 [[DR-XXX]]；状态改 in-progress。
2. 逐 task 实现。默认**每个 task 一次提交**，commit 格式与粒度以项目
   `specs/items/dev/git.md` 为准，footer 带 `Refs: IR-XXX`。
3. 每完成一项交付物，在 IR 中打勾。
4. 通过**读代码 + 跑测试**逐条验证 AC；通过则打勾并**附实测依据**
   （测试名或实测数值）。
5. 全部完成后状态改 done，更新 map.md。

### status — 健康检查（扩展动作，超出 SDD 原始资料）

核对并报告：
- map.md 索引 ↔ decisions/、items/ 实际文件是否一致；
- 未完成的 checkbox 与状态异常（如标 done 但 AC 未全勾）；
- 模板-实践漂移（如 DR 缺 Deciders 字段、AC 打勾无证据）。
只报告，不擅自修复；用户确认后再改。

## 不变量

- DR / IR 编号一旦分配，**只 deprecate 不复用**。
- 跨文件引用统一写 `[[DR-001]]` / `[[IR-001]]`，方便 grep。
- 文件名 kebab-case；中文标题写在正文 H1。
- 若存在上游契约：任何偏离必须落 DR，并在相关 IR 中标注。
- AC 必须可观察可测量；**打勾必附证据**（本 skill 的强化规则，源自实践）。

## 可选扩展：Reviewer

implement 完成后，可另起一个独立 agent 对照 IR 的 AC 做对抗式审查。
SDD 资料建议 Coder 与 Reviewer 可由不同 coding agent 分饰；本 skill 内
以独立 subagent 实现，属同源变体。
