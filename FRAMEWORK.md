# Continuous Outcome & Value Engineering (COVE) Framework

**Status:** Normative for every repository instantiated from this base template.
**Reading rule:** `FRAMEWORK.md` says *why* and *in what order*; `AGENTS.md` tells humans and AI agents *how, in this repo, right now*; `docs/architecture.md` + `docs/adr/` record *boundaries and irreversible decisions*; `docs/pr_faq/` records *approved major bets (PR/FAQs, [Stage 2 — Shaping](#stage-2--product-definition--risk-filtering-shaping))*; `mise.toml` + `hk.pkl` *execute* the rules. If these documents disagree, stop and reconcile them — drift between them is itself a COVE defect. References to this framework link by short section name, not bare numbers.

> COVE's thesis: no off-the-shelf methodology covers problem-finding → production value. High-performing teams optimise for **speed of learning**: lightweight process, empowered teams, sharp problem framing, and engineering discipline made automatic by the repository — not by ceremony, estimation theatre, or heroic manual review.

## 0. Purpose, Non-Goals, and Name

- **COVE** is the operating framework. This template repo — *Empirical Product Engineering eXperience (EPEX)* (`README.md:1`) — is COVE's **reference implementation**: a tech-agnostic base whose fixed infrastructure stays nearly identical across projects while a thin adapter layer plugs in each stack (`README.md:6-11`).
- **Goal:** continuously convert validated customer problems into measured outcomes, with fast, reversible, observable delivery.
- **Non-goals:** COVE is not Scrum-with-different-names, not a ticket factory, not Big Up Front Design, and not a licence to skip product validation because "engineering is fast now." AI assistance ([AI Guardrails](#9-ai-assisted-development-guardrails-20252026-adaptation)) makes production of code cheap; it makes *understanding, boundaries, tests, and observability* the scarce assets.

## 1. First Principles (Canon → Operational Consequence)

| Principle | Source | COVE consequence |
|---|---|---|
| Essential vs. accidental complexity; conceptual integrity; Brooks's Law | Brooks, *No Silver Bullet* (1986); *The Mythical Man-Month* (1975) | Tools (`mise`/`hk`/CI) only remove *accidental* friction. The ceiling is *essential* problem complexity → hence discovery, shaping, prototypes, and great designers/tech leads. Never "fix" a late bet by adding people mid-appetite. |
| Information hiding; modules as work assignments | Parnas (1972) | Decompose by *decision likely to change*, hidden behind stable interfaces — never by flowchart step. Module boundaries = team ownership boundaries. |
| Separation of concerns; simplicity; testing shows presence of bugs, not absence | Dijkstra (1972, 1974) | Isolate one concern at a time; prefer the boring design; green tests are evidence, never proof. |
| Premature optimisation is context-dependent; code is read by humans | Knuth (1974, 1984) | Clarity first; optimise the measured critical few percent only. Write code/docs for the next reader — human or agent. |
| Deep modules over shallow classes; strategic over tactical programming | Ousterhout (2018) | Maximise function behind a simple interface; refuse "classitis." Small tactical shortcuts accrue *change amplification* — pay for the abstraction you will need. |
| Simple ≠ easy; avoid *complecting* | Hickey (2011) | Choose the *simple* (unentangled) tool/design over the merely familiar one, especially where state, timing, and identity intertwine. |
| Separate structural tidying from behaviour change; design has economics | Beck, *Tidy First?* (2023); XP/TDD | Refactor in small reversible steps, never mixed with features in the same commit. Spend design effort like money: preserve optionality, respect time-value. |
| Evolutionary architecture; only Prudent & Deliberate debt is strategy | Fowler (1999/2018; debt quadrant 2009) | Architecture = shared understanding of "the important stuff," evolved. Reckless/inadvertent debt is not a strategy; deliberate debt needs a written repayment plan (ADR + cooldown capacity). |
| Ubiquitous Language; Bounded Contexts | Evans (2003) | One shared domain vocabulary per context. Context boundaries are the strongest guardrail for humans *and* LLMs in complex domains. |
| Conway's Law; Inverse Conway Maneuver | Conway (1968); Skelton & Pais (2019) | Systems mirror org communication. Design teams deliberately (stream-aligned, platform, enabling, complicated-subsystem) to obtain the loosely coupled architecture COVE needs. Watch cognitive load. |
| Strategy Kernel: Diagnosis → Guiding Policies → Coherent Actions | Larson (2019, 2025), after Rumelt | COVE must be *written down* and trade-off-explicit; unwritten strategy is just recurring argument. |
| Map value chains; stop building commodities | Wardley (2016/2020) | Classify every component Genesis → Custom → Product → Commodity/Utility. Build only differentiators; buy/consume utilities. Revisit quarterly — evolution moves everything. |
| Speed and stability coexist; DORA capabilities | Forsgren, Humble & Kim (2018) | Measure throughput *and* stability together. Loosely coupled architecture + continuous delivery + generative culture beat change-advisory boards. |
| Debug unknown unknowns with high-cardinality events; own production | Majors, Fong-Jones & Miranda (2022) | Structured events, SLOs tied to customer outcomes, engineers on call for what they ship. Observability is a delivery-stage obligation, not an afterthought. |

## 2. Operating Model: Who Owns Value

1. **Empowered Product Trio + stream-aligned team** (PM, Designer, Tech Lead/engineers). The trio owns an *outcome*, not a backlog: business viability, user experience, and technical feasibility are decided together, with engineers present in discovery from day one. A team receiving pre-decided tickets is a feature factory — COVE's primary anti-pattern.
2. **Loosely coupled architecture as an org property** (Conway, inverse): teams must be able to build, test, and deploy independently. If a slice needs coordinated releases across teams, that coupling is a diagnosed constraint (Larson: name it, policy for it, coherent action to remove it), not normal life.
3. **Dual-track, same team:** *Discovery* (what problem, for whom, why now) and *Delivery* (build/ship/learn) run in parallel in one team. Splitting "researchers" from "coders" recreates waterfall handoffs and loses the why.
4. **Small WIP, coarse tasks:** tasks are vertical, user-testable slices — never micro-tickets ("create column", "add button"). Add process only when a specific, named bottleneck demands it.

## 3. End-to-End Workflow

The workflow is a **finite state machine per bet**, not a linear pipeline: every state has an explicit
exit guard, a loop-back edge when the guard fails, and a `killed` exit available at every decision.
Dual-track ([Operating Model](#2-operating-model-who-owns-value)) applies *across* bets running in parallel; the lifecycle *within* one bet is sequential.

```mermaid
flowchart TD
  A["Intake: outcome candidate<br/>on Opportunity Solution Tree"] --> B["Stage 1 · Discover problem<br/>JTBD interviews · OST"]
  B --> C{"Problem evidenced?<br/>sharp statement + target outcome KPI"}
  C -->|"no — keep discovering"| B
  C -->|"no — not worth solving"| K["Killed<br/>record rationale on OST"]
  C -->|"yes"| D["Stage 2 · Shape bet<br/>PR/FAQ · appetite · four-risk probes"]
  D --> E{"All four risks acceptable<br/>within appetite?"}
  E -->|"no — reshape scope"| D
  E -->|"no — kill / defer"| K
  E -->|"yes"| F["Stage 3 · Build slices<br/>TBD · feature flags · tests"]
  F --> G["Preview review by Product Trio<br/>Value + Usability evidence"]
  G --> H{"CI gates green and<br/>Definition of Done met?"}
  H -->|"no — fix slice"| F
  H -->|"yes"| I["Stage 4 · Ship to production<br/>production Environment · smoke test"]
  I --> J["Measure<br/>DORA · outcome KPI · observability"]
  J --> L{"Outcome moved<br/>as predicted?"}
  L -->|"yes"| M["Learn: update OST + PR/FAQ<br/>log DORA + outcome"]
  M --> N["Next bet"] --> A
  L -->|"no — feed evidence back"| B
```

Machine-readable form of the same model — implementable directly as GitHub Project fields, issue-form
validation, and CI gates. `guard_type: human` = Product Trio decision recorded on the issue;
`guard_type: automated` = CI/`mise` gate result; `guard_type: hybrid` = human decision on automated evidence.

| State | Board status ([Flow Governance](#8-flow-governance--cadence)) | Track | Exit guard | Guard fails → |
|---|---|---|---|---|
| `intake` | Inbox | Discovery | Outcome candidate linked on OST | — |
| `discover` | Shaping / De-risking | Discovery | Sharp evidenced problem statement + named target outcome KPI + evidence links | stay in `discover`; or → `killed` |
| `shape` | Ready | Discovery | PR/FAQ filed; appetite set (≤2w / 6w); Value, Usability, Feasibility, Viability each evidenced or explicitly accepted | → `discover` (re-frame) or reshape in place; or → `killed` |
| `build` | In Progress (WIP limit) | Delivery | Slice merged behind flag via short-lived branch; deterministic tests added | stay in `build` |
| `preview` | In Review / Preview | Delivery | Trio Value/Usability review passed **and** `mise run check:full && mise run test` green ([Definition of Done](#14-definitions-of-done)) | → `build` |
| `ship` | Shipped & Measuring | Delivery | Deployed to `production` Environment; `test:smoke` green | → `build` (revert slice) |
| `measure` | Shipped & Measuring | Delivery | Outcome KPI vs. OST prediction evaluated; DORA + outcome logged; OST updated | → `discover` (missed outcome) |
| `next_bet` | Inbox | Discovery | Learnings written back to OST/PR-FAQ | — |
| `killed` | — (terminal) | — | Rationale recorded on OST/issue | — (terminal) |

```yaml
# COVE bet lifecycle — canonical state machine (mirrors the diagram and table above)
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

> "No" early is cheap, "no" late is waste — the loop-back and `killed` edges are first-class transitions, not error handling.

### Stage 1 — Problem Finding & Opportunity Discovery
*Goal: never build the right software for the wrong need.*
- **Practices:** Double Diamond divergence before convergence ("the problem you start with is almost never the real problem"); weekly Jobs-to-be-Done interviews about progress sought and workflow friction, not feature requests; Teresa Torres's **Opportunity Solution Tree (OST)** linking measurable outcome → opportunities/pain points → candidate solutions → assumption tests.
- **Exit criteria:** a sharp, evidenced problem statement on the OST; named target outcome KPI; evidence links (interview notes/probes) recorded. *No solution selection yet.*

### Stage 2 — Product Definition & Risk Filtering (Shaping)
*Goal: kill weak bets before production code.*
1. **Working Backwards PR/FAQ** (Amazon practice): one-page future press release in customer language + FAQ on customer/internal/operational risk. File approved major-bet PR/FAQs under `docs/pr_faq/`. If the press release cannot say why a customer cares, rework or kill.
2. **Appetite over estimates** (Shape Up): leadership + trio set *time* as the fixed constraint — **Small Batch ≤2 weeks** or **Big Bet 6 weeks**. Scope is shaped to fit; when appetite expires, the bet stops or is explicitly re-shaped — it does not silently extend. *Shaping must include the tech lead; PM-only shaping hides feasibility blind spots.*
3. **De-risk Cagan's four risks** with the cheapest probes that can falsify them: **Value** (fake-door/landing probe), **Usability** (prototype), **Feasibility** (spike/timebox), **Viability** (legal, economics, security review).
- **Artefacts:** Issue from `.github/ISSUE_TEMPLATE/01-pitch-prfaq.yml` (problem/JTBD, PR/FAQ link, appetite, four-risks checklist) and `02-assumption-test.yml` per probe. **Exit criteria:** all four risks evidenced or explicitly accepted with rationale; appetite and outcome KPI recorded on the issue/Project fields (`Track`, `Appetite`, `Outcome KPI`).

### Stage 3 — Lean Execution & Engineering Discipline
*Goal: flow + focus + architectural integrity, without process theatre.*
- **Flow:** Kanban visualisation with hard WIP limits (default ≈1–2 active items per 2 engineers) inside fixed appetite cycles; **Cooldown** periods between cycles for debt, bugs, and architectural tidyings (Beck: structural change separated from behaviour).
- **Trunk-Based Development:** short-lived branches (<1–2 days), merged to `main` daily, incomplete work hidden behind feature flags ([Git & GitHub Rules](#7-git--github-operating-rules-trunk-based-development)). Long-lived branches are merge debt and are prohibited.
- **TDD/test automation:** deterministic unit, integration, contract, and acceptance tests; watch-mode loop (`mise run test:watch`) for tight Red–Green–Refactor. Every behaviour change requires a deterministic automated test (`AGENTS.md:21`) — Dijkstra: tests evidence bugs, they never prove absence, so design/probe/observe accordingly.
- **Design discipline:** Parnas information hiding, Ousterhout deep modules, Evans bounded contexts, Fowler refactoring in small steps. Cross-module dependencies require reading `docs/architecture.md` first (`AGENTS.md:11`); boundary changes require an ADR ([System of Record](#6-repository-as-system-of-record)).
- **Pairing/mobbing:** selectively, on high-risk architecture, hard bugs, and onboarding — valuable, not dogmatic.
- **Exit criteria per slice:** [Definition of Done](#14-definitions-of-done).

### Stage 4 — Continuous Delivery, Measurement & Feedback
*Goal: shipped ≠ valuable; verify.*
- Fully automated CI/CD ([Automation Substrate](#5-the-automation-substrate-mise--hk-why-they-fit-cove), [Git & GitHub Rules](#7-git--github-operating-rules-trunk-based-development)); preview environments give the trio live Value/Usability evidence *before* `main`.
- Measure **DORA throughput+stability** (see [Measurement](#10-measurement-delivery-health-outcomes-observability)) *and* the Stage-1 outcome KPI. Feed telemetry/user evidence back into the OST; the next bet starts from learning, not from the old roadmap.
- **Failure handling:** revert the single squash commit, roll back via flag/deploy, incident-linked to the offending SHA. Recovery speed is a first-class metric.

## 4. Build-vs-Buy and Strategy Discipline

Before shaping any bet, run two explicit checks (trade-offs written on the pitch issue):
- **Wardley evolution check:** is this component a Genesis/Custom differentiator (build), a Product (buy/configure), or a Commodity/Utility (consume)? Building commodities burns appetite COVE reserves for learning.
- **Larson kernel check:** Diagnosis (honest constraint), Guiding Policies (the trade-off rule applied, e.g. "appetite over estimate," "flag over branch"), Coherent Actions (next funded step). If the kernel cannot be written in one page, the team does not yet have a strategy — only opinions.

## 5. The Automation Substrate: `mise` + `hk` (Why They Fit COVE)

COVE's rule — *make the right behaviour automatic and the wrong behaviour hard* — needs five cooperating layers. `mise` and `hk` are two of them; neither is "just a tool choice," and the earlier `lefthook`/per-stack-command approach is **superseded**:

| Layer | Artefact | Question it answers |
|---|---|---|
| Intent | `FRAMEWORK.md` (this file) | Why / in what order? |
| Instructions | `AGENTS.md` (+ `CLAUDE.md` → `@AGENTS.md`) | What must humans/agents do in *this* repo? |
| **Verbs** | **`mise.toml` tasks** | *What* is run (one contract for humans, agents, devcontainer, CI) |
| **Gates** | **`hk.pkl` steps/profiles** | *How* quality is verified (check vs. fix, fast vs. slow) |
| Evidence | CI workflows + DORA/outcome instrumentation | Did it pass, ship, and work — provably? |

### 5.1 `mise` — the task & toolchain contract
`mise` pins runtimes/tools/env (`[tools]`, `[env]`) and exposes the standard verbs. Every repo built from this base exposes the *identical* contract (`README.md:11`), so a human, an AI agent, a devcontainer, or CI never needs to know the underlying stack:

| Verb | Meaning | Template reality |
|---|---|---|
| `mise install && mise run bootstrap` | Pin tools, then idempotently install project deps | Devcontainer `postCreateCommand` runs exactly this + `hk install --global --mise` (global hooks live in the container's `~/.gitconfig`, avoiding writes to a bind-mounted `.git/` that may be read-only under rootless user namespaces; `.devcontainer/devcontainer.json`) |
| `mise run check` | Fast **read-only** lint/format/secrets (`hk check --all`) | Always-on universal baseline in `hk.pkl:16-22` |
| `mise run check:full` | Full gate incl. slow/type/architecture checks (`hk check --all --slow`) | The pre-finish gate with tests (`AGENTS.md:8`) |
| `mise run fix` | Auto-fix formatting/safe lints **locally** (`hk fix`) | Mutation is a local act; CI never "fixes" |
| `mise run test` / `test:watch` | Deterministic tests / TDD watch loop | **Fail-fast stubs** in the template (`mise.toml:62-69`) — intentionally exit 1 until the adapter defines them |
| `mise run test:acceptance` | Full acceptance/contract/coverage (CI gate) | Defaults to `test`; projects override (`mise.toml:70-73`) |
| `mise run build`, `deploy:preview`, `deploy:prod`, `test:smoke` | Artefact, ephemeral preview, production, post-deploy synthetic check | Fail-fast stubs until defined (`mise.toml:75-93`) |

**Rules:** (1) Stack commands (`pnpm …`, `pytest …`) belong *inside* task definitions, never in docs/CI/agent instructions. (2) A stub that exits 1 is a guardrail, not a bug: **a repo whose `test`/`build` tasks are still stubs is not ready for real delivery** ([Instantiation](#13-instantiation-checklist-from-template-to-serious-development-work)). (3) Tool versions are pinned in `mise.toml` (`hk 2.16.0`, `gitleaks 8.24.0` today) — "works on my machine" is accidental complexity COVE refuses to pay for. (4) This is *Agent Experience* as much as DevEx: fast, predictable, stack-hidden verbs let agents orchestrate work without probing package managers (see [AI Guardrails](#9-ai-assisted-development-guardrails-20252026-adaptation)). Brooks: `mise` removes accidental friction so teams can spend cognition on essential complexity.

### 5.2 `hk` — quality gates as code, in two profiles
`hk.pkl` (Pkl config amending `hk:/Config.pkl`, `hk.pkl:1-2`) declares gates once; `mise` verbs and CI invoke them. Two profiles are the whole point:
- **Fast (commit-time, target <2s):** universal baseline always active — `hk_validate`, `trailing_whitespace`, `newlines`, `gitleaks` on staged files (`hk.pkl:16-22`) — plus the project's fast formatters/linters (uncomment/add stack builtins, `hk.pkl:24-33`). Never put integration suites here; slow hooks train people to bypass hooks.
- **Slow (CI / `check:full` only):** typechecking, architecture/boundary enforcement (e.g. dependency-cruiser/import-linter/ArchUnit via a custom step), full static analysis (`hk.pkl:35-46`). Slow-in-CI buys confidence where it is cheap; slow-on-commit buys bypass behaviour.
- **Pre-push:** `gitleaks` scanning commit history (`hk.pkl:56-65`) — secrets committed *and removed* still count as leaked.
- **Check vs. fix separation mirrors test discipline:** `check` is read-only evidence; `fix` is a deliberate local mutation the author then re-verifies. CI runs check-mode only — a pipeline that auto-fixes is hiding diffs from reviewers.

### 5.3 Environment parity
`.devcontainer/devcontainer.json` installs `mise`, runs bootstrap, and installs `hk` hooks identically locally and in Codespaces/CI, so the trio (including PM/designer spinning up a branch for a preview) gets a working environment in minutes with zero drift.

## 6. Repository as System of Record

```text
my-service/
├── .devcontainer/devcontainer.json   # fixed: mise + bootstrap + hk install
├── .github/
│   ├── ISSUE_TEMPLATE/                 # 01 pitch/PR-FAQ · 02 assumption-test · 03 delivery-slice
│   ├── pull_request_template.md        # evidence links + rollback note
│   ├── CODEOWNERS                      # domain stewardship (keep reviews non-blocking)
│   ├── dependabot.yml                  # dependency hygiene
│   └── workflows/                      # ci.yml · preview.yml · cd-production.yml (all via mise/hk)
├── docs/
│   ├── pr_faq/                         # approved 1-page PR/FAQs for major bets
│   ├── adr/                            # short Architecture Decision Records
│   └── architecture.md                 # module boundaries & service contracts
├── AGENTS.md                           # single source of truth for agents (keep short; point to docs/)
├── CLAUDE.md                           # one line: @AGENTS.md
├── mise.toml                           # FIXED verbs + ADAPTER tools/env/stack tasks
├── hk.pkl                              # FIXED baseline + ADAPTER stack steps
└── src/ & tests/                       # loosely coupled modules; deterministic tests
```

- **Fixed infrastructure** (rarely touched per project): devcontainer, `AGENTS.md`, CI workflows. **Adapter layer** (per project): `mise.toml` stack sections, `hk.pkl` stack steps (`README.md:9-10`). Changing the fixed layer changes COVE itself — do it via ADR, in the template, not per-repo drift.
- **`AGENTS.md` is progressive disclosure, not a manual:** commands, boundaries, guardrails; everything else by link to `docs/`. Tool-specific rule files (`.cursorrules` etc.) that duplicate it are prohibited — they drift.
- **Template status (honest inventory):** `docs/architecture.md`, `docs/adr/` (process + template), `docs/pr_faq/` (process + template), the three issue templates, `pull_request_template.md`, `CODEOWNERS`, `dependabot.yml`, the OST/workflow/instantiation docs, and `README.md`'s opinionated choices are complete *generic* artefacts for instantiation. What remains downstream is the stack adapter (`mise.toml`/`hk.pkl` stubs, [mise contract](#51-mise--the-task--toolchain-contract)), forge settings, and product wiring ([Adapter](#131-adapter), [Forge Settings](#134-forge-settings-outside-repo--verify-dont-assume)–[Product Wiring](#135-product-wiring)) — obligations to complete at instantiation, tracked in `docs/instantiation-checklist.md`. The `deploy:prod` task name is canonical and already reconciled with `cd-production.yml` in this template; verify it stays reconciled downstream ([Naming](#132-naming-reconciliation)).
- Feature flags (OpenFeature-compatible provider of choice) with local override for tests/previews: incomplete work lives behind flags in production-invisible states; flag *removal* requires a PR linked to an ADR (`AGENTS.md:22`).

## 7. Git & GitHub Operating Rules (Trunk-Based Development)

### 7.1 `main` is the single protected, always-deployable trunk

Branches live hours to <1–2 days; enable *automatically delete head branches*.

### 7.2 Ruleset on `main`

Block force-push/deletion; require PR; require status checks (up-to-date); **linear history, squash-merge only** — one PR = one atomic, revertible commit.

### 7.3 Merge Queue (once merge volume warrants it)

Speculative trains `main+A`, `main+A+B` tested via the `merge_group` trigger in `ci.yml:6`; authors click "merge when ready" instead of manually rebasing. Trade-off: small queue latency buys a permanently green trunk. Review stays lightweight (typically one approval; auto-approve only trivial dep/doc bumps) — reviews must not become the queue bottleneck; automation catches what humans would rubber-stamp.

### 7.4 Discovery/spike branches never merge to `main`

Enforced in CI (`ci.yml:16-20`): spikes `spike/*`/`discovery/*` produce evidence, then are re-implemented cleanly as flagged delivery slices. Throwaway learning must not become production archaeology.

### 7.5 Preview per PR

`preview.yml` deploys an ephemeral URL via `mise run deploy:preview` for trio Value/Usability review before merge.

### 7.6 Production via named Environment

`cd-production.yml` triggers on `push: main` into GitHub Environment `production` (never cancel an in-flight deploy), running `build → deploy → test:smoke`. The named Environment is also the DORA measurement anchor ([Measurement](#10-measurement-delivery-health-outcomes-observability)) — counting green CI runs as deployments is prohibited self-deception.

## 8. Flow Governance & Cadence

- **Perpetual dual-track board** (GitHub Projects v2 or equivalent): `Track ∈ {Discovery, Delivery, Cooldown}`, `Status: Inbox → Shaping/De-risking → Ready → In Progress (WIP!) → In Review/Preview → Shipped & Measuring`, plus `Appetite` and `Outcome KPI` fields. WIP limits are enforced visually and socially: finish before starting.
- **Cadence:** weekly discovery interviews/probes; appetite cycles (≤2w small / 6w bet) followed by Cooldown; shaping sessions always trio-complete. No velocity/story-point reporting — COVE replaces estimation theatre with appetite + outcome evidence.
- **Escalation rules:** appetite exhausted → stop/reshape/re-bet by explicit decision; four-risks unresolved → no delivery build; boundary/flag-removal change → ADR first; ambiguous requirements → surface assumptions before coding (`AGENTS.md:23`). Adding people mid-bet to "catch up" violates Brooks's Law — re-shape scope instead.

## 9. AI-Assisted Development Guardrails (2025–2026 Adaptation)

AI amplifies the system it enters: where validation is weak, throughput becomes review overload, instability, and rework (the pattern behind falling elite-team shares despite near-universal AI adoption in Google's 2025 DORA reporting, as summarised in the prior `FRAMEWORK.md`). COVE therefore governs AI, not merely permits it.

### 9.1 Repo rules are the contract

`AGENTS.md` + `docs/architecture.md` + ADRs bound every agent, human or model. Surgical changes only; no drive-by refactors (`AGENTS.md:20`).

### 9.2 Tests are the human–AI contract — and must not be self-issued

When agents write both implementation and unit tests, passing tests prove only self-consistency. Keep customer-level **acceptance tests/contract data protected** (human-curated, changed only via reviewed PRs), and run them as the CI gate (`test:acceptance`). Implementation agents do not get unilateral write access to the acceptance suite that judges them.

### 9.3 Boundaries before prompts

Evans bounded contexts + ubiquitous language, Parnas information hiding, and `hk` architecture steps are the guardrails that keep generated code complect-free (Hickey). Vague domains get vague code at machine speed.

### 9.4 Automated gates over heroic review

`mise run check:full && mise run test` is the finish line (`AGENTS.md:8`); human review judges intent, risk, and evidence — not formatting or edge cases a gate can catch.

### 9.5 Engineers as orchestrators

The human role shifts to framing problems, curating contracts/boundaries, reviewing previews, and owning production outcomes. DevEx/Agent Experience (fast `test:watch`, stable verbs, modular code) is now a competitive capability — invest in it during Cooldown.

### 9.6 Observability is the durable asset (Majors et al.)

When code is cheap and disposable, tests, specs, SLOs, and high-cardinality telemetry are what remain valuable. Every slice ships its instrumentation ([Measurement](#10-measurement-delivery-health-outcomes-observability)).

## 10. Measurement: Delivery Health, Outcomes, Observability

Never report lines of code, story points, velocity rigging, or AI token usage. Report, per team/system:

| Signal | Definition (operational) | COVE target/direction |
|---|---|---|
| Deployment Frequency | Production-Environment deploys per day/week | On-demand → multiple/day |
| Lead Time for Changes | First commit → production deploy | <1 day |
| Change Failure Rate | Deploys causing degradation / total | ≲5% |
| Failed Deployment Recovery Time | Failure → restored service | <1 hour |
| Rework Rate *(COVE-tracked fifth signal)* | Unplanned fixes for production issues | Trending down; investigate spikes as learning failures |

Plus, mandatory: **(a)** the bet's outcome KPI vs. OST prediction; **(b)** observability evidence — structured high-cardinality events on critical paths, SLOs tied to customer outcomes, smoke test (`test:smoke`) green post-deploy. GitHub does not compute DORA natively: derive frequency/lead-time from the `production` Environment/Deployments API, and wire incident/rollback records (linked SHA) back to the deployment log for failure/recovery/rework. A team that ships fast while outcomes flatline is optimising output, not value — re-enter Stage 1.

## 11. Anti-Pattern Catalogue (Name It, Then Refuse It)

Feature factories & roadmap-as-orders · Scrum theatre/velocity gaming · story-point estimation instead of appetite · horizontal micro-tickets · Big Up Front Design · PM-only shaping · solving the stated problem without JTBD evidence · long-lived branches & merge queues of pain · bypassing/removing flags without ADR · drive-by refactors mixed with behaviour · premature optimisation & clever code (Dijkstra/Knuth) · shallow classes/classitis (Ousterhout) · complecting state/timing/identity (Hickey) · reckless or inadvertent debt presented as strategy (Fowler) · building commodities (Wardley) · manual CAB bottlenecks · AI slop: unverified agent code + agent-written tests as sole evidence · measuring tokens/lines · "shipped" declared without outcome/observability evidence · adding staff to a late bet (Brooks).

## 12. Trade-Offs COVE Accepts Explicitly

Appetite fixed / scope variable trades estimate accuracy for learning speed and kill-ability · TBD + flags trades flag-debt discipline for integration safety · squash-only trades commit-history detail for one-step revertability · Merge Queue trades minutes of latency for an always-green trunk · `hk --slow` in CI trades compute for confidence, kept off commits to protect flow · `mise`/`hk` standardisation trades per-stack freedom for one contract across humans, agents, devcontainers, and CI · protected acceptance tests trade agent velocity for trustworthy evidence. Each trade-off is revisable — by ADR, with evidence, never by drift.

## 13. Instantiation Checklist: From Template to Serious Development Work

A repo may not be called "COVE-running" until **Gate 0** passes.

### 13.1 Adapter

Pin stack tools in `mise.toml [tools]`; define real `bootstrap`, `test`, `test:watch`, `test:acceptance`, `build` (no fail-fast stubs remain on the delivery path); add stack steps/profiles to `hk.pkl` (fast formatters/linters; slow typecheck/architecture step).

### 13.2 Naming reconciliation

Standardise the production task name (`deploy:prod` in `mise.toml` is canonical) across `mise.toml`, `cd-production.yml`, and docs.

### 13.3 Boundaries

Complete `docs/architecture.md` (2–4 module-boundary rules minimum), resolve the `AGENTS.md` TODO, seed `docs/adr/` process, fill issue/PR templates beyond their stub comments, finish `README.md` opinionated choices.

### 13.4 Forge settings (outside repo — verify, don't assume)

`main` Ruleset per [Git & GitHub Rules](#7-git--github-operating-rules-trunk-based-development), auto-delete branches, Merge Queue if volume warrants, `production` Environment + preview wiring, CODEOWNERS, Dependabot.

### 13.5 Product wiring

Name the trio, outcome KPI, OST location, flag provider + local override, preview provider, SLO/dashboard + incident-linking for DORA, [Measurement](#10-measurement-delivery-health-outcomes-observability).

### 13.6 First bet

One pitch/PR-FAQ through Stages 1–2 before any delivery slice is marked Ready.

## 14. Definitions of Done

**Per delivery slice:** linked pitch/assumption evidence · deterministic tests incl. protected acceptance · `mise run check:full && mise run test` green · trio-reviewed preview · flag state documented · rollback = revert squash commit (noted in PR) · architecture.md/ADR updated if boundaries moved · outcome instrumentation emitting · `mise run fix` artefacts committed only as deliberate local changes.

**Per bet:** outcome KPI measured against OST prediction · DORA signals recorded · learnings written back to OST/PR-FAQ · flags removed (ADR-linked) or explicitly retained · debt taken is Prudent & Deliberate with repayment plan, or it is removed.

## 15. References

### Canonical grounding

- Brooks, Frederick P. Jr. (1986). *No Silver Bullet — Essence and Accident in Software Engineering* (UNC TR86-020; *IEEE Computer*, 1987) — https://www.cs.unc.edu/techreports/86-020.pdf
- Brooks, Frederick P. Jr. (1975). *The Mythical Man-Month: Essays on Software Engineering* (Anniversary Ed., Addison-Wesley) — https://www.pearson.com/en-us/subject-catalog/p/mythical-man-month-the-essays-on-software-engineering-anniversary-edition/P200000000149/9780201835953
- Parnas, David L. (1972). *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12) — https://dl.acm.org/doi/10.1145/361598.361623
- Dijkstra, Edsger W. (1972). *The Humble Programmer* (EWD340, ACM Turing Award Lecture) — https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html
- Dijkstra, Edsger W. (1974). *On the Role of Scientific Thought* (EWD447) — https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD447.html
- Knuth, Donald E. (1974). *Structured Programming with go to Statements*, ACM Computing Surveys 6(4) — https://dl.acm.org/doi/10.1145/356635.356640
- Knuth, Donald E. (1984). *Literate Programming*, The Computer Journal 27(2) — https://academic.oup.com/comjnl/article/27/2/97/343244
- Ousterhout, John (2018). *A Philosophy of Software Design* (author page, Stanford) — https://web.stanford.edu/~ouster/cgi-bin/aposd.php
- Hickey, Rich (2011). *Simple Made Easy* (Strange Loop talk, InfoQ) — https://www.infoq.com/presentations/Simple-Made-Easy/
- Beck, Kent (2023). *Tidy First?: A Personal Exercise in Empirical Software Design* (O'Reilly) — https://www.oreilly.com/library/view/tidy-first/9781098151232/
- Fowler, Martin (2018). *Refactoring: Improving the Design of Existing Code*, 2nd ed. (author page) — https://martinfowler.com/books/refactoring.html
- Fowler, Martin (2009). *Technical Debt Quadrant* — https://martinfowler.com/bliki/TechnicalDebtQuadrant.html
- Evans, Eric (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, via InformIT) — https://www.informit.com/store/domain-driven-design-tackling-complexity-in-the-heart-9780321125217
- Conway, Melvin E. (1968). *How Do Committees Invent?*, Datamation (author's site) — https://www.melconway.com/Home/Committees_Paper.html
- Skelton, Matthew & Pais, Manuel (2019). *Team Topologies* (official book page; 2nd ed. 2025) — https://teamtopologies.com/book
- Hohpe, Gregor (2020). *The Software Architect Elevator* (author page) — https://architectelevator.com/book
- Forsgren, Nicole; Humble, Jez; Kim, Gene (2018). *Accelerate* (IT Revolution) — https://itrevolution.com/product/accelerate
- Majors, Charity; Fong-Jones, Liz; Miranda, George (2022). *Observability Engineering* (O'Reilly, 1st ed.) — https://www.oreilly.com/library/view/observability-engineering/9781492076438/
- Wardley, Simon (2016/2020). *Wardley Maps* (official home) — https://www.swardleymaps.com/
- Larson, Will (2019). *An Elegant Puzzle: Systems of Engineering Management* (Stripe Press) — https://press.stripe.com/an-elegant-puzzle
- Larson, Will (2025). *Crafting Engineering Strategy* (author site) — https://craftingengstrategy.com/
- Cagan, Marty (2017). *INSPIRED: How to Create Tech Products Customers Love*, 2nd ed. (SVPG) — https://www.svpg.com/books/inspired-how-to-create-tech-products-customers-love-2nd-edition/
- Cagan, Marty & Jones, Chris (2020). *EMPOWERED: Ordinary People, Extraordinary Products* (SVPG) — https://www.svpg.com/books/empowered-ordinary-people-extraordinary-products

### Practice frameworks

- Design Council. *The Double Diamond* — https://www.designcouncil.org.uk/resources/the-double-diamond
- Christensen Institute. *Jobs to Be Done Theory* — https://www.christenseninstitute.org/theory/jobs-to-be-done
- Torres, Teresa. *Opportunity Solution Tree* (Product Talk) — https://www.producttalk.org/opportunity-solution-tree ; and *Continuous Discovery Habits* (book) — https://www.producttalk.org/continuous-discovery-habits
- Bryar, Colin & Carr, Bill. *Working Backwards: The Amazon PR/FAQ Process* — https://workingbackwards.com/concepts/the-amazon-working-backwards-pr-faq-process
- Singer, Ryan / Basecamp. *Shape Up* (appetite, cycles, cooldowns) — https://basecamp.com/shapeup
- Beck, Kent (1999). *Extreme Programming Explained* (Addison-Wesley, via InformIT) — https://www.informit.com/store/extreme-programming-explained-embrace-change-9780201616415
- Farley, David (2021). *Modern Software Engineering* (author site) — http://modernsoftwareengineering.co.uk/

### Automation substrate

- mise documentation (`mise.toml` configuration reference; URL as pinned in `mise.toml`) — https://mise.jdx.dev/configuration.html
- mise environment directives (URL as pinned in `mise.toml`) — https://mise.jdx.dev/environments/#env-directives

*Bibliographic note: every URL above was verified live on 2026-12-14 against the publisher/author/DOI page for the cited work. A few publisher pages (ACM Digital Library, Oxford Academic, O'Reilly) return HTTP 403 to automated bots while serving browsers normally; their URLs are the canonical DOI/publisher identifiers returned by those publishers' listings. Where this framework extends a source (e.g. tracking Rework Rate alongside DORA's four metrics), it says so in [Measurement](#10-measurement-delivery-health-outcomes-observability).*
