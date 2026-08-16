---
name: refine
description: Rewrite a rough, vague, or half-formed request into a precise prompt grounded in this project's conventions, structure, and constraints. Use when the user hands over an unpolished idea and wants it sharpened before work begins, says their prompt is messy or unclear, asks to improve/rewrite/tighten a prompt, or when a request is too ambiguous to act on safely.
---

# Refine

Turn a rough request into a prompt that a competent engineer could act on
without asking follow-up questions.

The output is **a prompt, not an implementation**. Do not start the work the
refined prompt describes. Produce the prompt, show it, stop.

## When this applies

Run when the user hands over something under-specified — a one-liner, a vague
goal, a pasted idea — and wants it sharpened first. If the request is already
precise, say so and hand it back unchanged rather than padding it.

## Procedure

### 1. Read the request for what is missing

Classify the gaps before touching the codebase. Most rough prompts are missing
some subset of:

| Gap | Looks like | What it costs |
|---|---|---|
| **Target** | "fix the login bug" | Wrong file gets changed |
| **Boundary** | "clean up the API" | Scope creeps without limit |
| **Done-condition** | "make it faster" | No way to tell when to stop |
| **Constraint** | no mention of compat, style, deps | Correct work, rejected in review |
| **Shape** | "add tests" | Right idea, wrong convention |

Only chase the gaps that actually change the work. A missing done-condition on
a typo fix is not worth a paragraph.

### 2. Ground it in this project

Read before you write. The point of refining here rather than in a generic
prompt tool is that the output names *real* things.

- **Conventions** — `CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`, `CONTRIBUTING.md`
- **Structure** — the directories the request plausibly touches; find the actual
  file rather than guessing at a name
- **Precedent** — how a similar change was made before; a refined prompt that
  says "follow the pattern in `src/auth/session.ts`" beats one that says
  "follow existing patterns"
- **Verification** — the real test/lint/build command from `package.json`,
  `Makefile`, or CI config

Prefer parallel reads. If the repo is large, search rather than browse.

### 3. Resolve or surface ambiguity

For each remaining gap, decide which of two things it is:

- **Resolvable from context** — the codebase answers it. Resolve it silently and
  encode the answer in the prompt.
- **A real fork** — two readings lead to materially different work. Do **not**
  guess. Put it in an explicit `Open questions` section at the end of the
  refined prompt.

Inventing a requirement the user never had is worse than leaving a question
open. A refined prompt that silently narrows scope produces confidently wrong
work.

### 4. Write the refined prompt

Output it in a fenced block so it can be copied whole:

````
```
<refined prompt>
```
````

Structure it as:

1. **One-sentence objective** — what changes, in the imperative
2. **Context** — the specific files, symbols, and existing patterns that matter
3. **Requirements** — numbered, each independently checkable
4. **Constraints** — what must not change; compat, style, dependency limits
5. **Done when** — the concrete verification, ideally a command
6. **Open questions** — only if step 3 found a real fork

Drop any section that would be filler. A three-line refined prompt is a fine
outcome for a three-line task.

### 5. Report what changed

After the block, add two or three lines covering:

- **What was added** and where it came from ("test command from `package.json`")
- **What was assumed**, if anything, and how to override it

Keep this short. The prompt is the deliverable; this is the receipt.

## Rules

- **Never execute the refined prompt.** Producing it ends the task. If the user
  wants it run, they will say so.
- **Never invent file paths, commands, or symbols.** Every concrete name in the
  output must have been read from the repo. An unverified path is worse than a
  general description, because it reads as authoritative.
- **Preserve the user's intent exactly.** Refining means making the same request
  precise — not making it bigger, safer, or more ambitious.
- **Keep the user's language.** A Chinese request gets a Chinese refined prompt.
- **Stay proportional.** Do not turn a one-line fix into a specification.

## Example

**In:** `把那个慢的查询优化一下`

**Out:**

```
优化 src/db/reports.ts 中 fetchMonthlyRollup() 的查询性能。

上下文：
- 当前实现对 orders 表逐月循环发起 N 次查询（reports.ts:47-61）
- 同仓已有批量查询范式：src/db/invoices.ts:88 的 fetchRange()
- 使用 Drizzle ORM，不要引入原生 SQL

要求：
1. 合并为单次范围查询，按月在内存中分组
2. 保持 fetchMonthlyRollup() 的签名和返回结构不变
3. 为「跨年区间」补一个测试用例——现有测试只覆盖同年

约束：
- 不修改数据库 schema，不加索引（需要单独的迁移评审）

完成标准：
- npm test -- reports 全绿
- 12 个月区间的查询次数从 12 降到 1
```

**Receipt:** 定位到 `reports.ts:47` 的 N+1 循环；批量范式取自 `invoices.ts:88`；测试命令来自 `package.json`。假设了目标是 N+1 而非索引缺失——若实际是后者，告诉我重写。

