# Lens: Agentic Software Engineering (Lauren Tan / `@poteto`)

- **Lens ID:** `poteto-agentic-swe`
- **Source / Attribution:** Lauren Tan (`@poteto`), Grok Bot team at SpaceXSI — *"All Code Is Slop (Except Mine)"* (AI Engineer, Nov 2026)
- **Primary Focus:** Evaluating whether a codebase's architecture, deterministic guardrails, and verification stack are strong enough to let AI coding agents ship at high velocity without degrading quality or performance.
- **Best Applied To:** Any repository where AI coding agents contribute regularly (or where the team wants to scale agent autonomy safely).

## Core Mental Models

1. **The Inverted Trust Pyramid:** Invest in the agent's environment from most deterministic to least deterministic:
   - **Layer 1 (Widest): Codebase & Architecture** — API design, conventions, directory structure, refactoring.
   - **Layer 2: Static Analysis & Automated Testing** — Lint rules, dependency graph analyzers, type systems, compilers, unit/integration tests.
   - **Layer 3: Verification (Runtime & Formal)** — Live app inspection (e.g., CDP), feature maps + custom CLIs, property-based testing, formal methods (TLA+, Lean), reviewable artifacts (videos, screenshots, state charts).
   - **Layer 4 (Narrowest): Prose** — `AGENTS.md`, rules, skills—strictly for judgment calls that cannot be made deterministic.
2. **Codebase as a Garden ("Organic Architecture"):** The codebase is the largest input to coding agents. Constraints and guardrails are the concrete foundations new code grows around. Every workaround, anti-pattern, or stale pattern is a *weed* that agents will copy and spread exponentially.
3. **Foundations Before Software Factories:** Never automate an outer loop (cloud agents, auto-fuzzing PRs, auto-merge) until the inner loop produces clean, deterministically verified code. Automating a sloppy inner loop just produces more slop at higher token cost.

---

## Audit Dimensions

### Dimension 1: Codebase & Organic Architecture (Trust Pyramid — Layer 1)
- **Principle:** Force agents to do the right thing by default through clean API design, clear directory conventions, and elimination of nuance-heavy APIs from product code.
- **What to Inspect (Concrete Probes):**
  - **Directory-as-context:** Do top-level directories make runtime/process/layer boundaries unmistakable (e.g., `electron-main/` vs `electron-renderer/`, `server/` vs `client/`, `core/` vs `product/`)?
  - **Nuance-heavy APIs in product code:** Search product directories for error-prone primitives that require deep nuance—e.g.:
    - React: raw `useEffect` in feature/product components instead of encapsulated framework hooks/primitives
    - JS/TS UI: raw imperative timers (`setTimeout`, `setInterval`, `requestAnimationFrame`, `requestIdleCallback`) patching over declarative/imperative architecture clashes
    - Backend/Systems: raw SQL strings, manual lock/mutex juggling, ad-hoc global singletons in business logic
  - **Garden health (weed density):** Look for `deprecated`, `legacy`, `v1`/`v2` parallel implementations, copy-pasted hacks, or `TODO`/`FIXME`/`HACK` clusters that agents are likely to imitate.
- **Anti-Patterns (Red Flags):**
  - Mixing process/runtime boundaries in the same folder with no naming convention.
  - Exposing raw footgun APIs (`useEffect`, raw timers) across all product code and hoping humans/agents use them carefully.
  - Leaving old patterns alive alongside new ones ("soft migrations" that never finish), causing agents to copy the old pattern.
- **Maturity Signals:**
  - **L0:** Flat or tangled directories; footgun APIs ubiquitous; multiple competing patterns coexist.
  - **L1:** Intended architecture documented in README/wiki, but product code freely violates it.
  - **L2:** Clean directory boundaries and internal framework/abstraction layer encapsulate most nuance-heavy APIs; legacy weeds are tracked and shrinking.
  - **L3:** Pristine codebase where footgun APIs are confined to a tiny internal framework layer and product code follows one obvious, clean convention.

---

### Dimension 2: Deterministic Static Guardrails (Trust Pyramid — Layer 2)
- **Principle:** Every recurring agent correction should become a deterministic check (lint rule, dependency boundary, compiler/type check) with an error message that teaches the root-cause fix—not a comment or a prose rule.
- **What to Inspect (Concrete Probes):**
  - **Linter & custom rules:** Inspect `eslint*`, `biome.json`, `ruff.toml`, `golangci-lint`, `clippy`, custom lint plugins/rules. Are team-specific lessons encoded as custom rules?
  - **Dependency graph enforcement:** Look for `no-restricted-imports`, `eslint-plugin-boundaries`, `dependency-cruiser`, `import-linter`, Cargo workspace boundaries, or Go `internal/` packages enforcing cross-directory import bans.
  - **Lint error quality:** Check whether custom lint messages explain *why* and point to the *root-cause fix* (e.g., "Use Dune's data loader instead of `useEffect`") rather than terse prohibitions.
  - **Comment & escape-hatch hygiene:**
    - Search for lint/type suppressions: `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `noqa`, `#[allow(`, `//nolint`.
    - Inspect code comments around timers, workarounds, or complex logic: are comments being used as an **escape hatch** to rationalize hacks instead of fixing the root cause? Are there high volumes of stale/redundant comments?
  - **Type & compiler strictness:** Check `tsconfig.json` (`strict`, `noUncheckedIndexedAccess`, `noImplicitAny`), `mypy`/`pyright` strictness, compiler warnings-as-errors.
- **Anti-Patterns (Red Flags):**
  - Zero custom lint rules despite a mature codebase or active agent usage.
  - Rampant `eslint-disable` / `@ts-ignore` / `noqa` with prose comments justifying why a quick hack is "necessary."
  - Relying on PR reviewers to repeatedly catch the same import boundary or API misuse.
- **Maturity Signals:**
  - **L0:** No linter or typechecker, or warnings ignored in CI.
  - **L1:** Standard off-the-shelf linter/types only; team conventions live in human memory or code comments.
  - **L2:** Strict types + dependency boundary rules + custom lint rules for major footguns; escape hatches are rare and audited.
  - **L3:** Continuous loop where every agent mistake becomes a lint rule with root-cause guidance; comments are minimal/strictly justified; CI blocks all violations deterministically.

---

### Dimension 3: Verification Stack — Runtime, Property & Formal (Trust Pyramid — Layer 3)
- **Principle:** Enter the "golden age of verification" by letting agents run, inspect, and prove properties of the system themselves—shrinking human code review to inspecting **verification artifacts** (videos, screenshots, state charts, formal proofs).
- **What to Inspect (Concrete Probes):**
  - **Runtime verification tooling:** Can an agent boot the app and inspect it programmatically (e.g., Chrome DevTools Protocol / Playwright / headless browser / CLI harness / API smoke runner)?
  - **Shared vocabulary (Feature Map):** Is there a structured map/inventory of user-facing features and entry points so agents don't guess UI/domain locations?
  - **Reusable custom CLIs:** Do agent skills/scripts wrap common verification steps in deterministic, testable CLIs (reducing token waste and variance) rather than making agents reinvent ad-hoc shell commands every run?
  - **Reviewable verification artifacts:** Does the workflow produce human-scannable artifacts—videos, screenshots, traces, or user-facing **state-chart diagrams**—alongside PRs?
  - **Property-based & fuzz testing:** Are there property-based tests (e.g., Bombadil for UIs, `fast-check`, `Hypothesis`, `proptest`) checking invariants across randomized user inputs/states?
  - **Formal verification (for high-risk flows/algorithms):** For complex distributed/multi-device state flows or delicate core algorithms (e.g., virtualization, sync, notifications), is there any model checking (TLA+) or theorem proving (Lean, Kani, etc.)? *(Note: evaluate proportionally to the repo's actual complexity—don't penalize a simple CRUD script for lacking Lean proofs.)*
- **Anti-Patterns (Red Flags):**
  - Agents write code blindly without being able to run or observe the live application.
  - Human review still requires reading hundreds of lines of raw diffs with no runtime proof that user flows work.
  - Agents repeatedly burn tokens figuring out how to start the app, log in, or navigate to a screen because there is no feature map or reusable CLI.
- **Maturity Signals:**
  - **L0:** No automated tests or runnable local verification loop.
  - **L1:** Basic unit tests exist, but agents cannot verify live runtime behavior or produce visual/behavioral artifacts.
  - **L2:** Agents can run the app and verify flows via automated harnesses/CLIs; CI runs strong integration/E2E suites; PRs include screenshots/logs.
  - **L3:** Feature map + testable verification CLIs + visual/state-chart review artifacts + property-based testing (and formal checks for critical invariants), enabling high-confidence, low-friction merges.

---

### Dimension 4: Prose Discipline (Trust Pyramid — Layer 4)
- **Principle:** Keep prose (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, skills) lean and reserved for judgment calls. Never use prose as a substitute for a lint rule, type check, or architectural fix.
- **What to Inspect (Concrete Probes):**
  - Read `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*`, `.opencode/skills/*`, and `CONTRIBUTING.md`.
  - **Deterministic-in-prose audit:** Count how many instructions in these files are actually mechanical rules ("never import X from Y", "don't use `useEffect`", "always run format", "don't leave unused vars") that should be migrated to linters/compilers.
  - **Over-rotation & bloat check:** Look for overly rigid, hyper-specific rules added after a one-off correction, or massive monolithic prompt files that dilute agent attention.
- **Anti-Patterns (Red Flags):**
  - A 500+ line `AGENTS.md` full of "NEVER do X" rules that have zero linter backing.
  - Stale prose instructions referencing renamed files, old tools, or deprecated patterns.
- **Maturity Signals:**
  - **L0:** No agent guidance at all (or actively misleading/stale docs).
  - **L1:** Heavy reliance on long `AGENTS.md`/rules files to patch over missing static checks.
  - **L2:** Concise prose focused on architecture intent, domain judgment, and pointers to verification CLIs; most mechanical rules are enforced in tooling.
  - **L3:** Minimal, crisp prose; every time a prose rule is violated twice, it is promoted into Layer 1–3 and deleted from prose.

---

### Dimension 5: Inner Loop vs. Outer Loop Readiness ("Software Factory" Gate)
- **Principle:** Only scale up outer-loop automation (cloud agents, scheduled fuzz-and-fix routines, auto-merge) once the inner loop is deterministic, clean, and thoroughly verified.
- **What to Inspect (Concrete Probes):**
  - **CI signal quality:** Inspect `.github/workflows/` (or equivalent). Are checks fast, deterministic, and required? Are there flaky tests or ignored failure steps (`continue-on-error: true`)?
  - **Automation maturity:** Are there agent-driven workflows (auto-PR bots, scheduled fuzzing, auto-merge rules)? If yes, are Layers 1–3 strong enough to support them safely?
  - **Revert / churn signals (if git history is available):** Optionally inspect recent git log for frequent `Revert "..."` commits or repeated fix-up commits on the same files.
- **Anti-Patterns (Red Flags):**
  - Enabling auto-merge or high-volume agent PR generation while Layers 1–3 are at L0–L1.
  - Slow, flaky CI that encourages bypassing checks or merging blindly.
- **Maturity Signals:**
  - **L0:** Broken/missing CI; no reliable inner loop.
  - **L1:** CI runs basic checks, but high flakiness or weak coverage means humans must manually catch most bugs.
  - **L2:** Fast, deterministic inner loop with strong CI gates; ready to pilot scoped outer-loop agent routines.
  - **L3:** High-trust inner loop with low revert rate; outer-loop routines (e.g., release fuzzing -> fix PR -> auto-merge) operate safely with artifact-based oversight.

---

## Sequenced Remediation Playbook

When prescribing fixes from this lens, strictly follow Lauren Tan's progression:

1. **Stop the bleeding with static checks (Layer 2):** Add a lint rule or dependency boundary to block *new* occurrences of the highest-frequency anti-pattern—with an error message pointing to the root-cause fix.
2. **Weed the garden (Layer 1):** Clean up existing occurrences of that anti-pattern so agents stop copying it, and encapsulate nuance-heavy APIs behind clean internal abstractions.
3. **Prune prose (Layer 4):** Delete any `AGENTS.md` / rules lines now enforced deterministically.
4. **Strengthen runtime & invariant verification (Layer 3):** Give agents a feature map + reusable verification CLI (e.g., CDP/Playwright driver) that outputs reviewable artifacts (screenshots, videos, state charts). Add property-based testing (and formal methods only for truly high-risk state/algorithms).
5. **Scale the outer loop (Factory):** Only once Layers 1–3 reach L2–L3, introduce automated agent routines (e.g., release fuzzing, automated fix PRs, selective auto-merge).
