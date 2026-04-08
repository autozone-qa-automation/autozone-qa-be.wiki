# Frameworks (Frontend)

| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Django** | Python | Seguridad robusta por defecto, panel administrativo automático y gran comunidad. | Es un framework "pesado" y monolítico; excesivo para microservicios muy simples. | Sí | Es robusto, pero excesivo para nuestros propósitos de microservicios |
| **NestJS** | TypeScript | Arquitectura modular y escalable, excelente soporte para TypeScript y facilidad para crear microservicios. | Curva de aprendizaje pronunciada con conceptos como inyección de dependencias o decoradores. | No | Curva de aprendizaje significativa para el tiempo del proyecto |
| **FastAPI** | Python | Rendimiento extremadamente alto (asyncio), documentación interactiva (Swagger) y validación de datos nativa. | Su ecosistema para grandes aplicaciones monolíticas no es tan maduro como el de Django. | No | No es un proyecto de Ciencia de datos o IA |
| **Spring Boot** | Java (o Kotlin) | Estabilidad industrial, seguridad de nivel bancario y capacidad de escalabilidad casi ilimitada. | Es bastante verboso y el consumo de memoria RAM es significativamente mayor. | Sí | Es un framework con amplia documentación y es robusto para un enfoque empresarial. Para los objetivos del proyecto, el rendimiento no es tan crítico como para justificar Micronaut o FastAPI. |
| **Micronaut** | Java (Groovy/Kotlin) | Muy bajo consumo de memoria; excelente para microservicios y arquitecturas Serverless. | La depuración puede ser más compleja por la dependencia en la compilación y no ejecución. | No | No hay necesidad de priorizar rendimiento|

# Frameworks (Frontend)
| Librería | Lenguaje | Framework | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **React** | JavaScript / TypeScript (TSX) | Next.js / Remix | Ecosistema masivo de librerías, estandarizado y flexibilidad total en la arquitectura. | Requiere decisiones constantes sobre librerías externas; curva de optimización compleja. | Sí | Es un framework con amplia documentación y flexibilidad, además de una relativa facilidad de uso comparado con SolidJS o Svelte. El rendimiento no es la prioridad más alta. |
| **Angular** | TypeScript | Angular | "Todo incluido" (Routing, Forms, HTTP Client), arquitectura robusta y excelente para equipos grandes. | Curva de aprendizaje elevada; el tamaño del bundle inicial suele ser mayor. | Sí | Se considera la alternativa principal por su estructura predecible y enfoque integral "todo en uno", ideal si se busca una arquitectura rígida y altamente estandarizada. |
| **Vue.js** | JavaScript / TypeScript | Vue.js | Documentación excepcional, curva de aprendizaje suave y sistema de reactividad intuitivo. | Menor presencia en grandes corporaciones de occidente; ecosistema de plugins algo fragmentado. | No | No se elige debido a que su ecosistema y adopción corporativa en occidente son menores comparados con React, lo que puede limitar la disponibilidad de recursos y soporte a largo plazo. |
| **Svelte** | JavaScript / TypeScript | SvelteKit | Rendimiento superior en tiempo de ejecución, código conciso y gestión de estado nativa. | Comunidad y ecosistema de librerías de terceros significativamente menores; no es un estándar de industria. | No | A pesar de su sintaxis limpia, la falta de un ecosistema de librerías maduro y su estatus de "no estándar" representan un riesgo innecesario para los objetivos actuales del proyecto. |
| **SolidJS** | JavaScript / TypeScript (TSX) | SolidJS | Reactividad de grano fino, sintaxis familiar (similar a React) y el mejor rendimiento en benchmarks actuales. | Ecosistema aún en crecimiento; requiere entendimiento profundo de señales para evitar errores. | No | Su rendimiento extremo no se justifica frente a la complejidad de gestionar señales y la inmadurez de su ecosistema en comparación con soluciones más consolidadas. |

# Librerías
| Librería | Lenguaje | Framework | Finalidad |
| :--- | :--- | :--- | :--- |
| **ShadCN/UI** | TypeScript / Tailwind | React (Next.js) | Proporcionar componentes de UI accesibles y altamente personalizables. Permite control total sobre el diseño al integrar el código directamente en el proyecto. |
| **TanStack Query** | TypeScript / JS | React | Gestión avanzada del estado del servidor. Automatiza el almacenamiento en caché, la sincronización y la actualización de datos provenientes de APIs. |
| **Angular Material** | TypeScript | Angular | Implementación oficial de componentes basados en Material Design. Garantiza coherencia visual y accesibilidad nativa en aplicaciones de nivel empresarial. |
| **NgRx** | TypeScript | Angular | Gestión de estado global reactivo basado en el patrón Redux. Crucial para mantener flujos de datos predecibles en aplicaciones de gran escala. |
| **RxJS** | TypeScript | Angular | Manejo de programación asíncrona mediante flujos de datos (Observables). Actúa como el motor interno para la gestión de eventos y peticiones HTTP. |