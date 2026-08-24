# CC Suite — Screen Inventory & Flow Brief for Stitch

Source app: `03-frontEnd` (Angular 21). Purpose: brief for Google Stitch so it regenerates/redesigns
screens with the correct navigation flow, not isolated fragments. 29 distinct screens across 6 modules.

**Status**: Stitch project [`projects/11007884137226839416`](https://stitch.withgoogle.com/projects/11007884137226839416)
generated all 29 screens from this brief, and `03-frontEnd` was subsequently aligned to match those
screens' concrete component/layout choices (change `frontend-stitch-design-alignment`). That Stitch
project is now the visual reference of record for this app — new screens or redesigns should start
from it (or extend it) rather than re-deriving conventions from scratch.

## How to use this with Stitch

1. `create_project` once for the app (or one project per module — see "Suggested project split" below).
2. `create_design_system` (or `upload_design_md` + `create_design_system_from_design_md`) using the
   design tokens in `frontend-tenant-theming-refresh`/`frontend-forms-organic-redesign`'s `design.md`
   files (glassmorphism, brand-primary/secondary/accent CSS-var tokens, D2/D3/D4/D5/D6 conventions).
3. For each screen below, call `generate_screen_from_text` with the **Flow Prompt** paragraph plus that
   screen's row from the inventory table (purpose + type + key UI). Stitch generates a new screen from
   text — it does not import screenshots — so the prompt text is the actual deliverable, not a picture.
4. Use `edit_screens`/`generate_variants` afterward to iterate per-screen once the base set exists.

---

## Flow Prompt (paste before each screen generation, or as the project's system/context prompt)

> This is CC Suite, a multi-tenant B2B back-office web app for a retail operations company (branch
> maintenance requests, purchase orders, inventory counts, waste/shrinkage tracking, and tenant
> configuration). Every screen except Login/Forgot-Password/Reset-Password sits behind a persistent
> two-part shell: a left sidebar grouped into 6 sections (Operaciones, Órdenes de Compra, Traslado
> Mercancía, Inventario, Mermas, Configuración) and a top navbar with a "Perfil" account panel. Users
> land on Login, authenticate with a Tenant + Email + Password, and are dropped into the shell. From
> there, navigation is sidebar-first: click a group link to reach a list/table screen for that module,
> then a row's "Ver" or "Editar" action drills into a detail or edit screen; a "Crear/Nuevo" button in
> the list (or the sidebar itself) opens a create-form screen. Most create/edit forms return to their
> list screen on save. Modals are used for lightweight create/edit/confirm actions that don't warrant a
> full page (user accounts, product catalog rows, area catalog, delete confirmations) — model these as
> centered dialogs over a dimmed/blurred backdrop, not full navigations. The visual language is a light,
> airy glassmorphism: semi-transparent white panels with backdrop blur over a soft blue-to-cyan gradient
> wash, rounded-2xl cards, a brand-primary blue accent color (tenant-configurable), Manrope/Inter
> typography, and Material Symbols icons. Tables have consistent columns ending in an "Opciones" action
> column, a "Filtrar" toggle above them, and pagination below. Forms use a 2-column responsive grid for
> paired short fields, full-width for long fields, and bordered sub-section groups for repeatable items
> (e.g. multiple contacts). Status is always shown as a colored badge (e.g. Pendiente/Aprobada/Cerrada).

---

## Screen Inventory

### 1. Public (no auth) — entry point for everyone
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Login | Form | Authenticate with Tenant + Email + Password | Single-column glass card form, submit w/ loading state, link to forgot-password |
| Forgot Password | Form → confirmation | Request a reset email | Form (tenant, email) → success message |
| Reset Password | Form → confirmation | Set new password from emailed token | 3 states: invalid token / form (new + confirm password) / success |

**Flow:** Login → (success) → Private Shell. Login → "¿Olvidaste tu contraseña?" → Forgot Password → email sent → user clicks emailed link → Reset Password → success → back to Login.

### 2. Private Shell (persistent frame, not a screen of its own)
Sidebar (6 groups, role-gated) + top navbar with "Perfil" slide-over panel. Every screen below renders inside its `<router-outlet>`.

### 3. Operaciones
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Áreas (list) | List | Maintain catalog of specialty areas | Table (Área, Tipo, Opciones), create/edit via modal, delete modal |
| Solicitudes (list) | List | Track branch maintenance/service tickets | Table (Folio, Solicitante, Local, Proveedor, Estado badge, Tipo, Opciones), conditional Derivar/Reasignar modal |
| Nueva Solicitud | Create form | Log a new maintenance/service request | Sucursal+Tipo selects → priority cards → conditional fields, drag-and-drop image upload |
| Detalle Solicitud | Detail | Review a ticket incl. work order + photos, close it | Two info sections, conditional "Cerrar Ticket" button |
| Proveedores (list) | List | Maintain supplier directory | Table (Proveedor, Contacto, N° usuarios, Tipo, Predeterminado, Áreas, Opciones) |
| Nuevo Proveedor | Create form | Register a provider + contacts | Datos Generales + dynamic repeatable Contacto(s) sub-sections |
| Editar Proveedor | Edit form | Edit provider + contacts | Same layout as Nuevo, pre-filled |
| Detalle Proveedor | Detail | View provider profile + experts | Header card + expertos table w/ per-row edit modal |

**Flow:** Sidebar → Solicitudes list → "Nuevo registro" → Nueva Solicitud → save → back to list; row "Ver" → Detalle Solicitud. Sidebar → Proveedores list → "Nuevo Proveedor" → save → back to list; row "Editar"/"Ver" → Editar/Detalle Proveedor.

### 4. Órdenes de Compra
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Solicitudes de Compra (list) | List, 2 tabs | Browse all POs (Seguimiento/Histórico) | Shared table component, "Crear orden de compra" button |
| Crear Orden de Compra | Create workflow | Build and submit a new PO | Proveedor search+select, Sucursal select, product catalog+cart, totals, save |
| Editar Orden de Compra | Edit workflow | Modify an unissued PO | Same layout as Crear, pre-filled |
| Mis Órdenes de Compra | List | Current user's POs only | Same shared table, filtered |
| Revisión OC (list) | List, admin/super_admin only | POs pending manager approval | Table (Fecha, Proveedor, Responsable, Sucursal, Tiempo estado, Monto, Opciones) |
| Revisión Detalle | Workflow/detail | Approve/reject a pending PO | Proveedor summary + products + totals, Rechazar/Aprobar buttons |
| Traslado — Mis Solicitudes | List | Track inter-branch transfer requests | Sucursal select gates table, Folio/Estado filter |
| Traslado — Detalle | Detail | View one transfer request | Estado badge, facts grid, product table, totals |
| Recepciones (list) | List | Goods-received records tied to POs | Table (Folio OC, Fecha recepción, Proveedor, Sucursal, Encargado, Estado OC, Ver) |
| Recepción Detalle | Detail, 2 tabs | Reconcile receipt vs PO, manage credit notes | Info grid + tabs (Cuadro comparativo / Notas de crédito) |
| Detalle OC (issued) | Detail | View an issued PO, post-issue actions | Breadcrumb, proveedor+estado, products, totals, Descargar PDF/Duplicar/Reenviar |

**Flow:** Sidebar → Solicitudes de Compra list → "Crear orden de compra" → Crear OC → save → Detalle OC. List row "Ver" → Detalle OC. Sidebar (admin) → Revisión OC → row "Ver" → Revisión Detalle → Aprobar (issues folio) or Rechazar → back to list. Sidebar "Traslado mercancía" group → Mis Solicitudes → row "Ver" → Detalle Traslado. Sidebar → Recepciones → row "Ver" → Recepción Detalle (tabbed).

### 5. Inventario
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Dashboard | Dashboard | Inventory KPIs and trends (URL-only, not in sidebar) | 3 stat cards, bar+pie chart row, line chart |
| Conteos (list) | List | Inventory-count sessions per branch/date | Table (N°, Sucursal, Fecha, Estado, Total conteo, Ver detalle), create session modal |
| Lista Conteo | List | Counted products for one session, by sector | Table (Sector, Encargado, Fecha, Conteo), link to scanned products |
| Detalle Conteo | List, editable | Raw scanned-product list for a session | Table (Código, Descripción, Unidad, Cantidad, SAP status, edit modal per row) |

**Flow:** Sidebar "Conteos" → Conteos list → row "Ver detalle" → Lista Conteo (by session) → "Ver productos escaneados" → Detalle Conteo.

### 6. Mermas
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Mermas (list) | List | Browse waste/shrinkage records | Table (Folio, Estado, Fecha emisión, Responsable, Cantidad, Ver) |
| Crear Merma | Create workflow (cart-style) | Build a new merma record line-by-line | Sucursal+Fecha, add-line modal, product-lines table, Terminar Registro |
| Detalle Merma | Detail | View a submitted merma's lines | Read-only product-lines table, Volver |
| Editar Merma | Edit form | Edit tipo/cantidad on existing lines | Inline tipo select + cantidad input per row (currently orphaned — no in-app link) |

**Flow:** Sidebar → Mermas list → "Registrar Merma" → Crear Merma → "Terminar Registro" → back to list. Row "Ver" → Detalle Merma.

### 7. Configuración (Usuarios always visible; rest admin/product_manager only)
| Screen | Type | Purpose | Key UI |
|---|---|---|---|
| Mantenedor Usuarios (list) | List | Internal CC employee accounts | Table, create/edit/password-change/delete modals |
| Mantenedor Productos (list) | List | Product/SKU catalog + SAP sync | Search, "Re-sincronizar con SAP", table + create/edit/delete modals |
| Mantenedor de Tenants (list) | List | Tenant config-access users (or IdP-managed notice) | Table or read-only notice, create/deactivate modals |
| Branding | Edit form | Tenant theme colors + logo | Color pickers + logo upload (left), live preview (right) |
| Integración SAP | Edit form | SAP Service Layer connection | Credential fields, Probar conexión/Guardar/Deshabilitar |
| Configuración de Autenticación | Edit form, conditional | Choose tenant identity provider | Provider select revealing provider-specific fields |

**Flow:** Sidebar "Configuración" group → any of the 6 list/form screens directly; each list screen manages its create/edit/delete via modals rather than sub-navigation.

---

## Text Flow Diagram

```
Login ──(auth ok)──► Private Shell (sidebar + navbar)
  │
  ├─ Forgot Password ─► Reset Password ─► Login
  │
  ├─ Sidebar: Operaciones
  │     Solicitudes ──Ver──► Detalle Solicitud ──Cerrar Ticket
  │     Solicitudes ──Nuevo──► Nueva Solicitud ──guardar──► list
  │     Proveedores ──Editar/Ver──► Editar/Detalle Proveedor
  │     Proveedores ──Nuevo──► Nuevo Proveedor ──guardar──► list
  │     Áreas (all-in-page via modals)
  │
  ├─ Sidebar: Órdenes de Compra
  │     Solicitudes de compra ──Ver──► Detalle OC
  │     Solicitudes de compra ──Crear──► Crear OC ──guardar──► Detalle OC
  │     Mis órdenes de compra (filtered list)
  │     Revisión OC (admin) ──Ver──► Revisión Detalle ──Aprobar/Rechazar──► list
  │     Recepciones ──Ver──► Recepción Detalle (tabs)
  │
  ├─ Sidebar: Traslado mercancía
  │     Mis solicitudes ──Ver──► Detalle traslado
  │
  ├─ Sidebar: Inventario
  │     Conteos ──Ver detalle──► Lista conteo ──Ver escaneados──► Detalle conteo
  │     [Dashboard: URL-only]
  │
  ├─ Sidebar: Mermas
  │     Mermas ──Ver──► Detalle Merma
  │     Mermas ──Registrar──► Crear Merma ──Terminar──► list
  │
  └─ Sidebar: Configuración
        Usuarios / Tenants / Productos (list + modals)
        Branding / SAP / Auth-config (forms)

  Navbar "Perfil" ─► Perfil slide-over (not a route)
```

## Suggested project split (if one Stitch project per area is preferred over a single monolith)

1. **Auth** — Login, Forgot Password, Reset Password (3 screens)
2. **Operaciones** — Áreas, Solicitudes ×2, Proveedores ×4 (8 screens)
3. **Órdenes de Compra** — all 11 OC/traslado/recepción screens
4. **Inventario** — Dashboard, Conteos, Lista Conteo, Detalle Conteo (4 screens)
5. **Mermas** — 4 screens
6. **Configuración** — 6 screens

All six share the same design system (step 2 above) and the same Flow Prompt for shell/navigation context.
