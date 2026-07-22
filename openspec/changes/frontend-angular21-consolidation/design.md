## Context

Today the frontend is 11 independently deployed Angular 16/17 micro-frontends (`mf-cc-header`, `mf-cc-footer`, `mf-cc-aside-navbar`, `mf-cc-auth`, `cc-opeaciones-front`, `cc-inventario-front`, `cc-oc-front`, `cc-config-front`, `cc-mermas-front`, `cc-recepcion-mercancia-front`) plus `cc-library-front` (shared CSS/design system) and `cc-front-general` (single-spa root-config shell), all wired together via SystemJS import maps at ports 4201–4210/8080/9000. `docs/adr-frontend-architecture.md` (Accepted 2026-07-21) is the record of a prior decision to keep this architecture rather than consolidate, on the grounds that a full migration had no incremental path and would remove independent per-MF deploys.

That trade-off is being reversed here: known technical debt (`CLAUDE_base.md` §"Problemas Conocidos") — manual multi-terminal startup, Angular version skew between MFs (16 vs. 17), hardcoded local URLs, duplicated repos — has proven more costly in practice than the loss of independent deploys. This change defines `03-frontEnd`, a single Angular 21 SPA that consolidates all of the above into one build, one dependency tree, and one deploy unit, while preserving the current navigation/IA exactly as-is.

## Goals / Non-Goals

**Goals:**
- One Angular 21 project (standalone components + signals, `inject()` DI, TypeScript strict) replacing the single-spa/SystemJS orchestration and the 8 route-serving MFs + layout MFs + auth MF + design-system MF.
- Preserve navigation 1:1: same sidebar/navbar layout, same `/private/*` route tree, same role-gated sections. Baseline roles are `admin`, `usuario`, `super_admin`; roles are managed dynamically from the database (not a hardcoded frontend enum), so guards must resolve gating against the role data returned by the API rather than a fixed list.
- Preserve the existing auth contract: Bearer-token interceptor with 401-refresh-and-retry against the current backend (`cc-auth-service` / Lambda Authorizer) — no backend changes required.
- Establish `docs/frontend-standards-v2.md` as the standard for this repo (Tailwind embedded config, ApexCharts wrapper, Vitest, Angular Service Worker for prod-only PWA).

**Non-Goals:**
- No changes to backend Lambda services, API contracts, or the WSO2/Keycloak integration layer.
- No changes to the 4 Ionic/Capacitor mobile apps — they remain separate, unaffected by this consolidation.
- No visual/UX redesign — this is a packaging and architecture change, not an IA or design refresh.
- No decision here on whether `cc-library-front`'s design tokens are reused verbatim vs. re-authored in Tailwind config — tracked as an open question below, resolved during implementation of the `frontend-shared-ui-kit` capability.

## Decisions

**1. Supersede the prior ADR instead of amending it in place.**
`docs/adr-frontend-architecture.md` gets an explicit "Superseded by `frontend-angular21-consolidation`" note rather than being rewritten, preserving the historical record of why micro-frontends were kept in the previous iteration and why that calculus changed. Alternative considered: silently rewrite the ADR — rejected, it would erase the reasoning trail the team may need to reference again.

**2. New repo (`03-frontEnd`), not an in-place rewrite of `cc-front-general`.**
A fresh repo keeps the migration reversible and lets the old MF stack keep running until `03-frontEnd` reaches parity. Alternative considered: repurpose `cc-front-general` (the existing shell) — rejected because its whole purpose (single-spa orchestration) is being removed, so starting clean avoids carrying over dead orchestration code.

**3. Angular 21 standalone + signals, no NgModules.**
Matches the pattern already proven in the reference project structure (this stack was lifted from an existing internal Angular 21 app, not designed from scratch) — standalone components, `inject()` over constructor DI, and signals for local/shared state are the established, working pattern to replicate rather than a new convention to design.

**4. Tailwind config embedded in `src/index.html` (`<script>` block), no `tailwind.config.js`.**
Matches the reference project. Trade-off accepted: less common than a `tailwind.config.js` file, but keeps design tokens colocated with the one shell page in a single-app model where there's no cross-repo token-sharing problem to solve anymore.

**5. ApexCharts only via a single shared lazy-loaded wrapper (`shared/apex-chart/`).**
Prevents every feature area from independently importing the (heavy) ApexCharts library, keeping it out of the main bundle until a chart is actually rendered. Alternative considered: import ApexCharts per-feature as needed — rejected, reintroduces the per-module dependency drift this consolidation is meant to eliminate.

**6. Vitest replaces per-MF Karma/Jasmine.**
Single fast test runner for the single app; no reason to keep Karma once there's one build. Alternative considered: keep Karma/Jasmine (Angular's historical default) — rejected, slower and the reference project's established convention is Vitest.

**7. Angular Service Worker (PWA) enabled in production only.**
`ngsw-config.json` present but the service worker only registers under the production build config — avoids caching interference during local development.

**8. Roles are data-driven, not a hardcoded frontend enum.**
Roles (`admin`, `usuario`, `super_admin` as the current baseline set, plus any others defined in the database) are read from the JWT/API at runtime; guards check against that data rather than a fixed TypeScript union. Alternative considered: hardcode a fixed role enum (as the current MF shell effectively does, including a now-removed `dpo` role) — rejected, since roles are managed dynamically in the database and a hardcoded frontend list would drift from it every time a role is added or removed.

**9. Migration is incremental by module, cutover is not.**
Modules (Operaciones, Inventario, Órdenes de Compra, Mermas, Configuración, Auth) are ported into `03-frontEnd` one at a time and validated against the live API before the next module starts, but the old MF stack and `03-frontEnd` are not intended to run side-by-side in production — see Migration Plan.

## Risks / Trade-offs

- **[Risk] Loses independent per-MF deploys** (the exact cost the prior ADR flagged) → **Mitigation**: accepted trade-off per this change's Why; a single CI/CD pipeline for `03-frontEnd` is simpler to operate than 11, offsetting deploy-coordination cost with reduced pipeline count.
- **[Risk] Big-bang cutover risk** — once `03-frontEnd` replaces the MFs, there's one deploy unit for the whole frontend → **Mitigation**: module-by-module internal porting (Decision 8) plus a staging validation pass per module against the live API (`https://api-ccsuite.nexia.cl`) before the old MF stack is retired.
- **[Risk] Angular 16/17 → 21 is a multi-major-version jump** for ported logic (RxJS-heavy services, older DI patterns in the current MFs) → **Mitigation**: each ported module is rewritten to the standalone/signals/`inject()` pattern as part of migration, not mechanically copied; tasks.md sequences this per module.
- **[Risk] Design-system parity** — `cc-library-front`'s SCSS design system vs. the new Tailwind-embedded tokens may drift visually → **Mitigation**: brand tokens (colors, fonts) are carried over explicitly (Decision 4); a visual QA pass per migrated module is required before sign-off.
- **[Trade-off] `docs/frontend-standards.md` (micro-frontend-oriented) and `docs/frontend-standards-v2.md` (single-app-oriented) coexist** until the MF stack is fully retired → accepted; `frontend-standards.md` still governs the mobile apps regardless.

## Migration Plan

1. Scaffold `03-frontEnd` (Angular 21 project, Tailwind embedded config, Vitest, `ngsw-config.json`, base `core/`, `private/`, `public/`, `shared/` structure) — no feature modules yet.
2. Port shared layout (`LayoutComponent`: sidebar + navbar + footer, replacing `mf-cc-header`/`mf-cc-footer`/`mf-cc-aside-navbar`) and the `authInterceptor` + role guards (replacing `mf-cc-auth`), validated against the live auth API.
3. Port feature modules one at a time, each independently validated before starting the next: Operaciones → Inventario → Órdenes de Compra → Mermas → Configuración.
4. Migrate the shared ApexCharts wrapper and any charts used by the ported modules.
5. Full navigation parity check: every route/section reachable in the current single-spa shell is reachable in `03-frontEnd` under the same paths and role gates.
6. Enable the Angular Service Worker for the production build and verify PWA install/offline behavior.
7. Cut production traffic to `03-frontEnd`; retire `cc-front-general` (root-config), the SystemJS import maps, and the 11 migrated MF repos' deploy pipelines.
8. Rollback strategy: until step 7, the existing single-spa stack keeps running untouched and unaffected — rollback is simply continuing to serve traffic from it. After step 7, rollback requires re-enabling the retired MF pipelines, so step 7 is the point of no easy return and should follow an explicit go/no-go check.

## Open Questions

- Does `cc-library-front`'s SCSS design system get ported into Tailwind tokens verbatim, or re-derived from the live rendered UI? Resolved during `frontend-shared-ui-kit` implementation, not blocking scaffold work.
- Do the 4 Ionic/Capacitor mobile apps eventually consume shared code from `03-frontEnd` (e.g., models, API services), or remain fully independent? Out of scope for this change; noted for a future proposal.
- What is the concrete go/no-go checklist for Migration Plan step 7 (production cutover)? To be defined once module porting is underway and real parity data exists.
