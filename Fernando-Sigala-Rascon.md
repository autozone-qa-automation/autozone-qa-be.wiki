# Checklists de revision de diseño

## 1. Diseño de Base de Datos
- [ ] Checar que la jerarquía Release -> Servicio -> Feature -> Test Case esté bien con sus llaves foráneas.
- [ ] Validar que Release.estado solo permita "Borrador" o "Activo" según el diccionario.
- [ ] Ver que el nombre del servicio tenga el constraint de Unique para que no haya duplicados.
- [ ] Asegurar que el diseño no permita editar un Release después de creado (regla Release.edit).
- [ ] Revisar que los tipos de datos (IDs, strings, fechas) coincidan con el Apéndice A.
- [ ] Confirmar que las tablas tengan campos de tags y fechas para que funcionen los filtros de reportes.
- [ ] Validar que TestCase.tipo solo acepte "Regresion" u "On-demand" para evitar errores de datos.

## 2. Diseño de Servicios Web (APIs)
- [ ] Que existan los endpoints básicos para el CRUD de servicios, features y casos de prueba.
- [ ] Que los servicios de reportes acepten filtros por rango de fechas, tag y nombre.
- [ ] Meter validación de token/sesión en todos los endpoints menos en el login (RES-03).
- [ ] El endpoint de exportación debe estar configurado para devolver archivos .csv.
- [ ] Definir errores 400 o similares para cuando quieran registrar nombres de servicios que ya existen.
- [ ] Validar que el servicio truene si mandan campos obligatorios vacíos en el request.
- [ ] Asegurar que el servicio de generación de paquete incluya los scripts sin ejecutarlos.

## 3. Diseño de UI (Prototipos)
- [ ] Que se pueda navegar desde el release hasta los test cases sin perderse en el flujo.
- [ ] Marcar los campos obligatorios en los formularios para que el usuario sepa qué llenar.
- [ ] Poner alertas de confirmación antes de borrar servicios o cualquier otra entidad.
- [ ] Que los campos de los releases salgan bloqueados si el release ya fue creado.
- [ ] Que las tablas de reportes tengan exactamente las mismas columnas que pide el SRS.
- [ ] Que el login y el botón de logout estén visibles y no escondidos.
- [ ] Que los filtros de fecha en la sección de reportes permitan elegir un inicio y un fin.