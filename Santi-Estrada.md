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
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Entidades y relaciones</b></td>
    </tr>
    <tr>
      <td align="center"><b>1</b></td>
      <td>Están todas las entidades del SRS: Release, Servicio, Feature, Test Case, Tag, Script y Usuario.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>2</b></td>
      <td>Las relaciones Release → Servicio → Feature → Test Case usan llaves foráneas.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>3</b></td>
      <td>Un Release se asocia a un solo servicio (restricción del SRS).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Atributos y tipos de datos</b></td>
    </tr>
    <tr>
      <td align="center"><b>4</b></td>
      <td>Release.estado solo acepta 'Borrador' o 'Activo' y TestCase.tipo solo 'Regresion' u 'On-demand'.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>5</b></td>
      <td>Los campos obligatorios del SRS son NOT NULL (nombre de Release, título de Test Case, pasos, salida esperada).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>6</b></td>
      <td>El nombre del Servicio tiene restricción UNIQUE.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Integridad y seguridad</b></td>
    </tr>
    <tr>
      <td align="center"><b>7</b></td>
      <td>La base de datos está al menos en 3FN, sin datos duplicados.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>8</b></td>
      <td>Un Release no se puede editar después de creado (excepto el estatus).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>9</b></td>
      <td>Las contraseñas se guardan con hash, nunca en texto plano (RNF-06).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>10</b></td>
      <td>Existe diagrama Entidad-Relación y diccionario de datos actualizados.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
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
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Diseño general y URLs</b></td>
    </tr>
    <tr>
      <td align="center"><b>1</b></td>
      <td>Hay endpoints para cada épico del SRS (Reportes, Releases, Servicios, Features, Test Cases, Scripts).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>2</b></td>
      <td>Las URLs usan sustantivos en plural y los métodos HTTP correctos (GET, POST, PUT/PATCH, DELETE).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>3</b></td>
      <td>El API tiene versionamiento en la URL (ej. /api/v1/releases).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Datos y respuestas</b></td>
    </tr>
    <tr>
      <td align="center"><b>4</b></td>
      <td>Peticiones y respuestas usan JSON con validación de datos de entrada.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>5</b></td>
      <td>El endpoint de reportes acepta filtros por servicio, fecha y tag.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>6</b></td>
      <td>Se usan códigos HTTP correctos y las respuestas de error tienen mensaje claro (RNF-08).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Seguridad y rendimiento</b></td>
    </tr>
    <tr>
      <td align="center"><b>7</b></td>
      <td>Todos los endpoints van por HTTPS y requieren token de autenticación.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>8</b></td>
      <td>Aplica autorización por roles (Developer, Administrador, Solo lectura).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>9</b></td>
      <td>Las consultas responden en menos de 2 segundos y reportes en menos de 5 (RNF-01, RNF-02).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>10</b></td>
      <td>Existe documentación del API (Swagger / OpenAPI) con ejemplos.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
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
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Cobertura de pantallas del SRS</b></td>
    </tr>
    <tr>
      <td align="center"><b>1</b></td>
      <td>Existen pantallas de Login, Releases, Servicios, Features y Test Cases con la información del SRS.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>2</b></td>
      <td>Existe pantalla de Reportes con búsqueda por servicio, fecha y tag, y descarga CSV.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>3</b></td>
      <td>Existe pantalla para generar y descargar el paquete de scripts de regresión.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Navegación y formularios</b></td>
    </tr>
    <tr>
      <td align="center"><b>4</b></td>
      <td>Los formularios marcan los campos obligatorios y muestran errores claros cerca del campo.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>5</b></td>
      <td>Hay mensajes de confirmación al crear, editar y eliminar, con confirmación previa al borrar (RNF-10).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Consistencia y accesibilidad</b></td>
    </tr>
    <tr>
      <td align="center"><b>6</b></td>
      <td>Misma paleta de colores, tipografía y estilo de botones en todas las pantallas (RNF-09).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>7</b></td>
      <td>Contraste WCAG mínimo 4.5:1 y tamaño de letra legible.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>8</b></td>
      <td>Funciona en Chrome, Firefox, Edge y Safari, y se adapta a escritorio, tableta y celular (RNF-13).</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr style="background-color:#D9E5F1;color:#2E5C8A;">
      <td colspan="5"><b>Roles y prototipo</b></td>
    </tr>
    <tr>
      <td align="center"><b>9</b></td>
      <td>El rol Solo lectura no ve botones de crear, editar ni eliminar.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
    <tr>
      <td align="center"><b>10</b></td>
      <td>Existe prototipo navegable (Figma) que cubre los wireframes del SRS.</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
      <td align="center">☐</td>
    </tr>
  </tbody>
</table>