# Checklist de Revisión — Diseño de Base de Datos

- [ ] Cada tabla del diseño referencia explícitamente el requerimiento funcional o épico del SRS que cubre.
- [ ] Las relaciones entre entidades reflejan la jerarquía definida en el SRS: `Release → Servicio → Feature → Test Case`.
- [ ] El diseño incluye evidencia de trazabilidad hacia criterios de aceptación relevantes del SRS.
- [ ] Las entidades del modelo corresponden a conceptos definidos en el SRS y Data Dictionary.
- [ ] Las restricciones definidas en el SRS están representadas en la base de datos.
- [ ] Los nombres de entidades y atributos son consistentes con la terminología del SRS.
- [ ] Existe una entidad para `Release`.
- [ ] Existe una entidad para `Servicio`.
- [ ] Existe una entidad para `Feature`.
- [ ] Existe una entidad para `Test Case`.
- [ ] Existe soporte para tags asociados a releases.
- [ ] El diseño soporta reportes filtrados por servicio, fecha y tag.
- [ ] El diseño soporta generación y descarga de scripts.
- [ ] El diseño soporta asociación entre scripts y test cases.
- [ ] El diseño soporta roles (`Developer`, `Administrador`, `Solo lectura`).
- [ ] El diseño soporta autenticación de usuarios.
- [ ] El diseño contempla URLs externas asociadas a servicios.
- [ ] El diseño contempla releases asociados únicamente a un servicio.
- [ ] El diseño soporta exportación de reportes en CSV.
- [ ] El modelo permite crear releases con estado `Borrador` o `Activo`.
- [ ] El modelo impide modificar releases después de creados, excepto el estatus.
- [ ] El modelo soporta eliminación condicional de releases en estado borrador.
- [ ] El modelo permite navegación jerárquica entre Release, Servicio, Feature y Test Case.
- [ ] El modelo soporta búsqueda de releases por servicio.
- [ ] El modelo soporta búsqueda de releases por rango de fechas.
- [ ] El modelo soporta búsqueda de releases por tags.
- [ ] El modelo soporta generación de reportes seleccionando múltiples releases.
- [ ] El modelo soporta test cases de tipo `Regresión` y `On-demand`.
- [ ] El modelo contempla comportamiento para features sin test cases.
- [ ] El modelo soporta generación de scripts a partir de múltiples test cases.

## 4. Reglas de Negocio y Validaciones
- [ ] El nombre de un servicio es único.
- [ ] El identificador de Feature es único y autoincrementable.
- [ ] Un release no puede tener más de un servicio asociado.
- [ ] Un test case debe pertenecer a un feature existente.
- [ ] Un script debe asociarse a un único test case.
- [ ] Los campos obligatorios definidos en el SRS están marcados como `NOT NULL`.
- [ ] El estado del release acepta únicamente `Borrador` o `Activo`.
- [ ] El tipo de test case acepta únicamente `Regresión` u `On-demand`.
- [ ] El diseño evita nombres duplicados de features dentro de un servicio.
- [ ] El diseño evita nombres duplicados de test cases cuando aplique.
- [ ] Se aplican restricciones de integridad referencial mediante llaves foráneas.
- [ ] El modelo contempla eliminación segura de entidades relacionadas.
- [ ] El diagrama entidad-relación es legible y entendible.
- [ ] Todas las entidades muestran claramente PK y FK.
- [ ] Los tipos de datos son apropiados para cada atributo.
- [ ] Las relaciones muestran cardinalidades correctamente.
- [ ] El diseño evita redundancia innecesaria.
- [ ] El diseño está normalizado al menos hasta 3FN cuando aplica.
- [ ] Las tablas tienen nombres claros y consistentes.
- [ ] El diseño es compatible con JPA/Hibernate 7.
- [ ] El diseño considera escalabilidad y mantenibilidad.
- [ ] Existen índices para campos usados frecuentemente en búsquedas y filtros.

---

# Checklist de Revisión — Diseño de Servicios Web

- [ ] Cada endpoint referencia el requerimiento funcional correspondiente del SRS.
- [ ] Los endpoints están vinculados a criterios de aceptación específicos.
- [ ] Existe evidencia de trazabilidad entre endpoints, DTOs y requerimientos funcionales.
- [ ] Los nombres de endpoints y recursos coinciden con conceptos definidos en el SRS.
- [ ] Las respuestas de la API cubren la información solicitada en el SRS.
- [ ] Existen endpoints CRUD para `Servicios`.
- [ ] Existen endpoints CRUD para `Features`.
- [ ] Existen endpoints CRUD para `Test Cases`.
- [ ] Existen endpoints para creación y visualización de `Releases`.
- [ ] Existen endpoints para filtrado de reportes por servicio.
- [ ] Existen endpoints para filtrado de reportes por fecha.
- [ ] Existen endpoints para filtrado de reportes por tag.
- [ ] Existen endpoints para exportación de reportes CSV.
- [ ] Existen endpoints para generación y descarga de scripts.
- [ ] Existen endpoints para autenticación y cierre de sesión.
- [ ] Los endpoints soportan relaciones jerárquicas entre entidades.
- [ ] Los endpoints permiten visualizar detalles completos de releases.
- [ ] Los endpoints permiten visualizar test cases asociados a features.
- [ ] El flujo de creación de release exige seleccionar estado inicial.
- [ ] El flujo de actualización de release restringe edición de campos no permitidos.
- [ ] El flujo de eliminación de release valida estado borrador y ausencia de relaciones.
- [ ] El flujo de creación de servicios valida duplicados.
- [ ] El flujo de creación de features ocurre dentro de un servicio.
- [ ] El flujo de creación de test cases valida campos obligatorios.
- [ ] Los endpoints devuelven mensajes claros de confirmación y error.
- [ ] Los endpoints manejan escenarios alternos y errores definidos en el SRS.
- [ ] Los endpoints mantienen trazabilidad entre releases, servicios, features y test cases.
- [ ] Los endpoints soportan descarga automática de archivos CSV o scripts.
- [ ] Los DTOs usan validaciones Jakarta (`@NotBlank`, `@Size`, `@Positive`).
- [ ] Los controladores usan `@Valid` correctamente.
- [ ] Los releases no pueden asociarse a más de un servicio.
- [ ] Los nombres de servicios no pueden duplicarse.
- [ ] Los nombres de features no pueden quedar vacíos.
- [ ] Los test cases validan campos obligatorios antes de guardar.
- [ ] Los endpoints validan tipos correctos de datos.
- [ ] Los errores de validación retornan `400 Bad Request`.
- [ ] Los recursos inexistentes retornan `404`.
- [ ] El sistema evita exponer entidades directamente.
- [ ] Todas las respuestas usan DTOs `Response`.
- [ ] Todos los requests usan DTOs `Request` o `UpdateRequest`.
- [ ] El sistema rechaza propiedades desconocidas en JSON.
- [ ] El manejo de excepciones se centraliza en `GlobalExceptionHandler`.
- [ ] Los endpoints siguen convenciones REST.
- [ ] Las rutas están versionadas (`/v1/...`).
- [ ] El flujo `Controller → Service → Repository → Mapper` se respeta.
- [ ] Los controladores no contienen lógica de negocio.
- [ ] Las interfaces `Service` tienen Javadoc claro y completo.
- [ ] Los nombres de métodos son descriptivos.
- [ ] Swagger/OpenAPI documenta correctamente los endpoints.
- [ ] El diseño considera separación de ambientes (`local`, `dev`, `uat`).
- [ ] Existen pruebas para happy path, validaciones y errores.
- [ ] Los servicios son mantenibles y escalables.

---

# Checklist de Revisión — Diseño de UI

## 1. Trazabilidad con el SRS
- [ ] Cada pantalla o componente referencia el requerimiento funcional correspondiente.
- [ ] Las pantallas reflejan los wireframes definidos en el SRS.
- [ ] Los componentes cubren criterios de aceptación específicos del SRS.
- [ ] La navegación refleja la jerarquía `Release → Servicio → Feature → Test Case`.
- [ ] Los nombres y etiquetas visibles coinciden con la terminología del SRS.
- [ ] Existe pantalla para gestión de releases.
- [ ] Existe pantalla para visualización detallada de releases.
- [ ] Existe pantalla para gestión de servicios.
- [ ] Existe pantalla para visualización de features.
- [ ] Existe pantalla para visualización y gestión de test cases.
- [ ] Existe interfaz para generación de reportes.
- [ ] Existe interfaz para filtrado por servicio.
- [ ] Existe interfaz para filtrado por fechas.
- [ ] Existe interfaz para filtrado por tags.
- [ ] Existe interfaz para exportación CSV.
- [ ] Existe interfaz para generación y descarga de scripts.
- [ ] Existe interfaz de autenticación.
- [ ] Existe visualización de estados de release.
- [ ] Existe soporte visual para roles y permisos cuando aplica.
- [ ] El flujo de búsqueda por servicio coincide con el SRS.
- [ ] El flujo de búsqueda por fechas coincide con el SRS.
- [ ] El flujo de búsqueda por tags coincide con el SRS.
- [ ] El usuario puede seleccionar releases mediante checkbox.
- [ ] Al seleccionar un servicio se muestran sus features y test cases.
- [ ] Los mensajes de confirmación aparecen al crear, editar o eliminar elementos.
- [ ] La UI contempla escenarios vacíos (sin test cases, sin releases, etc.).
- [ ] Los errores se muestran claramente sin perder información seleccionada.
- [ ] El flujo de generación y descarga de reportes es consistente con el SRS.
- [ ] El flujo de generación de scripts coincide con los criterios de aceptación.
- [ ] Los formularios muestran campos obligatorios correctamente.
- [ ] No se permite guardar formularios con datos inválidos.
- [ ] Los mensajes de error coinciden con validaciones del backend.
- [ ] Los nombres duplicados muestran retroalimentación visual adecuada.
- [ ] Los estados de release solo permiten opciones válidas.
- [ ] Los test cases muestran correctamente su tipo (`Regresión` u `On-demand`).
- [ ] La UI restringe acciones según permisos del usuario.
- [ ] La UI muestra confirmación antes de eliminar elementos.
- [ ] La UI evita navegación inconsistente o ambigua.
- [ ] La interfaz mantiene consistencia visual entre pantallas.
- [ ] Los componentes React tienen responsabilidades claras.
- [ ] Los componentes reutilizables están correctamente identificados.
- [ ] Los hooks separan lógica de negocio de presentación.
- [ ] No existen llamadas directas a Axios desde componentes.
- [ ] Los componentes usan correctamente los tipos TypeScript.
- [ ] Los estados `loading`, `error` y `empty` están implementados.
- [ ] La navegación es intuitiva y fácil de seguir.
- [ ] La interfaz es responsive y usable en distintos tamaños de pantalla.
- [ ] El diseño es suficientemente claro para que distintos revisores lleguen a conclusiones similares.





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