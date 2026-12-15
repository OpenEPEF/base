# Instantiation checklist — Gate 0 (`FRAMEWORK.md` §13)

> For the repo **instantiated from** this template. A repo may not be called
> "CVE-running" until every item below passes **with evidence linked** — not assumed.
> This template repo ships §C complete and §B done; §A, §D, §E, §F are downstream
> obligations (the `mise.toml` fail-fast stubs are intentional guardrails until §A).
> Work through the sections in order; record evidence (command output, CI run,
> `gh api` excerpt, link) in the right-hand column style of your tracker.

## A. Adapter — stack wired into the fixed verbs (§13.1, §5)

- [ ] Stack tools pinned in `mise.toml [tools]`; env directives (`.env` files, paths) configured
- [ ] Real `bootstrap` (idempotent dependency install) defined
- [ ] Real `test` and `test:watch` defined (deterministic; no fail-fast stub remains on the delivery path)
- [ ] `test:acceptance` defined as the **distinct, protected** acceptance/contract suite — not an alias of `test` (§9.2)
- [ ] Real `build` defined
- [ ] Stack steps in `hk.pkl`: fast formatters/linters (<2s on commit) + slow (`--slow`/CI) typecheck and architecture step (§5.2)
- [ ] `check:arch` task exists if the `hk.pkl` architecture step calls it
- **Evidence:** `mise install && mise run bootstrap && mise run check:full && mise run test && mise run test:acceptance && mise run build` all green, locally and in CI · Link:

## B. Naming reconciliation (§13.2)

- [ ] Production task is `deploy:prod` everywhere: `mise.toml` (canonical), `.github/workflows/cd-production.yml`, docs
- [ ] `deploy:preview` and `test:smoke` task names match `preview.yml`/`cd-production.yml` exactly
- **Evidence:** `grep -rn "deploy:" mise.toml .github/workflows/` shows one consistent naming · Link:

## C. Boundaries & templates (§13.3, §6)

- [ ] `docs/architecture.md`: 2–4 project module-boundary rules (template defaults in §2 confirmed or replaced; changes via ADR)
- [ ] `AGENTS.md` TODO resolved with this project's rules; `AGENTS.md` still short, details by link
- [ ] `docs/adr/` process in use (first real ADR filed, numbered, indexed)
- [ ] Issue templates tailored beyond the generic forms (labels, teams, OST location)
- [ ] `README.md` opinionated choices tailored to this project's actual choices
- **Evidence:** links to architecture rules + first ADR · Link:

## D. Forge settings — outside the repo, verify don't assume (§13.4, §7)

- [ ] `main` ruleset: require PR, require status checks (up-to-date), linear history, squash-merge only; block force-push/deletion
- [ ] Auto-delete head branches enabled
- [ ] Merge Queue enabled **only if** merge volume warrants it (§7.3) — decision recorded
- [ ] `production` Environment exists (never cancel in-flight deploy); `preview.yml` publishes the preview URL output
- [ ] CODEOWNERS replaced with real accountable owners (template placeholders removed); required-review setting matches §7.3 intent
- [ ] Dependabot enabled and ecosystems match the chosen stack (template ships `github-actions` only)
- [ ] Projects v2 board configured per `docs/workflow.md` (`Track`, statuses, `Appetite`, `Outcome KPI`, WIP limits)
- **Evidence:** `gh api` excerpts / settings links (redact secrets) · Link:

## E. Product wiring (§13.5, §9–§10)

- [ ] Product Trio named (PM, Designer, Tech Lead) and stream-aligned team identified (§2)
- [ ] Outcome KPI + OST location named (default: `docs/discovery/opportunity-solution-tree.md`)
- [ ] Feature-flag provider chosen (OpenFeature-compatible) + local override for tests/previews; decision as ADR
- [ ] Preview provider wired (`deploy:preview` produces a real ephemeral URL)
- [ ] SLO/dashboard for the first critical path; structured high-cardinality events spec'd (§10)
- [ ] DORA derivation agreed: frequency/lead-time from `production` Environment deployments; failure/recovery/rework from incident records linked by SHA (§10)
- **Evidence:** ADR + dashboard/SLO links · Link:

## F. First bet (§13.6, §14)

- [ ] One pitch/PR-FAQ taken through Stages 1–2 (JTBD evidence, four-risks probes, appetite) **before** any delivery slice is marked Ready
- [ ] One flagged vertical slice shipped through `build → preview → ship → measure`
- [ ] Per-bet DoD recorded: KPI vs. OST prediction, DORA signals, learnings written to OST/PR-FAQ, flags removed (ADR) or explicitly retained, deliberate debt repaid or planned (§14)
- **Evidence:** pitch/PR-FAQ + slice PR + measure notes · Link:

---

**Gate 0 verdict:** ☐ Pass (all sections evidenced) · ☐ Not yet — remaining: ___
Signed: <trio> · Date: ___ · (Re-verify after any fixed-layer change; drift is a defect.)
