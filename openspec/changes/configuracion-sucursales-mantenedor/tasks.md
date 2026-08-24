## 0. Setup: Create Feature Branches (MANDATORY - FIRST STEP)

- [ ] 0.1 In `16-CC_SUITE_SERVICES`, verify current branch state (`git status`, `git branch --show-current`); create feature branch `feature/configuracion-sucursales-mantenedor-backend` from the most recent up-to-date branch
- [ ] 0.2 In `03-frontEnd`, verify current branch state; create feature branch `feature/configuracion-sucursales-mantenedor` from the most recent up-to-date branch
- [ ] 0.3 Confirm both repos are clean and on the new branches before any code changes

## 1. Backend: Database layer — `listarMantenedor()` (TDD)

- [ ] 1.1 Write a failing unit test for `CoSucursal.listarMantenedor()` asserting it returns rows regardless of `activo` (both `true` and `false`), unlike `listarAll()`/`listar()`
- [ ] 1.2 Implement `listarMantenedor()` on the `CoSucursal` class (`layers/database/nodejs/node_modules/database/src/model/models/cosucursal.model.ts`), ordered by `nombre` for consistency with `listarAll()`
- [ ] 1.3 Confirm `listarAll()` and `listar()` are untouched and their existing tests (if any) still pass — these must keep returning only `activo = true` rows for Solicitudes/Traslado/Usuarios

## 2. Backend: `servicios-api-ope` endpoints (TDD)

- [ ] 2.1 Write failing handler unit test for `listSucursalesMantenedor` (new `GET sucursales/mantenedor` route) asserting it calls `listarMantenedor()` and returns all rows
- [ ] 2.2 Implement `listSucursalesMantenedor` handler + `serverless.yml` entry under `servicios-api-ope/src/api/sucursales/`
- [ ] 2.3 Write failing handler unit test for `createSucursal` (`POST sucursales`) asserting it calls `CoSucursal.guardar()` with the request body and returns the created record, defaulting `activo` to `true` when omitted
- [ ] 2.4 Implement `createSucursal` handler + `serverless.yml` entry
- [ ] 2.5 Write failing handler unit test for `updateSucursal` (`PATCH sucursales/{sucuId}`) asserting it calls `CoSucursal.editar()` with the request body **minus any `activo` field** (whitelist/strip `activo` before passing to `editar()`, per design.md's risk mitigation), and returns the updated record
- [ ] 2.6 Implement `updateSucursal` handler + `serverless.yml` entry
- [ ] 2.7 Write failing handler unit test for `changeStatusSucursal` (`PATCH sucursales/{sucuId}/status`) asserting it toggles `activo` via `CoSucursal.editar()` and returns the updated record, independent of the other edit fields
- [ ] 2.8 Implement `changeStatusSucursal` handler + `serverless.yml` entry
- [ ] 2.9 Write failing handler tests for validation/error cases: create without `nombre` (400), update/status-change on a non-existent `sucuId` (404)
- [ ] 2.10 Implement the corresponding validation/error handling in the 3 new handlers

## 3. Backend: Review and Update Existing Unit Tests (MANDATORY)

- [ ] 3.1 Review all existing tests referencing `CoSucursal`, `listSucursales`, `getById` (sucursales) for any assumptions broken by this change (there should be none, since `listarAll()`/`listar()`/`getById` are untouched) — update only if a genuine regression is found

## 4. Backend: Run Unit Tests and Verify Database State (MANDATORY)

- [ ] 4.1 Capture pre-test database baseline for `co_sucursal` (row count, and the specific test sucursal(s) that will be created/updated during testing)
- [ ] 4.2 Run targeted unit tests for `CoSucursal` model and the 3 new/1 modified `sucursales` handlers
- [ ] 4.3 Run the required broader backend unit test suite for `servicios-api-ope`
- [ ] 4.4 Verify post-test database state matches the pre-test baseline (unit tests must not leave residual data — confirm mocking/test-DB isolation, not a real DB write)
- [ ] 4.5 Create report `openspec/changes/configuracion-sucursales-mantenedor/reports/YYYY-MM-DD-step-4-unit-test-and-db-verification.md` documenting commands executed, pass/fail counts, and DB state comparison
- [ ] 4.6 Mark this step complete only after tests pass and the report exists

## 5. Backend: Manual Endpoint Testing with curl (MANDATORY — AGENT MUST EXECUTE)

- [ ] 5.1 Ensure the `servicios-api-ope` local server (`serverless offline` or equivalent) is running; note current `co_sucursal` row count as the restoration baseline
- [ ] 5.2 `curl -X GET` the new `sucursales/mantenedor` endpoint; verify it returns both active and inactive rows (seed one inactive test row first if none exists)
- [ ] 5.3 `curl -X POST sucursales` with a valid test payload (`nombre` required); verify 200/201 and the created record in the response; note the new `sucuId` for cleanup
- [ ] 5.4 `curl -X PATCH sucursales/{sucuId}` updating `nombre`/`direccion` on the test record created in 5.3; verify the response reflects the update and `activo` is unchanged
- [ ] 5.5 `curl -X PATCH sucursales/{sucuId}/status` on the test record; verify `activo` toggles in the response; toggle again to confirm reactivation also works
- [ ] 5.6 Test error cases: `POST sucursales` with no `nombre` (expect 400), `PATCH sucursales/{nonexistent-id}` (expect 404), `PATCH sucursales/{nonexistent-id}/status` (expect 404)
- [ ] 5.7 **Restore database state**: delete (or hard-clean via direct DB access, since there is no delete endpoint by design) the test sucursal record created in 5.3, confirm `co_sucursal` row count matches the 5.1 baseline
- [ ] 5.8 Document all curl commands, responses, and the cleanup action in `openspec/changes/configuracion-sucursales-mantenedor/reports/YYYY-MM-DD-step-5-curl-endpoint-verification.md`

## 6. Frontend: `SucursalService` CRUD methods (TDD)

- [ ] 6.1 Write failing tests in `sucursal.service.spec.ts` for `create()`, `update()`, `changeStatus()`, and a maintainer-scoped `listAll()` (all rows), asserting correct HTTP method/URL/body against `environment.APIS.OPERACIONES`
- [ ] 6.2 Implement the 4 new methods on `SucursalService`, keeping the existing `list()` (active-only) untouched

## 7. Frontend: Mantenedor de Sucursales screen (TDD)

- [ ] 7.1 Write failing tests for `sucursales-list.page.ts` (loads via `listAll()`, renders Activo/Inactivo pill, wires create/edit/status-toggle actions)
- [ ] 7.2 Implement `src/app/private/configuracion/sucursales/sucursales-list.page.ts`/`.html`, styled per the established D5 glass-card table + D6 button conventions (breadcrumb, header+subtitle, icon-avatar or plain cell per data availability, colored Activo/Inactivo pill, icon-button row actions)
- [ ] 7.3 Write failing tests for `sucursal-form-modal` (create + edit modes, required `nombre` validation)
- [ ] 7.4 Implement `sucursal-form-modal.ts`/`.html`, mirroring `usuario-form-modal`'s create/edit dual-mode pattern
- [ ] 7.5 Write failing tests for `sucursal-status-modal` (activate/deactivate confirmation)
- [ ] 7.6 Implement `sucursal-status-modal.ts`/`.html`, mirroring `proveedor-status-modal`
- [ ] 7.7 Add the `sucursales` route to `configuracion.routes.ts`, gated with `roleGuard` + `data.roles: ['admin', 'product_manager']`, matching its Configuración siblings
- [ ] 7.8 Add the new sidebar link (`data-testid="nav-link-config-sucursales"`, label "Mantenedor de Sucursales") inside `layout.html`'s existing `@if (allowedFor(['admin', 'product_manager']))` block in the Configuración section
- [ ] 7.9 Update `layout.spec.ts`: add `nav-link-config-sucursales` to the `GATED_LINK_TESTIDS` list and confirm the existing gated/ungated assertions still pass

## 8. Frontend: Review and Update Existing Unit Tests (MANDATORY)

- [ ] 8.1 Review `sucursal.service.spec.ts` and any page spec that consumes `SucursalService.list()` (Solicitudes/Traslado/Usuarios screens) to confirm they're unaffected by the new methods
- [ ] 8.2 Update `layout.spec.ts` per 7.9 and confirm all existing gated/ungated link assertions still pass unmodified otherwise

## 9. Frontend: Run Unit Tests and Verify (MANDATORY)

- [ ] 9.1 Run targeted tests for `sucursal.service.spec.ts`, the new `sucursales/` screen specs, and `layout.spec.ts`
- [ ] 9.2 Run the full frontend unit test suite (`ng test`) and confirm no regressions beyond the pre-existing, unrelated `app.spec.ts` title-check failure
- [ ] 9.3 Create report `openspec/changes/configuracion-sucursales-mantenedor/reports/YYYY-MM-DD-step-9-frontend-unit-test-verification.md` with pass/fail counts and runtime

## 10. E2E Verification with Browser Automation (MANDATORY — AGENT MUST EXECUTE)

*(This environment provides the `claude-in-chrome` browser automation MCP tools rather than Playwright MCP; the same mandatory E2E verification is performed with those tools instead.)*

- [ ] 10.1 Ensure both the frontend dev server and the `servicios-api-ope` backend (pointed at a QA/dev environment or local `serverless offline`) are running
- [ ] 10.2 Using `claude-in-chrome`, navigate to `/private/configuracion/sucursales` as a user with `admin` or `product_manager` role; verify the Mantenedor de Sucursales list renders with both active and inactive rows
- [ ] 10.3 Create a new test sucursal through the UI form; verify it appears in the list as Activo
- [ ] 10.4 Edit the test sucursal's nombre/direccion; verify the change persists and Activo status is unchanged
- [ ] 10.5 Deactivate the test sucursal via the status toggle; verify it now shows Inactivo in the maintainer list, and separately verify (e.g. in Solicitudes' sucursal picker) that it no longer appears there
- [ ] 10.6 Reactivate the test sucursal; verify it shows Activo again and reappears in the Solicitudes picker
- [ ] 10.7 Test the required-field validation error (submit the create form with no nombre) and confirm the error displays
- [ ] 10.8 Clean up: remove the test sucursal's data via the backend (no delete endpoint by design — direct DB cleanup, matching Step 5.7's approach) and confirm database state is restored
- [ ] 10.9 Document the workflow and outcomes in `openspec/changes/configuracion-sucursales-mantenedor/reports/YYYY-MM-DD-step-10-e2e-verification.md`

## 11. Update Technical Documentation (MANDATORY)

- [ ] 11.1 Update `docs/api-spec.yml` with the 4 new/modified `servicios-api-ope` `sucursales` endpoints (`GET sucursales/mantenedor`, `POST sucursales`, `PATCH sucursales/{sucuId}`, `PATCH sucursales/{sucuId}/status`)
- [ ] 11.2 Update `docs/data-model.md` if it documents `co_sucursal`/`Sucursal`, noting the now-exposed `activo` field and CRUD capability
- [ ] 11.3 Archive this change per the standard OpenSpec archive flow once all tasks above are verified complete
