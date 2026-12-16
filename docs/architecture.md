# Module boundaries & service contracts

> **Template status:** the structure and default rules below are complete for a generic
> COVE instantiation. At instantiation, confirm or replace §2's rules with the project's
> own (2–4 rules minimum), record the decision as an ADR if you change a default, and
> delete this notice. Nothing here overrides `FRAMEWORK.md` — if they disagree, stop
> and reconcile them (`FRAMEWORK.md` reading rule).

## 1. How to use this file

- Read this file before introducing a new module or a cross-boundary dependency
  (`AGENTS.md`). Review recent `docs/adr/` records before changing an established pattern.
- Decompose by **decision likely to change**, hidden behind stable interfaces
  (Parnas information hiding) — never by flowchart step. Module boundaries should match
  team ownership boundaries (Conway, `FRAMEWORK.md` §1).
- Prefer **deep modules** (small interface, much behaviour behind it) over shallow
  pass-through classes (Ousterhout). Choose the *simple* (unentangled) design, not
  merely the familiar one (Hickey: do not complect state, timing, and identity).

## 2. Boundary rules (template defaults — confirm/replace at instantiation)

1. **Core depends on nothing; adapters depend on core.** Domain logic (bounded contexts
   below) must not import infrastructure (HTTP, DB, queues, vendor SDKs). Infrastructure
   adapters implement core-facing interfaces. This keeps the decision-most-likely-to-change
   part replaceable and testable without the stack.
2. **Cross context only through documented contracts.** A bounded context exposes other
   contexts only the contract in §4 — never direct imports of internals, shared-database
   tables, or shared mutable state. If two contexts need each other cyclically, the
   boundary is wrong: re-draw it, and record the change as an ADR.
3. **Fixed vs. adapter layer** (`FRAMEWORK.md` §6): `.devcontainer/`, `AGENTS.md`, and
   `.github/workflows/` are fixed infrastructure — change them in the template via ADR,
   not by per-repo drift. `mise.toml` stack sections, `hk.pkl` stack steps, and
   `src/`/`tests/` stack code are the per-project adapter.
4. **Acceptance tests are protected** (`FRAMEWORK.md` §9.2): the customer-level
   acceptance/contract suite under `tests/` is human-curated and owned in
   `.github/CODEOWNERS`. Implementation agents do not unilaterally edit the suite
   that judges them; changes go through reviewed PRs.

## 3. Bounded contexts & ubiquitous language

One shared domain vocabulary per context (Evans). Replace the example row; add one
row per context. Terms used in code, issues, and events must match this glossary —
vague domains produce vague (agent-generated) code at machine speed (`FRAMEWORK.md` §9.3).

| Context | Owns (decisions/data) | Ubiquitous-language terms | Must NOT own |
|---|---|---|---|
| _example: Ordering_ | _order lifecycle, pricing_ | _Order, LineItem, Quote_ | _payments, inventory_ |
| _<context>_ | _<decisions likely to change together>_ | _<terms>_ | _<neighbour's decisions>_ |

## 4. Service / module contracts

For each module or context, record: its public interface, inputs/outputs, error model,
and the events it emits (name, key fields, cardinality intent — `FRAMEWORK.md` §10 observability).

| Module/context | Public interface | Emits (events) | Consumes |
|---|---|---|---|
| _<name>_ | _<API / port / function signatures>_ | _<structured events>_ | _<events, flags, config>_ |

Non-obvious contract guarantees (idempotency, ordering, consistency) belong here,
not in tribal knowledge. Contract changes that break consumers require an ADR and a
protected acceptance test (`FRAMEWORK.md` §9.2).

## 5. Dependency & enforcement rules

- No stack command (`pnpm …`, `pytest …`) outside `mise.toml` task definitions (`FRAMEWORK.md` §5.1).
- At instantiation, enforce §2 mechanically: add the slow `architecture` step to
  `hk.pkl` (dependency-cruiser / import-linter / ArchUnit or equivalent) and a
  corresponding `check:arch` task in `mise.toml`; keep it in `--slow`/CI only, never
  on commit (`FRAMEWORK.md` §5.2 — slow-on-commit trains bypassing).
- Cross-module dependencies require reading this file first; boundary changes require
  an ADR (`FRAMEWORK.md` §6) *before* the code change, in a separate structural
  commit from any behaviour change (Beck, `FRAMEWORK.md` §1/§3).

## 6. Feature flags & observability obligations

- Incomplete work ships behind an OpenFeature-compatible flag with a local override
  for tests/previews; flag state is documented on the delivery slice
  (`FRAMEWORK.md` §14). The flag provider is chosen at instantiation
  (`FRAMEWORK.md` §13.5) and recorded as an ADR.
- Every slice ships its instrumentation (`FRAMEWORK.md` §10): structured,
  high-cardinality events on critical paths, an SLO tied to the customer
  outcome, and a green `test:smoke` post-deploy. "Shipped" without this
  evidence is an anti-pattern (`FRAMEWORK.md` §11).

## 7. When an ADR is required

Boundary/context change · fixed-layer change · flag removal · stack or provider
choice · deliberate debt (must name its repayment plan, `FRAMEWORK.md` §1 Fowler
quadrant) · any trade-off in `FRAMEWORK.md` §12 being revisited.
See `docs/adr/README.md`.
