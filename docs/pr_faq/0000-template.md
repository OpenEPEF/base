# PR/FAQ NNNN: <bet name>

> One page. Press release in customer language first; FAQ attacks it. Link the pitch
> issue, OST outcome, and probe evidence — do not duplicate them here.
> Pitch issue: <link> · OST outcome: <link> · Appetite: Small Batch ≤2w | Big Bet 6w

## Press release (future, written as if shipped)

**Headline:** <customer-facing benefit in one sentence>

<Six-line story: intro date/city · the customer's problem today · how this changes
their workflow · a named customer's reaction in their own words · how it works in
one breath · closing benefit. If this reads as internal tooling — stop and rework.>

> "<Customer quote: the progress they sought, in JTBD language — not a feature request.>"

## FAQ

### Customer

- **Why would a customer care / switch?** <evidence, not adjectives>
- **What happens today without this?** <current workaround and its cost>
- **What could customers hate or misunderstand?** <abuse, confusion, migration>

### Internal / operational

- **How does it interact with existing systems, teams, boundaries?** <cite docs/architecture.md contexts/contracts; any ADR needed?>
- **What feature flag, rollout, and rollback?** <flag name/state; revert-the-squash-commit rollback; see [Git & GitHub Rules](../../FRAMEWORK.md#7-git--github-operating-rules-trunk-based-development) and [Definition of Done](../../FRAMEWORK.md#14-definitions-of-done)>
- **Build, buy, or consume? (Wardley — see [Build-vs-Buy & Strategy](../../FRAMEWORK.md#4-build-vs-buy-and-strategy-discipline))** <Genesis/Custom differentiator = build; Product = buy/configure; Commodity/Utility = consume>

### Viability & risk

- **Legal/economics/security/privacy exposure?** <review owner + outcome, or explicit acceptance>
- **What does success cost to run?** <unit economics at target volume>

## Four-risks evidence (Cagan; see [Stage 2 — Shaping](../../FRAMEWORK.md#stage-2--product-definition--risk-filtering-shaping))

| Risk | Cheapest falsifying probe | Evidence (link) | Verdict |
|---|---|---|---|
| Value | fake-door / landing probe | | evidenced \| accepted-with-rationale |
| Usability | prototype test | | |
| Feasibility | spike / timebox | | |
| Viability | legal·economics·security review | | |

_Assumption-test issues: <links to `.github/ISSUE_TEMPLATE/02-assumption-test.yml` probes>_

## Strategy kernel ([Build-vs-Buy & Strategy](../../FRAMEWORK.md#4-build-vs-buy-and-strategy-discipline); one page or it isn't strategy)

- **Diagnosis:** <honest constraint>
- **Guiding policies:** <trade-off rules applied, e.g. appetite over estimate, flag over branch>
- **Coherent actions:** <next funded step>

## Decision & measurement

- **Appetite:** ≤2w / 6w · **Target outcome KPI:** <metric, baseline → target, by when>
- **Decision:** approved \| killed \| deferred · **Deciders/date:** <trio>
- **Kill criteria:** <evidence that stops this bet mid-appetite>
- _Post-ship (fill at `measure`; see [Definition of Done](../../FRAMEWORK.md#14-definitions-of-done)): actual KPI vs. prediction · DORA signals · learnings written to OST · flags removed (ADR) or retained · debt taken/repaid_
