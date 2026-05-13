# Comparativa de Tecnologías - Proyecto AZ Automation



## 🏗️ Capa de Frontend

| Framework / Herramienta | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **React + Vite** | JavaScript | Compilación ultra rápida y gran ecosistema. | Gestión de estados compleja en apps grandes. | **Sí** | Base ideal para un frontend ágil con tiempos de carga mínimos. |
| **Flutter** | Dart | UI consistente en iOS/Android con un solo código. | Requiere aprender Dart. | | Garantiza estética visual superior sin duplicar el equipo de desarrollo. |
| **Next.js** | TypeScript | Optimización SEO y renderizado híbrido (SSR/SSG). | Mayor complejidad en el despliegue inicial. | | Excelente si el proyecto requiere visibilidad en buscadores o carga instantánea. |
| **Vue.js** | JavaScript | Curva de aprendizaje suave y gran reactividad. | Menos ofertas laborales/librerías que React. | | Una alternativa ligera para dashboards internos rápidos de prototipar. |
| **Svelte** | JS / TS | Sin Virtual DOM; el código es altamente eficiente. | Ecosistema más pequeño y joven. | | Ideal para aplicaciones con alta densidad de datos que requieren máximo rendimiento. |
| **Angular** | TypeScript | Framework "todo incluido" con estructura estricta. | Muy pesado para proyectos pequeños; verbosidad. | | Recomendado solo si el equipo de frontend es muy numeroso y requiere reglas rígidas. |

---

## ⚙️ Capa de Backend

| Framework / Herramienta | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Spring Boot** | Java | Estándar industrial, muy seguro y robusto. | Arranque más lento que Node.js. | **Sí** | Aporta la solidez necesaria para el manejo de datos y bases de datos SQL. |
| **NestJS** | TypeScript | Arquitectura sólida inspirada en Angular. | Curva de aprendizaje inicial elevada. | | Mantiene el backend organizado y facilita el crecimiento sin deuda técnica. |
| **FastAPI** | Python | Altísimo rendimiento (Asíncrono) y autogeneración de Docs. | Menos maduro que Django en grandes sistemas. | | Perfecto para integrar módulos de IA o automatización de scripts rápidamente. |
| **Go (Fiber)** | Go | Concurrencia nativa excelente y binarios ligeros. | Sintaxis minimalista que puede ser tediosa. | | La mejor opción para microservicios que procesan miles de peticiones por segundo. |
| **Django** | Python | "Baterías incluidas" (Admin, Auth, ORM ya integrados). | Puede ser demasiado rígido y lento en ejecución. | | Ideal para un desarrollo extremadamente rápido (MVP) con alta seguridad. |
| **Express.js** | JavaScript | El estándar de Node.js; extremadamente flexible. | No impone estructura; fácil crear código "espagueti". | | Útil para middlewares sencillos o servicios de orquestación rápidos. |

---
