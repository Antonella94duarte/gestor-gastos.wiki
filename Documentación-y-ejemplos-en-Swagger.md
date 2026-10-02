`docs: documenta respuestas y agrega ejemplos en Swagger`

Que quien abra el Swagger sepa qué devuelve cada endpoint, incluidos los errores.

- `[ProducesResponseType]` en las 5 acciones con todos sus códigos
- `ErrorResponse` tipado en lugar de objetos anónimos
- Ejemplos de request y response vía `IOpenApiSchemaTransformer`
- Título, versión y descripción del documento
- `GenerateDocumentationFile` para que los `/// summary` lleguen a OpenAPI