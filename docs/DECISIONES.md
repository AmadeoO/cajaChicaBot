# DECISIONES.md

Tabla de decisiones de arquitectura y diseño tomadas para el proyecto. No reabrir sin una razón concreta — si cambia algo, agregar una fila nueva con fecha en vez de borrar la anterior.

| Decisión | Opción elegida | Motivo |
|---|---|---|
| Plataforma de chat | Telegram | API gratuita y oficial; permite botones inline |
| Orquestación | n8n (self-hosted) | Sin servidor propio, edición visual, fácil de mantener |
| Planilla | Google Sheets | Acceso fácil, sin instalar nada |
| Conexión a Sheets | Cuenta de servicio GCP (Sheets API) | Estable, sin depender de cuenta personal, gratis para este uso. **SUPERADA, ver fila "Conexión a Google Sheets desde n8n"** |
| UI del bot | Botones inline de Telegram | El usuario no escribe, solo toca |
| Cierres automáticos | Viernes 20:00 hs (hora Argentina, UTC-3) | Pedido explícito del dueño |
| Cierres manuales | Comandos `/cierre`, `/cierre semana23`, `/cierre enero`, `/cierre 2026` | Flexibilidad pedida |
| Multi-usuario | Sí — identificación por `telegram_user_id` | Preparado para uso de Jona + futuros usuarios |
| Obras | Lista en pestaña "Obras" de la planilla | Se gestionan a mano, el flujo las lee dinámicamente |
| Traspaso de credenciales | Variables/credenciales de n8n, no hardcodeadas | Permite pasar de cuenta de prueba a cuenta de Jona sin tocar workflows |
| Hosting de n8n | Self-hosted (Docker) en Oracle Cloud Free Tier | n8n Cloud es pago (~$20-24 USD/mes); Oracle da VM gratis para siempre con recursos suficientes |
| Gestión de contexto | Documentación dividida en archivos por tema (este sistema) | Evitar cargar contexto innecesario, ahorrar tokens |
| Corrección de errores en gastos | Comando `/anular <ID>` (soft-delete, marca `Estado=anulado`) en v1. Edición de campos puntuales NO entra en v1 — se hace directo en Sheets | Anular es simple y mantiene historial; edición in-place complica el flujo del bot innecesariamente |
| Integración Claude ↔ n8n | Sin API/MCP de n8n. Claude genera el JSON del workflow, el usuario lo importa manualmente (`Import from File`) | No requiere API key (no disponible en trial de n8n Cloud); funciona en cualquier versión de n8n |
| Estado de conversación en `bot-router` | Tabla de estado en pestaña `Estado` de Google Sheets (en vez de nodo "Wait") | No agrega infraestructura nueva, cada ejecución queda corta y stateless (fácil de debuggear), maneja multi-usuario por fila, y `/cancelar` es solo resetear la fila. El "Wait" igual requeriría una tabla para saber qué ejecución resumir, pero más compleja y con riesgo de ejecuciones colgadas |
| Conexión a Google Sheets desde n8n | OAuth2 (login con cuenta personal de Google), no cuenta de servicio | Google bloquea por política la creación de claves de cuenta de servicio en cuentas nuevas (`iam.disableServiceAccountKeyCreation`). OAuth2 evita GCP por completo, no requiere clave JSON, y es el mismo método que usará Jona en el traspaso |
| Cacheo de Config/Categorías/Obras (05/08/2026) | n8n Static Data (`$getWorkflowStaticData('global')`), TTL de 5 min, patrón Code+IF+NoOp por valor cacheado (`Cache X?` → IF fresco → NoOp resolver; si no, nodo Sheets original → `Guardar Cache X` → mismo NoOp resolver) | Cada tap de botón hacía hasta 5 lecturas a Sheets en cadena (Config/whitelist en `bot-router`, Categorías+Obras+Gastos en `cargar-gasto`), esto era el principal causante de la lentitud percibida en Telegram. `Estado` y `Gastos` (conteo para ID) NO se cachean porque cambian en cada ejecución. Trade-off: hasta 5 min de desfasaje si se edita `Obras`/`Config` a mano (antes se leía siempre al momento exacto de elegir) |
