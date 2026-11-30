# Verification trail

## README phase mapping

The [README](./README.md) lists setup steps followed by three agent-work phases. The original combined handover was reconstructed as separate phase 3, 4, and 5 commits in local history; the published history has not been rewritten.

| Phase | Evidence |
| --- | --- |
| 1-2: Fork and open the repository | Setup steps; the handover did not independently verify who forked or opened it. |
| 3: Inspect frontend and backend | [Product](./memory-bank/product.md), [architecture](./memory-bank/architecture.md), the corrections below, and the [practices audit](./practices-audit.md). |
| 4: Document rules and memory | [Agent rules](./.agents/rules/project.md) and the [memory bank](./memory-bank/), including [status and priorities](./memory-bank/status.md). |
| 5: Refine and validate | The source checks and historical validation results below; further runtime validation remains a priority, not a completed check. |

## Source corrections

Checked against repository files on 2026-11-21:

| Initial assumption or mistake | Correction and evidence |
| --- | --- |
| The 2024 header describes the data shown. | It is hard-coded in [App.tsx](./frontend/src/App.tsx); [routes.py](./backend/app/routes.py) generates dates relative to today. |
| The frontend's 2024 mock data feeds the dashboard. | [App.tsx](./frontend/src/App.tsx) fetches `/api/metrics`; [mock-data.ts](./frontend/src/lib/mock-data.ts) is not imported by it. |
| The Vite proxy works unchanged with a host-run backend. | [vite.config.ts](./frontend/vite.config.ts) targets the Compose hostname `backend`; use `VITE_API_BASE_URL` for a host-run backend. |
| `npm test` from the repository root runs the frontend tests. | The root has no package manifest; `npm --prefix frontend test` selects [frontend/package.json](./frontend/package.json). |

## Historical checks

After installing missing dependencies, backend tests passed (15), frontend tests passed (5), frontend lint and build passed, and `docker compose config` succeeded. The build warned about a chunk over 500 kB. A temporary host-run backend returned `/health` and 360 movements; Vite served the frontend with a configured backend origin. This was an HTTP smoke check, not a browser interaction or Compose startup test. `npm ci` reported 21 dependency vulnerabilities; no dependency changes were made.

The organization's content exclusion policy prevented inspection of `frontend/.env.example`; its contents were not verified.

On 2026-11-30, the audit and status were checked against the relevant source files. The historical commands above were not rerun for these documentation changes.
