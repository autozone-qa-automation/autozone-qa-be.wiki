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

**Documentos de Referencia:**
* **SRS:** *SRS Final*
* **Figma:** *QAZ - UI Design*
* **Diccionario de Datos:** *diccionario de datos*

---

## 1. Diseño de Base de Datos
*Objetivo: Validar la integridad, consistencia y trazabilidad del modelo de datos frente a los requisitos técnicos y de negocio.*

1.  [ ] **Trazabilidad de Atributos:** Cada tabla y atributo detallado en el **diccionario de datos** corresponde exactamente a un dato definido en el **SRS Final**.
2.  [ ] **Trazabilidad de Entidades Core:** El modelo de datos tiene trazabilidad funcional entre las entidades *Servicios, Releases, Features,* y *Test Cases*, permitiendo el registro y consulta de sus atributos y relaciones.
3.  [ ] **Consistencia Técnica:** Los tipos de datos, longitud y relaciones presentes en cada tabla son coherentes con lo especificado en el **diccionario de datos**.
4.  [ ] **Integridad de Reglas:** Las restricciones de integridad en cada una de las columnas (`NULL`, `UNIQUE`, etc.) están configuradas acorde al cumplimiento de las reglas de negocio del **SRS Final** y la estructura del **diccionario de datos**.
5.  [ ] **Claridad de Propósito:** Por cada tabla, el propósito y uso de cada uno de los campos es coherente con las definiciones del **diccionario de datos**.
6.  [ ] **Lógica de Flujo (Integridad Referencial):** Las reglas de eliminación y actualización (`FK constraints`) están implementadas en respuesta a las reglas de negocio, reflejando el comportamiento esperado del flujo establecido en el **SRS Final**.
7.  [ ] **Validación de Dominios:** Los campos que representan estados o categorías están limitados (vía `CHECK` o `ENUM`) a aceptar únicamente los valores permitidos por sus descripciones en el **SRS Final**.

---

## 2. Diseño de Servicios Web (API)
*Objetivo: Asegurar que los endpoints cumplan con la lógica de negocio, seguridad y documentación técnica requerida.*

1.  [ ] **Mapeo Funcional:** Cada endpoint definido está relacionado directamente con una funcionalidad o caso de uso detallado en el **SRS Final**.
2.  [ ] **Consistencia de Contratos (JSON):** Cada uno de los objetos JSON coincide apropiadamente con las estructuras definidas en el **diccionario de datos** al cumplir con una funcionalidad del **SRS Final**.
3.  [ ] **Gestión de Errores HTTP:** El manejo de errores a través de códigos de respuesta HTTP (4xx, 5xx) está alineado a los criterios de aceptación y escenarios alternos en el **SRS Final**.
4.  [ ] **Control de Acceso:** Los mecanismos de acceso y seguridad cumplen con las reglas de negocio y requisitos funcionales acorde al tipo de usuario (roles) detallado en el **SRS Final**.
5.  [ ] **Documentación Independiente:** El servicio cuenta con una documentación técnica en **Swagger** que permite a cualquier desarrollador probar métodos de forma independiente y objetiva.
6.  [ ] **Validación de Estado:** Los endpoints de modificación (POST/PUT/PATCH) validan internamente que los cambios de estado cumplan con las reglas de negocio del **SRS Final** antes de persistir los cambios.
7.  [ ] **Capacidad de Filtrado:** Los endpoints encargados de obtener colecciones de datos son compatibles con los parámetros de filtrado y búsqueda definidos por los casos de uso en el **SRS Final**.

---

## 3. Diseño de UI (Interfaz de Usuario)
*Objetivo: Verificar la fidelidad visual, la usabilidad y el cumplimiento de flujos de navegación según el diseño aprobado.*

1.  [ ] **Fidelidad Visual:** El diseño implementado en el Frontend es coherente con el prototipo **QAZ - UI Design** en disposición, colores y componentes de notificación.
2.  [ ] **Exclusión de Elementos Huérfanos:** No existen elementos en la interfaz que no se reflejen en el **QAZ - UI Design** o que carezcan de una funcionalidad detallada en el **SRS Final**.
3.  [ ] **Pistas de Contexto (Placeholders):** Los campos de entrada muestran una pista coherente con la descripción del atributo en el **SRS Final** y el formato aceptado en el **diccionario de datos**.
4.  [ ] **Feedback de Error Adyacente:** Si un campo recibe una entrada inválida, se muestra un mensaje de error visualmente adyacente que describe la causa específica del incumplimiento.
5.  [ ] **Entradas Obligatorias:** Los campos obligatorios están indicados por un asterisco rojo y restringen el envío de datos siguiendo las reglas de negocio del **SRS Final**.
6.  [ ] **Trazabilidad de Navegación:** La interfaz implementada permite recorrer los flujos de la aplicación de forma acorde a las rutas y reglas de negocio definidas en el **SRS Final**.
7.  [ ] **Accesibilidad por Rol:** Los elementos interactivos (botones, menús) habilitan o bloquean su accesibilidad acorde a los permisos del rol del usuario activo detallados en el **SRS Final**.