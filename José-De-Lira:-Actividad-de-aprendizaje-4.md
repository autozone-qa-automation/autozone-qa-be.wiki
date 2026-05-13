# Checklist – Diseño de Base de Datos

1. Cada tabla, relación o restricción tiene referencia clara al requisito funcional, criterio de aceptación o sección correspondiente del SRS.  

2. El modelo incluye todas las entidades y relaciones necesarias definidas en el SRS: Releases, Servicios, Features, Test Cases, Reportes y Scripts.  

3. El diseño contempla los flujos principales, casos alternos y restricciones mencionadas en el SRS, como eliminación, edición limitada y relaciones obligatorias entre entidades.  

4. La base de datos implementa correctamente las reglas de negocio y validaciones, como nombres únicos, IDs autoincrementales y campos obligatorios.  

5. El modelo define correctamente llaves primarias, llaves foráneas, cardinalidades y restricciones de integridad para evitar inconsistencias.  

---

# Checklist – Diseño de Servicios Web

1. Cada endpoint está relacionado con un requisito funcional o criterio de aceptación definido en el SRS.  

2. Los servicios cubren las funcionalidades principales del sistema, incluyendo CRUD de Releases, Servicios, Features y Test Cases, además de reportes y generación de scripts.  

3. Los endpoints consideran flujos principales, casos alternos y manejo de errores definidos en el SRS, incluyendo validaciones y respuestas ante datos inválidos.  

4. Los servicios aplican correctamente reglas de negocio y restricciones, incluyendo autenticación, permisos por rol y validación de campos obligatorios.  

5. La documentación del API describe claramente rutas, métodos HTTP, parámetros, respuestas y errores para facilitar la implementación.  

---

# Checklist – Diseño de UI

1. Cada pantalla, componente o flujo visual está relacionado con requisitos funcionales o criterios de aceptación del SRS.  

2. La interfaz cubre todas las funcionalidades principales definidas en el SRS, incluyendo Releases, Servicios, Features, Test Cases, Reportes y Scripts.  

3. El diseño representa correctamente flujos principales, casos alternos y mensajes de error definidos en el SRS.  

4. Los formularios y componentes visuales muestran correctamente validaciones, campos obligatorios, restricciones y mensajes de confirmación.  

5. Los wireframes o prototipos muestran una navegación y estructura visual claras para permitir una implementación sin ambigüedades.