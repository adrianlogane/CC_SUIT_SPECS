# Mermas Module — Angular 21 Port Implementation Plan

Target repo/worktree (do the actual implementation here, do not change branch):
`/Users/adrianlogane/Desarrollo/06-ComercialCastro/.worktrees-frontend/mermas`
(branch already checked out: `feature/frontend-angular21-consolidation-mermas`)

Source (read-only reference):
`/Users/adrianlogane/Desarrollo/06-ComercialCastro/03-microFront/repos/cc-mermas-front/src/app/`

This plan is research + design only. No code has been written. Follow it screen-by-screen,
TDD-first, one commit per logical unit, exactly like the already-ported Operaciones module
(`src/app/private/operaciones/areas`, `src/app/private/operaciones/solicitudes`) — those two
folders are the canonical style reference; re-read `areas-list.page.ts/.html/.spec.ts` and
`solicitudes-list.page.ts` before starting if memory of their exact shape has faded.

---

## 1. What Mermas actually does

A "Registro de Merma" (waste/shrinkage record) is created by a branch employee: they scan/search
products by barcode, assign each a "tipo de merma" (waste category: otros, consumo interno,
locales, casino, calidad, producción, operacional, vencimiento, clientes — ids 1–9) and a
quantity, building up a list of "mermas" (line items) in-memory before submitting the whole
registro in one POST. Screens:

- **Lista** (`/mermas`) — paginated table of submitted registros, with a date filter and a
  manual refresh button. Each row can be opened in "Detalle".
- **Crear** (`/mermas/crear`) — the main authoring screen: search-by-barcode → quantity/tipo
  modal → running table of line items (edit/delete each) → final "Terminar Registro" save.
- **Detalle** (`/mermas/:id`) — read-only table of the line items belonging to one submitted
  registro.
- **Editar** (`/mermas/:id/editar`) — loads a registro's items and lets the user tweak
  tipo/cantidad per row via inline `<select>`/`<input>`. **Important**: in the source app this
  screen's "Actualizar" button only `console.log`s the edited array — there is no service call
  that persists the edit. It is a genuinely incomplete/dead-end feature upstream. Port the UI
  faithfully (routing + inline editing state) but do not invent a save endpoint that doesn't
  exist in the source; flag this clearly in code comments and in the final report.

No dashboard/chart screen exists in Mermas — **ApexCharts is not needed** for this module.

---

## 2. Models — `src/app/core/models/merma.model.ts`

Port `producto.type.ts`, `tipoMerma.type.ts`, `merma.type.ts`, `registro.type.ts`,
`default.interfaces.ts` (Sucursal — **do not port**, see §6) into one file, using `interface`
(not `type`) to match `area.model.ts` / `solicitud.model.ts` conventions. Suggested shape:

```ts
export interface Producto {
  proId?: number;
  articulo?: string;
  descripcion?: string;
  stock?: number;
  inactivo?: boolean;
  grupo?: string;
  unidadMedida?: string;
  unidadMedidaSapId?: number;
  codigoBarra?: string;
  articuloInventario?: boolean;
  proveedor?: string;
  precio?: number;
  cantidadBase?: number;
  precioUM?: number;
  isWeight?: boolean;
}

export interface TipoMerma {
  id: number;
  nombre: string;
  sapCode: string;
}

export interface Merma {
  id: number;
  producto_codigo: string;
  producto_cantidad: number;
  monto_neto: number;
  reg_id: number;
  tipo_id: number;
  unidadMedida?: string;
  unidadMedidaSapId?: number;
  producto_articulo?: string;
  producto_descripcion?: string;
  producto?: Producto;
}

/** Line item being assembled client-side before the registro is saved (has no id yet). */
export interface CrearMerma {
  tempId?: number;
  producto_codigo?: string;
  producto_cantidad?: number;
  producto_descripcion?: string;
  monto_neto?: number;
  tipo_id?: number;
  unidadMedida?: string;
  unidadMedidaSapId?: number;
  producto_articulo?: string;
  producto: Producto;
}

export interface Registro {
  id: number;
  sucursal: string;
  responsable: string;
  reg_email_responsable: string;
  ceco: string;
  fecha: string;
  tipo?: TipoMerma;
  tipo_otro?: string;
  total_perdida: number;
  reg_cantidad: number;
  sucursal_sap_id?: number;
  mermas?: Merma[];
  folio?: number;
}

export interface CrearRegistro {
  ceco?: string;
  sucursal?: string;
  sucursal_id?: number;
  sucursal_sap_id?: number;
  responsable?: string;
  reg_email_responsable?: string;
  fecha?: string;
  tipo_otro?: string;
  total_perdida?: number;
  reg_cantidad?: number;
  mermas?: CrearMerma[];
}

export interface SearchRegistros {
  ceco?: string;
  fecha?: string;
  responsable?: string;
  sucursal?: string;
  tipo_id?: number;
  limit?: number;
  offset?: number;
}

export interface GetRegistrosResponse {
  registros: Registro[];
  fecha: string;
}
```

Note the source's `getRegistros` response shape is genuinely `{ registros, fecha }` (see
`mermas.service.ts` line 33 and `lista.component.ts` line 84-85) — the `fecha` at the top level
is the filter's echoed date, not per-row. Keep `GetRegistrosResponse` typed that way rather than
inferring an array-only response; the list page still needs a per-row-derived "Enviado / Error /
Pendiente" status the same way `lista.component.html` line 44-46 does it (`folio` set → Enviado,
`errores.length>0` → Error, else Pendiente) — but note the source's `Registro`/`Merma` types
don't actually declare `errores` anywhere; it's read off the raw untyped payload. Add `errores?:
{ message: string }[]` to `Registro` if you want to type this properly, or keep the status
column simply as `folio ? 'Enviado' : 'Pendiente'` and drop the untyped "Error" branch — call
this out as a simplification if you drop it (recommended: the "Error" branch could not be
reproduced end-to-end from what's visible in this source tree, since nothing in `mermas.service.ts`
ever populates per-registro `errores`).

Also add, in the same file or a separate `producto.model.ts`:
```ts
export interface ArtNumberProducto {
  pro_numero_articulo: string;
  pro_descripcion: string;
  pro_proveedor: string;
  grupo: string;
}
```
(only if you end up needing it — grep the source again before porting; it did not appear to be
consumed by any of the 4 screens or partials, only declared. If unused, skip it — do not port
dead types.)

---

## 3. Services — `src/app/core/services/`

Three services, one per source service file, **all using `environment.apiUrl`** per project
convention (never per-microservice URLs from the old `environment.APIS.*`):

### `merma.service.ts` (from `mermas.service.ts`)
```ts
@Injectable({ providedIn: 'root' })
export class MermaService {
  private readonly http = inject(HttpClient);

  list({ ceco, fecha, responsable, sucursal, limit, offset }: SearchRegistros) {
    const queryParams =
      `ceco=${ceco ?? ''}&fecha=${fecha ?? ''}&responsable=${responsable ?? ''}` +
      `&sucursal=${sucursal ?? ''}&limit=${limit ?? ''}&offset=${offset ?? ''}`;
    return this.http.get<GetRegistrosResponse>(`${environment.apiUrl}/registros?${queryParams}`);
  }

  save(registro: CrearRegistro) {
    return this.http.post<Registro>(`${environment.apiUrl}/registros`, registro);
  }

  getById(id: number | string) {
    return this.http.get<{ registro: Registro }>(`${environment.apiUrl}/registros/${id}`);
  }
}
```
Naming: call the class `MermaService` (singular, matches `AreaService`/`SolicitudService`
singular-domain naming) even though the source called it `MermasService` — your call, but be
consistent with the file name you choose. **Do not port `getSucursales`** — it was dead code in
the source (never called from any of the 4 screens); the branch-selection need is covered by
reusing the existing `SucursalService` (see §6).

Drop the buggy `queryParams += &limit=${offset}` line from the source (`mermas.service.ts` line
30 uses `limit` twice instead of `offset` — this is a bug in the source, do not reproduce it;
use `offset=${offset}`).

### `producto.service.ts`
```ts
@Injectable({ providedIn: 'root' })
export class ProductoService {
  private readonly http = inject(HttpClient);

  findByCode(codigo: string) {
    return this.http.get<Producto[]>(`${environment.apiUrl}/productos?codigoBarra=${codigo}&limit=1`);
  }
}
```
The source has both an Observable-based `findByCode` (used by `quantity-modal`) and a
`fetch`-based `findByCodeFetch` (used by `editar.component.ts`). **Collapse to one
Observable-based method** — there is no architectural reason for the fetch variant to survive
the port; `EditarComponent`'s use of raw `fetch` was almost certainly just inconsistency in the
source, not a deliberate choice. Use the single HttpClient-based method everywhere, including in
the ported Editar screen (`switchMap`/`subscribe` instead of `await fetch(...).json()`).

### `tipo-merma.service.ts`
Original service is a signal-backed singleton with `sessionStorage` caching — this pattern is
**not used anywhere else in the target app** (Areas/Solicitudes just re-fetch `getAllTipos()` in
each page's constructor with a plain signal, no session cache, no dedicated "types" service
wrapping the http call with cache-first logic). To stay consistent with established target
conventions, **flatten this to a plain stateless service**, and let each screen's own component
signal hold the fetched list (same shape as `AreasListPage._tipos`):

```ts
@Injectable({ providedIn: 'root' })
export class TipoMermaService {
  private readonly http = inject(HttpClient);

  list() {
    return this.http.get<TipoMerma[]>(`${environment.apiUrl}/tipos`);
  }
}
```
Consumers (`MermasListPage`, `NuevaMermaPage`/quantity+edit modals, `DetalleMermaPage`,
`EditarMermaPage`) each call `.list()` once in their constructor and hold the result in their own
`signal<TipoMerma[]>([])`, exactly like `AreasListPage` does with `_tipos`. This removes the
`sessionStorage` cache and the synchronous `getTipo(id)` lookup helper as a *service* method —
re-express `getTipo` as a small local helper/computed in each component instead
(`tipos().find(t => t.id === id)?.nombre ?? 'No disponible'`), OR (cleaner, less duplication)
put a single free function `findTipoMermaNombre(tipos: TipoMerma[], id: number): string` in a
small `merma.helpers.ts` alongside `formatCaja`/`toCLP` (see §4) and import it everywhere instead
of duplicating the ternary/find in 3 different components.

**⚠ Endpoint collision to flag/verify with backend before implementing:** the source's tipo
endpoint was `${environment.APIS.MERMAS}/tipos` (mermas microservice). The already-ported
`AreaService.getAllTipos()` also calls `${environment.apiUrl}/tipos` (`TipoSolicitud`, a totally
different resource, from the old Operaciones/OPE microservice). Under the consolidated single
`environment.apiUrl` gateway both would hit the literal same path with different expected
response shapes. Per project convention ("keep the same resource path segments the original
service used") this plan still specifies `/tipos` literally — **do not silently invent a
different path** — but call this out explicitly when reporting back, since it may need
disambiguating server-side (e.g. `/mermas/tipos` vs `/tipos`) before this endpoint actually works
against the real consolidated backend. Do not guess; ask/verify.

---

## 4. Helpers — `src/app/core/helpers/merma.helpers.ts` (or `shared/`)

Port straight across, pure functions, fully typed, no behavior change:
- `chileanDate(date: string): string` — `Intl.DateTimeFormat('es-CL').format(new Date(date))`
- `formatCaja(um: string | undefined, exception?: { type: string; um: string } | null): string`
- `toCLP(amount: number): string` (only if actually used by a ported screen — grep before
  porting; it doesn't appear to be referenced by any of the 4 screens/partials in this source
  tree, so it may be portable-but-unused; skip if genuinely dead)
- `daysDiff(fecha: string): string` (same caveat — verify a consumer exists before porting; not
  seen referenced from `lista`/`crear`/`editar`/`detalle`/`partials`)

Check `src/app/core/services/*.ts` and existing `helpers`/`utils` files in the target repo first
— there is no existing helpers folder yet in `core`, so this will be a new addition; a flat
`src/app/core/helpers/merma.helpers.ts` is fine, or colocate under
`src/app/private/mermas/merma.helpers.ts` if you'd rather keep it feature-scoped (it's genuinely
Mermas-specific, unlike `AuthService`/`ToastService` which are cross-cutting) — feature-scoped
is the better call here, consistent with keeping `AreasFilterInput`/`AreasPageEvent` types local
to `areas-list.page.ts` rather than in `core`.

---

## 5. State — a feature-scoped "in-progress registro" store

The source's `MermasStore` (`src/app/store/mermas.store.ts`) is a signal-based singleton holding
the in-progress `CrearRegistro` and its `CrearMerma[]` line items while the Crear screen and its
two modals (quantity-modal for "add", edit-modal for "edit an existing line") all mutate the same
list. This cross-component-tree mutation is the one piece of real shared state Mermas needs, and
it doesn't have a direct analog in Areas (no multi-step wizard) — Solicitudes gets closest with
`DragAndDropImagesComponent` but that communicates via plain `@Output()`, not a shared store.

Recommendation: keep an injectable store, but:
- Name it `NuevaMermaStore`, and put it under
  `src/app/private/mermas/nueva/nueva-merma.store.ts` (feature/route-scoped, not `core/services`,
  since nothing outside the Crear screen subtree touches it, mirroring how
  `AreasFilterInput`/`AreasPageEvent` stay local to the areas feature).
- Keep `@Injectable({ providedIn: 'root' })` for simplicity (matches source), and **always call
  `cleanUp()`** both on successful-save-close and on "salir sin guardar", exactly like the source
  does — otherwise a stale in-progress registro would leak into the next visit to `/mermas/crear`
  in the same SPA session (a real bug risk since this is a root singleton, not route-scoped).
- Re-derive `responsable` / `reg_email_responsable` / `sucursal*` from `AuthService` and a
  user-picked Sucursal (see §6) instead of `JSON.parse(localStorage.getItem('currentUser'))`.

```ts
@Injectable({ providedIn: 'root' })
export class NuevaMermaStore {
  private readonly _registro = signal<CrearRegistro | null>(null);
  private readonly _mermas = signal<CrearMerma[] | null>(null);
  private readonly _currentMerma = signal<CrearMerma | null>(null);

  readonly registro = this._registro.asReadonly();
  readonly mermas = this._mermas.asReadonly();
  readonly currentMerma = this._currentMerma.asReadonly();

  initRegistro(input: { fecha: string; sucursalId: number; sucursalNombre: string;
    responsable: string; email: string }): void { /* ... */ }

  setCurrentMerma(merma: CrearMerma): void { this._currentMerma.set(merma); }
  addMerma(merma: CrearMerma): void { /* assign tempId, compute monto_neto, push, sync totals */ }
  updateMerma(merma: CrearMerma): void { /* find by tempId, patch tipo_id/producto_cantidad */ }
  deleteMerma(merma: CrearMerma): void { /* splice by tempId */ }
  cleanUp(): void { this._registro.set(null); this._mermas.set(null); this._currentMerma.set(null); }
}
```
Port `updateMermasRegistro`'s total/cantidad recompute logic (source lines 69-77) as a private
method called from `addMerma`/`updateMerma`/`deleteMerma`, same as the source does. Keep
`monto_neto = producto.precio * producto.cantidadBase` calc (source `addMerma` line 89) — this
is business logic, don't touch it.

---

## 6. Sucursal / current-user adaptation (real behavior change — flag prominently)

Source `MermasStore.setRegistro` (lines 40-59) pulled `sucursal`/`sucursal_id`/`sucursal_sap_id`
straight off `currentUser.branchOffice.branch.*` from a Keycloak-issued `localStorage` blob. The
target app's `AuthService` has **no branchOffice concept** (JWT payload only exposes
role/userId/userName/email — see `auth.service.ts`). This is exactly the kind of adaptation the
task brief calls out.

**Plan**: add a Sucursal `<select>` to the Crear screen (same UX as
`nueva-solicitud.page.html` lines 6-13), reusing the **already-ported**
`src/app/core/services/sucursal.service.ts` (`SucursalService.list()` →
`GET ${environment.apiUrl}/sucursales`) — do not create a second Mermas-specific sucursal
service/endpoint; the resource is already modeled (`Sucursal { id, nombre }` in
`solicitud.model.ts`) and re-fetching it here is exactly the DRY move. `responsable` /
`reg_email_responsable` come from `authService.getCurrentUserName()` /
`authService.getCurrentUserEmail()`, matching how `nueva-solicitud.page.ts` populates
`usuarioNombre`/`usuarioEmail` (lines 124-125). `ceco` had no real source of truth upstream
either (`MermasStore` hardcoded `ceco: 'test'`, literally a placeholder/dead value in the source
— see line 47) — simplify by dropping it from the payload entirely unless the backend genuinely
requires it (verify against the `/registros` POST contract; if required, add a plain text input
for it since there's no session data to derive it from anymore).

Also note: `sucursal_sap_id` was sourced from `currentUser.branchOffice.branch.sapCode` upstream
— the target `Sucursal` model (`solicitud.model.ts`) only has `{ id, nombre }`, no SAP code. If
the `/registros` POST genuinely needs `sucursal_sap_id`, that field must be added to the shared
`Sucursal` interface and to whatever `SucursalService.list()` returns from the backend — this is
a backend-contract question, not something to fabricate client-side. Flag it; don't guess a
value.

---

## 7. Screens

Directory: `src/app/private/mermas/`. Naming convention mirrors
`areas-list.page.ts`/`solicitudes-list.page.ts` (list) and `nueva-solicitud.page.ts`/
`detalle-solicitud.page.ts` (create/detail) — i.e. `<verb-or-list>-merma(s).page.ts`.

```
src/app/private/mermas/
  mermas.routes.ts
  lista/
    mermas-list.page.ts / .html / .spec.ts
    merma-filters.ts / .html                 (fecha-only filter form, mirrors area-filters.ts)
  nueva/
    nueva-merma.page.ts / .html / .spec.ts
    nueva-merma.store.ts / .spec.ts
    merma-quantity-modal.ts (+ inline template, mirrors quantity-modal.component.ts) / .spec.ts
    merma-edit-modal.ts (+ inline template, mirrors edit-modal.component.ts) / .spec.ts
  detalle/
    detalle-merma.page.ts / .html / .spec.ts
  editar/
    editar-merma.page.ts / .html / .spec.ts
```

### 7.1 `mermas-list.page.ts` (from `lista.component.ts`)
- Signals: `_registros`, `_fechaFiltro` (the response-echoed date used in the empty-state
  message), `_loading`, `_showFilters`, `_tipos` (fetched once via `TipoMermaService.list()`,
  only needed if you keep a tipo column/filter — source list table doesn't actually show tipo,
  only folio/estado/fecha/responsable/cantidad, so **`_tipos` is not needed on this screen at
  all** — don't port it here, it was never used by `lista.component.html`).
- `buscar(filtros)`: calls `MermaService.list()`, sets `_registros`/`_fechaFiltro`, flips
  `_loading`. Reproduce the pagination params (`limit`/`offset`) the same way
  `AreasListPage.pageChange`/`nextPage`/`previousPage` do (source used a PrimeNG
  `TableLazyLoadEvent`; replace with the same plain `{ rows, first }` shape
  `AreasPageEvent` uses, and copy Areas' `nextPage`/`previousPage` pattern verbatim — do not
  reintroduce PrimeNG's lazy-load event type).
- `toggleFilters()`, `redirectToCreate()` (`router.navigateByUrl('/private/mermas/crear')` —
  confirm exact base path once `mermas.routes.ts` is wired into `app.routes.ts`, see §8),
  `redirectToDetail(id)` (`router.navigateByUrl(`/private/mermas/${id}`)`).
- Drop `this._currentUser` entirely; `responsable` filter default (source line 76) doesn't need
  porting as a forced filter — verify with product intent, but simplest-and-consistent-with-
  Solicitudes is to let admins see everything and scope by user only if role isn't privileged,
  exactly like `SolicitudesListPage` does (`solicitudes-list.page.spec.ts` lines 69-97 show the
  exact pattern: admin/super_admin unscoped, everyone else scoped by `usuarioId`). **This is a
  deliberate behavior improvement over the source** (which force-filtered every list by the
  literal current user's full name string — a fragile match on `responsable`), flag it as an
  adaptation.
- Table markup: plain Tailwind `<table>` exactly like `areas-list.page.html`, with a status cell
  computed as `folio ? 'Enviado' : 'Pendiente'` (see §2's note about the untyped Error branch).
  Replace PrimeNG `p-skeleton` loading rows with the same `@if (loading()) { <tr><td colspan=... >
  Cargando…</td></tr> }` pattern Areas uses — don't try to reproduce true skeleton shimmer, no
  other ported screen does either.
- `actualizar()`: just re-run `buscar()` with the current filters. **Fold `btn-actualizar` into
  a plain inline `<button>` + method** — it's a one-line `EventEmitter` wrapper in the source
  with no independent logic; splitting it into its own component/spec doesn't match how trivial
  buttons are handled in Areas/Solicitudes (they're all inline `<button>` elements, see
  `areas-list.page.html` lines 8-10). Flag as a simplification.
- Filter subcomponent `merma-filters.ts`: fecha-only reactive form, structurally identical to
  `area-filters.ts` (swap the `area`/`tipo` fields for a single `fecha` date field). Emits
  `{ fecha: string | null }`.

### 7.2 `nueva-merma.page.ts` (from `crear.component.ts` + all 3 partials)
- Constructor: `nuevaMermaStore.initRegistro(...)` using `SucursalService`+`AuthService` values
  once the user picks a sucursal (source called `setRegistro` unconditionally in the
  constructor before any sucursal was known, because it read it from `currentUser`; now that
  sucursal is a user choice, `initRegistro` needs to be re-callable / reactive to the sucursal
  `<select>` changing — simplest: keep `fecha`/`tipo_otro` seeded eagerly like the source, but
  only actually build the full `CrearRegistro` (with sucursal fields) inside `saveRegistro()`
  right before the POST, pulling the then-current sucursal selection. This avoids needing a
  reactive store update every time the select changes).
- `merma-quantity-modal`: barcode search input + "Agregar" button (`ProductoService.findByCode`),
  Tailwind modal overlay (copy `area-form-modal.html`'s backdrop/dialog div structure) replacing
  `p-dialog`, grid of tipo-merma "cards" replacing the PrimeNG `*ngFor` grid (plain `@for` +
  `[class.selected]`), quantity `<input type="number">`. **Icons**: source used 9 different SVG
  icons per tipo id (`otros.svg`, `consumo_interno.svg`, etc. via `AssetsService.getAsset()` and
  a `[ngSwitch]` on `tipo.id`) — the target app has **no `AssetsService`, no icon asset pipeline,
  and no icon usage anywhere in Areas/Solicitudes** (they use plain text/buttons only, see
  `area-form-modal.html`, `nueva-solicitud.page.html`). Do not port `AssetsService` or the icon
  files. Replace the icon-per-card with a plain text-only card (`tipo.nombre` only), matching
  how every other ported screen presents options as `<select>`/text — flag this as an
  intentional simplification (visual regression, not a functional one) rather than silently
  dropping it without comment.
- On "Aceptar": build `CrearMerma` and call `nuevaMermaStore.addMerma(merma)`, same fields as
  source `accept()` (lines 187-196), computing `monto_neto` via `precio * cantidadBase *
  cantidad` — this calc already lives in the store now (§5), so the modal only needs to gather
  `{ producto, producto_cantidad: cantidad, tipo_id }` and let the store fill in the derived
  fields; don't duplicate the calc in both places.
- `merma-edit-modal`: same tipo-card grid + quantity input, pre-filled from
  `nuevaMermaStore.currentMerma()`, calls `nuevaMermaStore.updateMerma(...)` on accept. Trigger:
  an inline "Editar" text button per table row (Tailwind, matches `area-form-modal.html`'s
  `Editar` link styling) that first calls `setCurrentMerma(merma)` then opens the modal — same
  two-step source did (`crear.component.ts` `editMerma()` → `edit-merma-modal`'s own constructor
  reads `_store.currentMerma`). Keep this two-step; it's the one piece of inter-component
  coordination the store exists for.
- Line-items table: plain Tailwind table, `FormatCaja` pipe-as-function (import from
  `merma.helpers.ts`) applied to `merma.producto.unidadMedida`, delete button per row
  (`nuevaMermaStore.deleteMerma(merma)`).
- Save flow: `saveRegistro()` → `MermaService.save(registro)`. Replace the source's custom
  `ResponseSaveModalComponent` (success/error full-screen dialog + SweetAlert-style copy) with
  `ToastService.show({...})` calls — **no bespoke result modal**, consistent with how
  Areas/Solicitudes report outcomes (`ToastService` everywhere, no modal-based success/error UI
  anywhere else in the app). On success, also `router.navigateByUrl('/private/mermas')` (source's
  `close()` did an equivalent navigate-away after the modal closed). On error, keep the user on
  the page (matches `nueva-solicitud.page.ts`'s error handling: just reset `saving`, no
  navigation).
- `salir()`: `nuevaMermaStore.cleanUp()` then navigate back to the list — replace
  `navigateToUrl` (single-spa global function, meaningless outside the old shell) with
  `Router.navigateByUrl` via `inject(Router)`, same as `redirectToCreate`/`redirectToDetail` in
  the list page.
- Drop the commented-out dead code blocks from the source template (the barcode search `<input>`
  cut-out at the top of `crear.component.html` lines 10-19, and the huge commented `p-table` block
  in `editar.component.html` lines 15-84) — don't port comments-only dead markup.

### 7.3 `detalle-merma.page.ts` (from `detalle.component.ts`)
Straightforward read-only port: `route.snapshot.paramMap.get('id')` → `MermaService.getById(id)`
→ render `registro.mermas` in a plain Tailwind table (Artículo/Descripción/Código de
barra/UM/Tipo de merma/Cantidad columns, same as source). Needs its own `_tipos` signal (fetched
via `TipoMermaService.list()`) to resolve `tipo_id → nombre` via the shared helper from §4. A
"Volver" button navigates back to the list (source's button had no click handler at all —
`detalle.component.html` line 61 — wire it up properly this time; that's a straightforward bug
fix, not a scope change).

### 7.4 `editar-merma.page.ts` (from `editar.component.ts`)
Port the `ngOnInit` sequence: `MermaService.getById(id)` → for each merma, fetch its product via
`ProductoService.findByCode(merma.producto_codigo)` and merge `descripcion`/`precio`/
`cantidadBase`/`isWeight` onto the row (source did this serially with `await` inside a `for...of`
— acceptable to keep serial, or switch to `forkJoin`/`switchMap` if you want it parallel; either
is a legitimate improvement, note whichever you pick). Inline `<select>` (native, replacing
`p-dropdown`) bound to `mermas[i].tipo_id`, inline `<input type="number">` bound to
`mermas[i].producto_cantidad`, exactly as source. **`updateMermas()` stays a no-op / TODO** per
§1 — do not fabricate a PATCH endpoint that was never implemented upstream; leave a clear
`// TODO: no persistence endpoint existed in the source app for this screen` comment and mention
it prominently in your final report so it isn't mistaken for an oversight later.

---

## 8. Routes

`src/app/private/mermas/mermas.routes.ts`:
```ts
import { Routes } from '@angular/router';

export const mermasRoutes: Routes = [
  { path: '', loadComponent: () => import('./lista/mermas-list.page').then((m) => m.MermasListPage) },
  { path: 'crear', loadComponent: () => import('./nueva/nueva-merma.page').then((m) => m.NuevaMermaPage) },
  { path: ':id', loadComponent: () => import('./detalle/detalle-merma.page').then((m) => m.DetalleMermaPage) },
  { path: ':id/editar', loadComponent: () => import('./editar/editar-merma.page').then((m) => m.EditarMermaPage) },
];
```

**Do not touch `src/app/app.routes.ts`.** Exact entry to report for manual merge (mirrors the
`operaciones/areas` / `operaciones/solicitudes` children entries in the current file):
```ts
{
  path: 'mermas',
  loadChildren: () => import('./private/mermas/mermas.routes').then((m) => m.mermasRoutes),
},
```
placed as a sibling of the two existing `operaciones/*` children under the `private` route's
`children` array.

---

## 9. Environment

No new `environment.ts` keys are required — every endpoint above hangs off the existing
`environment.apiUrl`. Do not add a Mermas-specific base URL. (If the `/tipos` collision from §3
turns out to need a distinguishing path, that changes the *path string* used in
`merma.service.ts`, not the environment file.)

---

## 10. Test plan (TDD, mirror `areas-list.page.spec.ts` / `solicitudes-list.page.spec.ts` style)

Write these specs first, confirm red, then implement:

- `merma.service.spec.ts` — `HttpTestingController`, verify `list()`/`save()`/`getById()` hit the
  expected `environment.apiUrl`-based URLs with expected query params.
- `producto.service.spec.ts` — same pattern for `findByCode`.
- `tipo-merma.service.spec.ts` — same pattern for `list()`.
- `nueva-merma.store.spec.ts` — plain unit tests (no TestBed HTTP needed, it's pure signal
  logic): `addMerma` assigns incrementing `tempId`, computes `monto_neto`; `updateMerma` patches
  the right row by `tempId`; `deleteMerma` removes it; `cleanUp` resets all three signals;
  totals (`total_perdida`, `reg_cantidad`) recompute after each mutation.
- `mermas-list.page.spec.ts` — mock `MermaService`, assert: initial load calls `list({ limit: 5
  })` (or whatever default), pagination methods pass through correct `limit`/`offset`,
  role-based scoping (privileged vs not) exactly like `solicitudes-list.page.spec.ts`'s 3 role
  tests, error path leaves an empty list + `loading() === false`, `actualizar()` re-triggers the
  same query.
- `merma-filters.spec.ts` — emits the right shape on submit/reset (mirror any existing
  `area-filters` spec if one exists, or write fresh against the `AreaFiltersComponent` shape).
- `nueva-merma.page.spec.ts` — mock `MermaService`/`ProductoService`/`TipoMermaService`/
  `SucursalService`/`AuthService`/`NuevaMermaStore`: adding a line item via the quantity modal
  flow updates the visible table; delete removes a row; `saveRegistro()` calls
  `MermaService.save` with the store's current registro; success path shows a success toast and
  navigates away; error path shows an error toast and stays; `salir()` calls `cleanUp()` and
  navigates to the list.
- `merma-quantity-modal.spec.ts` / `merma-edit-modal.spec.ts` — barcode search success/failure,
  tipo selection sets the right id, `accept()` emits the right `CrearMerma`/updates the store,
  `cancel()` resets without emitting.
- `detalle-merma.page.spec.ts` — loads and renders `registro.mermas` for the route's `:id`;
  resolves tipo names via the shared helper; error path handled gracefully.
- `editar-merma.page.spec.ts` — loads mermas + merges product data per row; inline
  `tipo_id`/`producto_cantidad` edits update local state; confirms `updateMermas()` remains a
  no-op/TODO (a test asserting no HTTP call fires on click is the right way to pin this down
  deliberately, so a future contributor doesn't "fix" it into a silent failure).

Given ~35 non-spec source files being consolidated into a leaner set (dropped: AssetsService,
sessionStorage-caching TipoMermaService, `btn-actualizar`, `ResponseSaveModalComponent`, dead
`findByCodeFetch`/`toCLP`/`daysDiff` if unused), expect roughly 8–10 new non-spec files and a
similar number of spec files, each with 3–8 tests — a reasonable target is 45–65 total assertions
across the module, similar order of magnitude to the ported Solicitudes module.

---

## 11. Verification before every commit

```bash
export NVM_DIR="$HOME/.nvm"; [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"; nvm use 22.15.0
npm test -- --watch=false
npm run build
```
Both must pass before each commit. Suggested commit breakdown (one per logical unit, each
preceded by its own red→green TDD cycle):
1. Models + helpers (no behavior, just types/pure functions)
2. `MermaService` + `ProductoService` + `TipoMermaService`
3. `NuevaMermaStore`
4. Mermas list screen (+ `merma-filters`)
5. Nueva/Crear screen + quantity modal + edit modal
6. Detalle screen
7. Editar screen
8. `mermas.routes.ts` (routing wiring only — reminder: do not touch `app.routes.ts`)

---

## 12. Summary of adaptations/simplifications to call out in the final report

1. `AuthService` (JWT-based) replaces `localStorage.currentUser` everywhere; `branchOffice` is
   gone — Crear screen gains an explicit Sucursal `<select>` reusing the existing
   `SucursalService`, rather than inferring it from the logged-in user.
2. `ceco` had no real source of truth upstream (`'test'` hardcoded) — drop it unless the backend
   contract requires it; verify rather than fabricate.
3. `sucursal_sap_id` has no home in the current `Sucursal` model — flag as a backend-contract
   gap if `/registros` truly requires it.
4. `/tipos` endpoint path collision between `AreaService.getAllTipos()` (TipoSolicitud) and the
   new `TipoMermaService.list()` (TipoMerma) under the single consolidated `apiUrl` — needs
   backend verification, kept as literal `/tipos` per the "same path segments" convention but
   flagged as a risk.
5. All PrimeNG (`p-table`, `p-dialog`, `p-dropdown`, `p-calendar`, `p-skeleton`) replaced with
   Tailwind markup per established convention; icon-per-tipo UI dropped (no `AssetsService`, no
   icon asset pipeline in the target app) in favor of text-only tipo cards — visual, not
   functional, regression.
6. `ResponseSaveModalComponent` replaced by `ToastService` (matches every other ported screen);
   navigate-away-on-success kept.
7. Trivial one-line wrapper components (`btn-actualizar`) folded into inline buttons/methods.
8. `TipoMermaService`'s `sessionStorage` cache dropped for consistency with how Areas/Solicitudes
   fetch their reference data (plain per-page-load signal, no service-level caching).
9. `findByCodeFetch` (raw `fetch`-based duplicate of `findByCode`) collapsed into the single
   Observable-based `ProductoService.findByCode`.
10. Editar screen's "Actualizar" stays a non-persisting no-op, matching the source exactly — not
    a regression introduced by the port, an existing gap in the source app being preserved
    faithfully and flagged rather than silently carried forward.
11. List screen's user-scoping changes from a fragile `responsable` name-string filter to
    proper role-based scoping (privileged roles unscoped, others scoped by `usuarioId`), matching
    the pattern already established by `SolicitudesListPage` — this is a deliberate improvement,
    not a faithful 1:1 port, call it out explicitly.
12. `toCLP`/`daysDiff` (and possibly `ArtNumberProducto`) ported only if an actual consumer is
    found among the 4 screens/partials at implementation time — otherwise treated as dead code
    and left out.
