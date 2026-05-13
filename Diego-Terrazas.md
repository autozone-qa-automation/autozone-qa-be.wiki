# Design Review Checklist

Basado en el SRS del sistema de automatización de pruebas.

---

# Diseño de Base de Datos

- Validar trazabilidad entre entidades y requerimientos del SRS.
- Verificar relaciones Release → Servicio → Feature → Test Case.
- Confirmar integridad referencial mediante llaves foráneas.
- Validar unicidad de nombres de Servicios y Features.
- Revisar restricciones de edición y estados de Release.
- Confirmar soporte para reportes, tags y generación de scripts.
- Verificar normalización y escalabilidad del modelo de datos.

---

# Diseño de Servicios Web

- Verificar cobertura de endpoints para todos los requerimientos funcionales.
- Confirmar validación de autenticación y autorización por roles.
- Revisar consistencia de métodos HTTP y rutas REST.
- Validar manejo de errores y mensajes de respuesta claros.
- Confirmar soporte para filtros por servicio, tag y fechas.
- Revisar generación y descarga de reportes y scripts.
- Verificar trazabilidad entre endpoints y criterios de aceptación del SRS.

---

# Diseño de UI

- Verificar alineación de pantallas y flujos con wireframes y SRS.
- Confirmar visualización jerárquica Release → Servicio → Feature → Test Case.
- Revisar consistencia visual entre pantallas y componentes.
- Validar formularios y mensajes de error para campos obligatorios.
- Confirmar soporte para búsqueda, filtros y navegación.
- Revisar mensajes de confirmación para crear, editar y eliminar elementos.
- Verificar compatibilidad con navegadores definidos en los RNF.


# Tecnologías Frontend y Backend

## Frontend

| Lenguaje     | Librería  | Finalidad                          | Pros                                                                 | Contras                                                             | Selección | Justificación                                                                 |
|--------------|----------------------|------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|------------|--------------------------------------------------------------------------------|
| JavaScript   | React                | Construcción de interfaces dinámicas | Alta comunidad, reutilización de componentes, Virtual DOM eficiente | Curva de aprendizaje, requiere librerías adicionales                | Sí         | Permite crear UI escalables y modernas, ideal para aplicaciones interactivas |
| TypeScript   | Angular              | Desarrollo de SPA completas        | Estructura sólida, todo incluido, mantenible                        | Complejo, pesado para proyectos pequeños                            | No         | Sobredimensionado para proyectos medianos o pequeños                         |
| JavaScript   | Vue.js               | Interfaces reactivas               | Fácil de aprender, ligero, flexible                                 | Menor comunidad que React                                           | No         | Buen balance entre simplicidad y potencia                                    |
| CSS          | Bootstrap            | Diseño responsivo                  | Desarrollo rápido, componentes predefinidos                         | Diseño poco personalizable                                          | Sí         | Acelera el desarrollo visual sin diseñar desde cero                          |
| CSS          | Tailwind CSS         | Estilizado rápido                  | Altamente personalizable, moderno                                   | HTML más cargado                                                    | Sí         | Permite diseño flexible sin salir del HTML                                   |

---

## Backend

| Lenguaje     | Framework           | Finalidad                   | Pros                                                                 | Contras                                                             | Selección | Justificación                                                                 |
|--------------|--------------------|----------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|------------|--------------------------------------------------------------------------------|
| Java         | Spring Boot        | Desarrollo de APIs REST    | Robustez, seguridad integrada, ampliamente usado en la industria    | Configuración compleja, pesado                                      | Sí         | Excelente para sistemas empresariales con alta demanda de seguridad          |
| JavaScript   | Node.js (Express)  | Creación de APIs ligeras   | Rápido, mismo lenguaje frontend/backend, flexible                   | Menor estructura, puede volverse desordenado                        | No         | Ideal para desarrollo ágil y proyectos full-stack en JavaScript              |
| Python       | Django             | Desarrollo web completo    | Seguridad, ORM integrado, desarrollo rápido                         | Menos flexible que Node                                             | No         | Ideal para desarrollo rápido con buenas prácticas integradas                 |
| Python       | Flask              | APIs simples               | Ligero, flexible, fácil de aprender                                 | Falta de estructura para proyectos grandes                          | No         | Puede escalar mal sin buena arquitectura                                     |
| C#           | .NET Core          | APIs robustas              | Alto rendimiento, seguridad, escalabilidad                          | Dependencia del ecosistema Microsoft                                | No         | Excelente para aplicaciones empresariales de alto rendimiento                |