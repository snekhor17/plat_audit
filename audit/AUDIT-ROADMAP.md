# Audit Roadmap

## Phase 0 — Freeze and guardrails
- Goals: freeze new runtime/CSS/table variants; enforce architecture checks.
- Included TD ids: TD-001, TD-002, TD-003.
- Expected impact: stops debt growth.
- Risk: medium.
- Suggested order: immediate.
- Non-goals: feature redesign.

## Phase 1 — Runtime/routing decommission
- Goals: retire legacy runtime and manual navigation sync.
- Included TD ids: TD-001.
- Expected impact: routing determinism.
- Risk: high.
- Suggested order: after freeze.
- Non-goals: visual overhaul.

## Phase 2 — Design system and CSS source-of-truth
- Goals: single token source + layered CSS architecture.
- Included TD ids: TD-002.
- Expected impact: consistent visuals and reduced regressions.
- Risk: medium.
- Suggested order: post-runtime stabilization.
- Non-goals: product rebranding.

## Phase 3 — Table unification
- Goals: converge to AppDataTable contract.
- Included TD ids: TD-003.
- Expected impact: list UX consistency.
- Risk: medium-high.
- Suggested order: after DS token alignment.
- Non-goals: analytics redesign.

## Phase 4 — Layout/overlay unification
- Goals: unify page frame, workspace width, modal/portal layering.
- Included TD ids: TD-002, TD-003.
- Expected impact: removes narrow-island and z-index conflicts.
- Risk: medium.
- Suggested order: after table contract baseline.
- Non-goals: new navigation IA.

## Phase 5 — Data/state contract hardening
- Goals: state ownership cleanup and API shape contract normalization.
- Included TD ids: TD-001, TD-003.
- Expected impact: fewer data drift bugs.
- Risk: medium.
- Suggested order: parallel by domain.
- Non-goals: backend schema rewrite.

## Phase 6 — Cleanup and regression harness
- Goals: remove dead code, add architecture regression tests/harness.
- Included TD ids: TD-001..TD-003.
- Expected impact: sustainable maintenance.
- Risk: low-medium.
- Suggested order: finalization.
- Non-goals: net-new feature delivery.
