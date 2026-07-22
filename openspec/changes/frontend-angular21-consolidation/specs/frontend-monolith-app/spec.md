## ADDED Requirements

### Requirement: Single consolidated Angular application
The system SHALL provide one Angular 21 application (repo `03-frontEnd`) that hosts all screens currently split across the micro-frontends (`mf-cc-header`, `mf-cc-footer`, `mf-cc-aside-navbar`, `mf-cc-auth`, `cc-opeaciones-front`, `cc-inventario-front`, `cc-oc-front`, `cc-config-front`, `cc-mermas-front`), built with standalone components and signals, with no NgModules.

#### Scenario: Application boots without single-spa/SystemJS
- **WHEN** `03-frontEnd` is started (`npm start`)
- **THEN** the application loads and renders without any single-spa root-config, SystemJS import map, or cross-MF bootstrap step

#### Scenario: Components are standalone
- **WHEN** a new component is added to the codebase
- **THEN** it declares `standalone: true` and imports its own dependencies directly, with no NgModule declaration required

### Requirement: Navigation parity with the current micro-frontend layout
The system SHALL preserve the existing route structure and layout (sidebar + navbar via `LayoutComponent`, `/private/*` route tree) exactly as it exists in the current single-spa shell.

#### Scenario: Existing route is reachable at the same path
- **WHEN** a user navigates to a route that existed in the pre-migration micro-frontend shell (e.g. a private module route)
- **THEN** the same route path resolves in `03-frontEnd` and renders the equivalent screen

#### Scenario: Layout renders on every private route
- **WHEN** a user is on any route under `/private/*`
- **THEN** the sidebar and navbar (`LayoutComponent`) render around the routed content, matching current behavior

### Requirement: Dependency injection via inject()
The system SHALL use the `inject()` function for dependency injection in all components and services, not constructor injection.

#### Scenario: Service is injected in a component
- **WHEN** a component needs a service or the Router
- **THEN** it obtains the dependency via `private readonly dep = inject(Dependency)` rather than a constructor parameter

### Requirement: TypeScript strict mode
The system SHALL enforce TypeScript strict mode (`strict`, `noImplicitAny`, `noImplicitReturns`) across the entire `03-frontEnd` codebase.

#### Scenario: Build fails on implicit any
- **WHEN** code is committed that would produce an implicit `any` type or a function with a missing return in some code path
- **THEN** the TypeScript compiler reports an error and the build fails

### Requirement: Role-based route guards
The system SHALL gate private routes by role using route guards that resolve the current user's roles dynamically from the JWT/API rather than a hardcoded frontend list, matching the access rules of the current shell (e.g. `/usuarios` for `admin`, `/administracion-sistema` for `super_admin`). Baseline roles are `admin`, `usuario`, and `super_admin`; additional roles defined in the database SHALL be gateable without a frontend code change.

#### Scenario: Unauthorized role is blocked from a gated route
- **WHEN** a user without the `super_admin` role navigates to `/administracion-sistema`
- **THEN** the guard denies access and the user is redirected away from that route

#### Scenario: Authorized role reaches a gated route
- **WHEN** a user with the `admin` role navigates to `/usuarios`
- **THEN** the guard allows access and the route renders

#### Scenario: Newly added database role is honored without a frontend deploy
- **WHEN** a route is configured to require a role that exists in the database but did not exist at the time the frontend was built
- **THEN** the guard evaluates that role correctly using the role data returned by the API, with no code change required to recognize the new role
