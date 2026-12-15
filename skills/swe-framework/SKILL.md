---
name: swe-framework
description: Audits a codebase against curated software engineering frameworks and produces an evidence-based maturity report and prioritized remediation plan. Use when the user asks to audit a codebase, evaluate engineering quality or agent-readiness, review guardrails and verification practices, or apply Lauren Tan (poteto)'s agentic software engineering principles. Do NOT use for reviewing a single small PR diff, fixing a single bug, or general feature implementation.
---

# SWE Framework Auditor

## Overview

This skill audits a repository against modular, pluggable **Bodies of Knowledge ("lenses")** and produces a concrete, evidence-backed engineering audit with a prioritized remediation plan.

It is structured for **progressive disclosure**: this file defines only the audit workflow and the registry of available lenses. Do not load lens files or rubrics until the audit scope is clear, and load **only** the lenses needed for the user's request.

## When to Use

- Auditing a repository's software engineering foundations, architecture, static guardrails, or verification stack
- Evaluating whether a codebase is ready for high-velocity AI coding agents ("agent-readiness" / "software factory" readiness)
- Applying Lauren Tan (`@poteto`)'s *All Code Is Slop (Except Mine)* principles to a real codebase
- Running a multi-lens engineering health check when multiple bodies of knowledge are registered

## When NOT to Use

- Reviewing a single isolated pull request or debugging one specific bug
- Implementing features unrelated to engineering foundations or audit remediation
- Purely stylistic formatting requests (e.g., "run prettier on this file")

## Knowledge Registry

Load **only** the lens file(s) relevant to the user's request. If the user asks for a general/full audit without naming a lens, load all **Active** lenses below plus `references/audit-rubric.md`.

| Lens ID | Body of Knowledge | Focus Area | Status | Reference File |
| :--- | :--- | :--- | :--- | :--- |
| `poteto-agentic-swe` | Lauren Tan (`@poteto`) — *All Code Is Slop (Except Mine)* | Inverted Trust Pyramid, organic architecture, deterministic guardrails, comment/prose discipline, runtime & formal verification, inner-vs-outer loop readiness | Active | `references/lenses/poteto-agentic-swe.md` |

Shared audit scoring and output format:
- `references/audit-rubric.md` — Load before scoring findings and writing the final report.

Template for extending this skill with new bodies of knowledge:
- `references/lenses/_template.md` — Load only when adding a new lens to this skill.

## Audit Workflow

### Step 1: Scope & Reconnaissance
1. Confirm the target repository (or subdirectory) and whether the user wants a **full audit** or a **focused audit** (e.g., static guardrails only, verification only, or a specific lens).
2. Quickly inspect the repo's top-level structure, language/stack, build/lint/test configs, CI workflows, and any agent instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.opencode/`).

### Step 2: Load Selected Knowledge Lenses (Progressive Disclosure)
1. Pick the matching lens(es) from the **Knowledge Registry** above.
2. Read the selected lens file(s) in `references/lenses/` to get the exact dimensions, repo probes, anti-patterns, and remediation order.
3. Read `references/audit-rubric.md` for the maturity scale (L0–L3), evidence standards, and report structure.

### Step 3: Run Evidence-Based Probes
1. Execute the concrete checks defined in each loaded lens using read-only file inspection and search tools (glob, grep, read).
2. Record **exact file paths, config snippets, counts, or command outputs** for every finding. Never make generic claims without pointing to repository evidence.
3. Separate **observed facts** from **inferences**, and note any areas you could not inspect (e.g., private CI pipelines or runtime environments not available locally).

### Step 4: Score & Produce Actionable Plan
1. Score each dimension on the `L0`–`L3` scale from `references/audit-rubric.md`.
2. Rank findings by leverage—prioritize foundational, deterministic fixes before automation or prose rules.
3. Deliver the report using the format in `references/audit-rubric.md`, ending with a concrete **First 3 Actions** list the team can execute immediately.

## Adding a New Body of Knowledge

This skill is designed to grow as you collect more engineering frameworks (e.g., *Google SWE Book*, *DORA / Accelerate*, *12-Factor App*, *Clean Architecture*, *OWASP Security*).

To add a new lens without bloating `SKILL.md`:
1. Copy `references/lenses/_template.md` to `references/lenses/<lens-id>.md`.
2. Fill in the lens's mental models, dimensions, concrete repository probes, anti-patterns, and remediation playbook.
3. Add a single row to the **Knowledge Registry** table in this `SKILL.md`.
4. Keep `SKILL.md` focused on routing and orchestration—all domain depth belongs inside `references/lenses/<lens-id>.md`.
