# Órdenes de Compra (OC) module — port plan into `03-frontEnd`

Scope: task 4.3 of `openspec/changes/frontend-angular21-consolidation/tasks.md`
("Port Órdenes de Compra module from `cc-oc-front`"). This plan is for the
implementer working in the worktree
`/Users/adrianlogane/Desarrollo/06-ComercialCastro/.worktrees-frontend/oc`.

No context session file existed for this feature at planning time
(`.claude/sessions/context_session_*.md` — none found), so this plan was built
directly from (a) reading the source module at
`03-microFront/repos/cc-oc-front/src/app/pages/**`, its `services/` and
`interfaces/models/`, and (b) reading the already-ported Operaciones module in
the target worktree (`src/app/private/operaciones/areas/*`,
`.../solicitudes/*`) to mirror its exact conventions. **Read this whole
document before writing any code** — it calls out several source-repo
inconsistencies/dead code that must NOT be copied verbatim.

---

## 1. What OC actually is (source repo reconnaissance)

`cc-oc-front` (`src/app/pages/`) has 11 page areas, not 3–4 screens. Real
inventory:

| Folder | Purpose |
|---|---|
| `purchase-orders/` | **Shell** page with two lazy-loaded child tabs: `tracking/` ("Seguimiento" — open/in-progress orders) and `historic/` ("Histórico" — completed orders, `estadoId: 4`). This is the "OC LIST" screen the task calls screen #1. |
| `new-purchase-order/` | OC creation form (707 lines) — provider search, contact select/create, category+product picker with quantity, Excel bulk product import, live net/tax/total calc, draft ("borrador") support. Task's screen #2. |
| `purchase-order-detail/` | Read-only detail view by `folio` or `id` — provider info, product table, state badge, actions: download PDF, duplicate (clone), resend email. Task's screen #3. |
| `update-purchase-order/` | Edit an existing OC (reuses much of new-purchase-order's logic against `update`). |
| `purchase-order-revision/` | Approval/rejection workflow screen for privileged roles. |
| `my-purchase-orders/` | OC list filtered to the current user (`usuId`). |
| `traslado-mercancia/` | Warehouse-transfer sub-module (guías de despacho, solicitudes enviadas/recibidas) — has its own store pattern (`.store.ts`), largest sub-scope besides OC itself. |
| `receipt/` + `receptions/` | Goods-receipt against an OC (validate, details, bills-vs-OC comparative, credit notes tab). |
| `credit-notes/` | Standalone credit-notes screen. |
| `pdf-new-oc/` | Server-rendered PDF template component (not a navigable screen — used to generate the OC PDF HTML that gets rasterized). |
| `pipes/safe.pipe.ts` | `DomSanitizer` wrapper, only used by `pdf-new-oc`. |

**No ApexCharts usage anywhere in `pages/`** — confirmed via search; OC has no
dashboard/chart screen. Do not port `apex-chart` usage for this module.

### Known source-repo bug — do not copy

`purchase-orders/tracking/filters/filters.component.ts` (and its `.html`) is
**dead code**: it declares a reactive form with `invoice`, `broadcastDate`,
`provider`, `state` controls, but has no `@Input() showFilters`, no
`@Output() aplicarFiltros`, and `resetForm()`/`saveFilters()` are empty
stubs. Yet `tracking.component.html` binds
`[showFilters]="showFilters"` / `(aplicarFiltros)="aplicarFiltros($event)"` to
it. This never worked in the source app beyond rendering the fields. **When
porting, build a real filter component** (mirror
`src/app/private/operaciones/areas/area-filters.ts` /
`area-filters.html` in the worktree) with a proper `@Input() showFilters`
(or signal input) and `@Output() filtersChanged` emitting
`{ folio?, fechaEmision?, proveedor?, estadoId? }`, wired to actually call
`PurchaseOrdersService.searchOrders(...)`. Flag this fix explicitly in your
final report as an intentional behavior improvement over the source.

---

## 2. Target conventions to mirror exactly

Reference files already in the worktree (read these first, they are the
ground truth for style — this plan does not repeat their full content):

- `src/app/private/operaciones/areas/areas-list.page.ts` / `.html` — list
  page pattern: signals for `_data`/`_totalCount`/`_loading`/`_showFilters`/
  `_filters`, `.asReadonly()` public getters, constructor-time initial fetch,
  `pageChange`/`nextPage`/`previousPage`, `applyFilters`, `onCreate`/`onEdit`/
  `onDelete` handlers that refetch + toast.
- `src/app/private/operaciones/areas/area-filters.ts` / `.html` — filter
  panel pattern (`@Input() showFilters`/`tipos`, `@Output() filtersChanged`).
- `src/app/private/operaciones/areas/area-form-modal.ts` / `.html` — Tailwind
  modal-in-component pattern: trigger button + `@if (isOpen)` backdrop
  (`fixed inset-0 z-40 bg-black/40`) + centered panel (`z-50`), `ngModel`
  two-way binding, inline validation errors, `isEditMode` computed from an
  `@Input() area`. **Copy this exact backdrop/z-index/testid structure** for
  every OC modal (new contact modal, quantity modal, confirm-duplicate,
  confirm-resend).
- `src/app/core/services/area.service.ts` — service pattern:
  `inject(HttpClient)`, `environment.apiUrl` base, typed
  request/response interfaces from a sibling `*.model.ts`, query-string built
  manually with `?? ''` fallbacks (copy this exact style, it's what
  `PurchaseOrdersService.searchOrders` already does in the source, so it
  ports almost 1:1).
- `src/app/core/services/toast.service.ts` — `.show({ icon, title, text })`;
  `title` is **required** here, unlike the source repo where many calls omit
  it (e.g. `toast.show({ icon: 'error', text: '...' })`). When porting every
  such call, add a `title` (e.g. `'Error'`, `'Operación realizada con
  éxito'`) to satisfy the stricter interface.
- Routes file per module: `areas.routes.ts` / `solicitudes.routes.ts`
  exporting a `Routes` const, each entry `loadComponent: () => import(...)`.
  Registered in `app.routes.ts` as
  `{ path: 'operaciones/areas', loadChildren: () => import(...).then(m => m.areasRoutes) }`
  — **do not touch `app.routes.ts`**, just produce the equivalent entry for
  OC (see §7).

---

## 3. Models to create — `src/app/core/models/`

Reuse nothing from `src/app/core/models/solicitud.model.ts`'s `Proveedor`
type — it's a different, lighter shape (`{id, nombre, correo, telefono}`)
built for the Operaciones module's `/proveedores` endpoint and does not carry
`codigo`, `rut`, contacts, etc. that OC needs. Create OC-specific models
instead.

### `src/app/core/models/orden-compra.model.ts`

Port from `interfaces/models/purchase-order.interface.ts`,
`purchase-orders-states.enum.ts`, and `state.interface.ts`, adapted:

```ts
export interface OrdenCompraProducto {
  id?: number;
  articulo?: string;
  total: number;
  precioUnidad: number;
  cantidad: number;
  unidadMedida: string;
  unidadMedidaSapId: number;
  precioUM: number;
  cantidadBaseUM: number;
  productoId: number;
  descripcion: string;
  codigoBarra: string;
  ordenCompraId?: number;
}

export interface OrdenCompra {
  id: number;
  folio?: number;
  montoNeto: number;
  comentario: string;
  descuentos: number;
  iva: number;
  total: number;
  abierta: boolean;
  fechaEmision: string;
  necesitaAprobacion: boolean;
  aprobada: boolean;
  proveedor: string;
  proveedorRut: string;
  responsable: string;
  cambioEstado: string;
  sucursal: string;
  sucursalCode: number;
  productos: OrdenCompraProducto[];
  pdf?: string;
  usuId: number;
  provId: number;
  provCodigo: string;
  estadoId: number;
  vendedorId: number | null;
  contactPersonCode: number | null;
  sapError?: string | null;
}

export interface CrearOrdenCompra {
  montoNeto: number;
  comentario: string;
  descuento: number;
  iva: number;
  total: number;
  responsable?: string;
  sucursal?: string;
  sucursalCode: number;
  sucursalSalesmanCode: number;
  sucursalAddress: string;
  abierta?: boolean;
  usuId?: number;
  provId?: number;
  proveedor?: string;
  proveedorRut?: string;
  provCodigo?: string;
  estadoId?: number;
  vendedorId?: number | null;
  contactPersonCode?: number | null;
  productos: OrdenCompraProducto[];
  emailContacto?: string | null;
}

export interface EstadoOrdenCompra {
  id: number;
  nombre: string;
  icono: string | null;
  colorTexto: string | null;
  colorBackground: string | null;
}

export interface SearchOrdenesCompra {
  id?: number;
  folio?: number;
  proveedor?: string;
  fechaEmision?: string;
  usuId?: number;
  provId?: number;
  estadoId?: number;
  vendedorId?: number;
  incluirRechazadas?: boolean;
  incluirPendientes?: boolean;
  incluirCompletas?: boolean;
  limit?: number;
  offset?: number;
}

export interface SearchOrdenesCompraResponse {
  ordenesCompra: OrdenCompra[];
  totalCount: number;
}
```

Note the field naming stays Spanish/as-is from the source API contract
(`montoNeto`, `provCodigo`, etc.) — these are wire-format fields from the
existing backend, do not translate them; only the TypeScript
type/file/class names get English-normalized where the project's own
convention already does so (e.g. `PurchaseOrder` → `OrdenCompra` matches how
`Area`/`Solicitud` were named in Spanish in the ported Operaciones module —
check `area.model.ts`/`solicitud.model.ts`, both keep Spanish domain names).
**Follow that: name the OC domain models in Spanish** (`OrdenCompra`, not
`PurchaseOrder`) for consistency with what's already in this repo.

### `src/app/core/models/proveedor-oc.model.ts`

Port from `interfaces/models/provider.interface.ts`. Name it distinctly from
the existing `Proveedor` (Operaciones) to avoid symbol collision:

```ts
export interface ProveedorOC {
  proId: number;
  codigo: string;
  nombre: string;
  rut: string;
  telefono1?: string;
  telefono2?: string;
  destinoFactura?: string;
  ciudadFactura?: string;
  comunaFactura?: string;
  regionFactura?: string;
  paisFactura?: string;
  destinoMercancia?: string;
  ciudadMercancia?: string;
  comunaMercancia?: string;
  paisMercancia?: string;
}

export interface ContactoProveedorOC {
  id?: number;
  proveedorId: number;
  codigoInterno: number | null;
  nombre: string;
  telefono: string;
  email: string;
}
```

### `src/app/core/models/producto-oc.model.ts`

Port from `interfaces/models/products.interface.ts`:

```ts
export interface ArtNumberProducto {
  pro_numero_articulo: string;
  pro_descripcion: string;
  pro_proveedor: string;
  grupo: string;
}

export interface ProductoOC {
  proId?: number;
  articulo?: string;
  descripcion?: string;
  stock?: number;
  inactivo?: boolean;
  grupo?: string;
  unidadMedida?: string;
  codigoBarra?: string;
  articuloInventario?: boolean;
  proveedor?: string;
  precio?: number;
  cantidadBase?: number;
  precioUM?: number;
}

export interface ProductCategory {
  // port shape from ProductCategory in
  // interfaces/components/category.interface.ts — read that file before
  // implementing, it wasn't sampled in this planning pass; confirm its
  // fields (id/nombre at minimum) directly from the source file.
}
```

⚠️ Implementer note: `interfaces/components/category.interface.ts` was
**not read** during this planning pass (time-boxed research). Read it before
coding the create-form category filter.

---

## 4. Services to create — `src/app/core/services/`

All new HTTP calls use `environment.apiUrl` as the single base
(`https://api-ccsuite.nexia.cl`) — do **not** import per-microservice URLs
from the old `environment.APIS.{OC,SERVICES,MAESTRASERV,REC,TRASLADO}`
object. Keep the same resource path segments the original calls used, minus
whatever service-specific prefix was baked into the old base.

### `src/app/core/services/orden-compra.service.ts`

Port from `services/purchaseOrders/purchase-orders.service.ts`. Old base was
`environment.APIS.OC` = `https://api-oc.supercastro.cl/serv`, and endpoints
were called as `${OC}/ordenes-compra`, `${OC}/ordenes-compra/getById/:id`,
`${OC}/ordenes-compra/:folio`, `${OC}/sap/ordenes-compra`,
`${OC}/ordenes-compra/update/:id`, `${OC}/ordenes-compra/borrador`,
`${OC}/sap/ordenes-compra/update/:id`,
`${OC}/ordenes-compra/notificaciones/nueva-oc`,
`${OC}/ordenes-compra/sapErrorSetNull/:id`. Port keeping the same segments
under `environment.apiUrl`:

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';

import { environment } from '../../../environments/environment';
import {
  CrearOrdenCompra,
  OrdenCompra,
  SearchOrdenesCompra,
  SearchOrdenesCompraResponse,
} from '../models/orden-compra.model';

@Injectable({ providedIn: 'root' })
export class OrdenCompraService {
  private readonly http = inject(HttpClient);

  search({
    id, folio, proveedor, fechaEmision, usuId, provId, estadoId, vendedorId,
    incluirRechazadas, incluirPendientes, incluirCompletas, limit, offset,
  }: SearchOrdenesCompra) {
    const queryParams =
      `id=${id ?? ''}&folio=${folio ?? ''}&proveedor=${proveedor ?? ''}` +
      `&fechaEmision=${fechaEmision ?? ''}&usuId=${usuId ?? ''}&provId=${provId ?? ''}` +
      `&estadoId=${estadoId ?? ''}&vendedorId=${vendedorId ?? ''}` +
      `&incluirRechazadas=${incluirRechazadas ?? ''}&incluirPendientes=${incluirPendientes ?? ''}` +
      `&incluirCompletas=${incluirCompletas ?? ''}&limit=${limit ?? ''}&offset=${offset ?? ''}`;

    return this.http.get<SearchOrdenesCompraResponse>(`${environment.apiUrl}/ordenes-compra?${queryParams}`);
  }

  getById(id: number) {
    return this.http.get<OrdenCompra>(`${environment.apiUrl}/ordenes-compra/getById/${id}`);
  }

  getByFolio(folio: number) {
    return this.http.get<OrdenCompra>(`${environment.apiUrl}/ordenes-compra/${folio}`);
  }

  create(purchaseOrder: CrearOrdenCompra) {
    return this.http.post<OrdenCompra>(`${environment.apiUrl}/sap/ordenes-compra`, purchaseOrder);
  }

  update(id: number, partial: Partial<OrdenCompra>) {
    return this.http.patch<OrdenCompra>(`${environment.apiUrl}/ordenes-compra/update/${id}`, partial);
  }

  sendEmail(payload: { folio: number; proveedor: string; url: string }) {
    return this.http.post(`${environment.apiUrl}/ordenes-compra/notificaciones/nueva-oc`, payload);
  }
}
```

Deliberate simplifications vs. the source `PurchaseOrdersService` (call these
out in the final report, don't silently drop them):
- Dropped `delete()` — it was **already dead in the source** (body fully
  commented out, does nothing). Do not port a no-op method.
- Dropped `saveBorrador`/`saveBorradorSap`/`sapErrorSetNull` — these belong
  to the "borrador" (draft) flow, which is out of scope for the prioritized
  3 screens (see §6, deferred items). Add them back only if/when
  `update-purchase-order` is picked up.
- `clone()` in the source does 3 sequential HTTP calls via `.toPromise()`
  (deprecated RxJS API) plus reads `localStorage.currentUser` directly. If
  "duplicate OC" is ported (it's a button on `purchase-order-detail`), rewrite
  it as an `async` method using `firstValueFrom` (not `toPromise`, which is
  removed in modern RxJS) and source the current user from `AuthService`
  (`getCurrentUserId()`/`getCurrentUserName()`) instead of `localStorage`.
  Flag this as an adaptation.

### `src/app/core/services/estado-orden-compra.service.ts`

Port from `services/states/state.service.ts`. Source uses
`sessionStorage.getItem('estadosOC')` as a cache before hitting
`${OC}/estados`. Keep the sessionStorage cache (it's a reasonable
optimization, not micro-frontend-specific cruft), just repoint the HTTP call:

```ts
private getEstados(): void {
  this.http.get<EstadoOrdenCompra[]>(`${environment.apiUrl}/estados`)
    .subscribe({ next: (estados) => { ...; sessionStorage.setItem('estadosOC', JSON.stringify(estados)); }, error: ... });
}
```
Use `inject()` + signals, same as the source already does (this one is
already close to target conventions).

### `src/app/core/services/proveedor-oc.service.ts`

Port the pieces of `services/providers/provider.service.ts` actually needed
by the 3 priority screens (`getProviderByCodigo`, `getProvidersByName`,
`getProviderContacts`, `createProviderContact` — needed by
new-purchase-order's provider/contact pickers and purchase-order-detail's
provider lookup). Old base was `environment.APIS.SERVICES` =
`https://api-maestra.supercastro.cl/serv/maestra/`, paths were
`getProveedor/:codigo`, `getProveedorByName/:name`,
`contactos-proveedor?proveedorId=:id`, `contactos-proveedor` (POST). Port
keeping segments:

```ts
getProviderByCodigo(codigo: string) {
  return this.http.get<ProveedorOC[]>(`${environment.apiUrl}/getProveedor/${codigo}`);
}
getProvidersByName(name: string) {
  return this.http.get<ProveedorOC[]>(`${environment.apiUrl}/getProveedorByName/${name}`);
}
getProviderContacts(proveedorId: number) {
  return this.http.get<ContactoProveedorOC[]>(`${environment.apiUrl}/contactos-proveedor?proveedorId=${proveedorId}`);
}
createProviderContact(contacto: ContactoProveedorOC) {
  return this.http.post<ContactoProveedorOC>(`${environment.apiUrl}/contactos-proveedor`, contacto);
}
```
⚠️ Confirm with the backend/API owner (or by curl against
`https://api-ccsuite.nexia.cl`, per the parent OpenSpec change's step 8) that
these path segments actually exist behind the new consolidated API gateway —
this plan assumes path parity per the task's stated convention, but the old
`SERVICES` base had its own `maestra/` prefix baked in that this plan strips;
if the new gateway still expects a `/maestra` segment, adjust accordingly.

### `src/app/core/services/producto-oc.service.ts`

Only if the create-form product picker is ported with category filtering.
Port `getCategories()` and `getProductosByCategoriaAndSucursal(...)` from
`services/products/products.service.ts` (old base `APIS.SERVICES`, paths
`getCategorias`, `get-productos-by-sucursal-categoria`). Skip
`getProductosExcel` (Excel bulk import — deferred, see §6).

---

## 5. Priority screens — detailed plan

### 5.1 List screen — `src/app/private/ordenes-compra/lista/`

Source: `pages/purchase-orders/{purchase-orders,tracking,historic}`.
Structure mirrors the shell+tabs pattern already in the source, but flattened
to standalone components (no shell `NgModule`, no nested lazy routing for
just 2 tabs — use a signal-based tab switch instead, it's simpler and matches
the "no unnecessary routing" spirit of the ported Operaciones module):

- `ordenes-compra-list.page.ts` / `.html` — top-level page:
  - `_activeTab: WritableSignal<'seguimiento' | 'historico'>` (default
    `'seguimiento'`)
  - Two simple tab buttons toggling `_activeTab`
  - Renders `<app-ordenes-compra-tabla [soloCompletadas]="activeTab() === 'historico'" />`
    reused for both tabs (source duplicated ~140 lines almost identically
    between `tracking.component.ts` and `historic.component.ts` — collapse
    that duplication into one table component with a boolean input, this is
    the "Pattern Detection" principle from CLAUDE.md in action).
- `ordenes-compra-tabla.ts` / `.html` — the actual list+filter+pagination
  component:
  - `@Input({ required: true }) soloCompletadas!: boolean;` — when true, force
    `estadoId: 4` in the search (historic tab); when false, mirror the
    tracking tab's `incluirPendientes: true` + client-side filter out
    `estadoId === 6` (borrador) rows — **this client-side filter exists in
    the source** (`ordenesCompra.filter(oc => oc.estadoId !== 6)` in
    `tracking.component.ts`), keep it, it's intentional (drafts aren't shown
    in "seguimiento").
  - Signals: `_ordenes`, `_totalCount`, `_loading`, `_showFilters`,
    `_filters`, `_downloadingId`, plus (historic only, gate on
    `soloCompletadas`) `_cloningId`.
  - `estados` from `EstadoOrdenCompraService` (for filter dropdown + badge
    color lookup) — **note**: the tracking/historic HTML uses
    `purchaseOrders.estado.colorTexto`/`colorBackground`/`icono`/`nombre`
    directly off the order object (i.e., the API response embeds the
    resolved estado object on each order), not a client-side join against
    `estados`. Confirm this via a real API response before implementing the
    badge — if the API doesn't embed `estado`, join `estadoId` against
    `EstadoOrdenCompraService.estados` client-side instead.
  - Table columns: Folio, Fecha emisión (`Intl.DateTimeFormat('es-CL')`, NOT
    the buggy `chileanDate` helper — see below), Proveedor, RUT Proveedor,
    Estado (badge), Tiempo Estado (days since `cambioEstado`), Opciones
    (download PDF button, view link to detail).
  - Pagination: plain Tailwind prev/next buttons + rows-per-page `<select>`
    (5/10/15/25/50), exactly like `areas-list.page.html`'s
    `previousPage()`/`nextPage()` — **no PrimeNG `p-table` lazy-load** (source
    used `p-table [lazy]="true"`, port to manual `getOrdenesCompra(filtros,
    limit, offset)` calls driven by the plain buttons, same as Areas).
  - PDF download: `AssetsService`-equivalent — the source's
    `assetUrl.getAWSAsset(pdfKey)` resolves an S3 key to a signed URL. Check
    `src/app/core/services/s3.service.ts` in the worktree (already ported for
    Operaciones) — reuse it if its method shape fits, otherwise add a
    `getAsset`/`getAwsAsset` method mirroring the source's
    `AssetsService.getAWSAsset`. **Read `s3.service.ts` before implementing
    this** — it wasn't sampled in this planning pass.

- **Helpers to port** — `src/app/core/utils/` (or wherever the ported
  Operaciones module keeps such helpers — check first, may not exist yet):
  - `daysDiff(fecha: string): string` — port as-is from
    `helpers/daysdiff.ts`, pure function, trivially testable.
  - **Do not port `chileanDate` as-is** — the source implementation
    (`helpers/format.ts`) has a bug: it does
    `date.setDate(date.getDate() + 1)` unconditionally to "fix" a timezone
    off-by-one, which is a symptom of parsing a date-only string
    (`'YYYY-MM-DD'`) as UTC midnight and then displaying in a UTC-negative
    timezone. The cleaner fix is to parse the date string as local instead of
    letting `new Date(dateString)` assume UTC. Write this as a small pure
    function with a unit test asserting `'2026-07-22'` → `'22/07/2026'`
    with no manual day-shifting hack, and flag the fix in your report.
  - `toCLP(amount): string` — port as-is from `helpers/format.ts`, pure,
    testable.
  - `formatCaja(um, exception?): string` — port as-is, needed by detail +
    create screens for unit-of-measure display.

- **Filters component** — `ordenes-compra-filtros.ts` / `.html`, modeled on
  `area-filters.ts`: `@Input() estados: EstadoOrdenCompra[]`,
  `@Output() filtersChanged = new EventEmitter<{folio?: number; fechaEmision?: string; proveedor?: string; estadoId?: number}>()`.
  This is the fix for the dead-code bug described in §1.

**Tests** (`.spec.ts` first, TDD):
- `ordenes-compra-tabla.spec.ts`: renders loading state; renders empty state;
  renders rows from a mocked `OrdenCompraService.search` response; pagination
  buttons call `search` again with updated `offset`/`limit`; `soloCompletadas`
  input forces `estadoId: 4`; download button calls the S3 signed-URL flow;
  applying filters re-triggers search with the right params.
- `ordenes-compra-filtros.spec.ts`: emits `filtersChanged` with form values on
  submit; reset clears the form.
- `ordenes-compra-list.page.spec.ts`: tab toggle switches `soloCompletadas`
  input passed down.
- Estimate: ~14-18 tests across the 3 specs.

### 5.2 Create screen — `src/app/private/ordenes-compra/crear/`

Source: `pages/new-purchase-order/new-purchase-order.component.ts` (707
lines) + `partials/quantity-modal.component.ts`.

Per the task's scope guidance, port a **quality-first MVP**, not full
parity. In scope:
- Provider search (`ProveedorOcService.getProvidersByName`) → select a
  provider → load its contacts (`getProviderContacts`) into a `<select>`.
- "Add new contact" modal (mirror `area-form-modal` structure) calling
  `createProviderContact`, then auto-selecting the new contact — ports
  `addNewContact()`.
- Category `<select>` (from `ProductoOcService.getCategories()`) filtering a
  product list (`getProductosByCategoriaAndSucursal`), with a text search
  box filtering client-side by `descripcion`/`articulo` (port
  `filtrarProductos()`'s intent, drop the `object-filter-n-keys` npm
  dependency the source uses — it's a trivial `.filter()` + `.includes()`,
  no need for the extra package).
  - Note: this needs a `sucursalId` — the source hard-codes/derives it from
    `currentUser.branchOffice`, which per this migration's auth model no
    longer exists (`AuthService` has no `branchOffice`). **Flag this as an
    adaptation needed**: either (a) the new API's product-by-category
    endpoint no longer needs `sucursalId` (confirm via curl), or (b) there's
    a new `SucursalService` (check `src/app/core/services/sucursal.service.ts`
    — already exists in the worktree for Operaciones) that can supply the
    user's branch by another means. Do not silently invent a value.
- Add-to-cart: a simple row-add with a quantity `<input type="number">`
  (replace the `quantity-modal.component.ts` PrimeNG dialog with an inline
  quantity field in the product row — a full extra modal isn't needed for
  MVP) → `addProduct()`/`removeProduct()` against a plain array signal (not
  the source's odd `FormControl[]` array — that's u used only so PrimeNG's
  table could bind `formControlName`; with a plain HTML table you don't need
  it, use `WritableSignal<OrdenCompraProducto[]>` instead. This is a genuine
  simplification, call it out).
- Live amount calc: `calcAmounts()` ports directly — net = Σ(cantidad ×
  precioUM), iva = Σ(cantidad × precioUM × (impuesto ?? 19)/100), total = net
  + iva (source names the discount var but always sets it to `0` — keep
  that, it's dead but harmless, or drop the field entirely and note it in
  the report since `descuentos`/`discounts` never actually gets used
  meaningfully in the source).
- Validation (`isOrderValid()`): at least 1 product, a selected provider, a
  selected contact with a syntactically valid, non-placeholder email
  (source explicitly blocks the literal placeholder
  `'contacto@proveedor.cl'` — keep that guard, it's intentional, not a bug).
- Save: `OrdenCompraService.create(payload)` → success toast → reset form →
  redirect to the list page (`router.navigateByUrl('/ordenes-compra')`)
  (source did `loadDialog({type:'success'})` then a dynamic-component
  confirmation dialog — replace with a plain Tailwind success state + toast,
  consistent with "no PrimeNG" and no need to reinvent
  `OcDialogComponent`/`OcDialogDirective`'s dynamic ViewContainerRef pattern).

Explicitly **out of scope for this screen** (see §6): Excel bulk product
import (`xlsx` dependency, `checkFileKeys`, `downloadPlantilla`), the
"borrador" (draft) save path (`saveBorradorSap`, `@Input() borrador`), and
`multiSelect`/contact `MultiSelectChangeEvent` handling.

**Tests**: provider search selects provider and loads contacts; new-contact
modal creates and auto-selects a contact; adding a product updates the
running total; removing a product updates the total; validation blocks save
with no provider/no contact/no products/placeholder email; successful save
calls `OrdenCompraService.create` with the expected payload shape and
navigates away on success; failed save shows an error toast and does not
navigate. Estimate: ~10-12 tests.

### 5.3 Detail screen — `src/app/private/ordenes-compra/detalle/`

Source: `pages/purchase-order-detail/purchase-order-detail.component.ts`
(232 lines, cleanest of the three — port closely, few surprises).

- Route param: supports both `/ordenes-compra/detalle/folio/:folio` and
  `/ordenes-compra/detalle/id/:id` (source used two separate routes,
  `ordenes-compra-detail/:folio` and `ordenes-compra-detail-id/:id` — collapse
  to one component with two route entries in `ordenes-compra.routes.ts`,
  both `loadComponent`-ing the same page, reading whichever `ActivatedRoute`
  param is present via `route.snapshot.paramMap`, same logic as the source's
  `ngOnInit`).
- Loads the order (`getByFolio`/`getById`) then the provider
  (`getProviderByCodigo`) using the order's `provCodigo`.
- Not-found handling: source does `toast + setTimeout(() =>
  window.location.href = '/#/private/ordenes-compra', 2000)` — this is a
  single-spa-era hash-routing hack. **Replace with `Router.navigateByUrl`
  after the toast**, do not hard-navigate via `window.location.href` (that
  would force a full page reload in the new SPA, breaking the whole point of
  client-side routing).
- Renders: breadcrumb (reuse whatever breadcrumb pattern the ported
  Operaciones module uses, if any — otherwise a simple static header, don't
  invent a new generic `BreadCrumbsComponent` just for this if one doesn't
  already exist in `shared/`), provider info block, product table
  (articulo, descripción, cantidad, unidad (via `formatCaja`), precio
  unidad (`toCLP`), total (`toCLP`)), state badge, totals footer
  (montoNeto/iva/total via `toCLP`), and an actions row:
  - Download PDF (same signed-URL pattern as the list screen — factor the
    "resolve S3 key → trigger anchor download" logic into one shared
    helper/service method used by both the list and detail screens instead
    of duplicating it 3 times like the source does across
    tracking/historic/detail).
  - Duplicate/clone (confirm modal → `OrdenCompraService` clone flow, see
    the adaptation note in §4 about replacing `localStorage.currentUser` with
    `AuthService`).
  - Resend email (confirm modal → resolve PDF URL → `sendEmail`).

**Tests**: loads by folio; loads by id; not-found path shows toast and
navigates (assert `Router` navigation, not `window.location`); renders
provider + product table + totals from a mocked response; download button
triggers the signed-URL + anchor-click flow; duplicate button is disabled
while `duplicating`; resend button is disabled while `resending`. Estimate:
~9-11 tests.

---

## 6. Explicitly deferred (do not attempt unless time remains)

In priority order if there is time left after the 3 core screens, per the
task's own guidance — but default expectation is to stop after §5:

1. **`update-purchase-order`** — edit flow, largely re-derivable from the
   create-form work once that exists (shares most of the form logic against
   `OrdenCompraService.update`). Biggest "cheap win" if there's time.
2. **`my-purchase-orders`** — same table component as §5.1 with
   `usuId: authService.getCurrentUserId()` forced into the search filter;
   trivial once §5.1's table component exists.
3. **`purchase-order-revision`** — approval/rejection workflow. Needs the
   role-gating adaptation called out in the task brief (`admin`/`super_admin`
   in place of Keycloak `companyCharge`); read
   `purchase-order-revision/purchase-order-revision.component.ts` closely
   before attempting, it wasn't sampled in this planning pass.
4. **`traslado-mercancia`** — a sizeable sub-module of its own (guías de
   despacho + solicitudes enviadas/recibidas, with `.store.ts` files
   suggesting a small custom store pattern worth understanding before
   porting — do not assume it matches the rest of OC's conventions).
5. **`receipt`/`receptions`** — goods-receipt against an OC, including a
   "bills vs OC comparative" and an embedded credit-notes tab.
6. **`credit-notes`** — standalone credit-notes screen.
7. **`pdf-new-oc`** — not a navigable screen; it's the HTML template used to
   generate the OC's PDF server/client-side. Out of scope entirely for this
   pass — no user-facing screen depends on porting it for §5 to work
   (`pdf`/download flows in §5 only *consume* an already-generated PDF's S3
   key, they don't generate one).

Report each of these as explicitly deferred with the one-line reason above —
do not claim "ported everything" if only §5 is done.

---

## 7. Routes — exact entry to hand to the parent app

Create `src/app/private/ordenes-compra/ordenes-compra.routes.ts`:

```ts
import { Routes } from '@angular/router';

export const ordenesCompraRoutes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./lista/ordenes-compra-list.page').then((m) => m.OrdenesCompraListPage),
  },
  {
    path: 'crear',
    loadComponent: () =>
      import('./crear/crear-orden-compra.page').then((m) => m.CrearOrdenCompraPage),
  },
  {
    path: 'detalle/folio/:folio',
    loadComponent: () =>
      import('./detalle/orden-compra-detalle.page').then((m) => m.OrdenCompraDetallePage),
  },
  {
    path: 'detalle/id/:id',
    loadComponent: () =>
      import('./detalle/orden-compra-detalle.page').then((m) => m.OrdenCompraDetallePage),
  },
];
```

Exact entry to add to `src/app/app.routes.ts` (do this manually, do not have
the OC agent touch this file), inside the same `children` array as the
`operaciones/*` entries:

```ts
{
  path: 'ordenes-compra',
  loadChildren: () =>
    import('./private/ordenes-compra/ordenes-compra.routes').then((m) => m.ordenesCompraRoutes),
},
```

---

## 8. Environment keys

No new keys are strictly required — `environment.apiUrl` covers all HTTP
calls per the mandated convention (§4). If the S3 signed-URL flow (PDF
download) needs a bucket name not already present, check
`environment.s3.bucketBajada`/`bucketSubida` (already defined, seen in the
worktree's `environment.ts`) before adding anything new — the source's
`AssetsService`/S3 flow may already be fully covered by those two keys via
the existing `s3.service.ts`. Only add a new environment key if, after
reading `s3.service.ts`, its existing methods genuinely don't cover what OC
needs (e.g., a distinct bucket for OC PDFs) — and if so, name it under the
existing `s3: {...}` object, not a new top-level key.

---

## 9. Summary of file additions

```
src/app/core/models/
  orden-compra.model.ts
  proveedor-oc.model.ts
  producto-oc.model.ts

src/app/core/services/
  orden-compra.service.ts        (+ .spec.ts)
  estado-orden-compra.service.ts (+ .spec.ts)
  proveedor-oc.service.ts        (+ .spec.ts)
  producto-oc.service.ts         (+ .spec.ts)   [only if create-form product picker ported]

src/app/core/utils/  (or wherever helpers already live — check first)
  days-diff.ts / chilean-date.ts / to-clp.ts / format-caja.ts  (+ .spec.ts each)

src/app/private/ordenes-compra/
  ordenes-compra.routes.ts
  lista/
    ordenes-compra-list.page.ts / .html / .spec.ts
    ordenes-compra-tabla.ts / .html / .spec.ts
    ordenes-compra-filtros.ts / .html / .spec.ts
  crear/
    crear-orden-compra.page.ts / .html / .spec.ts
    contacto-modal.ts / .html / .spec.ts
  detalle/
    orden-compra-detalle.page.ts / .html / .spec.ts
```

---

## 10. Final checklist for the implementer

- [ ] Confirm the API gateway path segments assumed in §4 against a real
      `curl https://api-ccsuite.nexia.cl/...` call before wiring services —
      several assumed paths (`/getProveedor/:codigo`,
      `/contactos-proveedor`, `/get-productos-by-sucursal-categoria`) came
      from a `maestra`-prefixed legacy base and may differ under the
      consolidated gateway.
  - [ ] Read `interfaces/components/category.interface.ts` (source) before
      implementing the create-form's category model — not sampled here.
  - [ ] Read `src/app/core/services/s3.service.ts` (worktree, already ported)
      before implementing PDF download — confirm its method signature
      matches or needs extending.
  - [ ] Read `purchase-order-revision/*` fully before attempting it (deferred
      item #3) — role-gating logic there needs the `admin`/`super_admin`
      adaptation the task brief calls out generally.
  - [ ] `npm test -- --watch=false` and `npm run build` green before every
      commit, per project rules.
  - [ ] One commit per screen/logical unit with the
      `Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>` trailer.
