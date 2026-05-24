# Architecture Decisions Proposed by Audit

## ADR-001 — HeroUI is the single design system
Status: Proposed
### Context
Parallel component libraries and custom styling create visual drift.
### Decision
Adopt HeroUI as the only primitive system; custom wrappers become thin adapters.
### Consequences
Lower variant entropy; migration cost across legacy screens.
### Migration Notes
Inventory variants first, migrate by primitive family.

## ADR-002 — AppDataTable is the single table contract
Status: Proposed
### Context
Multiple table implementations with behavior drift.
### Decision
All list/table screens use AppDataTable + shared table behavior contract.
### Consequences
Consistent UX and lower maintenance; temporary adapter work required.
### Migration Notes
Prioritize high-traffic routes.

## ADR-003 — PageContainer/PageFrame contract must be unified
Status: Proposed
### Context
Competing layout wrappers produce narrow/overflow issues.
### Decision
Define one page frame API for width, padding, and scroll ownership.
### Consequences
Predictable responsiveness; refactor needed in legacy pages.
### Migration Notes
Adopt route by route with visual checks.

## ADR-004 — Legacy `src/App.jsx` decommission plan
Status: Proposed
### Context
Large shadow runtime remains and carries navigation/state logic.
### Decision
Freeze legacy, gate new changes, and remove after parity checks.
### Consequences
Reduced regression surface; migration coordination required.
### Migration Notes
Track parity by critical route matrix.

## ADR-005 — One navigation API / no manual history patching
Status: Proposed
### Context
Manual history sync and custom events coexist with router state.
### Decision
Single navigation abstraction (router-native), ban manual history patching.
### Consequences
Deterministic routing; rewrite of custom listeners needed.
### Migration Notes
Introduce lint/CI guardrails.

## ADR-006 — One CSS token source of truth
Status: Proposed
### Context
Token duplication across css/theme roots.
### Decision
Single token registry and controlled alias policy.
### Consequences
Visual consistency; initial migration overhead.
### Migration Notes
Map and deprecate aliases with automated checks.

## ADR-007 — One overlay/portal/z-index contract
Status: Proposed
### Context
Modal/drawer/popover layering differs by subsystem.
### Decision
Centralize overlay root, z-index scale, and interaction contract.
### Consequences
Fewer stacking/focus bugs.
### Migration Notes
Migrate overlay components after layout contract phase.
