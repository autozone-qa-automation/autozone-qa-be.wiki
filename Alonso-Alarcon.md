| Librería / Herramienta | Framework   | Finalidad            | Lenguaje   | Pros                                             | Contras                                          | Selección | Justificación                                                                 |
|------------------------|-------------|----------------------|------------|--------------------------------------------------|--------------------------------------------------|-----------|-------------------------------------------------------------------------------|
| React                  | —           | Frontend UI          | JavaScript | Gran comunidad, componentes reutilizables        | Curva de aprendizaje con hooks y estado          | ✅        | Base del frontend, permite construir interfaces dinámicas y escalables        |
| Vite                   | —           | Bundler / Dev server | JavaScript | Extremadamente rápido, ideal para React          | Menos maduro que Webpack en configs complejas    | ✅        | Reemplaza Create React App, mejora el tiempo de desarrollo significativamente |
| Axios                  | —           | Peticiones HTTP      | JavaScript | Simple, interceptores, compatible con React      | Requiere manejo manual de errores                | ✅        | Maneja la comunicación entre el frontend React y la API de Spring Boot        |
| Spring Boot            | Spring      | Backend / API REST   | Java       | Robusto, escalable, muy usado en empresas        | Configuración inicial compleja                   | ✅        | Provee la API REST que consume el frontend, robusto y bien documentado        |
| JPA / Hibernate        | Spring      | ORM (acceso a datos) | Java       | Mapeo automático BD-objeto, reduce SQL manual    | Consultas complejas pueden ser difíciles         | ✅        | Simplifica el acceso a MySQL sin escribir SQL manual en Spring Boot           |
| H2                     | —           | BD para testing      | Java       | Ideal para pruebas, sin instalación              | No apta para producción                          | ✅        | Permite correr pruebas sin depender de MySQL, agiliza el desarrollo local     |
| MySQL                  | —           | Base de datos        | SQL        | Estable, ampliamente soportado, fácil de usar    | Menos flexible que PostgreSQL en algunos casos   | ✅        | Base de datos principal en producción, compatible nativamente con Spring/JPA  |
| Node.js + Express      | Express     | Backend / API REST   | JavaScript | Rápido de montar, mismo lenguaje que el frontend | Menos estructurado sin disciplina                | ❌        | Se descarta porque Spring Boot ya cubre el backend de forma más robusta       |


# 1. Checklist de Base de Datos (ER)

- El modelo está normalizado, sin redundancia entre tablas.
- Cada atributo cuenta con descripción, tipo y dominio en el diccionario de datos.
- Las tablas incluyen campos de auditoría como fecha de creación y modificación.
- Existen índices sobre llaves foráneas y campos usados en filtros frecuentes.
- Las entidades secundarias como Tags y URLs están modeladas como tablas independientes.
- Los tipos de dato son apropiados al contenido (DATETIME, TEXT, VARCHAR).
- El diagrama es legible, con notación clara y llaves primarias subrayadas.

---

# 2. Checklist de Servicios Web (Swagger / OpenAPI)

- Cada endpoint incluye descripción, parámetros y ejemplos de request/response.
- Los schemas se reutilizan mediante referencias en lugar de duplicarse.
- Los endpoints de listado soportan paginación, ordenamiento y filtros.
- Las descargas declaran correctamente Content-Type y header de descarga.
- Los endpoints están agrupados con tags lógicos en Swagger.
- Los nombres de parámetros son consistentes en toda la API.
- El versionado es coherente y la sección Info del contrato está completa.

---

# 3. Checklist de Interfaz de Usuario (Figma)

- Las pantallas de listado tienen un estado vacío con mensaje y acción sugerida.
- Existen indicadores de carga durante operaciones largas.
- Las listas principales incluyen búsqueda, filtrado y ordenamiento.
- Los botones y campos deshabilitados se distinguen visualmente del estado activo.
- Los íconos de acción tienen etiquetas o tooltips que aclaran su función.
- El diseño cumple con contraste, tamaño de texto legible y navegación por teclado.
- Los filtros aplicados se conservan al regresar desde una vista de detalle.