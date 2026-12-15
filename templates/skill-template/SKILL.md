---
name: __SKILL_NAME__
description: Describe what this skill does in one sentence. Use when the user asks to <trigger 1>, <trigger 2>, or <trigger 3>. Do NOT use for <out-of-scope cases>.
---

# __SKILL_TITLE__

## Overview

Brief explanation of the skill's purpose and expected outcome.

## When to Use

- Trigger scenario 1
- Trigger scenario 2

## When NOT to Use

- Out-of-scope scenario 1
- Out-of-scope scenario 2

## Workflow

1. **Understand scope** — Clarify target files, constraints, and goals.
2. **Load only needed references** — Read from `references/` based on the task (do not eagerly load unrelated modules).
3. **Execute** — Apply the selected framework or checklist with concrete evidence.
4. **Deliver output** — Present structured, actionable results.

## References

| File | Load When |
| :--- | :--- |
| `references/...` | Describe the condition for loading this file |
