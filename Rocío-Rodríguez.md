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
| 8 | Los nombres de las tablas pueden ser relacionados con lo descrito en el SRS, sin abreviaciones y descriptivos de su contenido |  |  |

### Diseño de Servicios Web
|  | Punto | Cumple | No cumple |
|----------|----------|----------|----------|
| 1 | Cada endpoint debe poder relacionarse con por lo menos un requisito funcional del SRS |  |  |
| 2 | Existe al menos un endpoint para cada operación funcional requerida por el sistema |  |  |
| 3 | Los endpoints usan correctamente métodos HTTP (GET, POST, PUT, DELETE) con Java |  |  |
| 4 | Las URLs tienen nombres en plural, con guiones medios en vez de espacios, sin verbos |  |  |
| 5 | Los response de cada endpoint tienen excepciones para duplicado, datos faltantes o error de ser necesarias y lo descrito en el SRS |  |  |
| 6 | Los servicios consideran validaciones de formato de datos (como Email) |  |  |
| 7 | Todos los archivos cuentan con el java doc definido como header |  |  |
| 8 | La documentación de API es clara y permite entender cómo usarla, incluso para alguien sin contexto de la aplicación |  |  |

### Diseño de UI
|  | Punto | Cumple | No cumple |
|----------|----------|----------|----------|
| 1 | Cada pantalla o vista corresponde a un requisito funcional del SRS |  |  |
| 2 | Todas las funciones que el usuario debe realizar descritas en el SRS están representadas en la interfaz |  |  |
| 3 | La navegación entre pantallas coincide con los flujos definidos en el SRS |  |  |
| 4 | Los campos obligatorios están visualmente identificados |  |  |
| 5 | Los formularios muestran mensajes de validación (qué se encuentra mal escrito) cuando hay errores de entrada |  |  |
| 6 | Los botones, colores y componentes mantienen consistencia visual en toda la aplicación |  |  |
| 7 | Los textos, etiquetas y mensajes son claros y no generan ambigüedad para el usuario, el usuario puede saber qué debe hacer con solo observar la pantalla |  |  |
| 8 | Cada pantalla tiene dos formas de ser accedida desde el flujo definido |  |  |

