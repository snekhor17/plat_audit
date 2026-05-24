# Architecture Audit
- Active entrypoint chain: `index.html` → `src/main.tsx` → `src/app/App.tsx` → `src/app/AppRoutes.tsx`.
- Legacy/shadow runtimes detected: `src/App.jsx`, `src/main.jsx` (deprecated throw), `src/ui-v2-main.jsx` + `src/ui-v2/app/App.jsx`.
- Dependency graph concentration: route resolution and section state are centralized in app shell and large legacy modules.
- Runtime ownership and route map exported to CSV artifacts.
