## Backend

<table>
  <thead>
    <tr>
      <th>Framework</th>
      <th>Librería</th>
      <th>Lenguaje</th>
      <th>Finalidad</th>
      <th>Pros</th>
      <th>Contras</th>
      <th style="text-align: center;">Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>NestJS</strong></td>
      <td>RxJS, Express / Fastify</td>
      <td>TypeScript</td>
      <td>Apps empresariales y microservicios.</td>
      <td>Arquitectura modular, DI nativa, tipado fuerte.</td>
      <td>Curva alta, excesivo para proyectos pequeños.</td>
      <td style="text-align: center;"><strong>Sí</strong></td>
      <td>Equilibra rendimiento y estructura. Escala sin desorden.</td>
    </tr>
    <tr>
      <td><strong>Django</strong></td>
      <td>ORM, DRF</td>
      <td>Python</td>
      <td>Desarrollo rápido con todo incluido.</td>
      <td>Seguro, rápido desarrollo.</td>
      <td>Monolítico, ORM difícil en consultas complejas.</td>
      <td style="text-align: center;">No</td>
      <td>Rápido al inicio, difícil de escalar a microservicios.</td>
    </tr>
    <tr>
      <td><strong>Spring Boot</strong></td>
      <td>Hibernate, Security</td>
      <td>Java</td>
      <td>Sistemas corporativos grandes.</td>
      <td>Muy estable, maduro, seguro.</td>
      <td>Alto consumo, arranque lento.</td>
      <td style="text-align: center;">No</td>
      <td>Demasiado complejo para proyectos modernos estándar.</td>
    </tr>
    <tr>
      <td><strong>FastAPI</strong></td>
      <td>Starlette, Pydantic</td>
      <td>Python</td>
      <td>APIs rápidas y servicios IA.</td>
      <td>Validación automática, docs, alto rendimiento.</td>
      <td>Sin estructura definida.</td>
      <td style="text-align: center;">No</td>
      <td>Muy potente, pero sin guía arquitectónica clara.</td>
    </tr>
    <tr>
      <td><strong>Express.js</strong></td>
      <td>Mongoose, Sequelize</td>
      <td>JavaScript</td>
      <td>APIs simples y prototipos.</td>
      <td>Ligero, popular, flexible.</td>
      <td>Sin estructura, depende de librerías externas.</td>
      <td style="text-align: center;">No</td>
      <td>Fácil iniciar, difícil mantener a gran escala.</td>
    </tr>
  </tbody>
</table>

## Frontend

<table>
  <thead>
    <tr>
      <th>Framework / Ecosistema</th>
      <th>Librería(s) Clave</th>
      <th>Lenguaje</th>
      <th>Finalidad</th>
      <th>Pros</th>
      <th>Contras</th>
      <th style="text-align: center;">Selección</th>
      <th>Justificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Next.js (React)</strong></td>
      <td>React DOM, Zustand / Redux, Tailwind</td>
      <td>TypeScript / JS</td>
      <td>Apps web, SaaS, e-commerce, SEO.</td>
      <td>Gran ecosistema, SSR nativo, estándar actual.</td>
      <td>Cambios frecuentes, configuración compleja.</td>
      <td style="text-align: center;"><strong>Sí</strong></td>
      <td>Mejor balance entre rendimiento, SEO y comunidad.</td>
    </tr>
    <tr>
      <td><strong>Angular</strong></td>
      <td>RxJS, NgRx</td>
      <td>TypeScript</td>
      <td>Apps empresariales grandes.</td>
      <td>Estructura sólida, todo incluido.</td>
      <td>Curva alta, verboso, pesado.</td>
      <td style="text-align: center;">No</td>
      <td>Potente, pero menos ágil que React.</td>
    </tr>
    <tr>
      <td><strong>Vue.js (Nuxt)</strong></td>
      <td>Pinia, Router</td>
      <td>TypeScript / JS</td>
      <td>Apps interactivas y rápidas.</td>
      <td>Fácil de aprender, gran documentación.</td>
      <td>Menor ecosistema que React.</td>
      <td style="text-align: center;">No</td>
      <td>Excelente, pero con menor comunidad.</td>
    </tr>
    <tr>
      <td><strong>Svelte (SvelteKit)</strong></td>
      <td>Vite</td>
      <td>TypeScript / JS</td>
      <td>Apps rápidas y ligeras.</td>
      <td>Muy rápido, menos código.</td>
      <td>Ecosistema pequeño.</td>
      <td style="text-align: center;">No</td>
      <td>Gran DX, pero aún inmaduro.</td>
    </tr>
    <tr>
      <td><strong>SolidJS</strong></td>
      <td>Solid Router</td>
      <td>TypeScript / JS</td>
      <td>Apps de alto rendimiento.</td>
      <td>Muy rápido, estilo similar a React.</td>
      <td>Ecosistema nuevo.</td>
      <td style="text-align: center;">No</td>
      <td>Innovador, pero poco probado.</td>
    </tr>
  </tbody>
</table>