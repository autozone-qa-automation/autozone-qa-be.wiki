**LIBRERIAS PARA EL FRONTEND**
<table border="1">
  <tr>
    <th>Librería</th>
    <th>Lenguaje</th>
    <th>Framework</th>
    <th>Fidelidad</th>
    <th>Pros</th>
    <th>Contras</th>
    <th>Selección</th>
    <th>Justificación</th>
  </tr>
  <tr>
    <td>React</td>
    <td>JavaScript</td>
    <td>N/A</td>
    <td>Alta</td>
    <td>Permite crear interfaces por componentes, muy reutilizable</td>
    <td>Al inicio puede costar entenderlo</td>
    <td></td>
    <td>Lo usamos como base para toda la interfaz del sistema</td>
  </tr>
  <tr>
    <td>Axios</td>
    <td>JavaScript</td>
    <td>React</td>
    <td>Alta</td>
    <td>Hace más fácil consumir APIs</td>
    <td>Hay que manejar errores manualmente</td>
    <td>✔</td>
    <td>Para conectar el frontend con el backend usando Spring Boot</td>
  </tr>
  <tr>
    <td>React Router</td>
    <td>JavaScript</td>
    <td>React</td>
    <td>Alta</td>
    <td>Permite manejar rutas sin recargar la página</td>
    <td>Se puede complicar en apps grandes</td>
    <td></td>
    <td>Para navegar entre vistas como features, releases, etc.</td>
  </tr>
  <tr>
    <td>Material UI</td>
    <td>JavaScript</td>
    <td>React</td>
    <td>Media</td>
    <td>Componentes ya hechos, diseño moderno</td>
    <td>Personalizarlo puede ser algo limitado</td>
    <td></td>
    <td>Para hacer la interfaz más rápida y consistente</td>
  </tr>
  <tr>
    <td>Chart.js</td>
    <td>JavaScript</td>
    <td>React</td>
    <td>Media</td>
    <td>Fácil de hacer gráficas</td>
    <td>No es tan potente para cosas complejas</td>
    <td></td>
    <td>Para mostrar reportes visuales (estadísticas, avances, etc.)</td>
  </tr>
</table>

<br><br>

<b>FRAMEWORKS PARA FRONTEND</b>
<table border="1">
  <tr>
    <th>Framework</th>
    <th>Lenguaje</th>
    <th>Tipo</th>
    <th>Fidelidad</th>
    <th>Pros</th>
    <th>Contras</th>
    <th>Selección</th>
    <th>Justificación</th>
  </tr>
  <tr>
    <td>Next.js</td>
    <td>JavaScript</td>
    <td>Framework de React</td>
    <td>Alta</td>
    <td>Soporta SSR y mejora el rendimiento y SEO</td>
    <td>Más complejo que React puro</td>
    <td></td>
    <td>Buena opción para aplicaciones más grandes y optimizadas</td>
  </tr>
  <tr>
    <td>Vite</td>
    <td>JavaScript</td>
    <td>Herramienta de build</td>
    <td>Alta</td>
    <td>Arranque rápido y entorno de desarrollo muy ágil</td>
    <td>No es un framework completo</td>
    <td>✔</td>
    <td>Se puede usar junto con React para mejorar el desarrollo</td>
  </tr>
  <tr>
    <td>Angular</td>
    <td>TypeScript</td>
    <td>Framework completo</td>
    <td>Alta</td>
    <td>Estructura robusta y todo incluido</td>
    <td>Curva de aprendizaje alta</td>
    <td></td>
    <td>Alternativa fuerte si se necesita una arquitectura más estricta</td>
  </tr>
  <tr>
    <td>Vue.js</td>
    <td>JavaScript</td>
    <td>Framework progresivo</td>
    <td>Alta</td>
    <td>Fácil de aprender y flexible</td>
    <td>Menor adopción en empresas grandes</td>
    <td></td>
    <td>Ideal para proyectos pequeños o medianos</td>
  </tr>
</table>

<br><br>

<b>FRAMEWORKS PARA BACKEND</b>
<table border="1">
  <tr>
    <th>Framework</th>
    <th>Lenguaje</th>
    <th>Fidelidad</th>
    <th>Pros</th>
    <th>Contras</th>
    <th>Selección</th>
    <th>Justificación</th>
  </tr>
  <tr>
    <td>Spring Boot</td>
    <td>Java</td>
    <td>Alta</td>
    <td>Facilita mucho la configuración y arranque del proyecto</td>
    <td>Puede ser pesado si no se controla</td>
    <td>✔</td>
    <td>Base principal para construir todo el backend del sistema</td>
  </tr>
  <tr>
    <td>Django</td>
    <td>Python</td>
    <td>Alta</td>
    <td>Incluye muchas herramientas listas como autenticación y panel admin</td>
    <td>Puede ser rígido para proyectos muy personalizados</td>
    <td></td>
    <td>Buena opción para desarrollar rápido con todo integrado</td>
  </tr>
  <tr>
    <td>Express.js</td>
    <td>JavaScript</td>
    <td>Media</td>
    <td>Ligero y flexible para crear APIs rápidamente</td>
    <td>Hay que configurar muchas cosas manualmente</td>
    <td></td>
    <td>Ideal si se busca algo sencillo y rápido en Node.js</td>
  </tr>
  <tr>
    <td>FastAPI</td>
    <td>Python</td>
    <td>Alta</td>
    <td>Muy rápido y moderno, con soporte automático para documentación</td>
    <td>Menor comunidad que otros frameworks más antiguos</td>
    <td></td>
    <td>Perfecto para APIs modernas con buen rendimiento</td>
  </tr>
  <tr>
    <td>Laravel</td>
    <td>PHP</td>
    <td>Alta</td>
    <td>Fácil de usar y con muchas herramientas integradas</td>
    <td>Puede ser más lento que opciones más ligeras</td>
    <td></td>
    <td>Muy útil para desarrollo web completo de forma rápida</td>
  </tr>
</table>

---

# CHECKLIST DE CALIDAD

### Diseño de Base de Datos
* [ ] Trazabilidad con el SRS, donde las tablas coinciden con las entidades Releases, Servicios, Features, TestCases y Usuarios.
* [ ] Restricciones de estado, por ejemplo, Release.Estatus limitado mediante ENUM o CHECK según el Diccionario de Datos.
* [ ] Restricciones de unicidad mediante UNIQUE en Servicios.Nombre para evitar duplicados.
* [ ] Integridad referencial con llaves foráneas correctas en la jerarquía Servicio → Feature → TestCase.
* [ ] Validación de tipos, restringiendo TestCase.Tipo a valores permitidos como funcional, regresión, entre otros.
* [ ] Seguridad mediante el uso de campos hashPassword definidos como VARCHAR(255) para almacenamiento cifrado.
* [ ] Inmutabilidad mediante reglas que eviten la edición de Releases después de su creación.

### Diseño de Servicios Web
* [ ] Cobertura de la WBS mediante endpoints CRUD para todos los módulos definidos en el proyecto.
* [ ] Validación de reglas de negocio, como asegurar que fechaLanzamiento ≥ fechaCreacion.
* [ ] Autorización con restricciones de acceso implementadas por roles como Admin, Dev y Read-only.
* [ ] Estandarización de contratos con nombres en JSON alineados al Diccionario de Datos.
* [ ] Validación de la lógica de empaquetado para la generación de paquetes de prueba.
* [ ] Manejo de errores mediante respuestas HTTP estándar como 400, 401 y 403 configuradas en el router del proyecto.
* [ ] Capacidad de filtrado mediante parámetros de búsqueda por servicio, fechas y etiquetas.

### Diseño de UI
* [ ] Flujo de navegación alineado completamente con los wireframes y el SRS.
* [ ] Jerarquía visual que respete el flujo Servicio → Feature → TestCase.
* [ ] Accesibilidad mediante campos obligatorios marcados y validaciones en tiempo real.
* [ ] Vistas adaptadas por rol, ocultando acciones de edición a usuarios Read-only.
* [ ] Consistencia terminológica mediante el uso estricto del glosario Release, Feature y Test Case.
* [ ] Confirmación de acciones mediante modales de advertencia para eliminaciones o cambios críticos.
* [ ] Retroalimentación del sistema con mensajes claros de éxito o error después de operaciones de escritura.
