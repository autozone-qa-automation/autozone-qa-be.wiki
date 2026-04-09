## Backend
| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|----------|----------|------|---------|----------|--------------|
| Express.js | JavaScript | Fácil de usar, rápido desarrollo, ideal para APIs REST, gran comunidad | Poca estructura por defecto, requiere librerías adicionales | Sí | Se selecciona porque el equipo tiene experiencia en Node.js, lo que permite un desarrollo más rápido y eficiente. |
| Spring Boot | Java | Robusto, escalable, arquitectura empresarial | Complejo, curva de aprendizaje alta | No | No se selecciona debido a su complejidad y porque no es necesario para el alcance del proyecto. |
| FastAPI | Python | Rápido, moderno, documentación automática | Menor adopción empresarial | No | No se selecciona por menor experiencia del equipo con Python. |
| Django | Python | Muy completo, seguro, incluye muchas herramientas | Pesado para APIs simples | No | Se considera sobredimensionado para este requerimiento. |

## Frontend
| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
|----------|----------|------|---------|----------|--------------|
| React | JavaScript | Componentes reutilizables, gran comunidad, fácil manejo de estado, ideal para SPAs | Requiere configuración adicional, curva inicial | Sí | Se selecciona por su popularidad, compatibilidad con Node.js y facilidad para implementar manejo de sesión y logout mediante hooks y estado global. |
| Angular | TypeScript | Estructura completa, incluye muchas herramientas, escalable | Complejo, pesado, curva de aprendizaje alta | No | No se selecciona debido a su complejidad para un proyecto de este alcance. |
| Vue.js | JavaScript | Fácil de aprender, ligero, buena documentación | Menor adopción en empresas grandes | No | No se selecciona por menor experiencia del equipo y menor alineación con el stack principal. |
| HTML + JS (Vanilla) | JavaScript | Muy simple, sin dependencias | Difícil de escalar, poco mantenible | No | No se selecciona porque no es adecuado para manejar estados de autenticación en aplicaciones grandes. |