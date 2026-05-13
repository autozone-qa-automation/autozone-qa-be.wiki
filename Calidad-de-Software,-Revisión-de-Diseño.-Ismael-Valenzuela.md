# Design Review Checklist

## 1. Checklist estándar general para todos los artefactos de diseño

**Aplica a:** Diseño de Base de Datos, Diseño de Servicios Web y Diseño de UI.

| ID | Criterio estándar general | Descripción | Evidencia esperada |
|---|---|---|---|
| STD-01 | Trazabilidad directa con el SRS | Cada elemento del diseño debe estar relacionado con un requerimiento, restricción, requisito no funcional, entidad o flujo definido en el SRS. | Matriz de trazabilidad diseño, sección/requerimiento del SRS. |
| STD-02 | Cobertura de requerimientos funcionales | El diseño debe cubrir las funciones principales del sistema: autenticación, releases, servicios, features, test cases, reportes, descarga CSV y generación/descarga de scripts. | Lista de requerimientos cubiertos y evidencia de que no existen omisiones funcionales relevantes. |
| STD-03 | Alineación con flujos principales, alternos y de error | El diseño debe contemplar los flujos de creación, consulta, edición, eliminación, filtrado, generación, descarga, validaciones, confirmaciones, errores y estados vacíos cuando correspondan. | Flujos, diagramas, contratos, wireframes o reglas documentadas. |
| STD-04 | Representación de reglas de negocio y validaciones | El diseño debe incorporar las reglas de negocio del SRS, incluyendo campos obligatorios, unicidad, permisos, estados, relaciones jerárquicas y restricciones de edición. | Reglas documentadas, validaciones, constraints, permisos o mensajes de error. |
| STD-05 | Claridad, verificabilidad y reducción de ambigüedad | El diseño debe ser claro, medible y verificable, de manera que distintos revisores puedan evaluarlo y llegar a conclusiones similares. | Nombres consistentes, criterios medibles, estructura clara y evidencia verificable. |

## 2. Checklist especializado: Diseño de Base de Datos

| ID | Criterio especializado | Descripción | Evidencia esperada |
|---|---|---|---|
| BD-01 | Modelo de entidades principales | El modelo de base de datos debe incluir las entidades necesarias para representar Release, Servicio, Feature, Test Case, Script, Reporte, Usuario, Rol y Tag. | Diagrama entidad-relación y diccionario de datos. |
| BD-02 | Relación jerárquica del SRS | La base de datos debe representar correctamente la estructura jerárquica Release, Servicio, Feature, Test Case. | Llaves primarias, llaves foráneas, cardinalidades y reglas de integridad referencial. |
| BD-03 | Restricción de Release con un solo Servicio | El diseño debe garantizar que cada Release esté asociado únicamente a un Servicio, respetando la restricción definida en el SRS. | FK "service_id" en Release o relación equivalente con restricción documentada. |
| BD-04 | Validaciones de unicidad y obligatoriedad | El diseño debe impedir servicios duplicados, nombres obligatorios vacíos, features duplicados donde aplique y test cases incompletos en sus campos requeridos. | Constraints "UNIQUE", "NOT NULL", enums y validaciones documentadas. |
| BD-05 | Soporte para reportes, CSV y scripts | El modelo debe permitir consultar reportes por servicio, tag y rango de fechas, así como asociar scripts a Test Cases para su generación y descarga. | Tablas, relaciones, índices o consultas diseñadas para reportes y generación/descarga de scripts. |

## 3. Checklist especializado: Diseño de Servicios Web

| ID | Criterio especializado | Descripción | Evidencia esperada |
|---|---|---|---|
| WS-01 | Endpoints alineados con los módulos del SRS | El diseño de servicios web debe incluir endpoints para autenticación, releases, servicios, features, test cases, reportes y scripts. | Catálogo de endpoints con método HTTP, ruta y propósito. |
| WS-02 | Contratos claros de entrada y salida | Cada endpoint debe definir sus parámetros, body, respuesta esperada, códigos HTTP y posibles mensajes de error. | Documentación tipo OpenAPI/Swagger o tabla de contratos. |
| WS-03 | Validación de reglas de negocio | Los servicios web deben validar campos obligatorios, duplicados, asociaciones, estatus, permisos y restricciones antes de crear, editar o eliminar información. | Validaciones por endpoint y respuestas "400", "401", "403", "404" o "409". |
| WS-04 | Control de acceso y roles | Los endpoints deben aplicar autenticación y autorización de acuerdo con los roles Developer, Administrador y Solo lectura. | Middleware, matriz de permisos y pruebas de acceso autorizado/no autorizado. |
| WS-05 | Generación y descarga sin ejecución interna | Los servicios web deben permitir generar y descargar CSV o scripts sin ejecutar ni compilar scripts dentro de la plataforma. | Endpoints de descarga y validación de restricciones RES-01, RES-05 y RES-06. |

## 4. Checklist especializado: Diseño de UI

| ID | Criterio especializado | Descripción | Evidencia esperada |
|---|---|---|---|
| UI-01 | Pantallas principales del sistema | La interfaz debe contemplar pantallas para login, releases, servicios, features, test cases, reportes y generación/descarga de scripts. | Wireframes o prototipo navegable. |
| UI-02 | Navegación jerárquica clara | La interfaz debe permitir recorrer y comprender visualmente la relación Release, Servicio, Feature, Test Case. | Breadcrumbs, enlaces, secciones anidadas o navegación visual clara. |
| UI-03 | Formularios con campos del SRS | Los formularios deben incluir los campos requeridos para Release, Servicio, Feature y Test Case conforme al SRS. | Wireframes de creación, edición y detalle con campos visibles. |
| UI-04 | Validaciones y retroalimentación al usuario | La interfaz debe mostrar errores por campos obligatorios, confirmaciones de creación, edición o eliminación, y mensajes de éxito o error en descargas y generación de scripts. | Estados de error, mensajes de éxito, confirmaciones y validaciones visuales. |
| UI-05 | Reportes y descargas en interfaz | La pantalla de reportes debe permitir filtrar por servicio, tag y rango de fechas, seleccionar releases mediante checkbox y descargar el reporte en CSV. | Wireframe de reportes con filtros, tabla de resultados, selección y botón de descarga. |