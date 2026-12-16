<!--
COVE PR checklist (FRAMEWORK.md §7, §14). One PR = one atomic, revertible slice:
squash-merged, short-lived branch, incomplete work behind a feature flag.
Structural tidying and behaviour change never mix in one PR (§1, Beck).
Delete sections that genuinely do not apply — and say why.
-->

## Links to evidence

- Pitch / PR-FAQ: <!-- 01-pitch-prfaq issue + docs/pr_faq/ link -->
- Assumption tests: <!-- 02-assumption-test issues + verdicts -->
- Delivery slice issue: <!-- 03-delivery-slice issue -->
- OST outcome / KPI: <!-- outcome node + target KPI this slice moves -->

## Preview (Product Trio Value + Usability review)

- Preview URL: <!-- ephemeral URL from `mise run deploy:preview` (§7.5) -->
- [ ] Trio reviewed the preview for Value and Usability (not just code)

## Feature flag

- Flag: <!-- name + production state (off/on/%) -->
- [ ] Flag state documented; local override used for tests/previews
- [ ] N/A — complete, immediately visible behaviour (justification:)

## Verification gates

- [ ] `mise run check:full && mise run test` green (paste output or link CI)
- [ ] `mise run test:acceptance` green — protected suite unchanged, or changed via human-reviewed PR (§9.2)
- [ ] Deterministic tests added for every behaviour change (no new flakes/sleeps)

## Rollback

<!-- Default: revert this PR's single squash commit; roll back via flag/deploy (§3 Stage 4).
     Note any exception (data migration, external side-effect) and the incident link if used. -->

## Boundaries & ADRs

- [ ] No boundary/contract change, OR `docs/architecture.md` + ADR updated in this PR (§6)
- [ ] No flag bypass/removal, OR removal PR linked to its ADR (§6)

## Observability & outcome

<!-- Structured events emitted, SLO touched, `test:smoke` expectation, KPI movement to watch (§10). -->
