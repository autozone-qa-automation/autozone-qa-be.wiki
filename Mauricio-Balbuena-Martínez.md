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

**FRAMEWORKS PARA BACKEND**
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
    <td>Esta seria la base de toda la creación del backend</td>
  </tr>
  <tr>
    <td>Spring MVC</td>
    <td>Java</td>
    <td>Alta</td>
    <td>Permite organizar bien los endpoints y controladores</td>
    <td>Requiere buena estructura</td>
    <td></td>
    <td>Para manejar las APIs REST del sistema</td>
  </tr>
  <tr>
    <td>Spring Data</td>
    <td>Java</td>
    <td>Alta</td>
    <td>Hace más fácil trabajar con la base de datos</td>
    <td>A veces oculta lo que pasa por debajo</td>
    <td></td>
    <td>Para manejar la persistencia de datos</td>
  </tr>
  <tr>
    <td>Spring Security</td>
    <td>Java</td>
    <td>Media</td>
    <td>Maneja login, roles y permisos</td>
    <td>Configurarlo puede ser complicado</td>
    <td></td>
    <td>Para proteger la aplicación</td>
  </tr>
  <tr>
    <td>Spring Cloud</td>
    <td>Java</td>
    <td>Media</td>
    <td>Ayuda si se quiere escalar a microservicios</td>
    <td>Puede ser demasiado para algo simple</td>
    <td></td>
    <td>Pensando en crecimiento futuro del sistema</td>
  </tr>
</table>

