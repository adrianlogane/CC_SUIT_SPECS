# CC Suite — Plataforma Digital

## Visión General
Plataforma SaaS ERP/operacional multi-tenant. Comercial Castro es el tenant actual. Arquitectura Micro-Frontend (single-spa) en el frente, Lambdas AWS Serverless en el backend, y WSO2 + Keycloak como capa de integración e identidad.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│  FRONTEND (single-spa + Angular 16 + SystemJS)              │
│                                                             │
│  root-config :9000                                          │
│  ├─ cc-library-front :8080  (CSS/Design System)            │
│  ├─ mf-cc-auth :4206                                        │
│  └─ /private/*                                              │
│     ├─ mf-cc-header :4201                                   │
│     ├─ mf-cc-aside-navbar :4203                             │
│     ├─ mf-cc-footer :4202                                   │
│     ├─ mf-cc-inventario :4205                               │
│     ├─ mf-cc-operaciones :4204                              │
│     ├─ mf-cc-ordenes-compra :4207                           │
│     ├─ mf-cc-mermas :4210                                   │
│     └─ mf-cc-configuracion :4208                            │
│                                                             │
│  APPS MÓVILES (Angular + Ionic + Capacitor)                 │
│  ├─ cc-operaciones-mobile                                   │
│  ├─ cc-inventario-mobile                                    │
│  ├─ cc-recepcion-mercancia-front                            │
│  └─ cc-mermas-mobile                                        │
└─────────────────────────────────────────────────────────────┘
         │ REST API Gateway (Lambda URLs / API GW)
┌─────────────────────────────────────────────────────────────┐
│  BACKEND SERVERLESS (AWS Lambda + CloudFormation)           │
│                                                             │
│  ├─ cc-opeaciones-services   (Operaciones)                  │
│  ├─ cc-inventario-service    (Inventario)                   │
│  ├─ cc-oc-services           (Órdenes de Compra)            │
│  ├─ cc-tm-services           (Transferencia Mercadería)     │
│  ├─ cc-mermas-services       (Mermas)                       │
│  ├─ cc_maestra               (Datos Maestros / SAP + Config │
│  │                            multi-tenant: theming/auth/SAP│
│  │                            + Product CRUD, ver abajo)    │
│  ├─ cc-auth-service           (NUEVO — auth multi-provider: │
│  │                            Keycloak/Google/custom, JWT   │
│  │                            propio RS256, Lambda Authorizer│
│  │                            unificado)                    │
│  ├─ cc-datamart              (Reportería / BI)              │
│  ├─ cc-service-import-sales  (Importación Ventas)           │
│  ├─ cc-pos-sync              (Sincronización POS)           │
│  ├─ cc-wss                   (Notificaciones WebSocket)     │
│  ├─ cc-recepcion-mercancia-service                          │
│  └─ cc-integraciones         (BCI, WMS, Datamart)           │
└─────────────────────────────────────────────────────────────┘
         │
┌─────────────────────────────────────────────────────────────┐
│  INTEGRACIÓN / IDENTIDAD (EKS)                              │
│  ├─ Keycloak      (OIDC — proveedor por defecto/legacy;     │
│  │                  ahora uno de tres proveedores posibles  │
│  │                  por tenant, ver cc-auth-service)         │
│  ├─ WSO2 MI       (ESB — integración SAP, ahora OPCIONAL    │
│  │                  por tenant vía `tenant_config.sap_enabled`)│
│  └─ maestraProxy  (Proxy datos maestros)                    │
└─────────────────────────────────────────────────────────────┘
         │
┌─────────────────────────────────────────────────────────────┐
│  INFRAESTRUCTURA BASE (CloudFormation)                      │
│  ├─ cc-infraestructura  (VPC, RDS, Bastion)                 │
│  └─ eks-castro          (EKS, Keycloak, WSO2)               │
└─────────────────────────────────────────────────────────────┘
```

---

## Módulos del Sistema

| # | Módulo | Frontend (MF) | Backend | Mobile |
|---|--------|---------------|---------|--------|
| 00 | Infraestructura | — | cc-infraestructura | — |
| 01 | Operaciones | cc-opeaciones-front (:4204) | cc-opeaciones-services | cc-operaciones-mobile |
| 02 | Inventario | cc-inventario-front (:4205) | cc-inventario-service | cc-inventario-mobile |
| 03 | MicroFront Shell | cc-front-general (:9000) | — | — |
| 04 | Ventas | — | cc-service-import-sales | — |
| 05 | Maestra | — | cc_maestra | — |
| 06 | EKS/Infra | — | eks-castro | — |
| 07 | Órdenes de Compra | cc-oc-front (:4207) | cc-oc-services | — |
| 08 | Recepción | — | cc-recepcion-mercancia-service | cc-recepcion-mercancia-front |
| 09 | Transferencia | — | cc-tm-services | — |
| 10 | Mermas | cc-mermas-front (:4210) | cc-mermas-services | cc-mermas-mobile |
| 11 | Datamart | — | cc-datamart | — |
| 12 | POS Sync | — | cc-pos-sync | — |
| 13 | Notificaciones | — | cc-wss | — |
| 14 | Integraciones | — | cc-integraciones | — |
| 15 | CC-Auth (NUEVO) | — | cc-auth-service | — |

---

## Inicio Local Completo (MicroFront)

Para levantar el frontend completo localmente, iniciar en este orden:

```bash
# 1. Design System (CSS requerido por todos)
cd 03-microFront/repos/cc-library-front && npm run dev   # :8080

# 2. Shell / Orquestador
cd 03-microFront/repos/cc-front-general && npm start     # :9000

# 3. MFs de layout (siempre presentes)
cd 03-microFront/repos/cc-mf-header && npm run serve:single-spa:mf-cc-header          # :4201
cd 03-microFront/repos/cc-mf-footer && npm run serve:single-spa:mf-cc-footer          # :4202
cd 03-microFront/repos/cc-mf-aside-navbar && npm run serve:single-spa:mf-cc-aside-navbar  # :4203
cd 03-microFront/repos/cc-auth-front && npm run serve:single-spa:mf-cc-auth           # :4206

# 4. MFs de módulos (según necesidad)
cd 03-microFront/repos/cc-opeaciones-front && npm start   # :4204
cd 03-microFront/repos/cc-inventario-front && npm start   # :4205
cd 03-microFront/repos/cc-oc-front && npm start           # :4207
cd 03-microFront/repos/cc-config-front && npm start       # :4208
cd 03-microFront/repos/cc-mermas-front && npm start       # :4210
```

> **Abrir:** http://localhost:9000

---

## Problemas Conocidos / Deuda Técnica

### MicroFront
1. **No hay orquestador de inicio** — Cada MF se levanta manualmente en terminales separadas
2. **Inconsistencia de versiones** — `cc-config-front` usa Angular 17, el resto Angular 16
3. **Hardcoding de URLs locales** — Keycloak y librería CSS apuntan a `localhost/127.0.0.1` en el HTML
4. ✅ **RESUELTO** (`saas-platform-foundation`) — ~~Import map de producción no implementado~~. `importmap.qa.json`/`importmap.prod.json` ahora se sirven externamente vía `<script type="systemjs-importmap" src="/importmap.json">` en `index-qa.ejs`/`index-prod.ejs`; se eliminaron los bloques inline duplicados (que además tenían un bug: el branch "isLocal" del template QA apuntaba a `localhost` en un archivo que nunca corre en modo local).
5. ✅ **RESUELTO** (`saas-platform-foundation`) — ~~Ruta duplicada `/mermas`~~ eliminada de `microfrontend-layout.html`; verificado tanto en el código fuente como en el bundle compilado servido realmente por el dev server.
6. **Repos duplicados** — `cc-opeaciones-front` existe en `01-CC_Operaciones` y `03-microFront`

### Backend
7. **Llaves PEM en repositorios** — `cc-infra.pem` aparece en múltiples repos (infraestructura, recepción) — ⚠️ mover a AWS Secrets Manager. Reconfirmado durante `saas-platform-foundation` (no corregido, fuera de alcance de ese cambio).
8. **Credenciales en CloudFormation** — Passwords de BD con valores default en templates
9. **Sin script de deploy unificado** — Cada servicio tiene su propio `build.sh`
10. **`serverless-webpack` incompatible con Node 18 en `cc_maestra/services-api`** — `serverless offline` falla con `ERR_REQUIRE_ESM` (conflicto de versión de la dependencia transitiva `archiver`). Descubierto durante pruebas manuales de `saas-platform-foundation`; no corregido (ajustar el pin de `archiver` requiere validar que no rompa el empaquetado de deploy real). Alternativa usada para pruebas locales: invocar los handlers directamente vía `ts-node` contra una BD local, sin pasar por `serverless-webpack`.
11. **Paquetes de layers (`database`/`utils`) nunca compilados** — `package.json` de ambos apunta `main` a `dist/index.js`, pero ese directorio nunca existía (ni node_modules propio instalado). Cualquier intento de `require('database')`/`require('utils')` fuera de un bundle de Webpack falla. Compilados por primera vez durante pruebas manuales de `saas-platform-foundation`; el fix real (agregar el build al pipeline de CI, o documentar que solo funcionan vía Webpack) queda pendiente.

### Mobile
10. **Tres apps móviles independientes** — Operaciones, Inventario, Recepción y Mermas como apps separadas sin shell compartido

---

## Stack Tecnológico Completo

| Capa | Tecnología |
|------|-----------|
| MicroFront Shell | single-spa 5, single-spa-layout, SystemJS 6, Webpack 5, TypeScript |
| MF Apps | Angular 16/17, single-spa-angular 8/9, SCSS |
| Design System | Vite, SCSS |
| Mobile | Angular + Ionic + Capacitor + TailwindCSS |
| Backend | AWS Lambda (Node.js), AWS SAM/CloudFormation |
| Auth | Keycloak (EKS) + JWT Authorizer Lambda |
| Integración | WSO2 Micro Integrator, SAP |
| Infra | AWS VPC, RDS, EKS, API Gateway, S3, CodeBuild |
| Calidad | SonarQube (sonar-scanner en cada repo) |
| CI/CD | AWS CodeBuild (buildspec por repo) |

---

## Estructura de Carpetas
```
06-ComercialCastro/
  00-CC_Ingraestructura/   cc-infraestructura (CloudFormation base)
  01-CC_Operaciones/       cc-opeaciones-services | cc-opeaciones-front | cc-opeaciones-mobile | cc-operaciones-mobile
  02-CC_Inventario/        cc-inventario-service | cc-inventario-mobile
  03-microFront/           cc-front-general | cc-library-front | cc-auth-front | cc-mf-header/footer/aside-navbar
                           cc-inventario-front | cc-opeaciones-front | cc-oc-front | cc-mermas-front | cc-config-front
  04-CC_Ventas/            cc-service-import-sales
  05-CC_Maestra/           cc_maestra
  06-EKSCastro/            eks-castro (Keycloak, WSO2)
  07-CC-OC/                cc-oc-services
  08-Recepcion/            cc-recepcion-mercancia-front | cc-recepcion-mercancia-service
  09-TransferenciaMercaderia/ cc-tm-services
  10-Mermas/               cc-mermas-services | cc-mermas-mobile
  11-Datamart/             cc-datamart
  12-CC-POS-SYNC/          cc-pos-sync
  13-CENTRO-NOTIFICACIONES/ cc-wss
  14-CC-INTEGRACIONES/     cc-integraciones
  15-CC-Auth/              cc-auth-service (NUEVO — auth multi-provider)
```
