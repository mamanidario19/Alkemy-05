# Feria Andina · Automatización del ciclo de desarrollo (`Alkemy-05`)

Aplicación de gestión de catálogo y pedidos para las cooperativas de **Feria Andina**, con documentación verificada, contrato OpenAPI, automatizaciones locales y pipeline de integración continua con GitHub Actions.

## Requisitos previos
- **Node.js** 22 o superior (`node --version`)
- **npm** (`npm --version`)

## Instalación
1. Clonar el repositorio e ingresar en la carpeta del proyecto:
   ```bash
   git clone https://github.com/mamanidario19/Alkemy-05.git
   cd Alkemy-05
   ```
2. Instalar exactamente las dependencias fijadas en `package-lock.json`:
   ```bash
   npm ci
   ```
3. *(Opcional)* Copiar las variables de entorno de ejemplo (nunca commitear `.env`):
   - En Linux/macOS/Git Bash: `cp .env.example .env`
   - En Windows PowerShell: `Copy-Item .env.example .env`

   Variables definidas en `.env.example`:
   - `PORT=3000`
   - `DATABASE_URL=postgresql://usuario:clave@localhost:5432/feria_andina`
   - `NODE_ENV=development`

## Comandos disponibles (`package.json`)
| Comando | Qué ejecuta |
|---|---|
| `npm run lint` | Corre `eslint .` (prohíbe `any` y variables sin usar) |
| `npm run typecheck` | Corre `tsc --noEmit` en modo estricto |
| `npm test` | Ejecuta los 46 tests (Vitest, Supertest y Testing Library) |
| `npm run test:coverage` | Corre los tests con reporte de cobertura V8 |
| `npm run check` | Ejecuta `lint` + `typecheck` + `test` en un solo comando |

> **Nota para Windows PowerShell:** si la política de ejecución de PowerShell bloquea `npm.ps1`, ejecutá los mismos comandos usando `npm.cmd` (por ejemplo, `npm.cmd ci` y `npm.cmd run check`) o desde Git Bash.

## Estructura del repositorio
```text
Alkemy-05/
├── .agents/skills/             # Skills del equipo (nuevo-endpoint, debug-error, refactor-seguro, describir-pr)
├── .github/
│   ├── copilot-instructions.md # Reglas coherentes con AGENTS.md
│   └── workflows/ci.yml        # Pipeline CI (npm ci, lint, typecheck, test)
├── api/
│   ├── src/
│   │   ├── app.ts              # Instancia Express con /productos y /pedidos
│   │   ├── data/               # Adaptador SQL parametrizado en memoria
│   │   ├── middlewares/        # Manejo de 404 y 500 sin exponer detalles internos
│   │   ├── pedidos/            # Descuentos, repositorio, servicio y rutas /pedidos
│   │   └── productos/          # Servicio SQL parametrizado y rutas /productos
│   └── tests/                  # Pruebas unitarias y de integración (Supertest)
├── web/
│   └── src/
│       ├── catalogo/           # catalogoSlice, Catalogo, TarjetaProducto, CSS Modules y tests
│       ├── hooks.ts            # Hooks tipados useAppSelector y useAppDispatch
│       └── store.ts            # Store Redux Toolkit
├── docs/
│   ├── openapi.yaml            # Contrato OpenAPI 3.1.0 comparado con las rutas reales
│   └── bitacora-m5.md          # Evidencia de README, OpenAPI, CI y automatizaciones
├── .env.example
├── AGENTS.md
├── CHANGELOG.md
└── README.md
```
