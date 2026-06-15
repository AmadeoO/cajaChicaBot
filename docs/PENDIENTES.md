# PENDIENTES.md

## Preguntas abiertas para Jona

- [ ] Categorías de gastos facturados además de Combustible (Materiales, Herramientas, Viáticos, Otro, etc.)
- [ ] Lista inicial de obras activas
- [ ] `user_id` de Telegram de Jona (se obtiene con @userinfobot)
- [ ] Si habrá más usuarios desde el arranque o solo Jona por ahora

## Workflows pendientes de construir

- [ ] `cierre-manual` (comandos `/cierre`, `/cierre semana23`, `/cierre enero`, `/cierre 2026` — ver `FLUJOS_N8N.md` y `CIERRES.md`)
- [ ] `ver-gastos` (botón "Ver gastos" / comando `/vergastos`)
- [ ] `anular-gasto` (comando `/anular <ID>`)

Los 3 quedan como nodos `NoOp` placeholder en `bot-router.json`, listos para reemplazar por `Execute Workflow` cuando se construyan.

## Setup pendiente en n8n

- [ ] Importar `bot-router.json` y `cargar-gasto.json` en n8n, conectar credenciales (Telegram + Google Sheets service account) y pegar el `documentId` real en los nodos Google Sheets

## Fuera de alcance en v1

- Adjuntar foto de factura al gasto
- Reportes mensuales con gráficos
- Editar campos específicos de un gasto ya cargado (ej. cambiar solo el monto) — para eso: anular + cargar de nuevo, o editar directamente en Google Sheets
- Dashboard web separado
- Exportar a PDF
- Notificaciones por presupuesto excedido por obra

## Incluido en v1 (no fuera de alcance)

- ✅ Anular un gasto mal cargado (comando `/anular <ID>`, ver `FLUJOS_N8N.md`)
