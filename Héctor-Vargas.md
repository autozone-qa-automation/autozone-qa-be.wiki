# Frameworks (Backend)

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

| Librería | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **ShadCN/UI** | TypeScript / Tailwind | React (Next.js) | Componentes de UI accesibles y personalizables con control total del código fuente. | Propiedad total del código, diseño moderno y optimización del bundle. | Dependencia estricta de Tailwind; mantenimiento manual de componentes. | **Sí** | Es apto para personalización sin sacrificar rendimiento o accesibilidad, dado que se requiriese algo personalizado en el proyecto |
| **TanStack Query** | TypeScript / JS | React | Gestión avanzada del estado del servidor y sincronización de APIs. | Elimina boilerplate de fetching; gestión automática de caché y estados de carga. | Curva de aprendizaje en invalidación de caché; añade una dependencia externa. | **Sí** | Herramienta crítica para garantizar una experiencia de usuario fluida y reducir la complejidad del manejo de datos relevantes al prouecto |
| **Angular Material** | TypeScript | Angular | Implementación oficial de componentes basados en Material Design. | Soporte oficial, alta confiabilidad y cumplimiento estricto de accesibilidad. | Rigidez estética; personalización compleja fuera de los lineamientos de Material. | **Sí** | Garantiza velocidad de desarrollo y coherencia visual en herramientas internas y corporativas. |
| **NgRx** | TypeScript | Angular | Gestión de estado global reactivo basado en el patrón Redux. | Flujos de datos predecibles, herramientas de depuración robustas y alta escalabilidad. | Alta verbosidad (mucho boilerplate); curva de aprendizaje pronunciada. | **No** | Aunque tiene buena relación con Angular, es excesivo para los propósitos del proyecto. |
| **RxJS** | TypeScript | Angular | Manejo de programación asíncrona mediante flujos de datos (Observables). | Potencia extrema para manejar eventos complejos y flujos de datos en tiempo real. | Alta complejidad conceptual; riesgo de fugas de memoria si no se gestionan suscripciones. | *Noí* | Si bien resulta útil para flujos de Angular, es igualmente excesivo para los propósitos del proyecto. |


# Actividad de aprendizaje 4: Calidad de Software, Revisión de Diseño

**Documentos de referencia:**
* **SRS:** SRS Final.
* **Figma:** QAZ - UI Design.
* **Diccionario de datos:** diccionario de datos.

---

## Diseño de Base de Datos
- [ ] Cada tabla y atributo detallado en el diccionario de datos corresponde a un dato definido en el SRS. 
- [ ] El modelo de datos tiene trazabilidad entre las entidades Servicios, Releases, Features, y Test Cases, permitiendo el registro y consulta de sus atributos y relaciones. 
- [ ] Los tipos de datos, longitud y relaciones presentes en cada tabla son coherentes con el diccionario de datos. 
- [ ] Las restricciones de integridad en cada una de las columnas están configuradas acorde al cumplimiento de las reglas de negocio detalladas en el SRS, siguiendo la estructura de datos establecida en el diccionario de datos. 
- [ ] Por cada tabla, el propósito de cada uno de los campos es coherente con el diccionario de datos. 
- [ ] Las reglas de eliminación y actualización entre entidades están implementadas en respuesta a las reglas de negocio, reflejando el comportamiento esperado del flujo establecido en el SRS de la aplicación. 
- [ ] Los campos que representan estados o categorías están limitados a aceptar valores permitidos por sus descripciones en el SRS. 

---

## Diseño de Servicios Web
- [ ] Cada endpoint definido está relacionado directamente con una funcionalidad o caso de uso detallado en el SRS. 
- [ ] Cada uno de los JSON coincide apropiadamente con las estructuras de datos definidas en el diseño del diccionario de datos al cumplir con una funcionalidad o caso de uso establecido en el SRS. 
- [ ] El manejo de errores a través de códigos de respuesta HTTP están alineados a los criterios de aceptación en el SRS. 
- [ ] Los mecanismos de acceso a la aplicación cumplen con las reglas de negocio y requisitos funcionales acorde al tipo de usuario detallado en el SRS. 
- [ ] El servicio cuenta con una documentación técnica en Swagger que permite a cualquier desarrollador probar métodos de forma independiente. 
- [ ] Los endpoints que realizan modificaciones en la información de las entidades validan internamente que los cambios de estado cumplan con las reglas de negocio descritas en el SRS, previo a realizar cambios. 
- [ ] Los endpoints encargados de obtener colecciones de datos deben ser compatibles con los parámetros de filtrado definidos por los casos de uso en el SRS. 

---

## Diseño de UI
- [ ] El diseño implementado en frontend es coherente con el prototipo de Figma en disposición, colores, y notificaciones. 
- [ ] No existen elementos de diseño que no se reflejen en el Figma, y que no cuenten con una funcionalidad detallada en el SRS. 
- [ ] Los campos de entrada muestran una pista coherente con la descripción del atributo detallado en el SRS, y en el formato aceptado por el diccionario de datos. 
- [ ] Si un campo recibe una entrada inválida, se muestra un mensaje de error adyacente que describe la causa del incumplimiento. 
- [ ] Los campos de entrada obligatorios están indicados por un asterisco rojo, y restringen datos siguiendo las reglas de negocio indicadas en el SRS. 
- [ ] La interfaz implementada incluye la navegación del flujo por la aplicación acorde a las reglas de negocio definidas en el SRS. 
- [ ] Los elementos interactivos se habilitan o bloquean su accesibilidad acorde a los permisos del rol del usuario activo, acorde a los permisos detallados en el SRS.