# Changelog

Todos los cambios relevantes de **Feria Andina** se documentan en este archivo siguiendo [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-07

### Added
- Pipeline de integración continua en `.github/workflows/ci.yml` con permisos mínimos (`contents: read`), acciones oficiales `actions/checkout@v6` y `actions/setup-node@v6`, ejecutando `npm ci`, `npm run lint`, `npm run typecheck` y `npm test` en cada PR hacia `main`.
- Especificación OpenAPI 3.1.0 en `docs/openapi.yaml` cubriendo `GET /productos`, `POST /pedidos` y `PATCH /pedidos/:id/estado`, contrastada con las rutas reales.
- Script automatizado `npm run check` en `package.json` y configuración estricta de ESLint (`eslint.config.mjs`).
- Comando personalizado de IA `/describir-pr` en `.agents/skills/describir-pr/SKILL.md`.
- Archivo `.env.example` y `README.md` verificado en una copia limpia del repositorio.
- Bitácora del Módulo 5 en `docs/bitacora-m5.md`.

### Changed
- `README.md` actualizado únicamente con scripts reales de `package.json`, variables reales de `.env.example` y nota de ejecución en Windows PowerShell (`npm.cmd`).

## [0.1.0] - 2026-12-07

### Added
- Base funcional de Feria Andina heredada de los Módulos 3 y 4: `GET /productos` con SQL parametrizado, `POST /pedidos` con validación atómica de stock (`409`), `PATCH /pedidos/:id/estado`, catálogo React + Redux Toolkit + CSS Modules y 46 tests automatizados (Vitest, Supertest y Testing Library).

### Security
- Control de acceso por `cooperativaId` en `PATCH /pedidos/:id/estado` respondiendo `404` ante pedidos de otras cooperativas (OWASP Top 10:2025 A01).
