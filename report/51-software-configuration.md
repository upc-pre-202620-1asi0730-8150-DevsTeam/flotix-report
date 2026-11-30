# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

### 5.1.1. Software Development Environment Configuration

Con el objetivo de garantizar un desarrollo fluido, estandarizado y consistente entre todos los miembros del equipo Developer Team, se ha definido el siguiente entorno de desarrollo para el ecosistema Flotix:

| Actividad | Producto | Propósito / Uso |
|---|---|---|
| Project Management | Trello | Gestión del Product Backlog, planificación de Sprints y seguimiento de tareas mediante tableros Kanban |
| Requirements Management | UXPressia | Elaboración de artefactos de descubrimiento (User Personas, Empathy Maps, Journey Maps, Impact Maps) para Dueño, Conductor y Mecánica |
| UX/UI Design | Figma | Diseño de la guía de estilo, wireframes, mock-ups y prototipos interactivos del Landing Page y la Web Application |
| User Flows & Wireflows | FigJam / LucidChart | Elaboración de Wireflows, User Flows y diagramas de EventStorming para los distintos roles de la plataforma |
| Software Architecture (C4 Model) | Structurizr | Elaboración de los diagramas de contexto, contenedores y componentes de la arquitectura de Flotix |
| Class Diagrams & Database Design | PlantUML / LucidChart | Elaboración de diagramas de clases UML y del modelo de base de datos relacional |
| Frontend Development (Landing Page) | Visual Studio Code / WebStorm | Desarrollo del Landing Page estático con HTML5, CSS3 y JavaScript |
| Frontend Development (Web Application) | WebStorm / Visual Studio Code | Desarrollo de la aplicación web en Vue 3 + Vite con Pinia, Vue Router, PrimeVue (Material Design), Leaflet y `vue-i18n` |
| Backend Development (Web Services) | JetBrains Rider / Visual Studio | Desarrollo del RESTful API en C# con ASP.NET Core sobre .NET 10, Entity Framework Core y SignalR |
| Relational DBMS | PostgreSQL | Persistencia relacional organizada por esquemas lógicos correspondientes a cada bounded context |
| API Documentation | OpenAPI 3.1 / Scalar | Documentación interactiva y prueba de endpoints REST bajo OpenAPI Specification 3.1 mediante Scalar, en inglés por defecto |
| Cloud & Container Deployment | Docker, GitHub Pages, Netlify, AWS Amplify, Railway y Neon PostgreSQL | Contenedorización del API y despliegue distribuido de los tres productos digitales (conservando configuraciones previas y sumando el despliegue del frontend en AWS) |
| Version Control | Git y GitHub | Alojamiento de repositorios aplicando GitFlow, Conventional Commits y Semantic Versioning |
| Documentation | Markdown, Pandoc y WeasyPrint | Elaboración colaborativa del informe y compilación automatizada a PDF mediante GitHub Actions |

### 5.1.2. Source Code Management

El código fuente del proyecto se gestiona utilizando Git como sistema de control de versiones y GitHub como plataforma de alojamiento, bajo una organización pública del equipo. Se mantienen repositorios independientes por producto, favoreciendo la modularidad y el despliegue independiente de cada componente de la solución.

**Estrategia de Ramas (GitFlow)**

Se implementa un flujo de trabajo basado en GitFlow con el objetivo de garantizar la estabilidad y trazabilidad del desarrollo en todos los repositorios:

- **main:** rama principal que contiene únicamente código estable, probado y desplegado en producción.
- **develop:** rama de integración continua donde se consolidan los avances del equipo antes de su liberación a producción.
- **feature/[nombre]:** ramas temporales creadas a partir de `develop` para el desarrollo de una User Story o funcionalidad específica. Al finalizar, se integran a `develop` mediante un Pull Request revisado por al menos un integrante del equipo.
- **release/[version]:** ramas creadas a partir de `develop` para preparar una nueva versión antes de fusionarla con `main`.
- **hotfix/[nombre]:** ramas destinadas a la corrección de errores críticos detectados en producción (`main`), que requieren una solución inmediata.

**Convención de Commits (Conventional Commits)**

Para mantener un historial claro y consistente, todos los commits siguen el estándar de Conventional Commits:

- **feat:** nueva funcionalidad.
- **fix:** corrección de errores.
- **docs:** cambios en documentación.
- **style:** cambios de formato que no afectan la lógica.
- **refactor:** cambios internos de código sin alterar su comportamiento.
- **test:** adición o corrección de pruebas.
- **chore:** tareas de mantenimiento.

### 5.1.3. Source Code Style Guide & Conventions

Para garantizar la legibilidad, mantenibilidad y calidad del código en todo el equipo de desarrollo de Flotix, se adoptan las convenciones estándares con nomenclatura íntegra en idioma inglés para todos los artefactos de código:

**Para el Landing Page (HTML / CSS / JavaScript)**

- Nomenclatura de archivos: `kebab-case` (ej. `styles.css`, `main.js`).
- Nomenclatura de clases CSS: convención BEM y selectores semánticos en inglés.
- Estructura: separación clara entre vistas HTML en `public/`, `assets/styles`, `assets/scripts` y `assets/images`.
- Internacionalización y accesibilidad: atributos `data-i18n` con inglés (`en`) por defecto, soporte `es` y atributos ARIA.

**Para la Web Application (Vue 3 / JavaScript)**

- Organización modular por bounded context (`fleet-management`, `fuel-control`, `maintenance`, `incidents`, `tracking`, `alerts`, `iot-commerce`, `analytics`, `identity-access`, `shared`) con capas `domain`, `application`, `infrastructure` y `presentation`.
- Nomenclatura: componentes y archivos en `kebab-case` con sufijo de rol arquitectónico (`.view.vue`, `.component.vue`, `.store.js`, `.service.js`), clases en `PascalCase` y métodos/variables en `camelCase` siguiendo *Vue Style Guide* y *Google JavaScript Style Guide*.

**Para los Web Services (C# / ASP.NET Core)**

- Organización por bounded context con capas `Domain`, `Application`, `Infrastructure` e `Interfaces` siguiendo Domain-Driven Design y *Microsoft C# / ASP.NET Core Coding Conventions*.
- Nomenclatura: clases, métodos, propiedades y records en `PascalCase`; interfaces con prefijo `I` (`IUserCommandService`); variables locales y parámetros en `camelCase`; y rutas REST pluralizadas en `kebab-case` bajo `/api/v1`.

### 5.1.4. Software Deployment Configuration

En esta sección se describe la configuración del despliegue de los tres productos digitales de la solución Flotix a partir de sus repositorios de código fuente, documentando tanto las configuraciones previas establecidas durante los Sprints 1 a 3 como la incorporación de AWS en el Sprint 4 (TB2).

**Landing Page (`flotix-website` — GitHub Pages, Sprints 1–4)**

1. Alojamiento del código estático en el repositorio público `flotix-website` con punto de entrada en `index.html`.
2. Configuración del flujo de GitHub Pages sobre la rama `main` (directorio raíz `/root`), generando publicación automática ante cada integración aprobada en `https://upc-pre-202620-1asi0730-8150-devsteam.github.io/flotix-website/`.

**Web Application — Configuración previa (`flotix-webapp` — Netlify, Sprints 2–3)**

1. Conexión del repositorio `flotix-webapp` (rama `main`) en Netlify con comando de compilación `npm run build` y directorio de publicación `dist`.
2. Configuración de redirección SPA (`/* /index.html 200`) y variable de entorno `VITE_API_BASE_URL` apuntando al servicio HTTPS del backend en Railway, publicada en `https://flotix-app-web.netlify.app`.

**Web Application — Configuración en AWS (`flotix-webapp` — AWS Amplify Hosting, Sprint 4 / TB2)**

1. Conexión del repositorio público `flotix-webapp` (rama de producción `main`) con **AWS Amplify Hosting** (ID de aplicación `d2ugxmfadmfqab`) en la consola de AWS.
2. Configuración del pipeline de compilación y publicación continua mediante `npm ci`, `npm run build` y directorio de artefactos `dist`.
3. Definición de variables de entorno de compilación en Amplify Hosting (`VITE_API_BASE_URL` apuntando al servicio HTTPS del API en Railway, `VITE_GOOGLE_CLIENT_ID` para Google Identity Services y `VITE_PRIMEUI_LICENSE`), quedando publicada en `https://main.d2ugxmfadmfqab.amplifyapp.com`.

**Web Services y Base de Datos (`flotix-platform` — Docker, Railway y Neon PostgreSQL, Sprints 3–4)**

1. Construcción de la imagen de contenedor mediante el `Dockerfile` multi-etapa basado en `.NET 10 SDK` y `ASP.NET Core Runtime` exponiendo el puerto TCP `8080`.
2. Despliegue continuo del contenedor desde la rama `main` en **Railway** configurando la ruta de verificación `/health/db` y las variables de entorno `DATABASE_URL` (conexión TLS hacia **Neon PostgreSQL**), `TOKEN_SECRET`, `GOOGLE_CLIENT_ID` y `Cors__Origins__0` (autorizando tanto el entorno previo en Netlify como el dominio productivo en AWS Amplify), expuesto en `https://flotix-platform-production.up.railway.app`.
3. Ejecución automática de migraciones de Entity Framework Core sobre la instancia gestionada de PostgreSQL en Neon —organizada en esquemas lógicos independientes por *bounded context*— durante el arranque controlado del servicio.
