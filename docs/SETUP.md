# SETUP.md

## 1. Crear el bot en Telegram

1. Abrir @BotFather en Telegram
2. `/newbot` → nombre → username (termina en `bot`)
3. Copiar el token y crear la credencial "Telegram API" en n8n

## 2. Crear credenciales de Google (OAuth2)

1. En n8n, crear una credencial nueva de tipo "Google Sheets OAuth2 API"
2. Click en "Sign in with Google"
3. Loguearse con la cuenta de Google que es dueña de la planilla y dar los permisos solicitados
4. Guardar la credencial — queda lista para usar en todos los nodos `Google Sheets`

> Nota (opcional): si la planilla pertenece a otra cuenta distinta a la que hizo login OAuth2, hay que compartirla con esa cuenta (rol: Editor). Si es la misma cuenta, no hace falta compartir nada.

> Por qué OAuth2 y no cuenta de servicio: Google bloquea por política (`iam.disableServiceAccountKeyCreation`) la creación de claves de cuenta de servicio en cuentas/proyectos nuevos de GCP. OAuth2 evita todo el flujo de GCP. Ver `DECISIONES.md`.

## 3. Crear la planilla

1. Crear Google Sheet con pestañas: `Gastos`, `Cierres`, `Obras`, `Config`
2. Agregar headers de cada pestaña (ver `SHEETS_SCHEMA.md`)
3. Copiar el ID de la URL (se usa en los nodos de Google Sheets de n8n)
4. Agregar al menos una obra en pestaña Obras con estado `activa`

## 4. n8n local (Windows, para pruebas) — Docker + ngrok

### Primera vez
```
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
docker update --restart unless-stopped n8n
```
Abrir http://localhost:5678 y completar el setup inicial (crear usuario/contraseña).

### Cada vez que se reinicia la PC
```
docker start n8n
ngrok http 5678
```
Ngrok da una URL nueva tipo `https://abc123.ngrok-free.app` — actualizar el webhook en el nodo Telegram Trigger de `bot-router`.

### Arranque automático
- Docker Desktop: Settings → General → "Start Docker Desktop when you log in" ✓
- Con `--restart unless-stopped` el contenedor `n8n` arranca solo cuando Docker arranca

> Esta configuración es solo para pruebas locales. Para producción 24/7 ver sección 5 (Oracle Cloud).

## 5. n8n — Self-hosted en Oracle Cloud Free Tier

1. Crear cuenta en [Oracle Cloud](https://cloud.oracle.com) (Free Tier — no caduca)
2. Crear una VM "Always Free" (Ampere A1, 1-4 OCPU / 6-24 GB RAM según disponibilidad)
3. Instalar Docker + Docker Compose en la VM
4. Levantar n8n con docker-compose (imagen oficial `n8nio/n8n`)
5. Configurar dominio/subdominio + HTTPS (Caddy o Nginx + Let's Encrypt) para que el webhook de Telegram funcione correctamente
6. Importar/crear los workflows listados en `FLUJOS_N8N.md`
7. Activar el Cron de cierre automático (requiere que la VM esté siempre encendida — no usar opciones con sleep/hibernación)

## Traspaso de credenciales a cuenta de Jona (futuro)

1. Jona crea su propio proyecto en GCP y descarga su JSON de cuenta de servicio
2. Compartir su planilla con el email de su cuenta de servicio
3. En n8n: crear/editar la credencial de Google Sheets con el nuevo JSON
4. Reasignar la credencial en los nodos de Google Sheets si es necesario
5. No requiere tocar la lógica de los workflows
