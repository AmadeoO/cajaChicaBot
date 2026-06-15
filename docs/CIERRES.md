# CIERRES.md

## Cierre automático

- Cron en n8n: viernes 20:00 hs `America/Argentina/Buenos_Aires`
- Rango: lunes 00:00 a viernes 23:59 de la semana en curso
- Graba en pestaña `Cierres` con `Generado por: automático`
- Notifica por Telegram a todos los usuarios autorizados

## Cierre manual (comandos)

| Comando | Rango calculado |
|---|---|
| `/cierre` | Semana actual (lunes a hoy) |
| `/cierre semana23` | Semana ISO 23 del año en curso |
| `/cierre enero` | Mes enero del año en curso |
| `/cierre enero 2025` | Mes enero del año especificado |
| `/cierre 2025` | Año completo 2025 |
| `/cierre 01/01/2025 31/01/2025` | Rango personalizado |

## Cálculo de totales

Para cualquier rango (automático o manual):
1. Filtrar filas de `Gastos` donde `Fecha` esté dentro del rango y `Estado = confirmado`
2. Sumar `Monto` donde `Tipo = Facturado` → columna `Facturado` de Cierres
3. Sumar `Monto` donde `Tipo = No facturado` → columna `No facturado` de Cierres
4. `Total = Facturado + No facturado`
5. `Cant. gastos` = cantidad de filas incluidas
6. Si no hay filas → no grabar, responder "No hay gastos registrados en ese período"
