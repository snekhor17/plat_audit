# Performance Audit
- Large monolithic hotspot: `src/App.jsx` (legacy) with extreme hook density.
- Dead/shadow candidates listed in `audit/CSV/dead-code-report.csv`.
- Bundle breakdown marked unknown without introducing build instrumentation/config changes (`audit/CSV/bundle-breakdown.csv`).
