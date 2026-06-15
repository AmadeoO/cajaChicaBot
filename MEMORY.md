# MEMORY.md

> Este archivo se SOBRESCRIBE, no se acumula. Refleja siempre el estado más reciente.

## Estado actual

En construcción de workflows. `bot-router` (v1) y `cargar-gasto` (v1) ya están generados como JSON importable, y la planilla + bot de Telegram + credenciales ya están listos. Próximo paso: importar ambos workflows en n8n y probar el flujo end-to-end.

## Última sesión (15/06/2026)

- Se inicializó el repo git del proyecto y se subió a GitHub: https://github.com/AmadeoO/cajaChicaBot (rama `main`)
- `.claude/skills/n8n-skills-main/` (plugin de terceros, con varios .zip) quedó excluido vía `.gitignore` — no es parte del proyecto
- Se explicó en detalle cómo conectar `bot-router` y `cargar-gasto` vía el nodo Execute Workflow (elegir el workflow importado desde el dropdown "From list", o pegar su ID manualmente)
- Se entregó un checklist de verificación de n8n (credenciales asignadas, pestañas re-seleccionadas, conexión entre workflows, activación, prueba real) — pendiente de que el usuario lo recorra

## Sesión anterior (12/06/2026)

- Se resolvió el bloqueo de Google: las cuentas nuevas de GCP no permiten crear claves de cuenta de servicio (`iam.disableServiceAccountKeyCreation`). Se cambió a credencial **OAuth2** ("Sign in with Google") para Google Sheets en n8n — decisión registrada en `docs/DECISIONES.md`, pasos actualizados en `docs/SETUP.md`
- Las credenciales de Telegram y Google Sheets ya están configuradas y funcionando en n8n
- Se completó la planilla real (`documentId` `1_BMjycETLIpPhjQXHc4dFKkCa5fg7gYuvs7GejXYrYs`): 5 pestañas con headers, `Config` con `usuarios_autorizados`/`categorias_facturado`/`timezone` cargados, y `Obras` con al menos una obra `activa`. ID ya pegado en `bot-router.json` y `cargar-gasto.json`

## Próximos pasos

- [ ] Importar `bot-router.json` y `cargar-gasto.json` en n8n, asignar las credenciales OAuth2/Telegram en cada nodo, y pegar el ID de `cargar-gasto` en el nodo `Cargar gasto` de `bot-router`
- [ ] Probar el flujo completo de carga de gasto end-to-end en Telegram
- [ ] Construir `cierre-manual`, `ver-gastos`, `anular-gasto` (placeholders restantes)
- [ ] Levantar VM en Oracle Cloud y correr n8n con Docker (pasar de trial a self-hosted, habilita API/MCP completo)

## Notas sueltas

- Repo: https://github.com/AmadeoO/cajaChicaBot (rama `main`)
- Spreadsheet ID: `1_BMjycETLIpPhjQXHc4dFKkCa5fg7gYuvs7GejXYrYs` (ya pegado en `documentId` de `bot-router.json` y `cargar-gasto.json`)
- Token del bot de Telegram de prueba: (completar cuando se cree — NO subir a git, usar credenciales de n8n)
- Usuario de prueba: vos (dueño del repo). Cuenta de Jona se conecta después (ver `docs/SETUP.md`, sección traspaso)
- n8n: por ahora seguís en Cloud trial. Camino B (import JSON) funciona igual ahí. Migrar a self-hosted Oracle queda para cuando termine el trial o se necesite producción 24/7
