## ADDED Requirements

### Requirement: Screens match their Stitch reference design
Every screen catalogued in `docs/stitch-screen-export.md` SHALL visually match the layout, component structure, and spacing of its corresponding screen in Stitch project `projects/11007884137226839416`, expressed using the app's existing brand-token classes (`brand-primary`/`brand-secondary`/`brand-accent`) rather than any hardcoded color value from Stitch's sample output.

#### Scenario: List screen matches Stitch table density and badge treatment
- **WHEN** a user views any list screen (e.g. `Solicitudes`, `Proveedores`, `Órdenes de Compra`)
- **THEN** the table columns, row density, and status-badge colors match the corresponding Stitch screen's table structure

#### Scenario: Form/modal screen matches Stitch field and button treatment
- **WHEN** a user opens any create/edit form or modal (e.g. `Nuevo Proveedor`, `usuario-form-modal`)
- **THEN** field grouping, grid layout, and button placement match the corresponding Stitch screen

#### Scenario: Colors remain tenant-configurable after alignment
- **WHEN** a tenant has custom branding colors configured via `config/theming`
- **THEN** all Stitch-aligned screens render using those tenant colors, not Stitch's static sample hex values

### Requirement: Reusable stat-card and chart-container components
The system SHALL provide a shared `app-stat-card` component (value, label, trend delta) and a shared chart-container wrapper around the existing `app-apex-chart`, used by any screen presenting KPI/dashboard-style data.

#### Scenario: Stat card renders value, label, and trend
- **WHEN** a stat card is rendered with a value, label, and a positive or negative trend delta
- **THEN** the trend delta is visually distinguished (e.g. color/icon) based on its sign

### Requirement: Inventario Dashboard is reachable from navigation
The Inventario Dashboard screen (`/private/inventario/dashboard`) SHALL have a corresponding link in the sidebar's Inventario group.

#### Scenario: User navigates to the dashboard from the sidebar
- **WHEN** a user with access to the Inventario module clicks the dashboard link in the sidebar
- **THEN** the app navigates to `/private/inventario/dashboard` and renders the dashboard screen
