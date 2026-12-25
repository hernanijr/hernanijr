<p align="center">
  <img src="assets/banner.png" width="100%" alt="Hernani Junior. Software engineer focused on backend, APIs, and integrations, in backend since 2018, based in Belo Horizonte, Brazil." />
</p>

<p align="center">
  <a href="https://hernani.dev/en/">Portfolio</a>
  ·
  <a href="https://hernani.dev/downloads/hernani-junior-cv-en.pdf">CV</a>
  ·
  <a href="https://www.linkedin.com/in/hernanivieirajr/">LinkedIn</a>
  ·
  <a href="mailto:contact@hernani.dev">Email</a>
</p>

<p align="center">
  <code>Node.js</code> · <code>TypeScript</code> · <code>NestJS</code> · <code>PostgreSQL</code> · <code>Redis</code> · <code>BullMQ</code> · <code>AWS</code> · <code>Docker</code>
</p>

---

## About

I'm a software engineer focused on backend development, API design, system integrations, and data-driven applications. I've worked in backend since 2018 and currently work as a Software Engineer at **Grupo Boticário**, after roles at Grupo FCamara, Loggi, Kunumi, Ecobonuz, and Montreal Informática.

My core stack is **Node.js**, **TypeScript**, and **NestJS**. I work across relational and NoSQL databases, build full-stack web applications when needed, and care about maintainable architecture, automated testing, observability, and reliable delivery.

I also explore Go, messaging systems, and AI-powered integrations through personal projects.

## Technical focus

| Area | Technologies |
| --- | --- |
| Backend & APIs | Node.js, TypeScript, NestJS, Express, REST APIs |
| Data & messaging | PostgreSQL, MySQL, MongoDB, Redis, BullMQ, Kafka, Prisma, TypeORM |
| Cloud & delivery | AWS, Docker, Argo CD, Helm, Azure DevOps, GitHub Actions, Cloudflare Workers |
| Quality & observability | Jest, OpenTelemetry, Grafana, Prometheus, Sentry, Kibana |
| Frontend | React, Next.js, Astro, Tailwind CSS |
| Exploring | Go, GraphQL, gRPC |

## AI-assisted development

AI tools are part of my engineering workflow. I use **Claude Code**, **Cursor**, and **ChatGPT** to explore codebases, compare implementation approaches, plan technical work, support refactoring, draft tests, and improve documentation.

I treat generated output as a starting point, not as a source of truth: I review the code, validate behavior, run tests, and remain responsible for the final technical decisions.

I also experiment with AI integrations in applications, including projects built with the OpenAI API.

## Selected work

### [Reliable Integration Worker](https://github.com/hernanijr/reliable-integration-worker)

A small reference for delivering events to an unreliable external system, and the code behind my article on [reliable asynchronous integrations](https://hernani.dev/en/writing/reliable-async-integrations/):

- Node.js, TypeScript, BullMQ, and Redis: idempotency, retries with backoff and jitter, a dead letter queue with replay, and correlation IDs.
- Integration tests against a real Redis and a fake target that fails on purpose, run in GitHub Actions.
- Known limits are listed in the README.

### [hernani.dev](https://hernani.dev/en/)

My bilingual (PT-BR/EN) portfolio and technical writing site, built as a small production project:

- Astro static output, TypeScript, and Tailwind CSS, deployed on Cloudflare Workers Static Assets.
- Pull-request validation with GitHub Actions: type checks, build, tests over the generated pages, and accessibility and Lighthouse audits.
- Technical SEO: canonical and `hreflang` alternates, structured data, sitemap, and RSS feeds per locale.
- Security headers and a Content Security Policy, with a Git-based CMS (Decap) restricted to the writing section.
- CV pages and PDFs generated from the same data modules as the site.

### [Talk BH](https://talk.bh/)

A bilingual website for an independent English-conversation community in Belo Horizonte.

I developed and maintain the website and its technical delivery workflow:

- Astro, TypeScript, and Tailwind CSS.
- A content workflow designed to let organizers update community information without editing application code.
- Build validation with GitHub Actions and static deployment on Cloudflare Workers.
- Responsive pages, localized content, and technical SEO.

The community organizers are responsible for the meetups and their content; my contribution is the website and its technical infrastructure.

### [BV Tintas](https://bv-tintas.pages.dev/)

A website for an automotive paint store in Contagem, open since 2009, serving professional refinishers and people doing small repairs on their own cars.

I developed and published the website:

- A five-page static site built with Astro, strict TypeScript, and native CSS, with JavaScript in the browser only for the accessible mobile menu.
- Phone numbers, address, and services in one typed module used by every page and by the `Store` structured data.
- Deployment on Cloudflare Pages with a preview for each pull request; GitHub Actions runs the checks.
- Context-specific WhatsApp calls to action, Open Graph, and copy limited to what the store has confirmed.

The store defines its products, services, and business information; my contribution is the website development and its publication.

## Experiments & side projects

- **[Bom Dia Pra Quem](https://github.com/hernanijr/bomdiapraquem)**: a prototype exploring LLM-assisted content generation and external API integration with Next.js, the OpenAI API, Supabase, and the X API.
- **[Cortex: Frontend](https://github.com/hernanijr/cortex-frontend) · [Backend](https://github.com/hernanijr/cortex-backend)**: a full-stack productivity app prototype for tasks, projects, areas, and notes, built with Next.js, React, NestJS, Prisma, and PostgreSQL.
- **[Homebroker](https://github.com/hernanijr/homebroker)**: a Go and Kafka experiment exploring an in-memory order book, trade matching, concurrent processing, and partial order execution.

## Connect

- [Portfolio](https://hernani.dev/en/) ([Portuguese](https://hernani.dev/))
- [CV (PDF)](https://hernani.dev/downloads/hernani-junior-cv-en.pdf) · [Portuguese](https://hernani.dev/downloads/hernani-junior-cv-pt-br.pdf)
- [LinkedIn](https://www.linkedin.com/in/hernanivieirajr/)
- [Email](mailto:contact@hernani.dev)
