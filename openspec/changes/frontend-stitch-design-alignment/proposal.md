## Why

The Stitch project [CC Suite — Back Office](https://stitch.withgoogle.com/projects/11007884137226839416) generated a reference set of 29 screens covering every module of `03-frontEnd`, refining the app's existing glassmorphism design language (stat-card dashboards, denser table/badge conventions, refined form/modal layouts) beyond what `frontend-tenant-theming-refresh` and `frontend-forms-organic-redesign` established. The live app should be brought in line with these Stitch-approved components so the two no longer diverge. Separately, Stitch's Inventario Dashboard screen proposes KPI stat cards and charts (Stock Total, Valor Inventario, Bajo Stock, per-branch counts, exhibición breakdown, growth trend) that have no backing data today — this needs to be resolved as part of adopting that screen, not deferred silently.

## What Changes

- Treat Stitch project `projects/11007884137226839416` as the visual reference of record for `03-frontEnd`; each of its 29 screens maps 1:1 to an existing route/component in the app (see `docs/stitch-screen-export.md` for the mapping).
- Update component templates/styles across all 6 modules (Público, Operaciones, Órdenes de Compra, Inventario, Mermas, Configuración) to match the Stitch screens' concrete layout/spacing/component choices, reusing the existing CSS-custom-property-backed brand tokens (`brand-primary`/`brand-secondary`/`brand-accent`) rather than hardcoding Stitch's sample hex values.
- Introduce the stat-card dashboard pattern (KPI card with value + trend indicator, chart-container card) proposed by Stitch for the Inventario Dashboard (`/private/inventario`), currently a route with no sidebar entry point and, per this change, no populated data.
- **BREAKING (data availability)**: none of the Inventario Dashboard's proposed metrics (Stock Total, Valor Inventario, Bajo Stock, Conteos por Local, Exhibidos, Crecimiento) are served by any existing `16-CC_SUITE_SERVICES` endpoint — confirmed by inventory of `inventario-api` and `services-api-maestra` (all existing endpoints return raw record lists or single-branch/single-record scalars, never cross-branch aggregates or time-series). New backend aggregate endpoint(s) are required to populate this screen with real data.
- Add a new `inventario-api` capability (backend) exposing the aggregate/summary data the dashboard needs, backed by new SQL aggregate queries against `ccsuite_inventario`.

## Capabilities

### New Capabilities
- `frontend-stitch-visual-alignment`: Update `03-frontEnd` component templates/styles across all modules to match the components and layouts proposed in Stitch project `11007884137226839416`, using the app's existing tenant-configurable design tokens.
- `inventory-dashboard-metrics`: New `16-CC_SUITE_SERVICES` (`inventario-api`) aggregate endpoint(s) providing stock value, low-stock count, per-branch counts, exhibition-location breakdown, and monthly growth trend, to back the Inventario Dashboard screen with real data.

### Modified Capabilities
(none — no existing spec-level requirements change; this refines implementation/visuals of already-shipped screens and adds a net-new dashboard data capability)

## Impact

- **Frontend (`03-frontEnd`)**: templates/styles for all 29 Stitch-mapped screens (see `docs/stitch-screen-export.md`); no routing or business-logic changes expected — this is a visual/component-structure alignment pass.
- **Frontend (`03-frontEnd`)**: `inventario-dashboard.page.ts`/`.html` gains real data bindings (stat cards + `app-apex-chart` series) instead of any placeholder/mock state, and needs a sidebar entry point added under the Inventario group (currently the dashboard route exists but isn't linked).
- **Backend (`16-CC_SUITE_SERVICES`)**: new endpoint(s) in `inventario-api` (e.g. `getDashboardStats`), new SQL aggregate queries against `ccsuite_inventario` (and `services-api-maestra` for stock pricing/valuation), new API Gateway route(s), new Jest unit tests.
- **Docs**: `docs/stitch-screen-export.md` remains the screen-to-Stitch mapping reference; no other living docs currently record `03-frontEnd`'s component conventions (confirmed in prior changes), so none require updates beyond this proposal's own artifacts.
