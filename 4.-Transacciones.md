`feat: API de transacciones con filtros y paginación`

Registrar cada gasto o ingreso y consultar el historial sin traer todo.

| Método | Ruta | Códigos |
|---|---|---|
| GET | `/api/transacciones` | 200 |
| GET | `/api/transacciones/{id}` | 200, 404 |
| POST | `/api/transacciones` | 201, 400 |
| PUT | `/api/transacciones/{id}` | 204, 400, 404 |
| DELETE | `/api/transacciones/{id}` | 204, 404 |

Filtros del listado: `desde`, `hasta`, `categoriaId`, `tipo`, `pagina`, `tamano`.

Decisiones a resolver:

- **Paginación obligatoria**: el listado crece sin techo. Respuesta `{ items, total, pagina, tamano }`
- El filtro por rango de fechas es lo que justifica el índice `(UsuarioId, Fecha)`; verificar con `EXPLAIN` que lo use
- `Fecha` siempre en UTC, o Npgsql rechaza el `timestamptz`
- Validar que la categoría exista antes de insertar, para no devolver un 500 por violación de FK
- `Monto` mayor que cero; el tipo lo define la categoría
- El `UsuarioId` se recibe en el DTO de entrada y se valida contra `Usuarios`; pasará a salir del token en el entregable 6