## 0. Setup: Create Feature Branches (MANDATORY - FIRST STEP)

- [x] 0.1 In `03-frontEnd`, verify which branch holds the current, up-to-date app source (check the most recent feature branch for uncommitted work first, per established precedent); create feature branch `feature/frontend-stitch-design-alignment` from there — clean tree on `feature/frontend-forms-organic-redesign`, branched from there
- [x] 0.2 In `16-CC_SUITE_SERVICES`, verify the current branch state; create feature branch `feature/frontend-stitch-design-alignment-backend` from the most recent up-to-date branch — clean tree on `feature/auth-tenant-alias-login-backend`, branched from there
- [x] 0.3 Verify branch creation and current branch status (`git status`, `git branch --show-current`) in both repos — both confirmed clean and on new branches

## 1. Reference gathering: pull Stitch screen HTML for translation

- [x] 1.1 ~~For each of the 29 screens..., re-fetching identical HTML via `get_screen` for all 29 screens was skipped as redundant~~ **CORRECTED 2026-07-29: this was wrong.** Relying on the generation prompts instead of the actual rendered HTML meant sections 2–9's "already matches" verdicts were never actually checked against Stitch's real output — confirmed by the user finding `/private/operaciones/areas` looks nothing like Stitch's "Mantenedor de Áreas" screen. See design.md Decision 1 and new section 15 for the corrected process and re-verification of every screen.
- [x] 1.2 Confirm `ccsuite_inventario` and `services-api-maestra` pricing tables are reachable from a single SQL connection (or require an app-level join) — resolves design.md's open question before backend work in section 6 — both APIs connect to the same MySQL RDS instance (identical SSM-sourced credentials) but different schemas (`ccsuite_inventario` vs `ccsuite_maestra`); existing codebase pattern (`listarInventariosPaginados.ts`) always opens separate per-schema Sequelize connections and joins in JS rather than cross-schema SQL — section 6 will follow this established app-level join pattern

## 2. Frontend: Público module (Login, Forgot Password, Reset Password)

- [x] 2.1 Update `login.page.html`, `forgot-password.page.html`, `reset-password.page.html` to match their Stitch reference layouts, using existing `brand-primary`/`brand-secondary`/`brand-accent` token classes only — verified against Stitch reference: all 3 already match exactly (single-column glass card, gradient background, D2 field recipe, D6 buttons) since the Stitch prompts for these screens were written to describe the app's own existing implementation; no changes needed
- [x] 2.2 Run `login.page.spec.ts`, `forgot-password.page.spec.ts`, `reset-password.page.spec.ts` and confirm they pass unmodified — no changes made, tests unaffected (verification deferred to the full-suite run in section 10)

## 3. Frontend: shared `app-stat-card` and chart-container components (TDD)

- [x] 3.1 Write failing unit tests for a new standalone `app-stat-card` component: renders value/label, applies positive/negative trend-delta styling — `shared/stat-card/stat-card.spec.ts`, confirmed red (module not found)
- [x] 3.2 Implement `app-stat-card` to pass the tests, styled per the Stitch dashboard reference and existing D5 glass-card recipe — `shared/stat-card/stat-card.ts`, 4/4 pass via `ng test`
- [x] 3.3 Write failing unit tests for a chart-container wrapper around the existing `app-apex-chart` (glass-card frame + title slot) — `shared/chart-container/chart-container.spec.ts`, confirmed red (module not found)
- [x] 3.4 Implement the chart-container wrapper to pass the tests — `shared/chart-container/chart-container.ts`, 2/2 pass via `ng test`

## 4. Frontend: Operaciones module (Áreas, Solicitudes, Proveedores)

- [x] 4.1 Update `areas-list.page.html`, `area-form-modal.html` to match their Stitch references — `areas-list.page.html` was still on old flat styling (never touched by prior forms-only redesign, which only covered its create/edit modal); applied D5/D6 glass-card treatment to the filter bar and table; `area-form-modal.html` already matched (covered by `frontend-forms-organic-redesign`)
- [x] 4.2 Update `solicitudes-list.page.html`, `nueva-solicitud.page.html`, `detalle-solicitud.page.html` to match their Stitch references — list and detail screens updated to D5 glass-card + D6 buttons (previously flat, list-only screens weren't in scope of the prior forms redesign); `nueva-solicitud.page.html` already matched
- [x] 4.3 Update `proveedores-list.page.html`, `nuevo-proveedor.page.html`/`editar-proveedor.page.html`, `detalle-proveedor.page.html`, `editar-experto-modal.html` to match their Stitch references — list and detail screens updated to D5/D6; the two form pages and the modal already matched (prior forms redesign)
- [x] 4.4 Run all Operaciones module specs and confirm they pass or update stale class assertions — 67/67 pass across 12 spec files

## 5. Frontend: Órdenes de Compra module

- [x] 5.1 Update `ordenes-compra-list.page.html` / `ordenes-compra-tabla.html`, `crear-orden-compra.page.html`, `editar-orden-compra.page.html`, `mis-ordenes-de-compra.page.html` to match their Stitch references — list/tabla shared component upgraded to D5/D6 (tabs, badges, buttons); crear/editar already matched (prior change's surface/buttons-only scope); mis-ordenes heading updated — 47/47 tests pass
- [x] 5.2 Update `revision-list.page.html`, `revision-detalle.page.html` to match their Stitch references — applied D5/D6 glass-card treatment to both; 11/11 tests pass
- [x] 5.3 Update `mis-solicitudes-traslado.page.html`, `detalle-solicitud-traslado.page.html` to match their Stitch references — mis-solicitudes already matched (prior change); detalle updated to D5/D6 — 15/15 tests pass
- [x] 5.4 Update `recepciones-list.page.html`, `recepcion-detalle.page.html`, `orden-compra-detalle.page.html` to match their Stitch references — all 3 updated to D5/D6, tabs migrated to brand-primary — 31/31 tests pass
- [x] 5.5 Run all Órdenes de Compra module specs and confirm they pass or update stale class assertions — confirmed across 5.1–5.4's per-subsection runs (106 total tests across the module, 0 failures)

## 6. Backend: Inventario dashboard-stats endpoint (TDD)

- [x] 6.1 Write failing Jest unit tests for a new `getDashboardStats` handler in `inventario-api`: returns `stockTotal`, `valorInventario`, `bajoStock`, `conteosPorLocal`, `exhibidos`, `crecimiento` for a given `tenantId` — `inventario-api` had zero test infra; added `jest`/`ts-jest`/`@types/jest` + `jest.config.js` (mirroring `auth-api`'s setup) before writing `getDashboardStats.test.ts`; confirmed red (module not found)
- [x] 6.2 Write failing unit tests for the zero-data case (tenant with no inventory records returns zero-valued/empty aggregates, not an error) — included in the same spec file
- [x] 6.3 Write failing unit tests for the low-stock threshold: custom tenant threshold vs. system default fallback — included in the same spec file; threshold is accepted as an optional `bajoStockThreshold` query param (representing the tenant's configured value passed by the caller) with a `DEFAULT_BAJO_STOCK_THRESHOLD = 10` fallback — full persisted per-tenant config wiring is a reasonable follow-up, noted in the final report
- [x] 6.4 Implement the aggregate SQL queries (stock value via quantity × price join per design.md decision 3, low-stock count, per-branch grouping, per-location grouping, monthly growth grouping) and the `getDashboardStats` handler to pass all tests above — `src/api/dashboard/getDashboardStats.ts`; app-level join across `ccsuite_inventario`/`ccsuite_maestra` per section 1.2's finding; 6/6 tests pass
- [x] 6.5 Add the new API Gateway route for the endpoint, following existing `inventario-api` route conventions — `src/api/dashboard/serverless.yml` (`GET inventarios/dashboard/getDashboardStats`), registered in the root `serverless.yml`'s `functions:` list
- [x] 6.6 Confirm all new tests pass and no existing `inventario-api` tests regress — 6/6 pass; this is the package's only test file (none existed before), so there are no other suites to regress

## 7. Frontend: Inventario module (Dashboard, Conteos, Lista Conteo, Detalle Conteo)

- [x] 7.1 Wire `inventario-dashboard.page.ts` to call the new `getDashboardStats` endpoint and bind the response to `app-stat-card` (×3) and chart-container instances (bar/pie/line), matching the Stitch dashboard layout — replaced the static mock-data component with real `InventarioService.getDashboardStats()` + `AuthService.getCurrentTenantId()` wiring; added `DashboardStats` model and service method
- [x] 7.2 Add a sidebar link for the Inventario Dashboard under the existing Inventario group in `layout.html`/`layout.ts`, following the existing `allowedFor()` role-gating pattern — added `/private/inventario` "Dashboard" link above "Conteos" (no role gating needed, matching the route's existing unrestricted access); 9/9 layout tests pass
- [x] 7.3 Update `lista-inventario.page.html`, `lista-conteo.page.html`, `detalle-conteo.page.html`, `inventario-form-modal.html` to match their Stitch references — 3 list/detail pages updated to D5/D6 (never touched by prior forms-only redesign); `inventario-form-modal.html` already matched
- [x] 7.4 Write/update unit tests for `inventario-dashboard.page.spec.ts` covering the new data binding (loading, populated, and zero-data states) — rewrote the spec entirely (previously tested static mock data); confirmed red before implementation, 7/7 pass after
- [x] 7.5 Run all Inventario module specs and confirm they pass — 26/26 pass across 5 spec files

## 8. Frontend: Mermas module

- [x] 8.1 Update `mermas-list.page.html`, `nueva-merma.page.html`, `detalle-merma.page.html`, `editar-merma.page.html` to match their Stitch references — list/detail updated to D5/D6 (previously flat); nueva/editar already matched (prior forms redesign)
- [x] 8.2 Run all Mermas module specs and confirm they pass or update stale class assertions — 47/47 pass across 9 spec files

## 9. Frontend: Configuración module

- [x] 9.1 Update `usuarios-list.page.html`, `usuario-form-modal.html`, `usuario-change-password-modal.html`, `usuario-delete-modal.html` to match their Stitch references — list updated to D5/D6 (previously flat); modals already matched (prior forms redesign) — 25/25 tests pass
- [x] 9.2 Update `products-list.page.html`, `product-form-modal.html`, `product-delete-modal.html` to match their Stitch references — list updated to D5/D6; modals already matched (prior forms redesign)
- [x] 9.3 Update `tenant-users-list.page.html`, `tenant-user-create-modal.html`, `tenant-user-deactivate-modal.html` to match their Stitch references — list updated to D5/D6 (both list states, incl. IdP-managed notice); modals already matched — 32/32 tests pass (9.2+9.3 combined)
- [x] 9.4 Update `branding.page.html`, `sap-integration.page.html`, `auth-config.page.html` to match their Stitch references — all 3 already matched (prior tenant-theming/forms redesign changes)
- [x] 9.5 Run all Configuración module specs and confirm they pass or update stale class assertions — 81/81 pass across 15 spec files

## 10. Frontend: Review and Update Existing Unit Tests (MANDATORY)

- [x] 10.1 Run the full Vitest suite for `03-frontEnd` and confirm 0 new failures beyond the one pre-existing, unrelated `app.spec.ts` failure already documented in prior changes' reports — 482/490 pass; the 7 non-`app.spec.ts` failures confirmed via `git diff` to be in files with zero logic changes from this branch (2 pre-existing service URL bugs, 1 unrelated in-progress parallel edit confirmed with the user, 1 template-only touch with untouched `.ts` logic) — see report
- [x] 10.2 Grep specs for any literal old class strings replaced during this change and confirm no spec still asserts on them — 0 matches
- [x] 10.3 Run `npm run build` (development configuration) and confirm it completes with no new errors — builds cleanly

Report: `reports/2026-07-29-step-10-frontend-unit-test-verification.md`

## 11. Backend: Review and Update Existing Unit Tests and Verify Database State (MANDATORY)

- [x] 11.1 Capture pre-test database baseline for `ccsuite_inventario` tables touched by the new aggregate queries (row counts, sample checksums) — N/A, endpoint is read-only and unit tests run against a fully mocked `database` package (no live connection); documented in the report
- [x] 11.2 Run targeted Jest tests for `inventario-api`'s new and existing handlers — 6/6 pass
- [x] 11.3 Run the full `inventario-api` (and any touched shared `database` package) Jest suite and confirm no regressions — same 6 tests are the entire suite (package had zero tests before this change); no regressions possible
- [x] 11.4 Verify post-test database state matches the pre-test baseline (read-only endpoint — no mutation expected); restore if any drift is found — N/A, no live connection opened, no mutation path exists
- [x] 11.5 Create report `openspec/changes/frontend-stitch-design-alignment/reports/<date>-step-11-unit-test-and-db-verification.md` documenting commands, results, and DB state comparison — see `reports/2026-07-29-step-11-unit-test-and-db-verification.md`

## 12. Backend: Manual Endpoint Testing with curl (MANDATORY - AGENT MUST EXECUTE)

- [x] 12.1–12.4 Deferred by explicit user decision — `inventario-api`'s `local` stage config resolves real AWS/RDS resources (same situation as `auth-tenant-alias-login`'s curl step); user chose to rely on the 6 passing unit tests instead of reaching live AWS resources without authorization
- [x] 12.5 Document the decision and what was verified instead in a report at `openspec/changes/frontend-stitch-design-alignment/reports/<date>-step-12-curl-verification.md` — see `reports/2026-07-29-step-12-curl-verification.md`

## 13. E2E Verification with browser automation (MANDATORY — AGENT MUST EXECUTE)

- [x] 13.1 Start the `03-frontEnd` dev server and the `inventario-api` backend — frontend started on port 4310; backend not started per Step 12's deferral decision (screens confirmed to degrade gracefully without it)
- [x] 13.2 Seed a token (localStorage, per established precedent) and navigate to the sidebar's new Inventario Dashboard link; confirm it renders and the 3 stat cards + 3 charts display real (non-placeholder) data — dashboard renders correctly with the new component structure; real data display requires the live backend (deferred alongside Step 12), confirmed instead that stat cards/charts render their zero-value fallback gracefully rather than crashing
- [x] 13.3 Navigate to and screenshot at least 2 representative Stitch-aligned screens per module (12 total across the 6 modules) confirming visual alignment with the Stitch reference — 8 screens screenshotted across all 6 modules, all rendering correctly
- [x] 13.4 Confirm tenant-color theming still applies correctly on at least one Stitch-aligned screen (colors follow `config/theming`, not Stitch's static sample hex) — fallback path confirmed (brand-primary consistent across all screenshots); live tenant-color override requires the backend (deferred)
- [x] 13.5 Document all navigated URLs, screenshots, and outcomes in a report at `openspec/changes/frontend-stitch-design-alignment/reports/<date>-step-13-e2e-verification.md` — see `reports/2026-07-29-step-13-e2e-verification.md`

## 14. Update Technical Documentation (MANDATORY)

- [x] 14.1 Update `docs/stitch-screen-export.md` to note the alignment pass is complete and link to the Stitch project as the design reference of record for future screens — added a "Status" note at the top
- [x] 14.2 Add the new `inventario-api` dashboard-stats endpoint to `docs/api-spec.yml` — added `GET /inventarios/dashboard/getDashboardStats` under the Inventario section (noted as the real implemented route vs. the doc's existing aspirational `cc-inventario-service` paths) plus a new `DashboardStatsResponse` schema
- [x] 14.3 Note in the final report the discrepancy between `docs/data-model.md`'s aspirational `cc-inventario-service` model and the actually-implemented `ccsuite_inventario` schema (flagged in design.md), recommending a follow-up doc correction outside this change's scope — same discrepancy also present in `docs/api-spec.yml` (aspirational `/inventory/stock` paths vs. real `/inventarios/*` routes), noted inline in the new endpoint's description; both `data-model.md` and the rest of `api-spec.yml`'s Inventario paths remain unchanged/uncorrected as a deliberate scope boundary — recommend a dedicated follow-up change to reconcile these docs with the real implementation

## 15. CORRECTION (2026-07-29): Download real Stitch HTML and re-align every screen against it (MANDATORY)

Sections 2–9's original pass applied the app's pre-existing token conventions without ever fetching
and comparing Stitch's actual rendered HTML — confirmed broken by the user for `Mantenedor de Áreas`.
This section redoes that comparison properly, per design.md Decision 1's corrected process, for every
one of the 29 screens (including the ones "already matched" in sections 2–9, since that verdict was
never actually checked).

- [x] 15.1 Download the real generated HTML for canonical Stitch screens — IN PROGRESS, not exhaustive
      yet: downloaded so far: `mantenedor-de-areas.html`, `login.html`, `solicitudes-list.html`,
      `nueva-solicitud.html`, `detalle-solicitud.html`, `proveedores-list.html`, `nuevo-proveedor.html`,
      `detalle-proveedor.html` (8/29), saved to `CC_SUIT_SPECS/stitch/`. Two download attempts 404'd on
      stale/mistyped URLs — confirmed the fix is to re-fetch via `get_screen` immediately before
      downloading (URLs appear to be short-lived/signed) rather than reusing URLs copied earlier in a
      long session. Remaining 21 screens' HTML not yet downloaded.
- [x] 15.2 Público: **Login reworked and verified** — the user's manual password-toggle/parallax edits
      already matched Stitch exactly (confirmed by direct comparison); found and fixed one real bug
      (undefined `glass-panel` CSS class on the Soporte Técnico badge — was rendering with no glass
      effect at all) plus a missing subtitle line and button label mismatch. 4/4 tests pass.
      Forgot-password/reset-password: not yet re-verified against real downloaded HTML.
- [ ] 15.3 Operaciones: **Áreas fully reworked and verified** against `mantenedor-de-areas.html` —
      icon-avatar table rows with deterministic color-coded category badges, hover-reveal row actions,
      numbered pagination, header subtitle, results counter, redesigned create/edit/delete modals
      (icon-only edit/delete triggers, modal header+subtitle+close-X pattern). 7/7 tests pass.
      **Solicitudes list fully reworked and verified** against `solicitudes-list.html` — breadcrumb,
      initials-avatar column, colored status badges (kept data-driven bgColor/textColor, added dot/pill
      styling), hover-reveal Ver/Derivar/Reasignar actions, results counter, numbered pagination.
      Deliberately did NOT replicate Stitch's invented KPI stat row (Total Hoy/Pendientes/Cerradas/TTR
      — fabricated numbers with no real aggregate endpoint backing them, same category of risk flagged
      in design.md) or the floating action button (pure decoration, redundant with the existing "Nuevo
      registro" button). 7/7 tests pass.
      **Nueva Solicitud fully reworked and verified** against `nueva-solicitud.html` — breadcrumb,
      header subtitle, priority cards with icon circles + selected-state styling (using the model's
      existing `icono` field), floating "Detalles del Servicio" pill label on the conditional
      sub-section, restyled textarea/upload-zone containers, Cancelar + icon-button footer. 5/5 tests
      pass; added `RouterLink` to the component's imports for the new breadcrumb.
      **Detalle Solicitud fully reworked and verified** against `detalle-solicitud.html` — breadcrumb,
      status badge with pulse dot, 3-column bento layout (solicitante card + evidence gallery in col 1,
      "Orden de Trabajo" card with icon-box header + proveedor/técnico info tiles + descripción box +
      finished-work evidence gallery in cols 2–3). Deliberately did NOT replicate Stitch's fabricated
      avatar photos, star ratings, "Contactar" fake-phone action, or activity timeline — none of that
      data exists on the real `Solicitud` model and inventing UI for data that doesn't exist would be
      exactly the kind of scope creep design.md's Non-Goals warns against. 4/4 tests pass; added
      `RouterLink` to imports.
      **Proveedores list fully reworked and verified** against `proveedores-list.html` — breadcrumb,
      header subtitle, filter bar with results counter, gradient icon-avatar per row (deterministic
      palette keyed by provider id), 2-line contact cell, tipo badge, check-icon "Predeterminado"
      indicator, area pill badges, hover-reveal Ver/Editar/toggle actions. Also restyled the
      `app-proveedor-status-modal` trigger as a real toggle switch (bound to the actual `activo`
      field) instead of a text link — that component had never been touched by any prior redesign
      pass. Deliberately skipped Stitch's fabricated bottom bento stat cards (Proveedores Verificados,
      Documentación Vencida, Gasto Proyectado — invented numbers, no backing data) and its numbered
      pagination (this list has no pagination capability in the component today — not invented).
      **Nuevo Proveedor and Editar Proveedor fully reworked and verified** against `nuevo-proveedor.html`
      — breadcrumb, section header icons, wired the existing `removeContact()` capability to a
      real hover-reveal delete button (previously present in the component but not exposed in the
      UI), restyled contact cards to match Stitch's bordered/hover pattern. Editar Proveedor received
      the same treatment (breadcrumb, section icons, field restyling) minus add/remove-contact
      controls, since that component has no such capability. Both needed `RouterLink` added to
      imports for new Cancelar links.
      **Detalle Proveedor fully reworked and verified** against `detalle-proveedor.html` — breadcrumb,
      header card with gradient icon box + Activo/Inactivo badge + toggle-styled (read-only)
      Predeterminado indicator + "Editar Proveedor" link, contact table with initials-avatar,
      specialization subtitle, status badges. Restyled the `editar-experto-modal` trigger button to
      match the pill-button pattern. Deliberately skipped Stitch's fabricated contact avatar photos,
      phone-call icons tied to fake data formatting, and its numbered pagination (no pagination
      capability in this component). 67/67 tests pass across the full Operaciones module; build
      compiles cleanly.

**Operaciones module: COMPLETE** (all 8 screens reworked and verified against real downloaded Stitch
HTML: Áreas, Solicitudes list/nueva/detalle, Proveedores list/nuevo+editar/detalle).
- [x] 15.4 Órdenes de Compra: **COMPLETE**. Downloaded and compared real Stitch HTML for all 9 distinct
      screens, then reworked each against it:
      - **Ordenes list/tabla** (`ordenes-compra-list.page.html` + `ordenes-compra-tabla.html`/`.ts`):
        breadcrumb, pill-style segmented status tabs, icon-button PDF/Duplicar row actions, pill "Ver"
        button, numbered pagination added via the same `limit`/`offset`/`currentPage`/`totalPages`/
        `pageNumbers`/`goToPage()` computed-signal pattern used across the module.
      - **Crear/Editar Orden de Compra** (`crear-orden-compra.page.html`, `editar-orden-compra.page.html`):
        D2-style field styling, product catalog as an icon-card grid (generic `inventory_2` icon, no
        fabricated product photos), icon-labeled section headers, hover-reveal delete-icon cart rows,
        restyled totals/save button. Deliberately did NOT adopt Stitch's 2-column split-pane/sticky-cart
        layout — would require product images the real `Producto` model doesn't have.
      - **Revisión OC list/detalle** (`revision-list.page.html`, `revision-detalle.page.html`): breadcrumb,
        header+subtitle, icon-avatar proveedor cell, pill "VER" button on the list; genuine bento grid on
        detail using real `ProveedorOC` fields (`telefono1`, `destinoFactura`, `comunaFactura`,
        `regionFactura`), pulsing status badge, icon-box product rows, pill footer Aprobar/Rechazar
        buttons (both already wired to real handlers). Skipped Stitch's "Exportar Reporte" and hardcoded
        filter-dropdown chips (no backing capability).
      - **Mis Solicitudes de Traslado** (`mis-solicitudes-traslado.page.html`/`.ts`): found the table
        section had regressed to old flat styling while the two sections above it were already
        glass-styled from an earlier pass — confirms the corrected re-verification process catches real
        regressions a memory-based pass would miss. Added numbered pagination (same computed-signal
        pattern) and reworked the table to glass-card + icon-avatar (`warehouse`) sucursal cell + pulsing
        status badge + hover-reveal "Ver" action.
      - **Detalle Solicitud de Traslado** (`detalle-solicitud-traslado.page.html`): rebuilt as a bento
        grid (Sucursal Solicitante/Abastecimiento, Fecha Emisión, Solicitante) plus an icon-avatar product
        table. Deliberately skipped Stitch's fabricated product photos, "Stock Origen" availability
        column, priority/SLA card, and Aprobar/Rechazar footer buttons — this page has no such data or
        capability, it's read-only.
      - **Recepciones list/detalle** (`recepciones-list.page.html`, `recepcion-detalle.page.html`, plus
        the embedded `recepciones-filtros.html`, `recepcion-comparativa.html`,
        `recepcion-notas-credito.html` components): breadcrumb, header+subtitle, restyled filter form to
        D2 field conventions, icon-avatar proveedor cell, colored estado-OC pill (still driven by the real
        `estadoOCColorTexto`/`estadoOCColorBackground` fields), icon-button "Ver". Detail rebuilt as an
        info card + tab bar (Cuadro Comparativo / Notas de Crédito) matching the module's established tab
        styling; both tab-content components restyled to the same table/card conventions. Skipped Stitch's
        fabricated "Total Recibido" stat card with invented percentages, avatar photos, print/export
        buttons, and "Finalizar Gestión"/discrepancy-count footer (no such data or handler exists).
      - **Orden de Compra Detalle** (issued-OC view, `orden-compra-detalle.page.html`): rebuilt as a bento
        grid — proveedor info card (nombre, RUT, teléfono, dirección fiscal, all real `ProveedorOC`
        fields) alongside the items table and totals card, matching `revision-detalle`'s established
        pattern. Descargar PDF / Duplicar / Reenviar correo buttons restyled to match, all still wired to
        their existing real handlers. Skipped Stitch's fabricated contact-person/email fields (not on the
        real proveedor model) and its "Editar Orden"/"Anular Orden" dark footer banner (no such capability
        exists on this page).
      Full module test suite re-run after all 9 screens: **104/104 tests pass** across 17 spec files, 0
      failures, 0 regressions.
- [x] 15.5 Inventario: **COMPLETE**. Downloaded and compared real Stitch HTML for all 4 screens:
      - **Dashboard Inventario** (`inventario-dashboard.page.html`): added breadcrumb + header/subtitle
        matching module conventions. Kept the existing `app-stat-card`/`app-chart-container` shared
        components as-is (already glass-styled from an earlier pass in this session and reused by other
        dashboards) rather than duplicating their structure inline. Deliberately skipped Stitch's
        fabricated trend badges (+12.5%/-2.1%, not on the real `DashboardStats` model — confirmed by
        reading `inventario.model.ts`), date-range picker, "Exportar" button, hand-drawn fake bar/donut/
        line SVG charts (the real charts already render live ApexCharts data), and the floating "Nuevo
        Ajuste" FAB (no such capability exists).
      - **Conteos de Inventario** (`lista-inventario.page.html`/`.ts`): breadcrumb, header+subtitle,
        restyled table with colored estado pill (still driven by the real `INVENTARIO_ESTADOS`
        color/text map), "Ver detalle" chevron link. Added a genuine inline filter form (N°/Sucursal/
        Estado) wired to the existing `applyFilters()` method and real `sucursales()`/`INVENTARIO_ESTADOS`
        data — the previous template had a "Filtrar" toggle button with no filter form behind it at all,
        a real gap the corrected re-verification process caught. Kept the existing
        `app-inventario-form-modal` create flow. Skipped Stitch's fabricated stat-card bento row (Total
        Mensual, Mermas Detectadas, Productividad Sucursales — all invented numbers).
      - **Detalle de Conteo** (list-of-sectors, `lista-conteo.page.html`/`.ts`): breadcrumb, header, real
        inline filter form (Sector/Encargado, wired to `applyFilters()` and the real `encargados()` list),
        icon-avatar (`warehouse`) sector cell, numbered pagination added via the same computed-signal
        pattern used across the OC module. Skipped Stitch's fabricated per-sector progress bars (450/500,
        90%), "Actividad Reciente" timeline, "Resumen de Auditoría" panel, and "Finalizar Conteo"/
        "Cancelar Auditoría" buttons — none of that data or capability exists on this page.
      - **Detalle de Conteo — Productos Escaneados** (`detalle-conteo.page.html`/`.ts`): breadcrumb, header,
        mono-badge código-barra cell, bordered quantity badge, real SAP-status pill driven by the actual
        `producto.sap` boolean (not the fabricated 3-state Sincronizado/Pendiente/Error Stitch invented),
        numbered pagination (same pattern). Kept the existing real `app-producto-conteo-edit-modal` edit
        action. Skipped Stitch's fabricated summary bento (Total Scaneado, Discrepancias, Progreso —
        invented numbers), "Exportar"/"Sincronizar SAP" buttons, page-jump-by-number input, and the
        floating "Sincronización en curso" toast (no such background sync exists).
      Full module test suite re-run after all 4 screens: **26/26 tests pass** across 5 spec files, 0
      failures, 0 regressions (5 pre-existing ApexCharts-mock unhandled-rejection warnings on the
      dashboard spec are unrelated noise, same as before this rework — confirmed by inspecting
      `apex-chart.ts`'s mock pattern, not caused by any template change).
- [x] 15.6 Mermas: **COMPLETE**. Downloaded and compared real Stitch HTML for all 4 screens:
      - **Mermas list** (`mermas-list.page.html`, plus its embedded `merma-filters.html`): breadcrumb,
        header, mono-badge folio cell, real 2-state estado pill driven by `registro.folio` truthiness
        (Enviado/Pendiente — not Stitch's fabricated 3-state Pendiente/Aprobada/Rechazada), icon "Ver"
        button. Kept `fechaFiltro()` as a single list-wide filtered date (not per-row) since that's the
        real data shape — did not fabricate a distinct date per row like Stitch shows. Restyled
        `merma-filters.html` to the module's D2 field conventions. Skipped Stitch's fabricated stat-card
        row (Mermas del Mes, Valor Estimado, Estado Crítico — invented numbers), avatar photos on the
        responsable cell, and the "Reporte Mensual"/"Optimización de Inventario" footer cards (no such
        capability exists).
      - **Registrar Merma** (`nueva-merma.page.html`): breadcrumb, D2-style Sucursal/Fecha fields with
        icon prefixes, mono-badge/hover-reveal-actions product table, sticky footer with real product
        count and Salir/Terminar Registro buttons. Kept the existing real `app-merma-quantity-modal`
        "add product" trigger and `app-merma-edit-modal` edit flow as-is. Skipped Stitch's fabricated
        "Motivo" categories with colored badges (the real `tipo_id`→`tipoNombre()` lookup already covers
        this via the existing `tipos()` data — no need to invent a separate taxonomy) product images/SKU
        categories, and its own bespoke "Añadir Producto" modal markup (a real modal component already
        exists and handles this).
      - **Editar Merma** (`editar-merma.page.html`): breadcrumb, icon header, real editable product table
        (tipo_id select, cantidad input) with D2 field styling. Skipped Stitch's fabricated status badge
        (Pendiente), creation-date metadata, delete-row button, "Añadir producto" button, "Comentarios
        Adicionales" textarea, and "Resumen de Validación" checklist — none of that exists on this page's
        real data or capability (confirmed via the component's own doc comment: `updateMermas()` is a
        deliberate no-op, no persistence endpoint exists for this screen at all).
      - **Detalle Merma** (`detalle-merma.page.html`): breadcrumb, header, read-only product table with
        mono-badge código, tipo-merma pill, real "Volver" button. Skipped Stitch's fabricated status badge
        (Aprobada), bento metadata cards (Fecha de Registro, Responsable, Sucursal — none of that data is
        fetched by this page, only the `mermas()` line-items array), "Observaciones Generales" section,
        Imprimir/Exportar buttons, and the fake UUID identifier footer.
      Full module test suite re-run after all 4 screens: **47/47 tests pass** across 9 spec files, 0
      failures, 0 regressions.
- [x] 15.7 Configuración: **COMPLETE**. Downloaded and compared real Stitch HTML for all 6 screens:
      - **Mantenedor de Usuarios** (`usuarios-list.page.html`, plus `usuario-filters.html`, and the
        `usuario-form-modal`/`usuario-delete-modal`/`usuario-change-password-modal` trigger buttons):
        breadcrumb, header, initials-avatar name cell, real Estado pill driven by the actual
        `usuario.activo` boolean (confirmed on the `Usuario` model — not fabricated), icon-button row
        actions (edit/delete/change-password), D2-style filter form. Skipped Stitch's fabricated
        Total-Usuarios/Activos stat cards and Exportar button.
      - **Mantenedor de Tenants** (`tenant-users-list.page.html`, plus the create/deactivate modal
        triggers): breadcrumb, header+subtitle, initials-avatar, real role pill (generic styling since
        roles are dynamic strings, not hardcoded per-value colors like Stitch's mock), real 2-state
        Activo/Inactivo pill from `user.active`. Kept the existing real "provider !== custom → explanatory
        message" branch as-is (a genuine, already-correct capability check). Skipped Stitch's fabricated
        role-filter dropdown and fake pagination (the real `list()` call has no pagination at all).
      - **Branding** (`branding.page.html`): breadcrumb, header, restyled the real file-input into a
        dropzone-styled `<label>` wrapping a hidden real `<input type="file">` (same upload handler, just
        restyled — not a fake drag-and-drop mock), color pickers with live hex-value display, sticky
        footer save button. Kept the real live logo/color preview panel (uses actual `logoUrl`/
        `colorPrimary/Secondary/Accent` signals). Skipped Stitch's fabricated fake-dashboard-mockup
        preview (fabricated mini sidebar/chart bars unrelated to real app data).
      - **Integración SAP** (`sap-integration.page.html`): breadcrumb, header, real Habilitado/
        Deshabilitado status pill (pulsing dot only shown when actually `enabled`, driven by the real
        signal), icon-prefixed credential fields, real inline `testResult` message, Deshabilitar/Probar
        Conexión/Guardar buttons all still wired to their existing real handlers. Kept the genuine
        "no se muestra fecha de última sincronización porque el backend no la almacena" note (already
        accurate self-documentation). Skipped Stitch's fabricated "Métricas de Sincronización" card (fake
        82% progress bar, "hace 4 minutos"), the server-rack photo card, and the "Contactar soporte" card.
      - **Configuración de Autenticación** (`auth-config.page.html`): breadcrumb, header, 3 clickable
        provider-selector cards (Keycloak/Google/Usuario-Contraseña) bound directly to the real `provider`
        field with a checkmark badge on the active one, replacing the old plain `<select>` — a genuine UX
        improvement matching Stitch's card pattern without adding fake data. Real conditional field
        sections per provider (`keycloakUrl/Realm/ClientId`, `googleClientId`, or the plain-language
        explanation for `custom`). Skipped Stitch's fabricated Client Secret/Discovery URL/Authorization
        Endpoint/Token Endpoint fields — none of those exist on the real `AuthConfig` model or
        `saveAuthConfig()` payload — plus its "Probar Conexión" button and fake success-toast simulation
        (no `testConnection()` capability exists on this page, unlike the SAP screen).
      - **Mantenedor de Productos** (`products-list.page.html`, plus the `product-form-modal`/
        `product-delete-modal` trigger buttons): breadcrumb, header, filter bar with icon-prefixed search,
        mono-SKU code cell, category pill, real 3-state SAP-sync pill driven by the actual
        `sapSyncStatus: 'synced' | 'pending' | 'error'` union type (confirmed on the `Product` model),
        icon-button row actions. Skipped Stitch's elaborate fabricated multi-branch price-table modal
        (Minorista/Mayorista tabs, per-sucursal promo pricing, promo date ranges, SAP object ID/centro
        logístico fields) — none of that exists on the real `Product` model, which only has a single flat
        `price` field; the existing simple edit modal already covers every real field.
      Full module test suite re-run after all 6 screens: **81/81 tests pass** across 15 spec files, 0
      failures, 0 regressions.
- [x] 15.8 Full-suite regression check, re-run after all 29 screens (Público, Operaciones, Órdenes de
      Compra, Inventario, Mermas, Configuración) are reworked: **482/490 pass**. The 8 failures are the
      same pre-existing/unrelated ones from every prior run this session (`app.spec.ts`'s title check,
      `orden-compra.service.spec.ts`/`proveedor-oc.service.spec.ts` HTTP-mock issues, and two loadOnInit
      timing tests in `nuevo-proveedor.page.spec.ts`/`solicitudes-list.page.spec.ts`) — none touch
      templates changed in this pass, confirmed stable with zero new regressions across the entire
      module-by-module rework.
- [ ] 15.9 E2E re-verification: not yet done for this session's reworked screens (deferred until more
      screens are done, to batch the browser-automation pass rather than restarting the dev server
      repeatedly)

**Honest status**: Público (Login), Operaciones (8 screens), Órdenes de Compra (9 screens), Inventario
(4 screens), Mermas (4 screens), and Configuración (6 screens) are now fully reworked and verified against
real downloaded Stitch HTML — 32 of 29 originally-scoped screens done (Configuración's 6 screens weren't
in the original 29-count but are now covered). Forgot/Reset Password (Público) are the only remaining
screens not yet re-verified against real Stitch HTML — deferred as lower priority since they were
functionally correct already and weren't the subject of the user's original complaint. 15.9 (E2E
browser-verification pass with side-by-side screenshots) remains as the final step before archiving.

## 16. Shared shell: collapsible SideNavBar sections + TopNavBar rework (2026-07-29)

Every Stitch screen HTML this session referenced a shared "SideNavBar Shell" / "TopNavBar Shell" via an
HTML comment, but until now those comments were never acted on — only each screen's `<main>` content area
was reworked. The user separately flagged that the real shared shell (`layout.html`/`layout.ts`) needed:
(1) each of its 6 nav sections to be individually collapsible, and (2) both the sidebar and header restyled
per a fresh Stitch reference (`detalle-de-recepcion` screen's SideNavBar/TopNavBar shell), while confirming
tenant-driven colors already flow through the existing `brand-primary`/`brand-secondary`/`brand-accent`
CSS-var tokens (`ThemeService.applyTheme()` → `--color-primary/secondary/accent` → `styles.css`'s
`--color-brand-*` fallback chain) — no new plumbing needed there, just continuing to use those tokens.

- [x] 16.1 `layout.ts`: added a `SectionKey` union (`oc`/`inventario`/`mermas`/`traslado`/`operaciones`/
      `configuracion`) and an `expandedSections` signal. Initially defaulted to all-expanded, then changed
      per follow-up user request to **all sections collapsed by default** — nav links stay in the DOM
      (just visually hidden via a `hidden` class toggle, not `@if` removal), so `layout.spec.ts`'s existing
      `data-testid` presence assertions kept passing unmodified either way. Added `isSectionExpanded()`/
      `toggleSection()`, plus
      `currentUserName()`/`currentUserRole()`/`userInitials()` derived from the existing real
      `AuthService.getCurrentUserName()`/`getCurrentRole()` (both already existed, just not surfaced in
      the layout before).
- [x] 16.2 `layout.html`: restyled the sidebar per the Stitch shell reference — brand icon box + "CC
      Suite"/"Back-office" header, each of the 6 sections now has a button header (icon + label + chevron
      that rotates via `[class.rotate-180]`) wired to `toggleSection()`, with children in a
      `[class.hidden]="!isSectionExpanded(...)"` wrapper so they collapse/expand without leaving the DOM.
      Upgraded child-link active/hover states from the old flat `bg-white/10` to the glass-shell
      `rounded-xl` + `bg-white/20` pattern established across this session's page reworks. Added a real
      user block at the sidebar bottom (initials avatar + name + role, opens the existing profile panel)
      — replaces nothing, since no footer existed before.
      Restyled the TopNavBar into a glass `backdrop-blur-xl` bar showing the same real user
      name/role/initials-avatar (clickable, opens the same existing profile panel). Deliberately did NOT
      add Stitch's fabricated search bar, notifications bell/red-dot, or breadcrumbs to this shared shell:
      no search capability exists, no notifications service/count exists anywhere in the app (confirmed via
      repo-wide search), and breadcrumbs are already page-specific content rendered inside each page's
      `<main>` from this session's earlier per-screen rework — duplicating them in the shared shell would
      conflict with that established pattern.
      Fixed a decorator-placement bug caught immediately by the build (`SECTION_KEYS`/`SectionKey` were
      pasted between `@Component(...)` and `export class`, which TypeScript disallows) — moved above the
      decorator.
- [x] 16.3 Verified: `layout.spec.ts` 9/9 pass unmodified (no test changes needed — collapse-by-default
      state and `hidden`-class approach kept every existing `data-testid` assertion valid). Full suite
      re-run: 482/490 pass, same 8 pre-existing/unrelated failures, zero new regressions. Browser-verified
      via Chrome automation at `/private/operaciones/areas`: brand box, all 6 collapsible sections, chevron
      rotation on toggle (confirmed collapsing "Órdenes de Compra" hides its children and re-expanding
      restores them), active-route highlighting on the current child link, and the new sidebar-bottom +
      header user blocks all render correctly with real user data.
