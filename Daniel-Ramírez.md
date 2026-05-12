<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<h2>Frameworks</h2>
</head>
<body>

<!-- BACKEND -->
<table border="1">
  <tr>
    <td colspan="6"><strong>Backend</strong></td>
  </tr>
  <tr>
    <th>Framework</th>
    <th>Lenguaje</th>
    <th>Pros</th>
    <th>Contras</th>
    <th>Seleccion</th>
    <th>Justificacion</th>
  </tr>

  <tr>
    <td>Django</td>
    <td>Python</td>
    <td>ORM potente y<br>seguridad incluida</td>
    <td>Pesado e<br>Inflexible en<br>proyectos<br>Pequeños</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Express.js</td>
    <td>JavaScript (Node.js)</td>
    <td>Muy ligero y flexible<br>Gran ecosistema (npm)<br>Fácil integración con front</td>
    <td>No tiene estructura definida y<br>Requiere más configuración<br>manual</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Spring Boot</td>
    <td>Java</td>
    <td>Muy robusto y escalable,<br>ideal para aplicaciones<br>empresariales y con gran<br>integración con el<br>ecosistema Spring</td>
    <td>Alta curva de aprendisaje</td>
    <td>Si</td>
    <td>Es perfecto para sistemas grandes y críticos donde la<br>
        escalabilidad y mantenimiento son clave.<br><br>
        Ademas de ser framework que<br>
        utiliza autozon y facilita el proyecto,<br>
        pues luego no se tendra que modificar.</td>
  </tr>

  <tr>
    <td>Laravel</td>
    <td>PHP</td>
    <td>Sintaxis limpia y elegante,<br>gran comunidad e<br>incluye muchas<br>herramientas<br>(auth, routing, ORM)</td>
    <td>Tiene un rendimiento menor<br>comparado con Node o Go y<br>puede ser pesado en<br>proyectos grandes</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Ruby on Rails</td>
    <td>Ruby</td>
    <td>Desarrollo muy rápido,<br>convención sobre<br>configuración y<br>ecosistema maduro</td>
    <td>Menor rendimiento y<br>popularidad actual</td>
    <td></td>
    <td></td>
  </tr>
</table>

<br>

</body>

<head>
<meta charset="UTF-8">
<h2>Librerias</h2>
</head>
<body>

<!-- FRONTEND -->
<table border="1">
  <tr>
    <td colspan="8"><strong>Librerias de Frontend</strong></td>
  </tr>
  <tr>
    <th>Libreria</th>
    <th>Lenguaje</th>
    <th>Framework</th>
    <th>Finalidad</th>
    <th>Pros</th>
    <th>Contras</th>
    <th>Selección</th>
    <th>Justificacion</th>
  </tr>

  <tr>
    <td>React</td>
    <td>JavaScript / TypeScript</td>
    <td>Next.js, Remix, Gatsby</td>
    <td>Construcción de interfaces de<br>usuario basadas en componentes</td>
    <td>Gran comunidad y ecosistema,<br>reutilización de componentes<br>y alta escalabilidad</td>
    <td>Necesita herramientas<br>externas y tiene una<br>configuracion inicial<br>mas compleja</td>
    <td>Si</td>
    <td>Es la opción más sólida para aplicaciones modernas,<br>
        ademas de que ya lo ubicamos</td>
  </tr>

  <tr>
    <td>Vue.js</td>
    <td>JavaScript / TypeScript</td>
    <td>Nuxt.js</td>
    <td>Creación de interfaces reactivas y SPA</td>
    <td>Fácil de aprender,<br>sintaxis clara y<br>buen rendimiento</td>
    <td>Menor ecosistema que React</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Angular</td>
    <td>TypeScript</td>
    <td>Angular (ya es un<br>framework completo)</td>
    <td>Arquitectura completa, muy escalable<br>e incluye herramientas integradas</td>
    <td>Curva de aprendizaje alta</td>
    <td>Curva de aprendizaje alta</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Svelte</td>
    <td>JavaScript</td>
    <td>SvelteKit</td>
    <td>Crear interfaces optimizadas<br>compiladas a JS puro</td>
    <td>Muy rápido, menos código<br>y buen rendimiento</td>
    <td>Comunidad pequeña y menos herramientas</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>Recharts</td>
    <td>JavaScript / TypeScript</td>
    <td>Next.js, Create React App,<br>Vite (con React)</td>
    <td>Visualización de datos (gráficas)</td>
    <td>Fácil integración con React<br>y componentes reutilizables</td>
    <td>Depende de React y esta limitado frente a D3.js</td>
    <td></td>
    <td></td>
  </tr>

</table>

</body>

<head>
  <meta charset="UTF-8">
  <h2>Checklist - Diseño de Base de Datos</h2>
</head>
<body>

  <input type="checkbox" id="db1">
  <label for="db1">1. Cada tabla está relacionada con requisitos funcionales, casos de uso o secciones del SRS mediante referencias claras.</label>
  <br><br>

  <input type="checkbox" id="db2">
  <label for="db2">2. Todas las entidades necesarias para cubrir los requisitos funcionales están incluidas en el diseño.</label>
  <br><br>

  <input type="checkbox" id="db3">
  <label for="db3">3. Las relaciones entre tablas representan correctamente los flujos principales, alternos y de error.</label>
  <br><br>

  <input type="checkbox" id="db4">
  <label for="db4">4. Las reglas de negocio están reflejadas mediante restricciones y validaciones.</label>
  <br><br>

  <input type="checkbox" id="db5">
  <label for="db5">5. Cada tabla tiene una llave primaria definida y nombres consistentes.</label>
  <br><br>

  <input type="checkbox" id="db6">
  <label for="db6">6. Los tipos de datos seleccionados son adecuados para la información almacenada.</label>
  <br><br>

  <input type="checkbox" id="db7">
  <label for="db7">7. Las relaciones entre entidades están correctamente implementadas.</label>
  <br><br>

  <input type="checkbox" id="db8">
  <label for="db8">8. El diseño evita redundancia innecesaria y aplica normalización cuando corresponde.</label>
  <br><br>

  <input type="checkbox" id="db9">
  <label for="db9">9. Las restricciones importantes como UNIQUE, NOT NULL o DEFAULT están documentadas.</label>
  <br><br>

  <input type="checkbox" id="db10">
  <label for="db10">10. El diseño incluye evidencia verificable como diagramas ER o referencias al SRS.</label>

</body>

<head>
  <meta charset="UTF-8">
  <h2>Checklist - Diseño de Servicios Web</h2>
</head>
<body>

  <input type="checkbox" id="sw1">
  <label for="sw1">1. Cada endpoint está relacionado con requisitos funcionales o casos de uso mediante referencias claras.</label>
  <br><br>

  <input type="checkbox" id="sw2">
  <label for="sw2">2. Todos los endpoints necesarios para la funcionalidad están definidos sin omisiones.</label>
  <br><br>

  <input type="checkbox" id="sw3">
  <label for="sw3">3. Los endpoints utilizan correctamente métodos HTTP como GET, POST, PUT y DELETE.</label>
  <br><br>

  <input type="checkbox" id="sw4">
  <label for="sw4">4. Los flujos principales, alternos y de error están contemplados en el servicio.</label>
  <br><br>

  <input type="checkbox" id="sw5">
  <label for="sw5">5. Las respuestas incluyen códigos adecuados como 200, 201, 400, 404 y 409.</label>
  <br><br>

  <input type="checkbox" id="sw6">
  <label for="sw6">6. Los requestBody utilizan schemas bien estructurados y validaciones básicas.</label>
  <br><br>

  <input type="checkbox" id="sw7">
  <label for="sw7">7. Las reglas de negocio y restricciones del SRS están reflejadas en validaciones del servicio.</label>
  <br><br>

  <input type="checkbox" id="sw8">
  <label for="sw8">8. Cada endpoint incluye summary, description y tags claros.</label>
  <br><br>

  <input type="checkbox" id="sw9">
  <label for="sw9">9. El archivo cumple con OpenAPI 3.x y funciona correctamente en Swagger Editor.</label>
  <br><br>

  <input type="checkbox" id="sw10">
  <label for="sw10">10. El diseño incluye evidencia verificable como documentación OpenAPI y ejemplos de requests/responses.</label>

</body>

<head>
  <meta charset="UTF-8">
  <h2>Checklist - Diseño de UI</h2>
</head>
<body>

  <input type="checkbox" id="ui1">
  <label for="ui1">1. Cada pantalla o componente está relacionado con requisitos funcionales o casos de uso mediante referencias claras.</label>
  <br><br>

  <input type="checkbox" id="ui2">
  <label for="ui2">2. Todas las funcionalidades requeridas están representadas en la interfaz.</label>
  <br><br>

  <input type="checkbox" id="ui3">
  <label for="ui3">3. La UI contempla flujos principales, alternos y mensajes de error definidos en el SRS.</label>
  <br><br>

  <input type="checkbox" id="ui4">
  <label for="ui4">4. Las validaciones y reglas de negocio están reflejadas en formularios y componentes.</label>
  <br><br>

  <input type="checkbox" id="ui5">
  <label for="ui5">5. Los nombres, botones y mensajes son claros y consistentes.</label>
  <br><br>

  <input type="checkbox" id="ui6">
  <label for="ui6">6. La navegación sigue el flujo funcional definido en los casos de uso.</label>
  <br><br>

  <input type="checkbox" id="ui7">
  <label for="ui7">7. Los formularios muestran mensajes claros para errores y acciones exitosas.</label>
  <br><br>

  <input type="checkbox" id="ui8">
  <label for="ui8">8. El diseño mantiene consistencia visual entre componentes y pantallas.</label>
  <br><br>

  <input type="checkbox" id="ui9">
  <label for="ui9">9. Los elementos importantes de la interfaz son visibles y accesibles.</label>
  <br><br>

  <input type="checkbox" id="ui10">
  <label for="ui10">10. El diseño incluye evidencia verificable como mockups, wireframes o prototipos.</label>

</body>
</html>

