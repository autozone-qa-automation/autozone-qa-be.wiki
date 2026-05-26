---
Checklist Código
---
# Checklist — Código Alineado con el Diseño

- [ ] El flujo de capas `Controller → ServiceImpl → Repository → Mapper` se respeta sin saltos.
- [ ] Los controladores nunca devuelven ni reciben entidades (`@Entity`), siempre usan DTOs (`*Request`, `*Response`).
- [ ] El frontend respeta el flujo arquitectónico `Component → Hook → Service → ApiService → Axios instance`.
- [ ] Las reglas de negocio se ejecutan en el `ServiceImpl` y las excepciones se capturan centralizadas en el `GlobalExceptionHandler`.
- [ ] Las mutaciones se diferencian correctamente: POST usa `*Request` (campos obligatorios) y PUT usa `*UpdateRequest` (campos opcionales).

---

# Checklist — Seguimiento de estándares de codificación

- [ ] El código backend pasa las validaciones de formato automáticas con Spotless y Google Java Format.
- [ ] Los componentes de React utilizan el alias de ruta `@/` configurado en Vite en lugar de rutas relativas complejas.
- [ ] Los DTOs del frontend están tipados explícitamente en la carpeta `src/VOs/` (ej. `User`, `UserRequest`).
- [ ] Las clases backend tienen su única responsabilidad bien definida con anotaciones correctas (`@RestController`, `@Service`, `@Repository`).
- [ ] No existen conflictos de validación en Spring Boot 4 (no se mezcla `@Validated` a nivel de clase con `@Valid @RequestBody` en el mismo controlador).

---

# Checklist — Código Comentado (Javadoc, JSDoc, Swagger, etc)

- [ ] Las interfaces de servicio (`*Service.java`) documentan su contrato usando `@param`, `@return` y `@throws`.
- [ ] Los repositorios que utilizan la anotación `@Query` cuentan con comentarios que explican el propósito de la consulta.
- [ ] La clase `GlobalExceptionHandler` detalla mediante Javadoc los parámetros y los códigos HTTP (ej. 404, 400) de retorno de cada manejador.
- [ ] Las firmas complejas en los hooks y servicios de frontend usan JSDoc para definir parámetros y el formato de la respuesta.
- [ ] Swagger/SpringDoc OpenAPI expone y documenta correctamente todos los endpoints en la ruta `/swagger-ui/index.html`.

---

# Checklist — Baja Complejidad Ciclomática

- [ ] Los controladores están limpios de condicionales (`if/else`, `switch`) o ciclos; solo reciben, validan y delegan.
- [ ] Los mappers (`*Mapper.java`) se limitan a asignar y convertir campos sin incluir reglas o lógica de negocio.
- [ ] La lógica de estado y llamadas a la API en React está delegada a custom hooks, manteniendo los componentes delgados.
- [ ] Los métodos de `*ServiceImpl` son modulares y legibles; la lógica compleja se extrae a funciones privadas más pequeñas.
- [ ] Se evita el uso de bloques `try-catch` para control de flujo en la capa de servicio, delegando los errores al manejador global.

---

# Checklist — No exposición de datos sensibles

- [ ] Los DTOs de salida (`*Response`) omiten explícitamente atributos internos, contraseñas o datos de trazabilidad y auditoría de la base de datos.
- [ ] El manejador de excepciones genérico (500) del `GlobalExceptionHandler` devuelve un mensaje estándar sin filtrar stacktraces o consultas SQL.
- [ ] La configuración `fail-on-unknown-properties=true` en Jackson está activa para evitar la inyección de atributos no permitidos.
- [ ] Las URLs y cadenas de conexión no están hardcodeadas, se cargan dinámicamente desde variables de entorno (`.env`).
- [ ] El código frontend en la rama principal no tiene `console.log()` que expongan tokens JWT, credenciales o variables sensibles.

---

# Checklist — Uso adecuado de niveles de logs

- [ ] Los errores atribuibles al usuario o peticiones inválidas (400, 404, 415) se registran a nivel `WARN` o `DEBUG`.
- [ ] Las excepciones no controladas del sistema y fallos críticos de conectividad o base de datos se registran a nivel `ERROR`.
- [ ] Las operaciones críticas de negocio o transacciones que cambian el estado de las entidades se auditan a nivel `INFO`.
- [ ] Los mensajes de log aportan contexto útil (ej. ID de la entidad afectada, tipo de operación) sin incluir datos personales (PII).
- [ ] La impresión de payloads completos o consultas SQL está deshabilitada en ambientes de producción o UAT.

---

# Checklist — Cobertura de Pruebas Unitarias

- [ ] Cada endpoint (backend) incluye pruebas para 4 escenarios: Happy path, Not found (404), Invalid input (400) y Type mismatch (400).
- [ ] Las pruebas `@WebMvcTest` incluyen explícitamente `GlobalExceptionHandler.class` para asegurar la correcta validación de respuestas de error.
- [ ] Las pruebas de controlador simulan la capa de servicio usando `@MockitoBean` (actualización de Spring Boot 4).
- [ ] Las pruebas en backend están organizadas estructuradamente utilizando `@Nested` y `@DisplayName` por endpoint.
- [ ] Las pruebas de frontend en Jest tienen la instancia global de `@/lib/axios` mockeada en `setupTests.ts` para aislar las peticiones HTTP.

---
Checklist Diseño
---

# Checklist — Diseño de Base de Datos

- [ ] Todas las entidades (`Release`, `Servicio`, `Feature`, `Test Case`) están representadas en el SRS.
- [ ] El modelo soporta filtros y reportes por servicio, fecha y tags.
- [ ] El diseño contempla asociación entre scripts y test cases.
- [ ] Los nombres de entidades y atributos coinciden con el SRS y Diccionario de datos.
- [ ] Los nombres de servicios y features tienen restricciones para evitar duplicados.
- [ ] Los IDs y llaves primarias están correctamente definidos y son únicos.
- [ ] Existen llaves foráneas e integridad de referencias entre entidades relacionadas.
- [ ] El diseño contempla estados válidos para releases y tipos válidos para test cases.
- [ ] El diseño es claro, legible y cumple las reglas de normalización hasta 3NF.

---

# Checklist — Diseño de Servicios Web

- [ ] Cada endpoint tiene trazabilidad con un requerimiento funcional del SRS.
- [ ] Existen endpoints CRUD para releases, servicios, features y test cases.
- [ ] Los endpoints soportan filtros, generación de reportes y descarga de scripts.
- [ ] Los endpoints siguen arquitectura REST con rutas versionadas (`/v1/...`).
- [ ] El flujo `Controller → Service → Repository → Mapper` se respeta correctamente.
- [ ] Los controladores no tienen lógica de negocio.
- [ ] Los endpoints manejan correctamente errores `400`, `404` y `500`.
- [ ] Las respuestas y mensajes coinciden con los criterios de aceptación del SRS.
- [ ] Swagger/OpenAPI documenta correctamente los servicios web.

---

# Checklist — Diseño de UI

- [ ] Las pantallas implementadas corresponden a los requerimientos y wireframes del SRS.
- [ ] La navegación refleja la jerarquía `Release → Servicio → Feature → Test Case`.
- [ ] La interfaz permite búsqueda y filtrado por servicio, fecha y tags.
- [ ] Existen interfaces para generación de reportes y descarga de scripts.
- [ ] Los formularios validan correctamente campos obligatorios y datos inválidos.
- [ ] Los mensajes de confirmación y error coinciden con los criterios del SRS.
- [ ] La interfaz contempla estados vacíos, errores y carga (`loading`).
- [ ] Los componentes mantienen consistencia visual y navegación intuitiva.
- [ ] La lógica está separada entre componentes, hooks y servicios.
- [ ] La interfaz es responsive y fácil de usar en distintos tamaños de pantalla.
- [ ] Se cuentan con pruebas unitarias realizadas en jest. 
- [ ] El código cuenta con documentación basada en comentarios JSDoc





# Backend
Framework      | Finalidad                                      | Lenguaje   | Pros                                      | Contras                                   | Selección | Justificación                                      |
|----------------|-----------------------------------------------|------------|-------------------------------------------|--------------------------------------------|-----------|---------------------------------------------------|
| Express.js     | Crear APIs REST y apps web ligeras            | JavaScript | Ligero, rápido, gran ecosistema           | Poca estructura                            | No        |  Su falta de estructura hace que no sea lo ideal para un proyecto de esta escala |
| Django         | Desarrollo web completo (full-stack)          | Python     | Seguro, incluye ORM y herramientas        | Puede ser pesado                           | Sí       |  Segura y con un manejo eficiente de dato, aunque su sistema monolítico puede volverlo pesado y hace que venga con funciones innecesarias    |
| Spring Boot    | Aplicaciones empresariales y microservicios   | Java       | Escalable, robusto                        | Curva de aprendizaje alta                  | Sí       | Ideal para sistemas empresariales, concurrencia, seguridad, gran manejo de datos, su único pero es su dificultad de aprendizaje, pero los otros beneficios superan esta desventaja                  |
| Laravel        | Desarrollo web moderno                        | PHP        | Fácil de usar, sintaxis elegante          | Menor rendimiento                          | No        |   Moderniza el uso de PHP, pero el hecho de que use PHP es su mayor detractor, realmente es algo que ya no se recomendaría utilizar en el software de una empresa        |
| Ruby on Rails  | Desarrollo rápido de aplicaciones web         | Ruby       | Alta productividad                        | Menos popular, menor rendimiento           | No        |    Su rendimiento y escalabilidad limitada hacen que realmente no valga la pena implementarlo en un sistema de este tipo                     |
| ASP.NET Core   | Aplicaciones web modernas y APIs              | C#         | Alto rendimiento, multiplataforma         | Requiere conocimiento de .NET              | Sí       | Altísimo rendimiento, permite una arquitectura limpia y escalable y es ideal para APIs grandes.


# FrontEnd

Framework      | Finalidad                                      | Lenguaje        | Pros                                      | Contras                                   | Selección | Justificación
---------------|-----------------------------------------------|-----------------|-------------------------------------------|--------------------------------------------|-----------|--------------
React          | Interfaces dinámicas y SPAs                   | JavaScript      | Flexible, gran ecosistema, alto rendimiento | Requiere configuración adicional           | Sí        | El estándar en la mayoría de proyectos, la librería de front end por excelencia.
Angular        | Aplicaciones web empresariales completas      | TypeScript      | Estructura completa, escalable             | Complejo, curva de aprendizaje alta        | Sí        | Diseñado para aplicaciones web de empresas, cuenta con routing y servicios integrados los cuales pueden ser muy útiles
Vue.js         | Interfaces progresivas y fáciles de integrar  | JavaScript      | Fácil de aprender, ligero                  | Menor adopción empresarial                 | No        | No es muy práctico para el desarrollo con equipos grandes.
Svelte         | Interfaces reactivas sin virtual DOM          | JavaScript      | Muy rápido, menos código                   | Ecosistema pequeño                         | No        | No recomendable puesto a que solo sirve para ecosistemas pequeños.
Next.js        | Aplicaciones React con SSR y full-stack       | JavaScript      | SEO, rendimiento, renderizado híbrido      | Más complejo que React puro                | Sí        | Es como react pero aun más potente.
Bootstrap      | Diseño responsive rápido (CSS framework)      | CSS / HTML      | Fácil, rápido para UI básica               | Diseño genérico, poca personalización      | No        | Sirve como complemento, pero no como la base, después de todo css/html son más un sistema de etiquetado.


# Librerias.

Librería        | Lenguajes compatibles                 | Uso principal                                           | Pros                                      | Contras                                   | Utilidad en el proyecto
----------------|----------------------------------------|---------------------------------------------------------|-------------------------------------------|--------------------------------------------|---------------------------------------------------------
Axios           | JavaScript (React, Angular, Next.js)   | Cliente HTTP para consumir APIs                         | Fácil de usar, promesas, amplia adopción  | No maneja estado ni cache por sí solo      | Permite la comunicación entre frontend y backend (peticiones REST)
Redux Toolkit   | JavaScript (React, Next.js)            | Manejo de estado global                                 | Simplifica Redux, escalable, organizado   | Puede ser innecesario en apps pequeñas     | Facilita la gestión de datos complejos en la aplicación
RxJS            | TypeScript (Angular)                   | Programación reactiva                                   | Potente para asincronía y eventos         | Curva de aprendizaje alta                  | Manejo eficiente de eventos y datos asíncronos
Formik          | JavaScript (React, Next.js)            | Manejo de formularios                                  | Simplifica validación y control           | Puede ser redundante con otras soluciones  | Simplifica validación y control de formularios complejos
Chart.js        | JavaScript (React, Angular, Next.js)   | Visualización de datos                                  | Fácil de integrar, buena documentación    | Limitado para gráficos muy complejos       | Permite mostrar reportes, estadísticas y dashboards