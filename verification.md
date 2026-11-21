# Verification trail

Checked against repository files on 2026-11-21:

| Initial assumption or mistake | Correction and evidence |
| --- | --- |
| The 2024 header describes the data shown. | It is hard-coded in [App.tsx](./frontend/src/App.tsx); [routes.py](./backend/app/routes.py) generates dates relative to today. |
| The frontend's 2024 mock data feeds the dashboard. | [App.tsx](./frontend/src/App.tsx) fetches `/api/metrics`; [mock-data.ts](./frontend/src/lib/mock-data.ts) is not imported by it. |
| The Vite proxy works unchanged with a host-run backend. | [vite.config.ts](./frontend/vite.config.ts) targets the Compose hostname `backend`; use `VITE_API_BASE_URL` for a host-run backend. |
| `npm test` from the repository root runs the frontend tests. | The root has no package manifest; `npm --prefix frontend test` selects [frontend/package.json](./frontend/package.json). |

After installing missing dependencies, backend tests passed (15), frontend tests passed (5), frontend lint and build passed, and `docker compose config` succeeded. The build warned about a chunk over 500 kB. A temporary host-run backend returned `/health` and 360 movements; Vite served the frontend with a configured backend origin. This was an HTTP smoke check, not a browser interaction or Compose startup test. `npm ci` reported 21 dependency vulnerabilities; no dependency changes were made.

The organization's content exclusion policy prevented inspection of `frontend/.env.example`; its contents were not verified.
