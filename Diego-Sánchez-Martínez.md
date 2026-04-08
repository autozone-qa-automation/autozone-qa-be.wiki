# Actividad de aprendizaje 2: Definición de tecnologías web

## Frameworks Backend

| Framework | Lenguaje | Pros | Cons | Selección | Justificación | Librerías |
|----------|----------|------|------|----------|--------------|----------|
| Django | Python | Seguro, incluye auth y ORM, ideal para desarrollo rápido | Pesado para proyectos pequeños, menos flexible | Para proyectos grandes o completos | Bueno para aplicaciones robustas sin empezar de cero | Django REST Framework, Celery |
| Node.js + Express.js | JavaScript | Rápido y ligero, npm, mismo lenguaje en frontend y backend | Menos estructura, manejo de errores complicado | Popular y versátil | Ideal para flexibilidad y usar solo JavaScript | Mongoose, Passport.js |
| Spring Boot | Java | Robusto, escalable, estándar empresarial, gran integración | Curva de aprendizaje alta, configuración compleja | Seleccionado (entornos corporativos) | Opción sólida para sistemas grandes y estables | Hibernate, Spring Security |
| Laravel | PHP | Sintaxis limpia, buen ORM, gran comunidad | Menor rendimiento, mala reputación de PHP | Para desarrollo rápido | Bueno para desarrollo web rápido y fácil | Eloquent ORM, Laravel Sanctum |
| Ruby on Rails | Ruby | Rápido para prototipos, código limpio | Menor rendimiento y popularidad | Opcional | Bueno para startups o MVPs | Devise, Sidekiq |

---

## Frameworks Frontend

| Framework | Lenguaje | Pros | Cons | Selección | Justificación | Librerías |
|----------|----------|------|------|----------|--------------|----------|
| React | JavaScript | Popular, componentes reutilizables, alto rendimiento | Solo es librería, curva con hooks | Seleccionado | Ideal para interfaces dinámicas | Redux, Axios |
| Angular | TypeScript | Framework completo, arquitectura definida | Curva alta, pesado | Sí (proyectos grandes) | Excelente para estructura desde el inicio | RxJS, NgRx |
| Vue.js | JavaScript | Fácil de aprender, ligero, flexible | Menor adopción empresarial | Sí | Perfecto equilibrio entre simplicidad y potencia | Vuex, Vue Router |
| Svelte | JavaScript | Muy rápido, código simple, bundle pequeño | Comunidad pequeña | Opcional | Ideal si priorizas rendimiento | SvelteKit, Svelte Store |
| Next.js | JavaScript / TypeScript | SSR, mejor SEO, basado en React | Más complejo, excesivo para apps simples | Sí | Ideal para apps modernas con buen rendimiento | SWR, Zustand |


## Librerias Backend

| Librería | Lenguaje | Framework | Finalidad | Pros | Cons |
|----------|----------|----------|-----------|------|------|
| Django REST Framework | Python | Django | Crear APIs REST | Fácil integración, rápido desarrollo | Puede ser pesado |
| Celery | Python | Django | Tareas asíncronas | Escalable, maneja colas | Configuración compleja |
| Mongoose | JavaScript | Express.js | Modelado de datos MongoDB | Fácil uso, validaciones | Dependencia de MongoDB |
| Passport.js | JavaScript | Express.js | Autenticación | Muchas estrategias disponibles | Configuración confusa |
| Hibernate | Java | Spring Boot | ORM (base de datos) | Potente, estándar empresarial | Curva alta |
| Spring Security | Java | Spring Boot | Seguridad | Muy completo | Complejo de configurar |
| Eloquent ORM | PHP | Laravel | ORM | Sintaxis simple | Menor rendimiento |
| Laravel Sanctum | PHP | Laravel | Autenticación API | Fácil implementación | Básico vs OAuth |
| Devise | Ruby | Ruby on Rails | Autenticación | Rápido de implementar | Personalización limitada |
| Sidekiq | Ruby | Ruby on Rails | Tareas en segundo plano | Muy eficiente | Requiere Redis |

---

## Librerias Frontend

| Librería | Lenguaje | Framework | Finalidad | Pros | Cons |
|----------|----------|----------|-----------|------|------|
| Redux | JavaScript | React | Manejo de estado | Predecible, escalable | Verboso |
| Axios | JavaScript | React | Peticiones HTTP | Fácil uso | Manejo de errores manual |
| RxJS | TypeScript | Angular | Programación reactiva | Muy potente | Difícil de aprender |
| NgRx | TypeScript | Angular | Estado global | Escalable | Complejo |
| Vuex | JavaScript | Vue.js | Manejo de estado | Integración sencilla | Menos flexible |
| Vue Router | JavaScript | Vue.js | Navegación | Fácil configuración | Limitado en apps grandes |
| SvelteKit | JavaScript | Svelte | Apps completas | Muy rápido | Comunidad pequeña |
| Svelte Store | JavaScript | Svelte | Estado | Simple | Básico |
| SWR | JavaScript | Next.js | Fetching de datos | Optimizado | Curva leve |
| Zustand | JavaScript | Next.js | Estado global | Ligero | Menos estructurado |