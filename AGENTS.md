# AGENTS.md — Canva Developer Agent Kit + Robert Design Studio

## Project Purpose

Este repositorio integra el **Canva Developer Agent Kit** oficial (`canva-design-infrastructure`, recetas y ejemplos) junto con las skills operativas personalizadas de **Robert Design Studio** para ejecución directa desde escritorio o **Antigravity Remote Agents**:

- **`.antigravity/skills/canva-bridge.md`** / **`skills/canva-bridge/`** (`scripts/canva-bridge.mjs`): Subida de activos (`PNG`, `JPG`, `GIF`, `MP4`), rellenado de plantillas de marca (*Autofill*) y exportación en Canva Connect REST API v1.
- **`.antigravity/skills/figma-bridge.md`** / **`skills/figma-bridge/`** (`scripts/figma-bridge.mjs`): Extracción de vectores `SVG`, imágenes `PNG` de alta resolución e inspección de nodos desde enlaces de Figma REST API v1.
- **`skills/hyperframes/`**: Motor determinista HTML → Video cuadro por cuadro.
- **`skills/canva-design-infrastructure/`**: Guía oficial de arquitectura e integración de Canva MCP y Canva Developers SDK.

## Credenciales y Variables de Entorno

Nunca imprimas ni subas secretos al repositorio. Los ejecutores leen automáticamente variables de entorno inyectadas por **GitHub Secrets** (Codespaces / Actions / Remote Env) o desde un archivo `.env` local ignorado por git:

- `CANVA_ACCESS_TOKEN` (requerido por `canva-bridge.mjs` para llamadas directas a `https://api.canva.com/rest/v1`)
- `CANVA_CLIENT_ID` y `CANVA_CLIENT_SECRET` (flujos OAuth 2.0 del Canva Developers SDK)
- `CANVA_DEFAULT_TEMPLATE_ID` *(opcional)*
- `FIGMA_ACCESS_TOKEN` (requerido por `figma-bridge.mjs`)

## Flujo Operativo Recomendado (Figma / HyperFrames → Canva → Móvil)

1. Si el usuario comparte una URL de Figma, extrae los vectores/activos con `node scripts/figma-bridge.mjs export ...`.
2. Si requiere animación o video programático, compón y renderiza con `hyperframes`.
3. Sube el activo resultante a Canva con `node scripts/canva-bridge.mjs upload ...`, aplica `autofill` sobre la plantilla de marca si aplica, y entrega el `edit_url` o exporta el archivo final con `export`.
