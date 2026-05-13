<h2>Frontend</h2>
<table>
  <thead>
    <tr>
      <th>Librería</th>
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
      <td>Redux, React Router</td>
      <td>JavaScript</td>
      <td>React</td>
      <td>Desarrollo de interfaces web dinámicas</td>
      <td>Componentes reutilizables, gran comunidad, muy flexible</td>
      <td>Requiere configurar muchas cosas desde cero</td>
      <td>Sí</td>
      <td>Lo elegí porque es el más usado y hay muchísimos recursos para aprender. Me gusta que puedo estructurar el proyecto como quiera sin que el framework me limite.</td>
    </tr>
    <tr>
      <td>Pinia, Vue Router</td>
      <td>JavaScript</td>
      <td>Vue.js</td>
      <td>Desarrollo de interfaces web progresivas</td>
      <td>Fácil de aprender, buena documentación, ligero</td>
      <td>Comunidad más pequeña que React</td>
      <td>Sí</td>
      <td>Me pareció ideal para empezar rápido. La curva de aprendizaje es mucho más suave y el código queda muy ordenado desde el inicio.</td>
    </tr>
    <tr>
      <td>NgRx, Angular Material</td>
      <td>TypeScript</td>
      <td>Angular</td>
      <td>Desarrollo de aplicaciones web empresariales</td>
      <td>Estructura muy definida, soporte nativo para TypeScript, escalable</td>
      <td>Demasiado complejo para proyectos pequeños</td>
      <td>Sí</td>
      <td>Lo escogí cuando el proyecto necesita crecer y tener todo bien organizado desde el principio. Para equipos grandes funciona muy bien.</td>
    </tr>
    <tr>
      <td>TanStack Query, Zustand</td>
      <td>TypeScript</td>
      <td>Next.js</td>
      <td>Desarrollo de apps web con SSR y SSG</td>
      <td>SEO integrado, renderizado en servidor, muy optimizado</td>
      <td>Puede ser complejo configurar bien el SSR</td>
      <td>Sí</td>
      <td>Lo usé cuando necesitaba que la app cargara rápido y estuviera bien posicionada en buscadores. Next.js me resolvió eso sin tanto esfuerzo extra.</td>
    </tr>
    <tr>
      <td>Vite, Tailwind CSS</td>
      <td>JavaScript</td>
      <td>Svelte</td>
      <td>Desarrollo de interfaces ligeras y rápidas</td>
      <td>Muy ligero, sin virtual DOM, excelente rendimiento</td>
      <td>Ecosistema más pequeño, menos librerías disponibles</td>
      <td>No</td>
      <td>El rendimiento es impresionante, pero al momento de buscar librerías o soluciones me encontré con que hay mucho menos soporte que en React o Vue. Por eso lo descarté.</td>
    </tr>
  </tbody>
</table>

<h2>Backend</h2>
<table>
  <thead>
    <tr>
      <th>Librería</th>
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
      <td>Django REST Framework</td>
      <td>Python</td>
      <td>Django</td>
      <td>Desarrollo de APIs REST y backend web</td>
      <td>Seguridad integrada, desarrollo rápido, mucha documentación</td>
      <td>No es ideal para aplicaciones en tiempo real</td>
      <td>Sí</td>
      <td>Lo elegí porque con Python puedo desarrollar rápido y tiene todo lo que necesito para construir una API sólida sin complicarme demasiado.</td>
    </tr>
    <tr>
      <td>Spring Security, Hibernate</td>
      <td>Java</td>
      <td>Spring Boot</td>
      <td>Desarrollo de aplicaciones empresariales</td>
      <td>Muy escalable, robusto, ampliamente usado en empresas</td>
      <td>Curva de aprendizaje alta, más verboso</td>
      <td>Sí</td>
      <td>Lo escogí para proyectos donde la seguridad y la escalabilidad son prioridad. Sí me tomó más tiempo aprenderlo, pero me da mucha confianza en producción.</td>
    </tr>
    <tr>
      <td>Sequelize, JWT</td>
      <td>JavaScript</td>
      <td>Express.js</td>
      <td>Desarrollo de APIs ligeras y rápidas</td>
      <td>Muy flexible, ligero, fácil de configurar</td>
      <td>Requiere estructurar todo manualmente</td>
      <td>Sí</td>
      <td>Me gusta porque yo decido cómo organizar el proyecto, no me impone nada. Es perfecto cuando quiero algo rápido y sin tanto peso encima.</td>
    </tr>
    <tr>
      <td>SQLAlchemy</td>
      <td>Python</td>
      <td>FastAPI</td>
      <td>Desarrollo de APIs modernas de alto rendimiento</td>
      <td>Muy rápido, soporte nativo para async, validación automática</td>
      <td>Comunidad más pequeña que Django</td>
      <td>Sí</td>
      <td>Lo usé cuando necesitaba una API que respondiera rápido y con validación de datos sin escribir tanto código extra. Me sorprendió lo limpio que queda el código.</td>
    </tr>
    <tr>
      <td>Mongoose</td>
      <td>JavaScript</td>
      <td>NestJS</td>
      <td>Desarrollo de backends escalables con Node.js</td>
      <td>Arquitectura ordenada, soporte para TypeScript, muy escalable</td>
      <td>Puede sentirse excesivo para proyectos pequeños</td>
      <td>No</td>
      <td>La arquitectura está muy bien pensada, pero para un proyecto mediano se siente como demasiado setup. Lo descartaría si no tengo un equipo grande detrás.</td>
    </tr>
  </tbody>
</table>

Claro, aquí lo tienes en HTML copy-paste:

<h1>1. Checklist de Base de Datos (ER)</h1>
<ul>
  <li>Se valida que todas las entidades mencionadas en el SRS estén representadas correctamente en el modelo, incluyendo Releases, Servicios, Features, Test Cases, Scripts, Usuarios, Roles y Permisos.</li>
  <li>Se revisa que cada entidad tenga todos los atributos necesarios definidos en el SRS y que los tipos de dato utilizados sean adecuados para cada caso.</li>
  <li>La checklist comprueba que las relaciones y cardinalidades entre entidades sean correctas, por ejemplo Servicio → Feature o Feature → Test Case, evitando inconsistencias en el modelo.</li>
  <li>También se valida que existan llaves primarias y foráneas correctamente definidas para mantener integridad referencial dentro de la base de datos.</li>
  <li>Se revisa el uso de restricciones como UNIQUE, ENUM o CHECK para evitar datos duplicados o valores inválidos dentro del sistema.</li>
  <li>La checklist contempla reglas de negocio importantes, como el soft delete en Test Cases o las restricciones de edición y eliminación de Releases.</li>
  <li>Se verifica que la seguridad básica esté considerada, especialmente el almacenamiento de contraseñas mediante hash y el manejo de roles y permisos con RBAC.</li>
  <li>Además, se revisa la consistencia de nomenclatura en tablas, atributos y relaciones, buscando que el diseño sea claro y mantenible para cualquier desarrollador.</li>
</ul>
<hr>
<h1>2. Checklist de Servicios Web (Swagger / OpenAPI)</h1>
<ul>
  <li>Se valida que cada endpoint tenga relación directa con historias de usuario o requisitos funcionales definidos en el SRS para asegurar trazabilidad completa.</li>
  <li>La checklist revisa que exista cobertura CRUD para las entidades principales como Releases, Services, Features, Test Cases y Usuarios.</li>
  <li>También se identifican endpoints faltantes importantes, como autenticación, generación de scripts, descarga de archivos y generación de reportes.</li>
  <li>Se verifica que el diseño siga principios RESTful, utilizando correctamente rutas, nombres de recursos y métodos HTTP como GET, POST, PUT y DELETE.</li>
  <li>La checklist valida que los DTOs y schemas incluyan campos obligatorios, tipos correctos y enums alineados con las reglas del negocio.</li>
  <li>Se revisa el manejo de errores y códigos HTTP, asegurando respuestas claras para validaciones, autenticación, duplicados o recursos inexistentes.</li>
  <li>Además, se comprueba que los endpoints protegidos tengan autenticación y autorización por roles, limitando operaciones según permisos del usuario.</li>
  <li>Finalmente, se evalúan aspectos de rendimiento y usabilidad de la API, como filtros, paginación y tiempos de respuesta adecuados para consultas grandes.</li>
</ul>
<hr>
<h1>3. Checklist de Interfaz de Usuario (Figma)</h1>
<ul>
  <li>Se valida que todas las pantallas principales estén alineadas con las historias de usuario y funcionalidades descritas en el SRS.</li>
  <li>La checklist revisa que exista una navegación clara entre módulos, siguiendo la jerarquía Release → Servicio → Feature → Test Case.</li>
  <li>También se comprueba que los formularios tengan correctamente identificados los campos obligatorios y que los botones respondan adecuadamente cuando faltan datos.</li>
  <li>Se revisa que existan mensajes de éxito, error y validación para mejorar la retroalimentación al usuario durante las operaciones del sistema.</li>
  <li>La checklist contempla confirmaciones antes de realizar acciones destructivas como eliminar o desactivar elementos importantes.</li>
  <li>Se valida el flujo completo del wizard de generación de scripts, incluyendo selección de elementos, resumen de datos y opciones de descarga.</li>
  <li>También se revisa la pantalla de reportes, asegurando filtros funcionales, tablas claras y opciones de exportación CSV.</li>
  <li>Finalmente, se evalúa la consistencia visual de toda la interfaz, incluyendo sidebar, colores, iconografía, accesibilidad y restricciones visibles según el rol del usuario.</li>
</ul>