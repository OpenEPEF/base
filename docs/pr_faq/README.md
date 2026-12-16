# Approved PR/FAQs for major bets

Working Backwards PR/FAQs (Amazon practice, [Stage 2 — Shaping](../../FRAMEWORK.md#stage-2--product-definition--risk-filtering-shaping)) for **major
bets**: anything funded as a Big Bet (6-week appetite), crossing a bounded-context
boundary, or introducing a new capability/cost centre. Small Batches (≤2 weeks)
inside an already-approved bet do not need a new PR/FAQ.

## Process

1. During Stage 2 (shaping), copy [`0000-template.md`](0000-template.md) to
   `NNNN-<slug>.md` (next free number) in this directory. Keep it to **one page**:
   if the press release cannot say why a customer cares, rework or kill the bet.
2. The Product Trio (PM, Designer, Tech Lead — shaping is never PM-only, [Stage 2 — Shaping](../../FRAMEWORK.md#stage-2--product-definition--risk-filtering-shaping)) drafts
   it together, runs the four-risks probes, and records the appetite and target
   outcome KPI (which must match the pitch issue and the OST outcome).
3. **Approved** = trio accepts it and links it from the pitch issue
   (`.github/ISSUE_TEMPLATE/01-pitch-prfaq.yml`). Only then may the bet move
   `shape → build` ([End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow)). Unapproved drafts stay here but are not
   delivery authorisation.
4. At `measure`, write the actual outcome back into the PR/FAQ ([End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow), [Definition of Done](../../FRAMEWORK.md#14-definitions-of-done)):
   KPI vs. prediction, what was learned, flags removed or retained, debt taken.

## Index

| # | Bet | Appetite | Status (draft/approved/killed/measured) |
|---|---|---|---|
| 0000 | [(template — not a bet)](0000-template.md) | — | — |

_One row per filed PR/FAQ; kill decisions are recorded here and on the OST ([End-to-End Workflow](../../FRAMEWORK.md#3-end-to-end-workflow))._
