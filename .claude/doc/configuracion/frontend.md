# Configuración module — port plan (Angular 21, `03-frontEnd`)

Target worktree: `/Users/adrianlogane/Desarrollo/06-ComercialCastro/.worktrees-frontend/configuracion`
Source (read-only): `/Users/adrianlogane/Desarrollo/06-ComercialCastro/03-microFront/repos/cc-config-front/src/app/pages/`

This plan was written after reading every non-spec source file for all 6 screens (branding, products, usuarios, sap-integration, auth-config, tenant-users), the source's `app.routes.ts` + `guards/role.guard.ts`, and the target's existing Operaciones module (`areas`, `solicitudes`) plus its core services/guards. No implementation has been done — this is the plan only.

---

## 0. What each screen actually does (source behavior)

1. **`usuarios`** (path `users`, **no role guard in source** — see §3): CRUD for internal Comercial Castro employees who use the platform (not tenant admin accounts). List with server-side pagination/filtering by nombre/apellido/email/rut/sucursal/cargo, create/edit modals with Chilean RUT + phone fields, a change-password modal (calls a dedicated `PUT /usuarios/change-password` auth endpoint), and a delete modal (type "eliminar" to confirm). Depends on two reference-data endpoints: `cargos` (job titles) and `sucursales` (branches). Has two dead stub sub-routes, `crear` and `detalles`, whose components/templates are empty shells — dead code, not wired to any UI action (list page's create button opens a modal, not these routes).
2. **`products`** (path `products`, role-guarded): product catalog CRUD — code/name/unit/category/price, soft-delete ("desactivar"), and shows a `sapSyncStatus` (`synced|pending|error`) per row plus a "Re-sincronizar con SAP" button. This is the piece flagged in the SaaS-foundation work as usable independent of SAP (products can exist and be managed even when SAP integration is off).
3. **`branding`** (path `branding`, role-guarded): tenant theming — 3 color pickers (primary/secondary/accent) and a logo upload (client-side validated ≤1MB, PNG/SVG only, base64-encoded then POSTed) with a live preview panel.
4. **`sap-integration`** (path `sap`, role-guarded): SAP B1 Service Layer connector config (URL, company DB, username, password), a "Probar conexión" (test) action, save/disable actions, and a status panel showing enabled/disabled + count of products with `sapSyncStatus: 'error'` (fetched client-side via the products endpoint since there's no dedicated aggregate — "last successful sync" is explicitly *not* shown because the backend doesn't store that timestamp; keep this limitation).
5. **`auth-config`** (path `auth`, role-guarded): choose the tenant's identity provider — `keycloak` / `google` / `custom` (username+password) — and configure provider-specific fields conditionally shown per selection.
6. **`tenant-users`** (path `tenant-users`, role-guarded): manage *tenant platform-admin* accounts (distinct from `usuarios` above — these are SaaS/tenant-config users, not CC employees). Critically, this whole screen **only renders its list+create UI when `auth-config`'s provider is `custom`** — for `keycloak`/`google` tenants it shows an explanatory message instead, because those providers manage users in their own IdP. This is a runtime conditional fetched from `ConfigService.getAuthConfig()`, not a route guard.

---

## 1. Role gating — read this before writing any route

Source `app.routes.ts` (`cc-config-front`) uses `canMatch: [roleGuard()]` with a **default** of `['admin', 'product_manager']` on 5 of the 6 route groups, and applies **no guard at all** to `users` (`usuarios`):

```ts
{ path:'users', loadChildren: ... },                                  // NO guard
{ path: 'branding', canMatch: [roleGuard()], ... },                    // ['admin','product_manager']
{ path: 'auth', canMatch: [roleGuard()], ... },                        // ['admin','product_manager']
{ path: 'sap', canMatch: [roleGuard()], ... },                         // ['admin','product_manager']
{ path: 'products', canMatch: [roleGuard()], ... },                    // ['admin','product_manager']
{ path: 'tenant-users', canMatch: [roleGuard()], ... },                // ['admin','product_manager']
```

**Do not assume `super_admin` belongs here** — the source never references `super_admin` in this micro-frontend; it's `admin` + `product_manager`. Since the target's `roleGuard` reads `data.roles` dynamically (no frontend enum), replicate exactly:

| Route (under `configuracion`) | `data.roles` | Reasoning |
|---|---|---|
| `usuarios` (list) | *(no `roleGuard` in route config — only the parent `authGuard` applies, same as source)* | Source deliberately leaves this open to any authenticated role; CC employee management is not admin-gated upstream. **Flag this to the user/team explicitly when reporting** — it's the one screen that breaks the "admin-only" assumption in the task brief, and it's worth a second look before merging in case that was itself a source bug. My plan replicates source behavior as the safest default (don't invent new restrictions the original never had). |
| `products` | `['admin', 'product_manager']` | Matches source default |
| `branding` | `['admin', 'product_manager']` | Matches source default |
| `auth-config` | `['admin', 'product_manager']` | Matches source default |
| `sap-integration` | `['admin', 'product_manager']` | Matches source default |
| `tenant-users` | `['admin', 'product_manager']` | Matches source default |

Do **not** hardcode role names inside components. `tenant-users`'s "only show for custom provider" behavior is a *separate*, non-role runtime check (based on `ConfigService.getAuthConfig()`) — keep that as in-component conditional rendering exactly as source does; it is not part of route gating.

If product/legal actually wants `usuarios` gated too, that's a deliberate scope decision for whoever reviews this plan — flag it, don't silently add a guard that diverges from documented source behavior.

---

## 2. Folder/file plan

```
src/app/core/models/
  usuario.model.ts          # Usuario, CrearUsuario, CrearUsuarioErrors, SearchUsuarios, SearchUsuariosResponse
  cargo.model.ts            # Cargo
  sucursal.model.ts         # Sucursal
  product.model.ts          # Product, ProductFilters, SearchProductsResponse
  tenant-user.model.ts      # TenantUser
  config.model.ts           # ThemingConfig, AuthConfig, SapConfig (+ save/test payload types)

src/app/core/services/
  usuario.service.ts        # + usuario.service.spec.ts
  cargo.service.ts          # + cargo.service.spec.ts
  sucursal.service.ts       # + sucursal.service.spec.ts
  product.service.ts        # + product.service.spec.ts
  tenant-user.service.ts    # + tenant-user.service.spec.ts   (renamed from source's AdminUserService — see note below)
  config.service.ts         # + config.service.spec.ts

src/app/private/configuracion/
  configuracion.routes.ts

  usuarios/
    usuarios-list.page.ts / .html / .spec.ts
    usuario-form-modal.ts / .html / .spec.ts        # create + edit (single reusable modal, like AreaFormModalComponent)
    usuario-delete-modal.ts / .html / .spec.ts
    usuario-change-password-modal.ts / .html / .spec.ts
    usuario-filters.ts / .html / .spec.ts
    usuarios.routes.ts

  products/
    products-list.page.ts / .html / .spec.ts
    product-form-modal.ts / .html / .spec.ts        # create + edit
    product-delete-modal.ts / .html / .spec.ts
    products.routes.ts

  branding/
    branding.page.ts / .html / .spec.ts
    branding.routes.ts

  sap-integration/
    sap-integration.page.ts / .html / .spec.ts
    sap-integration.routes.ts

  auth-config/
    auth-config.page.ts / .html / .spec.ts
    auth-config.routes.ts

  tenant-users/
    tenant-users-list.page.ts / .html / .spec.ts
    tenant-user-create-modal.ts / .html / .spec.ts
    tenant-user-deactivate-modal.ts / .html / .spec.ts
    tenant-users.routes.ts
```

Naming note: source's service is `AdminUserService` for tenant-users — rename to `TenantUserService` in the target for clarity and to avoid confusion with the unrelated `usuario.service.ts` ("admin user" was an ambiguous name in source; "tenant user" matches the screen/feature name and the task brief's own terminology). Flag this rename in the report; it's a deliberate naming improvement, not a behavior change.

Every `*-list.page.ts` follows the exact `AreasListPage` shape: `inject()`, private writable signals + public `.asReadonly()` getters, constructor-based initial load (no `ngOnInit`), plain-object filter params. Every modal follows `AreaFormModalComponent`/`AreaDeleteModalComponent` shape: `@Input`/`@Output` (not signals, to match sibling `AreaFormModalComponent` exactly — it uses `@Input`/`@Output`, not `input()`/`output()`), local component state (not signals) for open/loading/form fields, `ToastService` for all success/error feedback (never `MessageService`/`p-toast` — that's PrimeNG, banned), `templateUrl` + separate `.html` (never inline `template:` — even though source's modals use inline `template:`, the target convention established in Operaciones uses external `.html` files consistently; follow the target convention, not the source's).

---

## 3. Models (`src/app/core/models/`)

### `usuario.model.ts`
```ts
export interface Cargo { id: number; nombre: string; }

export interface Sucursal {
  id: number;
  nombre: string;
  direccion: string;
  activo: boolean;
  code: number;
  salesmanCode: number;
}

export interface Usuario {
  id: number;
  nombre: string;
  apellido: string;
  email: string;
  activo: boolean;
  rut: number | null;
  dv: string | null;
  img: string | null;
  telefono: string | null;
  sucursalId: number | null;
  cargoId: number | null;
  deletedAt: string | null;
  cargo?: Cargo;
  sucursal?: Sucursal;
}

export interface CrearUsuario {
  nombre: string;
  apellido: string;
  email: string;
  rut: string;
  img: string | null;
  telefono: string | null;
  sucursalId: number;
  cargoId: number;
}

export type UpdateUsuario = Partial<CrearUsuario>;

export interface CrearUsuarioErrors {
  nombre: string | null;
  apellido: string | null;
  email: string | null;
  rut: string | null;
  img: string | null;
  telefono: string | null;
  sucursalId: string | null;
  cargoId: string | null;
}

export interface SearchUsuarios {
  nombre?: string;
  apellido?: string;
  email?: string;
  rut?: string;
  sucursalId?: number;
  cargoId?: number;
  limit?: number;
  offset?: number;
}

export interface SearchUsuariosResponse {
  usuarios: Usuario[];
  totalCount: number;
}
```
Keep `Cargo`/`Sucursal` in this same file (they were separate files in source purely due to that repo's per-entity folder convention; the target's `area.model.ts` groups related types in one file, so mirror that instead).

### `product.model.ts`
```ts
export interface Product {
  id: number;
  tenantId: string;
  code: string;
  name: string;
  description?: string;
  unit: string;
  category?: string;
  price?: number;
  active: boolean;
  sapItemCode?: string;
  sapSyncStatus: 'synced' | 'pending' | 'error';
  sapSyncError?: string;
}

export interface ProductFilters {
  name?: string;
  category?: string;
  active?: boolean;
  sap_sync_status?: string;
  page?: number;
  pageSize?: number;
}

export interface CrearProducto {
  code: string;
  name: string;
  unit: string;
  description?: string;
  category?: string;
  price?: number;
}

export type UpdateProducto = Partial<Omit<CrearProducto, 'code'>> & { active?: boolean };

export interface SearchProductsResponse {
  items: Product[];
  total: number;
  page: number;
  pageSize: number;
}
```

### `tenant-user.model.ts`
```ts
export interface TenantUser {
  id: number;
  email: string;
  name: string;
  role: string;
  active: boolean;
}

export interface CrearTenantUsuario {
  email: string;
  name: string;
  role: string;
}

export interface SearchTenantUsersResponse {
  items: TenantUser[];
}
```

### `config.model.ts`
```ts
export interface ThemingConfig {
  logoUrl: string | null;
  colorPrimary: string;
  colorSecondary: string;
  colorAccent: string;
}

export type SaveThemingInput = ThemingConfig;

export interface UploadLogoInput {
  imageBase64: string;
  contentType: string;
  bucket: string;
}

export interface UploadLogoResponse {
  url: string;
}

export type AuthProvider = 'keycloak' | 'google' | 'custom';

export interface AuthConfig {
  provider: AuthProvider;
  keycloak?: { url: string; realm: string; clientId: string };
  google?: { clientId: string };
}

export interface SaveAuthConfigInput {
  authProvider: AuthProvider;
  keycloakUrl?: string;
  keycloakRealm?: string;
  keycloakClientId?: string;
  googleClientId?: string;
}

export interface SapConfig {
  enabled: boolean;
  url: string | null;
  companyDb: string | null;
  username: string | null;
}

export interface SaveSapConfigInput {
  sapUrl: string;
  sapCompanyDb: string;
  sapUsername: string;
  sapPassword: string;
}

export interface TestSapConfigResponse {
  message: string;
  version: string | null;
}
```

---

## 4. Services (`src/app/core/services/`) — API base URL & paths

**Critical**: use `environment.apiUrl` for every call (single base URL, per project convention — see `AreaService`). Source used 3 different base URLs (`environment.APIS.SERVICES`, `.MAESTRA`, `.AUTH_SERVICE`) plus a `TENANT_ID` query param on `.MAESTRA` calls — **none of that applies here**. The target's `authInterceptor` already attaches the Bearer JWT to every request (see `src/app/core/interceptors/auth.interceptor.ts`), and the backend is expected to resolve tenant scoping from that JWT server-side (confirmed by looking at how `AreaService`/`SolicitudService` never pass a tenant id). **Do not add a `tenantId` param to any of these new services** — drop it, same base URL for all, same as Areas/Solicitudes.

Keep the same **resource path segments** the source used (just without the extra base/tenant plumbing):

### `usuario.service.ts`
```ts
@Injectable({ providedIn: 'root' })
export class UsuarioService {
  private readonly http = inject(HttpClient);

  list({ nombre, apellido, email, rut, sucursalId, cargoId, limit, offset }: SearchUsuarios) {
    const params = `nombre=${nombre ?? ''}&apellido=${apellido ?? ''}&email=${email ?? ''}&rut=${rut ?? ''}&sucursalId=${sucursalId ?? ''}&cargoId=${cargoId ?? ''}&limit=${limit ?? ''}&offset=${offset ?? ''}`;
    return this.http.get<SearchUsuariosResponse>(`${environment.apiUrl}/usuarios?${params}`);
  }
  create(input: CrearUsuario) { return this.http.post<Usuario>(`${environment.apiUrl}/usuarios/saveUser`, input); }
  update(id: number | string, input: UpdateUsuario) { return this.http.patch<Usuario>(`${environment.apiUrl}/usuarios/${id}`, input); }
  delete(id: number | string) { return this.http.delete(`${environment.apiUrl}/usuarios/${id}`); }
  changePassword(input: { email: string; password: string }) { return this.http.put(`${environment.apiUrl}/usuarios/change-password`, input); }
}
```
Note: `changePassword` lived on source's `AuthService`, not `UsuarioService` — but since the target's `AuthService` (`src/app/core/services/auth.service.ts`) is specifically about *this browser's own* session tokens (access/refresh/JWT decode), bolting an admin "change someone else's password" method onto it would blur its responsibility. Put `changePassword` on `UsuarioService` instead — same endpoint, cleaner ownership. Flag this as a deliberate deviation from source's file layout (not from its behavior).

### `cargo.service.ts` / `sucursal.service.ts`
Trivial `GET /comunes/getCargo` → `Cargo[]` and `GET /sucursales` → `Sucursal[]`, same shape as `AreaService.getAllTipos()`.

### `product.service.ts`
```ts
list(filters: ProductFilters) { /* build URLSearchParams, skip empty values, GET `${environment.apiUrl}/products?...` → SearchProductsResponse */ }
create(input: CrearProducto) { POST `${environment.apiUrl}/products` }
update(code: string, input: UpdateProducto) { PUT `${environment.apiUrl}/products/${code}` }
softDelete(code: string) { DELETE `${environment.apiUrl}/products/${code}` }
syncSap() { POST `${environment.apiUrl}/products/sync-sap` , {} }
```

### `tenant-user.service.ts`
```ts
list() { GET `${environment.apiUrl}/users` → { items: TenantUser[] } }
create(input: CrearTenantUsuario) { POST `${environment.apiUrl}/users` }
deactivate(id) { PATCH `${environment.apiUrl}/users/${id}`, { active: false } }
```

### `config.service.ts`
```ts
getTheming() { GET `${environment.apiUrl}/config/theming` → ThemingConfig }
saveTheming(input: SaveThemingInput) { PUT `${environment.apiUrl}/config/theming` }
uploadLogo(input: UploadLogoInput) { POST `${environment.apiUrl}/config/theming/logo` → UploadLogoResponse }
getAuthConfig() { GET `${environment.apiUrl}/config/auth` → AuthConfig }
saveAuthConfig(input: SaveAuthConfigInput) { PUT `${environment.apiUrl}/config/auth` }
getSapConfig() { GET `${environment.apiUrl}/config/sap` → SapConfig }
saveSapConfig(input: SaveSapConfigInput) { PUT `${environment.apiUrl}/config/sap` }
testSapConfig(input: SaveSapConfigInput) { POST `${environment.apiUrl}/config/sap/test` → TestSapConfigResponse }
disableSap() { DELETE `${environment.apiUrl}/config/sap` }
```
No `tenantId` in any payload/query — drop it everywhere it appeared in source, per the base-URL note above.

**Important — this needs a real backend-contract confirmation, not an assumption**: the source's `.MAESTRA` service accepted `tenantId` explicitly in the body/query on every one of these calls, meaning multi-tenancy there was **not** inferred from the JWT — it was passed by the frontend. If the new `03-frontEnd` backend for these specific config endpoints (`/config/*`, `/products`, `/users`) doesn't yet resolve tenant from the bearer token the way `/areas` and `/solicitudes` do, dropping `tenantId` will silently break every one of these calls in a way unit tests (which mock the HTTP layer) won't catch. **Verify this against the actual backend/OpenAPI spec for these routes before wiring the services**, and if tenant inference isn't implemented server-side yet for `/config`, `/products`, or `/users`, either coordinate a backend fix first or (as a fallback) keep passing `tenantId` and get it from wherever the JWT exposes it (check `AuthService`/JWT payload for a tenant claim — none of the current `getCurrent*` getters expose one, which is itself a signal this needs confirmation, not silent omission).

---

## 5. Component-by-component behavior notes

### `usuarios-list.page.ts`
Mirror `AreasListPage` exactly: constructor loads `cargos` + `sucursales` (parallel, independent `subscribe`s, each shows its own toast on error — source used `console.error` only; **use `ToastService` instead**, since silent console-only errors don't match this codebase's established UX pattern of always toasting failures), then loads the first page of usuarios. Keep `pageChange`/`nextPage`/`previousPage`/`applyFilters` methods identical in shape to `AreasListPage`. Drop `goHome()` (source's single-spa cross-microfrontend navigation via `window.location.href` — dead concept once merged into one app) and drop the `BreadCrumbsComponent`/`RefreshBtnComponent` (neither exists in the target; Operaciones' pages use a plain `<h1>` + inline "Actualizar" button — do the same here, no new shared components).

Table columns: Nombre (nombre + apellido), Rut (`rut-dv` or `-`), Celular, E-mail, Cargo, Sucursal, Opciones (change-password / edit / delete). Same empty/loading states as `AreasListPage`'s table (`Cargando…` / `No se encontraron registros.`).

Do **not** port `usuarios/crear/` or `usuarios/detalles/` — confirmed dead stub pages in source (empty `.ts`, empty `.html`, not linked from any button/link in the list page or elsewhere). Omit their routes too.

### `usuario-form-modal.ts` (create + edit combined, like `AreaFormModalComponent`)
`@Input() usuario: Usuario | undefined` (edit mode when present), `@Input({ required: true }) cargos`, `@Input({ required: true }) sucursales`, `@Output() saved`. Fields: nombre, apellido, rut, telefono, email, cargoId, sucursalId. Client + server validation: source's `create()`/`update()` error handling parses two different backend error shapes —
```ts
if (issues?.errors) { /* zod-style unique constraint: issues.errors[0].message.includes('unique') → email error */ }
else { for (const err of issues) { errors[err.path[0]] = err.message } }  // array of {path, message}
```
Port this exact error-shape handling into the modal's `accept()`/`submit()` (needs a `.spec.ts` case per shape — this is exactly the kind of subtle logic TDD should lock in first).

### `usuario-delete-modal.ts`
Type "eliminar" to confirm, same as `AreaDeleteModalComponent` — reuse that exact pattern (it already does this for areas).

### `usuario-change-password-modal.ts`
Validate: non-empty, min 6 chars, confirmation match — in that order, matching source's early-return validation order exactly (tests should assert order, since error messages differ per failure). Calls `UsuarioService.changePassword({ email, password })`.

### `usuario-filters.ts`
Mirror `AreaFiltersComponent`'s reactive-form + `@Output() filtersChanged` shape, but with usuarios' fields (email/cargoId/sucursalId — source's filters component only exposed these 3 of the 6 possible search fields, keep that scope, don't expand it).

### `products-list.page.ts`
Signals-based like `AreasListPage`; page/pageSize-based pagination (not limit/offset like areas — products' backend uses `page`+`pageSize`, keep that contract), plus a name search box (`applyNameFilter`) and a `syncSap()` action that calls `ProductService.syncSap()` then reloads. Show `sapSyncStatus` per row as plain text (source didn't style it with a badge/color — don't over-engineer beyond source unless asked).

### `product-form-modal.ts`
`@Input() product: Product | null` — code field disabled when editing (source: `[disabled]="!!product"`, code is immutable after creation, matters for the `PUT /products/:code` contract). Client-side required check: code+name+unit. 409 → "Ese código de producto ya existe" (must special-case the 409 status, not just show a generic error).

### `product-delete-modal.ts`
Confirmation dialog (no type-to-confirm text field, unlike usuarios/areas delete — source just has Cancelar/Desactivar buttons, simpler than the "type eliminar" pattern). Keep it that way — it's a soft-delete ("desactivar"), less destructive than a hard delete, which is presumably why source didn't require typed confirmation there. Don't "fix" this inconsistency without checking with product first.

### `branding.page.ts`
Color pickers bound directly to hex string state (`<input type="color">`), logo upload via `FileReader.readAsDataURL` → base64 → `ConfigService.uploadLogo()`, with client-side guards **before** the upload call: reject files >1MB and reject non `image/png`/`image/svg+xml` MIME types (toast, don't call the API). `save()` persists colors + `logoUrl` together — note logo upload and color-save are two *separate* API calls (upload happens on file select, save happens on button click) — preserve that two-step flow, don't try to combine them.

### `sap-integration.page.ts`
Loads `SapConfig` on init; if `enabled`, additionally loads an error count via `ProductService.list({ sap_sync_status: 'error', pageSize: 1 }).total` (there is genuinely no dedicated aggregate/status endpoint — keep the client-side derivation and keep the on-screen note that "última sincronización exitosa" is not available, don't invent a fake timestamp). `testConnection()` hits a dedicated test endpoint and shows success/failure inline (not a toast — source renders the result as a persistent line in the form, do the same). `save()` implicitly re-enables (`enabled = true` after success) and `disable()` clears all fields client-side after the DELETE succeeds.

### `auth-config.page.ts`
A `<select>` (no PrimeNG dropdown) with 3 options (keycloak/google/custom); conditionally show keycloak fields (url/realm/clientId), google fields (clientId), or an informational note for custom. `save()` sends all fields regardless of which are relevant for the currently selected provider (matches source: it always sends `keycloakUrl`/`keycloakRealm`/`keycloakClientId`/`googleClientId` even if blank for the non-selected provider — don't add conditional payload trimming, that would be a silent behavior change from source).

### `tenant-users-list.page.ts`
On init, calls `ConfigService.getAuthConfig()` first — **not** `TenantUserService.list()` — and only calls `.list()` if `provider === 'custom'`. If not `'custom'`, show the explanatory `<section>` message instead of the table, and skip loading users entirely (`loading` still needs to resolve to `false` in that branch — source has an easy-to-miss bug-shaped branch here: `loading = false` inside the `else` of `if (provider==='custom')`, make sure your reimplementation does the same or a subtly different loading state will show forever for non-custom tenants — write a spec for exactly this branch first).

### `tenant-user-create-modal.ts` / `tenant-user-deactivate-modal.ts`
Role select has 3 hardcoded options in source (`admin` / `product_manager` / `user`) — **this is a UI dropdown for assigning a role to a new tenant user, unrelated to the route-gating roles list**. Port these 3 options as-is (labelled "Admin" / "Gestor de productos" / "Usuario"); this is a data-entry field, not a route gate, so it's fine for it to be a fixed list here (unlike `roleGuard`, which must stay data-driven). 409 on create → "Ya existe un usuario con ese correo". Deactivate is disabled (`[disabled]="!user.active"`) when the user is already inactive — keep that guard so users can't be "deactivated" twice.

---

## 6. Routes

`src/app/private/configuracion/configuracion.routes.ts` (new file):
```ts
import { Routes } from '@angular/router';

export const configuracionRoutes: Routes = [
  {
    path: 'usuarios',
    loadChildren: () => import('./usuarios/usuarios.routes').then((m) => m.usuariosRoutes),
  },
  {
    path: 'products',
    loadChildren: () => import('./products/products.routes').then((m) => m.productsRoutes),
  },
  {
    path: 'branding',
    loadChildren: () => import('./branding/branding.routes').then((m) => m.brandingRoutes),
  },
  {
    path: 'sap-integration',
    loadChildren: () => import('./sap-integration/sap-integration.routes').then((m) => m.sapIntegrationRoutes),
  },
  {
    path: 'auth-config',
    loadChildren: () => import('./auth-config/auth-config.routes').then((m) => m.authConfigRoutes),
  },
  {
    path: 'tenant-users',
    loadChildren: () => import('./tenant-users/tenant-users.routes').then((m) => m.tenantUsersRoutes),
  },
];
```

Each sub-`*.routes.ts` (e.g. `products.routes.ts`) puts the role gate at the leaf route, same shape as would be needed if Operaciones had one (it currently doesn't need one, so there's no existing precedent inside this repo — follow `role.guard.spec.ts`'s usage shape instead):
```ts
import { Routes } from '@angular/router';
import { roleGuard } from '../../../core/guards/role.guard';

export const productsRoutes: Routes = [
  {
    path: '',
    canActivate: [roleGuard],
    data: { roles: ['admin', 'product_manager'] },
    loadComponent: () => import('./products-list.page').then((m) => m.ProductsListPage),
  },
];
```
`usuarios.routes.ts` omits `canActivate`/`data` entirely (see §1).

**Exact entry to add to `src/app/app.routes.ts`** (I did not touch this file — merge manually):
```ts
{
  path: 'configuracion',
  loadChildren: () => import('./private/configuracion/configuracion.routes').then((m) => m.configuracionRoutes),
},
```
Add it as a sibling of the existing `operaciones/areas` and `operaciones/solicitudes` entries, inside the `private` route's `children` array (same nesting level, so it inherits the existing `authGuard` from the `private` parent route — `roleGuard` on the leaf routes above is *additional*, not a replacement for `authGuard`).

---

## 7. Environment

No new keys needed. `environment.ts` already has `apiUrl` and `s3.bucketSubida` (lowercase `s3`, unlike source's `environment.S3.bucketSubida` — use the existing lowercase key, don't add a duplicate). Do **not** port `TENANT_ID` — see §4's note on tenant inference.

---

## 8. TDD sequencing (suggested commit order, per task's priority guidance)

1. Models + `usuario.service.ts`/`cargo.service.ts`/`sucursal.service.ts` (spec-first, `HttpTestingController`).
2. `usuarios-list.page` (spec mirroring `areas-list.page.spec.ts` structure: loads cargos+sucursales+first page, pageChange, applyFilters, error toasts, reload-after-mutation).
3. `usuario-filters`, `usuario-form-modal` (both create+edit + the two backend error shapes), `usuario-delete-modal`, `usuario-change-password-modal` (validation order).
4. `usuarios.routes.ts` (no guard).
5. `product.service.ts` + models.
6. `products-list.page`, `product-form-modal` (code-disabled-on-edit + 409 case), `product-delete-modal`, `products.routes.ts` (guarded).
7. `config.service.ts` (theming/auth/sap methods) + `config.model.ts`.
8. `branding.page` (file-size/MIME validation cases are the trickiest — test them directly against `onLogoSelected` with mock `File` objects).
9. `sap-integration.page` (cover the `enabled`-conditional error-count fetch, test success, save/disable flows).
10. `auth-config.page` (cover all 3 provider branches).
11. `tenant-user.service.ts` (rename from `AdminUserService`) + `tenant-users-list.page` (the provider==='custom' branch is the highest-risk spot — write that spec first, both branches, including the loading-state resolution in the non-custom branch).
12. `tenant-user-create-modal`, `tenant-user-deactivate-modal`.
13. `configuracion.routes.ts` wiring all sub-routes together — smoke-test that each lazy import resolves (a simple `TestBed`+`provideRouter` test per sub-route file, matching how `role.guard.spec.ts` builds its `ActivatedRouteSnapshot`, is enough; don't need a full route-integration test suite for this).

Run `npm test -- --watch=false` and `npm run build` after every numbered step above before committing that step (per repo convention: one commit per screen/logical unit).

---

## 9. What I deferred and why (recommendation, not a decision — confirm before skipping)

If time runs short, this is the safe order to cut from the bottom:
- `tenant-user-create-modal`/`tenant-user-deactivate-modal` fine detail (409 handling, disabled-when-inactive) can be simplified to a generic error message if needed — but keep the create/deactivate happy paths, since those are core to the screen.
- `sap-integration`'s error-count widget (§5) could be dropped entirely (just show enabled/disabled) if `sap-integration` itself is deprioritized per the task's own ordering (items 3–4 of "Scope guidance" are explicitly lowest priority).
- Do **not** cut the `tenant-users` provider-conditional branch (§5) even under time pressure — it's a one-line-looking check with an easy-to-get-wrong loading-state edge case, and skipping its test would leave a real bug risk in place.
- Do **not** simplify the `usuario-form-modal`'s two backend-error-shape handling (§5) — both shapes are real (a uniqueness-constraint error object vs. a validation-issues array), and only handling one will silently swallow the other's errors in production.

---

## 10. Open items for whoever picks this up (not resolved by this plan — need a human/backend-owner decision)

1. **Tenant inference for `/config/*`, `/products`, `/users` endpoints** (§4) — confirm whether the new backend infers tenant from the JWT for these specific routes the way it apparently does for `/areas`/`/solicitudes`, before assuming `tenantId` can be dropped from every payload.
2. **`usuarios` route having no role gate** (§1) — replicated faithfully from source, but worth a second look given the task brief's framing that this module is "admin/super_admin-only."
3. Confirm the two role names actually in use platform-wide right now are `admin` and `product_manager` (as literally referenced in source) rather than `super_admin`/`usuario` as the task brief's phrasing suggested — these could be tenant/environment-specific role sets that changed between when `cc-config-front` was built and now the roles are managed in a DB per the task brief. If the DB-managed role set has since diverged, update the `data.roles` arrays in §6 accordingly before merging.
