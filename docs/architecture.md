# Module boundaries & service contracts

> **Template status:** the structure and default rules below are complete for a generic
> COVE instantiation. At instantiation, confirm or replace the rules in section 2 (“Boundary rules”) below with the project’s
> own (2–4 rules minimum), record the decision as an ADR if you change a default, and
> delete this notice. Nothing here overrides `FRAMEWORK.md` — if they disagree, stop
> and reconcile them (`FRAMEWORK.md` reading rule).

## 1. How to use this file

- Read this file before introducing a new module or a cross-boundary dependency
  (`AGENTS.md`). Review recent `docs/adr/` records before changing an established pattern.
- Decompose by **decision likely to change**, hidden behind stable interfaces
  (Parnas information hiding) — never by flowchart step. Module boundaries should match
  team ownership boundaries (Conway, [First Principles](../FRAMEWORK.md#1-first-principles-canon--operational-consequence)).
- Prefer **deep modules** (small interface, much behaviour behind it) over shallow
  pass-through classes (Ousterhout). Choose the *simple* (unentangled) design, not
  merely the familiar one (Hickey: do not complect state, timing, and identity).

## 2. Boundary rules (template defaults — confirm/replace at instantiation)

1. **Core depends on nothing; adapters depend on core.** Domain logic (bounded contexts
   below) must not import infrastructure (HTTP, DB, queues, vendor SDKs). Infrastructure
   adapters implement core-facing interfaces. This keeps the decision-most-likely-to-change
   part replaceable and testable without the stack.
2. **Cross context only through documented contracts.** A bounded context exposes other
   contexts only the contract in section 4 (“Service contracts”) below — never direct imports of internals, shared-database
   tables, or shared mutable state. If two contexts need each other cyclically, the
   boundary is wrong: re-draw it, and record the change as an ADR.
3. **Fixed vs. adapter layer** ([System of Record](../FRAMEWORK.md#6-repository-as-system-of-record)): `.devcontainer/`, `AGENTS.md`, and
   `.github/workflows/` are fixed infrastructure — change them in the template via ADR,
   not by per-repo drift. `mise.toml` stack sections, `hk.pkl` stack steps, and
   `src/`/`tests/` stack code are the per-project adapter.
4. **Acceptance tests are protected** ([AI Test Contract](../FRAMEWORK.md#92-tests-are-the-humanai-contract--and-must-not-be-self-issued)): the customer-level
   acceptance/contract suite under `tests/` is human-curated and owned in
   `.github/CODEOWNERS`. Implementation agents do not unilaterally edit the suite
   that judges them; changes go through reviewed PRs.

## 3. Bounded contexts & ubiquitous language

One shared domain vocabulary per context (Evans). Replace the example row; add one
row per context. Terms used in code, issues, and events must match this glossary —
vague domains produce vague (agent-generated) code at machine speed ([Boundaries First](../FRAMEWORK.md#93-boundaries-before-prompts)).

| Context | Owns (decisions/data) | Ubiquitous-language terms | Must NOT own |
|---|---|---|---|
| _example: Ordering_ | _order lifecycle, pricing_ | _Order, LineItem, Quote_ | _payments, inventory_ |
| _<context>_ | _<decisions likely to change together>_ | _<terms>_ | _<neighbour's decisions>_ |

## 4. Service / module contracts

For each module or context, record: its public interface, inputs/outputs, error model,
and the events it emits (name, key fields, cardinality intent — [Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability)).

| Module/context | Public interface | Emits (events) | Consumes |
|---|---|---|---|
| _<name>_ | _<API / port / function signatures>_ | _<structured events>_ | _<events, flags, config>_ |

Non-obvious contract guarantees (idempotency, ordering, consistency) belong here,
not in tribal knowledge. Contract changes that break consumers require an ADR and a
protected acceptance test ([AI Test Contract](../FRAMEWORK.md#92-tests-are-the-humanai-contract--and-must-not-be-self-issued)).

## 5. Dependency & enforcement rules

- No stack command (`pnpm …`, `pytest …`) outside `mise.toml` task definitions ([mise contract](../FRAMEWORK.md#51-mise--the-task--toolchain-contract)).
- At instantiation, enforce section 2, “Boundary rules (template defaults)”, mechanically: add the slow `architecture` step to
  `hk.pkl` (dependency-cruiser / import-linter / ArchUnit or equivalent) and a
  corresponding `check:arch` task in `mise.toml`; keep it in `--slow`/CI only, never
  on commit ([hk gates](../FRAMEWORK.md#52-hk--quality-gates-as-code-in-two-profiles) — slow-on-commit trains bypassing).
- Cross-module dependencies require reading this file first; boundary changes require
  an ADR ([System of Record](../FRAMEWORK.md#6-repository-as-system-of-record)) *before* the code change, in a separate structural
  commit from any behaviour change (Beck, [First Principles](../FRAMEWORK.md#1-first-principles-canon--operational-consequence), [End-to-End Workflow](../FRAMEWORK.md#3-end-to-end-workflow)).

## 6. Feature flags & observability obligations

- Incomplete work ships behind an OpenFeature-compatible flag with a local override
  for tests/previews; flag state is documented on the delivery slice
  ([Definition of Done](../FRAMEWORK.md#14-definitions-of-done)). The flag provider is chosen at instantiation
  ([Product Wiring](../FRAMEWORK.md#135-product-wiring)) and recorded as an ADR.
- Every slice ships its instrumentation ([Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability)): structured,
  high-cardinality events on critical paths, an SLO tied to the customer
  outcome, and a green `test:smoke` post-deploy. "Shipped" without this
  evidence is an anti-pattern ([Anti-Patterns](../FRAMEWORK.md#11-anti-pattern-catalogue-name-it-then-refuse-it)).

## 7. When an ADR is required

Boundary/context change · fixed-layer change · flag removal · stack or provider
choice · deliberate debt (must name its repayment plan, [First Principles](../FRAMEWORK.md#1-first-principles-canon--operational-consequence) — Fowler
quadrant) · any trade-off in [Trade-Offs](../FRAMEWORK.md#12-trade-offs-cove-accepts-explicitly) being revisited.
See `docs/adr/README.md`.
