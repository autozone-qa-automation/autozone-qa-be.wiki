# Backend

| Librería / Tool | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
|----------------|----------|----------|-----------|------|---------|-----------|--------------|
| PyTest | Python | Independiente | Testing unitario y funcional | Sintaxis simple, muy flexible | Requiere estructura inicial | Sí | Ideal para backend en Flask, limpio y escalable |
| unittest | Python | Estándar Python | Testing unitario | Viene incluido en Python | Más verbose que pytest | No | Menos práctico comparado con pytest |
| SuperTest | JavaScript | Node.js / Express | Testing de APIs | Fácil integración con Express | Limitado a Node | Opcional | Útil si backend es Node, no aplica en Flask |
| Postman (Newman) | Multi | API Testing | Testing de endpoints | Fácil de usar, automatizable | No es código puro | Sí | Excelente para pruebas rápidas de APIs REST |
| Mocha + Chai | JavaScript | Node.js | Testing backend | Flexible y modular | Configuración manual | No | Más complejo que alternativas modernas |

# Frontend

| Librería | Lenguaje | Framework | Finalidad | Pros | Contras | Selección | Justificación |
|----------------|----------|----------|-----------|------|---------|-----------|--------------|
| Jest | JavaScript | Node.js | Testing unitario | Fácil de usar, rápido, integrado con React | No cubre UI real | Sí | Es estándar en React y permite pruebas rápidas y aisladas |
| React Testing Library | JavaScript | React | Testing de componentes UI | Simula comportamiento real del usuario | Curva de aprendizaje inicial | Sí | Permite pruebas centradas en UX y buenas prácticas |
| Cypress | JavaScript | Independiente | Testing end-to-end (E2E) | UI interactiva, debugging sencillo | Más lento que unit tests | Sí | Ideal para probar flujos completos del usuario |
| Playwright | JavaScript / TypeScript | Node.js | Testing E2E cross-browser | Soporta múltiples navegadores, muy potente | Más complejo de configurar | Opcional | Alternativa robusta a Cypress con mayor cobertura |
| Selenium | Java / Python / JS | WebDriver | Testing E2E | Muy completo y estándar en la industria | Configuración compleja, lento | No | Exceso para apps modernas con React |
