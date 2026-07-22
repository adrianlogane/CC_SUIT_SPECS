## ADDED Requirements

### Requirement: Shared layout component
The system SHALL provide one `LayoutComponent` (sidebar + navbar) used across all private routes, replacing the separate `mf-cc-header`, `mf-cc-footer`, and `mf-cc-aside-navbar` micro-frontends.

#### Scenario: Layout wraps private content
- **WHEN** any private route is activated
- **THEN** `LayoutComponent` renders the sidebar and navbar around the routed component without requiring a separate MF to be loaded

### Requirement: Authentication interceptor with token refresh
The system SHALL provide an `authInterceptor` that attaches `Authorization: Bearer <access_token>` to every outgoing HTTP request, and on a 401 response calls the refresh endpoint and retries the original request with the new token.

#### Scenario: Bearer token attached to outgoing request
- **WHEN** an HTTP request is made to a backend API
- **THEN** the request includes an `Authorization: Bearer <access_token>` header sourced from local storage

#### Scenario: Expired token is refreshed and request retried
- **WHEN** a backend API responds with HTTP 401
- **THEN** the interceptor calls `POST /refresh`, stores the new access token, and retries the original request once with the refreshed token

### Requirement: Tailwind CSS via embedded configuration
The system SHALL define design tokens (colors, fonts, spacing) inside a `<script>` block in `src/index.html`, with no standalone `tailwind.config.js` file, preserving brand tokens: primary `#1b4ddb`, accent `#4bd6fd`, fonts Manrope/Inter/Hanken Grotesk, and Material Symbols icons.

#### Scenario: Brand color is available as a Tailwind utility
- **WHEN** a component uses a Tailwind utility class referencing the brand primary color
- **THEN** the rendered element uses `#1b4ddb` sourced from the embedded token configuration in `index.html`

### Requirement: Shared ApexCharts wrapper
The system SHALL provide a single `ApexChartComponent` (`src/app/shared/apex-chart/`) that lazy-loads ApexCharts and is the only integration point used by feature components to render charts.

#### Scenario: Chart is rendered via the shared wrapper
- **WHEN** a feature component needs to display a chart
- **THEN** it uses `<app-apex-chart [options]="chartOptions" />` instead of importing the ApexCharts library directly

#### Scenario: ApexCharts is not loaded until a chart is used
- **WHEN** the application loads a route that does not render any chart
- **THEN** the ApexCharts library bundle is not fetched

### Requirement: Profile panel as an overlay, not a route
The system SHALL provide a `PerfilPanelComponent` slide-over overlay for user profile editing, rendered inside `LayoutComponent` and toggled via signal/event rather than routing.

#### Scenario: Profile panel opens without navigation
- **WHEN** a user triggers the profile action from the layout
- **THEN** the profile slide-over opens as an overlay and the current route/URL does not change
