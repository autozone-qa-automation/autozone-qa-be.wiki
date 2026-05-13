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
