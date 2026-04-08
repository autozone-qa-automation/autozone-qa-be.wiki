
## Back-End

| Librería | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
|---|---|---|---|---|---|---|---|
| NestJS | TypeScript | Node.js | API principal | Modular, escalable, mantenible | Mayor curva que Express | Sí | Conviene para un sistema con varias entidades y crecimiento por módulos |
| Express.js | JavaScript / TypeScript | Node.js | API REST ligera | Simple, flexible | Puede desordenarse en proyectos medianos | No | Sirve para prototipos, pero aquí se requiere más estructura |
| Spring Boot | Java | Spring | Servicios robustos | Sólido, seguro, maduro | Más pesado para este alcance | No | Excede las necesidades del reto |
| Django | Python | Django | Backend con herramientas integradas | Desarrollo rápido | Menor alineación con stack TypeScript | No | Se busca consistencia tecnológica |
| Prisma | TypeScript | ORM | Base de datos y relaciones | Tipado fuerte, claridad | Depende de Node/TS | Sí | Facilita modelar releases, servicios, features y test cases |
| JWT + bcrypt | TypeScript / JavaScript | Seguridad | Autenticación y contraseñas | Estándar, práctico | Requiere buena configuración | Sí | El sistema necesita acceso autenticado |
| Archiver / fs | TypeScript / JavaScript | Utilidad Node.js | Generar archivos descargables | Útil para paquetes y scripts | Manejo cuidadoso de rutas | Sí | La descarga de scripts es función central |

---

## Front-End

| Librería | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
|---|---|---|---|---|---|---|---|
| React | JavaScript / TypeScript | SPA | Interfaz principal | Modular, reutilizable, ecosistema amplio | Requiere librerías extra | Sí | Se adapta bien a módulos, formularios y tablas |
| Vue.js | JavaScript / TypeScript | SPA | Interfaces dinámicas | Sintaxis clara, fácil de aprender | Menor ecosistema que React | No | React ofrece más recursos para este proyecto |
| Angular | TypeScript | SPA | Apps grandes estructuradas | Muy completo | Más pesado y complejo | No | Resulta excesivo para el alcance |
| Axios | JavaScript / TypeScript | Cliente HTTP | Consumir API | Claro y práctico | Dependencia extra frente a fetch | Sí | Se necesita para operaciones CRUD y consultas |
| React Router | JavaScript / TypeScript | Navegación | Manejo de rutas | Estándar en React | Requiere definir bien vistas | Sí | El sistema tendrá varias pantallas y módulos |
| Tailwind CSS | JavaScript / TypeScript | Estilos UI | Diseño rápido y consistente | Ágil, personalizable | Puede saturar el JSX | Sí | Permite construir interfaz funcional en menos tiempo |
| React Hook Form | JavaScript / TypeScript | Formularios | Manejo de formularios | Ligero y ordenado | Requiere aprender su patrón | Sí | El sistema tendrá múltiples formularios |

---
