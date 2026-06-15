# SHEETS_SCHEMA.md

Estructura exacta de la planilla de Google Sheets. 4 pestañas.

---

## Pestaña: `Gastos`

| Columna | Nombre | Tipo | Notas |
|---|---|---|---|
| A | ID | string | Auto-incremental `001`, `002`... |
| B | Fecha | date | `DD/MM/YYYY` |
| C | Hora | time | `HH:MM` |
| D | Tipo | string | `Facturado` / `No facturado` |
| E | Categoría | string | Combustible, Materiales, etc. (solo facturados) |
| F | Descripción | string | Texto libre. Obligatorio para no facturados |
| G | Monto | number | Sin signo ni símbolo. Ej: `12400` |
| H | Obra | string | Nombre de la obra o `Gasto general` |
| I | Usuario | string | `first_name` de Telegram |
| J | UserID | number | `telegram_user_id` (auditoría) |
| K | Estado | string | `confirmado` / `anulado` |

---

## Pestaña: `Cierres`

| Columna | Nombre | Tipo | Notas |
|---|---|---|---|
| A | ID | string | `CIE-001`, `CIE-002`... |
| B | Período | string | `Semana 23`, `Enero 2026`, `2026` |
| C | Desde | date | Primer día del período |
| D | Hasta | date | Último día del período |
| E | Facturado | number | Suma de gastos facturados |
| F | No facturado | number | Suma de gastos no facturados |
| G | Total | number | E + F |
| H | Cant. gastos | number | Filas incluidas |
| I | Generado por | string | `automático` o nombre de usuario |
| J | Fecha generación | datetime | Cuándo se ejecutó el cierre |

---

## Pestaña: `Obras`

| Columna | Nombre | Tipo | Notas |
|---|---|---|---|
| A | Código | string | `OBR-01`, `OBR-02`... |
| B | Nombre | string | El que aparece en el bot |
| C | Estado | string | `activa` / `inactiva` — se edita a mano |
| D | Responsable | string | Opcional |

---

## Pestaña: `Estado`

Tabla de estado de conversación, usada por `bot-router` para saber en qué paso del flujo está cada usuario (ver `FLUJOS_N8N.md`, nota sobre estado de conversación y `DECISIONES.md`).

| Columna | Nombre | Tipo | Notas |
|---|---|---|---|
| A | UserID | number | `telegram_user_id`, clave única (una fila por usuario) |
| B | Paso | string | Paso actual del flujo, ej. `esperando_tipo`, `esperando_monto`, `esperando_obra`, `esperando_confirmacion` |
| C | Datos | string (JSON) | Datos parciales acumulados, ej. `{"tipo":"Facturado","categoria":"Combustible","monto":12400}` |
| D | Última actualización | datetime | Para limpiar estados abandonados (ej. >24hs sin actividad) |

---

## Pestaña: `Config` *(opcional)*

| Clave | Valor | Notas |
|---|---|---|
| `usuarios_autorizados` | `123456789,987654321` | IDs de Telegram separados por coma |
| `categorias_facturado` | `Combustible,Materiales,Herramientas,Otro` | Editables |
| `timezone` | `America/Argentina/Buenos_Aires` | Para cierres automáticos |

---

## Headers listos para copiar/pegar

Al crear la planilla, pegar cada fila como encabezado (fila 1) de su pestaña correspondiente.

**Gastos**
```
ID	Fecha	Hora	Tipo	Categoría	Descripción	Monto	Obra	Usuario	UserID	Estado
```

**Cierres**
```
ID	Período	Desde	Hasta	Facturado	No facturado	Total	Cant. gastos	Generado por	Fecha generación
```

**Obras**
```
Código	Nombre	Estado	Responsable
```

**Estado**
```
UserID	Paso	Datos	Última actualización
```

**Config** (filas, no headers — col. A = Clave, col. B = Valor)
```
usuarios_autorizados	(completar con tu user_id de Telegram)
categorias_facturado	Combustible,Materiales,Herramientas,Otro
timezone	America/Argentina/Buenos_Aires
```


