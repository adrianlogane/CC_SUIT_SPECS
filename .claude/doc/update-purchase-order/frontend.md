# `update-purchase-order` (editar OC) — port plan into `03-frontEnd`

Scope: OpenSpec task **4.3.1** of
`openspec/changes/frontend-angular21-consolidation/tasks.md` — port
`update-purchase-order` (edit an existing Orden de Compra), the first of the
8 OC screens deferred when the OC module was first ported (only `lista`,
`crear`, `detalle` exist today in `03-frontEnd`).

This plan is for the implementer working directly in
`/Users/adrianlogane/Desarrollo/06-ComercialCastro/03-frontEnd` on branch
`feature/frontend-angular21-consolidation`. **Do only this screen.** Do not
touch `my-purchase-orders`, `purchase-order-revision`, `traslado-mercancia`,
`receipt`/`receptions`, `credit-notes`, `pdf-new-oc`. Do not modify
`src/app/app.routes.ts`.

No `.claude/sessions/context_session_*.md` file existed for this feature at
planning time. This plan was built by reading, in full:
- Source (old single-spa MF):
  `03-microFront/repos/cc-oc-front/src/app/pages/update-purchase-order/*`
  and the relevant slices of
  `03-microFront/repos/cc-oc-front/src/app/pages/new-purchase-order/new-purchase-order.component.ts`
  it wraps (borrador prefill, `savePurchaseOrder`/`handleBorradorConfirmation`,
  `isOrderValid`, `calcAmounts`).
- Target ground truth already in `03-frontEnd`:
  `src/app/private/ordenes-compra/crear/crear-orden-compra.page.ts` (+ `.html`,
  `.spec.ts`), `crear/contacto-modal.ts` (+ `.html`, `.spec.ts`),
  `detalle/orden-compra-detalle.page.ts` (+ `.html`, `.spec.ts`),
  `core/services/orden-compra.service.ts`, `proveedor-oc.service.ts`,
  `producto-oc.service.ts`, `sucursal.service.ts`, `toast.service.ts`,
  `core/models/orden-compra.model.ts`, `proveedor-oc.model.ts`,
  `producto-oc.model.ts`, `solicitud.model.ts` (`Sucursal`), and the existing
  `ordenes-compra.routes.ts`.
- The prior planning doc for the whole OC module,
  `.claude/doc/ordenes-compra-module/frontend.md` (in this same `CC_SUIT_SPECS`
  repo) — its §6 already flagged `update-purchase-order` as the "biggest
  cheap win" deferred item and its §4 already explained why
  `saveBorradorSap`/`sapErrorSetNull` were dropped from
  `OrdenCompraService`. This plan is consistent with those prior decisions;
  read that file too if anything below is ambiguous.

**Read this whole document before writing any code.**

---

## 1. What the source `update-purchase-order` actually is

Surprisingly thin (94 + 23 lines total). It does **not** duplicate the create
form — it's a wrapper:

`update-purchase-order.component.ts`:
- Reads `id` from the route (`ActivatedRoute.snapshot.paramMap.get('id')`).
- `PurchaseOrdersService.getOrderById({ id })` → on success stores the order
  as `ordenCompra`; on failure or missing `id`, calls `notFound()`, which does
  `window.location.href = '/#/private/ordenes-compra/solicitudes'` (a
  single-spa-era hash-routing hack — **do not port this**, same fix already
  applied in `orden-compra-detalle.page.ts`: use `Router.navigateByUrl`).
- If the loaded order has `sapError`, shows a dialog with a human-readable
  message (`formatSapError`) and an "Aceptar" button that calls
  `PurchaseOrdersService.sapErrorSetNull(id)`.

`update-purchase-order.component.html`:
- `<app-new-purchase-order [borrador]="ordenCompra">` — i.e. the *entire* edit
  form is the create form (`new-purchase-order.component.ts`), driven by an
  `@Input() borrador` that, when present, switches its behavior:
  - `ngOnInit`: looks up the provider by `borrador.provCodigo`, calls the same
    `onProviderChange` path the manual search uses (which also triggers
    contact loading), then pushes each `borrador.productos[]` entry directly
    into the product `FormControl[]` array (no category/product re-lookup
    needed — the cart is restored as-is).
  - `getContacts()`: after contacts load, if `borrador.vendedorId` matches a
    loaded contact's `id`, pre-selects it.
  - `savePurchaseOrder()`: when `borrador` is set, calls
    **`purchaseOrderService.saveBorradorSap({ id: borrador.id, partial })`**
    (a SAP-specific endpoint), not the plain `update()`.
  - Plain `update()` (PATCH) is only used in the source's separate "guardar
    borrador" (save-as-draft) confirmation flow
    (`handleBorradorConfirmation`), which is a different, narrower feature.

### Deliberate deviation from the source (confirm you understand this before coding)

The task brief for 4.3.1 explicitly says this screen "reuses most of
`OrdenCompraService.update`" — i.e. the plain PATCH `update(id, partial)`
that already exists in `03-frontEnd`'s `OrdenCompraService`, **not** the
SAP-specific `saveBorradorSap`/`sapErrorSetNull` endpoints. Those were already
deliberately dropped when `OrdenCompraService` was ported (see
`.claude/doc/ordenes-compra-module/frontend.md` §4): "Dropped
`saveBorrador`/`saveBorradorSap`/`sapErrorSetNull` — these belong to the
'borrador' (draft) flow... Add them back only if/when `update-purchase-order`
is picked up." This plan does **not** add them back — the task's own framing
("reuses most of `OrdenCompraService.update`") supersedes that "add them back"
note. Treat the SAP-error-correction dialog (`sapError`/`formatSapError`/
`sapErrorSetNull`) as **explicitly out of scope** for this pass; call this out
in your final report as an intentional deferral, not an oversight. (If
`orden.sapError` is present on a loaded order, it's fine to simply surface it
as a read-only warning banner — see §4 — but do not build the
accept/dismiss/`sapErrorSetNull` workflow.)

---

## 2. Target conventions to mirror exactly

Everything below is already established by the sibling `crear` screen — copy
its patterns verbatim, do not invent new ones:

- Standalone component, `imports: [FormsModule, ContactoModalComponent]`,
  `templateUrl`, no `styleUrls` (Tailwind utility classes inline in the
  template, same as `crear`/`detalle`).
- Signals for all mutable state: private `WritableSignal`s with a public
  `.asReadonly()` getter of the same name minus the leading underscore
  (`_carrito` / `carrito`), exactly like `crear-orden-compra.page.ts`.
- `WritableSignal<OrdenCompraProducto[]>` for the cart — **no
  `FormControl[]`**, unlike the source. `OrdenCompra.productos` is already
  typed as `OrdenCompraProducto[]`, so prefilling the cart from a loaded order
  is a straight assignment/clone, not a reshape.
- `inject()` for all DI, never constructor injection.
- Toast calls: `ToastService.show({ icon, title, text })` — `title` is
  **required**. Every toast call needs a `title`, even where the source
  omits it (e.g. `'Error'`, `'Orden de compra inválida'`, `'Operación
  realizada con éxito'` — reuse the exact strings `crear-orden-compra.page.ts`
  already uses for the equivalent cases, for UI consistency across the two
  screens).
- `sucursalId`: same resolved gap as `crear`. `AuthService` has no
  `branchOffice`; `SucursalService.list()` (`GET /sucursales`) only returns
  `{ id, nombre, direccion?, activo? }` (see `solicitud.model.ts`'s
  `Sucursal`), not the SAP `sucursalCode`/`sucursalSalesmanCode`/address the
  old backend payload wanted. `crear` resolved this by making the user
  explicitly pick a sucursal from a `<select>` rather than silently guessing
  it from `currentUser.branchOffice`. Reuse the exact same pattern here (see
  §4) — **do not reinvent this**.
- Reuse `ContactoModalComponent` from `../crear/contacto-modal` (import path
  `../../crear/contacto-modal` relative to the new `editar/` folder) — do not
  copy/recreate it.
- `toCLP` from `core/utils/to-clp` for all money formatting.

---

## 3. Deliberate architectural choice: duplicate-and-adapt, not extract-a-shared-form

`crear-orden-compra.page.ts` is one 277-line monolithic component (provider
search/select, contact select, category/product picker, cart, totals,
validation, save). The "textbook" DRY move would be to extract its form logic
into a shared base/service used by both `crear` and `editar`. **Do not do
that in this task.** Reasons:

1. The task brief scopes this work to *only* `update-purchase-order` and
   explicitly says not to touch the other deferred screens — refactoring
   `crear-orden-compra.page.ts` (already shipped, already has 10 green tests)
   to share logic with a new screen is out of the stated scope and risks
   regressing an already-working, already-tested screen.
2. The task brief's own description — "largely re-derivable from `crear` once
   its form logic exists" — describes copy-and-adapt, not extract-and-share.

So: create a **new, self-contained** `EditarOrdenCompraPage` in
`src/app/private/ordenes-compra/editar/` that starts as a close copy of
`crear-orden-compra.page.ts`'s form-management methods (provider search,
`selectProvider`, `selectContact`, `onContactCreated`, `selectSucursal`,
`onCategoryChange`, `setFiltroProducto`, `addProduct`, `removeProduct`,
`isOrderValid`, `finalAmounts`, `filteredProductos`), adapted for:
- loading + prefilling from an existing order (new),
- calling `OrdenCompraService.update(id, partial)` instead of `.create(...)`
  on save (adapted),
- a `Partial<OrdenCompra>` payload shape instead of `CrearOrdenCompra`
  (adapted — field names differ slightly, see §5).

This is a conscious duplication call-out for your final report (per CLAUDE.md
§"Pattern Detection", flag repeated code): **flag it explicitly** as a known
duplication between `crear-orden-compra.page.ts` and
`editar-orden-compra.page.ts`, with a suggested follow-up (a shared
`orden-compra-form.ts` mixin/service extracting the provider/contact/product/
validation logic) that this task deliberately does not attempt.

---

## 4. New files

```
src/app/private/ordenes-compra/editar/
  editar-orden-compra.page.ts
  editar-orden-compra.page.html
  editar-orden-compra.page.spec.ts
```

No new service or model files are needed — `OrdenCompraService.getById` and
`.update` already exist; `ProveedorOcService`, `ProductoOcService`,
`SucursalService` already exist and are reused as-is.

### `editar-orden-compra.page.ts`

Component shape (selector `app-editar-orden-compra-page`, class
`EditarOrdenCompraPage`):

```ts
import { Component, OnInit, computed, inject, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';

import { ProveedorOcService } from '../../../core/services/proveedor-oc.service';
import { ProductoOcService } from '../../../core/services/producto-oc.service';
import { OrdenCompraService } from '../../../core/services/orden-compra.service';
import { SucursalService } from '../../../core/services/sucursal.service';
import { ToastService } from '../../../core/services/toast.service';
import { ProveedorOC, ContactoProveedorOC } from '../../../core/models/proveedor-oc.model';
import { ProductCategory, ProductoOC } from '../../../core/models/producto-oc.model';
import { OrdenCompra, OrdenCompraProducto } from '../../../core/models/orden-compra.model';
import { Sucursal } from '../../../core/models/solicitud.model';
import { toCLP } from '../../../core/utils/to-clp';
import { ContactoModalComponent } from '../crear/contacto-modal';

const PLACEHOLDER_EMAIL = 'contacto@proveedor.cl';
const EMAIL_REGEX = /* same literal as crear-orden-compra.page.ts — copy verbatim, do not redefine loosely */;
const LIST_ROUTE = '/private/ordenes-compra';
const NOT_FOUND_REDIRECT_DELAY_MS = 2000; // same constant/pattern as orden-compra-detalle.page.ts

@Component({
  selector: 'app-editar-orden-compra-page',
  standalone: true,
  imports: [FormsModule, ContactoModalComponent],
  templateUrl: './editar-orden-compra.page.html',
})
export class EditarOrdenCompraPage implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);
  private readonly proveedorOcService = inject(ProveedorOcService);
  private readonly productoOcService = inject(ProductoOcService);
  private readonly ordenCompraService = inject(OrdenCompraService);
  private readonly sucursalService = inject(SucursalService);
  private readonly toast = inject(ToastService);

  readonly toCLP = toCLP;

  comentario = '';

  private ordenCompraId: number | null = null;
  private readonly _loading = signal(true);
  private readonly _providers = signal<ProveedorOC[]>([]);
  private readonly _selectedProvider = signal<ProveedorOC | null>(null);
  private readonly _contacts = signal<ContactoProveedorOC[]>([]);
  private readonly _selectedContact = signal<ContactoProveedorOC | null>(null);
  private readonly _categorias = signal<ProductCategory[]>([]);
  private readonly _selectedCategoria = signal<string | null>(null);
  private readonly _productos = signal<ProductoOC[]>([]);
  private readonly _filtroProducto = signal('');
  private readonly _carrito = signal<OrdenCompraProducto[]>([]);
  private readonly _sucursales = signal<Sucursal[]>([]);
  private readonly _selectedSucursalId = signal<number | null>(null);
  private readonly _saving = signal(false);
  private readonly _loadingProductos = signal(false);
  private _pendingVendedorId: number | null = null; // vendedorId to auto-select once contacts load

  readonly loading = this._loading.asReadonly();
  readonly providers = this._providers.asReadonly();
  readonly selectedProvider = this._selectedProvider.asReadonly();
  readonly contacts = this._contacts.asReadonly();
  readonly selectedContact = this._selectedContact.asReadonly();
  readonly categorias = this._categorias.asReadonly();
  readonly selectedCategoria = this._selectedCategoria.asReadonly();
  readonly sucursales = this._sucursales.asReadonly();
  readonly selectedSucursalId = this._selectedSucursalId.asReadonly();
  readonly carrito = this._carrito.asReadonly();
  readonly saving = this._saving.asReadonly();
  readonly loadingProductos = this._loadingProductos.asReadonly();

  providerSearchTerm = '';

  readonly filteredProductos = computed(() => { /* identical to crear */ });
  readonly finalAmounts = computed(() => { /* identical to crear */ });

  ngOnInit(): void {
    this.productoOcService.getCategories().subscribe({ /* identical to crear */ });
    this.sucursalService.list().subscribe({
      next: (sucursales) => {
        this._sucursales.set(sucursales);
        this.loadOrden(); // load the order only after sucursales are in, so we can preselect one
      },
      error: () => {
        this.toast.show({ icon: 'error', title: 'Error', text: 'No se pudo cargar las sucursales' });
        this.loadOrden();
      },
    });
  }

  private loadOrden(): void {
    const id = this.route.snapshot.paramMap.get('id');
    if (!id) {
      this.onNotFound();
      return;
    }

    this.ordenCompraId = Number(id);
    this.ordenCompraService.getById(this.ordenCompraId).subscribe({
      next: (orden) => this.prefillFromOrden(orden),
      error: () => this.onNotFound(),
    });
  }

  private onNotFound(): void {
    this._loading.set(false);
    this.toast.show({ icon: 'error', title: 'Error', text: 'No se encontró la orden de compra' });
    setTimeout(() => this.router.navigateByUrl(LIST_ROUTE), NOT_FOUND_REDIRECT_DELAY_MS);
  }

  private prefillFromOrden(orden: OrdenCompra): void {
    this.comentario = orden.comentario;
    this._carrito.set(orden.productos.map((producto) => ({ ...producto })));
    this._pendingVendedorId = orden.vendedorId;

    const sucursal = this._sucursales().find((s) => s.id === orden.sucursalCode);
    if (sucursal) {
      this._selectedSucursalId.set(sucursal.id);
      this.onCategoryChange(null); // loads the product picker for the prefilled sucursal
    }

    this.proveedorOcService.getProviderByCodigo(orden.provCodigo).subscribe({
      next: (proveedores) => {
        const provider = proveedores[0];
        if (provider) {
          this.selectProvider(provider);
        }
        this._loading.set(false);
      },
      error: () => {
        this.toast.show({ icon: 'error', title: 'Error', text: 'No se pudo cargar el proveedor de la orden' });
        this._loading.set(false);
      },
    });
  }

  // searchProviders / selectSucursal / onCategoryChange / setFiltroProducto /
  // addProduct / removeProduct: copy verbatim from crear-orden-compra.page.ts.

  selectProvider(provider: ProveedorOC): void {
    this._selectedProvider.set(provider);
    this._contacts.set([]);
    this._selectedContact.set(null);

    this.proveedorOcService.getProviderContacts(provider.proId).subscribe({
      next: (contacts) => {
        this._contacts.set(contacts);
        if (this._pendingVendedorId != null) {
          const match = contacts.find((c) => c.id === this._pendingVendedorId);
          if (match) {
            this._selectedContact.set(match);
          }
          this._pendingVendedorId = null;
        }
      },
      error: () => this.toast.show({ icon: 'error', title: 'Error', text: 'No se pudo cargar los contactos' }),
    });
  }

  selectContact(contact: ContactoProveedorOC): void { this._selectedContact.set(contact); }
  onContactCreated(contact: ContactoProveedorOC): void { /* identical to crear */ }

  isOrderValid(): boolean { /* identical rules/messages to crear-orden-compra.page.ts's isOrderValid() */ }

  save(): void {
    if (!this.isOrderValid() || this.ordenCompraId == null) {
      return;
    }

    this._saving.set(true);
    const provider = this._selectedProvider()!;
    const contact = this._selectedContact()!;
    const sucursal = this._sucursales().find((s) => s.id === this._selectedSucursalId());
    const amounts = this.finalAmounts();

    const payload: Partial<OrdenCompra> = {
      montoNeto: amounts.netAmount,
      descuentos: amounts.discounts,
      iva: amounts.iva,
      total: amounts.total,
      comentario: this.comentario,
      sucursal: sucursal?.nombre,
      sucursalCode: sucursal?.id,
      provId: provider.proId,
      provCodigo: provider.codigo,
      proveedor: provider.nombre,
      proveedorRut: provider.rut,
      vendedorId: contact.id,
      contactPersonCode: contact.codigoInterno,
      productos: this._carrito(),
    };

    this.ordenCompraService.update(this.ordenCompraId, payload).subscribe({
      next: () => {
        this._saving.set(false);
        this.toast.show({ icon: 'success', title: 'Operación realizada con éxito', text: 'Orden de compra actualizada con éxito' });
        this.router.navigateByUrl(`${LIST_ROUTE}/detalle/id/${this.ordenCompraId}`);
      },
      error: () => {
        this._saving.set(false);
        this.toast.show({ icon: 'error', title: 'Error', text: 'No se pudo actualizar la orden de compra' });
      },
    });
  }
}
```

**Field-name trap — read `core/models/orden-compra.model.ts` yourself before
coding, do not trust memory of `CrearOrdenCompra`'s shape**: `OrdenCompra`
(what `.update()`'s `Partial<OrdenCompra>` is typed against) uses
`descuentos` (plural) and has no `sucursalSalesmanCode` / `sucursalAddress` /
`emailContacto` fields — those exist only on `CrearOrdenCompra`, which `crear`
uses for `.create()`. Do not copy `crear`'s payload-building block verbatim;
build a distinct, correctly-typed `Partial<OrdenCompra>` object as shown
above. `sucursalCode`/`sucursal` become `undefined` if no sucursal is
selected/matched — that's acceptable for a PATCH (omitted fields are left
unchanged server-side), but if TypeScript strict mode complains about
assigning `undefined` into a `Partial<OrdenCompra>` object literal where the
key is present, either omit the key conditionally or confirm `exactOptionalPropertyTypes` isn't enabled (check `tsconfig.json`; if it is, build the payload with conditional spreads: `...(sucursal ? { sucursal: sucursal.nombre, sucursalCode: sucursal.id } : {})`).

**`sapError` — optional nice-to-have, not required**: if you want to surface
`orden.sapError` for user awareness without building the full
accept/`sapErrorSetNull` workflow (explicitly deferred, §1), a one-line
read-only Tailwind banner (`@if (ordenSapError(); as err) { <div
class="mt-2 rounded bg-red-50 p-2 text-sm text-red-700">{{ err }}</div> }`)
is a reasonable, low-risk addition. Do not build the interactive dialog.

### `editar-orden-compra.page.html`

Same structure as `crear-orden-compra.page.html`, with these required
deviations (not optional — without these, the prefilled selections won't
render):

1. Wrap the whole form in `@if (loading()) { <p>Cargando orden de compra…</p> } @else { ... }` — while `crear` has no loading state (nothing to load), `editar` must show a loading indicator until `prefillFromOrden`/`onNotFound` resolves.
2. Title: `Editar Orden de Compra` (not "Crear...").
3. Sucursal `<option>` needs `[selected]="sucursal.id === selectedSucursalId()"` — `crear`'s plain `<select>` (no `ngModel`/`[value]` binding, relies only on `(change)`) never needs to reflect a *pre-existing* selection since nothing is preselected on create; `editar` does, so this binding is required here even though it's absent in `crear`.
4. Contact `<option>` needs `[selected]="contact.id === selectedContact()?.id"` for the same reason.
5. Save button label: `Guardar cambios` (or `{{ saving() ? 'Guardando…' : 'Guardar cambios' }}`), not "Guardar orden de compra".
6. Everything else (provider search box, product picker, cart table, comentario textarea, totals footer) — copy from `crear-orden-compra.page.html` unchanged; it's all signal-driven so it renders prefilled data with no other changes needed.

---

## 5. Route wiring — `ordenes-compra.routes.ts`

Add one entry (this file IS in scope; `app.routes.ts` is NOT):

```ts
{
  path: 'editar/:id',
  loadComponent: () =>
    import('./editar/editar-orden-compra.page').then((m) => m.EditarOrdenCompraPage),
},
```

Param name is `:id`, matching both the source (`update-purchase-order`'s
`route.snapshot.paramMap.get('id')`) and the existing `detalle/id/:id` route
in this same file — do not use `:folio` or a different name.

Full resulting file (only the new entry is additive, don't reorder or touch
the existing 4 entries):

```ts
import { Routes } from '@angular/router';

export const ordenesCompraRoutes: Routes = [
  { path: '', loadComponent: () => import('./lista/ordenes-compra-list.page').then((m) => m.OrdenesCompraListPage) },
  { path: 'crear', loadComponent: () => import('./crear/crear-orden-compra.page').then((m) => m.CrearOrdenCompraPage) },
  { path: 'editar/:id', loadComponent: () => import('./editar/editar-orden-compra.page').then((m) => m.EditarOrdenCompraPage) },
  { path: 'detalle/folio/:folio', loadComponent: () => import('./detalle/orden-compra-detalle.page').then((m) => m.OrdenCompraDetallePage) },
  { path: 'detalle/id/:id', loadComponent: () => import('./detalle/orden-compra-detalle.page').then((m) => m.OrdenCompraDetallePage) },
];
```

### Optional (recommended, not mandatory): an entry point to reach the new screen

Neither `lista` nor `detalle` currently link to any "editar" URL — a `grep`
across `src/app/private/ordenes-compra/**/*.html`/`.ts` for `editar` turns up
nothing. Without adding a link somewhere, the new route is only reachable by
typing the URL directly. Consider adding one `routerLink` in
`detalle/orden-compra-detalle.page.html`'s actions row, e.g.:

```html
<a [routerLink]="['/private/ordenes-compra/editar', ordenCompra()?.id]" class="rounded border border-gray-300 px-3 py-1">Editar</a>
```

This is a one-line, low-risk addition to an existing file, not a rewrite —
but it does technically touch a file outside the new `editar/` folder. Flag
it in your report either way (whether you add it or skip it) so the reviewer
can decide; it is not required to satisfy task 4.3.1's literal scope (which
only asks for the screen + its own route).

---

## 6. Tests (`.spec.ts` first, TDD) — mirror `crear-orden-compra.page.spec.ts`'s structure

Use the same `setup()`-helper pattern (`TestBed.configureTestingModule` with
`provideRouter([])`, mocked services via `Partial<T>` + `vi.fn()`), but add
`ActivatedRoute` mocking the same way `orden-compra-detalle.page.spec.ts`
does (`{ provide: ActivatedRoute, useValue: { snapshot: { paramMap:
convertToParamMap({ id: '1' }) } } }`).

Suggested cases (~13-15 tests):

1. **Prefill — happy path**: given a mocked `getById` returning a full
   `OrdenCompra` (reuse the same fixture shape as
   `orden-compra-detalle.page.spec.ts`'s `orden` const, add `vendedorId`/
   `contactPersonCode`/`sucursalCode` matching a contact/sucursal in the
   mocked lists), assert after `fixture.detectChanges()`:
   - `comentario` equals the loaded order's comentario.
   - `carrito()` equals the loaded order's `productos` (cloned, not the same
     array reference — assert `.toEqual`, and optionally assert
     `!==` reference to confirm the clone-not-mutate contract).
   - `selectedProvider()` equals the provider resolved via
     `getProviderByCodigo(orden.provCodigo)`.
   - `selectedContact()` equals the contact matching `orden.vendedorId`.
   - `selectedSucursalId()` equals `orden.sucursalCode` when a matching
     sucursal exists in the mocked `SucursalService.list()` response.
   - `loading()` is `false` once prefill completes.
2. **Prefill — no matching sucursal**: `sucursalCode` doesn't match any
   entry in the mocked sucursales list → `selectedSucursalId()` stays `null`,
   no error thrown.
3. **Not found — missing `id` param**: `paramMap` has no `id` → toast shown
   (`icon: 'error'`) and, after `vi.advanceTimersByTime(2000)` (fake timers,
   same as `orden-compra-detalle.page.spec.ts`), `router.navigateByUrl` called
   with `/private/ordenes-compra`.
4. **Not found — `getById` errors**: mocked `getById` returns
   `throwError(...)` → same toast + delayed navigation assertion.
5. **Adding a product updates the running total** (same assertion shape as
   `crear`'s equivalent test).
6. **Removing a product updates the running total.**
7. **Validation blocks update with no provider selected.**
8. **Validation blocks update with no contact selected / no products /
   placeholder email** — same three cases as `crear`'s spec, reworded for
   `update()`.
9. **Saves successfully**: asserts
   `ordenCompraService.update` was called with `(ordenCompraId,
   expect.objectContaining({ descuentos: ..., sucursalCode: ..., productos:
   expect.arrayContaining([...]) }))` — **not** `descuento` (singular) —
   success toast shown, and `router.navigateByUrl` called with the expected
   post-save destination (`/private/ordenes-compra/detalle/id/{id}` per the
   plan above, or `/private/ordenes-compra` if you decide to keep parity with
   `crear`'s destination instead — pick one and assert it consistently, see
   note below).
10. **Failed update**: `update` returns `throwError` → error toast shown,
    `navigateByUrl` NOT called.
11. **New-contact creation still works** (via `ContactoModalComponent`'s
    `contactCreated` output → `onContactCreated`) — same as `crear`'s
    equivalent test, confirms the shared modal wasn't broken by this reuse.

### Open decision to make explicitly (don't leave ambiguous): post-save destination

The source's `redirectToParentDirectory()` always goes to a list route.
`crear` in this repo also navigates to the list
(`/private/ordenes-compra`) on success. For `editar`, navigating back to the
**detail page of the just-edited order**
(`/private/ordenes-compra/detalle/id/{id}`) is arguably more useful (the user
edited one specific record, seeing its updated detail confirms the change
took effect) — but it's a UX call, not dictated by the source or by existing
conventions. Pick one, write the test to match, and note the choice (and
reasoning) explicitly in your final report so a reviewer can weigh in if they
disagree. This plan's example code above defaults to navigating to the
detail page.

---

## 7. Verification checklist before finishing

- [ ] `npm test -- --watch=false` green in `03-frontEnd`.
- [ ] `npm run build` green in `03-frontEnd`.
- [ ] `ordenes-compra.routes.ts` has the new `editar/:id` entry and nothing
      else changed in that file.
- [ ] `app.routes.ts` untouched.
- [ ] No new files/edits under `my-purchase-orders`, `purchase-order-revision`,
      `traslado-mercancia`, `receipt`/`receptions`, `credit-notes`,
      `pdf-new-oc` (these don't exist yet in `03-frontEnd` — don't create
      them either).
- [ ] Every `ToastService.show(...)` call includes a `title`.
- [ ] Payload built for `OrdenCompraService.update()` uses `OrdenCompra`'s
      actual field names (`descuentos`, no `sucursalSalesmanCode`/
      `sucursalAddress`/`emailContacto`) — not copy-pasted from `crear`'s
      `CrearOrdenCompra` payload block.
- [ ] Nothing added for `sapError`/`sapErrorSetNull` beyond, optionally, a
      read-only banner — no interactive dialog.
- [ ] Do not commit/push in `03-frontEnd`; leave changes uncommitted for
      review.
- [ ] After code is green, flip `- [ ] 4.3.1 ...` to `- [x] 4.3.1 ...` in
      `/Users/adrianlogane/Desarrollo/06-ComercialCastro/CC_SUIT_SPECS/openspec/changes/frontend-angular21-consolidation/tasks.md`
      (a different repo — edit by absolute path, don't try to `cd` into it
      from `03-frontEnd`).

## 8. Report back — things to flag explicitly

1. The `crear`/`editar` code duplication (§3) and the suggested future
   extraction, deliberately not attempted here.
2. `sapError` workflow explicitly deferred (§1), and whether you added the
   optional read-only banner or skipped it entirely.
3. Whether you added the optional "Editar" link in `detalle` (§5) or left the
   route with no in-app entry point.
4. The post-save navigation destination you chose (§6) and why.
5. Any `[selected]` binding gaps you found necessary beyond what's listed in
   §4 — the sucursal/contact `[selected]` bindings are flagged here because
   they're required for correctness (visually reflecting prefilled state),
   not just polish.
