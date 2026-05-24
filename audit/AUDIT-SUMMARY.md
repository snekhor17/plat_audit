# Frontend Audit Summary

## Why point fixes do not work
Point fixes are being applied across overlapping runtime, navigation, and UI layers (legacy `src/App.jsx`, active `src/app/*`, and `src/ui-v2/*`), so local fixes are frequently overridden or bypassed elsewhere.

## Why UI looks inconsistent
There are parallel design systems (HeroUI + custom + legacy UI-v2 styling), multiple global CSS roots (`index.css`, `ui-v2.css`, `styles/tables.css`), and per-feature variant drift.

## Why regressions keep appearing
Routing state and UI state are synchronized through several mechanisms (router state, manual history sync, custom events), making behavior non-deterministic under navigation and overlays.

## Top systemic P0/P1 issues

## ARCH-001 — Dual routing/runtime layers
| Field | Value |
|---|---|
| Category | Routing |
| Severity | P0 |
| Impact | High |
| Scope | Global |
| Root Cause | Legacy runtime coexists with active AppRoutes runtime |
| Evidence | `src/App.jsx`, `src/app/AppRoutes.tsx` |
| Recommendation | Freeze legacy runtime and decommission in phases |
| Effort | XL |
| Owner | Frontend Architecture |
| Target Phase | Phase 1 |

## ARCH-002 — Navigation synchronization duplication
| Field | Value |
|---|---|
| Category | Navigation |
| Severity | P0 |
| Impact | High |
| Scope | Global |
| Root Cause | Browser history and route state synced via multiple listeners/events |
| Evidence | `src/App.jsx`, `src/shared/navigation/runtimeNavigation.ts` |
| Recommendation | Single navigation API and one route-state owner |
| Effort | L |
| Owner | Frontend Platform |
| Target Phase | Phase 1 |

## CSS-001 — Competing CSS/token sources of truth
| Field | Value |
|---|---|
| Category | CSS |
| Severity | P1 |
| Impact | High |
| Scope | Global |
| Root Cause | Tokens and visual contracts are defined in multiple roots |
| Evidence | `src/index.css`, `src/ui-v2.css`, `src/styles/tables.css`, `src/shared/theme/*` |
| Recommendation | Consolidate to single token source and layered CSS policy |
| Effort | XL |
| Owner | Design System |
| Target Phase | Phase 2 |
