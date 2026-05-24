# Runtime Audit

## ARCH-003 — Legacy shadow entrypoints remain in repository
| Field | Value |
|---|---|
| Category | Runtime |
| Severity | P1 |
| Impact | High |
| Scope | Global |
| Root Cause | Historical entrypoints kept alongside active runtime |
| Evidence | `src/main.jsx`, `src/ui-v2-main.jsx`, `src/ui-v2/app/App.jsx` |
| Recommendation | Explicit decommission and archive policy |
| Effort | M |
| Owner | Frontend Architecture |
| Target Phase | Phase 1 |

See `audit/CSV/runtime-ownership.csv` and `audit/CSV/route-map.csv`.
