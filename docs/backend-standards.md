---
description: Backend development standards, best practices, and conventions for CC Suite serverless services — AWS Lambda (Node.js), CloudFormation/SAM, API Gateway, RDS, and integration patterns.
globs: ["**/*.js", "**/*.ts", "**/template.yml", "**/buildspec.yml", "**/build.sh"]
alwaysApply: true
---

# Backend Standards — CC Suite

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Lambda Function Patterns](#lambda-function-patterns)
- [API Design Standards](#api-design-standards)
- [Database Patterns](#database-patterns)
- [Auth & Authorization](#auth--authorization)
- [Multi-Tenant SaaS Patterns](#multi-tenant-saas-patterns)
- [Error Handling](#error-handling)
- [Logging Standards](#logging-standards)
- [Testing Standards](#testing-standards)
- [Security Best Practices](#security-best-practices)
- [Infrastructure & Deploy](#infrastructure--deploy)
- [Development Workflow](#development-workflow)

---

## Overview

The CC Suite backend is a **serverless architecture** composed of independent AWS Lambda services, each responsible for a specific business domain. Services communicate via API Gateway (REST) or Lambda URLs, and integrate with SAP through WSO2 Micro Integrator.

---

## Technology Stack

### Runtime & Language
- **Node.js 18.x / 20.x** — Lambda runtime
- **TypeScript** — required for all new services (strict mode)
- **JavaScript (CommonJS)** — legacy services; migrate incrementally

### Infrastructure
- **AWS Lambda** — compute
- **Amazon API Gateway** — HTTP routing and throttling
- **AWS CloudFormation / SAM** — infrastructure as code
- **Amazon RDS (PostgreSQL)** — relational database (inside VPC)
- **Amazon S3** — static assets and file storage
- **AWS Secrets Manager / Parameter Store** — credentials and config

### Integration
- **WSO2 Micro Integrator** — ESB, SAP integration
- **cc_maestra** — master data proxy (products, warehouses, suppliers from SAP)
- **Keycloak** — OIDC identity provider; JWT validated by a Lambda Authorizer

### Quality & CI/CD
- **SonarQube** — static analysis (`sonar-scanner` in each repo)
- **AWS CodeBuild** — CI/CD pipeline (`buildspec.yml` per repo)

---

## Project Structure

Each backend service follows this layout:

```
cc-<module>-services/
├── src/
│   ├── handlers/          # Lambda handler functions (one file per endpoint group)
│   ├── services/          # Business logic
│   ├── repositories/      # Database access (query functions)
│   ├── models/            # TypeScript interfaces and types
│   ├── middleware/        # Shared middleware (auth, validation, logging)
│   └── utils/             # Pure utility functions
├── tests/
│   ├── unit/              # Unit tests (Jest)
│   └── integration/       # Integration tests against real DB (opt-in)
├── template.yml           # SAM / CloudFormation template
├── buildspec.yml          # CodeBuild pipeline definition
├── build.sh               # Local build script
├── tsconfig.json
└── package.json
```

---

## Lambda Function Patterns

### Handler Structure

Every Lambda handler must follow this structure:

```typescript
import { APIGatewayProxyEvent, APIGatewayProxyResult } from 'aws-lambda';
import { ProductService } from '../services/product.service';
import { parseBody, buildResponse, buildErrorResponse } from '../utils/http';
import { logger } from '../utils/logger';

const productService = new ProductService();

export const handler = async (
  event: APIGatewayProxyEvent
): Promise<APIGatewayProxyResult> => {
  try {
    logger.info('getProducts invoked', { queryStringParameters: event.queryStringParameters });
    const warehouseId = event.queryStringParameters?.warehouseId;
    const products = await productService.getByWarehouse(warehouseId);
    return buildResponse(200, { data: products });
  } catch (error) {
    logger.error('getProducts failed', { error });
    return buildErrorResponse(error);
  }
};
```

### Response Helpers

Centralize HTTP response building to ensure consistent format across all handlers:

```typescript
// utils/http.ts
export const buildResponse = (statusCode: number, body: unknown): APIGatewayProxyResult => ({
  statusCode,
  headers: {
    'Content-Type': 'application/json',
    'Access-Control-Allow-Origin': process.env.CORS_ORIGIN ?? '*',
  },
  body: JSON.stringify(body),
});

export const buildErrorResponse = (error: unknown): APIGatewayProxyResult => {
  if (error instanceof ValidationError) return buildResponse(400, { message: error.message, code: 'VALIDATION_ERROR' });
  if (error instanceof NotFoundError) return buildResponse(404, { message: error.message, code: 'NOT_FOUND' });
  return buildResponse(500, { message: 'Internal server error', code: 'INTERNAL_ERROR' });
};
```

### Warm-up / Connection Reuse

Initialize database connections and external clients **outside** the handler function so they are reused across invocations in the same container:

```typescript
// repositories/db.ts — initialized once per container
import { Pool } from 'pg';

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  ssl: { rejectUnauthorized: false },
  max: 5, // keep pool small for Lambda
});
```

---

## API Design Standards

### REST Conventions

- Use **plural nouns** for resource collections: `/products`, `/orders`, `/warehouses`
- Use **path parameters** for single resource: `/products/{productId}`
- Use **query parameters** for filtering and pagination: `?warehouseId=WH01&page=1&limit=20`
- **HTTP methods**: GET (read), POST (create), PUT (full update), PATCH (partial update), DELETE

### Standard Response Envelope

All successful responses use:
```json
{
  "data": { ... },
  "message": "Operation completed successfully"
}
```

All error responses use:
```json
{
  "message": "Human-readable error description",
  "code": "ERROR_CODE"
}
```

### Pagination

```json
{
  "data": [ ... ],
  "pagination": {
    "total": 200,
    "page": 1,
    "limit": 20,
    "totalPages": 10
  }
}
```

### HTTP Status Codes

| Scenario | Code |
|----------|------|
| Success (GET/PUT/PATCH) | 200 |
| Created (POST) | 201 |
| Bad request / validation | 400 |
| Unauthorized (no/invalid token) | 401 |
| Forbidden (valid token, no permission) | 403 |
| Not found | 404 |
| Server error | 500 |

---

## Database Patterns

### Repository Pattern

All SQL is isolated in repository files — never write queries in handlers or service classes:

```typescript
// repositories/product.repository.ts
import { pool } from './db';
import { Product } from '../models/product.model';

export class ProductRepository {
  async findByWarehouse(warehouseId: string): Promise<Product[]> {
    const result = await pool.query<Product>(
      `SELECT id, sku, name, stock, warehouse_id
       FROM products
       WHERE warehouse_id = $1 AND active = true
       ORDER BY name`,
      [warehouseId]
    );
    return result.rows;
  }

  async updateStock(productId: string, quantity: number): Promise<void> {
    await pool.query(
      `UPDATE products SET stock = $1, updated_at = NOW() WHERE id = $2`,
      [quantity, productId]
    );
  }
}
```

### Transactions

Use explicit transactions for multi-step operations:

```typescript
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE inventory SET quantity = $1 WHERE id = $2', [newQty, itemId]);
  await client.query('INSERT INTO inventory_log (...) VALUES (...)', [...]);
  await client.query('COMMIT');
} catch (error) {
  await client.query('ROLLBACK');
  throw error;
} finally {
  client.release();
}
```

### Secrets

**Never** hardcode database credentials. Read from environment variables injected by CloudFormation via Secrets Manager:

```yaml
# template.yml
Environment:
  Variables:
    DB_HOST: !Sub '{{resolve:ssm:/cc/${Stage}/db/host}}'
    DB_PASSWORD: !Sub '{{resolve:secretsmanager:/cc/${Stage}/db:SecretString:password}}'
```

---

## Auth & Authorization

- The **JWT Authorizer Lambda** validates Keycloak-issued tokens on every protected route
- Handlers receive the decoded user context via `event.requestContext.authorizer`
- **Never** re-validate the JWT inside a handler — trust the authorizer
- Extract user info from the authorizer context:

```typescript
const userId = event.requestContext.authorizer?.userId as string;
const roles = (event.requestContext.authorizer?.roles as string ?? '').split(',');
```

- Role-based access checks in the service layer, not in the handler:

```typescript
export class InventoryService {
  authorizeRead(roles: string[]): void {
    if (!roles.some(r => ['admin', 'inventory-viewer', 'inventory-editor'].includes(r))) {
      throw new ForbiddenError('Insufficient permissions to read inventory');
    }
  }
}
```

---

## Multi-Tenant SaaS Patterns

Introduced by the `saas-platform-foundation` change to turn the platform from a single-tenant (Comercial Castro-only) system into a multi-tenant SaaS product. These patterns apply whenever a service needs tenant-scoped configuration, optional SAP B1 integration, or must accept tokens issued by more than one identity provider.

### SAP B1 — optional per-tenant connector

SAP integration is a **feature flag per tenant**, not a hardcoded assumption. Every service that calls SAP must:

1. Resolve the tenant's config (see "Tenant config caching" below) before attempting any SAP call.
2. Guard the call: `if (tenantConfig.sapEnabled) { /* call SAP */ } else { /* skip, complete the operation locally */ }`.
3. Never let a SAP failure block the local business operation — on SAP error, preserve the local record and set a `sap_sync_status`/equivalent field to `error` (or the repo's existing local status-field convention), not fail the whole request.

```typescript
// pattern: guard + local-first, SAP-optional
const tenantConfig = await getTenantConfig(tenantId);

const product = await productRepo.create(input); // always succeeds locally first

if (tenantConfig.sapEnabled) {
  try {
    const { sapItemCode } = await syncProductToSap(tenantConfig, product);
    await productRepo.update(product.id, { sapItemCode, sapSyncStatus: 'synced' });
  } catch (err) {
    await productRepo.update(product.id, { sapSyncStatus: 'error', sapSyncError: err.message });
    // do NOT rethrow — the local create already succeeded
  }
}
```

SAP connection credentials (URL, company DB, username, password) are stored per-tenant in `tenant_config`, with the password encrypted via AWS KMS before storage (`encryptValue`/`decryptValue`, never store or log plaintext). A tenant admin can test connectivity (`POST /config/sap/test`) without persisting anything — that endpoint has no DB write path at all.

### Tenant config caching

Every Lambda that needs tenant config (SAP settings, auth provider, theming) resolves it via a `getTenantConfig(tenantId)` helper with an in-memory cache, TTL 5 minutes, scoped to the warm Lambda container (not shared across containers — this is a simple `Map`, not a distributed cache):

```typescript
const cache = new Map<string, { value: any; expiresAt: number }>();
const CACHE_TTL_MS = 5 * 60 * 1000;

export async function getTenantConfig(tenantId: string, dbConfig: any) {
  const cached = cache.get(tenantId);
  if (cached && cached.expiresAt > Date.now()) return cached.value;

  const serviceModel = new ServiceModel(dbConfig);
  const tenantConfigModel = new TenantConfig(serviceModel);
  let config;
  try {
    config = await tenantConfigModel.getByTenantId(tenantId);
  } finally {
    await serviceModel.closeDb(); // always close, even on error
  }

  cache.set(tenantId, { value: config, expiresAt: Date.now() + CACHE_TTL_MS });
  return config;
}
```

**Services external to the tenant config's owning service** (i.e. not `cc_maestra` itself) that need real SAP credentials resolve `tenant_config` via a **direct, read-only DB connection** to `cc_maestra`'s database rather than an HTTP call — there is no internal service-to-service API for this. Each such repo has its own local copy of this caching helper (there is no shared runtime layer across repos in this codebase — `utils`/`database` "layers" are duplicated per-repo, not published packages).

### Multi-provider JWT validation (unified Authorizer)

A tenant selects exactly one auth provider: `keycloak`, `google`, or `custom` (username/password, issued by `cc-auth-service`). The Lambda Authorizer must accept tokens from whichever provider is active for that tenant, decided by the JWT's `iss` claim — decoded WITHOUT verifying the signature first (just to route to the right validation strategy), then verified against the correct key source:

| `iss` | Validation | Key source |
|---|---|---|
| `accounts.google.com` | RS256, Google's JWKS | `https://www.googleapis.com/oauth2/v3/certs` |
| tenant's Keycloak realm URL | RS256, Keycloak's JWKS | `${keycloakUrl}/realms/${realm}/protocol/openid-connect/certs` |
| platform's own issuer | RS256, tenant's stored key | AWS Secrets Manager, `${SECRETS_MANAGER_KEY_PREFIX}/${tenantId}` |

JWKS fetches are cached (5 min TTL) with **stale-while-revalidate**: if a refetch fails (network blip, endpoint down), the last successfully fetched key set is served rather than failing every request. On success, the authorizer injects `tenantId`, `userId`, and `authProvider` into the API Gateway authorizer context so downstream handlers can read them without re-decoding the token.

---

## Error Handling

### Custom Error Classes

Define domain-specific errors in a shared `errors.ts`:


```typescript
export class ValidationError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ValidationError';
  }
}

export class NotFoundError extends Error {
  constructor(resource: string, id: string) {
    super(`${resource} with id '${id}' not found`);
    this.name = 'NotFoundError';
  }
}

export class ForbiddenError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ForbiddenError';
  }
}
```

### Input Validation

Validate at the handler boundary before calling services:

```typescript
export const validateCreateOrder = (body: unknown): CreateOrderRequest => {
  if (!body || typeof body !== 'object') throw new ValidationError('Request body is required');
  const req = body as Record<string, unknown>;
  if (!req.supplierId || typeof req.supplierId !== 'string') {
    throw new ValidationError('supplierId is required and must be a string');
  }
  if (!Array.isArray(req.lines) || req.lines.length === 0) {
    throw new ValidationError('lines must be a non-empty array');
  }
  return req as unknown as CreateOrderRequest;
};
```

---

## Logging Standards

- Use **structured JSON logging** — never `console.log` with plain strings
- Include `requestId`, `userId`, and relevant business context in every log entry
- Log at appropriate levels: `info` for normal flow, `warn` for recoverable issues, `error` for failures

```typescript
// utils/logger.ts
const requestId = process.env._X_AMZN_TRACE_ID ?? 'local';

export const logger = {
  info: (message: string, context?: Record<string, unknown>) =>
    console.log(JSON.stringify({ level: 'INFO', message, requestId, ...context })),
  warn: (message: string, context?: Record<string, unknown>) =>
    console.warn(JSON.stringify({ level: 'WARN', message, requestId, ...context })),
  error: (message: string, context?: Record<string, unknown>) =>
    console.error(JSON.stringify({ level: 'ERROR', message, requestId, ...context })),
};
```

---

## Testing Standards

- **Jest** as the test runner — configured per service in `jest.config.js`
- **Unit tests** in `tests/unit/` — mock all external dependencies (DB, external APIs)
- **Co-locate** test files or use `tests/unit/` mirroring `src/` structure
- Test file naming: `<module>.test.ts`
- **Coverage target**: 80% lines and branches for service and repository layers

### Unit Test Pattern

```typescript
// tests/unit/services/product.service.test.ts
import { ProductService } from '../../../src/services/product.service';
import { ProductRepository } from '../../../src/repositories/product.repository';

jest.mock('../../../src/repositories/product.repository');

describe('ProductService - getByWarehouse', () => {
  let service: ProductService;
  let repo: jest.Mocked<ProductRepository>;

  beforeEach(() => {
    jest.clearAllMocks();
    repo = new ProductRepository() as jest.Mocked<ProductRepository>;
    service = new ProductService(repo);
  });

  it('should return products for a valid warehouse', async () => {
    const mockProducts = [{ id: '1', sku: 'SKU001', name: 'Product A', stock: 10 }];
    repo.findByWarehouse.mockResolvedValue(mockProducts as any);

    const result = await service.getByWarehouse('WH01');

    expect(result).toEqual(mockProducts);
    expect(repo.findByWarehouse).toHaveBeenCalledWith('WH01');
  });

  it('should throw ValidationError when warehouseId is missing', async () => {
    await expect(service.getByWarehouse(undefined as any))
      .rejects.toThrow('warehouseId is required');
  });
});
```

### Handler Testing

Test the full request/response cycle by calling the handler with mock `APIGatewayProxyEvent`:

```typescript
import { handler } from '../../../src/handlers/product.handler';
import { buildMockEvent } from '../../helpers/event.builder';

describe('GET /products', () => {
  it('should return 200 with product list', async () => {
    const event = buildMockEvent({ queryStringParameters: { warehouseId: 'WH01' } });
    const response = await handler(event);
    expect(response.statusCode).toBe(200);
    const body = JSON.parse(response.body);
    expect(body.data).toBeDefined();
  });
});
```

---

## Security Best Practices

- **No secrets in code or CloudFormation default values** — use Parameter Store or Secrets Manager
- **No PEM keys in repositories** — use AWS Systems Manager Session Manager or Secrets Manager
- **Input sanitization**: use parameterized queries exclusively — never string-interpolate SQL
- **Principle of least privilege**: each Lambda execution role must only have the IAM permissions it actually needs
- **CORS**: restrict `Access-Control-Allow-Origin` to known frontend origins in production — never `*` in prod
- **VPC**: RDS must only be accessible from within the VPC; Lambdas that need DB access must be deployed inside the VPC

---

## Infrastructure & Deploy

### CloudFormation / SAM Template Conventions

```yaml
# template.yml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Parameters:
  Stage:
    Type: String
    AllowedValues: [dev, qa, prod]

Globals:
  Function:
    Runtime: nodejs20.x
    Timeout: 30
    MemorySize: 256
    Environment:
      Variables:
        STAGE: !Ref Stage
        REGION: !Ref AWS::Region

Resources:
  GetProductsFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: dist/handlers/product.handler
      Events:
        Api:
          Type: Api
          Properties:
            Path: /products
            Method: GET
            RestApiId: !Ref ApiGateway
```

### Build & Deploy

Each service has its own `build.sh` for local builds and `buildspec.yml` for CodeBuild:

```bash
# build.sh
npm ci
npm run build          # tsc
npm run test           # jest
sam package --s3-bucket $DEPLOY_BUCKET --output-template-file packaged.yml
sam deploy --template-file packaged.yml --stack-name cc-<module>-$STAGE --parameter-overrides Stage=$STAGE
```

### Import Map (Frontend)

After deploying backend changes that affect API contracts, update the corresponding frontend environment config and importmap.json for affected environments.

---

## Development Workflow

### Environment Setup (Local)

```bash
# Install dependencies
npm install

# Run locally with SAM CLI
sam local start-api --env-vars env.json --port 3001

# Run tests
npm test
npm run test:coverage

# Type check
npm run typecheck   # tsc --noEmit
```

### Branches & Commits

- Feature branches: `feat/<module>/<description>` — e.g., `feat/inventario/stock-adjustment-endpoint`
- Fix branches: `fix/<module>/<description>`
- Commit messages in English, imperative mood
- Keep branches focused — one logical change per PR

### Code Quality Gates

Before merging:
- `tsc --noEmit` — zero TypeScript errors
- `npm test` — all tests pass
- `sonar-scanner` — SonarQube analysis passes (each repo has `sonar-project.properties`)
- `sam validate` — CloudFormation template is valid

### Service-Specific Notes

| Service | Key responsibilities |
|---------|----------------------|
| cc-opeaciones-services | Operational records, shift management |
| cc-inventario-service | Stock levels, adjustments, movements |
| cc-oc-services | Purchase order lifecycle |
| cc-recepcion-mercancia-service | Goods receipt against purchase orders |
| cc-tm-services | Inter-warehouse transfers |
| cc-mermas-services | Loss/waste recording and approval |
| cc_maestra | Master data proxy to SAP (read-only) |
| cc-datamart | BI aggregations and report queries |
| cc-pos-sync | POS transaction sync and reconciliation |
| cc-wss | WebSocket notifications (connection registry) |
| cc-integraciones | BCI, WMS, and Datamart integrations |
