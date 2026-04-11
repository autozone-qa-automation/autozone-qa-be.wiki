# Frameworks

## Backend
| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|-----------|----------|------|---------|-----------|---------------|
| **Laravel** | PHP | - Plantillas y widgets que aceleran el desarrollo <br>- ORM propio sin necesidad de SQL <br>- Documentación exhaustiva | - Escasez de desarrolladores capacitados <br>- Soporte integrado limitado <br>- Actualizaciones pueden generar incompatibilidades | No | El equipo no tiene experiencia en PHP, lo que representa una curva de aprendizaje significativa. |
| **Flask** | Python | - Muy flexible y fácil de entender <br>- Ideal para microservicios y prototipos rápidos <br>- Documentación sólida | - Manejo de solicitudes secuencial <br>- Mayor riesgo de seguridad por módulos externos <br>- Proyectos grandes difíciles de mantener | No | La falta de estructura puede derivar en inconsistencias dentro de un equipo grande. |
| **Django** | Python | - Desarrollo rápido con principio DRY <br>- "Batteries included": auth, sesiones y BD integrados <br>- Seguridad integrada contra XSS y SQL injection | - Curva de aprendizaje alta <br>- Estructura monolítica poco flexible <br>- Overhead en operaciones complejas de BD | No | El equipo no tiene experiencia en Python ni en el ORM de Django, y su estructura monolítica no se alinea con la arquitectura del proyecto. |
| **Spring Boot** | Java | - Configuración rápida con anotaciones automáticas <br>- Soporte nativo para pruebas unitarias e integración <br>- Acceso al ecosistema Spring completo | - Estilo opinionated que limita el control <br>- Dependencias adicionales que aumentan el tiempo de carga <br>- Requiere conocer los módulos de Spring | Sí | Su configuración rápida, soporte para pruebas y amplia compatibilidad con bases de datos lo hacen ideal. El ecosistema Spring garantiza seguridad, escalabilidad y mantenimiento a largo plazo. |
| **Express** | JavaScript | - Arquitectura minimalista y modular <br>- Middleware flexible para auth, logging y validación <br>- Curva de aprendizaje corta | - Sin estructura estándar, genera inconsistencias <br>- Middlewares acumulados complican el mantenimiento <br>- Validación e inyección de dependencias requieren librerías externas | No | Su falta de estructura estándar representa un riesgo en un equipo grande. |


## Frontend
| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|-----------|----------|------|---------|-----------|---------------|
| **Angular** | TypeScript, JavaScript | - Respaldado por Google <br>- TypeScript mejora la calidad del código <br>- Two-way data binding y lazy loading integrados | - Curva de aprendizaje pronunciada <br>- Genera mucho código boilerplate <br>- Popularidad en declive frente a React y Vue | No | Su alta complejidad y boilerplate excesivo no se justifican para el alcance del proyecto. |
| **React** | JavaScript, TypeScript | - Gran comunidad y ecosistema maduro <br>- Componentes reutilizables y fácil mantenimiento <br>- Flexible e ideal para proyectos escalables | - Bundle size más grande que Svelte <br>- JSX puede ser difícil para principiantes <br>- Requiere librerías externas para routing y estado | Sí | El equipo tiene experiencia previa con React, maximizando la productividad. Su ecosistema maduro facilita integrar las librerías necesarias para el dashboard de AutoZone. |
| **Svelte** | JavaScript | - Sin Virtual DOM, código más eficiente <br>- Sintaxis simple con menos boilerplate <br>- Aplicaciones más ligeras | - Comunidad pequeña con recursos limitados <br>- Ecosistema reducido de herramientas <br>- Menos oportunidades laborales | No | Su ecosistema limitado y comunidad reducida representan un riesgo para un proyecto académico de tiempo limitado. |
| **Vue.js** | JavaScript | - Curva de aprendizaje suave <br>- Framework muy ligero <br>- Data binding flexible y buena documentación | - Documentación mayormente en chino <br>- Sin soporte de grandes empresas <br>- Escasez de desarrolladores experimentados | No | La barrera del idioma en su documentación y falta de soporte empresarial son factores de riesgo frente a React. |
| **Flutter** | Dart | - Desarrollo multiplataforma con un solo codebase <br>- Compila a código nativo <br>- Respaldado por Google | - Apps de mayor tamaño <br>- Dart es poco familiar para la mayoría <br>- Rendimiento web inferior a frameworks tradicionales | No | Está orientado al desarrollo móvil y el uso de Dart introduce una curva de aprendizaje innecesaria para el stack del proyecto. |
# Librerías

## Backend
| Librería | Finalidad | Framework | Selección | Justificación |
|----------|-----------|----------------------|-----------|---------------|
| **Jakarta Validation** | Validación de datos de entrada con anotaciones (`@NotNull`, `@Size`, `@Email`) | Spring Boot | Sí | Se integra nativamente con Spring Boot sin dependencias adicionales, garantizando la integridad de los datos antes de procesarlos. |
| **Lombok** | Elimina boilerplate generando getters, setters, constructores y builders automáticamente | Spring Boot | Sí | Hace el código más limpio y legible. Es ampliamente adoptado en el ecosistema Spring Boot. |
| **Mongoose** | ODM para interactuar con MongoDB desde Node.js mediante esquemas y modelos | Express | No | Si usamos Spring Boot, esta no aplica. |
| **Flask-SQLAlchemy** | ORM para gestionar bases de datos relacionales en proyectos Flask con Python | Flask | No | Si usamos Spring Boot, esta no aplica. |
| **JUnit 5 + Mockito** | Pruebas unitarias e integración con soporte para mocks y simulación de dependencias | Spring Boot | Sí | Es el estándar de testing en Spring Boot. |


## Frontend
| Librería | Finalidad | Framework | Selección | Justificación |
|----------|-----------|----------------------|-----------|---------------|
| **Axios** | Cliente HTTP para peticiones al backend con manejo automático de JSON e interceptores | React, Vue, Angular, Svelte | Sí | Estándar para consumir la API REST de Spring Boot. Sus interceptores centralizan autenticación y manejo de errores. |
| **React Query (TanStack)** | Fetching, caching y sincronización automática de datos remotos | React, Vue | Sí | Elimina el manejo manual de estados de loading/error y mantiene actualizados los datos de regresión en tiempo real. |
| **NgRx** | Gestión de estado global basada en Redux para Angular | Angular | No | Si usamos React, esta no aplica. |
| **Pinia** | Manejo de estado global para Vue.js, sucesor de Vuex | Vue.js | No | Si usamos React, esta no aplica. |
| **Recharts** | Visualización de datos y gráficas declarativas sobre D3.js | React | Sí | Permite mostrar métricas del dashboard de AutoZone con componentes listos para React, sin la complejidad de D3 puro. |