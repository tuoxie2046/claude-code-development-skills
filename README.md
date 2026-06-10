# claude-code-development-skills

个人维护的 Claude Code skills 集合，以 plugin marketplace（`development-skills`）形式分发。

## 安装

```bash
claude plugin marketplace add tuoxie2046/claude-code-development-skills
claude plugin install sdd@development-skills
```

或在 Claude Code 内执行 `/plugin`，从 development-skills marketplace 安装。

仓库布局：`.claude-plugin/marketplace.json` 注册各插件；每个插件位于
`plugins/<name>/`，skills 在其 `skills/` 子目录下。

## Skills

### sdd — Specs-Driven Development

spex 风格的规约驱动开发（参考 [sublang-ai/spex](https://github.com/sublang-ai/spex)）：
不强制流程，只维护 DIG 三大件——Decision（决策记录 DR）、Iteration（迭代记录
IR）、Generation（spec 先行或事后总结均可）。

- 用法：`/sdd init | dr | ir [回顾] | implement IR-XXX | status`，
  或自然语言（"记录这个决定"、"规划一个迭代"、"实现 IR-003"）。
- 目录布局沿用 spex 0.1.x 谱系（`specs/items/`，与提出该方法的 SDD 资料一致）。
- 模板为实战增强版（来自一个经 9 个 IR 验证的 PoC 仓库），相对 spex
  原始脚手架增加：map.md 上游契约节、DR Consequences 三分（正向/代价/
  潜在反弹点）、IR 头部字段与备注节、AC 打勾必附实测依据。
- `status` 动作与 Reviewer 子代理为本 skill 扩展，超出 SDD 原始资料。

注：SDD 原始资料中提到的 `spex install @sublang/release` 在 npm 与 spex CLI
中均不存在（查证于 2026-06），本 skill 未纳入。
