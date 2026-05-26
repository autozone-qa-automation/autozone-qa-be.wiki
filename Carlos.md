# Comparativa de Tecnologías - Proyecto AZ Automation



## 🏗️ Frontend

| Framework / Herramienta | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **React + Vite** | JavaScript | Compilación ultra rápida y gran ecosistema. | Gestión de estados compleja en apps grandes. | **Sí** | Base ideal para un frontend ágil con tiempos de carga mínimos. |
| **Flutter** | Dart | UI consistente en iOS/Android con un solo código. | Requiere aprender Dart. | | Garantiza estética visual superior sin duplicar el equipo de desarrollo. |
| **Next.js** | TypeScript | Optimización SEO y renderizado híbrido (SSR/SSG). | Mayor complejidad en el despliegue inicial. | | Excelente si el proyecto requiere visibilidad en buscadores o carga instantánea. |
| **Vue.js** | JavaScript | Curva de aprendizaje suave y gran reactividad. | Menos ofertas laborales/librerías que React. | | Una alternativa ligera para dashboards internos rápidos de prototipar. |
| **Svelte** | JS / TS | Sin Virtual DOM; el código es altamente eficiente. | Ecosistema más pequeño y joven. | | Ideal para aplicaciones con alta densidad de datos que requieren máximo rendimiento. |
| **Angular** | TypeScript | Framework "todo incluido" con estructura estricta. | Muy pesado para proyectos pequeños; verbosidad. | | Recomendado solo si el equipo de frontend es muy numeroso y requiere reglas rígidas. |

---

## ⚙️ Backend

| Framework / Herramienta | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Spring Boot** | Java | Estándar industrial, muy seguro y robusto. | Arranque más lento que Node.js. | **Sí** | Aporta la solidez necesaria para el manejo de datos y bases de datos SQL. |
| **NestJS** | TypeScript | Arquitectura sólida inspirada en Angular. | Curva de aprendizaje inicial elevada. | | Mantiene el backend organizado y facilita el crecimiento sin deuda técnica. |
| **FastAPI** | Python | Altísimo rendimiento (Asíncrono) y autogeneración de Docs. | Menos maduro que Django en grandes sistemas. | | Perfecto para integrar módulos de IA o automatización de scripts rápidamente. |
| **Go (Fiber)** | Go | Concurrencia nativa excelente y binarios ligeros. | Sintaxis minimalista que puede ser tediosa. | | La mejor opción para microservicios que procesan miles de peticiones por segundo. |
| **Django** | Python | "Baterías incluidas" (Admin, Auth, ORM ya integrados). | Puede ser demasiado rígido y lento en ejecución. | | Ideal para un desarrollo extremadamente rápido (MVP) con alta seguridad. |
| **Express.js** | JavaScript | El estándar de Node.js; extremadamente flexible. | No impone estructura; fácil crear código "espagueti". | | Útil para middlewares sencillos o servicios de orquestación rápidos. |

---

# Aseguramiento de Calidad: Checklists de Diseño - Proyecto AutoZone

Este documento contiene los checklists necesarios para la revisión de los artefactos de diseño del proyecto de automatización. El objetivo es identificar defectos de manera temprana y asegurar que los productos cumplan con los estándares definidos.

---

## 1. Diseño de Base de Datos (Modelo Relacional)
*Basado en el Diccionario de Datos y el diagrama ER.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **DB.1** | ¿Cada tabla cuenta con una Clave Primaria (PK) única y autoincremental? | [ ] | |
| **DB.2** | ¿Se mantienen las convenciones de nomenclatura (CamelCase/snake_case) de forma consistente? | [ ] | |
| **DB.3** | ¿Las Claves Foráneas (FK) coinciden exactamente en tipo de dato con su PK de origen? | [ ] | |
| **DB.4** | ¿Los campos obligatorios (NOT NULL) están correctamente identificados en el diccionario? | [ ] | |
| **DB.5** | ¿La tabla `ReleasedFeatures` resuelve correctamente la relación M:N entre Releases y Features? | [ ] | |
| **DB.6** | ¿El campo `hashPassword` tiene una longitud suficiente (255) para algoritmos de cifrado modernos? | [ ] | |
| **DB.7** | ¿Se definieron valores por defecto o tipos `ENUM` para estados (ej. Estatus en Releases)? | [ ] | |
| **DB.8** | ¿La estructura permite el borrado lógico mediante el campo `isActive` en la tabla Usuarios? | [ ] | |

---

## 2. Diseño de Servicios Web (APIs)
*Enfoque en la arquitectura de servicios y comunicación de datos.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **API.1** | ¿Cada servicio tiene una descripción de propósito alineada con los requerimientos del negocio? | [ ] | |
| **API.2** | ¿Se han definido las URLs base y la estructura de los endpoints para cada recurso? | [ ] | |
| **API.3** | ¿Los métodos HTTP (GET, POST, PUT, DELETE) se usan correctamente según la acción? | [ ] | |
| **API.4** | ¿El diseño contempla la validación de roles (admin, dev, read_only) para el acceso a servicios? | [ ] | |
| **API.5** | ¿Se han definido los formatos de entrada y salida (JSON) para las peticiones? | [ ] | |
| **API.6** | ¿Existe una relación clara entre los `Test Cases` y los servicios que deben validar? | [ ] | |
| **API.7** | ¿Se incluyen códigos de respuesta estándar (200 OK, 201 Created, 400 Bad Request, etc.)? | [ ] | |

---

## 3. Diseño de UI (Interfaz de Usuario)
*Basado en los prototipos de baja/alta fidelidad (Wireframes).*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **UI.1** | ¿La interfaz utiliza los colores corporativos de AutoZone (Rojo, Naranja, Gris)? | [ ] | |
| **UI.2** | ¿El menú lateral (Sidebar) es consistente en todas las vistas (Dashboard, Releases, etc.)? | [ ] | |
| **UI.3** | ¿Los elementos de acción (Botones "+ New") son visualmente jerárquicos y fáciles de localizar? | [ ] | |
| **UI.4** | ¿Existen indicadores visuales claros para el estatus de los Releases (Etiquetas de color)? | [ ] | |
| **UI.5** | ¿Los formularios de captura (ej. New Release) incluyen todos los campos del diccionario? | [ ] | |
| **UI.6** | ¿Se respeta la alineación y el espaciado (grid) en las tarjetas de información de servicios? | [ ] | |
| **UI.7** | ¿El diseño es intuitivo para el flujo de trabajo: Feature -> Test Case -> Script? | [ ] | |
| **UI.8** | ¿La tipografía es legible y mantiene una jerarquía de títulos (H1, H2, Cuerpo)? | [ ] | |

---

## Notas de Revisión
* **P:** Pasa (Cumple el criterio).
* **F:** Falla (Requiere corrección).
* **NA:** No Aplica.


# Aseguramiento de Calidad: Checklist de Revisión de Código - Proyecto de Automatización

Este documento contiene la lista de verificación (checklist) formal utilizada para guiar las revisiones por pares (*peer reviews*), recorridos (*walkthroughs*) e inspecciones formales de código fuente dentro del repositorio del proyecto. El objetivo fundamental es la detección e identificación temprana de defectos, reduciendo la deuda técnica y mitigando los costos de calidad asociados a correcciones en etapas tardías del ciclo de vida del software.

---

## Directrices de Aplicación
- **Flujo de Trabajo:** Este checklist debe ser completado de manera obligatoria como parte del proceso de *Pull Request* (PR) antes de fusionar cualquier cambio a la rama principal (`main` o `develop`).
- **Estados de Evaluación:**
  - **[ ] P (Pasa):** El código cumple plenamente con el criterio de aceptación.
  - **[ ] F (Falla):** El código no cumple con el criterio. Requiere la apertura de un comentario de revisión y una corrección mandatoria.
  - **[ ] NA (No Aplica):** El criterio no es pertinente para la naturaleza del archivo o componente evaluado.

---

## 1. Código Alineado con el Diseño (DSN)
*Verificación de la correspondencia entre la implementación técnica y los artefactos de diseño/arquitectura aprobados.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **DSN.1** | ¿La estructura del código (clases, componentes, módulos) refleja fielmente el diagrama de clases y la arquitectura del sistema establecida? | [ ] | |
| **DSN.2** | ¿Los endpoints, controladores y modelos implementados coinciden exactamente en ruta, método HTTP y estructura con la especificación de la API? | [ ] | |
| **DSN.3** | ¿Las entidades de persistencia y operaciones de bases de datos respetan los tipos de datos, restricciones (PK, FK, NULL) y relaciones definidas en el Modelo Relacional? | [ ] | |
| **DSN.4** | ¿El flujo de lógica e interacción entre servicios corresponde con los diagramas de secuencia o flujos de negocio documentados? | [ ] | |

---

## 2. Seguimiento de Estándares de Codificación (STD)
*Evaluación de la legibilidad, mantenibilidad y consistencia del código mediante el uso de convenciones estilísticas e idiomáticas.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **STD.1** | ¿Se respetan estrictamente las convenciones de nomenclatura oficiales del lenguaje/framework del proyecto (ej. camelCase en JS/Java, snake_case en Python, PascalCase para clases)? | [ ] | |
| **STD.2** | ¿El código se encuentra libre de advertencias (*warnings*) del Linter o del compilador, y pasa las validaciones automáticas de estilo? | [ ] | |
| **STD.3** | ¿Se evita el uso de "números mágicos" o cadenas de texto quemadas (*hardcoded*), sustituyéndolos por constantes declaradas de forma semántica o variables de entorno? | [ ] | |
| **STD.4** | ¿La indentación, espaciado, uso de llaves y saltos de línea son consistentes en la totalidad de los archivos modificados? | [ ] | |

---

## 3. Código Comentado y Documentación de APIs (DOC)
*Validación de la claridad de la documentación técnica integrada directamente en el código fuente para desarrolladores y consumidores.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **DOC.1** | ¿Las interfaces públicas, clases y métodos complejos cuentan con bloques de documentación formal estructurada (Javadoc, JSDoc, Docstrings)? | [ ] | |
| **DOC.2** | ¿Los comentarios de documentación detallan explícitamente el propósito, los parámetros (`@param`), los valores de retorno (`@return`) y las excepciones lanzadas (`@throws`)? | [ ] | |
| **DOC.3** | ¿Los controladores de las APIs públicas están decorados con anotaciones de Swagger/OpenAPI, especificando descripciones de endpoints y códigos de estado HTTP (200, 201, 400, 500)? | [ ] | |
| **DOC.4** | ¿Se evitan los comentarios redundantes u obvios que solo repiten lo que hace el código, priorizando explicar el *por qué* en lugar del *cómo* en algoritmos complejos? | [ ] | |

---

## 4. Baja Complejidad Ciclomática y Estructura (CC)
*Garantía de la mantenibilidad, legibilidad y modularidad del software a través del control de la complejidad algorítmica.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **CC.1** | ¿La complejidad ciclomática de cada método/función individual se mantiene por debajo del límite aceptable (recomendado: $\leq 10$)? | [ ] | |
| **CC.2** | ¿Se evita el anidamiento excesivo de estructuras de control (bloques `if`, `for`, `while`, `switch`), limitándolo a un máximo de 3 niveles de profundidad? | [ ] | |
| **CC.3** | ¿Las funciones y métodos cumplen estrictamente con el Principio de Responsabilidad Única (SRP), ejecutando una sola tarea bien definida? | [ ] | |
| **CC.4** | ¿Se ha eliminado por completo el código muerto (funciones no invocadas, variables declaradas pero no utilizadas, bloques comentados)? | [ ] | |

---

## 5. No Exposición de Datos Sensibles y Seguridad (SEC)
*Validación de controles de seguridad en el código para prevenir fugas de información confidencial y vulnerabilidades críticas.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **SEC.1** | ¿El código se encuentra completamente libre de credenciales, tokens de API, contraseñas o llaves criptográficas *hardcoded* (quemadas en código)? | [ ] | |
| **SEC.2** | ¿Se asegura que ninguna información de identificación personal (PII) como nombres, correos o teléfonos, ni datos financieros se expongan directamente en logs, URLs o respuestas de error de la API? | [ ] | |
| **SEC.3** | ¿Los datos altamente confidenciales (como contraseñas, tokens de sesión o números de tarjeta) son debidamente enmascarados o cifrados antes de su almacenamiento o transmisión? | [ ] | |
| **SEC.4** | ¿Las consultas a bases de datos utilizan sentencias preparadas (*Prepared Statements*) o consultas parametrizadas a través del ORM para mitigar riesgos de inyección SQL? | [ ] | |

---

## 6. Uso Adecuado de Niveles de Logs (LOG)
*Verificación de la estrategia de rastreabilidad, observabilidad y manejo de logs durante el ciclo de ejecución del software.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **LOG.1** | ¿Se utiliza una librería de logging estándar del framework (ej. SLF4J, Winston, Log4j2) en lugar de salidas de consola genéricas (`System.out.println`, `console.log`)? | [ ] | |
| **LOG.2** | ¿Se emplean los niveles de severidad de forma correcta? (`DEBUG`/`TRACE` para trazas de desarrollo, `INFO` para hitos del negocio, `WARN` para anomalías controladas, `ERROR` para fallos críticos). | [ ] | |
| **LOG.3** | ¿Los bloques de captura de excepciones (`catch`) realizan un log formal del error e incluyen el *stack trace* completo en nivel `ERROR` en lugar de vaciar o ignorar la excepción? | [ ] | |
| **LOG.4** | ¿Los mensajes de log son claros, concisos y proveen suficiente contexto (ej. IDs de correlación, ID de transacción) para facilitar el diagnóstico en entornos productivos? | [ ] | |

---

## 7. Cobertura de Pruebas Unitarias (TST)
*Evaluación de la estrategia de pruebas a nivel de componentes para asegurar la resiliencia del código ante modificaciones futuras.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **TST.1** | ¿Cada nueva funcionalidad, clase o lógica de negocio expuesta cuenta con su respectivo set de pruebas unitarias automatizadas? | [ ] | |
| **TST.2** | ¿La cobertura de código (*code coverage*) general cumple con el umbral mínimo definido para el proyecto (ej. mínimo 80% de líneas y ramas cubiertas)? | [ ] | |
| **TST.3** | ¿Se aplican correctamente técnicas de aislamiento (*mocking*) mediante librerías del entorno (ej. Mockito, Jest Mocks) para aislar llamadas a APIs externas o bases de datos? | [ ] | |
| **TST.4** | ¿Las pruebas unitarias validan tanto el camino feliz (*happy path*) como los escenarios alternos y de manejo de errores (*edge cases*, excepciones, entradas inválidas)? | [ ] | |

---

## 8. Cobertura de Casos Especiales y Robustez (SPC)
*Sección crítica para mitigar fallos en condiciones extremas, asincronía, concurrencia y límites operativos.*

| ID | Criterio de Aceptación | Estado (P/F/NA) | Observaciones |
|:---|:---|:---:|:---|
| **SPC.1** | **Manejo de Valores Nulos/Vacíos:** ¿El código valida explícitamente la presencia de objetos nulos (`null`), colecciones vacías o cadenas en blanco (`""`) antes de operar con ellos para prevenir excepciones como `NullPointerException`? | [ ] | |
| **SPC.2** | **Condiciones Extremanas y de Borde (Edge Cases):** ¿Los algoritmos e iteraciones validan correctamente los límites lógicos superior e inferior (ej. índices `0`, tamaños máximos de arreglos, desbordamiento numérico o *overflow*)? | [ ] | |
| **SPC.3** | **Concurrencia y Asincronía:** ¿En los bloques de código asíncronos (`async/await`, promesas, hilos), se manejan adecuadamente los estados de carrera (*race conditions*), bloqueos mutuos (*deadlocks*) y la correcta liberación de subprocesos? | [ ] | |
| **SPC.4** | **Liberación de Recursos:** ¿Se garantiza el cierre automático o explícito de conexiones a bases de datos, descriptores de archivos, sockets y flujos de memoria (`Streams`) incluso cuando ocurren excepciones, utilizando estructuras como `try-with-resources` o bloques `finally`? | [ ] | |
| **SPC.5** | **Políticas de Reintento y Timeouts:** ¿Las llamadas externas a microservicios o APIs de terceros cuentan con límites de tiempo de espera (*timeouts*) y políticas adaptativas de reintento (*backoff*) configuradas explícitamente para evitar congelar el sistema? | [ ] | |
| **SPC.6** | **Manejo de Carga Elevada (Idempotencia):** ¿Los endpoints que realizan mutaciones críticas en el estado de la aplicación (como transacciones o inserciones en la BD) implementan mecanismos de idempotencia o validación de duplicados ante peticiones repetidas? | [ ] | |

---

## Notas de Revisión y Criterios de Aprobación
* **P:** Pasa (Cumple el criterio).
* **F:** Falla (Requiere corrección inmediata antes del Merge).
* **NA:** No Aplica.
