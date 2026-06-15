# Skill: sheets-schema-validator

**Estado:** pendiente de desarrollo

## Propósito

Verificar que una planilla de Google Sheets (propia o de un tercero, ej. la de Jona en el traspaso futuro) tenga la estructura correcta antes de conectarla al bot.

## Alcance previsto

- Revisar que existan las 4 pestañas: `Gastos`, `Cierres`, `Obras`, `Config`
- Revisar que cada pestaña tenga las columnas exactas y en el orden definido en `docs/SHEETS_SCHEMA.md`
- Reportar columnas faltantes, de más, o en orden distinto
- Sugerir o aplicar la corrección (agregar headers faltantes)

## Cuándo usarla

- Antes de conectar una planilla nueva al bot por primera vez
- Durante el traspaso de credenciales/planilla a la cuenta de Jona (ver `docs/SETUP.md`)

## Notas

Esta skill todavía no tiene implementación. Crear el contenido cuando se arranque la fase de construcción de workflows (ver `MEMORY.md` → Próximos pasos).
