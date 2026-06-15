# FLUJOS_N8N.md

## Arquitectura general

```
Telegram (usuario)
   │
   ▼
n8n: Telegram Trigger (webhook)
   │
   ▼
n8n: Switch/Router (según mensaje, callback_data o comando)
   │
   ├─► Flujo "Cargar gasto" ──► Google Sheets (append en pestaña Gastos)
   │
   ├─► Flujo "Cierre manual" ──► Google Sheets (lee Gastos, calcula, append en Cierres)
   │
   └─► Flujo "Ver gastos" ──► Google Sheets (lee últimas filas) ──► Telegram (responde)

n8n: Cron Trigger (viernes 20:00 ART)
   │
   ▼
Flujo "Cierre automático" ──► Google Sheets ──► Telegram (notifica a usuarios)
```

---

## Workflows necesarios

| Workflow | Trigger | Resumen |
|---|---|---|
| `bot-router` | Telegram Trigger | Recibe todo mensaje/callback, decide qué sub-flujo ejecutar según estado de conversación |
| `cargar-gasto` | Llamado desde router | Maneja el flujo paso a paso de carga de gasto |
| `cierre-manual` | Comando `/cierre...` | Calcula y graba un cierre a pedido |
| `cierre-automatico` | Cron (viernes 20:00 ART) | Calcula semana actual, graba cierre, notifica por Telegram |
| `ver-gastos` | Comando o botón "Ver gastos" | Lee últimas filas de Gastos y responde |
| `anular-gasto` | Comando `/anular <ID>` | Busca el gasto por ID, pide confirmación y marca `Estado = anulado` |
| `leer-obras` | Sub-workflow reutilizable | Devuelve lista de obras activas desde la pestaña Obras |

**Nota sobre estado de conversación:** n8n no mantiene estado nativo entre mensajes de Telegram. Decidir entre:
- Tabla de estado simple en Google Sheets (o Redis/DB si n8n self-hosted lo permite)
- Nodo "Wait" de n8n para pausar el workflow hasta la próxima respuesta del usuario

Esto se define en la primera sesión de construcción del workflow `bot-router`.

---

## Flujo conversacional completo

```
Usuario: /start o cualquier mensaje
  └─> Bot: "¿Qué querés registrar?" [Gasto] [Cierre] [Ver gastos]

[Gasto]
  └─> "¿Facturado o no facturado?" [Facturado] [No facturado]
        ├─ [Facturado]
        │     └─> "¿Tipo de gasto?" [Combustible] [Materiales] [Herramientas] [Otro]
        │           └─> "¿Monto?" (usuario escribe número)
        └─ [No facturado]
              └─> "¿Descripción?" (usuario escribe texto corto)
                    └─> "¿Monto?" (usuario escribe número)
  └─> "¿A qué obra?" [Obra Norte] [Obra Sur] [Obra Centro] [Gasto general]
        (lista leída dinámicamente desde pestaña Obras, solo activas)
  └─> Resumen: "Combustible — $12.400 — Obra Norte — Facturado. ¿Confirmar?" [✅ Confirmar] [✏️ Corregir]
        ├─ [Confirmar] → Google Sheets append → "✅ Guardado"
        └─ [Corregir] → vuelve al inicio del flujo

[Cierre]
  └─> "¿Qué período?" [Esta semana] [Semana anterior] [Ingresar manualmente]
        └─> calcula totales y los agrega a pestaña Cierres

[Ver gastos]
  └─> Bot responde con los últimos 10 gastos en texto

[Anular gasto]
  └─> Usuario: /anular <ID> (ej: /anular 007)
  └─> Bot busca la fila en Gastos por ID
        ├─ No existe → "No encontré el gasto con ID 007"
        └─ Existe → muestra resumen: "Combustible — $12.400 — Obra Norte — 02/06/2025. ¿Anular?" [✅ Confirmar] [❌ Cancelar]
              ├─ [Confirmar] → cambia columna Estado a `anulado` → "✅ Gasto anulado"
              └─ [Cancelar] → "Operación cancelada"
```

**Nota:** no se borra la fila ni se permite editar campos puntuales (monto, obra, etc.) desde el bot. Para correcciones simples: anular + cargar de nuevo. Para modificaciones más extensas o no contempladas, el usuario edita directamente la planilla de Google Sheets.

---

## Multi-usuario

- Whitelist de `user_id` de Telegram, guardada en pestaña Config o como credencial/variable de n8n
- Si un usuario no autorizado escribe, el bot responde: "No tenés acceso. Pedile al admin que te agregue."
- Pestaña Gastos guarda `Usuario` (first_name) y `UserID` (numérico) para auditoría
- Sin roles diferenciados por ahora — todos los autorizados tienen los mismos permisos

---

## Manejo de errores esperados

| Situación | Comportamiento |
|---|---|
| Google Sheets no disponible | El workflow responde "No pude guardar, intentá de nuevo en unos segundos" |
| Usuario ingresa texto donde se espera número | Bot responde "Ingresá solo el número, sin puntos ni símbolos. Ej: 12400" |
| Usuario cancela a mitad del flujo | Comando `/cancelar` reinicia el estado y vuelve al menú principal |
| Obra desactivada entre que se inicia y termina el flujo | Se vuelve a leer la lista de obras al momento de elegir |
| Cierre en período sin gastos | Bot avisa "No hay gastos registrados en ese período" y no graba en la planilla |
| `/anular <ID>` con ID inexistente o ya anulado | Bot avisa "No encontré el gasto con ID XXX" o "Ese gasto ya está anulado" |
