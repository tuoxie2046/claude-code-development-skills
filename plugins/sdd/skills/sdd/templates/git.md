# Git 提交格式

## Commit message

```
<type>(<scope>): <短描述>

<可选正文：why + 影响范围>

Refs: IR-XXX / DR-XXX
```

- `type` ∈ feat / fix / refactor / docs / test / chore / spec
- `scope`：模块短名（按项目划分）
- 描述用动词起头、≤72 字符。

## 提交粒度

- IR 中的每个 task 一次提交（per IR 任务表 T1/T2/…）。
- 提交前自检：`<项目的测试/检查命令，init 时填写>`。

## 分支

<单分支 main 起步即可；接入团队流程时再约定 main / staging / feat/* 等。>
