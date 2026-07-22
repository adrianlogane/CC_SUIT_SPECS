## ADDED Requirements

### Requirement: Service worker enabled only in production builds
The system SHALL register the Angular Service Worker, configured via `ngsw-config.json`, only when running the production build configuration; it SHALL NOT register during local development.

#### Scenario: Service worker registers in production build
- **WHEN** `03-frontEnd` is built and served with the production configuration
- **THEN** the Angular Service Worker registers and `ngsw-config.json` governs its caching behavior

#### Scenario: Service worker does not register in development
- **WHEN** `03-frontEnd` is run locally via `npm start` (development configuration)
- **THEN** no service worker is registered, avoiding stale-cache interference during development
