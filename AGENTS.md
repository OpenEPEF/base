# AGENTS.md

## Environment & Verification Contract
All tooling and task commands are standardized via `mise` and `hk`.
- Bootstrap environment & dependencies: `mise install && mise run bootstrap`
- Fast check (lint, format, secrets): `mise run check`
- Auto-fix formatting/lint issues: `mise run fix`
- Full verification gate (must pass before finishing): `mise run check:full && mise run test`

## Context & Architectural Boundaries
- Read `docs/architecture.md` before introducing new modules or cross-boundary dependencies.
- Review recent records in `docs/adr/` before changing established patterns.
- <!-- TODO: Add 2–4 concise rules describing this project's module boundaries (e.g., core vs. infra) -->

## Engineering Guardrails
- Make surgical changes only; avoid unrelated "drive-by" refactors.
- Every behavior change requires a deterministic automated test.
- Keep incomplete work behind feature flags; never bypass or remove flags without an explicit PR linked to an ADR.
- If requirements, invariants, or edge cases are ambiguous, stop and surface assumptions first.