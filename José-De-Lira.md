# Checklist – Diseño de Base de Datos

1. Cada tabla, relación o restricción tiene referencia clara al requisito funcional, criterio de aceptación o sección correspondiente del SRS.  

2. El modelo incluye todas las entidades y relaciones necesarias definidas en el SRS: Releases, Servicios, Features, Test Cases, Reportes y Scripts.  

3. El diseño contempla los flujos principales, casos alternos y restricciones mencionadas en el SRS, como eliminación, edición limitada y relaciones obligatorias entre entidades.  

4. La base de datos implementa correctamente las reglas de negocio y validaciones, como nombres únicos, IDs autoincrementales y campos obligatorios.  

5. El modelo define correctamente llaves primarias, llaves foráneas y restricciones de integridad para evitar inconsistencias.  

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






<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    
</head>
<body>

<h1>Selección Tecnológica del Sistema</h1>

<h2>Frameworks y Tecnologías Generales</h2>
<table>
    <thead>
        <tr>
            <th>Framework</th>
            <th>Lenguaje</th>
            <th>Pros</th>
            <th>Contras</th>
            <th>Selección</th>
            <th>Justificación</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Spring Boot</td>
            <td>Java</td>
            <td>Escalable, APIs REST robustas, seguridad integrada</td>
            <td>Curva de aprendizaje, mayor consumo</td>
            <td class="yes">Sí</td>
            <td>Manejo robusto de lógica y trazabilidad entre entidades</td>
        </tr>
        <tr>
            <td>Node.js + Express</td>
            <td>JavaScript</td>
            <td>Desarrollo rápido, ecosistema amplio</td>
            <td>Menos estructurado, escalabilidad compleja</td>
            <td class="no">No</td>
            <td>Se prioriza robustez</td>
        </tr>
        <tr>
            <td>Django</td>
            <td>Python</td>
            <td>Desarrollo rápido, ORM potente</td>
            <td>Menor adopción empresarial</td>
            <td class="no">No</td>
            <td>Menos alineado a entornos corporativos</td>
        </tr>
        <tr>
            <td>Angular</td>
            <td>TypeScript</td>
            <td>Arquitectura sólida, ideal para apps grandes</td>
            <td>Curva de aprendizaje alta</td>
            <td class="yes">Sí</td>
            <td>Manejo de interfaces complejas</td>
        </tr>
        <tr>
            <td>MySQL / PostgreSQL</td>
            <td>SQL</td>
            <td>Relaciones complejas, alta confiabilidad</td>
            <td>Escalabilidad limitada</td>
            <td class="yes">Sí</td>
            <td>Ideal para trazabilidad de datos</td>
        </tr>
    </tbody>
</table>

<h2>Librerías Frontend</h2>
<table>
    <thead>
        <tr>
            <th>Librería</th>
            <th>Lenguaje</th>
            <th>Framework</th>
            <th>Finalidad</th>
            <th>Pros</th>
            <th>Contras</th>
            <th>Selección</th>
            <th>Justificación</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Angular Material</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Componentes UI</td>
            <td>Diseño consistente, integración nativa</td>
            <td>Menos flexible</td>
            <td class="yes">Sí</td>
            <td>UI rápida y profesional</td>
        </tr>
        <tr>
            <td>RxJS</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Manejo asíncrono</td>
            <td>Manejo de streams, integrado</td>
            <td>Complejo</td>
            <td class="yes">Sí</td>
            <td>Manejo de datos dinámicos</td>
        </tr>
        <tr>
            <td>Bootstrap</td>
            <td>CSS / JS</td>
            <td>Independiente</td>
            <td>Diseño responsivo</td>
            <td>Fácil uso, popular</td>
            <td>Conflictos con Material</td>
            <td class="no">No</td>
            <td>Redundante</td>
        </tr>
        <tr>
            <td>NgRx</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Estado global</td>
            <td>Escalable, controlado</td>
            <td>Complejo</td>
            <td class="optional">Opcional</td>
            <td>Útil si crece el sistema</td>
        </tr>
        <tr>
            <td>Chart.js</td>
            <td>JavaScript / TypeScript</td>
            <td>Angular</td>
            <td>Gráficas</td>
            <td>Fácil integración, buen rendimiento</td>
            <td>Menos personalizable</td>
            <td class="yes">Sí</td>
            <td>Reportes visuales</td>
        </tr>
    </tbody>
</table>

</body>
</html>