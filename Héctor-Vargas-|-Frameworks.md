# Frameworks (Frontend)

| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Django** | Python | Seguridad robusta por defecto, panel administrativo automático y gran comunidad. | Es un framework "pesado" y monolítico; excesivo para microservicios muy simples. | | |
| **NestJS** | TypeScript | Arquitectura modular y escalable, excelente soporte para TypeScript y facilidad para crear microservicios. | Curva de aprendizaje pronunciada con conceptos como inyección de dependencias o decoradores. | | |
| **FastAPI** | Python | Rendimiento extremadamente alto (asyncio), documentación interactiva (Swagger) y validación de datos nativa. | Su ecosistema para grandes aplicaciones monolíticas no es tan maduro como el de Django. | | |
| **Spring Boot** | Java (o Kotlin) | Estabilidad industrial, seguridad de nivel bancario y capacidad de escalabilidad casi ilimitada. | Es bastante verboso y el consumo de memoria RAM es significativamente mayor. | Seleccionado | Es un framework con amplia documentación y es robusto para un enfoque empresarial. Para los objetivos del proyecto, el rendimiento no es tan crítico como para justificar Micronaut o FastAPI. |
| **Micronaut** | Java (Groovy/Kotlin) | Muy bajo consumo de memoria; excelente para microservicios y arquitecturas Serverless. | La depuración puede ser más compleja por la dependencia en la compilación y no ejecución. | | |

# Frameworks (Backend)
| Librería | Lenguaje | Framework | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **React** | JavaScript / TypeScript (TSX) | Next.js / Remix | Ecosistema masivo de librerías, estandarizado y flexibilidad total en la arquitectura. | Requiere decisiones constantes sobre librerías externas; curva de optimización compleja. | ✅ | Es un framework con amplia documentación y flexibilidad, además de una relativa facilidad de uso comparado con SolidJS o Svelte. El rendimiento no es la prioridad más alta. |
| **Angular** | TypeScript | Angular | "Todo incluido" (Routing, Forms, HTTP Client), arquitectura robusta y excelente para equipos grandes. | Curva de aprendizaje elevada; el tamaño del bundle inicial suele ser mayor. | | |
| **Vue.js** | JavaScript / TypeScript | Vue.js | Documentación excepcional, curva de aprendizaje suave y sistema de reactividad intuitivo. | Menor presencia en grandes corporaciones de occidente; ecosistema de plugins algo fragmentado. | | |
| **Svelte** | JavaScript / TypeScript | SvelteKit | Rendimiento superior en tiempo de ejecución, código conciso y gestión de estado nativa. | Comunidad y ecosistema de librerías de terceros significativamente menores; no es un estándar de industria. | | |
| **SolidJS** | JavaScript / TypeScript (TSX) | SolidJS | Reactividad de grano fino, sintaxis familiar (similar a React) y el mejor rendimiento en benchmarks actuales. | Ecosistema aún en crecimiento; requiere entendimiento profundo de señales para evitar errores. | | |