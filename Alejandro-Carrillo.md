| Framework | Lenguaje | Pros | Contras | Selección | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Spring Boot** | Java | Ecosistema robusto, seguridad nativa (Spring Security) y gran soporte para JPA/Hibernate. | Curva de aprendizaje técnica y configuración inicial más lenta que micro-frameworks. | **SÍ** |Es el estándar ideal para cumplir con el **IEEE 1016** y gestionar la lógica compleja de Releases y Test Cases del SRS. |
| **React.js** | JavaScript | Renderizado eficiente (Virtual DOM) y alta disponibilidad de librerías para agilizar el Frontend. | Requiere manejo de estado externo (como Redux) para aplicaciones densas en datos. | **SÍ** |Facilita el desarrollo modular de los componentes de UI definidos en el WBS, permitiendo un MVP funcional rápidamente. |
| **Django** | Python | Incluye un panel administrativo automático y ORM potente de fábrica ("Batteries included"). | El acoplamiento de sus componentes dificulta integraciones muy específicas con entornos Java. | **NO** |Aunque es eficiente, el equipo y el plan de recursos ya están orientados a Java; el cambio introduciría un riesgo crítico de retraso. |
| **Angular** | TypeScript | Framework integral con estructura estricta que impone excelentes prácticas de arquitectura. | Curva de aprendizaje muy elevada y mayor peso en los archivos finales (bundle size). | **NO** | React ofrece una integración más ágil con las herramientas de visualización de reportes solicitadas en el proyecto. |
| **Express.js** | Node.js | Extremadamente ligero y flexible; ideal para microservicios y prototipado rápido. | Carece de la estructura robusta y validaciones nativas necesarias para un sistema empresarial complejo. | **NO** |No ofrece las validaciones de tipos y seguridad que Java proporciona por defecto para el control de calidad. |
| **Flask** | Python | Simplicidad absoluta; permite construir una API funcional con muy pocas líneas de código. | No es apto para sistemas que escalarán a niveles complejos de gestión de roles y servicios. | **NO** | Insuficiente para cubrir los requerimientos no funcionales de mantenibilidad y escalabilidad del SRS. |





| Librería / Herramienta | Lenguaje | Framework | Finalidad | Pros | Contras | Sel. | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **JUnit 5** | Java | Spring Boot | Pruebas Unitarias | Soporte total para pruebas de regresión e integración continua. | Requiere configuración de mocks adicionales (Mockito). | **SÍ** | Indispensable para cumplir con el aseguramiento de calidad y el estándar **IEEE 29119**. |
| **Axios** | JS | React | Comunicación | Manejo sencillo de promesas y transformación automática de JSON. | Ninguno significativo para el alcance de este proyecto. | **SÍ** | Facilita la conexión fluida entre los módulos de gestión de servicios y el servidor. |
| **Material UI (MUI)** | JS | React | Interfaz de Usuario | Componentes listos para usar que aseguran consistencia visual. | Puede generar una apariencia genérica si no se personaliza. | **SÍ** | Acelera la entrega de los bloques INC1 e INC2 al no programar componentes desde cero. |
| **Swagger / OpenAPI** | N/A | Spring Boot | Documentación | Genera documentación interactiva automática para el equipo Frontend. | Requiere mantenimiento constante de las anotaciones en el código. | **SÍ** | Mitiga el riesgo de cuellos de botella en la comunicación técnica entre desarrolladores. |
| **Redux Toolkit** | JS | React | Gestión de Estado | Centraliza la información de la sesión y los datos de los casos de prueba. | Añade una capa de complejidad técnica al desarrollo del frontend. | **SÍ** | Necesario para manejar la persistencia de datos complejos mientras el usuario navega en el sistema. |