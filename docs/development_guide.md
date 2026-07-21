# Development Guide — Comercial Castro

This guide provides instructions for setting up the local development environment for the Comercial Castro platform.

---

## Prerequisites

Ensure the following are installed:

- **Node.js 18.x or 20.x** (use `nvm` to manage versions)
- **npm 9+** or **yarn**
- **Angular CLI 16** — `npm install -g @angular/cli@16`
- **AWS CLI v2** — for interacting with AWS services
- **AWS SAM CLI** — for running Lambda functions locally
- **Docker** and **Docker Compose** — for local database and services
- **Git**
- **Ionic CLI** (for mobile apps) — `npm install -g @ionic/cli`

---

## Repository Structure

The monorepo is organized by module number under `06-ComercialCastro/`:

```
06-ComercialCastro/
├── 00-CC_Ingraestructura/    # CloudFormation base infra (VPC, RDS, Bastion)
├── 01-CC_Operaciones/        # Operaciones service + frontend + mobile
├── 02-CC_Inventario/         # Inventario service + mobile
├── 03-microFront/            # All MF web apps + design system + shell
│   └── repos/
│       ├── cc-library-front/
│       ├── cc-front-general/
│       ├── cc-auth-front/
│       ├── cc-mf-header/
│       ├── cc-mf-footer/
│       ├── cc-mf-aside-navbar/
│       ├── cc-opeaciones-front/
│       ├── cc-inventario-front/
│       ├── cc-oc-front/
│       ├── cc-config-front/
│       └── cc-mermas-front/
├── 07-CC-OC/                 # Órdenes de Compra service
├── 08-Recepcion/             # Recepción service + mobile
├── 09-TransferenciaMercaderia/ # TM service
├── 10-Mermas/                # Mermas service + mobile
└── ...
```

---

## 1. Local Database Setup

Start a local PostgreSQL instance using Docker Compose (available at the infrastructure repo or create a local compose file):

```yaml
# docker-compose.yml (local dev only)
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: cc_dev
      POSTGRES_PASSWORD: cc_dev_local
      POSTGRES_DB: cc_local
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker-compose up -d
```

---

## 2. Environment Configuration

Each backend service reads configuration from environment variables. Create a local `env.json` file in each service root for SAM CLI:

```json
{
  "Parameters": {
    "DB_HOST": "localhost",
    "DB_PORT": "5432",
    "DB_NAME": "cc_local",
    "DB_USER": "cc_dev",
    "DB_PASSWORD": "cc_dev_local",
    "STAGE": "local",
    "KEYCLOAK_URL": "http://localhost:8080",
    "CORS_ORIGIN": "http://localhost:9000"
  }
}
```

**Important:** Never commit `env.json` or `.env` files with credentials. Add them to `.gitignore`.

---

## 3. Backend Service Setup

For each backend service (e.g., `cc-inventario-service`):

```bash
cd 02-CC_Inventario/cc-inventario-service

# Install dependencies
npm install

# Build TypeScript
npm run build

# Run unit tests
npm test

# Start locally with SAM CLI
sam local start-api --env-vars env.json --port 3001
```

The service API will be available at `http://localhost:3001`.

---

## 4. Frontend Setup (MicroFront)

Start services in this order — each in a separate terminal:

```bash
# 1. Design System (required by all MFs)
cd 03-microFront/repos/cc-library-front
npm install && npm run dev                          # :8080

# 2. Root Config / Shell
cd 03-microFront/repos/cc-front-general
npm install && npm start                            # :9000

# 3. Layout MFs (always required)
cd 03-microFront/repos/cc-mf-header
npm install && npm run serve:single-spa:mf-cc-header     # :4201

cd 03-microFront/repos/cc-mf-footer
npm install && npm run serve:single-spa:mf-cc-footer     # :4202

cd 03-microFront/repos/cc-mf-aside-navbar
npm install && npm run serve:single-spa:mf-cc-aside-navbar  # :4203

cd 03-microFront/repos/cc-auth-front
npm install && npm run serve:single-spa:mf-cc-auth       # :4206

# 4. Feature MFs (only those you are working on)
cd 03-microFront/repos/cc-inventario-front
npm install && npm start                            # :4205

cd 03-microFront/repos/cc-opeaciones-front
npm install && npm start                            # :4204

cd 03-microFront/repos/cc-oc-front
npm install && npm start                            # :4207

cd 03-microFront/repos/cc-config-front
npm install && npm start                            # :4208

cd 03-microFront/repos/cc-mermas-front
npm install && npm start                            # :4210
```

Open: **http://localhost:9000**

### Keycloak (Auth)

For local development, Keycloak needs to be accessible. Options:

1. **Use the shared dev Keycloak** (EKS dev environment) — update `index.ejs` in `cc-front-general` to point to the dev Keycloak URL.
2. **Run Keycloak locally** with Docker:

```bash
docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:24.0 start-dev
```

Import the Comercial Castro realm configuration from `06-EKSCastro/`.

---

## 5. Mobile App Setup

For any mobile app (e.g., `cc-inventario-mobile`):

```bash
cd 02-CC_Inventario/cc-inventario-mobile

npm install

# Run in browser
ionic serve

# Run on iOS simulator
ionic capacitor run ios

# Run on Android emulator
ionic capacitor run android
```

Configure the API URL in the mobile app's environment file:
```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3001',  // local backend
  keycloakUrl: 'http://localhost:8080',
};
```

---

## 6. Running Tests

### Backend

```bash
cd <service-directory>

# Unit tests
npm test

# Unit tests with coverage report
npm run test:coverage

# Type check only
npm run typecheck   # or: npx tsc --noEmit
```

### Frontend (Angular)

```bash
cd 03-microFront/repos/<mf-repo>

# Unit tests (Jasmine/Karma)
ng test

# Lint
ng lint
```

---

## 7. SonarQube Analysis

Each repo contains a `sonar-project.properties` file. To run locally:

```bash
# Requires sonar-scanner installed and a running SonarQube instance
sonar-scanner \
  -Dsonar.projectKey=<project-key> \
  -Dsonar.sources=src \
  -Dsonar.host.url=http://localhost:9001 \
  -Dsonar.token=$SONAR_TOKEN
```

---

## 8. CI/CD (CodeBuild)

Each service has a `buildspec.yml` that defines the build pipeline:

```yaml
# buildspec.yml (typical structure)
version: 0.2
phases:
  install:
    commands:
      - npm ci
  build:
    commands:
      - npm run build
      - npm test
      - sonar-scanner ...
      - sam package ...
      - sam deploy ...
```

Deployments are triggered automatically on push to the configured branch (usually `main` or `develop`).

---

## 9. Common Issues

| Issue | Solution |
|-------|---------|
| MF fails to load — CORS error | Ensure `cc-library-front` is running on `:8080` |
| Keycloak redirect loop | Check that the Keycloak URL in `index.ejs` matches the running instance |
| Lambda can't reach DB locally | Use `sam local` with `--network host` or `--docker-network` to connect to Docker |
| Angular version mismatch | Use `nvm` to match the Node version listed in the MF's `.nvmrc` or `package.json` engines |
| `cc-config-front` build error | It uses Angular 17 — requires separate Angular CLI version or `--skip-confirmation` |

---

## 10. Port Reference

| Service | Port |
|---------|------|
| cc-library-front (Design System) | 8080 |
| cc-front-general (root-config) | 9000 |
| mf-cc-header | 4201 |
| mf-cc-footer | 4202 |
| mf-cc-aside-navbar | 4203 |
| mf-cc-operaciones | 4204 |
| mf-cc-inventario | 4205 |
| mf-cc-auth | 4206 |
| mf-cc-ordenes-compra | 4207 |
| mf-cc-configuracion | 4208 |
| mf-cc-mermas | 4210 |
| Local PostgreSQL | 5432 |
| Local Keycloak | 8080 |
| Backend services (SAM local) | 3001–30xx |
