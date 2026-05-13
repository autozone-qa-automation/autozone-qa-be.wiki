<h2>Frontend</h2>
<table>
    <thead>
        <tr>
            <th>Librería</th>
            <th>Framework</th>
            <th>Lenguaje</th>
            <th>Finalidad</th>
            <th>Pros</th>
            <th>Contras</th>
            <th>Selección</th>
            <th>Justificación</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>React</td>
            <td>Next.js</td>
            <td>JavaScript</td>
            <td>Aplicaciones web modernas</td>
            <td>Rápido, SEO, gran comunidad</td>
            <td>Configuración compleja</td>
            <td>Sí</td>
            <td>Ideal para aplicaciones web modernas y escalables</td>
        </tr>
        <tr>
            <td>React</td>
            <td>React</td>
            <td>JavaScript</td>
            <td>Interfaces dinámicas SPA</td>
            <td>Reusable, popular</td>
            <td>Necesita librerías extra</td>
            <td>Sí</td>
            <td>Muy flexible para distintos tipos de proyectos</td>
        </tr>
        <tr>
            <td>Vue</td>
            <td>Vue.js</td>
            <td>JavaScript</td>
            <td>Interfaces web progresivas</td>
            <td>Fácil de aprender, ligero</td>
            <td>Menor mercado laboral</td>
            <td>Sí</td>
            <td>Perfecto para proyectos medianos</td>
        </tr>
        <tr>
            <td>RxJS</td>
            <td>Angular</td>
            <td>TypeScript</td>
            <td>Aplicaciones empresariales</td>
            <td>Estructurado, completo</td>
            <td>Complejo</td>
            <td>Sí</td>
            <td>Ideal para proyectos grandes y robustos</td>
        </tr>
        <tr>
            <td>Flutter SDK</td>
            <td>Flutter</td>
            <td>Dart</td>
            <td>Apps móviles multiplataforma</td>
            <td>Alto rendimiento, UI atractiva</td>
            <td>No es web puro</td>
            <td>Sí</td>
            <td>Ideal para desarrollo frontend móvil moderno</td>
        </tr>
    </tbody>
</table>

<h2>Backend</h2>
<table>
    <thead>
        <tr>
            <th>Librería</th>
            <th>Framework</th>
            <th>Lenguaje</th>
            <th>Finalidad</th>
            <th>Pros</th>
            <th>Contras</th>
            <th>Selección</th>
            <th>Justificación</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Node.js</td>
            <td>Express</td>
            <td>JavaScript</td>
            <td>APIs y servidores web</td>
            <td>Ligero, rápido, popular</td>
            <td>Poca estructura</td>
            <td>Sí</td>
            <td>Ideal para aplicaciones rápidas y escalables</td>
        </tr>
        <tr>
            <td>Django ORM</td>
            <td>Django</td>
            <td>Python</td>
            <td>Backend web completo</td>
            <td>Seguro, rápido desarrollo</td>
            <td>Menos flexible</td>
            <td>Sí</td>
            <td>Excelente para proyectos seguros y rápidos</td>
        </tr>
        <tr>
            <td>Spring</td>
            <td>Spring Boot</td>
            <td>Java</td>
            <td>Aplicaciones empresariales</td>
            <td>Escalable, robusto</td>
            <td>Complejo</td>
            <td>Sí</td>
            <td>Ideal para sistemas grandes</td>
        </tr>
        <tr>
            <td>Eloquent ORM</td>
            <td>Laravel</td>
            <td>PHP</td>
            <td>Desarrollo web backend</td>
            <td>Fácil, elegante</td>
            <td>Menos rendimiento</td>
            <td>No</td>
            <td>Bueno para proyectos pequeños y medianos</td>
        </tr>
        <tr>
            <td>.NET</td>
            <td>.NET Core</td>
            <td>C#</td>
            <td>Aplicaciones web y APIs</td>
            <td>Alto rendimiento, seguro</td>
            <td>Dependencia de ecosistema Microsoft</td>
            <td>Sí</td>
            <td>Ideal para soluciones empresariales</td>
        </tr>
    </tbody>
</table>

#  Checklist de Diseño del Sistema

## Base de Datos

- [ ] Revisar llaves primarias y foráneas
- [ ] Verificar almacenamiento seguro de contraseñas mediante hash y buenas prácticas de seguridad
- [ ] Confirmar relaciones y cardinalidades correctas entre tablas
- [ ] Mantener nombres claros y consistentes en tablas y campos
- [ ] Comprobar restricciones como UNIQUE, CHECK y ENUM
- [ ] Validar tipos de datos y atributos necesarios
- [ ] Verificar entidades principales: Releases, Servicios, Features, Test Cases, Scripts y Usuarios

---

## Servicios Web

- [ ] Revisar manejo de errores y códigos HTTP
- [ ] Validar DTOs, schemas y campos obligatorios
- [ ] Confirmar endpoints CRUD para las entidades principales
- [ ] Comprobar filtros, paginación y rendimiento de consultas
- [ ] Revisar endpoints de login, reportes y descarga de scripts
- [ ] Verificar autenticación y permisos por roles
- [ ] Validar uso correcto de métodos HTTP y rutas REST

---

## Interfaz de Usuario

- [ ] Revisar filtros, tablas y exportación de datos
- [ ] Verificar confirmaciones antes de eliminar información
- [ ] Mantener consistencia visual y accesibilidad en la interfaz
- [ ] Confirmar flujo correcto para generación de scripts
- [ ] Revisar mensajes de error, éxito y validaciones
- [ ] Verificar navegación clara entre módulos del sistema
- [ ] Validar formularios y campos obligatorios