# MEMORY.md

> Este archivo se SOBRESCRIBE, no se acumula. Refleja siempre el estado más reciente.

## Estado actual

Flujo de carga de gasto funcionando end-to-end. El usuario puede registrar un gasto desde Telegram (tipo → categoría → monto → descripción → obra → confirmación). Bot-router y cargar-gasto estables.

## Última sesión (05/08/2026)

**Lo que quedó funcionando (sesión anterior, 07/07/2026):**
- Botones dinámicos de inline keyboard funcionando — se reemplazó el nodo Telegram de cargar-gasto por un patrón **Code node "Armar payload" → HTTP Request** (Raw body, Content-Type: application/json). Esto permite enviar `tecladoRows` dinámico desde "Procesar paso".
- `cargar-gasto`: switch corregido para reconocer `callback_data: 'facturado'` y `'no_facturado'` (los valores que el usuario configuró en los botones).
- `bot-router`: "Determinar paso" actualizado — `menu_gasto` agregado a `esReinicio`, así cada vez que el usuario toca "Gasto" desde el menú el flujo arranca desde cero sin importar el paso guardado en Estado.
- `bot-router`: eliminada la línea "This message was sent automatically with n8n" — se reemplazaron los nodos Telegram "Enviar menú principal" y "Responder sin acceso" por el mismo patrón Code + HTTP Request.
- Flujo completo probado: gasto registrado correctamente en Google Sheets.

**Patrón establecido para enviar mensajes Telegram:**
Siempre usar Code node + HTTP Request (nunca el nodo Telegram de n8n, que agrega attribution y no soporta teclados dinámicos).

```javascript
// Code node "Armar payload" / "Armar menu"
return {
  payload: JSON.stringify({
    chat_id: ...,
    text: ...,
    reply_markup: { inline_keyboard: [...] }  // solo si hay botones
  })
};
// HTTP Request: Raw body, Content-Type: application/json, Body: {{ $json.payload }}
```

**Esta sesión (05/08/2026) — cacheo de Sheets implementado, sin probar aún:**
- Diagnóstico de lentitud en Telegram: cada tap de botón disparaba hasta 5 lecturas a Google Sheets en cadena (`bot-router`: Config/whitelist + Estado; `cargar-gasto`: Categorías + Obras + Gastos), cada una con latencia de red — ese era el sospechoso principal, no ngrok ni Telegram.
- Implementado cacheo con **n8n Static Data** (`$getWorkflowStaticData('global')`, TTL 5 min) en `bot-router` (whitelist) y `cargar-gasto` (Categorías, Obras). Patrón por valor cacheado: `Cache X?` (Code) → IF fresco → si sí, va directo a un NoOp "X Resuelta"; si no, corre el nodo Sheets original → `Guardar Cache X` (Code, escribe en static data) → mismo NoOp. `Procesar paso` y `Chequear whitelist` ahora leen del NoOp resuelto, no del nodo Sheets crudo. Detalle completo en `docs/DECISIONES.md`.
- **`Estado` y `Gastos` (conteo para próximo ID) quedaron sin cachear a propósito** — cambian en cada ejecución, cachearlos rompería el flujo.
- Los cambios están en los JSON de `workflows/` pero **todavía no se importaron a la instancia real de n8n ni se probaron**. Falta: importar ambos workflows (Import from File, sobrescribiendo los existentes), volver a pegar credenciales si n8n las pide, y probar el flujo completo de nuevo.

**Error conocido (no bloqueante):**
- Quota de Google Sheets: "Read requests per minute per user exceeded". Ocurre solo al testear seguido. Se resetea en 1 minuto. No es problema en producción, y el cacheo nuevo debería reducir bastante la frecuencia de este error.

## Próximos pasos

- [ ] **Importar los workflows actualizados a n8n** (`workflows/bot-router.json` y `workflows/cargar-gasto.json`) y volver a probar el flujo completo de carga de gasto — verificar que el cacheo funciona (categorías/obras/whitelist se leen de Sheets solo la primera vez en 5 min) y medir si Telegram responde más rápido.
- [ ] Si el cacheo no alcanza, medir cuánto tarda cada nodo individualmente (n8n muestra el tiempo de ejecución por nodo) para descartar otras causas (ngrok, recursos del contenedor Docker).
- [ ] Verificar que "Append Gastos" en cargar-gasto tiene credenciales OAuth2/service account correctas y graba bien (probar con un gasto real y chequearlo en la hoja).
- [ ] Construir `cierre-manual`, `ver-gastos`, `anular-gasto` (placeholders en bot-router).
- [ ] Levantar VM en Oracle Cloud y correr n8n con Docker (producción 24/7).

## Notas sueltas

- Repo: https://github.com/AmadeoO/cajaChicaBot (rama `main`)
- Spreadsheet ID: `1_BMjycETLIpPhjQXHc4dFKkCa5fg7gYuvs7GejXYrYs`
- Token del bot: guardado en `.env` local (NO en git). Pegado directamente en la URL de los HTTP Request nodes (formato: `https://api.telegram.org/bot[TOKEN]/sendMessage`).
- Usuario de prueba: Amadeo (Telegram ID `8592724401`). Cuenta de Jona se conecta después.
- n8n corriendo local (Docker + ngrok). Migrar a Oracle Cloud queda para producción.
