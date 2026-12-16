# Flow governance: board runbook & COVE state machine

> **Canonical source is [End-to-End Workflow](../FRAMEWORK.md#3-end-to-end-workflow).** This file is the operational extraction
> for configuring the board. If the two disagree, `FRAMEWORK.md` wins and this file
> is wrong (drift between them is itself a COVE defect, [FRAMEWORK.md reading rule](../FRAMEWORK.md#continuous-outcome--value-engineering-cove-framework)) — fix this
> file, don't reinterpret the framework.

## Board fields (GitHub Projects v2 or equivalent; see [Flow Governance](../FRAMEWORK.md#8-flow-governance--cadence))

Perpetual dual-track board. Recommended fields:

| Field | Type | Values / notes |
|---|---|---|
| `Track` | Single-select | `Discovery` · `Delivery` · `Cooldown` |
| COVE status | Single-select (or Status) | Board statuses in the mapping table below |
| `Appetite` | Single-select | `Small Batch ≤2w` · `Big Bet 6w` · `—` |
| `Outcome KPI` | Text/number | The Stage-1 target metric + baseline→target; set on the pitch (`01-pitch-prfaq.yml`) |
| Pitch / OST | URL/link | Outcome candidate on the OST; PR/FAQ link for major bets |

WIP limits are enforced visually and socially: **finish before starting**
(default ≈1–2 active items per 2 engineers, [Stage 3 — Execution](../FRAMEWORK.md#stage-3--lean-execution--engineering-discipline)). GitHub Projects cannot
hard-enforce WIP limits natively — the trio enforces them; a red WIP column is a
diagnosed constraint to act on ([Operating Model](../FRAMEWORK.md#2-operating-model-who-owns-value)), not a reporting problem to hide.
No velocity/story-point fields: COVE replaces estimation theatre with appetite +
outcome evidence ([Flow Governance](../FRAMEWORK.md#8-flow-governance--cadence)).

## State → board status mapping ([End-to-End Workflow](../FRAMEWORK.md#3-end-to-end-workflow))

| COVE state | Board status | Track |
|---|---|---|
| `intake` | Inbox | Discovery |
| `discover` | Shaping / De-risking | Discovery |
| `shape` | Ready | Discovery |
| `build` | In Progress (WIP limit) | Delivery |
| `preview` | In Review / Preview | Delivery |
| `ship` | Shipped & Measuring | Delivery |
| `measure` | Shipped & Measuring | Delivery |
| `next_bet` | Inbox | Discovery |
| `killed` | — (terminal; rationale on OST/issue) | — |

## Machine-readable state machine (extracted from [End-to-End Workflow](../FRAMEWORK.md#3-end-to-end-workflow))

Use this verbatim to configure Project automations, issue-form validation, and CI
gates. `guard_type: human` = Product Trio decision recorded on the issue;
`automated` = CI/`mise` gate; `hybrid` = human decision on automated evidence.

```yaml
workflow: cove-bet-lifecycle
initial_state: intake
terminal_states: [next_bet, killed]   # next_bet loops to intake for the following bet

states:
  intake:   { board_status: "Inbox",                    track: discovery }
  discover: { board_status: "Shaping / De-risking",     track: discovery }
  shape:    { board_status: "Ready",                   track: discovery }
  build:    { board_status: "In Progress (WIP limit)",  track: delivery }
  preview:  { board_status: "In Review / Preview",      track: delivery }
  ship:     { board_status: "Shipped & Measuring",      track: delivery }
  measure:  { board_status: "Shipped & Measuring",      track: delivery }
  next_bet: { board_status: "Inbox",                    track: discovery }
  killed:   { board_status: null,                       track: null }

transitions:
  - { from: intake,   to: discover, guard: "outcome candidate linked on OST", guard_type: human }
  - { from: discover, to: shape,    guard: "problem statement + target KPI + evidence links recorded", guard_type: human }
  - { from: discover, to: discover, guard: "evidence insufficient", on_fail: iterate }
  - { from: discover, to: killed,   guard: "problem not worth solving", guard_type: human }
  - { from: shape,    to: build,    guard: "PR/FAQ + appetite set + four risks evidenced/accepted", guard_type: hybrid }
  - { from: shape,    to: shape,    guard: "risk unacceptable within appetite", on_fail: reshape_scope }
  - { from: shape,    to: killed,   guard: "bet not fundable within appetite", guard_type: human }
  - { from: build,    to: preview,  guard: "slice merged behind feature flag; deterministic tests present", guard_type: automated }
  - { from: preview,  to: ship,     guard: "trio preview passed AND check:full + test green", guard_type: hybrid }
  - { from: preview,  to: build,    guard: "review or CI gate failed", on_fail: fix_slice }
  - { from: ship,     to: measure,  guard: "deployed to production Environment AND test:smoke green", guard_type: automated }
  - { from: ship,     to: build,    guard: "deploy/smoke failed", on_fail: revert_slice }
  - { from: measure,  to: next_bet, guard: "outcome KPI moved as predicted; DORA + outcome logged; OST updated", guard_type: hybrid }
  - { from: measure,  to: discover, guard: "outcome missed", on_fail: feed_evidence_to_ost }
  - { from: next_bet, to: intake,   guard: "learnings recorded; new outcome candidate selected", guard_type: human }
```

## Cadence & escalation ([Flow Governance](../FRAMEWORK.md#8-flow-governance--cadence))

- **Weekly:** discovery interviews/probes; OST updated from evidence, not opinion.
- **Per appetite cycle:** shaping sessions are trio-complete; cycle ends with
  Cooldown (debt, bugs, architectural tidyings — structural work separated from behaviour).
- **Appetite exhausted →** stop / reshape / re-bet by explicit decision. Never silently extend.
- **Four risks unresolved →** no delivery build. **Boundary/flag-removal →** ADR first.
- **Ambiguous requirements →** surface assumptions before coding (`AGENTS.md`).
- **Never** add people mid-bet to "catch up" (Brooks's Law) — re-shape scope instead.
- "No" early is cheap, "no" late is waste — `killed` is a first-class outcome, recorded on the OST ([End-to-End Workflow](../FRAMEWORK.md#3-end-to-end-workflow)).

## Forge settings this board depends on (verify, don't assume — [Forge Settings](../FRAMEWORK.md#134-forge-settings-outside-repo--verify-dont-assume))

Status mapping only works if `main` is protected per [Git & GitHub Rules](../FRAMEWORK.md#7-git--github-operating-rules-trunk-based-development) (PR required,
status checks incl. `test:acceptance`, squash-only linear history), head branches
auto-delete, and deploys land in the named `production` Environment (the DORA anchor,
[Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability)). Merge Queue is optional until volume warrants it ([Merge Queue](../FRAMEWORK.md#73-merge-queue-once-merge-volume-warrants-it)). Record verification
evidence in `docs/instantiation-checklist.md`.
