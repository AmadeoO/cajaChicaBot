# CLAUDE.md — Bot de gastos caja chica (Telegram + n8n + Google Sheets)

Proyecto: bot de Telegram para registrar gastos de caja chica, orquestado con n8n, datos en Google Sheets.

**Resumen en una línea:** el usuario carga gastos por botones de Telegram (facturado/no facturado, categoría, monto, obra), n8n escribe cada registro en Google Sheets, y genera cierres semanales automáticos (viernes 20hs ART) o manuales (`/cierre`, `/cierre enero`, etc.).

---

## ⚠️ Al iniciar cualquier sesión

1. Leer `MEMORY.md` primero — tiene el estado actual, qué se hizo en la última sesión y los próximos pasos
2. Partir de ahí. Solo abrir otros archivos si la tarea lo requiere (ver tabla abajo)

---

## Estructura del proyecto

```
gastos-bot/
├── CLAUDE.md          ← este archivo (raíz, se lee siempre)
├── MEMORY.md          ← bitácora (raíz, se lee siempre)
├── docs/              ← archivos de referencia, a demanda
│   ├── DECISIONES.md
│   ├── SHEETS_SCHEMA.md
│   ├── FLUJOS_N8N.md
│   ├── CIERRES.md
│   ├── SETUP.md
│   ├── PENDIENTES.md
│   └── TOOLS.md
├── .claude/skills/    ← skills del proyecto (n8n-workflow-builder, sheets-schema-validator)
└── workflows/         ← exports JSON de workflows de n8n (a futuro)
```

## Archivos de contexto

| Archivo | Contenido | Cuándo leerlo |
|---|---|---|
| `MEMORY.md` | Estado actual, última sesión, próximos pasos, notas sueltas | **Siempre, al iniciar una sesión** |
| `docs/DECISIONES.md` | Tabla de decisiones de diseño y arquitectura, con motivos | Si surge duda de "por qué elegimos X" o antes de cambiar algo estructural |
| `docs/SHEETS_SCHEMA.md` | Columnas exactas de las 4 pestañas (Gastos, Cierres, Obras, Config) | Al trabajar en nodos de Google Sheets o definir/leer datos |
| `docs/FLUJOS_N8N.md` | Lista de workflows necesarios + flujo conversacional completo | Al crear o modificar cualquier workflow de n8n |
| `docs/CIERRES.md` | Lógica de cierres automáticos y manuales, tabla de comandos | Al trabajar en el cron o en `/cierre` |
| `docs/SETUP.md` | Pasos de instalación: Telegram, GCP, Oracle Cloud, n8n | Solo durante setup inicial o troubleshooting de infraestructura |
| `docs/TOOLS.md` | MCPs/skills necesarias y su rol en el proyecto | Al configurar el entorno de desarrollo o agregar una integración nueva |
| `docs/PENDIENTES.md` | Preguntas abiertas para Jona + roadmap fuera de v1 | Al planificar próximos pasos o antes de agregar una feature nueva |

---

## Instrucciones de sesión

1. **Al iniciar:** leer `MEMORY.md` primero y partir del último estado/flujo registrado ahí — no asumir contexto de memoria, ni repreguntar lo que ya está resuelto en otros archivos.
2. **Durante el trabajo:** si surge una decisión nueva de diseño, registrarla en `DECISIONES.md` (no en `MEMORY.md`).
3. **Al finalizar un hito importante** (workflow terminado, decisión grande, bloqueo encontrado): actualizar `MEMORY.md` — sobrescribir "Última sesión" y "Próximos pasos", no acumular.
4. **Si algo queda roto o a mitad de camino** al cerrar la sesión, anotarlo explícitamente en "Próximos pasos" de `MEMORY.md` para que la siguiente sesión no pierda tiempo redescubriéndolo.

---

## Convención de trabajo

- Este archivo se carga siempre. Los demás, solo a demanda — mencionarlos por nombre en el mensaje.
- Cada vez que se tome una decisión nueva, se actualiza `DECISIONES.md` (no este archivo).
- Si algo de v1 cambia, reflejarlo también en `PENDIENTES.md` (sección "fuera de alcance").
