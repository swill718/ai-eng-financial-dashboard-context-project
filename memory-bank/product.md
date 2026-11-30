# Product and behavior

This is a demo financial overview, not a ledger: the [backend](../backend/app/routes.py) generates movements in memory on each request; there is no persistence in the tracked application code. It creates 30 movements for each of 12 calendar months, using seed 42 in the routes. The month is assigned to the current year if it is before today's month, otherwise to the previous year. Thus the dates shift with the current month even though the random sequence is seeded.

The [dashboard](../frontend/src/App.tsx) requests all movements from `/api/metrics`, computes metrics in the browser, and displays:

- Total income, total outcome, profit (income minus outcome), and profit margin (profit / income * 100, or 0 when income is not positive).
- Monthly income versus outcome and monthly profit-margin charts. Months are grouped and sorted by year and month; displayed currency is USD with no decimals and percentages have one decimal. See [financial-utils.ts](../frontend/src/lib/financial-utils.ts) and [dashboard components](../frontend/src/components/dashboard/).
- Loading skeletons, an error message on fetch failure, and chart empty states. There are no dashboard filter controls in [App.tsx](../frontend/src/App.tsx), even though the API offers filters.

The header displays the hard-coded `2024 - Full Year`, not the range of the generated movements ([App.tsx](../frontend/src/App.tsx)). The local [mock-data.ts](../frontend/src/lib/mock-data.ts) contains 2024 examples but is not imported by the dashboard; it is not the active data source. `computeMonthlyData` parses date-only strings with `new Date` and uses local date getters, so timezone can affect month grouping near a boundary ([financial-utils.ts](../frontend/src/lib/financial-utils.ts)).
