# AGENTS.md

## Environment & Verification Contract
All tooling and task commands are standardised via `mise` and `hk`.
- Bootstrap environment & dependencies: `mise install && mise run bootstrap`
- Fast check (lint, format, secrets): `mise run check`
- Auto-fix formatting/lint issues: `mise run fix`
- Full verification gate (must pass before finishing): `mise run check:full && mise run test`

## Context & Architectural Boundaries
- Read `docs/architecture.md` before introducing new modules or cross-boundary dependencies.
- Review recent records in `docs/adr/` before changing established patterns.
- Module boundaries (template defaults — confirm/replace with this project's rules in `docs/architecture.md` §2 at instantiation):
  1. Core/domain depends on nothing; infrastructure adapters depend on core via stable interfaces (Parnas information hiding).
  2. Cross bounded-context access only through documented contracts — never direct internal imports, shared tables, or shared mutable state.
  3. Fixed vs. adapter layer: `.devcontainer/`, `AGENTS.md`, `.github/workflows/` change in the template via ADR; `mise.toml`/`hk.pkl` stack sections and `src/`/`tests/` code are the per-project adapter.
  4. The acceptance suite under `tests/` is protected and human-curated (§9.2); agents never unilaterally edit the tests that judge them.

## Engineering Guardrails
- Make surgical changes only; avoid unrelated "drive-by" refactors.
- Every behaviour change requires a deterministic automated test.
- Keep incomplete work behind feature flags; never bypass or remove flags without an explicit PR linked to an ADR.
- If requirements, invariants, or edge cases are ambiguous, stop and surface assumptions first.
