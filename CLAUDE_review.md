# Suitspects — Análisis y Roadmap Comercial Castro

> Este directorio centraliza el análisis técnico de todos los repositorios de la plataforma Comercial Castro, con foco en mejoras de DX (Developer Experience), implementación y UX.

Ver el CLAUDE.md raíz en `../CLAUDE.md` para la documentación completa de arquitectura.

---

## Análisis: MicroFront (03-microFront)

### Estado Actual
La plataforma usa **single-spa** como orquestador de micro-frontends con **Angular 16** (mayoritariamente) y **SystemJS** como module loader. La arquitectura es funcional pero tiene fricción significativa tanto en desarrollo como en despliegue.

---

## Problemas y Mejoras — DX (Developer Experience)

### P1 — Sin orquestador de inicio local
**Problema:** Para levantar el frontend completo se necesitan 9-11 terminales abiertas simultáneamente (una por MF + library + root).

**Solución propuesta:**
```bash
# Crear un script concurrently en cc-front-general o en la raíz:
# package.json en 03-microFront/
{
  "scripts": {
    "start:all": "concurrently -n library,root,header,footer,aside,auth,ops,inv,oc,mermas,config --kill-others-on-fail \"npm --prefix repos/cc-library-front run dev\" \"npm --prefix repos/cc-front-general start\" ..."
  }
}
```
O mejor, usar **Docker Compose** o **Nx Monorepo** para gestionar el workspace completo.

### P2 — Inconsistencia de versiones Angular
**Problema:** `cc-config-front` usa Angular 17 mientras que todos los demás usan Angular 16. Esto puede generar conflictos con ZoneJS compartido.

**Solución:** Alinear todos a Angular 17+ o definir una política clara de versión mínima por ciclo de vida.

### P3 — URLs hardcodeadas en index.ejs
**Problema:** El root-config referencia `http://127.0.0.1:8080/style.css` y `http://localhost:8080/assets/js/keycloak.js` directamente. Falla en cualquier entorno distinto.

**Solución:** Usar variables de entorno webpack (`process.env.LIBRARY_URL`) o pasar configuración via `importmap.json` externo.

### P4 — Import map de producción no implementado
**Problema:** El `index.ejs` comenta el import map de producción con `<!-- <script type="systemjs-importmap" src="/importmap.json"></script> -->`. En producción los MFs no tienen URLs configuradas.

**Solución:** Implementar un pipeline que genere el `importmap.json` con las URLs de S3/CloudFront por ambiente y lo publique en el bucket del root-config.

### P5 — Ruta duplicada en microfrontend-layout.html
**Problema:** La ruta `#/mermas` aparece definida dos veces en el layout.

**Solución:** Eliminar el duplicado.

### P6 — Repos duplicados
**Problema:** `cc-opeaciones-front` existe tanto en `01-CC_Operaciones/repos/` como en `03-microFront/repos/`. Genera confusión sobre cuál es el repo canónico.

**Solución:** Definir `03-microFront/repos/` como la ubicación canónica de todos los MF y deprecar/eliminar el duplicado en `01-CC_Operaciones`.

---

## Problemas y Mejoras — Implementación / Deploy

### D1 — Deploy manual por repositorio
**Problema:** Cada repositorio tiene su propio `build.sh` y buildspec de CodeBuild independiente, sin coordinación entre ellos.

**Solución propuesta:**
- Definir un pipeline de releases que despliegue los MFs en orden: library → MFs → root-config (actualiza importmap)
- Usar **S3 + CloudFront** con invalidaciones automáticas post-deploy

### D2 — Llaves PEM en repositorios
**Problema:** `cc-infra.pem` aparece en múltiples repos (cc-infraestructura, cc-recepcion-mercancia-service).

**Solución:** Mover a **AWS Secrets Manager** o **Parameter Store**. Eliminar del repositorio (y del historial de git con `git-filter-repo`).

### D3 — Credenciales en CloudFormation
**Problema:** Templates tienen passwords de BD con valores default hardcodeados.

**Solución:** Referenciar `AWS::SSM::Parameter` o `AWS::SecretsManager::Secret` en los templates.

### D4 — Sin versioning de import map
**Problema:** No hay estrategia de versioning para los assets de los MFs en producción (cache busting).

**Solución:** Incluir hash del build en el nombre del bundle y actualizar el importmap.json atómicamente.

---

## Problemas y Mejoras — UX (User Experience)

### U1 — Carga inicial lenta
**Problema:** SystemJS carga cada MF on-demand desde su bundle. En la primera navegación, el usuario espera la carga de header + aside + footer antes de ver contenido.

**Solución:**
- Implementar **preload** de los MFs de layout (header, footer, aside) en el root-config
- Agregar skeleton screens/loaders mientras los MFs montan

### U2 — Sin manejo de errores de MF
**Problema:** Si un MF falla al cargar (red, error JS), el usuario ve una pantalla en blanco sin feedback.

**Solución:** Implementar `errorHandlers` en single-spa y mostrar componentes de error/fallback.

### U3 — Keycloak: redirección post-login
**Problema:** La URL de Keycloak en el index.ejs apunta a `http://localhost:8080` — en producción necesita ser la URL real de Keycloak en EKS.

**Solución:** Configurar Keycloak a través del importmap o una variable de configuración dinámica.

### U4 — Hash routing vs History routing
**Problema:** El router usa hash (`#/auth`, `#/private/...`). Esto limita el SEO (aunque es app privada) y puede generar URLs confusas para los usuarios.

**Solución considerada:** Migrar a History mode si la infraestructura de CloudFront lo permite (requiere rewrite rules).

---

## Roadmap Sugerido

### Fase 1 — Quick Wins (1-2 semanas)
- [ ] Corregir ruta duplicada en `microfrontend-layout.html`
- [ ] Script `start:all` con `concurrently` en `03-microFront`
- [ ] Mover `cc-infra.pem` fuera de los repos
- [ ] Alinear versión Angular (decidir 16 o 17 para todo)

### Fase 2 — Infraestructura de Deploy (2-4 semanas)
- [ ] Implementar `importmap.json` por ambiente (dev/qa/prod)
- [ ] Pipeline de releases coordinado (S3 + CloudFront)
- [ ] Variables de entorno en root-config (Keycloak URL, library URL)
- [ ] Cache busting con hash en bundles

### Fase 3 — DX Avanzado (4-8 semanas)
- [ ] Evaluar migración a Nx Monorepo (gestión unificada de todos los MFs)
- [ ] Implementar shared library Angular (`@comercial-castro/ui`) via Module Federation o npm privado
- [ ] Unificar scripts de CI/CD
- [ ] Agregar Storybook en cc-library-front

### Fase 4 — UX (4-8 semanas)
- [ ] Skeleton screens en montaje de MFs
- [ ] Error boundaries con componente de fallback
- [ ] Preload de MFs de layout
- [ ] Evaluar Module Federation (Webpack 5) como alternativa a SystemJS

---

## Decisiones de Arquitectura Pendientes

| Decisión | Opciones | Impacto |
|----------|----------|---------|
| Gestor de monorepo | Nx / Turborepo / scripts custom | DX alto |
| Compartir componentes | npm privado / Module Federation / monorepo | DX + UX |
| Module loader | SystemJS (actual) → Module Federation | Deploy + UX |
| Versión Angular | Mantener 16 / migrar a 17/18 | Compatibilidad |
| Deploy de MFs | S3 estático / Lambda@Edge / CloudFront | Implementación |
