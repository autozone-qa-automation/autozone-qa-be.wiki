# Actividad de aprendizaje 2: Definición de tecnologías web

## Backend

| Framework | Lenguaje | Pros | Cons | Selección | Justificación | Librerías |
|----------|----------|------|------|----------|--------------|----------|
| Django | Python | Seguro, incluye auth y ORM, ideal para desarrollo rápido | Pesado para proyectos pequeños, menos flexible | Para proyectos grandes o completos | Bueno para aplicaciones robustas sin empezar de cero | Django REST Framework, Celery |
| Node.js + Express.js | JavaScript | Rápido y ligero, npm, mismo lenguaje en frontend y backend | Menos estructura, manejo de errores complicado | Popular y versátil | Ideal para flexibilidad y usar solo JavaScript | Mongoose, Passport.js |
| Spring Boot | Java | Robusto, escalable, estándar empresarial, gran integración | Curva de aprendizaje alta, configuración compleja | Seleccionado (entornos corporativos) | Opción sólida para sistemas grandes y estables | Hibernate, Spring Security |
| Laravel | PHP | Sintaxis limpia, buen ORM, gran comunidad | Menor rendimiento, mala reputación de PHP | Para desarrollo rápido | Bueno para desarrollo web rápido y fácil | Eloquent ORM, Laravel Sanctum |
| Ruby on Rails | Ruby | Rápido para prototipos, código limpio | Menor rendimiento y popularidad | Opcional | Bueno para startups o MVPs | Devise, Sidekiq |

---

## Frontend

| Framework | Lenguaje | Pros | Cons | Selección | Justificación | Librerías |
|----------|----------|------|------|----------|--------------|----------|
| React | JavaScript | Popular, componentes reutilizables, alto rendimiento | Solo es librería, curva con hooks | Seleccionado | Ideal para interfaces dinámicas | Redux, Axios |
| Angular | TypeScript | Framework completo, arquitectura definida | Curva alta, pesado | Sí (proyectos grandes) | Excelente para estructura desde el inicio | RxJS, NgRx |
| Vue.js | JavaScript | Fácil de aprender, ligero, flexible | Menor adopción empresarial | Sí | Perfecto equilibrio entre simplicidad y potencia | Vuex, Vue Router |
| Svelte | JavaScript | Muy rápido, código simple, bundle pequeño | Comunidad pequeña | Opcional | Ideal si priorizas rendimiento | SvelteKit, Svelte Store |
| Next.js | JavaScript / TypeScript | SSR, mejor SEO, basado en React | Más complejo, excesivo para apps simples | Sí | Ideal para apps modernas con buen rendimiento | SWR, Zustand |