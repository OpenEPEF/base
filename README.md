# Empirical Product Engineering eXperience (EPEX)

Empirical Product Engineering eXperience (EPEX) is a Continuous Outcome & Value Engineering (COVE) framework.
This repository defines the outline and layout for starting a new project.

Tech-agnostic base template designed to act as a common interface across any repository (Node, Python, Go, Rust, polyglot, etc.).
The core design principle is simple:

- **Fixed Infrastructure** (rarely touched per project): `.devcontainer/devcontainer.json`, `AGENTS.md`, and `.github/workflows/`.
- **Project Adapter Layer** (where teams plug in their stack): `mise.toml` and `hk.pkl`.
- Every repo built from this base exposes the exact same command contract (`bootstrap`, `check`, `check:full`, `fix`, `test`, `test:watch`, `test:acceptance`, `build`, `deploy:preview`, `deploy:prod`, `test:smoke`), so humans, AI agents, devcontainers, and CI never need to know which language or package manager sits underneath.

## Opinionated choices

- **`mise` + `hk` are the only interface.** Tool versions are pinned in `mise.toml`; quality gates live in `hk.pkl`. Stack commands (e.g. `pnpm …`, `pytest …`) belong inside `mise.toml` task definitions — never in docs, CI, or agent instructions ([Automation Substrate](FRAMEWORK.md#5-the-automation-substrate-mise--hk-why-they-fit-cove)).
- **Trunk-Based Development.** `main` is the single always-deployable trunk; branches live <1–2 days and merge by squash-only (one PR = one atomic, revertible commit). `spike/*`/`discovery/*` branches never merge to `main` — they produce evidence that is re-implemented cleanly ([Git & GitHub Rules](FRAMEWORK.md#7-git--github-operating-rules-trunk-based-development)).
- **Incomplete work hides behind feature flags** (OpenFeature-compatible provider chosen at instantiation), never behind long-lived branches. Removing a flag requires a PR linked to an ADR ([System of Record](FRAMEWORK.md#6-repository-as-system-of-record)).
- **Appetite over estimates.** Bets are funded by fixed time — Small Batch ≤2 weeks or Big Bet 6 weeks — with scope shaped to fit, followed by Cooldown ([Stage 2 — Shaping](FRAMEWORK.md#stage-2--product-definition--risk-filtering-shaping), [Flow Governance](FRAMEWORK.md#8-flow-governance--cadence)). No story-point/velocity reporting.
- **Tests are the human–AI contract, and must not be self-issued.** Customer-level acceptance/contract tests are protected and human-curated; they run as the CI gate (`test:acceptance`) ([AI Test Contract](FRAMEWORK.md#92-tests-are-the-humanai-contract--and-must-not-be-self-issued)).
- **Check vs. fix separation.** `check`/`check:full` are read-only evidence; `fix` is a deliberate local mutation. CI never auto-fixes ([hk gates](FRAMEWORK.md#52-hk--quality-gates-as-code-in-two-profiles)).
- **Progressive disclosure.** `FRAMEWORK.md` says *why* and *in what order*; `AGENTS.md` (kept short) says *how, in this repo, right now*; `docs/` holds boundaries, ADRs, PR/FAQs, and runbooks. Tool-specific rule files that duplicate `AGENTS.md` are prohibited ([System of Record](FRAMEWORK.md#6-repository-as-system-of-record)).

## Instantiating this template

This repo is COVE's reference implementation, not yet a "COVE-running" project. The fail-fast `test`/`build`/`deploy:*` tasks in `mise.toml` are intentional guardrails until a downstream repo defines its adapter ([mise contract](FRAMEWORK.md#51-mise--the-task--toolchain-contract)). Before calling an instantiated repo COVE-running, every item in [`docs/instantiation-checklist.md`](docs/instantiation-checklist.md) (Gate 0: [Instantiation](FRAMEWORK.md#13-instantiation-checklist-from-template-to-serious-development-work)) must pass with evidence.

## Documentation map

| Path | Purpose |
|---|---|
| `FRAMEWORK.md` | COVE doctrine: principles, workflow state machine, rules, Definition of Done ([End-to-End Workflow](FRAMEWORK.md#3-end-to-end-workflow), [Instantiation](FRAMEWORK.md#13-instantiation-checklist-from-template-to-serious-development-work), [Definition of Done](FRAMEWORK.md#14-definitions-of-done)) |
| `AGENTS.md` | Short, binding instructions for humans and agents in *this* repo |
| `docs/architecture.md` | Module boundaries, bounded contexts, service contracts |
| `docs/adr/` | Short Architecture Decision Records (+ process/template) |
| `docs/pr_faq/` | Approved 1-page PR/FAQs for major bets (+ template) |
| `docs/discovery/opportunity-solution-tree.md` | OST template: outcome → opportunities → solutions → tests |
| `docs/workflow.md` | Board fields/statuses/WIP limits; COVE state machine extraction |
| `docs/instantiation-checklist.md` | Gate 0 checklist for instantiating this template |
| `.github/ISSUE_TEMPLATE/` | Pitch/PR-FAQ, assumption-test, and delivery-slice forms ([End-to-End Workflow](FRAMEWORK.md#3-end-to-end-workflow)) |
