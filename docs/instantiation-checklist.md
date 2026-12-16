# Instantiation checklist — Gate 0 ([Instantiation](../FRAMEWORK.md#13-instantiation-checklist-from-template-to-serious-development-work))

> For the repo **instantiated from** this template. A repo may not be called
> "COVE-running" until every item below passes **with evidence linked** — not assumed.
> This template repo ships sections B and C complete; sections A, D, E, and F are downstream
> obligations (the `mise.toml` fail-fast stubs are intentional guardrails until section A (“Adapter”) is defined).
> Work through the sections in order; record evidence (command output, CI run,
> `gh api` excerpt, or link) against the item in your tracker.

## A. Adapter — stack wired into the fixed verbs ([Adapter](../FRAMEWORK.md#131-adapter), [Automation Substrate](../FRAMEWORK.md#5-the-automation-substrate-mise--hk-why-they-fit-cove))

- [ ] Stack tools pinned in `mise.toml [tools]`; env directives (`.env` files, paths) configured
- [ ] Real `bootstrap` (idempotent dependency install) defined
- [ ] Real `test` and `test:watch` defined (deterministic; no fail-fast stub remains on the delivery path)
- [ ] `test:acceptance` defined as the **distinct, protected** acceptance/contract suite — not an alias of `test` ([AI Test Contract](../FRAMEWORK.md#92-tests-are-the-humanai-contract--and-must-not-be-self-issued))
- [ ] Real `build` defined
- [ ] Stack steps in `hk.pkl`: fast formatters/linters (<2s on commit) + slow (`--slow`/CI) typecheck and architecture step ([hk gates](../FRAMEWORK.md#52-hk--quality-gates-as-code-in-two-profiles))
- [ ] `check:arch` task exists if the `hk.pkl` architecture step calls it
- **Evidence:** `mise install && mise run bootstrap && mise run check:full && mise run test && mise run test:acceptance && mise run build` all green, locally and in CI · Link:

## B. Naming reconciliation ([Naming](../FRAMEWORK.md#132-naming-reconciliation))

- [ ] Production task is `deploy:prod` everywhere: `mise.toml` (canonical), `.github/workflows/cd-production.yml`, docs
- [ ] `deploy:preview` and `test:smoke` task names match `preview.yml`/`cd-production.yml` exactly
- **Evidence:** `grep -rn "deploy:" mise.toml .github/workflows/` shows one consistent naming · Link:

## C. Boundaries & templates ([Boundaries](../FRAMEWORK.md#133-boundaries), [System of Record](../FRAMEWORK.md#6-repository-as-system-of-record))

- [ ] `docs/architecture.md`: 2–4 project module-boundary rules (template defaults in [architecture.md section 2](../architecture.md#2-boundary-rules-template-defaults--confirmreplace-at-instantiation) confirmed or replaced; changes via ADR)
- [ ] `AGENTS.md` TODO resolved with this project's rules; `AGENTS.md` still short, details by link
- [ ] `docs/adr/` process in use (first real ADR filed, numbered, indexed)
- [ ] Issue templates tailored beyond the generic forms (labels, teams, OST location)
- [ ] `README.md` opinionated choices tailored to this project's actual choices
- **Evidence:** links to architecture rules + first ADR · Link:

## D. Forge settings — outside the repo, verify don't assume ([Forge Settings](../FRAMEWORK.md#134-forge-settings-outside-repo--verify-dont-assume), [Git & GitHub Rules](../FRAMEWORK.md#7-git--github-operating-rules-trunk-based-development))

- [ ] `main` ruleset: require PR, require status checks (up-to-date), linear history, squash-merge only; block force-push/deletion
- [ ] Auto-delete head branches enabled
- [ ] Merge Queue enabled **only if** merge volume warrants it ([Merge Queue](../FRAMEWORK.md#73-merge-queue-once-merge-volume-warrants-it)) — decision recorded
- [ ] `production` Environment exists (never cancel in-flight deploy); `preview.yml` publishes the preview URL output
- [ ] CODEOWNERS replaced with real accountable owners (template placeholders removed); required-review setting matches [Merge Queue](../FRAMEWORK.md#73-merge-queue-once-merge-volume-warrants-it) intent
- [ ] Dependabot enabled and ecosystems match the chosen stack (template ships `github-actions` only)
- [ ] Projects v2 board configured per `docs/workflow.md` (`Track`, statuses, `Appetite`, `Outcome KPI`, WIP limits)
- **Evidence:** `gh api` excerpts / settings links (redact secrets) · Link:

## E. Product wiring ([Product Wiring](../FRAMEWORK.md#135-product-wiring), [AI Guardrails](../FRAMEWORK.md#9-ai-assisted-development-guardrails-20252026-adaptation)–[Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability))

- [ ] Product Trio named (PM, Designer, Tech Lead) and stream-aligned team identified ([Operating Model](../FRAMEWORK.md#2-operating-model-who-owns-value))
- [ ] Outcome KPI + OST location named (default: `docs/discovery/opportunity-solution-tree.md`)
- [ ] Feature-flag provider chosen (OpenFeature-compatible) + local override for tests/previews; decision as ADR
- [ ] Preview provider wired (`deploy:preview` produces a real ephemeral URL)
- [ ] SLO/dashboard for the first critical path; structured high-cardinality events spec'd ([Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability))
- [ ] DORA derivation agreed: frequency/lead-time from `production` Environment deployments; failure/recovery/rework from incident records linked by SHA ([Measurement](../FRAMEWORK.md#10-measurement-delivery-health-outcomes-observability))
- **Evidence:** ADR + dashboard/SLO links · Link:

## F. First bet ([First Bet](../FRAMEWORK.md#136-first-bet), [Definition of Done](../FRAMEWORK.md#14-definitions-of-done))

- [ ] One pitch/PR-FAQ taken through Stages 1–2 (JTBD evidence, four-risks probes, appetite) **before** any delivery slice is marked Ready
- [ ] One flagged vertical slice shipped through `build → preview → ship → measure`
- [ ] Per-bet DoD recorded: KPI vs. OST prediction, DORA signals, learnings written to OST/PR-FAQ, flags removed (ADR) or explicitly retained, deliberate debt repaid or planned ([Definition of Done](../FRAMEWORK.md#14-definitions-of-done))
- **Evidence:** pitch/PR-FAQ + slice PR + measure notes · Link:

---

**Gate 0 verdict:** ☐ Pass (all sections evidenced) · ☐ Not yet — remaining: ___
Signed: <trio> · Date: ___ · (Re-verify after any fixed-layer change; drift is a defect.)
