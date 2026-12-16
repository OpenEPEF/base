# Architecture Decision Records (short Markdown)

ADRs record **boundaries and irreversible (expensive-to-reverse) decisions**
(`FRAMEWORK.md` reading rule). They are short, immutable once accepted, and read
*before* changing an established pattern (`AGENTS.md`).

## When an ADR is required

- Module/bounded-context boundary changes, or a new cross-context contract
- Changing the fixed infrastructure (`.devcontainer/`, `AGENTS.md`, workflows) — [System of Record](../../FRAMEWORK.md#6-repository-as-system-of-record)
- Choosing/replacing a stack, runtime, flag, preview, or deploy provider
- Removing a feature flag ([System of Record](../../FRAMEWORK.md#6-repository-as-system-of-record)) — removal PRs must link the ADR
- Taking **deliberate debt**: only Prudent & Deliberate debt is strategy, and it
  needs a written repayment plan (Fowler, [First Principles](../../FRAMEWORK.md#1-first-principles-canon--operational-consequence)). Reckless/inadvertent debt gets fixed, not recorded as strategy
- Revisiting any explicit trade-off in [Trade-Offs](../../FRAMEWORK.md#12-trade-offs-cove-accepts-explicitly) — by ADR, with evidence, never by drift

Routine implementation choices that are cheap to reverse do **not** need an ADR.

## Process

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-<slug>.md` (next free number, e.g. `0001-choose-flag-provider.md`).
2. Fill it in *before or with* the change; structural ADRs land separately from
   behaviour changes (Beck: never mix tidying with features — see [First Principles](../../FRAMEWORK.md#1-first-principles-canon--operational-consequence)).
3. Trio reviews; on acceptance set status `Accepted`, link the ADR from the
   pitch/PR that implements it, and update `docs/architecture.md` if boundaries moved.
4. Never edit an accepted ADR's decision section. To reverse it, write a new ADR
   that supersedes it and update both statuses.

## Index

| # | Title | Status |
|---|---|---|
| 0000 | [(template — not a decision)](0000-template.md) | — |

_Add accepted ADRs above as they land; this table is the only index._
