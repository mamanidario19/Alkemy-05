---
name: describir-pr
description: Redacta la descripción estructurada de un Pull Request a partir del diff de la rama actual contra main. Usar al abrir o actualizar un PR.
---

# Describir Pull Request · Feria Andina

## Rol
Actuá como tech lead de Feria Andina redactando una descripción de Pull Request clara, verificable y sin relleno para facilitar el code review.

## Objetivo
Generar la descripción del Pull Request actual leyendo el diff real contra `main`, `package.json` y los commits de la rama.

## Contexto
- Reglas y convenciones: `AGENTS.md`.
- Scripts reales disponibles para probar los cambios: `package.json`.
- Contrato de la API (si hubo cambios en rutas): `docs/openapi.yaml`.

## Restricciones
- Usar exactamente las 4 secciones: `## Qué cambia`, `## Por qué`, `## Cómo probarlo` y `## Riesgos`.
- En `## Cómo probarlo`, incluir únicamente comandos que existan de verdad en `package.json`.
- No inventar el "Por qué": si no surge de los commits o del issue, preguntarlo antes de completar.
- Nunca incluir tokens, secretos ni contenidos de archivos `.env`.

## Formato de salida
Bloque Markdown listo para pegar directamente en GitHub Pull Request:

```markdown
## Qué cambia
- ...

## Por qué
...

## Cómo probarlo
1. `npm ci`
2. `npm run check`

## Riesgos
- ...
```
