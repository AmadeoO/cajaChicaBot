# MEMORY.md

> Este archivo se SOBRESCRIBE, no se acumula. Refleja siempre el estado más reciente.

## Estado actual

`bot-router` y `cargar-gasto` ya fueron importados a n8n Cloud y conectados entre sí (nodo "Cargar gasto" tipo Execute Workflow → workflow "cargar-gasto"). El trial de n8n Cloud se terminó (29/06/2026): el Telegram Trigger tira "Your trial has ended". Aún no se probó el flujo end-to-end. Decisión: migrar a n8n LOCAL con Docker + ngrok para seguir probando gratis ahora; Oracle Cloud (self-hosted 24/7) queda para más adelante, sin cambios.

## Última sesión (29/06/2026)

- Se confirmó que `bot-router` y `cargar-gasto` están conectados correctamente vía nodo Execute Workflow (aunque el JSON local en `workflows/bot-router.json` quedó desactualizado con el placeholder `PEGAR_ID_WORKFLOW_CARGAR_GASTO` — en la instancia real de n8n Cloud sí estaba bien seteado)
- El trial de n8n Cloud terminó, bloqueando el Telegram Trigger
- Se decidió migrar a n8n local (Docker) + ngrok para pruebas, en vez de saltar directo a Oracle Cloud
- Se armó un prompt autocontenido para que el usuario haga la instalación manual (Docker, ngrok, recrear credenciales, reimportar workflows) con otra herramienta (Gemini) y ahorrar tokens en esta sesión — guardado en scratchpad, no en el repo
- Pendiente: el usuario vuelve a reportar resultado/errores de la instalación local para retomar juntos

## Sesión anterior (15/06/2026)

- Se inicializó el repo git del proyecto y se subió a GitHub: https://github.com/AmadeoO/cajaChicaBot (rama `main`)
- `.claude/skills/n8n-skills-main/` (plugin de terceros, con varios .zip) quedó excluido vía `.gitignore` — no es parte del proyecto
- Se explicó en detalle cómo conectar `bot-router` y `cargar-gasto` vía el nodo Execute Workflow (elegir el workflow importado desde el dropdown "From list", o pegar su ID manualmente)
- Se entregó un checklist de verificación de n8n (credenciales asignadas, pestañas re-seleccionadas, conexión entre workflows, activación, prueba real) — pendiente de que el usuario lo recorra

## Sesión anterior (12/06/2026)

- Se resolvió el bloqueo de Google: las cuentas nuevas de GCP no permiten crear claves de cuenta de servicio (`iam.disableServiceAccountKeyCreation`). Se cambió a credencial **OAuth2** ("Sign in with Google") para Google Sheets en n8n — decisión registrada en `docs/DECISIONES.md`, pasos actualizados en `docs/SETUP.md`
- Las credenciales de Telegram y Google Sheets ya están configuradas y funcionando en n8n
- Se completó la planilla real (`documentId` `1_BMjycETLIpPhjQXHc4dFKkCa5fg7gYuvs7GejXYrYs`): 5 pestañas con headers, `Config` con `usuarios_autorizados`/`categorias_facturado`/`timezone` cargados, y `Obras` con al menos una obra `activa`. ID ya pegado en `bot-router.json` y `cargar-gasto.json`

## Próximos pasos

- [ ] Terminar instalación local de n8n (Docker + ngrok), recrear credenciales (Telegram API, Google Sheets OAuth2) y reimportar `bot-router.json` + `cargar-gasto.json` — el usuario lo está haciendo de forma manual con Gemini para ahorrar tokens, falta que reporte resultado/errores
- [ ] Probar el flujo completo de carga de gasto end-to-end en Telegram (local)
- [ ] Construir `cierre-manual`, `ver-gastos`, `anular-gasto` (placeholders restantes)
- [ ] Levantar VM en Oracle Cloud y correr n8n con Docker (pasar de trial a self-hosted, habilita API/MCP completo)

## Notas sueltas

- Repo: https://github.com/AmadeoO/cajaChicaBot (rama `main`)
- Spreadsheet ID: `1_BMjycETLIpPhjQXHc4dFKkCa5fg7gYuvs7GejXYrYs` (ya pegado en `documentId` de `bot-router.json` y `cargar-gasto.json`)
- Token del bot de Telegram de prueba: (completar cuando se cree — NO subir a git, usar credenciales de n8n)
- Usuario de prueba: vos (dueño del repo). Cuenta de Jona se conecta después (ver `docs/SETUP.md`, sección traspaso)
- n8n: por ahora seguís en Cloud trial. Camino B (import JSON) funciona igual ahí. Migrar a self-hosted Oracle queda para cuando termine el trial o se necesite producción 24/7
