## Why

The Configuración module currently has no way to create, edit, or deactivate sucursales (branches) from the UI — `sucursal.service.ts` only exposes a read-only `list()` call. On the backend, the `CoSucursal` database model (`servicios-api-ope`, table `co_sucursal`, schema `ccsuite_operaciones` — already the sucursal source of truth for Solicitudes, Traslado de Mercancía, and Usuarios) **already has** an `activo` column (`sucu_activo`) and already-implemented `guardar()` (create) and `editar()` (update) model methods, but the API layer never exposed them: `servicios-api-ope/src/api/sucursales/serverless.yml` only wires up `GET sucursales` (which hardcodes `where: activo = true`, hiding inactive rows) and `GET sucursales/{sucuId}`. This blocks tenant admins from managing their own branch list without engineering involvement, even though the data layer is already 90% there.

## What Changes

- **Backend** (`servicios-api-ope`, `ccsuit-operaciones-serv`): no schema migration needed (`activo` already exists). Add `createSucursal` (POST), `updateSucursal` (PATCH), and `changeStatusSucursal` (PATCH .../status) Lambda handlers + `serverless.yml` entries, calling the already-existing `CoSucursal.guardar()`/`.editar()` model methods — mirroring the existing `proveedores` maintainer's shape (`POST proveedores`, `PATCH proveedores`, `PATCH proveedores/{provId}/status`). Add a new `CoSucursal.listarMantenedor()` model method (or an optional query param on the existing list) that returns sucursales regardless of `activo`, since a maintainer screen must show inactive rows to be able to reactivate them — the existing `listarAll()`/`listar()` both hardcode `activo = true` and stay unchanged for their current callers (Solicitudes/Traslado/Usuarios pickers, which should keep only offering active branches).
- **Frontend** (`03-frontEnd`): extend `sucursal.service.ts` with `create()`, `update()`, and `changeStatus()` methods (same pattern as `proveedor.service.ts`), and a separate maintainer-scoped `listAll()` (or a `soloActivas` flag) so the new screen can see inactive rows while every existing consumer keeps getting active-only results. Add a new "Mantenedor de Sucursales" screen under Configuración (list + create/edit modal + activate/deactivate toggle), styled per this codebase's established D5/D6 glass-card conventions. Add the new route (`/private/configuracion/sucursales`, gated `['admin', 'product_manager']` like its Configuración siblings) and a new sidebar entry under the Configuración section in `layout.html`.
- No changes to the already-existing Configuración screens (Productos, Branding, SAP Integration, Auth Config, Tenant Users, Usuarios) — confirmed during scoping that these are already implemented, routed, and present under the Configuración sidebar section; this change only adds Sucursales alongside them.

## Capabilities

### New Capabilities
- `sucursales-mantenedor`: full CRUD management of sucursales (branches) — create, edit, list, and activate/deactivate — exposed both as backend endpoints on `servicios-api-ope` and as a new Configuración screen in the frontend.

### Modified Capabilities
(none — no existing spec capabilities exist yet in this repo to modify)

## Impact

- **Backend repo** (`16-CC_SUITE_SERVICES`, service `servicios-api-ope`):
  - No DB migration (`sucu_activo` column already exists on `co_sucursal`).
  - `layers/database/nodejs/node_modules/database/src/model/models/cosucursal.model.ts` — add a `listarMantenedor()` method (all rows, any `activo` value); `guardar()`/`editar()` are reused as-is.
  - `servicios-api-ope/src/api/sucursales/` — new `createSucursal`, `updateSucursal`, `changeStatusSucursal` handlers + `serverless.yml` entries; new `listSucursalesMantenedor` (or a query-param variant of the existing `listSucursales`) to serve the maintainer screen's all-rows view.
- **Frontend repo** (`03-frontEnd`):
  - `src/app/core/services/sucursal.service.ts` and its model (`Sucursal` interface, wherever currently declared) — add `activo`, `create()`, `update()`, `changeStatus()`.
  - New `src/app/private/configuracion/sucursales/` screen set (list page + form modal + status modal), mirroring `configuracion/usuarios` and `operaciones/proveedores` structurally.
  - `src/app/private/configuracion/configuracion.routes.ts` — new `sucursales` route.
  - `src/app/private/layout/layout.html` (+ `layout.ts` if a new role-gate key is needed) and `layout.spec.ts` — new sidebar entry + test coverage.
- No impact to Operaciones, Traslado de Mercancía, or Usuarios screens' existing read-only `GET sucursales` consumption — response shape only gains a field, not a breaking change.
