# Bitácora M5 · Feria Andina se verifica sola

## README
- **Qué falló al seguirlo en limpio:** Al clonar el repositorio en una carpeta temporal limpia (`git clone --branch feat/m5-automatizacion ...`) en Windows PowerShell y seguir el primer borrador del README paso a paso:
  1. El comando `cp .env.example .env` es de Bash; en Windows PowerShell corresponde `Copy-Item .env.example .env`.
  2. En Windows PowerShell con política de ejecución restringida, `npm ci` y `npm run check` fallan al cargar `npm.ps1` si no se invoca `npm.cmd` (o Git Bash).
  3. Se auditó que no quedara ningún comando inventado (como `npm run dev` o `docker compose up`) y que cada script listado coincidiera exactamente con `package.json` y `.env.example`.
- **Qué corregí:** Agregué en `README.md` ambas opciones para copiar `.env.example` (Linux/macOS/Git Bash y PowerShell), sumé la nota explícita de `npm.cmd` para Windows PowerShell y repetí la prueba en una copia limpia completa: `git clone` → `Copy-Item .env.example .env` → `npm.cmd ci` (7 s) → `npm.cmd run check` (`eslint .`, `tsc --noEmit` y `46/46 tests` en verde).

---

## OpenAPI
- **Diferencias que encontró la comparación** entre `docs/openapi.yaml` y las rutas reales (`api/src/productos/productos.rutas.ts` y `api/src/pedidos/pedidos.rutas.ts`):
  1. Faltaba documentar el código **`401 Unauthorized`** en `PATCH /pedidos/{id}/estado` cuando falta o es inválida la cabecera `x-cooperativa-id`.
  2. En `POST /pedidos`, el código **`404`** no solo cubre productos inexistentes sino también productos que pertenecen a otra cooperativa (`pedidos.servicio.ts`); se aclaró en la descripción de la respuesta.
  3. En el esquema `ItemPedidoGuardado`, faltaba el campo `descuentoAplicado` (`number` entre `0` y `1`) que sí devuelve el endpoint real.
  4. Se explicitó en `servers` que `api/src/app.ts` expone las rutas bajo `/api` (y también sin prefijo `/` para compatibilidad con tests).
  - Tras aplicar estos ajustes, una segunda comparación contra las rutas reales confirmó **0 diferencias** en paths, métodos, parámetros, cuerpos y códigos HTTP (`200`, `201`, `400`, `401`, `404`, `409`, `500`).

---

## PR y versión
- **PR:** https://github.com/mamanidario19/Alkemy-05/pull/1 (descripción generada con la skill `/describir-pr` con las 4 secciones: *Qué cambia*, *Por qué*, *Cómo probarlo* y *Riesgos*, revisada manualmente antes de publicar).
- **Versión nueva y por qué (SemVer):** **`0.2.0`** en `CHANGELOG.md` (formato *Keep a Changelog*). Corresponde subir la versión **MINOR** desde `0.1.0` porque se agregan capacidades nuevas compatibles hacia atrás (pipeline CI en GitHub Actions, especificación OpenAPI 3.1.0, ESLint + `npm run check` y skill `/describir-pr`) sin cambios que rompan contratos previos (*breaking changes*).

---

## Pipeline
- **Workflow:** `.github/workflows/ci.yml` disparado en `pull_request` y `push` hacia `main` (más `workflow_dispatch`), con permisos mínimos (`permissions: contents: read`), sin secretos ni tokens, y versiones oficiales verificadas en GitHub (`actions/checkout@v6` y `actions/setup-node@v6`, runtime Node 24) ejecutando `npm ci`, `npm run lint`, `npm run typecheck` y `npm test`.
- **Corrida en rojo:** https://github.com/mamanidario19/Alkemy-05/actions/runs/47903902691 (paso exacto del fallo: https://github.com/mamanidario19/Alkemy-05/actions/runs/47903902691/job/146923585976#step:7:1) · **qué test rompí:** en el commit `0c63cb3` cambié `cantidad >= MINIMO_UNIDADES_MAYORISTA` por `cantidad > MINIMO_UNIDADES_MAYORISTA` en `api/src/pedidos/descuentos.ts`. Pasaron `lint` y `typecheck`, y el pipeline falló en rojo en `Ejecutar tests` por los tests de límite `10` unidades (`descuentos.test.ts` y `pedidos.test.ts`).
- **Corrida en verde:** https://github.com/mamanidario19/Alkemy-05/actions/runs/47905886663 (job: https://github.com/mamanidario19/Alkemy-05/actions/runs/47905886663/job/146930161673) tras restaurar `>=` en el commit `796b483` (`lint`, `typecheck` y `46/46 tests` en verde).

---

## Automatizaciones

| Tarea | Script o IA | Por qué |
|---|---|---|
| Ejecutar lint, typecheck y tests antes de commitear | Script de npm (`npm run check`) | Es una secuencia 100 % fija y determinista: un script es instantáneo, no cuesta tokens y produce siempre el mismo resultado. |
| Verificar cada PR hacia `main` automáticamente | Pipeline de CI (`.github/workflows/ci.yml`) | Garantiza que los controles (`npm ci`, `lint`, `typecheck`, `test`) corran siempre en un entorno limpio sin depender de la memoria de nadie. |
| Redactar la descripción del Pull Request desde el diff | Comando personalizado de IA (`.agents/skills/describir-pr/SKILL.md` · `/describir-pr`) | Exige leer cambios de código y resumirlos en lenguaje claro (*Qué cambia, Por qué, Cómo probarlo, Riesgos*), manteniendo el mismo formato versionado para todo el equipo. |

- **Lo que decidí no automatizar:**
  - **Aprobar y mergear PRs a `main`:** la revisión de negocio y arquitectura requiere criterio humano.
  - **Publicar release notes o comunicaciones a las cooperativas sin revisión previa:** un agente puede redactar el borrador, pero siempre debe validarlo una persona antes de enviarlo.
  - **Gestión de archivos `.env`, tokens o credenciales reales:** nunca se automatizan ni se exponen en workflows o prompts.

---

## Reflexión
- **Error del README que solo apareció al ejecutarlo:** las diferencias de comandos en Windows PowerShell (`Copy-Item` en vez de `cp` y `npm.cmd` cuando la política de ejecución bloquea `npm.ps1`).
- **Próxima tarea del equipo a automatizar:** agregar un script `npm run db:reset` para reiniciar el archivo JSON semilla de la demo en un solo comando y una verificación automática que compare rutas con `docs/openapi.yaml` antes de cada cierre de sprint.
- **Decisión que nunca delegaría a un pipeline o agente:** decidir el alcance del MVP, aprobar cambios en el contrato público de la API o mergear código de seguridad sin revisión humana.
