| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|-----------|----------|------|---------|-----------|---------------|
| **Spring Boot** | Java | Ecosistema maduro, seguridad robusta con Spring Security y excelente soporte para JPA/Hibernate. | Configuración inicial verbose y curva de aprendizaje más pronunciada que micro-frameworks. | SÍ | Permite modelar entidades complejas de QA como casos de prueba, bugs y releases, con control de transacciones y roles por equipo. |
| **React.js** | JavaScript | Virtual DOM eficiente y gran ecosistema de librerías para construir dashboards y vistas de seguimiento. | Requiere librerías adicionales como Redux y React Router para gestión de estado y navegación. | SÍ | Facilita la construcción de interfaces interactivas para registrar, filtrar y visualizar el estado de las pruebas en tiempo real. |
| **Angular** | TypeScript | Framework todo-en-uno con estructura estricta; ideal para equipos grandes con convenciones claras. | Curva de aprendizaje muy elevada y mayor peso en los archivos finales (bundle size). | NO | React permite un arranque más ágil del proyecto y cuenta con más librerías especializadas para dashboards de seguimiento de QA. |
| **Django** | Python | Panel administrativo automático útil para gestionar datos; ORM potente de fábrica. | Requiere cambio de lenguaje, rompiendo la homogeneidad del stack Java del equipo. | NO | Introducir Python en un equipo orientado a Java generaría riesgo de retraso y dificultades en el mantenimiento del sistema. |
| **Vue.js** | JavaScript | Curva de aprendizaje suave y sintaxis clara; buena opción para equipos con experiencia mixta. | Ecosistema más reducido que React para componentes especializados como tablas de resultados y gráficas de cobertura. | NO | React dispone de librerías más maduras para los módulos de reporte y visualización del estado de pruebas que requiere el sistema. |

| Librería / Herramienta | Lenguaje | Framework | Finalidad | Pros | Contras | Sel. | Justificación |
|------------------------|----------|-----------|-----------|------|---------|------|---------------|
| **Spring Security** | Java | Spring Boot | Autenticación y Autorización | Control granular de roles y permisos con soporte nativo para JWT y OAuth2. | Configuración inicial compleja para escenarios avanzados de multi-rol. | SÍ | Necesario para diferenciar los niveles de acceso entre testers, líderes de QA y desarrolladores dentro del sistema. |
| **JUnit 5** | Java | Spring Boot | Pruebas Unitarias | Soporte completo para pruebas de regresión e integración continua junto con Mockito. | Requiere configuración adicional de mocks para servicios con dependencias externas. | SÍ | Garantiza la calidad del propio sistema de gestión de QA, validando la lógica de registro y actualización de casos de prueba. |
| **Axios** | JS | React | Comunicación HTTP | Manejo sencillo de promesas y transformación automática de JSON al consumir la API REST. | Ninguno significativo para el alcance de este proyecto. | SÍ | Permite conectar el frontend con los endpoints del backend para consultar, crear y actualizar casos de prueba y bugs en tiempo real. |
| **Material UI (MUI)** | JS | React | Interfaz de Usuario | Componentes listos para usar como tablas, chips de estado y modales que aceleran el desarrollo. | Puede generar apariencia genérica si no se personaliza con el tema del sistema. | SÍ | Agiliza la construcción de vistas de seguimiento de pruebas con componentes visuales claros para el equipo de QA. |
| **Redux Toolkit** | JS | React | Gestión de Estado | Centraliza el estado global de filtros, sesión activa y resultados de pruebas entre módulos. | Añade complejidad técnica al frontend; requiere conocimiento previo del patrón Flux. | SÍ | Indispensable para mantener consistencia al navegar entre módulos como el tablero de bugs, casos de prueba y reportes de cobertura. |





# Checklist de revisión de artefactos de diseño

## Diseño de base de datos

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | Todos los nombres de las tablas están en inglés, minúsculas y en plural. | | |
| 2 | Los nombres son descriptivos y no contienen abreviaturas. | | |
| 3 | Cada tabla tiene una llave primaria. | | |
| 4 | Las restricciones NOT NULL están aplicadas a columnas obligatorias. | | |
| 5 | No hay datos duplicados en tablas. | | |
| 6 | Los tipos de datos de cada columna son los esperados. | | |

## Diseño de servicios web

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | Los endpoints siguen la nomenclatura RESTful: sustantivos en plural, sin verbos en la URL. | | |
| 2 | Los métodos HTTP se usan correctamente: GET (consulta), POST (creación), PUT (reemplazo), PATCH (actualización parcial), DELETE (eliminación). | | |
| 3 | La versión de la API está incluida en la URL base: /api/v1. | | |
| 4 | Los VOs tienen validaciones de Jakarta. | | |
| 5 | Los recursos no encontrados regresan un 404 con un mensaje claro y sin stack traces. | | |
| 6 | La API está documentada en Swagger. | | |

## Diseño de la interfaz de usuario

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | El frontend es consistente con el Figma. | | |
| 2 | Los mensajes de operación exitosa, error e informativos deben mantener un diseño consistente. | | |
| 3 | Los formularios deben usar etiquetas descriptivas. | | |
| 4 | Los campos obligatorios están visualmente indicados. | | |
| 5 | Los errores de validación se muestran inline para identificar el campo que se debe corregir. | | |
| 6 | Las llamadas HTTP están encapsuladas en hooks, no se hace una llamada directamente. | | |
