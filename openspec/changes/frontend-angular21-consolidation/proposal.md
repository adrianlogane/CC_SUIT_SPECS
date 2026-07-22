## Why

The platform's frontend is currently 11 independent Angular 16/17 micro-frontends orchestrated by single-spa + SystemJS. This was deliberately kept (see `docs/adr-frontend-architecture.md`, Accepted 2026-07-21) in favor of targeted performance fixes, because a full consolidation had no incremental migration path and would remove independent per-MF deploys.

That trade-off is being revisited now: the operational cost of maintaining 11 separate repos, import maps, and cross-MF Angular version skew has outweighed the independent-deploy benefit in practice, and the team is ready to accept synchronized deploys in exchange for a single build, one dependency tree, and a modern Angular 21 baseline (standalone components, signals). This proposal **supersedes** the prior ADR decision and defines a new, single-repo frontend (`03-frontEnd`) that consolidates all current micro-frontend components under one Angular 21 SPA, preserving the existing navigation structure.

## What Changes

- **New repo `03-frontEnd`**: a single Angular 21 project (standalone components, signals, `inject()` DI) that hosts every screen currently split across `mf-cc-header`, `mf-cc-aside-navbar`, `mf-cc-footer`, `mf-cc-inventario`, `mf-cc-operaciones`, `mf-cc-ordenes-compra`, `mf-cc-mermas`, `mf-cc-configuracion`, `mf-cc-auth`, and `cc-library-front`, as feature areas of one app instead of independently deployed micro-frontends.
- **Navigation parity**: the existing route structure and layout (sidebar + navbar, `/private/*` sections) is preserved 1:1 — this is a packaging/architecture change, not a UX or IA change.
- **TypeScript strict mode**: `strict`, `noImplicitAny`, `noImplicitReturns` enforced project-wide.
- **Tailwind CSS via embedded config**: design tokens defined in a `<script>` block in `src/index.html` (no `tailwind.config.js`), matching brand tokens (`#1b4ddb` primary, `#4bd6fd` accent, Manrope/Inter/Hanken Grotesk fonts, Material Symbols icons).
- **ApexCharts via lazy wrapper**: a single shared `ApexChartComponent` (`src/app/shared/apex-chart/`) is the only integration point; no other component imports ApexCharts directly.
- **Vitest as the unit test runner**, replacing per-MF Karma/Jasmine setups.
- **Angular Service Worker (PWA)**, enabled in production builds only via `ngsw-config.json`.
- **New standards doc**: `docs/frontend-standards-v2.md` documents this project's conventions (structure, DI pattern, state management, HTTP/auth interceptor, styling, testing) as the standard going forward for `03-frontEnd`, superseding `docs/frontend-standards.md` for this repo once migration completes.
- **BREAKING**: root-config/single-spa orchestration, SystemJS import maps, and independent per-MF deploys are retired for the app once `03-frontEnd` replaces the MFs it covers. Mobile apps (Ionic/Capacitor) are unaffected — out of scope.
- **ADR update**: `docs/adr-frontend-architecture.md` is amended to record that the "keep micro-frontends" decision is superseded by this change, with rationale.

## Capabilities

### New Capabilities

- `frontend-monolith-app`: the consolidated `03-frontEnd` Angular 21 application — project scaffold, routing/navigation parity with the current micro-frontend layout, standalone-components/signals architecture, and the core/private/public/shared structure.
- `frontend-shared-ui-kit`: shared building blocks migrated into the single app — layout (sidebar + navbar), auth guards/interceptor, ApexChart wrapper, Tailwind embedded design tokens, and role-based UI guards (`admin`, `usuario`, `super_admin`) the roles are created on database so can be managed dynamically.
- `frontend-testing-vitest`: Vitest-based unit testing setup and conventions (`*.spec.ts` alongside source, `TestBed` for services, behavior-focused component tests) replacing the per-MF test runners.
- `frontend-pwa-service-worker`: Angular Service Worker configuration (`ngsw-config.json`) enabled only in production builds.

### Modified Capabilities

_(none — no existing `openspec/specs/` capabilities are changing; this is the first spec-driven pass on the frontend architecture, and the prior ADR is a design doc, not a tracked capability)_

## Impact

- **New repo**: `03-frontEnd` (Angular 21, TypeScript strict, Tailwind embedded, ApexCharts, Vitest, Angular Service Worker).
- **Retired at completion of migration**: `root-config`, SystemJS import maps, and the 11 `mf-cc-*` / `cc-library-front` repos as independently deployed units (their components/screens move into `03-frontEnd`).
- **Unaffected**: backend Lambda services (API contracts unchanged, consumed the same way from the new app), mobile Ionic/Capacitor apps, WSO2/Keycloak integration layer.
- **Docs**: new `docs/frontend-standards-v2.md`; `docs/adr-frontend-architecture.md` amended with a superseding-decision note; `docs/frontend-standards.md` remains applicable to the mobile apps and any MF still in transition.
- **Auth**: `authInterceptor` (Bearer token attach + 401 refresh-and-retry) and JWT-driven role guards move into `03-frontEnd`'s `core/` layer; no backend auth contract changes required.
