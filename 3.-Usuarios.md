`feat: API de registro de usuarios con hash de contraseña`

Poder dar de alta usuarios desde el front, sin depender de scripts ni datos sembrados a mano.

| Método | Ruta | Códigos |
|---|---|---|
| GET | `/api/usuarios` | 200 |
| GET | `/api/usuarios/{id}` | 200, 404 |
| POST | `/api/usuarios` | 201, 400, 409 |

- Contraseña hasheada con `PasswordHasher<Usuario>` (PBKDF2), disponible en el framework compartido sin paquete extra
- `UsuarioDto` no expone `PasswordHash`; la contraseña en claro no se persiste ni se registra
- Email normalizado a minúsculas antes de guardar, para que el índice único no distinga mayúsculas
- Email duplicado devuelve 409 capturando la violación del índice único

Sin login ni JWT todavía: eso va en el entregable 6. El `GET` de listado es temporal y se restringirá cuando cada usuario solo pueda consultarse a sí mismo.
