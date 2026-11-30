# Current status

Source reviewed on 2026-11-30; checks below are historical, not rerun on that date.

- **Product:** A demo dashboard consumes generated, in-memory movements, not a persistent ledger. See [product.md](./product.md) and [routes.py](../backend/app/routes.py).
- **Handover:** The data flow, development setup, agent rules, and [practices audit](../practices-audit.md) are documented.
- **Last recorded checks:** On 2026-11-21, backend and frontend tests, frontend lint and build, Compose configuration, and host HTTP smoke checks passed. Browser interaction and Compose startup were not tested; see [verification.md](../verification.md) for details and the historical dependency warning.

## Ranked next priorities

1. Replace the fixed dashboard period with the actual data range; the current label can misrepresent the metrics. See [App.tsx](../frontend/src/App.tsx).
2. Fix and test date-only month grouping across timezones; current local date getters can move boundary dates into the wrong month. See [financial-utils.ts](../frontend/src/lib/financial-utils.ts).
3. Validate API responses before calculating dashboard metrics; TypeScript types do not validate JSON at runtime. See [App.tsx](../frontend/src/App.tsx).
4. Restrict the development debugger's network exposure before using the container outside a trusted environment. See [backend/Dockerfile](../backend/Dockerfile) and [docker-compose.yml](../docker-compose.yml).
5. Recheck dependency advisories and run a real Compose startup and browser smoke test; the last recorded checks did not cover those runtime paths. See [verification.md](../verification.md).
