`feat: API de resumen con balance y totales por categoría`

Responder en qué se va la plata y si sobró a fin de mes.

| Método | Ruta | Devuelve |
|---|---|---|
| GET | `/api/resumen/mensual?anio=&mes=&usuarioId=&offsetHoras=` | total ingresos, total gastos, balance y cantidad |
| GET | `/api/resumen/por-categoria?desde=&hasta=&tipo=&usuarioId=` | total, cantidad y porcentaje por categoría |
| GET | `/api/resumen/evolucion?meses=&usuarioId=&offsetHoras=` | serie mensual, con los meses vacíos en cero |

- Todos aceptan `offsetHoras` para agrupar en la zona del usuario y no en UTC
- Las agregaciones se resuelven con `GROUP BY` en PostgreSQL; en C# solo quedan los porcentajes y el relleno de meses, sobre resultados ya acotados
- `por-categoria` usa `tipo=Gasto` por defecto y calcula los porcentajes sobre el total de ese tipo
- `evolucion` recorta `meses` a un máximo de 36