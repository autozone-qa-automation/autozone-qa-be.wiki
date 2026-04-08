<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Selección Tecnológica</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        h1, h2 {
            margin-top: 30px;
        }
        table {
            border-collapse: collapse;
            width: 100%;
            margin-bottom: 30px;
        }
        th, td {
            border: 1px solid #ccc;
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #f4f4f4;
        }
        .yes {
            color: green;
            font-weight: bold;
        }
        .no {
            color: red;
            font-weight: bold;
        }
        .optional {
            color: orange;
            font-weight: bold;
        }
    </style>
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