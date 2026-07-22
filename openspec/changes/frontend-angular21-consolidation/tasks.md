## 0. Setup: Create Feature Branch (MANDATORY - FIRST STEP)

- [x] 0.1 Create feature branch `feature/frontend-angular21-consolidation` from main
- [x] 0.2 Verify branch creation and current branch status

## 1. Scaffold `03-frontEnd` repo

- [x] 1.1 Initialize new repo `03-frontEnd` with an Angular 21 project (standalone bootstrap, no NgModules)
- [x] 1.2 Enable TypeScript strict mode (`strict`, `noImplicitAny`, `noImplicitReturns`) in `tsconfig.json`
- [x] 1.3 Configure Vitest (`@angular/build:unit-test` builder, `package.json` test script) as the test runner
- [x] 1.4 Embed Tailwind design tokens in a `<script>` block in `src/index.html` (primary `#1b4ddb`, accent `#4bd6fd`, Manrope/Inter/Hanken Grotesk fonts via Google Fonts, Material Symbols via CDN) — no `tailwind.config.js`
- [x] 1.5 Set up `environments/environment.ts` and `environment.prod.ts` pointing to `https://api-ccsuite.nexia.cl`
- [x] 1.6 Scaffold base folder structure: `core/{guards,interceptors,models,services}`, `private/`, `public/`, `shared/`
- [x] 1.7 Add `ngsw-config.json` and register the Angular Service Worker gated to the production build configuration only

## 2. Shared layout, auth, and guards (TDD)

- [x] 2.1 Write failing tests for `authInterceptor` (attach Bearer token; refresh-and-retry on 401)
- [x] 2.2 Implement `authInterceptor` against `core/interceptors/` until tests pass
- [x] 2.3 Write failing tests for role guards (`auth.guard.ts`, a parameterized role guard covering `admin`/`usuario`/`super_admin` and any other DB-defined role) asserting gating is resolved from JWT/API role data, not a hardcoded list
- [x] 2.4 Implement role guards using `usu_rol_id`/JWT role claims resolved dynamically until tests pass; do not hardcode the role set in guard logic
- [x] 2.5 Write failing tests for `LayoutComponent` (renders sidebar + navbar around routed content)
- [x] 2.6 Implement `LayoutComponent`, replacing `mf-cc-header`/`mf-cc-footer`/`mf-cc-aside-navbar`
- [x] 2.7 Implement `PerfilPanelComponent` as a signal-toggled overlay inside `LayoutComponent`

## 3. Shared ApexCharts wrapper (TDD)

- [x] 3.1 Write failing tests asserting ApexCharts is not loaded until `ApexChartComponent` is used
- [x] 3.2 Implement `shared/apex-chart/apex-chart.ts` with lazy import and `ngOnChanges` reactivity until tests pass

## 4. Port feature modules (one at a time, TDD, each validated before the next starts)

- [x] 4.1 Port Operaciones module from `cc-opeaciones-front`; write/port tests (Areas, Solicitudes incl. nueva/detalle, Proveedores incl. nuevo/editar/detalle — all with real service/model ports and TDD coverage). Live-API parity validation NOT done — no network access to `api-ccsuite.nexia.cl` from this environment; deferred to task 8.
- [x] 4.2 Port Inventario module from `cc-inventario-front`; write/port tests (dashboard w/ real ApexCharts usage, lista-inventario, lista-conteo, detalle-conteo). `salidas`/`request` sub-modules and `reportes` (dashboard duplicate) were initially flagged as possible gaps but, after tracing their actual API calls (see 4.2.1/4.2.2), confirmed to be duplicates of already-ported Mermas/Operaciones functionality — permanently dropped, no further Inventario porting needed. Live-API parity validation NOT done — deferred to task 8.
  - [x] 4.2.0 Confirmed `reportes` is dead/mock code (hardcoded chart data, e.g. `Enero: 62`, duplicating the real `dashboard` screen already ported) — permanently dropped, not tracked further.
  - [x] 4.2.1 ~~Port `salidas`~~ — CORRECTED after tracing actual service calls (superseding this task's earlier note that it was "not a duplicate"): `salidas`'s `detail`/`wastage-detail` screens are built entirely on `MermasService` hitting `GET/POST /registros` — the exact same endpoint the standalone Mermas module (`cc-mermas-front`, already fully ported as `03-frontEnd`'s `mermas/{lista,crear,detalle,editar}`) covers. It's the same data reached via a second menu path in the old Inventario micro-frontend, not a distinct feature. Permanently dropped, no port needed.
  - [x] 4.2.2 ~~Port `request`~~ — CORRECTED after tracing actual service calls (superseding this task's earlier note that it was "not a duplicate"): `request`'s `RequestService` hits `/solicitudes/getSolicitud`, `/solicitudes/listSolicitudes`, `/solicitudes/editSolicitud` — the same Solicitudes API the already-ported Operaciones module (`operaciones/solicitudes`) covers. Permanently dropped, no port needed.
- [x] 4.3 Port Órdenes de Compra module from `cc-oc-front`; write/port tests (list w/ seguimiento+histórico tabs, create form, detail — 3 priority screens per scope decision). 8 further screens (update, my-orders, revision, traslado, receipt, receptions, credit-notes, PDF) explicitly deferred. Live-API parity validation NOT done — deferred to task 8.
  - [x] 4.3.1 Port `update-purchase-order` (edit an existing OC) — largely re-derivable from `crear` once its form logic exists; reuses most of `OrdenCompraService.update`. TDD per project convention. Implemented as `editar/editar-orden-compra.page.ts` (route `editar/:id`), a deliberate close copy of `crear-orden-compra.page.ts` adapted to prefill from `getById` and PATCH via `update()` — not extracted into a shared form to avoid touching the already-shipped `crear` screen. SAP-specific `saveBorradorSap`/`sapErrorSetNull` workflow explicitly out of scope (per the module's original decision to drop those endpoints). No in-app entry point added yet (neither `lista` nor `detalle` link to `editar/:id`) — reachable by URL only; flagged for a follow-up if a UI link is wanted. Post-save navigates to the order's detail page. 13/13 new tests green, 400/400 suite green, build green.
  - [x] 4.3.2 Port `my-purchase-orders` (OC list filtered to current user) — reuse the `lista` table component with `usuId: authService.getCurrentUserId()` forced into the search filter. TDD per project convention. Implemented as `mis-ordenes/mis-ordenes-de-compra.page.ts` (route `mis-ordenes`), extending the shared `OrdenesCompraTablaComponent` with an optional `usuId` input (backward-compatible, existing behavior unchanged when unset). If `getCurrentUserId()` returns `null`, shows a fallback message instead of an unscoped all-users list. Simplification flagged: reused `lista`'s existing `incluirPendientes` semantics rather than the source's `incluirRechazadas` flag. 3 new table tests + dedicated page spec, 406/406 suite green, build green.
  - [x] 4.3.3 Port `purchase-order-revision` (approval/rejection workflow for privileged roles) — needs the `admin`/`super_admin` role-gating adaptation in place of the source's Keycloak `companyCharge`; read the source component fully before implementing (not sampled during original planning). TDD per project convention. Implemented as `revision/revision-list.page.ts` (route `revision`, forces `estadoId: 2`) + `revision/revision-detalle.page.ts` (route `revision/detalle/:id`, `emitir()`/`rechazar()` both plain `OrdenCompraService.update()` calls — no new service endpoint needed), both gated via `roleGuard` + `data.roles: ['admin','super_admin']` matching the existing `configuracion` routes pattern. Source's dead `canApprove` flag and dynamic `OcDialogComponent` dialog not ported — replaced with toast + `Router.navigateByUrl`. 18 new tests, 417/417 suite green, build green.
  - [x] 4.3.4 Port `traslado-mercancia` (warehouse-transfer sub-module: guías de despacho, solicitudes enviadas/recibidas) — sizeable sub-module with its own `.store.ts` pattern in the source; understand that pattern before porting, do not assume it matches the rest of OC's conventions. TDD per project convention. **Scoped as an MVP, not full parity**: implemented `traslado-mercancia/mis-solicitudes-traslado.page.ts` (route `traslado-mercancia/mis-solicitudes`) + `traslado-mercancia/detalle-solicitud-traslado.page.ts` (route `traslado-mercancia/detalle/:id`) — list + read-only detail of transfer requests sent by the current sucursal. Source's `.store.ts` cache pattern deliberately not ported (state lives in signals directly in the page components, matching this repo's convention). Sucursal resolved via explicit user selection (`SucursalService.list()`), same pattern already used in `crear`/`editar`. New `traslado-mercancia.service.ts`/`.model.ts`, endpoints rebased onto `environment.apiUrl` (unconfirmed against live backend, same caveat as other ported OC services). **Explicitly deferred as follow-up subtasks 4.3.4.1–4.3.4.3**, see below. 5 new spec files, suite green, build green.
    - [ ] 4.3.4.1 Port `nueva-solicitud` (create a new transfer request) from `traslado-mercancia/mis-solicitudes/nueva-solicitud/`.
    - [ ] 4.3.4.2 Port `solicitudes-recibidas` (receiving-branch approval/management workflow) — a sizeable sub-area of its own, has its own `.store.ts` and `gestionar-solicitud` flow; needs its own scoping pass before implementation.
    - [ ] 4.3.4.3 Port `guias-despachos` (dispatch-guide generation, list + detail) plus PDF generation (`generatePdf`) and email sending (`sendMail`) from `TMService`.
  - [x] 4.3.5 Port `receipt`/`receptions` (goods-receipt against an OC: validate, details, bills-vs-OC comparative, embedded credit-notes tab). TDD per project convention. **Dead-code finding**: source has two parallel implementations — `pages/receipt/` (PrimeNG, NgModule-based) is unrouted dead code (confirmed via `app-routing.module.ts`); `pages/receptions/` is the live module. Ported from `receptions/` only. **Scoped as an MVP**: `recepciones/recepciones-list.page.ts` (route `recepciones`) + `recepciones/recepcion-detalle.page.ts` (route `recepciones/detalle/:recepId`) hosting a signal-based tab switch between `recepcion-comparativa.ts` (bills-vs-OC) and `recepcion-notas-credito.ts` (read-only credit-notes tab, satisfies 4.3.6 below). New `recepcion.model.ts`/`recepcion.service.ts` (GET/list only). Deferred as follow-up subtasks 4.3.5.1–4.3.5.3 below. 23 new tests, 462/462 suite green, build green.
    - [ ] 4.3.5.1 Port `bills-oc-comparative/bill-admin` (admin editing of bills) and `bills-oc-comparative/comparative` (second, admin-facing comparative page, distinct from the read-only tab already ported).
    - [ ] 4.3.5.2 Port `validate/components/bills/bills.component.ts` (bills tab, skipped for time in the MVP pass).
    - [ ] 4.3.5.3 Any bill/credit-note editing (MVP is view-only throughout).
  - [x] 4.3.6 Port `credit-notes` (standalone credit-notes screen). TDD per project convention. Satisfied for the priority use case by the read-only credit-notes tab embedded in `recepcion-detalle.page.ts` (4.3.5) — list + PDF download via `S3Service`. The standalone full-CRUD `receptions/credit-notes/credit-notes.page.ts` management screen is explicitly deferred, see 4.3.6.1.
    - [ ] 4.3.6.1 Port the standalone `receptions/credit-notes/credit-notes.page.ts` (full CRUD credit-notes management, distinct from the read-only embedded tab already ported).
  - [ ] 4.3.7 Port `pdf-new-oc` (server-rendered PDF template used to generate the OC PDF HTML) — not a navigable screen; only needed if a generation flow (vs. the already-ported consume/download flow) is required.
  - [ ] 4.3.8 Fix the dead-code tracking filter bug from the source (`purchase-orders/tracking/filters/filters.component.ts` — non-functional stub already fixed in the `lista` screen at 4.3's initial pass) — carry the same real-filter pattern into any of 4.3.1–4.3.6 that reintroduce list/filter UI, so the bug isn't reintroduced.
- [x] 4.4 Port Mermas module from `cc-mermas-front`; write/port tests (lista, crear/nueva w/ quantity+edit modals, detalle, editar — full module, all 4 screens). Live-API parity validation NOT done — deferred to task 8.
- [x] 4.5 Port Configuración module from `cc-config-front`; write/port tests (usuarios, products, branding, sap-integration, auth-config, tenant-users — all 6 screens). Live-API parity validation NOT done — deferred to task 8.
- [x] 4.6 Port Auth screens (login, password recovery) from `mf-cc-auth` into `public/`; write/port tests. Google/Microsoft/Keycloak SSO intentionally not ported (no equivalent in the new JWT auth model). Forgot-password backend endpoint is an inferred path, not confirmed — see reports.

## 5. Navigation parity verification

- [x] 5.1 Enumerate every route reachable in the current single-spa shell (`microfrontend-layout.html`): `auth` (default), `private/inventario`, `private/operaciones`, `private/ordenes-compra`, `private/mermas`, `private/configuracion`
- [x] 5.2 Confirmed reachable in `03-frontEnd` at the same top-level paths: `private/inventario`, `private/operaciones/{areas,solicitudes,proveedores}`, `private/ordenes-compra`, `private/mermas`, `private/configuracion`. One deliberate path rename: the shell's `/auth` MF route became `/login` + `/forgot-password` (matching `authGuard`'s redirect target) rather than a literal `/auth` path — flagging as an intentional rename, not an oversight. Role gating: Configuración's 5 guarded leaf routes carry `data.roles: ['admin','product_manager']` matching source; `usuarios` has no guard, matching source (flagged in 4.5's reports as worth a second look). No other module had shell-level role gating in source (per-role behavior was handled in-component), matching current state.

## 6. Review and Update Existing Unit Tests (MANDATORY)

- [x] 6.1 Reviewed: the 4 platform-foundation specs (`frontend-monolith-app`, `frontend-shared-ui-kit`, `frontend-testing-vitest`, `frontend-pwa-service-worker`) describe the shell (standalone/signals/DI/strict mode, role guards, layout, auth interceptor, Tailwind, ApexCharts wrapper, Vitest conventions, PWA gating), all built and tested in sections 2-3; confirmed their specs (`role.guard.spec.ts`, `auth.guard.spec.ts`, `layout.spec.ts`, `apex-chart.spec.ts`) are intact and passing after all 6 module merges — no regressions introduced.
- [x] 6.2 No gaps found against those 4 specs; all requirements/scenarios they define were already covered when built in sections 2-3. (Module-specific coverage for the newly-ported business screens is tracked per-module in section 4, not against these 4 platform specs.)

## 7. Run Unit Tests and Verify State (MANDATORY)

- [ ] 7.1 Capture pre-test baseline: current live API responses used by the app (read-only reference snapshot, no DB owned by this repo)
- [ ] 7.2 Run targeted unit tests for each ported module
- [ ] 7.3 Run the full Vitest suite for `03-frontEnd`
- [ ] 7.4 Verify no unintended state was mutated on the live backend during test runs (tests must mock HTTP, not hit the real API)
- [ ] 7.5 Create report `openspec/changes/frontend-angular21-consolidation/reports/YYYY-MM-DD-step-7-unit-test-verification.md`
- [ ] 7.6 Mark this step complete only after tests pass and the report exists

## 8. Manual Endpoint Verification with curl (MANDATORY - AGENT MUST EXECUTE)

- [ ] 8.1 Confirm no new backend endpoints are introduced by this change (frontend-only consolidation)
- [ ] 8.2 For each ported module, use curl against `https://api-ccsuite.nexia.cl` to verify the existing GET endpoints the module depends on respond as expected (status + body shape)
- [ ] 8.3 Verify the auth flow endpoints (`login`, `refresh`) respond as expected via curl, matching what `authInterceptor` expects
- [ ] 8.4 Document all curl commands and responses in `openspec/changes/frontend-angular21-consolidation/reports/YYYY-MM-DD-step-8-endpoint-verification.md`
- [ ] 8.5 Confirm no data was mutated by these read-only checks (no cleanup required for GET-only verification)

## 9. E2E Testing with Playwright MCP (MANDATORY - AGENT MUST EXECUTE)

- [ ] 9.1 Ensure `03-frontEnd` dev server is running against the live API
- [ ] 9.2 Navigate to the application and verify login flow end-to-end
- [ ] 9.3 Exercise navigation across every ported module route, verifying `LayoutComponent` and role gating behave as specified
- [ ] 9.4 Verify a chart renders correctly through `ApexChartComponent` in at least one module that uses it
- [ ] 9.5 Verify the profile panel opens as an overlay without a route change
- [ ] 9.6 Document test scenarios and outcomes in `openspec/changes/frontend-angular21-consolidation/reports/YYYY-MM-DD-step-9-e2e-verification.md`

## 10. Documentation (MANDATORY)

- [ ] 10.1 Create `docs/frontend-standards-v2.md` documenting `03-frontEnd` conventions (structure, `inject()` DI, signals, Tailwind embedded config, ApexCharts wrapper, Vitest, PWA/service worker, auth interceptor)
- [ ] 10.2 Amend `docs/adr-frontend-architecture.md` with a "Superseded by `frontend-angular21-consolidation`" note and rationale
- [ ] 10.3 Update `CLAUDE_base.md` module/architecture tables once modules are ported and the old MF repos are scheduled for retirement

## 11. Production cutover (final step, after all modules validated)

- [ ] 11.1 Confirm go/no-go checklist (navigation parity, tests, endpoint verification, E2E verification, documentation) is fully green
- [ ] 11.2 Cut production traffic to `03-frontEnd`
- [ ] 11.3 Retire `cc-front-general` (root-config), SystemJS import maps, and the migrated `mf-cc-*` deploy pipelines
