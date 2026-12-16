# Opportunity Solution Tree (OST) — template

> Teresa Torres's OST ([Stage 1 — Discover](../../FRAMEWORK.md#stage-1--problem-finding--opportunity-discovery)): one measurable **outcome** →
> **opportunities/pains** → candidate **solutions** → **assumption tests** → evidence.
> This file is the default OST location; if your team keeps the OST in an external
> tool instead, replace this file with a one-line pointer to it and record the
> decision (never keep two OSTs — drift is a COVE defect).
> Delete the italic example rows once your first real outcome is entered.

## How to maintain it

- **Weekly** discovery: JTBD interviews about progress sought and workflow friction —
  not feature requests. Add opportunities as interview evidence arrives; solutions
  are hypotheses, tested cheapest-first (`02-assumption-test` issues).
- **Stage 1 exit:** a sharp, evidenced problem statement + named target outcome KPI +
  evidence links recorded here and on the pitch issue. No solution selection before that.
- **Killed branches stay visible**, with the rationale and date ([End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow)) — a killed
  opportunity with recorded evidence is a successful discovery outcome, not waste.
- **At `measure`:** record actual KPI vs. prediction against the outcome; missed
  outcomes feed evidence back to `discover` ([End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow)) and reshape this tree.

## Tree

### Outcome: _<one measurable metric — the only outcome that counts for this bet area>_

_Example: "Weekly activated new teams 480 → 720 within Q3" — replace with your real
outcome, baseline, target, and horizon. Every pitch links to exactly one outcome here._

| Opportunity / pain (evidence-linked) | Candidate solutions | Assumption tests | Evidence / verdict |
|---|---|---|---|
| _"I can't tell if setup worked" — 4/5 interviews, #links_ | _Setup checklist; guided first-run wizard; sample workspace_ | _Fake-door wizard (#n, Value)_ | _12% click-through vs 30% rule → reshape: interview #n_ |
| _<opportunity>_ | _<solution hypotheses>_ | _<02-assumption-test links>_ | _<verdict + date>_ |

## Killed / deferred (rationale required; see [End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow))

| Opportunity or solution | Why killed/deferred | Evidence | Date / by |
|---|---|---|---|
| _<example: gamified onboarding badges>_ | _No interview cited badges as progress; probe #n flat_ | _#n_ | _YYYY-MM-DD, trio_ |

## Learnings log (per bet; see [Definition of Done](../../FRAMEWORK.md#14-definitions-of-done))

| Bet (pitch/PR-FAQ) | Predicted KPI | Actual KPI | Learning fed back into tree |
|---|---|---|---|
| _<name>_ | _<target>_ | _<measured after measure>_ | _<which opportunity/solution changed>_ |
