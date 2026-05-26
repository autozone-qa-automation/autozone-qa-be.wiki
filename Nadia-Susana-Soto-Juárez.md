# Checklist de Revisión de Código
## Proyecto: Plataforma de Automatización de Pruebas

---

# 1. Código Alineado con el Diseño

- [ ] Los controladores (`@RestController`) únicamente reciben peticiones HTTP y delegan la lógica al Service.
- [ ] Las entidades (`@Entity`) no se exponen directamente al cliente; siempre se usan DTOs (Request y Response).
- [ ] El flujo de capas respeta la arquitectura definida:  
      `Controller → Service → Repository → Mapper`.
- [ ] Cada clase cumple una única responsabilidad según la estructura del proyecto.
- [ ] El frontend respeta el flujo:  
      `Component → Hook → Service → ApiService → Axios`.

---

# 2. Seguimiento de Estándares de Codificación

- [ ] El código sigue el formato definido por Spotless y Google Java Format.
- [ ] Los nombres de clases, métodos y variables son descriptivos y siguen convenciones (`camelCase`, `PascalCase`).
- [ ] No existen métodos excesivamente largos o duplicación innecesaria de código.
- [ ] Los imports, indentación y organización del código son consistentes en todo el proyecto.
- [ ] Los archivos y carpetas respetan la estructura definida en la arquitectura del proyecto.

---

# 3. Código Comentado (Javadoc, JSDoc, Swagger, etc.)

- [ ] Las interfaces `*Service.java` cuentan con documentación Javadoc completa (`@param`, `@return`, `@throws`).
- [ ] Los endpoints REST están documentados correctamente en Swagger/OpenAPI.
- [ ] Los métodos complejos o queries personalizados (`@Query`) tienen comentarios claros sobre su funcionamiento.
- [ ] Los comentarios explican lógica importante y no repiten información obvia.
- [ ] No existen comentarios desactualizados, ambiguos o contradictorios.

---

# 4. Baja Complejidad Ciclomática

- [ ] Los métodos no contienen múltiples niveles de anidación (`if`, `for`, `switch`) innecesarios.
- [ ] La lógica compleja está dividida en métodos pequeños y reutilizables.
- [ ] Cada método realiza una única tarea específica.
- [ ] Los controladores y hooks mantienen lógica simple y delegan responsabilidades.
- [ ] Se evita duplicar lógica mediante utilidades, helpers o servicios reutilizables.

---

# 5. No Exposición de Datos Sensibles

- [ ] Las credenciales, tokens y contraseñas no están hardcodeadas en el código fuente.
- [ ] La información sensible se maneja mediante variables de entorno (`.env`).
- [ ] Las respuestas API no exponen datos internos innecesarios del sistema.
- [ ] Los mensajes de error no muestran stack traces ni detalles internos al usuario.
- [ ] Las contraseñas y credenciales se almacenan utilizando mecanismos seguros de hash.

---

# 6. Uso Adecuado de Niveles de Logs

- [ ] Los logs utilizan correctamente niveles (`INFO`, `WARN`, `ERROR`, `DEBUG`).
- [ ] Los errores críticos registran suficiente contexto para facilitar debugging.
- [ ] No se registran datos sensibles como tokens, contraseñas o información privada.
- [ ] Los logs temporales de desarrollo o debugging fueron eliminados antes del merge.
- [ ] Los mensajes de logs son claros, descriptivos y fáciles de interpretar.

---

# 7. Cobertura de Pruebas Unitarias

- [ ] Cada endpoint cuenta con pruebas de caso exitoso (happy path).
- [ ] Se prueban escenarios de error como `404`, `400` y entradas inválidas.
- [ ] Los controladores utilizan correctamente `@WebMvcTest` y `@MockitoBean`.
- [ ] Los servicios cuentan con pruebas para reglas de negocio y excepciones.
- [ ] El frontend incluye pruebas para hooks, componentes y manejo de estados (`loading`, `error`, `success`).

# Checklist de diseño

## Diseño de Base de Datos
- [ ] Definir entidades principales y sus relaciones (Releases, Servicios, Features, Test Cases y Scripts)
- [ ] Diseñar el modelo relacional con integridad referencial y normalización básica
- [ ] Definir estructura para filtros y tags utilizados en consultas y reportes
- [ ] Crear índices para optimizar búsquedas y reportes frecuentes
- [ ] Documentar el modelo de datos y reglas de negocio principales

---

## Diseño de Servicios Web
- [ ] Definir endpoints REST para CRUD de Releases, Servicios, Features y Test Cases
- [ ] Diseñar endpoint para generación y descarga de paquetes de scripts
- [ ] Implementar filtros de consulta por release, servicio, fechas y tags
- [ ] Definir validaciones, manejo de errores y códigos HTTP adecuados
- [ ] Documentar APIs con Swagger/OpenAPI

---

## Diseño de UI
- [ ] Diseñar flujo principal de navegación del sistema
- [ ] Crear interfaces para gestión de Releases, Servicios, Features y Test Cases
- [ ] Diseñar pantalla de generación de paquetes descargables
- [ ] Implementar tablas con filtros, búsqueda y exportación de resultados
- [ ] Asegurarse que esté alineado con el SRS


# Ejercicio tabla

<table>
  <thead>
    <tr>
      <th colspan="6">Backend</th>
    </tr>
    <tr>
      <th>Framework</th>
      <th>Lenguaje</th>
      <th>Pros</th>
      <th>Contras</th>
      <th>Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Django</td>
      <td>Python</td>
      <td>• Muy completo (“baterías incluidas”: ORM, autenticación, admin panel).<br>• Alta seguridad (protección contra SQL injection, XSS, CSRF).<br>• Ideal para desarrollo rápido (RAD).<br>• Gran comunidad.</td>
      <td>Puede ser pesado para proyectos pequeños. Menos flexible que frameworks minimalistas. Rendimiento menor comparado con opciones más ligeras.</td>
      <td>Proyectos grandes o medianos con lógica compleja (ej. sistemas empresariales, plataformas tipo marketplace).</td>
      <td>Se usa cuando necesitas desarrollar rápido con muchas funcionalidades integradas y seguridad sólida desde el inicio.</td>
    </tr>
    <tr>
      <td>Express.js</td>
      <td>JavaScript</td>
      <td>Muy ligero y flexible. Gran ecosistema de npm. Ideal para APIs REST. Permite usar JavaScript en frontend y backend.</td>
      <td>No tiene estructura definida (puede volverse desordenado). Necesita más decisiones arquitectónicas. Seguridad depende mucho del desarrollador.</td>
      <td>APIs simples, microservicios, o apps en tiempo real.</td>
      <td>Se usa cuando necesitas máxima flexibilidad y rapidez en proyectos pequeños o escalables tipo microservicios.</td>
    </tr>
    <tr>
      <td>Laravel</td>
      <td>PHP</td>
      <td>Sintaxis elegante y fácil de aprender. Incluye ORM (Eloquent), autenticación, routing. Gran comunidad. Ideal para desarrollo rápido.</td>
      <td>Rendimiento menor que frameworks más modernos. No tan fuerte en aplicaciones de alta escala. PHP tiene mala reputación en algunos entornos.</td>
      <td>Aplicaciones web tradicionales, startups, MVPs.</td>
      <td>Se usa cuando necesitas desarrollar rápido con bajo costo y curva de aprendizaje accesible.</td>
    </tr>
    <tr>
      <td>NestJS</td>
      <td>TypeScript</td>
      <td>Arquitectura modular y escalable. Usa TypeScript (tipado fuerte). Inspirado en Angular (estructura clara). Ideal para microservicios.</td>
      <td>Más complejo que Express. Curva de aprendizaje moderada. Overhead para proyectos pequeños.</td>
      <td>Aplicaciones grandes en Node.js o microservicios bien estructurados.</td>
      <td>Se usa cuando necesitas orden, escalabilidad y mantenibilidad en proyectos grandes en JavaScript/TypeScript.</td>
    </tr>
    <tr>
      <td>Ruby on Rails</td>
      <td>Ruby</td>
      <td>Desarrollo extremadamente rápido (convención sobre configuración). Incluye muchas herramientas listas (ORM, rutas, testing). Código limpio y fácil de leer. Muy productivo para startups.</td>
      <td>Rendimiento menor comparado con Node.js o Java. Menor popularidad actual (menos oferta laboral en algunos mercados). Escalabilidad más compleja en sistemas muy grandes.</td>
      <td>Startups, MVPs, aplicaciones web que necesitan salir rápido al mercado.</td>
      <td>Se usa cuando necesitas lanzar un producto en el menor tiempo posible con un equipo pequeño, priorizando productividad sobre rendimiento extremo.</td>
    </tr>
  </tbody>
  <thead>
    <tr>
      <th colspan="8">Frontend</th>
    </tr>
    <tr>
      <th>Librerias</th>
      <th>Lenguaje</th>
      <th>Framework</th>
      <th>Finalidad</th>
      <th>Pros</th>
      <th>Contras</th>
      <th>Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>React</td>
      <td>Javascript</td>
      <td>Puede integrarse con frameworks como Next.js</td>
      <td>Construcción de interfaces de usuario basadas en componentes reutilizables.</td>
      <td>Muy popular y gran comunidad. Componentes reutilizables. Virtual DOM (mejor rendimiento). Ecosistema enorme.</td>
      <td>Solo cubre la vista (necesitas otras librerías). Curva de aprendizaje (hooks, estado). Puede volverse complejo en apps grandes.</td>
      <td>Aplicaciones web modernas e interactivas (SPAs).</td>
      <td>Se usa cuando necesitas flexibilidad y un ecosistema robusto para construir interfaces complejas.</td>
    </tr>
    <tr>
      <td>Vue.js</td>
      <td>Javascript</td>
      <td>Puede usarse con Nuxt.js</td>
      <td>Crear interfaces reactivas de forma sencilla y progresiva.</td>
      <td>Fácil de aprender. Sintaxis clara. Reactividad automática. Buena documentación.</td>
      <td>Comunidad más pequeña que React. Menos demanda laboral en algunos mercados. Ecosistema más limitado.</td>
      <td>Proyectos pequeños a medianos o equipos que buscan simplicidad.</td>
      <td>Se usa cuando quieres rapidez de desarrollo con menor complejidad.</td>
    </tr>
    <tr>
      <td>Angular</td>
      <td>Javascript</td>
      <td>Es un framework completo (no necesita otro).</td>
      <td>Desarrollo de aplicaciones frontend completas y estructuradas.</td>
      <td>Arquitectura sólida. Incluye todo (routing, HTTP, formularios). Ideal para grandes equipos. Tipado fuerte con TypeScript.</td>
      <td>Curva de aprendizaje alta. Verboso. Menos flexible que React.</td>
      <td>Aplicaciones empresariales grandes.</td>
      <td>Se usa cuando necesitas estructura, escalabilidad y mantenimiento a largo plazo.</td>
    </tr>
    <tr>
      <td>Svelte</td>
      <td>JavaScript</td>
      <td>Puede usarse con SvelteKit</td>
      <td>Crear interfaces altamente eficientes compilando el código en JS puro.</td>
      <td>Muy rápido (sin Virtual DOM). Menos código boilerplate. Fácil de aprender. Excelente rendimiento.</td>
      <td>Comunidad pequeña. Menos herramientas disponibles. Menor adopción empresarial.</td>
      <td>Proyectos donde el rendimiento es clave.</td>
      <td>Se usa cuando buscas máxima eficiencia y simplicidad en el código.</td>
    </tr>
    <tr>
      <td>jQuery</td>
      <td>JavaScript</td>
      <td>Ninguno (librería clásica)</td>
      <td>Manipulación del DOM y simplificación de JavaScript.</td>
      <td>Muy fácil de usar. Compatible con navegadores antiguos. Ideal para proyectos simples.</td>
      <td>Obsoleto para apps modernas. No maneja estados complejos. No es escalable.</td>
      <td>Proyectos legacy o scripts simples.</td>
      <td>Se usa cuando necesitas resolver tareas rápidas sin frameworks modernos.</td>
    </tr>
  </tbody>
</table>