# Architecture and API

## Data flow

1. [index.html](../frontend/index.html) loads [main.tsx](../frontend/src/main.tsx), which mounts [App.tsx](../frontend/src/App.tsx).
2. `App` fetches `${VITE_API_BASE_URL}/api/metrics` (empty base by default), checks the HTTP status, and feeds the response to [financial-utils.ts](../frontend/src/lib/financial-utils.ts). It passes the resulting KPIs and monthly points to dashboard components, with Recharts for graphs.
3. In Compose, [Vite](../frontend/vite.config.ts) proxies `/api` to `http://backend:8000`. [main.py](../backend/app/main.py) configures FastAPI, CORS, and the router in [routes.py](../backend/app/routes.py).

The shared movement shape is `create_date` (ISO date), `amount`, `operation_type` (`income` or `outcome`), `category` (`suppliers`, `sales`, `operational`, `administrative`, or `others`), and `business_type` (`B2B` or `B2C`). Compare the Pydantic model in [routes.py](../backend/app/routes.py) with [financial-types.ts](../frontend/src/lib/financial-types.ts). Frontend response JSON is not runtime-validated.

## Routes

All routes below are GETs defined in [routes.py](../backend/app/routes.py); FastAPI serves interactive schema documentation at `/docs`.

| Route | Behavior and parameters |
| --- | --- |
| `/health` | Returns `{"status": "ok"}`. |
| `/api/metrics`, `/api/metrics/b2b`, `/api/metrics/b2c` | Chronological movements; optional inclusive `start_date`, `end_date`, `category`, and `operation_type`. The latter two paths restrict business type. |
| `/api/metrics/facets` | Available operation types, business types, categories, and generated minimum/maximum dates. |
| `/api/metrics/summary` | Totals and net grouped by `day`, ISO `week`, or `month` (default); optional date, category, operation and business type filters. |
| `/api/metrics/categories/top` | Totals by category; `operation_type` defaults to `outcome`, `limit` defaults to 5 and is bounded 1-20; accepts dates and business type. |
| `/api/metrics/comparison` | Requires `start_date` and `end_date`; compares net with the immediately preceding equally long inclusive period. Optional business type; percentage delta is null when previous net is zero. |
| `/api/metrics/alerts` | Flags outcomes strictly above the average of prior grouped periods by more than `threshold` (default 0.3); accepts grouping, dates and business type. Baselines at or below zero do not produce alerts. |

These additional routes are not used by the current UI. Date bounds are inclusive; no explicit reversed-range validation is present. See [backend tests](../backend/tests/test_routes.py) for current coverage.
