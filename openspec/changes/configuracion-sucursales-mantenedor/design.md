## Context

`co_sucursal` (schema `ccsuite_operaciones`, owned by `servicios-api-ope` / basePath `ope`) is already the sucursal source of truth consumed by Solicitudes, Traslado de Mercancía, and Usuarios (all via `sucursal.service.ts`'s `list()` → `GET /ope/sucursales`). Its Sequelize model (`CoSucursalModel`, `layers/database/nodejs/node_modules/database/src/model/models/cosucursal.model.ts`) already maps `sucu_activo` → `activo`, and the `CoSucursal` repository class already has working `guardar()` (create) and `editar()` (update) methods — they're just never called from any Lambda handler. The frontend's `Sucursal` interface (`src/app/core/models/solicitud.model.ts`) already declares `direccion?`, `activo?`, `code?`, `salesmanCode?` as optional fields (added for a previous `usuarios` feature slice), so no frontend model shape change is needed either.

This means the real gap is narrow: wire up 3 missing API endpoints on top of an already-complete data layer, and build one new frontend screen reusing this session's already-established Configuración/Operaciones CRUD-screen conventions (list + create/edit modal + status-toggle modal, see `configuracion/usuarios` and `operaciones/proveedores` as the two closest precedents).

## Goals / Non-Goals

**Goals:**
- Tenant admins can create, edit, and activate/deactivate sucursales from Configuración without engineering involvement.
- The existing `GET sucursales` endpoint and its active-only filtering behavior are preserved unchanged for Solicitudes/Traslado/Usuarios — they must keep seeing only active branches in their pickers.
- The new maintainer screen can see and toggle inactive sucursales (otherwise there'd be no way to reactivate one).

**Non-Goals:**
- No hard delete — this is a soft activo/inactivo toggle only, matching the `proveedores` maintainer's existing pattern and the user's explicit request ("con activo y desactivado").
- No changes to the unrelated `ventas`/`sale_sucursal` or `maestra`/`sucursales` tables — those are different schemas serving different consumers (POS/ventas mantenedores, product-catalog sucursal filters) and are out of scope.
- No consolidation of the three separate `sucursales` sources into one — that's a larger cross-service data-ownership question flagged as an open question below, not solved here.

## Decisions

1. **Extend `servicios-api-ope`, not `services-api-ventas`.** The `ventas`/`sale_sucursal` table already has a `mantenedores/sucursal` folder with `guardarSucursal`/`guardarSucursales` endpoints, but its Sequelize model is minimal (`sucuId`, `nombre`, `codigo` — no `activo`, no update support, `save()` is `.create()`-only) and it isn't the table any other screen in this app actually reads from today. Building on `ope`/`co_sucursal` instead means zero new tables, zero migrations, and immediate consistency with Solicitudes/Traslado/Usuarios's existing sucursal picker data. Confirmed with the user before starting.

2. **New `listarMantenedor()` model method instead of changing `listarAll()`/`listar()`'s filter.** Both existing methods hardcode `where: { activo: true }` (or the SQL-literal equivalent) and are actively relied on by Solicitudes/Traslado/Usuarios pickers, which must never show an inactive sucursal as selectable. Rather than adding an optional parameter that risks a call-site forgetting to pass `includeInactive: false` (a footgun), a distinctly-named method makes the "returns everything, including inactive" contract explicit at the call site and impossible to invoke by accident from the three existing consumers.

3. **Endpoint shape mirrors `proveedores`, the closest existing "maintainer" analog**: `POST sucursales` (create), `PATCH sucursales/{sucuId}` (full-field edit — using a path param, matching this resource's own existing `GET sucursales/{sucuId}` convention, rather than `proveedores`' body-only `PATCH proveedores`), `PATCH sucursales/{sucuId}/status` (toggle `activo`, no body — same shape as `changeStatusProveedor`). A new `GET sucursales/mantenedor` (or equivalent distinctly-named path) backs the maintainer list, calling `listarMantenedor()`.

4. **Frontend `SucursalService` gains `create()`, `update()`, `changeStatus()`, and `listForMaintenance()`** (naming to be finalized during implementation to match the codebase's existing verb conventions), directly modeled on `proveedor.service.ts`'s method shapes. The existing `list()` (→ `GET sucursales`, active-only) is untouched so every current consumer keeps working exactly as today.

5. **New screen structure**: `src/app/private/configuracion/sucursales/` with `sucursales-list.page.ts/html`, `sucursal-form-modal.ts/html` (create + edit, reusing one modal component the way `usuario-form-modal` does), and `sucursal-status-modal.ts/html` (activate/deactivate confirmation, mirroring `proveedor-status-modal`). List page styled with the same D5 glass-card table + D6 button conventions already applied across every other reworked Configuración/Operaciones screen this session (breadcrumb, header+subtitle, initials/icon-avatar cell if useful, colored Activo/Inactivo pill, icon-button row actions).

6. **Route + sidebar**: new `sucursales` entry in `configuracion.routes.ts`, `roleGuard`-gated `['admin', 'product_manager']` — same gate as every sibling Configuración screen except the intentionally-ungated `usuarios`. New `<a>` + `data-testid="nav-link-config-sucursales"` added inside `layout.html`'s existing `@if (allowedFor(['admin', 'product_manager']))` block in the Configuración section, alongside Tenant Users/Products/Branding/SAP/Auth Config. New `layout.spec.ts` assertions added to the existing gated/ungated testid lists.

## Risks / Trade-offs

- **[Risk] Three separate "sucursales" tables across microservices is a pre-existing architectural inconsistency this change does not fix.** → Mitigation: explicitly scoped as a non-goal; the `ope` table is the correct target because it's what the rest of the app already reads, and consolidating three schemas is a much larger, separately-scoped effort if ever needed.
- **[Risk] `CoSucursal.editar()`'s current signature accepts an untyped `any` payload with no server-side validation of which fields are mutable** (e.g., nothing stops a client from flipping `activo` through the generic update endpoint too, bypassing the dedicated status endpoint). → Mitigation: the new `updateSucursal` handler should whitelist/strip `activo` from its request body before calling `editar()`, so status changes only ever happen through `changeStatusSucursal` — keeps the two concerns (edit fields vs. toggle status) cleanly separated, matching how `proveedores` already does it.
- **[Risk] No existing test coverage on `CoSucursal`'s model methods (`guardar`/`editar`/`listarAll`) to regression-check against.** → Mitigation: new Lambda handler tests (matching this repo's backend testing conventions) should cover the new endpoints directly; existing `listarAll()`/`listar()` behavior is left untouched so no regression risk there.

## Migration Plan

No database migration required. Deploy is additive-only: new Lambda functions + `serverless.yml` entries on `servicios-api-ope`, deployed the same way as any other endpoint addition to that service (`serverless deploy --stage qa`, then production). No rollback complexity beyond removing the new functions, since nothing existing is modified server-side. Frontend ships as a new route + sidebar entry, safe to deploy independently of the backend (the "Mantenedor de Sucursales" link simply 404s against old backend until both are live — acceptable given this is an internal admin screen, not a public-facing flow).

## Open Questions

- Should the three separate sucursales tables (`ventas`/`sale_sucursal`, `ope`/`co_sucursal`, `maestra`/`sucursales`) eventually be consolidated or kept in sync (e.g., via an event/sync job)? Out of scope here, flagged for a future architectural discussion.
- Exact final endpoint/method names (`listarMantenedor` vs. `listAll` vs. a query-param variant) — left flexible for implementation to align with whatever naming convention feels most consistent once the handler is written; the *behavioral* contract (active-only vs. all-rows are two distinct, never-conflatable call paths) is the part that's fixed by this design.
