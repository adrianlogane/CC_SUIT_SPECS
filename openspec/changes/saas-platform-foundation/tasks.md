## 0. Feature Branch Setup

- [ ] 0.1 Create and switch to feature branch `feature/saas-platform-foundation` in `cc_maestra` repo
- [ ] 0.2 Create and switch to feature branch `feature/saas-platform-foundation` in `cc-auth-service` repo (new repo — scaffold from Serverless Framework template)
- [ ] 0.3 Create and switch to feature branch `feature/saas-platform-foundation` in `cc-config-front` repo
- [ ] 0.4 Create and switch to feature branch `feature/saas-platform-foundation` in `cc-front-general` (root-config) repo
- [ ] 0.5 Create and switch to feature branch `feature/saas-platform-foundation` in `cc-library-front` repo

## 1. Database Schema — Tenant Config and Users

- [ ] 1.1 Create Liquibase migration: `tenant_config` table with columns `tenant_id`, `sap_enabled`, `sap_url`, `sap_company_db`, `sap_username`, `sap_password_enc`, `auth_provider`, `keycloak_url`, `keycloak_realm`, `keycloak_client_id`, `google_client_id`, `logo_url`, `color_primary`, `color_secondary`, `color_accent`, `features` (JSON), `created_at`, `updated_at`
- [ ] 1.2 Create Liquibase migration: `users` table with columns `id`, `tenant_id`, `email` (unique per tenant), `name`, `password_hash`, `role`, `active`, `failed_attempts`, `locked_until`, `created_at`, `updated_at`
- [ ] 1.3 Create Liquibase migration: `products` table with columns `id`, `tenant_id`, `code` (unique per tenant), `name`, `description`, `unit`, `category`, `price`, `active`, `sap_item_code`, `sap_sync_status` (enum: synced/pending/error), `sap_sync_error`, `created_at`, `updated_at`
- [ ] 1.4 Create Sequelize models for `TenantConfig`, `User`, and `Product` in `cc_maestra` layers/database
- [ ] 1.5 Run migrations locally and verify schema is created correctly

## 2. Tenant Config API (cc_maestra)

- [ ] 2.1 Implement `GET /config/theming?tenant=<id>` Lambda — returns resolved theming (logo, colors) with fallback to platform defaults
- [ ] 2.2 Implement `PUT /config/theming` Lambda — updates logo URL and colors in `tenant_config` (requires admin role)
- [ ] 2.3 Implement `GET /config/auth?tenant=<id>` Lambda — returns auth provider and public params (no secrets)
- [ ] 2.4 Implement `PUT /config/auth` Lambda — updates auth provider and provider-specific public params (requires admin role)
- [ ] 2.5 Implement `GET /config/sap` Lambda — returns SAP enabled status and non-sensitive SAP metadata (requires admin role)
- [ ] 2.6 Implement `PUT /config/sap` Lambda — saves encrypted SAP B1 params, sets `sap_enabled`; encrypts password with KMS before storing (requires admin role)
- [ ] 2.7 Implement `POST /config/sap/test` Lambda — tests SAP Service Layer connectivity with provided params without saving (requires admin role)
- [ ] 2.8 Implement `DELETE /config/sap` Lambda — sets `sap_enabled = false` and clears SAP params (requires admin role)
- [ ] 2.9 Add `serverless.yml` function definitions and IAM roles for all new config endpoints
- [ ] 2.10 Add S3 logo upload endpoint `POST /config/theming/logo` — accepts image file (PNG/SVG ≤ 1 MB), stores under tenant prefix, returns URL

## 3. Product Master API (cc_maestra)

- [ ] 3.1 Implement `GET /products` Lambda — paginated product list with filters (name, category, active, sap_sync_status) and sorting; scoped to tenant
- [ ] 3.2 Implement `POST /products` Lambda — create product; validates required fields (code, name, unit); enforces code uniqueness per tenant; sends to SAP if `sap_enabled`
- [ ] 3.3 Implement `PUT /products/{code}` Lambda — update product fields; sends update to SAP if `sap_enabled`
- [ ] 3.4 Implement `DELETE /products/{code}` Lambda — soft delete (sets `active = false`); does not delete from SAP
- [ ] 3.5 Implement `POST /products/sync-sap` Lambda — batch re-sync all products with `sap_sync_status = pending | error` to SAP B1
- [ ] 3.6 Add product list, create, update, delete endpoints to `serverless.yml` with JWT authorizer

## 4. SAP Optional Connector — Backend Services

- [ ] 4.1 Create shared utility `getTenantConfig(tenantId)` in `cc_maestra` utils layer — fetches and caches (5 min in-memory) tenant config
- [ ] 4.2 Refactor `cc-recepcion-mercancia-service`: wrap all SAP calls with `if (tenantConfig.sap.enabled)` guard using `getTenantConfig`
- [ ] 4.3 Refactor `cc-oc-services`: wrap SAP integration calls with SAP enabled guard
- [ ] 4.4 Refactor `cc_maestra` existing SAP calls: wrap with SAP enabled guard
- [ ] 4.5 Refactor `cc-mermas-services`: wrap SAP calls with SAP enabled guard
- [ ] 4.6 For each refactored service: add `sap_status` field update on records (synced/pending/error) when SAP call succeeds or fails
- [ ] 4.7 Write unit tests for SAP guard logic in each refactored service (test: SAP disabled → no SAP call; SAP enabled + success → status synced; SAP enabled + failure → status error, local preserved)

## 5. cc-auth-service (New Service)

- [ ] 5.1 Scaffold `cc-auth-service` as a new Serverless Framework project (Node.js 20.x, TypeScript)
- [ ] 5.2 Configure `serverless.yml` with VPC, API Gateway, and Secrets Manager access
- [ ] 5.3 Implement `POST /auth/google` — receives Google `id_token`, validates with Google JWKS, issues custom RS256 JWT; returns `{ token, refreshToken }`
- [ ] 5.4 Implement `POST /auth/login` — validates username/password against `users` table (bcrypt), handles failed attempts counter and account lockout (5 attempts / 15 min), issues custom JWT
- [ ] 5.5 Implement `POST /auth/refresh` — validates refresh token, issues new JWT without re-authentication
- [ ] 5.6 Implement `GET /auth/keycloak-config` — returns Keycloak params from tenant config (public, no auth)
- [ ] 5.7 Implement password reset flow: `POST /auth/forgot-password` (sends email link) and `POST /auth/reset-password` (validates token, updates hash)
- [ ] 5.8 Implement user invitation: `POST /users` (admin only) — creates user, sends setup email with time-limited link
- [ ] 5.9 Store RS256 private key per tenant in AWS Secrets Manager; `cc-auth-service` reads it at startup and caches (warm Lambda)
- [ ] 5.10 Write unit tests for: login success/failure/lockout, Google token validation, JWT issuance, refresh flow

## 6. Unified Lambda Authorizer

- [ ] 6.1 Refactor existing Lambda Authorizer to read `iss` claim from JWT before selecting validation strategy
- [ ] 6.2 Implement Google JWKS validation strategy (`iss = accounts.google.com`) — fetch from `https://www.googleapis.com/oauth2/v3/certs`
- [ ] 6.3 Implement Keycloak JWKS validation strategy (`iss` matches tenant Keycloak realm URL) — fetch from tenant's Keycloak JWKS endpoint
- [ ] 6.4 Implement custom JWT validation strategy (`iss` matches platform domain) — fetch public key from Secrets Manager
- [ ] 6.5 Implement JWKS in-memory cache with TTL 5 min and stale-while-revalidate fallback
- [ ] 6.6 Inject `tenantId`, `userId`, `authProvider` into API Gateway authorizer context after successful validation
- [ ] 6.7 Write unit tests: valid Keycloak token, valid Google token, valid custom token, expired token (any), tampered signature, unknown issuer
- [ ] 6.8 Verify backward compatibility: existing Comercial Castro Keycloak tokens validate without changes

## 7. Multi-Tenant Theming — Frontend

- [ ] 7.1 Update `cc-library-front` to expose design tokens as CSS custom properties: `--color-primary`, `--color-secondary`, `--color-accent`, `--logo-url`; replace all hardcoded color usages with `var(--color-*)` equivalents
- [ ] 7.2 Update `cc-front-general` (root-config) bootstrap: call `GET /config/theming` before registering MFs; apply response as CSS custom properties on `:root`
- [ ] 7.3 Add 3-second timeout and fallback to platform defaults if theming API is unavailable
- [ ] 7.4 Update header MF (`cc-mf-header`) to use `var(--logo-url)` for logo image source with fallback to local default asset
- [ ] 7.5 Write unit test for root-config theming loader: success path, timeout fallback, error fallback

## 8. Flexible Auth — Frontend

- [ ] 8.1 Update login page (auth MF `cc-auth-front`) to call `GET /config/auth` on init and render the correct login UI: Google sign-in button, username/password form, or Keycloak redirect
- [ ] 8.2 Implement Google sign-in button flow: load Google Identity Services script, handle `id_token` callback, POST to `cc-auth-service /auth/google`, store returned JWT
- [ ] 8.3 Implement username/password login form: POST to `cc-auth-service /auth/login`, handle 401 and 429 (locked) responses with user-friendly messages
- [ ] 8.4 Implement JWT refresh: if API returns 401, attempt `POST /auth/refresh` once before redirecting to login
- [ ] 8.5 Update `JwtInterceptor` (and equivalents in mobile apps) to attach token from local storage regardless of provider origin
- [ ] 8.6 Add forgotten password flow: link on login form → email field form → confirmation message (delegates to `cc-auth-service`)

## 9. Tenant Admin Panel (cc-config-front)

- [ ] 9.1 Add "Branding" section: color pickers for primary/secondary/accent, logo upload button, live preview panel; Save calls `PUT /config/theming` and `POST /config/theming/logo`
- [ ] 9.2 Add "Authentication" section: provider selector (Keycloak / Google / Username & Password), provider-specific config fields; Save calls `PUT /config/auth`
- [ ] 9.3 Add "SAP B1 Integration" section: enable/disable toggle, connection fields (URL, company DB, user, password), "Test Connection" button, status widget (last sync, error count); Save calls `PUT /config/sap`
- [ ] 9.4 Add "Products" section (product maintainer): paginated list with search/filter, create/edit form, soft-delete action; calls product API endpoints from cc_maestra
- [ ] 9.5 Add "Users" section (visible when auth provider = custom): paginated user list, create user form, deactivate action; calls user management endpoints from cc-auth-service
- [ ] 9.6 Apply route guards: all admin panel sections require `admin` or `product_manager` role

## 10. Frontend Architecture Improvements

- [ ] 10.1 Remove duplicate `#/private/mermas` route from `cc-front-general/src/microfrontend-layout.html`
- [ ] 10.2 Configure root-config to preload layout MFs (header, aside-navbar, footer) before route activation
- [ ] 10.3 Evaluate Module Federation for `cc-inventario-front` pilot: update `webpack.config.js`, declare shared singletons (`zone.js`, `@angular/core`, `@angular/common`, `@angular/router`), test alongside SystemJS-based MFs
- [ ] 10.4 Implement external import map support: uncomment `<script type="systemjs-importmap" src="/importmap.json">` in `index.ejs` for production builds; create `importmap.qa.json` and `importmap.prod.json` templates
- [ ] 10.5 Write ADR document `suitspects/docs/adr-frontend-architecture.md` covering micro-frontend vs. single Angular app analysis with recommendation

## 11. Unit Tests and Database Verification

- [ ] 11.1 Write unit tests for all new cc_maestra endpoints (config theming, config auth, config SAP, products CRUD)
- [ ] 11.2 Write unit tests for cc-auth-service (login, Google auth, refresh, password reset, user management)
- [ ] 11.3 Run full unit test suite for cc_maestra and verify no regressions
- [ ] 11.4 Run full unit test suite for cc-auth-service
- [ ] 11.5 Verify database state: run migrations on local DB, confirm all tables created with correct schema and indexes
- [ ] 11.6 Create unit test verification report in `specs/saas-platform-foundation/reports/`

## 12. Manual Endpoint Testing

- [ ] 12.1 Test `GET /config/theming` with valid tenant, unknown tenant, and missing config (verify defaults returned)
- [ ] 12.2 Test `PUT /config/theming` with valid colors + logo URL; verify persistence in DB
- [ ] 12.3 Test `PUT /config/sap` with valid SAP params; test `POST /config/sap/test` with reachable and unreachable SAP host
- [ ] 12.4 Test `GET /config/auth` for each provider type (keycloak/google/custom)
- [ ] 12.5 Test product CRUD: create with and without SAP, update, soft delete, filter/pagination, sync-sap batch
- [ ] 12.6 Test `POST /auth/login`: valid credentials, invalid credentials, lockout after 5 failed attempts, unlock after 15 min
- [ ] 12.7 Test `POST /auth/google`: valid Google id_token (use test account), invalid/expired token
- [ ] 12.8 Test `POST /auth/refresh`: valid refresh token, expired refresh token
- [ ] 12.9 Test Lambda Authorizer: Keycloak token, Google token, custom token, expired token, tampered token
- [ ] 12.10 Test theming load in browser: verify CSS custom properties applied to `:root` before any MF mounts

## 13. E2E Testing

- [ ] 13.1 E2E test: tenant admin changes primary color and logo → reload page → new colors and logo visible in header
- [ ] 13.2 E2E test: admin panel login with username/password (custom auth) → full app accessible
- [ ] 13.3 E2E test: admin panel login with Google → full app accessible
- [ ] 13.4 E2E test: create product (SAP disabled) → product appears in list with status `pending` SAP
- [ ] 13.5 E2E test: configure SAP B1 params → run batch sync → product status changes to `synced`
- [ ] 13.6 E2E test: navigate through all modules — verify no duplicate mermas route error in console

## 14. Documentation Update

- [ ] 14.1 Update `suitspects/docs/backend-standards.md`: add SAP optional connector pattern, tenant config caching, multi-provider JWT validation
- [ ] 14.2 Update `suitspects/docs/frontend-standards.md`: add dynamic theming pattern (CSS custom properties), auth provider detection, Module Federation notes
- [ ] 14.3 Update `suitspects/CLAUDE_base.md` and `suitspects/CLAUDE_review.md` to reflect new cc-auth-service and updated architecture
- [ ] 14.4 Create `suitspects/docs/adr-frontend-architecture.md` (if not already done in 10.5)
- [ ] 14.5 Update individual repo README/CLAUDE.md for cc_maestra, cc-auth-service, cc-config-front, cc-front-general with new commands and module descriptions
