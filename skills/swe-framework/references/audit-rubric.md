# Shared Audit Rubric & Output Standard

Load this file during Step 2/4 of a `swe-framework` audit to keep scoring, evidence quality, and reporting consistent across all knowledge lenses.

## Maturity Scale (L0–L3)

Score every dimension in each active lens using this 4-level scale:

| Level | Label | Meaning |
| :--- | :--- | :--- |
| **L0** | **Absent / Ad-Hoc** | No discernible structure, guardrails, or tooling for this dimension. Quality relies entirely on individual heroics or manual memory. |
| **L1** | **Prose / Manual** | Expectations exist mostly in docs, comments, PR review folklore, or `AGENTS.md` / rules files, but are not mechanically enforced. |
| **L2** | **Enforced / Repeatable** | Mechanically enforced via architecture, linters, type systems, CI checks, or automated verification scripts, though gaps or escape hatches remain. |
| **L3** | **Self-Reinforcing / High-Trust** | Problems are categorically eliminated by design, guardrails guide root-cause fixes, and verification artifacts provide high confidence with minimal human diff review. |

## Evidence Standards

Every finding in the audit report **must** obey these rules:

1. **Cite concrete artifacts:** Include exact file paths (e.g., `eslint.config.mjs`, `src/main/`, `.github/workflows/ci.yml`), grep counts, or config excerpts.
2. **Distinguish absence from unverified:** If you checked for a config and it does not exist, state what you searched. If something lives outside the repo (e.g., runtime metrics or external CI), mark it `Not observable from repo`.
3. **Avoid generic advice:** Tie every recommendation to a specific file, directory, API, or pattern found in the audited codebase.
4. **Respect remediation order:** Never recommend outer-loop automation (e.g., auto-merging agent PRs) while inner-loop foundations (architecture, static checks, verification) are at L0–L1.

## Standard Audit Report Format

```markdown
# SWE Framework Audit: <Repo / Project Name>

- **Scope:** <Full repo / specific directories>
- **Stack Detected:** <Languages, frameworks, build/lint/test tools>
- **Lenses Applied:** <e.g., `poteto-agentic-swe`>

## Executive Summary
- 3–5 bullet synthesis of the codebase's biggest strengths, highest-leverage bottlenecks, and overall readiness.

## Scorecard

| Lens | Dimension | Maturity | Key Evidence |
| :--- | :--- | :---: | :--- |
| `<lens-id>` | <Dimension Name> | L0–L3 | <1-line concrete evidence> |

## Detailed Findings

### <Dimension Name> (L<n>)
- **What's Working:** <concrete evidence>
- **Gaps & Risks:** <concrete file paths, counts, patterns>
- **Why It Matters:** <impact on quality, velocity, or agent behavior>

## Prioritized Remediation Plan

### P0 — Immediate Foundations (Do First)
1. **<Action>** — Target: `<path/config>`. Expected impact: <what class of bugs/slop this eliminates>.

### P1 — High-Leverage Guardrails & Verification
1. **<Action>** — ...

### P2 — Advanced / Scale-Out
1. **<Action>** — ...

## First 3 Concrete Next Steps
1. ...
2. ...
3. ...
```
