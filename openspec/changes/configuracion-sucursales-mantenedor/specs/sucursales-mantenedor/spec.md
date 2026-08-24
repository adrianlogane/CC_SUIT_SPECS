## ADDED Requirements

### Requirement: List sucursales for maintenance
The system SHALL provide a way to list all sucursales regardless of their `activo` status, distinct from the existing active-only sucursal listing used by Solicitudes/Traslado/Usuarios pickers, so that inactive sucursales remain visible and reactivatable from the maintainer screen.

#### Scenario: Maintainer screen shows both active and inactive sucursales
- **WHEN** a tenant admin opens the Mantenedor de Sucursales screen
- **THEN** the system displays every sucursal for the tenant, including those with `activo = false`, each showing its current Activo/Inactivo status

#### Scenario: Existing active-only pickers are unaffected
- **WHEN** Solicitudes, Traslado de Mercancía, or Usuarios request the sucursal list for a picker/dropdown
- **THEN** the system returns only sucursales with `activo = true`, exactly as before this change

### Requirement: Create sucursal
The system SHALL allow a tenant admin to create a new sucursal with a name (required) and optional address, code, and salesman code fields.

#### Scenario: Successful creation
- **WHEN** a tenant admin submits the "Nueva Sucursal" form with a valid nombre
- **THEN** the system creates the sucursal record with `activo = true` by default and it appears in the maintainer list

#### Scenario: Missing required field
- **WHEN** a tenant admin submits the creation form without a nombre
- **THEN** the system rejects the request and the form displays a validation error, no record is created

### Requirement: Edit sucursal
The system SHALL allow a tenant admin to edit an existing sucursal's name, address, code, and salesman code fields without changing its `activo` status through this operation.

#### Scenario: Successful edit
- **WHEN** a tenant admin edits a sucursal's nombre or direccion and saves
- **THEN** the system updates the sucursal record with the new values, and its `activo` status remains unchanged

### Requirement: Activate or deactivate sucursal
The system SHALL allow a tenant admin to toggle a sucursal's `activo` status independently of editing its other fields, via a confirmation step.

#### Scenario: Deactivate an active sucursal
- **WHEN** a tenant admin confirms deactivation of a sucursal currently marked Activo
- **THEN** the system sets the sucursal's `activo` to `false`, it now displays as Inactivo in the maintainer list, and it no longer appears in the active-only pickers used by Solicitudes/Traslado/Usuarios

#### Scenario: Reactivate an inactive sucursal
- **WHEN** a tenant admin confirms activation of a sucursal currently marked Inactivo
- **THEN** the system sets the sucursal's `activo` to `true`, it now displays as Activo in the maintainer list, and it reappears in the active-only pickers

### Requirement: Sucursales maintainer navigation
The system SHALL expose the Mantenedor de Sucursales screen under the Configuración section of the application's side navigation, gated to the same roles as its sibling Configuración maintainer screens.

#### Scenario: Admin sees the sucursales link under Configuración
- **WHEN** a user with role `admin` or `product_manager` views the side navigation
- **THEN** a "Mantenedor de Sucursales" link is visible within the Configuración section, alongside Usuarios, Tenant Users, Productos, Branding, SAP Integration, and Auth Config

#### Scenario: Unauthorized role does not see the sucursales link
- **WHEN** a user without `admin` or `product_manager` role views the side navigation
- **THEN** the "Mantenedor de Sucursales" link is not present, and direct navigation to its route is blocked by the role guard
