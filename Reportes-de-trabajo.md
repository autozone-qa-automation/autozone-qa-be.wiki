
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <h1>Reporte de semana 2</h1>
</head>
<body>

<!--Seccion de la portada-->
<section><h2>Portada</h2>

<!--Datos del reporte-->
<table border="1" class="dataframe">
  <h3>Datos del reporte</h3>
  <tbody>
    <tr>
      <td>Proyecto:</td>
      <td>Automatización de pruebas</td>
    </tr>
    <tr>
      <td>Semana No.:</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Responsables:</td>
      <td>Daniel, Alonso, Carrillo</td>
    </tr>
    <tr>
      <td>Fecha del reporte:</td>
      <td>10 de abril del 2026</td>
    </tr>
  </tbody>
</table>

<!--Contenido del reporte-->
<table border="1" class="dataframe">
  <h3>Contenido del reporte</h3>
  <tbody>
    <tr>
      <td>1</td>
      <td>Defectos</td>
      <td>Registro y seguimiento de bugs</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Clockify</td>
      <td>Log de actividades y tiempo invertido</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Riesgos</td>
      <td>Plan y actualización de riesgos</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Retrospectiva</td>
      <td>Reflexión del periodo</td>
    </tr>
  </tbody>
</table>


<!--Seccion de defectos-->
</section><section><h2>Defectos</h2>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>#</th>
      <th>ID Defecto</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>¿Es Replicable?</th>
      <th>Pasos para Reproducir</th>
      <th>Módulo / Pantalla</th>
      <th>Resultado Actual</th>
      <th>Salida Esperada</th>
      <th>Quién lo encontró?</th>
      <th>Quién lo resolvió?</th>
      <th>Browser / Version</th>
      <th>Estado</th>
      <th>Prioridad</th>
      <th>Fecha de Resolución</th>
    </tr>
  </thead>
  
  <h3>🐛  REPORTE DE DEFECTOS</h3>
  <tbody>
    <tr>
      <td>1</td>
      <td>DEF-001</td>
      <td>El sistema no permite iniciar sesión con credenciales válidas y muestra un mensaje de error incorrecto.</td>
      <td>Chk</td>
      <td>Sí</td>
      <td>1. Ir a la pantalla de inicio de sesión<br>2.  Ingresar correo electrónico válido<br>3. Ingresar contraseña correcta\n4. Dar clic en “Iniciar sesión”</td>
      <td>Autenticación / Login</td>
      <td>Se muestra mensaje de error “Credenciales inválidas” y no permite el acceso, aun cuando los datos son correctos.</td>
      <td>El sistema debería autenticar al usuario correctamente y redirigirlo al dashboard principal.</td>
      <td>Eliel</td>
      <td>Fer</td>
      <td>Google Chrome 122.0 / Windows 10</td>
      <td>Pendiente</td>
      <td>Alta</td>
      <td>Pendiente</td>
    </tr>
  </tbody>
</table>


<!--Seccion de Clockify-->
</section><section><h2>Clockify</h2>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>#</th>
      <th>ID Ticket Jira</th>
      <th>Actividad</th>
      <th>Descripción breve</th>
      <th>Tiempo invertido</th>
      <th>Fecha fin</th>
      <th>Responsable</th>
    </tr>
  </thead>

  <h3>⏱  REGISTRO CLOCKIFY – ACTIVIDADES</h3>
  <tbody>
    <tr>
      <td>1</td>
      <td>ACT-001</td>
      <td>Hacer reporte</td>
      <td>Se nos encargó hacer un reporte donde tuviera todas las especificaciones dadas por el profesor.</td>
      <td>0h 30m</td>
      <td>2026-03-26</td>
      <td>Fer</td>
    </tr>
    <tr>
      <td>2</td>
      <td>ACT-002</td>
      <td>Crear organización de Github y los repositorios</td>
      <td>Crear una organización en github para contener los repositorios del proyecto</td>
      <td>1hr</td>
      <td>2026-04-07</td>
      <td>Alonso</td>
    </tr>
    <tr>
      <td>3</td>
      <td>ACT-003</td>
      <td>Configurar repo BE y FE</td>
      <td>Crear un baseline para cada repositorio, configurar dependecian y paquetes esenciales para poder comenzar con el desarrollo</td>
      <td>3hr</td>
      <td>2026-04-08</td>
      <td>Alonso</td>
    </tr>
    <tr>
      <td>4</td>
      <td>ACT-004</td>
      <td>Configurar ambientes de GCP</td>
      <td>Crear los ambientes de DEV y UAT asi como la instancia de Cloud Run</td>
      <td>6h</td>
      <td>2026-04-09</td>
      <td>Alonso</td>
    </tr>
    <tr>
      <td>5</td>
      <td>ACT-005</td>
      <td>Configurar los runners de Github Actions</td>
      <td>Crear un YML para el proceso de CI/CD para ambos repositorios</td>
      <td>2h</td>
      <td>2026-04-10</td>
      <td>Alonso</td>
    </tr>
    <tr>
      <td>6</td>
      <td>ACT-006</td>
      <td>Hacer reporte de la semana 2</td>
      <td>Agregar las actividades realizadas durante la semana 2 a un reporte y subirlo en la wiki del repositorio de backend</td>
      <td>1h 30m</td>
      <td>2026-04-10</td>
      <td>Daniel</td>
    </tr>
  </tbody>
</table>



<!--Seccion de Riesgos-->
</section><section><h2>Riesgos</h2><table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>ID</th>
      <th>Riesgo</th>
      <th>Causa</th>
      <th>Consecuencia</th>
      <th>Probabilidad</th>
      <th>Impacto</th>
      <th>Nivel de riesgo</th>
      <th>Mitigación</th>
      <th>Contingencia</th>
    </tr>
  </thead>
  
  <h3>⚠️  PLAN DE RIESGOS – ACTUALIZACIÓN SEMANAL</h3>
  <tbody>
    <tr>
      <td>PR-001</td>
      <td>Alta curva de aprendizaje</td>
      <td>Los desarrolladores no cuentan con experiencia en Java o Javascript</td>
      <td>Retrasos en el cronograma, mala estimación de tickets, trabajo mal distribuido</td>
      <td>4</td>
      <td>4</td>
      <td>16</td>
      <td>Realizar cursos previos de las tecnologías en las cuales se requieran reforzar conocimientos</td>
      <td>Contratar developers con basta experiencia en el tech stack requerdio</td>
    </tr>
    <tr>
      <td>PR-002</td>
      <td>Conflictos de integración de código</td>
      <td>Los desarrolladores trabajando en paralelo en historias relacionadas durante el mismo Sprint</td>
      <td>Sobrescritura de código accidental o errores pesados al mergear branches, generando retrabajo.</td>
      <td>4</td>
      <td>3</td>
      <td>12</td>
      <td>Mantener un buen uso de ramas branches independientes por historia, y procurar trabajar en diferentes files para evitar merge conflicts</td>
      <td>Organizar una sesión rápida de pair programming entre los desarrolladores afectados para resolver los conflictos juntos.</td>
    </tr>
    <tr>
      <td>PR-003\n</td>
      <td>Mala estimación de tiempos de desarrollo\n</td>
      <td>Es difícil medir la complejidad real de las tareas en las etapas iniciales de la planeación del proyecto\n</td>
      <td>Los developers no pueden terminar sus tickets en la cantidad de puntos asignados, retrasando los Sprints posteriores.\n</td>
      <td>3</td>
      <td>4</td>
      <td>12</td>
      <td>Dividir las historias grandes en subtareas técnicas muy pequeñas y realizar sesiones de Planning Poker detalladas.\n</td>
      <td>Organizar una sesión rápida de pair programming entre los desarrolladores afectados para resolver los conflictos juntos.</td>
    </tr>
    <tr>
      <td>PR-004</td>
      <td>Cuellos de botella por dependencias entre tareas</td>
      <td>Un desarrollador no puede avanzar en su ticket porque depende de que otro termine su parte primero.</td>
      <td>Tiempos muertos donde un miembro del equipo está inactivo mientras otro está sobrecargado de trabajo.</td>
      <td>4</td>
      <td>4</td>
      <td>16</td>
      <td>Definir un buen flujo de trabajo, orden de depencia de tickets, y definidir datos y estructuras globales para usar como datos mock.</td>
      <td>Reasignar temporalmente al desarrollador inactivo para que haga pair programming y ayude a terminar la tarea que está bloqueando el flujo.\n</td>
    </tr>
    <tr>
      <td>PR-005</td>
      <td>Código roto en la rama principa</td>
      <td>Un desarrollador manda un MR sin correr o testear a fondo sus cambios y los git gardeners lo aprueban rapidamente por alta carga de trabajo</td>
      <td>El proyecto deja de compilar para el resto de los desarrolladores al hacer "pull", bloqueando el trabajo de todos hasta que se arregle.</td>
      <td>2</td>
      <td>5</td>
      <td>10</td>
      <td>Prohibir push actions directos a main y hacer obligatorio que al menos un code review de los gitgardeners</td>
      <td>Identificar el commit defectuoso y hacer un rebase, droppeando ese commit y sacandolo de la rama main</td>
    </tr>
    <tr>
      <td>PR-006</td>
      <td>Cambio de requerimientos a mitad del desarrollo</td>
      <td>El Product Owner cambia su opinion de una funcionalidad que ya esta en requerimientos, y sobre la cual ya se ha trabajado</td>
      <td>Trabajo realizado en vano y necesidad de replantear la lógica en muy poco tiempo</td>
      <td>3</td>
      <td>5</td>
      <td>15</td>
      <td>Validar la lógica, los datos y los prototipos con los stakeholders antes de escribir una sola línea de código de las tareas de prioridad Crítica.</td>
      <td>Pausar el desarrollo afectado, estimar nuevamente el esfuerzo del nuevo requerimiento y sacar tareas de menor prioridad del Sprint</td>
    </tr>
    <tr>
      <td>PR-007</td>
      <td>Dinero limitado de GCP</td>
      <td>Se expande la base de datos y aumente el cobro dentro de GCP</td>
      <td>El presupuesto dentro de GCP se acaba más rapido de lo planeado orignalmente y se corta el acceso antes de acabar el proyecto</td>
      <td>2</td>
      <td>5</td>
      <td>10</td>
      <td>Prohibir expandir la base de datos y buscar maneras de trabajar con la base de datos que tenemos actualmente</td>
      <td>Desconectar la base de datos de GCP y migrar a otro servicio para hostear la base de datos</td>
    </tr>
    <tr>
      <td>PR-008</td>
      <td>Dinero limitado de github actions</td>
      <td>Se hacen diversos deploys inecesarios o constantes</td>
      <td>El pipeline de CI/CD se detiene por falta de presupuesto en github actions</td>
      <td>3</td>
      <td>5</td>
      <td>15</td>
      <td>Limitar la cantidad de deploys que se hacen mensualmente</td>
      <td>Hacer code reviews manuales antes de hacer pull request por parte de cada developer</td> 
    </tr>
  </tbody>
</table>


<!--Seccion de Retrospectiva-->
</section><section><h2>Retrospectiva</h2>

<h3>🔄  RETROSPECTIVA DEL PERIODO</h3>


<!--¿Qué salió bien?-->
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>#</th>
      <th>Detalle</th>
    </tr>
  </thead>

  <h4>✅  ¿Qué salió bien?</h4>
  <tbody>
    <tr>
      <td>1</td>
      <td>Configuración inicial de los repositorios terminada en tiempo y forma</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Configuración inicial de las reglas de los repositorios solidas</td>
    </tr>
    <tr>
      <td>3</td>
      <td>El flujo del proyecto dentro de los repositorios se establecio claramente</td>
    </tr>
  </tbody>
</table>

<!--¿Qué salió bien?-->
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>#</th>
      <th>Detalle</th>
    </tr>
  </thead>

  <h4>🔧  ¿Qué se puede mejorar?</h4>
  <tbody>
    <tr>
      <td>1</td>
      <td>Mejorar el trackeo de las horas con clockify para conocer el verdadero tiempo invertido</td>
    </tr>
  </tbody>
</table>

</section>
</body>
</html>