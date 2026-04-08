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
        h2 {
            margin-top: 40px;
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
            vertical-align: top;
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

<!-- TABLA 1: FRAMEWORKS GENERALES -->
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
            <td>
                - Escalable<br>
                - APIs REST robustas<br>
                - Seguridad integrada
            </td>
            <td>
                - Curva de aprendizaje<br>
                - Consumo de recursos
            </td>
            <td class="yes">Sí</td>
            <td>Ideal para manejar lógica compleja y trazabilidad entre entidades.</td>
        </tr>

        <tr>
            <td>Node.js + Express</td>
            <td>JavaScript</td>
            <td>
                - Desarrollo rápido<br>
                - Ecosistema amplio
            </td>
            <td>
                - Menos estructurado<br>
                - Escalabilidad compleja
            </td>
            <td class="no">No</td>
            <td>Se prioriza robustez sobre rapidez de desarrollo.</td>
        </tr>

        <tr>
            <td>Django</td>
            <td>Python</td>
            <td>
                - Desarrollo rápido<br>
                - ORM potente
            </td>
            <td>
                - Menor adopción empresarial
            </td>
            <td class="no">No</td>
            <td>No es tan alineado con entornos corporativos como Java.</td>
        </tr>

        <tr>
            <td>Angular</td>
            <td>TypeScript</td>
            <td>
                - Arquitectura sólida<br>
                - Ideal para apps grandes
            </td>
            <td>
                - Complejo
            </td>
            <td class="yes">Sí</td>
            <td>Perfecto para interfaces complejas con filtros y reportes.</td>
        </tr>

        <tr>
            <td>React</td>
            <td>JavaScript / TypeScript</td>
            <td>
                - Flexible<br>
                - Alto rendimiento
            </td>
            <td>
                - Requiere más configuración
            </td>
            <td class="no">No</td>
            <td>Angular ofrece solución más estructurada.</td>
        </tr>

        <tr>
            <td>MySQL / PostgreSQL</td>
            <td>SQL</td>
            <td>
                - Relaciones complejas<br>
                - Alta confiabilidad
            </td>
            <td>
                - Escalabilidad horizontal limitada
            </td>
            <td class="yes">Sí</td>
            <td>Ideal para manejar trazabilidad entre entidades.</td>
        </tr>

        <tr>
            <td>MongoDB</td>
            <td>NoSQL</td>
            <td>
                - Flexible<br>
                - Escalable
            </td>
            <td>
                - No ideal para relaciones complejas
            </td>
            <td class="no">No</td>
            <td>No cumple con necesidades de trazabilidad estructurada.</td>
        </tr>
    </tbody>
</table>


<!-- TABLA 2: LIBRERÍAS FRONTEND -->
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
            <td>
                - Componentes listos<br>
                - Diseño consistente
            </td>
            <td>
                - Menos flexible
            </td>
            <td class="yes">Sí</td>
            <td>Permite crear UI rápida y consistente.</td>
        </tr>

        <tr>
            <td>RxJS</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Manejo asíncrono</td>
            <td>
                - Manejo de datos dinámicos<br>
                - Integrado con Angular
            </td>
            <td>
                - Complejo
            </td>
            <td class="yes">Sí</td>
            <td>Necesario para interacción con APIs y eventos.</td>
        </tr>

        <tr>
            <td>Bootstrap</td>
            <td>CSS / JS</td>
            <td>Independiente</td>
            <td>Diseño responsivo</td>
            <td>
                - Fácil uso<br>
                - Popular
            </td>
            <td>
                - Conflictos con Material
            </td>
            <td class="no">No</td>
            <td>Redundante con Angular Material.</td>
        </tr>

        <tr>
            <td>Tailwind CSS</td>
            <td>CSS</td>
            <td>Independiente</td>
            <td>Estilos personalizados</td>
            <td>
                - Flexible<br>
                - Moderno
            </td>
            <td>
                - Requiere más trabajo
            </td>
            <td class="no">No</td>
            <td>Se prioriza estandarización.</td>
        </tr>

        <tr>
            <td>NgRx</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Estado global</td>
            <td>
                - Escalable<br>
                - Controlado
            </td>
            <td>
                - Complejo
            </td>
            <td class="optional">Opcional</td>
            <td>Útil si el sistema crece en complejidad.</td>
        </tr>

        <tr>
            <td>Chart.js</td>
            <td>JavaScript / TypeScript</td>
            <td>Angular</td>
            <td>Gráficas</td>
            <td>
                - Fácil integración<br>
                - Visual claro
            </td>
            <td>
                - Menos personalización
            </td>
            <td class="yes">Sí</td>
            <td>Permite crear reportes visuales.</td>
        </tr>

        <tr>
            <td>ngx-datatable</td>
            <td>TypeScript</td>
            <td>Angular</td>
            <td>Tablas avanzadas</td>
            <td>
                - Manejo de grandes datos
            </td>
            <td>
                - Puede ser redundante
            </td>
            <td class="optional">Opcional</td>
            <td>Se usa si se requieren tablas complejas.</td>
        </tr>
    </tbody>
</table>

</body>
</html>