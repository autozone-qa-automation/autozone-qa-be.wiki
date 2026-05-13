| Framework           | Lenguaje     | Pros                                                                 | Contras                                                                 | Selección | Justificación                                                                 | Finalidad              |
|---------------------|-------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|-----------|------------------------------------------------------------------------------|------------------------|
| Spring Boot         | Java        | Configuración rápida, bueno para REST APIs, robusto y amigable de usar. | Es difícil de usar sin experiencia, no es tan ligero, mayor consumo de memoria. | Sí        | Se selecciona porque es un framework sólido, muy bueno para REST y tiene buen performance. | Backend / API REST     |
| Express.js          | JavaScript  | Fácil de usar, amigable con el ecosistema JS, popular.              | No es tan estructurado, no tiene tan buen rendimiento.                 | Sí        | No lo seleccionamos ya que queremos usar un sistema que tiene mucho peso en el backend. | Backend / API REST     |
| MySQL               | -           | Soporte amplio para muchos programas, fácil de entender, escalable. | Es menos flexible que otro tipo de bases de datos NoSQL.               | Sí        | Se selecciona porque es una base de datos muy sólida, con LTS y muy flexible para muchos proyectos. | Bases de datos         |
| Axios               | -           | Es compatible con React y muchos frameworks backend como Java.      | Requiere manejo de errores.                                            | Sí        | Se selecciona porque es una forma muy fácil de conectar BE y FE.            | Métodos HTTP           |
| React               | JavaScript  | Es modular, amplio soporte y popular en la industria.               | No es un framework completo, necesita librerías extra.                 | Sí        | Se elige porque es una librería muy completa y muy usada en la industria.   | UI / lógica de FE      |
| Svelte              | JavaScript  | Es muy rápido, menos código y muy eficiente.                        | No es tan usado, menos ecosistema.                                     | No        | No se elige porque es un framework más de nicho y usado para aplicaciones demandantes en performance. | UI / lógica de FE      |
| JPA / Hibernate     | Java        | Reduce el uso de queries de SQL, integración con Spring Boot.       | Curva de aprendizaje, peligroso si no se usa bien.                     | Sí        | Lo elegimos porque podemos manipular la BD de manera más directa y estructurada. | Repositorio / BD       |
| Prisma              | JavaScript  | Tipado fuerte, fácil de usar.                                       | Menos soporte que otros ORM.                                           | No        | No lo elegimos porque usaremos Java como BE.                                | ORM / BD               |



# Checklist de Revisión — Diseño de Base de Datos

## Entidades y Atributos
- [ ] Existen tablas para todas las entidades del sistema: Release, Servicio, Feature, Test Case
- [ ] Cada tabla tiene todos los campos requeridos según el SRS
- [ ] Los campos obligatorios están marcados como `NOT NULL`
- [ ] Los tipos de datos son correctos y apropiados para cada campo
- [ ] Cada entidad tiene un identificador único (PK)

## Relaciones
- [ ] La jerarquía `Release → Servicio → Feature → Test Case` está representada correctamente mediante FKs
- [ ] Un Release está restringido a un único Servicio
- [ ] Un Script está asociado a un único Test Case (relación 1 a 1)
- [ ] La asociación de Servicios con múltiples Releases está correctamente modelada

## Restricciones y Reglas de Negocio
- [ ] `Release.estado` solo permite los valores `Borrador` o `Activo`
- [ ] `TestCase.tipo` solo permite los valores `Regresión` o `On-demand`
- [ ] Los nombres de Servicio son únicos a nivel global
- [ ] Los nombres de Feature son únicos por Servicio
- [ ] Las contraseñas se almacenan como hash, no en texto plano (RNF-06)

## Integridad y Consistencia
- [ ] La eliminación de un Release solo es posible si está en `Borrador` y sin elementos asociados
- [ ] La eliminación de Test Cases es lógica (soft delete), no física
- [ ] No hay campos redundantes ni relaciones duplicadas
- [ ] El esquema es consistente con el diccionario de datos del Apéndice A del SRS


# Checklist de Revisión — Diseño de Interfaz de Usuario

## Cobertura de Pantallas
- [ ] Existe pantalla de login
- [ ] Existe vista de lista y detalle para Releases
- [ ] Existe vista de lista y detalle para Servicios
- [ ] Existe vista de detalle para Features (con su lista de Test Cases)
- [ ] Existe vista de lista y detalle para Test Cases
- [ ] Existe pantalla de Reportes con sus tres filtros: por servicio, por fecha y por tag
- [ ] Existe flujo de generación y descarga de scripts (on-demand y regresión)

## Flujos y Navegación
- [ ] La navegación respeta la jerarquía: Release → Servicio → Feature → Test Case
- [ ] Todos los flujos de creación, edición y eliminación están representados
- [ ] Los flujos de eliminación incluyen pantalla o modal de confirmación
- [ ] El link de Servicio dentro de un Release es navegable
- [ ] El sidebar es consistente y accesible desde todas las pantallas (RNF-09)

## Formularios y Validaciones
- [ ] Los campos obligatorios están visualmente identificados
- [ ] Se muestra un mensaje de error cuando falta información obligatoria
- [ ] El formulario de Release solo permite editar el campo de estado después de su creación
- [ ] El selector de estado del Release incluye las opciones `Borrador` y `Activo`
- [ ] El selector de tipo de Test Case incluye las opciones `Regresión` y `On-demand`

## Feedback y Estados
- [ ] Se muestran mensajes de confirmación al crear, editar y eliminar elementos (RNF-10)
- [ ] Se muestran mensajes de confirmación al generar y descargar reportes o scripts
- [ ] Las listas vacías tienen un estado diseñado (ej. "No hay test cases asociados")
- [ ] Los errores de nombre duplicado se comunican claramente al usuario

## Reportes
- [ ] El filtro por fecha usa un calendario de rango (fecha inicio – fecha fin)
- [ ] Los resultados del reporte muestran los campos requeridos por el SRS
- [ ] Existe un botón de descarga de CSV visible en la vista de reportes
- [ ] Los releases en los resultados tienen checkbox para selección individual


# Checklist de Revisión — Diseño de Servicios Web

## Cobertura de Endpoints
- [ ] Existen endpoints de autenticación: login y logout
- [ ] Existen endpoints CRUD para Releases (`GET` lista, `GET` detalle, `POST` crear, `PATCH` estado)
- [ ] Existen endpoints CRUD para Servicios (`GET` todos, `GET` detalle, `POST`, `PUT`, `DELETE`)
- [ ] Existen endpoints CRUD para Features (`GET` por servicio, `GET` detalle, `POST`, `PUT`, `DELETE`)
- [ ] Existen endpoints CRUD para Test Cases (`GET` por feature, `GET` detalle, `POST`, `PUT`, `DELETE`)
- [ ] Existen endpoints de Reportes: por servicio, por rango de fechas, por tag y exportación CSV
- [ ] Existen endpoints de Scripts: generación on-demand, generación de regresión y descarga

## Contratos de API
- [ ] Cada endpoint tiene definidos: método HTTP, ruta, body/parámetros, respuesta exitosa y códigos de error
- [ ] Los campos en los payloads coinciden con los nombres del SRS y del Apéndice A
- [ ] Los códigos de respuesta están estandarizados (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`)
- [ ] El endpoint de exportación retorna un archivo `.csv`, no JSON

## Reglas de Negocio en el Servidor
- [ ] El `PUT`/`PATCH` de Release solo acepta cambios en el campo `estado` — cualquier otro campo retorna error
- [ ] El `DELETE` de Release solo procede si está en `Borrador` y sin elementos asociados
- [ ] Un Release solo acepta un Servicio en su payload
- [ ] Los endpoints de scripts retornan un archivo descargable — no ejecutan nada en el servidor (RES-01)
- [ ] El script de regresión incluye automáticamente todos los Test Cases de regresión del Feature
- [ ] El script on-demand acepta una lista de IDs de Test Cases de un único Feature

## Seguridad y Validaciones
- [ ] Todos los endpoints requieren autenticación — solicitudes sin token retornan `401` (RNF-03)
- [ ] El control de acceso por rol está implementado: `Developer`, `Administrador`, `Solo lectura` (RNF-04)
- [ ] Los campos obligatorios se validan en el servidor — retorna `400` si faltan
- [ ] Los nombres duplicados de Servicio y Feature se detectan y retornan `409`
- [ ] Las contraseñas nunca se incluyen en ninguna respuesta (RNF-06)
- [ ] Los tiempos de respuesta objetivo están documentados: búsquedas ≤ 2s, reportes ≤ 5s (RNF-01, RNF-02)