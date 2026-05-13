<h2>Frontend</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th>Librería / Framework</th>
      <th>Lenguaje</th>
      <th>Tipo</th>
      <th>Finalidad</th>
      <th>Pros</th>
      <th>Cons</th>
      <th>Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>React</td>
      <td>JavaScript</td>
      <td>Framework</td>
      <td>Construcción de interfaces dinámicas</td>
      <td>Alta comunidad, reusable components</td>
      <td>Requiere configuración</td>
      <td>✅ Sí</td>
      <td>Ideal para manejar filtros, selección de features y generación dinámica</td>
    </tr>
    <tr>
      <td>Axios</td>
      <td>JavaScript</td>
      <td>Librería</td>
      <td>Consumo de APIs</td>
      <td>Fácil uso, basado en promesas</td>
      <td>Manejo manual de errores</td>
      <td>no</td>
      <td>Necesario para comunicación con backend</td>
    </tr>
    <tr>
      <td>Material UI</td>
      <td>JavaScript</td>
      <td>UI Library</td>
      <td>Componentes visuales</td>
      <td>Desarrollo rápido, diseño consistente</td>
      <td>Personalización limitada</td>
      <td>no</td>
      <td>Permite crear dashboards y tablas rápidamente</td>
    </tr>
    <tr>
      <td>Vue</td>
      <td>JavaScript</td>
      <td>Framework</td>
      <td>Alternativa ligera</td>
      <td>Fácil aprendizaje</td>
      <td>Menor adopción empresarial</td>
      <td>❌ No</td>
      <td>React es más estándar en empresas grandes</td>
    </tr>
    <tr>
      <td>Angular</td>
      <td>TypeScript</td>
      <td>Framework</td>
      <td>Framework completo</td>
      <td>Muy estructurado</td>
      <td>Complejo y pesado</td>
      <td>❌ No</td>
      <td>Excesivo para el alcance del proyecto</td>
    </tr>
  </tbody>
</table>
<br>
<h2>Backend</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th>Framework</th>
      <th>Lenguaje</th>
      <th>Pros</th>
      <th>Cons</th>
      <th>Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Spring Boot</td>
      <td>Java</td>
      <td>Estándar empresarial, escalable, seguro</td>
      <td>Curva de aprendizaje</td>
      <td>✅ Sí</td>
      <td>Ideal para sistemas corporativos como AutoZone</td>
    </tr>
    <tr>
      <td>Spring Security</td>
      <td>Java</td>
      <td>Manejo robusto de autenticación y autorización</td>
      <td>Configuración compleja</td>
      <td>✅ Sí</td>
      <td>Necesario para proteger acceso y datos</td>
    </tr>
    <tr>
      <td>Spring Data JPA</td>
      <td>Java</td>
      <td>Simplifica acceso a base de datos</td>
      <td>Alta abstracción</td>
      <td>✅ Sí</td>
      <td>Facilita manejo de relaciones (Services, Releases, Features)</td>
    </tr>
    <tr>
      <td>Node.js (Express)</td>
      <td>JavaScript</td>
      <td>Rápido y flexible</td>
      <td>Menos estructurado</td>
      <td>❌ No</td>
      <td>No cumple enfoque enterprise requerido</td>
    </tr>
    <tr>
      <td>Django</td>
      <td>Python</td>
      <td>Rápido desarrollo</td>
      <td>No es estándar en este entorno</td>
      <td>❌ No</td>
      <td>Se prioriza stack Java</td>
    </tr>
  </tbody>
</table>
<br>

<h2 style="color:#2E5C8A;">Checklist 1: Diseño de Base de Datos</h2>
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr style="background-color:#2E5C8A;color:#FFFFFF;">
      <th style="width:5%;">#</th>
      <th style="width:65%;">Punto a revisar</th>
      <th style="width:10%;">Cumple</th>
      <th style="width:10%;">No cumple</th>
      <th style="width:10%;">N/A</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Entidades y relaciones</b></td></tr>
    <tr><td align="center"><b>1</b></td><td>Están todas las entidades del SRS: Release, Servicio, Feature, Test Case, Tag, Script y Usuario.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>2</b></td><td>Cada tabla tiene su llave primaria definida.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>3</b></td><td>Las relaciones Release → Servicio → Feature → Test Case usan llaves foráneas.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>4</b></td><td>Un Release se asocia a un solo servicio (restricción del SRS).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Atributos y tipos de datos</b></td></tr>
    <tr><td align="center"><b>5</b></td><td>Release.estado solo acepta 'Borrador' o 'Activo'.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>6</b></td><td>TestCase.tipo solo acepta 'Regresion' u 'On-demand'.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>7</b></td><td>Feature.id es numérico y auto-incremental.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>8</b></td><td>Los campos obligatorios del SRS son NOT NULL (nombre de Release, título de Test Case, pasos, salida esperada).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>9</b></td><td>El nombre del Servicio tiene restricción UNIQUE.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Integridad y normalización</b></td></tr>
    <tr><td align="center"><b>10</b></td><td>La base de datos está al menos en 3FN, sin datos duplicados.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>11</b></td><td>Un Release no se puede editar después de creado (excepto el estatus).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>12</b></td><td>Hay índices en los campos que más se consultan (servicio, tag, fecha).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Seguridad y documentación</b></td></tr>
    <tr><td align="center"><b>13</b></td><td>Las contraseñas se guardan con hash, nunca en texto plano (RNF-06).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>14</b></td><td>La tabla de usuarios incluye el rol (Developer, Administrador, Solo lectura).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>15</b></td><td>Existe diagrama Entidad-Relación y diccionario de datos actualizados.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
  </tbody>
</table>
<br>

<h2 style="color:#2E5C8A;">Checklist 2: Diseño de Servicios Web</h2>
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr style="background-color:#2E5C8A;color:#FFFFFF;">
      <th style="width:5%;">#</th>
      <th style="width:65%;">Punto a revisar</th>
      <th style="width:10%;">Cumple</th>
      <th style="width:10%;">No cumple</th>
      <th style="width:10%;">N/A</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Diseño general y URLs</b></td></tr>
    <tr><td align="center"><b>1</b></td><td>Hay endpoints para cada épico: Reportes, Releases, Servicios, Features, Test Cases y Scripts.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>2</b></td><td>El API tiene versionamiento en la URL (ej. /api/v1/releases).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>3</b></td><td>Las URLs usan sustantivos en plural, no verbos.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>4</b></td><td>Los métodos HTTP se usan correctamente: GET, POST, PUT/PATCH, DELETE.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Datos y respuestas</b></td></tr>
    <tr><td align="center"><b>5</b></td><td>Peticiones y respuestas usan JSON con nombres de campo consistentes.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>6</b></td><td>Los datos de entrada se validan antes de procesar.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>7</b></td><td>El endpoint de reportes acepta filtros por servicio, fecha y tag.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>8</b></td><td>Se usan los códigos HTTP correctos (200, 201, 400, 401, 403, 404, 500).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>9</b></td><td>Las respuestas de error tienen un mensaje claro (RNF-08).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Seguridad</b></td></tr>
    <tr><td align="center"><b>10</b></td><td>Todos los endpoints van por HTTPS.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>11</b></td><td>Hay un login que devuelve token; los demás endpoints lo requieren.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>12</b></td><td>Aplica autorización por roles (Developer, Administrador, Solo lectura).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>13</b></td><td>Hay protección contra SQL Injection y XSS.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Rendimiento y archivos</b></td></tr>
    <tr><td align="center"><b>14</b></td><td>Las consultas responden en menos de 2 segundos (RNF-01).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>15</b></td><td>La generación de reportes no tarda más de 5 segundos (RNF-02).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>16</b></td><td>El endpoint de descarga genera un CSV o paquete de scripts con las columnas del SRS.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>17</b></td><td>Existe documentación del API (Swagger / OpenAPI) con ejemplos.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
  </tbody>
</table>
<br>

<h2 style="color:#2E5C8A;">Checklist 3: Diseño de UI</h2>
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr style="background-color:#2E5C8A;color:#FFFFFF;">
      <th style="width:5%;">#</th>
      <th style="width:65%;">Punto a revisar</th>
      <th style="width:10%;">Cumple</th>
      <th style="width:10%;">No cumple</th>
      <th style="width:10%;">N/A</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Cobertura de pantallas del SRS</b></td></tr>
    <tr><td align="center"><b>1</b></td><td>Existe pantalla de Login.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>2</b></td><td>Existe listado y detalle de Releases con la información del SRS.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>3</b></td><td>Existe listado y detalle de Servicios (con URLs externas y features).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>4</b></td><td>Existe detalle de Test Case con todos los campos (título, pre/postcondiciones, pasos, salida esperada).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>5</b></td><td>Existe pantalla de Reportes con búsqueda por servicio, fecha y tag, y descarga CSV.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>6</b></td><td>Existe pantalla para generar y descargar el paquete de scripts.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Navegación y formularios</b></td></tr>
    <tr><td align="center"><b>7</b></td><td>El usuario siempre sabe en qué pantalla está (título o breadcrumb).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>8</b></td><td>Hay sidebar o menú para moverse entre módulos.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>9</b></td><td>Los formularios marcan los campos obligatorios y muestran errores claros.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>10</b></td><td>Hay confirmación ANTES de eliminar.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>11</b></td><td>Hay mensajes de confirmación al crear, editar y eliminar (RNF-10).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Consistencia y accesibilidad</b></td></tr>
    <tr><td align="center"><b>12</b></td><td>Misma paleta de colores, tipografía y estilo de botones en todas las pantallas (RNF-09).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>13</b></td><td>Los textos de botones dicen claramente qué hacen (ej. 'Generar reporte', no 'OK').</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>14</b></td><td>Contraste de texto cumple WCAG (mínimo 4.5:1) y tamaño de letra legible.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>15</b></td><td>Funciona en Chrome, Firefox, Edge y Safari, y se adapta a escritorio/tableta/celular (RNF-13).</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;"><td colspan="5"><b>Roles y prototipo</b></td></tr>
    <tr><td align="center"><b>16</b></td><td>El rol Solo lectura no ve botones de crear, editar ni eliminar.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
    <tr><td align="center"><b>17</b></td><td>Existe prototipo navegable (Figma) que cubre los wireframes del SRS.</td><td align="center">☐</td><td align="center">☐</td><td align="center">☐</td></tr>
  </tbody>
</table>