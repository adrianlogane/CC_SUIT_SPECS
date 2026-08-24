## Context

`03-frontEnd` already carries a glassmorphism design language established across three prior changes: `frontend-tenant-theming-refresh` (CSS-custom-property brand tokens, glass-surface convention D5/D6, `ThemeService`), `frontend-forms-organic-redesign` (input/label/button recipe D2, 2-col grid D3, bordered sub-section D4), and `frontend-private-nav-menu` (full sidebar). Stitch project `projects/11007884137226839416` was generated from a text-prompt brief (`docs/stitch-screen-export.md`) describing that exact language, so the two are related but not identical — Stitch introduced concrete choices (stat-card anatomy, table density, badge treatments, chart-container framing) that weren't fully specified in the prior changes' design docs. This change reconciles the two: Stitch's screens become the source of truth for component-level detail, while the existing token/class conventions (D2–D6) remain the source of truth for *how* those details are expressed in Tailwind classes (i.e., Stitch's sample hex colors are translated to the existing `brand-primary`/`brand-secondary`/`brand-accent` var-backed tokens, never hardcoded).

The Inventario Dashboard (`/private/inventario/dashboard.page.ts`) is a pre-existing route with static/placeholder content and no sidebar link (confirmed in the prior screen-inventory survey). Stitch proposes populating it with 3 KPI stat cards and 3 charts. A backend audit (this change) confirmed no `16-CC_SUITE_SERVICES` endpoint currently returns the aggregate data those widgets need — every existing `inventario-api`/`services-api-maestra` endpoint returns either a raw record list or a scalar scoped to one inventory session or one branch. Note: `docs/data-model.md` describes an aspirational `cc-inventario-service` with `StockRecord`/`StockMovement` entities that does not match the actually-implemented `ccsuite_inventario` schema (`inventarios`, `producto_escaneado` tables) found in the real Lambda code — this design targets the real schema, not the aspirational doc.

## Goals / Non-Goals

**Goals:**
- Every one of the 29 screens catalogued in `docs/stitch-screen-export.md` visually matches its corresponding Stitch screen's layout/component structure (stat cards, table density, badge styles, chart framing, spacing), expressed through the app's existing token system.
- The Inventario Dashboard renders real, tenant-scoped data for all 3 stat cards and 3 charts, sourced from a new backend aggregate endpoint.
- The Inventario Dashboard becomes reachable from the sidebar (currently orphaned).
- No regression to existing Vitest/Jest suites; no change to any non-visual business logic, validation, or API contracts outside the new dashboard endpoint.

**Non-Goals:**
- Re-litigating the underlying design tokens/conventions (D2–D6) — those are inherited as-is from `frontend-tenant-theming-refresh`/`frontend-forms-organic-redesign`, not redesigned here.
- Building out `docs/data-model.md`'s aspirational `cc-inventario-service` — the new endpoint is scoped narrowly to the dashboard's needs against the real schema, not a full service rewrite.
- Historical backfill or a data warehouse — the growth-trend chart uses whatever historical `inventarios`/`producto_escaneado` rows already exist; no synthetic seeding.
- Mobile/tablet-specific Stitch variants — only the DESKTOP screens were generated and are in scope.

## Decisions

1. **CORRECTED 2026-07-29 — Stitch's actual generated HTML/screenshot is the binding reference, downloaded and compared screen-by-screen, not re-derived from memory of the generation prompts.** The first implementation pass (tasks 2–9, initially marked complete) applied the project's *pre-existing* D2–D6 token conventions to each screen and treated the original `generate_screen_from_text` prompts as sufficient reference — it never actually fetched and compared Stitch's rendered output. The user caught this: `/private/operaciones/areas` looked nothing like Stitch's "Mantenedor de Áreas - CC Suite" screen, and a manual fix was needed on Login before this was even flagged, confirming the process didn't do what it claimed. Corrected process, now mandatory for every screen:
   1. Download that screen's actual generated HTML via `get_screen`'s `htmlCode.downloadUrl`, saved to `CC_SUIT_SPECS/stitch/<screen-slug>.html` (kept as a permanent local reference, not a scratch file — future redesigns compare against these files).
   2. Read the downloaded HTML and its screenshot side-by-side with the current `03-frontEnd` template for that route.
   3. Rework the Angular template so its actual layout/spacing/hierarchy/component choices match what Stitch rendered — not just "uses the same button/card recipe" — translating Stitch's static markup into real bindings, `@if`/`@for`, and the app's token classes (colors still route through `brand-primary`/etc., never hardcoded — that part of the original decision was correct and stands).
   4. Screenshot the reworked `03-frontEnd` route and compare against the downloaded Stitch screenshot before marking the screen done.
   - *Original alternative considered, now rejected outright*: relying on the generation prompts as a stand-in for the actual output. This was the mistake — an LLM's rendered output does not reliably match its own generation instructions closely enough to skip verification against the real artifact.
   - *Alternative still rejected*: using Stitch's `edit_screens`/code-export as a literal drop-in. Stitch's HTML has no Angular bindings, uses placeholder copy, and hardcodes colors, so it's a visual reference to translate from, not code to paste in.

2. **New stat-card and chart-container as shared standalone components** (`app-stat-card`, extending the existing `app-apex-chart` wrapper with a consistent card frame) rather than one-off markup per dashboard. Both Stitch's Inventario Dashboard and other modules' list headers reuse the same stat-card anatomy (value + label + trend delta), so a shared component avoids duplicating the D5 glass-card recipe five times.
   - *Alternative considered*: inline markup per screen (matches the "no premature abstraction" principle). Rejected specifically here because the stat-card pattern is reused verbatim (not just similar) across screens per the Stitch set — this is the repeated-pattern case the project's own principles call out for extraction.

3. **New backend endpoint(s) scoped narrowly, not a general "analytics service."** Add `GET /inventario/dashboard-stats?tenantId=...` (name TBD in tasks) to the existing `inventario-api` Lambda group, backed by a small number of new aggregate SQL queries (stock value = `SUM(quantity * unit_price)` joined against `services-api-maestra` pricing; low-stock = `COUNT(*) WHERE quantity < threshold`; per-branch counts = `GROUP BY sucursal`; growth = `GROUP BY DATE_TRUNC('month', created_at)`).
   - *Alternative considered*: a new standalone `analytics-api` service. Rejected — the data lives entirely in `ccsuite_inventario` tables already owned by `inventario-api`; a new service would add a deployment unit and cross-service call for no isolation benefit at this scale.

4. **Low-stock threshold is tenant-configurable, defaulting to a fixed value if unset**, consistent with the tenant-config pattern already used for theming (`ThemeService`/`config/theming`). Exact field name and default are an open question (see below).

## Risks / Trade-offs

- [Risk] Stitch's generated screens include placeholder data and layout choices an LLM invented (e.g. specific stat values, chart types) that may not match real operational needs → Mitigation: treat Stitch output as a *starting* layout, not a locked spec; flag any screen where the Stitch layout doesn't fit real data shape during task implementation rather than forcing a fit.
- [Risk] `docs/data-model.md` describing a different (aspirational) inventory schema than what's implemented could mislead future readers → Mitigation: this design explicitly calls out the discrepancy; no fix to `data-model.md` is in scope here, but it's worth a follow-up doc correction outside this change.
- [Risk] Adding a stock-value aggregate requires joining `ccsuite_inventario` quantity data with `services-api-maestra` pricing, a cross-database join — must confirm both live in the same RDS instance/are queryable together before implementation. → Mitigation: verify connectivity in the first implementation task before building the full query; fall back to a two-step application-level join (fetch quantities, then batch-fetch prices) if a single SQL join isn't feasible.
- [Trade-off] Introducing `app-stat-card`/shared chart-container now (Non-Goal boundary aside) is a small scope increase over strictly per-screen edits, but avoids five near-identical implementations that would need to be kept in sync manually.

## Migration Plan

- No data migration. The new backend endpoint is additive (new route, no changes to existing endpoints/contracts).
- Frontend visual changes are template/style-only across existing routes — no routing changes except adding the Inventario Dashboard's sidebar link.
- Deployable independently per module (each of the 6 module sections in tasks.md can ship as its own reviewed commit); no big-bang cutover required.
- Rollback: revert the specific module's template changes (frontend) or the new Lambda/route (backend) independently — no shared migration state to unwind.

## Open Questions

- Exact low-stock threshold source: a new tenant-config field, a per-product `reorder_point` column, or a fixed system-wide default? Needs a decision during backend task implementation, defaulting to a fixed sensible constant (e.g. quantity < 10) if no per-tenant/per-product config exists.
- Whether `ccsuite_inventario` and the maestra pricing tables are reachable in a single SQL connection/join, or require an application-level join across two service DB connections (affects query design, see Risk above).
- Whether any other module besides Inventario needs a stat-card dashboard in this pass, or whether Inventario is the only one Stitch proposed one for (current answer, per the screen inventory: yes, only Inventario has a dashboard-style screen).
