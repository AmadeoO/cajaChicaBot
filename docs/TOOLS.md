# TOOLS.md

MCPs, skills y herramientas relevantes para construir y mantener este proyecto. Se actualiza a medida que se agregan integraciones nuevas.

---

## Necesarias

| Herramienta | Para qué | Notas |
|---|---|---|
| **MCP Google Sheets** (o Google Drive con acceso a Sheets) | Leer/escribir filas directamente en la planilla durante desarrollo y debugging, sin entrar a n8n | Útil para probar el esquema de `SHEETS_SCHEMA.md` antes de armar los nodos en n8n |
| **MCP de n8n** | Crear/editar/inspeccionar workflows desde el chat (si existe conector disponible) | Acelera la construcción de los workflows de `FLUJOS_N8N.md` sin cambiar de ventana |
| **MCP/acceso a Telegram Bot API** | Probar mensajes, botones inline y webhooks durante desarrollo | Puede ser vía MCP o simplemente `curl` a la API de Telegram |

---

## A evaluar según necesidad

| Herramienta | Para qué | Cuándo considerarla |
|---|---|---|
| **MCP de filesystem / Git** | Versionar los archivos de `docs/` y exports de workflows de n8n | Si se quiere historial de cambios de los workflows (n8n permite exportar JSON) |
| **MCP de Oracle Cloud / SSH** | Gestionar la VM donde corre n8n (deploy, logs, reinicios) | Cuando se pase de desarrollo local a producción en Oracle |
| **MCP de monitoreo (ej. uptime/logs)** | Verificar que el cron de cierre automático corrió correctamente | Útil después del primer mes en producción, para detectar fallas silenciosas |
| **MCP de calendario** | Si en el futuro se quiere recordar a Jona revisar un cierre o cargar gastos pendientes | Fuera de v1, evaluar si se pide |

---

## Skills personalizadas

| Skill | Ubicación | Para qué |
|---|---|---|
| `n8n-workflow-builder` | `.claude/skills/n8n-workflow-builder/SKILL.md` | Generar JSON de workflows de n8n a partir de la descripción en `docs/FLUJOS_N8N.md`, listos para importar |
| `sheets-schema-validator` | `.claude/skills/sheets-schema-validator/SKILL.md` | Verificar que una planilla nueva (ej. la de Jona) tenga las columnas correctas según `docs/SHEETS_SCHEMA.md` antes de conectarla |

Ambas están como placeholders — desarrollar cuando arranque la fase de construcción de workflows.

---

## Notas de uso de tokens

- No cargar este archivo salvo que se esté configurando una integración nueva o armando el entorno de desarrollo
- Si se agrega un MCP nuevo al proyecto, anotarlo acá con una fila nueva (no en `CLAUDE.md`)
