# Checklist — Diseño de Base de Datos

- [ ] Todas las entidades (`Release`, `Servicio`, `Feature`, `Test Case`) están representadas en el modelo de datos según el SRS.
- [ ] Las relaciones entre entidades reflejan correctamente la jerarquía definida en el SRS.
- [ ] El modelo soporta filtros y reportes por servicio, fecha y tags.
- [ ] El diseño contempla asociación entre scripts y test cases.
- [ ] Los nombres de entidades y atributos coinciden con el SRS y Data Dictionary.
- [ ] Los nombres de servicios y features tienen restricciones para evitar duplicados.
- [ ] Los IDs y llaves primarias están correctamente definidos y son únicos.
- [ ] Existen llaves foráneas e integridad referencial entre entidades relacionadas.
- [ ] El diseño contempla estados válidos para releases y tipos válidos para test cases.
- [ ] El diseño es claro, legible y compatible con JPA/Hibernate.

---

# Checklist — Diseño de Servicios Web

- [ ] Cada endpoint tiene trazabilidad con un requerimiento funcional del SRS.
- [ ] Existen endpoints CRUD para releases, servicios, features y test cases.
- [ ] Los endpoints soportan filtros, generación de reportes y descarga de scripts.
- [ ] Los endpoints siguen arquitectura REST y rutas versionadas (`/v1/...`).
- [ ] El flujo `Controller → Service → Repository → Mapper` se respeta correctamente.
- [ ] Los controladores no contienen lógica de negocio.
- [ ] Los DTOs implementan validaciones requeridas (`@NotBlank`, `@Size`, etc.).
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