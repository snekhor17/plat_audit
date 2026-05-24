# Data Contracts Audit
- API access is mostly centralized through `apiFetch`, but response normalization appears duplicated by feature.
- Drift risk observed in naming aliases: `name/full_name/fullName`, `id/temp_id/entityId`, `status/status_id/current_stage_code`.
- Contract inventory and drift flags: `audit/CSV/api-usage.csv`.
