# Skill: n8n-workflow-builder

**Estado:** pendiente de desarrollo

## Propósito

Generar JSON de workflows de n8n listos para importar, a partir de las especificaciones en `docs/FLUJOS_N8N.md`.

## Alcance previsto

- Tomar la descripción de un workflow (ej. `cargar-gasto`, `cierre-manual`) y generar el JSON exportable de n8n con los nodos correspondientes (Telegram Trigger/Send, Google Sheets, Switch, etc.)
- Respetar el esquema de columnas definido en `docs/SHEETS_SCHEMA.md`
- Dejar placeholders claros donde el usuario debe pegar sus credenciales (no generar tokens ni IDs reales)

## Cuándo usarla

Cuando se vaya a construir o regenerar alguno de los workflows listados en la tabla de `docs/FLUJOS_N8N.md`.

## Notas

Esta skill todavía no tiene implementación. Crear el contenido cuando se arranque la fase de construcción de workflows (ver `MEMORY.md` → Próximos pasos).
