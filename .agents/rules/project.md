# Project rules for coding agents

Read [AGENTS.md](../../AGENTS.md) and the [memory bank](../../memory-bank/) before work. Recheck source files when making claims; the memory bank is a map, not a substitute for the code. Update the relevant memory-bank page when behavior, commands, or architecture change.

## Changes

- Keep changes focused. Do not treat generated demo movements as real financial data or introduce persistence without a request. See [routes.py](../../backend/app/routes.py).
- Keep API models and the frontend movement type compatible when changing fields or literal values. The dashboard fetches `/api/metrics` and computes its own KPIs; other metrics routes are not currently dashboard dependencies. See [App.tsx](../../frontend/src/App.tsx), [financial-types.ts](../../frontend/src/lib/financial-types.ts), and [routes.py](../../backend/app/routes.py).
- Preserve inclusive date filters, chronological movement ordering, and existing aggregation and zero-income behavior unless a task explicitly changes them. Test changed calculations and API behavior at their boundaries. See [routes.py](../../backend/app/routes.py) and [financial-utils.ts](../../frontend/src/lib/financial-utils.ts).
- Follow nearby TypeScript/React and Python patterns rather than imposing a new formatter. Put dashboard presentation in dashboard components, shared financial calculations and types in `frontend/src/lib`, and API route logic and Pydantic response models in `backend/app/routes.py`. Reuse the existing UI primitives and `cn` helper.
- Preserve visible loading, empty, and error states when changing data loading or charts. See [App.tsx](../../frontend/src/App.tsx) and [dashboard components](../../frontend/src/components/dashboard/).
- Do not assume the header's fixed period describes the generated data. The generator uses the current date. See [App.tsx](../../frontend/src/App.tsx) and [routes.py](../../backend/app/routes.py).

## Verification

- For frontend changes run the relevant tests and, when applicable, `npm --prefix frontend run lint` and `npm --prefix frontend run build`. For backend changes run `python -m pytest -q backend/tests` in an environment with [backend requirements](../../backend/requirements.txt) installed. Commands and setup are in [development.md](../../memory-bank/development.md).
- For cross-layer changes check both the API response shape and the consuming UI. Report any checks not run and observed failures rather than claiming success.
- The Vite proxy targets the Compose service name `backend`, not localhost. For a frontend running outside Compose, set `VITE_API_BASE_URL` to the browser-reachable backend origin. See [vite.config.ts](../../frontend/vite.config.ts) and [App.tsx](../../frontend/src/App.tsx).
- Do not commit credentials, dependency directories, or build outputs; see [.gitignore](../../.gitignore). Review the diff before committing.
