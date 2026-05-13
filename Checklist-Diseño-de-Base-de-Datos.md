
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