# Frameworks

| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Spring Boot** | Java | Ecosistema robusto, seguridad nativa (Spring Security) y gran soporte para JPA/Hibernate. | Curva de aprendizaje técnica y configuración inicial más lenta que micro-frameworks. | **SÍ** |Es el estándar ideal para cumplir con el **IEEE 1016** y gestionar la lógica compleja de Releases y Test Cases del SRS. |
| **React.js** | JavaScript | Renderizado eficiente (Virtual DOM) y alta disponibilidad de librerías para agilizar el Frontend. | Requiere manejo de estado externo (como Redux) para aplicaciones densas en datos. | **SÍ** |Facilita el desarrollo modular de los componentes de UI definidos en el WBS, permitiendo un MVP funcional rápidamente. |
| **Django** | Python | Incluye un panel administrativo automático y ORM potente de fábrica ("Batteries included"). | El acoplamiento de sus componentes dificulta integraciones muy específicas con entornos Java. | **NO** |Aunque es eficiente, el equipo y el plan de recursos ya están orientados a Java; el cambio introduciría un riesgo crítico de retraso. |
| **Angular** | TypeScript | Framework integral con estructura estricta que impone excelentes prácticas de arquitectura. | Curva de aprendizaje muy elevada y mayor peso en los archivos finales (bundle size). | **NO** | React ofrece una integración más ágil con las herramientas de visualización de reportes solicitadas en el proyecto. |
| **Express.js** | Node.js | Extremadamente ligero y flexible; ideal para microservicios y prototipado rápido. | Carece de la estructura robusta y validaciones nativas necesarias para un sistema empresarial complejo. | **NO** |No ofrece las validaciones de tipos y seguridad que Java proporciona por defecto para el control de calidad. |
| **Flask** | Python | Simplicidad absoluta; permite construir una API funcional con muy pocas líneas de código. | No es apto para sistemas que escalarán a niveles complejos de gestión de roles y servicios. | **NO** | Insuficiente para cubrir los requerimientos no funcionales de mantenibilidad y escalabilidad del SRS. |





| Librería / Herramienta | Lenguaje | Framework | Finalidad | Pros | Contras | Sel. | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **JUnit 5** | Java | Spring Boot | Pruebas Unitarias | Soporte total para pruebas de regresión e integración continua. | Requiere configuración de mocks adicionales (Mockito). | **SÍ** | Indispensable para cumplir con el aseguramiento de calidad y el estándar **IEEE 29119**. |
| **Axios** | JS | React | Comunicación | Manejo sencillo de promesas y transformación automática de JSON. | Ninguno significativo para el alcance de este proyecto. | **SÍ** | Facilita la conexión fluida entre los módulos de gestión de servicios y el servidor. |
| **Material UI (MUI)** | JS | React | Interfaz de Usuario | Componentes listos para usar que aseguran consistencia visual. | Puede generar una apariencia genérica si no se personaliza. | **SÍ** | Acelera la entrega de los bloques INC1 e INC2 al no programar componentes desde cero. |
| **Swagger / OpenAPI** | N/A | Spring Boot | Documentación | Genera documentación interactiva automática para el equipo Frontend. | Requiere mantenimiento constante de las anotaciones en el código. | **SÍ** | Mitiga el riesgo de cuellos de botella en la comunicación técnica entre desarrolladores. |
| **Redux Toolkit** | JS | React | Gestión de Estado | Centraliza la información de la sesión y los datos de los casos de prueba. | Añade una capa de complejidad técnica al desarrollo del frontend. | **SÍ** | Necesario para manejar la persistencia de datos complejos mientras el usuario navega en el sistema. |

#Checklist

## 🎯 Instrucciones de Revisión
Para que la revisión sea considerada válida y libre de ambigüedad:
1. **Evidencia Obligatoria:** Cada fila debe contar con el ID exacto del requisito, caso de uso o regla de negocio del SRS en la columna de trazabilidad.
2. **Evaluación Binaria:** El cumplimiento es **Sí**, **No** o **N/A** (No Aplica). No se aceptan cumplimientos parciales; si falta un detalle, se marca como "No" y se levanta un ticket de corrección.
3. **Cobertura Exhaustiva:** Se debe cruzar este checklist junto con la Matriz de Trazabilidad de Requisitos (RTM) para asegurar que no existan omisiones.

---

## 🗄️ 1. Diseño de Base de Datos (Modelo Relacional / E-R)

Este checklist valida la estructura de persistencia, asegurando que soporte el 100% de la funcionalidad y reglas de datos estipuladas.

| ID | Criterio de Revisión (Objetivo y Medible) | ID Requisito / Sección SRS (Evidencia) | Cumple (Sí/No/N/A) | Comentarios / Acción Requerida |
| :--- | :--- | :--- | :--- | :--- |
| **BD-01** | **Trazabilidad & Cobertura:** ¿Cada entidad y tabla en el diagrama mapea directamente a un Requisito de Datos (Data Requirement) del SRS sin omisiones? | *[Insertar ID Req]* | | |
| **BD-02** | **Cobertura Funcional:** ¿Los campos diseñados permiten almacenar toda la información requerida para la ejecución de *todos* los Requisitos Funcionales del sistema? | *[Insertar IDs Req. Funcional]* | | |
| **BD-03** | **Reglas de Negocio (Restricciones):** ¿Las llaves primarias, foráneas, restricciones `UNIQUE` y `NOT NULL` reflejan explícitamente las reglas de negocio descritas en el SRS? | *[Insertar ID Regla Negocio]* | | |
| **BD-04** | **Reglas de Negocio (Validaciones):** ¿Se incluyen constraints tipo `CHECK` o triggers para validaciones de dominio y límites numéricos definidos en el documento de requisitos? | *[Insertar ID Regla Negocio]* | | |
| **BD-05** | **Flujos y Transacciones:** ¿El diseño soporta la atomicidad y el manejo de estados necesarios para los flujos de error y cancelación de transacciones definidos en los Casos de Uso? | *[Insertar ID Caso de Uso]* | | |
| **BD-06** | **Claridad:** ¿Se provee un diccionario de datos con tipos, longitudes y descripciones claras para que los desarrolladores backend lo implementen sin ambigüedad? | *[Insertar Sección SRS]* | | |

---

## 🔌 2. Diseño de Servicios Web (API / Endpoints)

Este checklist asegura que las interfaces de comunicación backend expongan la lógica de negocio correctamente, manejando todos los escenarios previstos.

| ID | Criterio de Revisión (Objetivo y Medible) | ID Requisito / Caso de Uso (Evidencia) | Cumple (Sí/No/N/A) | Comentarios / Acción Requerida |
| :--- | :--- | :--- | :--- | :--- |
| **API-01** | **Trazabilidad & Cobertura:** ¿Existe al menos un endpoint documentado (ej. Swagger/OpenAPI) para cada Requisito Funcional del SRS que requiera procesamiento del servidor? | *[Insertar ID Req. Funcional]* | | |
| **API-02** | **Flujos Principales:** ¿Los endpoints principales definen explícitamente los *request payloads* y retornan los códigos HTTP de éxito (2xx) correspondientes al flujo ideal? | *[Insertar ID Caso de Uso]* | | |
| **API-03** | **Flujos Alternos y de Error:** ¿Se documentan respuestas específicas, códigos de error (4xx, 5xx) y mensajes estructurados para *cada* escenario de error y excepción del SRS? | *[Insertar ID Flujo Alterno]* | | |
| **API-04** | **Reglas de Negocio:** ¿Los esquemas de validación de entrada del servicio restringen tipos de datos, formatos y campos obligatorios de acuerdo con las reglas de negocio? | *[Insertar ID Regla Negocio]* | | |
| **API-05** | **Comportamiento y Seguridad:** ¿Se especifica claramente el mecanismo de autenticación y los roles requeridos para ejecutar el endpoint, cruzando con la matriz de permisos del SRS? | *[Insertar Req. Seguridad]* | | |
| **API-06** | **Claridad:** ¿Las rutas (URIs), métodos (GET, POST, etc.) y nombres de variables en el JSON siguen la convención de nomenclatura definida, sin dejar espacio a interpretaciones? | *[N/A - Estándar Interno]* | | |

---

## 🖥️ 3. Diseño de Interfaz de Usuario (UI / Prototipos)

Este checklist valida que los mockups y prototipos interactivos permitan al usuario cumplir con sus objetivos, respetando las validaciones y ofreciendo la retroalimentación adecuada.

| ID | Criterio de Revisión (Objetivo y Medible) | ID Requisito / Escenario (Evidencia) | Cumple (Sí/No/N/A) | Comentarios / Acción Requerida |
| :--- | :--- | :--- | :--- | :--- |
| **UI-01** | **Trazabilidad & Cobertura:** ¿El prototipo incluye todas las pantallas necesarias para cubrir el 100% de los Requisitos Funcionales orientados al usuario? | *[Insertar ID Req. Funcional]* | | |
| **UI-02** | **Alineación Flujo Principal:** ¿La navegación del prototipo permite recorrer paso a paso el "Happy Path" descrito en cada Caso de Uso del SRS sin interrupciones? | *[Insertar ID Caso de Uso]* | | |
| **UI-03** | **Alineación Flujos Alternos:** ¿Existen vistas, modales o estados visuales definidos para los flujos alternos (ej. recuperación de contraseña, cancelación de proceso)? | *[Insertar ID Flujo Alterno]* | | |
| **UI-04** | **Alineación Flujos de Error:** ¿El diseño detalla explícitamente cómo y dónde se mostrarán los mensajes de error del sistema (ej. banners, tooltips, toasts) ante fallos? | *[Insertar ID Flujo Error]* | | |
| **UI-05** | **Reglas de Negocio en Frontend:** ¿La interfaz restringe la entrada de datos (ej. maxLength, tipos de input, deshabilitar botones) reflejando las pre-condiciones del SRS? | *[Insertar ID Regla Negocio]* | | |
| **UI-06** | **Claridad:** ¿Todos los componentes visuales (botones, formularios, tablas) cuentan con especificaciones claras de estados (Hover, Active, Disabled, Error) para el equipo de Frontend? | *[N/A - Estándar UX/UI]* | | |

---