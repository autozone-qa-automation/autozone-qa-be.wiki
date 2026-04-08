```markdown
| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Django** | Python | Seguridad robusta por defecto, panel administrativo automático y gran comunidad. | Es un framework "pesado" y monolítico; excesivo para microservicios muy simples. | | |
| **NestJS** | TypeScript | Arquitectura modular y escalable, excelente soporte para TypeScript y facilidad para crear microservicios. | Curva de aprendizaje pronunciada con conceptos como inyección de dependencias o decoradores. | | |
| **FastAPI** | Python | Rendimiento extremadamente alto (asyncio), documentación interactiva (Swagger) y validación de datos nativa. | Su ecosistema para grandes aplicaciones monolíticas no es tan maduro como el de Django. | | |
| **Spring Boot** | Java (o Kotlin) | Estabilidad industrial, seguridad de nivel bancario y capacidad de escalabilidad casi ilimitada. | Es bastante verboso y el consumo de memoria RAM es significativamente mayor. | Seleccionado | Es un framework con amplia documentación y es robusto para un enfoque empresarial. Para los objetivos del proyecto, el rendimiento no es tan crítico como para justificar Micronaut o FastAPI. |
| **Micronaut** | Java (Groovy/Kotlin) | Muy bajo consumo de memoria; excelente para microservicios y arquitecturas Serverless. | La depuración puede ser más compleja por la dependencia en la compilación y no ejecución. | | |
```