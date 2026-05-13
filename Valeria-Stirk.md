# Calidad de Software, Revisión de Diseño
### Checklist Diseño de Base de Datos
| No | Check | Complies |
|-----|-------------------------------------------------------------------|---------------|
| 1 | Todas las tablas tienen una llave primaria definida y correctamente identificada. |   |
| 2 | Los nombres de columnas son descriptivos, consistentes y siguen el mismo formato de nomenclatura definido para el proyecto (camelCase, snake_case, etc.). |   |
| 3 | El diseño de la base de datos cumple al menos con la Tercera Forma Normal (3FN). |   |
| 4 | Las cardinalidades de las relaciones (1:1, 1:N, N:M) corresponden con lo especificado en el SRS y en las reglas de negocio. |   |
| 5 | Los campos obligatorios definidos en el SRS tienen restricciones NOT NULL en la base de datos. |   |
| 6 | Cada entidad y atributo presente en el SRS está representado explícitamente en el modelo de base de datos, sin omisiones. |   |
| 7 | La base de datos implementada contiene exactamente las mismas tablas, relaciones, campos y tipos de datos definidos en el diagrama y el diccionario de datos. |   |

### Checklist Diseño de Servicios Web
| No | Check | Complies |
|-----|-------------------------------------------------------------------|---------------|
| 1 | Cada endpoint está asociado explícitamente a un requisito funcional, caso de uso o módulo definido en el SRS. |   |
| 2 | Todos los requisitos funcionales del SRS tienen al menos un endpoint o servicio que los soporta. |   |
| 3 | Los contratos de entrada (request DTO/VO) y salida (response DTO/VO) están claramente definidos, documentados y completamente alineados con los requisitos del SRS. |   |
| 4 | Todos los parámetros requeridos cuentan con validaciones definidas (null, vacío, longitud, formato, rango, etc.). |   |
| 5 | Las reglas de negocio definidas en el SRS están implementadas y validadas dentro de los servicios. |   |
| 6 | Los códigos de respuesta HTTP están correctamente mapeados según el resultado de cada operación (éxito, error funcional, error de validación). |   |
| 7 | Los escenarios alternos y de error definidos en el SRS están contemplados y manejados en el diseño del servicio. |   |

### Checklist Diseño de UI
| No | Check | Complies |
|-----|-------------------------------------------------------------------|---------------|
| 1 | La interfaz implementa todos los requisitos funcionales del SRS que involucran interacción con el usuario (pantallas, flujos y acciones). |   |
| 2 | Los formularios incluyen todos los campos requeridos conforme al SRS, sin omisiones ni campos extra no justificados. |   |
| 3 | Los campos y datos mostrados en la UI corresponden correctamente al modelo de datos definido en el diseño de base de datos. |   |
| 4 | La implementación del frontend es consistente con el diseño definido en Figma (layout, componentes y estructura visual). |   |
| 5 | Los campos obligatorios están claramente identificados de forma visual y consistente en toda la interfaz. |   |
| 6 | Se realizan validaciones en el frontend para campos requeridos, formato, longitud y restricciones básicas definidas en el SRS. |   |
| 7 | Los errores de validación se muestran de forma inline y permiten identificar claramente el campo que debe corregirse. |   |
| 8 | El sistema proporciona retroalimentación al usuario para acciones relevantes (éxito, error, advertencias o información). |   |
| 9 | Los requisitos no funcionales del SRS aplicables a la UI (rendimiento, usabilidad, accesibilidad, etc.) están reflejados en el diseño e implementación. |   |


# Definición de tecnologías web
### Backend
| Framework   | Lenguaje              | Pros                                                                 | Contras                                                                 | Selección | Justificación |
|------------|----------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|----------|---------------|
| Spring Boot | Java                 | Desarrollo rápido y fácil, servidores embebidos, gran ecosistema y comunidad | Curva de aprendizaje, control limitado, rendimiento menor en apps pequeñas | Sí       | Equilibrio entre productividad y robustez, desarrollar APIs rápidamente con arquitectura escalable y respaldada por un ecosistema adoptado en la industria. |
| Django      | Python               | Built in autenticación, panel de administración, ORM y manejo de sesiones; escalabilidad | Complejidad, pesado, flexibilidad limitada, alto acoplamiento            | No       | Aunque completo y fácil, su enfoque monolítico y menos flexible lo hacen menos adecuado frente a otras opciones. |
| Flask       | Python               | Ligero, flexible con herramientas y bibliotecas, gran comunidad y documentación | Mantenimiento complicado en proyectos grandes, dependencia de terceros, configuración manual vs django | No       | Requiere integrar múltiples herramientas externas, lo que incrementa la complejidad en proyectos grandes comparado con soluciones más integradas. |
| Express.js  | Javascript           | Ligero, rápido, eficiente, curva de aprendizaje y flexible          | Menos herramientas built in que otros frameworks, configuración manual y manejo de errores poco intuitivo | No       | Implica mayor trabajo de configuración y estructura manual, puede afectar mantenibilidad en aplicaciones más complejas. |
| ASP.NET     | C#                   | Rendimiento alto, seguridad robusta, ecosistema y herramientas integradas, escalable | Curva de aprendizaje, costoso, documentación limitada, comunidad pequeña para soluciones de nicho | No       | Dependencia del ecosistema de C# y costos asociados lo hacen menos conveniente frente a alternativas más accesibles y ampliamente utilizadas en este contexto. |
### Frontend
| Framework   | Lenguaje              | Pros                                                                 | Contras                                                                 | Selección | Justificación |
|------------|----------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|----------|---------------|
| Angular     | Typescript           | Estructura (utiliza typescript), solución All-in-one, rendimiento alto | Aplicaciones pesadas vs otros frameworks, migraciones complejas, rigidez | No       | Estructura rígida y complejidad inicial lo hacen menos conveniente para proyectos que requieren rapidez de desarrollo y flexibilidad. |
| Vue         | Javascript           | Curva de aprendizaje, ligero y rápido, flexible                     | Ecosistema pequeño, flexibilidad excesiva, migración compleja, recursos en inglés limitados | No       | Menor adopción en entornos empresariales y ecosistema más reducido influyen en no seleccionarlo como opción principal. |
| React       | Javascript/Typescript| DOM virtual, flexibilidad, reutilización de componentes, comunidad extensa | Cambios constantes, tamaño del bundle, enfoque en vista                  | Sí       | Alta flexibilidad, gran comunidad y capacidad de construir interfaces reutilizables, facilita el desarrollo y mantenimiento de aplicaciones modernas. |
| Tailwind    | CSS                  | Personalización, ligero, consistencia, velocidad de desarrollo      | Difícil de leer y mantener, falta de componentes, necesita configuración | Sí       | Permite desarrollar interfaces rápidamente con alta personalización y consistencia visual sin depender de componentes predefinidos. |

### Librerias
| Librería  | Lenguaje              | Framework                  | Finalidad                                      | Pros                                                                 | Contras                                                                 | Selección | Justificación |
|-----------|----------------------|----------------------------|------------------------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|----------|---------------|
| Axios     | Javascript           | React                      | Maneja las peticiones HTTP al backend          | Sintaxis simple, basado en promesas, manejo de errores, interceptores para requests/responses | Dependencia externa, tamaño mayor que fetch nativo, requiere configuración adicional | Sí       | Simplicidad para manejar peticiones HTTP, integración directa con React y soporte para promesas, facilita la comunicación eficiente con el backend. |
| JUnit     | Java                 | Cualquier proyecto de java | Crear y correr pruebas automatizadas           | Fácil de usar, estándar en Java, integración con herramientas de desarrollo, automatización de pruebas | Curva inicial para testing, configuración en proyectos grandes, no cubre pruebas de integración por sí solo | Sí       | Estandarización en pruebas automatizadas, fácil integración en proyectos Java y soporte amplio, mejora la calidad y confiabilidad del código. |
| Next      | Javascript/Typescript| React                      | Construir aplicación fullstack con React       | Renderizado SSR/SSG, optimización automática, routing integrado, soporte fullstack | Mayor complejidad, estructura rígida, sobrecarga para proyectos pequeños, menor flexibilidad | No       | Mayor complejidad y estructura más rígida frente a React puro, incluye funcionalidades innecesarias para el alcance del proyecto, reduce la flexibilidad. |
| Hibernate | Java                 | Spring Boot                | Convertir objetos de java en ORMs              | Automatiza acceso a base de datos, reduce SQL manual, integración con Spring, manejo de relaciones | Curva de aprendizaje, debugging complejo, menor control sobre queries, overhead en rendimiento | Sí       | Automatización del manejo de bases de datos mediante ORM, integración sólida con Spring Boot y reducción de código SQL, simplifica el desarrollo backend. |
