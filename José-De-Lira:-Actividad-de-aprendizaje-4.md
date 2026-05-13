# Checklist – Diseño de Base de Datos

1. [ ] Cada tabla, relación o restricción incluye referencia explícita al requisito funcional, criterio de aceptación o sección correspondiente del SRS.  

2. [ ] El modelo representa completamente las entidades y relaciones definidas en el SRS: Releases, Servicios, Features, Test Cases, Reportes y Scripts.  

3. [ ] El diseño contempla flujos principales, alternos y restricciones descritas en el SRS, incluyendo eliminación, edición limitada y asociaciones obligatorias entre entidades.  

4. [ ] La base de datos implementa correctamente reglas de negocio y validaciones como unicidad de servicios, IDs únicos/autoincrementales, relaciones jerárquicas y campos obligatorios.  

5. [ ] El modelo define claramente llaves primarias, foráneas, cardinalidades y restricciones de integridad referencial, permitiendo una implementación sin ambigüedades.  

---

# Checklist – Diseño de Servicios Web

1. [ ] Cada endpoint está asociado explícitamente a requisitos funcionales o criterios de aceptación definidos en el SRS.  

2. [ ] Los servicios cubren completamente los flujos funcionales del sistema, incluyendo CRUD de Releases, Servicios, Features y Test Cases, además de reportes y generación de scripts.  

3. [ ] Los endpoints contemplan flujos principales, alternos y manejo de errores definidos en el SRS, incluyendo validaciones y respuestas ante datos inválidos o faltantes.  

4. [ ] Los servicios implementan correctamente reglas de negocio y restricciones, incluyendo autenticación, autorización por roles y validación de datos obligatorios.  

5. [ ] La documentación API define claramente rutas, métodos HTTP, parámetros, respuestas, errores y ejemplos de uso para evitar ambigüedad durante la implementación.  

---

# Checklist – Diseño de UI

1. [ ] Cada pantalla, componente o flujo visual incluye referencia explícita a requisitos funcionales o criterios de aceptación del SRS.  

2. [ ] La interfaz cubre completamente los módulos y funcionalidades definidas en el SRS, incluyendo Releases, Servicios, Features, Test Cases, Reportes y Scripts.  

3. [ ] El diseño representa flujos principales, alternos y mensajes de error alineados con los escenarios y comportamientos definidos en el SRS.  

4. [ ] Los formularios y componentes visuales implementan correctamente reglas de negocio y validaciones, incluyendo campos obligatorios, restricciones y confirmaciones de acciones.  

5. [ ] Los wireframes o prototipos presentan navegación, estructura visual y comportamiento suficientemente claros para permitir una implementación consistente y sin ambigüedades.