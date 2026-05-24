# Permissions Audit
- Permission checks appear across route-level and feature-level guards (`usePermissions`, `canRead/canCreate/canDelete`, section gates).
- Risk: inconsistent gate placement across list/detail/overlay flows.
- Recommendation: single permissions contract for route gating + capability props at component boundary.
