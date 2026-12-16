# Empirical Product Engineering eXperience (EPEX)

Empirical Product Engineering eXperience (EPEX) is a Continuous Outcome & Value Engineering (COVE) framework.
This repository defines the outline and layout for starting a new project.

Tech-agnostic base template designed to act as a common interface across any repository (Node, Python, Go, Rust, polyglot, etc.).
The core design principle is simple:

- **Fixed Infrastructure** (rarely touched per project): `.devcontainer/devcontainer.json`, `AGENTS.md`, and `.github/workflows/`.
- **Project Adapter Layer** (where teams plug in their stack): `mise.toml` and `hk.pkl`.
- Every repo built from this base exposes the exact same command contract (`bootstrap`, `check`, `check:full`, `fix`, `test`, `test:watch`, `test:acceptance`, `build`, `deploy:preview`, `deploy:prod`, `test:smoke`), so humans, AI agents, devcontainers, and CI never need to know which language or package manager sits underneath.

## Opinionated choices

- **`mise` + `hk` are the only interface.** Tool versions are pinned in `mise.toml`; quality gates live in `hk.pkl`. Stack commands (e.g. `pnpm …`, `pytest …`) belong inside `mise.toml` task definitions — never in docs, CI, or agent instructions (`FRAMEWORK.md` §5).
- **Trunk-Based Development.** `main` is the single always-deployable trunk; branches live <1–2 days and merge by squash-only (one PR = one atomic, revertible commit). `spike/*`/`discovery/*` branches never merge to `main` — they produce evidence that is re-implemented cleanly (§7).
- **Incomplete work hides behind feature flags** (OpenFeature-compatible provider chosen at instantiation), never behind long-lived branches. Removing a flag requires a PR linked to an ADR (§6).
- **Appetite over estimates.** Bets are funded by fixed time — Small Batch ≤2 weeks or Big Bet 6 weeks — with scope shaped to fit, followed by Cooldown (§3 Stage 2, §8). No story-point/velocity reporting.
- **Tests are the human–AI contract, and must not be self-issued.** Customer-level acceptance/contract tests are protected and human-curated; they run as the CI gate (`test:acceptance`) (§9.2).
- **Check vs. fix separation.** `check`/`check:full` are read-only evidence; `fix` is a deliberate local mutation. CI never auto-fixes (§5.2).
- **Progressive disclosure.** `FRAMEWORK.md` says *why* and *in what order*; `AGENTS.md` (kept short) says *how, in this repo, right now*; `docs/` holds boundaries, ADRs, PR/FAQs, and runbooks. Tool-specific rule files that duplicate `AGENTS.md` are prohibited (§6).

## Instantiating this template

This repo is COVE's reference implementation, not yet a "COVE-running" project. The fail-fast `test`/`build`/`deploy:*` tasks in `mise.toml` are intentional guardrails until a downstream repo defines its adapter (§5.1). Before calling an instantiated repo COVE-running, every item in [`docs/instantiation-checklist.md`](docs/instantiation-checklist.md) (Gate 0, `FRAMEWORK.md` §13) must pass with evidence.

## Documentation map

| Path | Purpose |
|---|---|
| `FRAMEWORK.md` | COVE doctrine: principles, workflow state machine, rules, Definition of Done (§3, §13, §14) |
| `AGENTS.md` | Short, binding instructions for humans and agents in *this* repo |
| `docs/architecture.md` | Module boundaries, bounded contexts, service contracts |
| `docs/adr/` | Short Architecture Decision Records (+ process/template) |
| `docs/pr_faq/` | Approved 1-page PR/FAQs for major bets (+ template) |
| `docs/discovery/opportunity-solution-tree.md` | OST template: outcome → opportunities → solutions → tests |
| `docs/workflow.md` | Board fields/statuses/WIP limits; COVE state machine extraction |
| `docs/instantiation-checklist.md` | Gate 0 checklist for instantiating this template |
| `.github/ISSUE_TEMPLATE/` | Pitch/PR-FAQ, assumption-test, and delivery-slice forms (§3) |
