# Practices audit

Source review on 2026-11-30. This is a focused handover audit, not a security or dependency audit. See the [verification trail](./verification.md) for previous checks and their limits.

## Good practices

1. **Explicit API contract:** [routes.py](./backend/app/routes.py) uses Pydantic models and literal types; [financial-types.ts](./frontend/src/lib/financial-types.ts) mirrors the movement fields. Keep both sides in sync when changing the contract.
2. **Inclusive filtering is tested:** [routes.py](./backend/app/routes.py) includes both date boundaries, and [test_routes.py](./backend/tests/test_routes.py) tests the boundary behavior. Preserve this contract when extending filters.
3. **Financial calculations are centralized:** [financial-utils.ts](./frontend/src/lib/financial-utils.ts) owns KPI and monthly calculations, including the zero-income guard; [financial-utils.test.ts](./frontend/src/lib/financial-utils.test.ts) tests these behaviors. Reuse these helpers rather than duplicating calculations in components.
4. **Fetch failures are visible:** [App.tsx](./frontend/src/App.tsx) checks the HTTP status and renders an error message when loading fails. Preserve the error and loading states when changing the data flow.
5. **Reproducible frontend install and checks:** [package-lock.json](./frontend/package-lock.json) locks the frontend dependency tree, while [package.json](./frontend/package.json) provides test, lint, and build scripts. Use the documented commands in [development.md](./memory-bank/development.md).

## Risky practices

1. **Misleading period:** [App.tsx](./frontend/src/App.tsx) displays `2024 - Full Year`, but [routes.py](./backend/app/routes.py) generates dates relative to today. Derive the label from the displayed data before presenting it as an actual reporting period.
2. **Timezone-sensitive grouping:** [financial-utils.ts](./frontend/src/lib/financial-utils.ts) parses date-only strings and groups with local date getters; dates near month boundaries can shift in some timezones. Use consistent date-only semantics and test month boundaries in multiple timezones.
3. **Unvalidated client response:** [App.tsx](./frontend/src/App.tsx) treats response JSON as `FinancialMovement[]` without runtime validation. Validate the response at the boundary and surface invalid data rather than computing misleading metrics.
4. **Environment-specific API wiring:** [vite.config.ts](./frontend/vite.config.ts) proxies to the Compose hostname `backend`, which is not the normal host-run backend address. Follow the explicit host setup in [development.md](./memory-bank/development.md) and verify both deployment paths.
5. **Exposed development debugger:** [backend/Dockerfile](./backend/Dockerfile) listens for debugpy on all interfaces, and [docker-compose.yml](./docker-compose.yml) publishes port 5678. Restrict its exposure to trusted development environments; do not use this configuration as a production deployment.
