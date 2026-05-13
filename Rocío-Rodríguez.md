## Definición de tecnologías web

### Backend

| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|----------|----------|------|---------|-----------|---------------|
| Node.js | TypeScript | Arquitectura organizada, uso de TypeScript y buena escalabilidad | Requiere entender su estructura y conceptos desde el inicio | Sí | Lo elegiría porque permite desarrollar el backend de forma ordenada y escalable, lo que facilitaría el mantenimiento del proyecto |
| Ruby on Rails | Ruby | Permite desarrollar rápido gracias a sus herramientas integradas | Menor rendimiento y menor uso actualmente | No | No lo elegiría porque, aunque es rápido para desarrollar, actualmente no es tan utilizado y hay opciones más modernas |
| Laravel | PHP | Sintaxis clara, muchas herramientas incluidas y buena documentación | Puede volverse pesado en proyectos grandes | No | No lo elegiría porque en aplicaciones grandes podría afectar el rendimiento |
| FastAPI | Python | Alto rendimiento, moderno y fácil para crear APIs | Comunidad más pequeña | Sí | Lo elegiría porque es muy rápido y facilita la creación de APIs eficientes. Además, se me facilita más programar en Python |
| Koa.js | JavaScript | Minimalista y ligero | Mucha configuración manual | No | No lo elegiría porque requiere configurar muchas cosas desde cero |

### Frontend

| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|----------|----------|------|---------|-----------|---------------|
| Svelte | JavaScript | Muy rápido y ligero | Comunidad pequeña | No | No lo elegiría porque no es tan común y tiene menos soporte |
| React | JavaScript / TypeScript | Flexible, reutilización de componentes y gran comunidad | Necesita configuración adicional | Sí | Lo elegiría porque permite crear interfaces dinámicas y tiene mucho soporte |
| SolidJS | JavaScript | Excelente rendimiento | Poco soporte y comunidad pequeña | No | No lo elegiría porque todavía no tiene suficiente adopción |
| Tailwind CSS | CSS | Desarrollo rápido y diseño personalizado | Clases largas y menos legible | Sí | Lo elegiría porque permite diseñar interfaces rápidamente y mantener consistencia |
| Material UI | JavaScript | Componentes listos y diseño uniforme | Menor personalización | No | No lo elegiría porque limita la personalización del diseño |

### Librerías

| Librería | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
|----------|----------|----------|-----------|------|---------|-----------|---------------|
| Fetch API | JavaScript | React | Realizar peticiones HTTP | No requiere instalación, es nativo | Manejo de errores más manual | Sí | Lo elegiría porque permite hacer peticiones sin depender de librerías externas |
| Jest | JavaScript | React / Node | Pruebas automatizadas | Fácil de usar y configurar | Menos flexible en algunos casos | Sí | Lo elegiría porque facilita la implementación de pruebas |
| Prisma | TypeScript | Node.js | ORM para base de datos | Tipado fuerte y consultas simples | Limitaciones en consultas complejas | Sí | Lo elegiría porque simplifica el manejo de la base de datos |
| Mockito | Java | Spring / Java | Simular objetos en pruebas | Facilita pruebas unitarias | Puede ser complejo al inicio | Sí | Lo elegiría porque permite probar el código de forma aislada |
| Log4j | Java | Spring / Java | Manejo de logs | Permite registrar eventos y errores | Configuración inicial | No | No lo elegiría porque no es indispensable para el proyecto |

## Calidad de Software, Revisión de Diseño

### Diseño de Base de Datos
|  | Punto | Cumple | No cumple |
|----------|----------|----------|----------|
| 1 | Cada tabla del modelo debe poder relacionarse con por lo menos un requisito funcional del SRS |  |  |
| 2 | Todos los requisitos que almacenan información del SRS tienen una tabla o entidad correspondiente |  |  |
| 3 | Todas las tablas tienen una llave primaria definida |  |  |
| 4 | Las relaciones definidas entre tablas (1 a N, 1 a 1...) coinciden con los flujos descritos en el SRS |  |  |
| 5 | Las columnas que se definieron como obligatorias tienen restricción NOT NULL |  |  |
| 6 | Los nombres de las tablas están en Camel Case y en plural |  |  |
| 7 | Todos los ID´s son autoincrementales |  |  |
| 7 | Los nombres de las tablas pueden ser relacionados con lo descrito en el SRS, sin abreviaciones y descriptivos de su contenido |  |  |

### Diseño de Servicios Web

### Diseño de UI
