# Checklist de revisión de artefactos de diseño

## Diseño de base de datos

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | Todos los nombres de las tablas están en inglés, minúsculas y en plural. | | |
| 2 | Los nombres son descriptivos y no contienen abreviaturas. | | |
| 3 | Cada tabla tiene una llave primaria. | | |
| 4 | Las restricciones NOT NULL están aplicadas a columnas obligatorias. | | |
| 5 | No hay datos duplicados en tablas. | | |
| 6 | Los tipos de datos de cada columna son los esperados. | | |

## Diseño de servicios web

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | Los endpoints siguen la nomenclatura RESTful: sustantivos en plural, sin verbos en la URL. | | |
| 2 | Los métodos HTTP se usan correctamente: GET (consulta), POST (creación), PUT (reemplazo), PATCH (actualización parcial), DELETE (eliminación). | | |
| 3 | La versión de la API está incluida en la URL base: /api/v1. | | |
| 4 | Los VOs tienen validaciones de Jakarta. | | |
| 5 | Los recursos no encontrados regresan un 404 con un mensaje claro y sin stack traces. | | |
| 6 | La API está documentada en Swagger. | | |

## Diseño de la interfaz de usuario

| # | Puntos a cumplir | Cumple | No cumple |
|---|-----------------|--------|-----------|
| 1 | El frontend es consistente con el Figma. | | |
| 2 | Los mensajes de operación exitosa, error e informativos deben mantener un diseño consistente. | | |
| 3 | Los formularios deben usar etiquetas descriptivas. | | |
| 4 | Los campos obligatorios están visualmente indicados. | | |
| 5 | Los errores de validación se muestran inline para identificar el campo que se debe corregir. | | |
| 6 | Las llamadas HTTP están encapsuladas en hooks, no se hace una llamada directamente. | | |