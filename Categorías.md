`feat: API de categorías con PostgreSQL, EF Core y Swagger UI`

Clasificar los movimientos y distinguir gastos de ingresos.

| Método | Ruta | Códigos |
|---|---|---|
| GET | `/api/categorias?tipo=` | 200 |
| GET | `/api/categorias/{id}` | 200, 404 |
| POST | `/api/categorias` | 201, 400, 409 |
| PUT | `/api/categorias/{id}` | 204, 400, 404, 409 |
| DELETE | `/api/categorias/{id}` | 204, 404, 409 |

- Enum `TipoMovimiento` (Gasto / Ingreso) en `Categoria`
- FK hacia `Categoria` en `Restrict`: borrar una categoría en uso devuelve 409
- Cambiar el tipo de una categoría con transacciones devuelve 409
- Índices únicos en `Usuario.Email` y `Categoria.Nombre`
