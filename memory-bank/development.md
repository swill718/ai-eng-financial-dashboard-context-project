# Development and file guide

Run commands below from the repository root. [Compose](../docker-compose.yml) builds both services and publishes frontend 5173, backend 8000, and backend debugger 5678:

```bash
docker compose up --build
```

Open `http://localhost:5173`; backend health and API docs are at `http://localhost:8000/health` and `http://localhost:8000/docs`. The backend container runs Uvicorn with reload under debugpy, listening on all interfaces ([backend/Dockerfile](../backend/Dockerfile)); the debug port should not be exposed to untrusted networks. Compose uses bind mounts and a separate frontend `node_modules` volume. Service startup order does not ensure backend readiness.

For running directly on the host instead, use a Python environment with [requirements.txt](../backend/requirements.txt) installed and Node compatible with [frontend/Dockerfile](../frontend/Dockerfile) (Node 24):

```bash
python -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements.txt
backend/.venv/bin/python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
```

In another terminal:

```bash
npm ci --prefix frontend
VITE_API_BASE_URL=http://127.0.0.1:8000 npm --prefix frontend run dev -- --host 127.0.0.1 --port 5173
```

The explicit base is necessary in this host-only setup because the default proxy target is the Compose hostname `backend`, not localhost ([vite.config.ts](../frontend/vite.config.ts)). The base is embedded in Vite's client code; use a browser-reachable origin, not a secret. The backend permits cross-origin requests ([main.py](../backend/app/main.py)).

## Checks

```bash
backend/.venv/bin/python -m pytest -q backend/tests
npm --prefix frontend test
npm --prefix frontend run lint
npm --prefix frontend run build
```

The backend tests use FastAPI's TestClient ([test_routes.py](../backend/tests/test_routes.py)); frontend Vitest tests cover calculations and formatting ([financial-utils.test.ts](../frontend/src/lib/financial-utils.test.ts)). Scripts are in [package.json](../frontend/package.json). Backend dependencies are unpinned; frontend dependencies are locked by [package-lock.json](../frontend/package-lock.json). See [verification.md](../verification.md) for what was actually checked in this handover.

## File map

| Path | Purpose |
| --- | --- |
| [AGENTS.md](../AGENTS.md), [.agents/rules/](../.agents/rules/) | Entry guidance and project-specific agent rules; `.agents/skills/` is currently absent. |
| [status.md](./status.md), [practices-audit.md](../practices-audit.md), [verification.md](../verification.md) | Current priorities, evidence-based practices audit, and historical verification trail. |
| [docker-compose.yml](../docker-compose.yml), [backend/Dockerfile](../backend/Dockerfile), [frontend/Dockerfile](../frontend/Dockerfile) | Development containers, ports, mounts, and launch commands. |
| [backend/app/main.py](../backend/app/main.py), [routes.py](../backend/app/routes.py) | FastAPI setup, generated demo data, response models, filters and analytics. |
| [backend/tests/conftest.py](../backend/tests/conftest.py) | Adds the backend root to Python's import path for tests. |
| [frontend/src/App.tsx](../frontend/src/App.tsx), [dashboard/](../frontend/src/components/dashboard/) | Fetch/state orchestration and dashboard presentation. |
| [financial-types.ts](../frontend/src/lib/financial-types.ts), [financial-utils.ts](../frontend/src/lib/financial-utils.ts), [mock-data.ts](../frontend/src/lib/mock-data.ts) | Client types, aggregation/formatting, and unused static sample data. |
| [ui/](../frontend/src/components/ui/), [utils.ts](../frontend/src/lib/utils.ts), [components.json](../frontend/components.json) | Card/skeleton primitives, Tailwind class merging, and shadcn-style generator configuration. |
| [index.css](../frontend/src/index.css), [vite.config.ts](../frontend/vite.config.ts), [tsconfig files](../frontend/tsconfig.json), [eslint.config.js](../frontend/eslint.config.js) | Theme and Tailwind, dev proxy/alias, TypeScript project configuration, and lint rules. |
| [frontend/public/favicon.svg](../frontend/public/favicon.svg), [frontend/src/assets/hero.png](../frontend/src/assets/hero.png) | Image assets; the HTML references the favicon, while no tracked source imports the hero image. |
| [.gitignore](../.gitignore), [frontend/.gitignore](../frontend/.gitignore) | Exclude local environments, dependencies, caches, and generated outputs. |
