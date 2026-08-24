## ADDED Requirements

### Requirement: Dashboard aggregate stats endpoint
The system SHALL expose a new `inventario-api` endpoint that returns, for a given tenant, aggregated inventory statistics: total stock value, low-stock item count, inventory counts grouped by branch, item distribution grouped by exhibition location (bodega/sala de ventas/en tránsito), and a monthly growth trend series.

#### Scenario: Requesting dashboard stats for a tenant
- **WHEN** an authenticated request is made to the dashboard-stats endpoint with a valid `tenantId`
- **THEN** the response includes `stockTotal`, `valorInventario`, `bajoStock`, `conteosPorLocal` (array grouped by branch), `exhibidos` (array grouped by location), and `crecimiento` (monthly time series)

#### Scenario: Tenant with no inventory data
- **WHEN** a tenant has no inventory records yet
- **THEN** the endpoint returns zero-valued/empty aggregates rather than an error

### Requirement: Low-stock threshold is configurable
The low-stock count SHALL be computed against a tenant-configurable threshold, falling back to a fixed system default when the tenant has no threshold configured.

#### Scenario: Tenant with a custom low-stock threshold
- **WHEN** a tenant has configured a custom low-stock threshold
- **THEN** the `bajoStock` count in the dashboard-stats response reflects that threshold

#### Scenario: Tenant without a configured threshold
- **WHEN** a tenant has no low-stock threshold configured
- **THEN** the `bajoStock` count uses the system default threshold

### Requirement: Stock valuation joins quantity with pricing
Stock value (`valorInventario`) SHALL be computed as the sum of on-hand quantity multiplied by current unit price, sourced from `services-api-maestra` pricing data.

#### Scenario: Computing total stock value
- **WHEN** the dashboard-stats endpoint computes `valorInventario`
- **THEN** it sums quantity × current unit price across all in-scope inventory items for the tenant
