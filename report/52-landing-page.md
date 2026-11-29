## 5.2. Landing Page, Services & Applications Implementation


En esta sección se describe y evidencia el proceso de implementación, pruebas, documentación y despliegue progresivo del ecosistema Flotix (Landing Page, Frontend Web Application y RESTful Web Services) a lo largo de los cuatro sprints del proyecto, aplicando tecnologías web estándar (HTML5, CSS3, JavaScript, Vue 3, ASP.NET Core / C# y PostgreSQL) y GitHub bajo el flujo GitFlow.


### 5.2.1. Sprint 1


En esta sección se presenta el avance del Sprint 1 en términos de desarrollo del producto y trabajo colaborativo del equipo. Durante este sprint se realizó la implementación de la primera versión del Landing Page de Flotix, enfocada en presentar la propuesta de valor de la plataforma a los visitantes y guiarlos hacia el registro según su rol (Dueño, Conductor o Mecánica).


#### 5.2.1.1. Sprint Planning 1


| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 14-09-2026 |
| Time | 17:30 |
| Location | Reunión virtual (Google Meet / Microsoft Teams) |
| Prepared By / Attendees | Jaime Forcelledo, Gonzalo Alexander · Ramirez Rodriguez, Mauricio Joao |
| Sprint 1 – 1 Review Summary | Al tratarse del primer sprint del proyecto, no se cuenta con una iteración previa. Se tomó como base el Product Backlog priorizado y los principios de diseño definidos en el Capítulo IV (Style Guidelines e Information Architecture). |
| Sprint 1 – 1 Retrospective Summary | No aplica para este sprint. El equipo acordó enfocarse en una correcta distribución de tareas por sección del Landing Page y en mantener comunicación constante desde el inicio del desarrollo. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Our focus is on offering prospective fleet owners, drivers, and mechanic workshops a clear, responsive presentation of Flotix's value proposition, service benefits, subscription plans, and direct access to the platform across desktop and mobile devices. We believe it delivers immediate understanding of how Flotix optimizes fleet operations and straightforward plan selection to potential customers from all three target segments. This will be confirmed when visitors browse every informational section on desktop and smartphone viewports without layout breaks and reach the Web Application with their chosen plan in no more than two clicks from any call-to-action. |
| User Stories incluidas en el Sprint | US43: Visualizar sección de inicio (2) · US44: Navegar entre secciones (1) · US45: Visualizar el Landing Page en dispositivos móviles (3) · US46: Consultar beneficios (2) · US47: Consultar planes y precios (3) · US48: Acceder a la Web Application desde el Landing Page (2) |
| Sprint 1 Velocity | 13 Story Points |
| Sum of Story Points | 13 Story Points |

#### 5.2.1.2. Aspect Leaders and Collaborators


En esta sección se define la matriz de liderazgo y colaboración (LACX) del Sprint 1, la cual permite identificar las responsabilidades de cada integrante del equipo en los distintos aspectos del desarrollo del Landing Page.


*L = Leader · C = Collaborator*


| Team Member (Last Name, First Name) | GitHub Username | Estructura del Landing Page | Navegación entre secciones | Diseño Responsive |
|---|---|:---:|:---:|:---:|
| Jaime Forcelledo, Gonzalo Alexander | gonzalojaimeforcelledo | L | C | C |
| Ramirez Rodriguez, Mauricio | MauRicio1321rr | C | C | L |
| Olivares Lao, Gustavo | GeGuMaGu25 | C | C | C |
| Lechuga Aguilar, Joaquin | joaquin-aguilar | C | L | C |

#### 5.2.1.3. Sprint Backlog 1

El Sprint 1 tuvo como objetivo principal la implementación del Landing Page de Flotix, permitiendo presentar la propuesta de valor del sistema mediante una interfaz clara, estructurada y accesible para los tres segmentos objetivo. Para la gestión del Sprint Backlog se utiliza Trello, organizando los User Stories y sus respectivos Work-Items/Tasks en columnas según su estado de avance (To-do / In-Process / To-Review / Done).

![Tablero Trello del Sprint Backlog 1|500](../assets/images/trello-demo.png)

**URL del Board:** https://trello.com/invite/b/6aa4d8d2372dbba6abaa9614/ATTI169be87b0916b465e22e953638c3ad30AFD2832F/developer-team-sprint-backlog-1


| User Story | Work-Item / Task | Descripción | Estimation (Hours) | Assigned To | Status |
|---|---|---|:---:|---|:---:|
| US43 - Visualizar sección de inicio | TASK01 - Hero + Navbar | Implementación de la sección principal (Hero) y la barra de navegación del Landing Page | 4 | Gonzalo Jaime Forcelledo | Done |
| US46 / US47 - Consultar beneficios y planes | TASK02 - Secciones Propuesta de Valor, Beneficios y Planes | Desarrollo de las secciones que presentan beneficios, planes y los tres segmentos objetivo (Dueño, Conductor, Mecánica) | 4 | Mauricio Ramirez Rodriguez | Done |
| US44 - Navegar entre secciones | TASK03 - Navegación por scroll | Implementación del desplazamiento suave (smooth scroll) entre secciones desde el menú de navegación | 3 | Gustavo Olivares Lao | Done |
| US45 - Visualizar el Landing Page en dispositivos móviles | TASK04 - Adaptación responsive | Adaptación de todas las secciones del Landing Page a dispositivos móviles y tablets mediante media queries | 5 | Joaquin Lechuga Aguilar | Done |
| US48 - Acceder a la Web Application desde el Landing Page | TASK05 - Call-to-action por segmento y plan | Implementación de los botones "Comenzar ahora" en cada sección y plan, redirigiendo a la Web Application | 3 | Gonzalo Jaime Forcelledo | Done |


#### 5.2.1.4. Development Evidence for Sprint Review


En este Sprint se logró la implementación de la estructura principal del Landing Page de Flotix en HTML y CSS, junto con la navegación entre secciones y los primeros avances en el diseño responsive. El desarrollo se organizó mediante ramas de tipo feature en GitHub, permitiendo trabajar en paralelo en las distintas secciones del sitio. A continuación, se presentan los commits más relevantes asociados al desarrollo del Sprint 1.


| Repository | Branch | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|:---:|
| flotix-website | feature/html | `feat(html): add file index.html` | Se implementa la estructura o esqueleto HTML | 16/09/2026 |
| flotix-website | feature/css | `feat(css): add css` | Se implementa los estilos a la estructura | 16/09/2026 |
| flotix-website | feature/images | `feat(images): add photos jpg png of images` | Se implementa las imágenes a la estructura con los estilos | 16/09/2026 |
| flotix-website | feature/javascript | `feat(javascript): add javascript main.js for dynamic` | Se implementa el idioma por i18n y hace la landing page dinámica | 16/09/2026 |


#### 5.2.1.5. Execution Evidence for Sprint Review


En el Sprint 1 se logró implementar el Landing Page de Flotix, permitiendo presentar la propuesta de valor del sistema a través de una interfaz clara, organizada y accesible para los tres segmentos objetivo. Se desarrollaron las principales secciones del Landing Page: Hero, propuesta de valor por segmento, dispositivo IoT, talleres afiliados y footer, además de la navegación entre secciones mediante scroll y los primeros avances en la adaptación responsive.


**Video de Demostración de Navegación (Landing Page):** https://n9.cl/xzcd89


**Screenshots del Landing Page**


> ![Vista general (Hero + Navbar)|500](../assets/images/Hero-navbar-landing.png)

> *Vista general (Hero + Navbar)*


> ![Sección Beneficios|500](../assets/images/beneficios-landing.png)

> *Sección Beneficios*


> ![Sección Planes|500](../assets/images/precios-landing.png)

> *Sección Planes*


> ![Sección About the Team|500](../assets/images/about-the-team-landing.png)

> *Sección About the Team*

> ![Sección Footer|500](../assets/images/footer-landing.png)

> *Sección Footer*


![Sección Términos y condiciones|500](../assets/images/terminos-condiciones-landing.png)

> *Sección Términos y condiciones*

#### 5.2.1.6. Services Documentation Evidence for Sprint Review


En el presente Sprint no se implementaron Web Services ni endpoints funcionales, debido a que el alcance de esta primera entrega estuvo enfocado en el desarrollo del Landing Page como carta de presentación del producto.


#### 5.2.1.7. Software Deployment Evidence for Sprint Review


El despliegue del Landing Page de Flotix se realizó utilizando GitHub Pages, aprovechando su capacidad de publicar sitios web estáticos directamente desde un repositorio, sin necesidad de infraestructura adicional.


**Infraestructura de Despliegue**


- Repositorio de código fuente: GitHub (`flotix-website`)

- Plataforma de despliegue: GitHub Pages

- Tipo de aplicación: sitio estático (HTML, CSS, JavaScript)

- Acceso: URL pública generada por GitHub


**Proceso de Despliegue**


1. **Creación del repositorio:** Se creó el repositorio `flotix-website` conteniendo todos los archivos del Landing Page, asegurando que `index.html` se encuentre en la raíz.

2. **Subida del código:**

- Se realizó el push del proyecto a la rama principal (`main`) del repositorio.

- Se verificó que todos los recursos estén correctamente enlazados (rutas relativas).

3. **Configuración de GitHub Pages:**

- En la sección Settings del repositorio, se habilitó GitHub Pages.

- Se seleccionó la rama `main` como fuente de despliegue.

- Se definió la carpeta raíz (`/root`) como directorio de publicación.

4. **Publicación automática:**

- GitHub Pages procesó automáticamente el contenido del repositorio.

- En pocos minutos, generó una URL pública donde la Landing Page quedó disponible.

5. **Actualizaciones:**

- Cada vez que se realiza un nuevo push a la rama `main`, GitHub Pages actualiza automáticamente la página.

- Esto permite mantener la Landing Page sincronizada con los cambios del repositorio sin intervención manual adicional.


**Resultado**


La Landing Page de Flotix fue desplegada exitosamente mediante GitHub Pages, permitiendo su acceso público a través de una URL estable. Esto facilita la presentación del producto a usuarios potenciales y valida la propuesta de valor del sistema de manera rápida y efectiva.


**URL:** https://upc-pre-202620-1asi0730-8150-devsteam.github.io/flotix-website


#### 5.2.1.8. Team Collaboration Insights during Sprint


Durante el Sprint 1, el equipo Developers Team trabajó de manera colaborativa en la implementación del Landing Page de Flotix, organizando las tareas por sección de la interfaz para permitir el desarrollo en paralelo. Cada integrante asumió la responsabilidad de una parte específica del Landing Page (Hero, propuesta de valor, dispositivo IoT, talleres afiliados y footer), lo que permitió avanzar de forma eficiente y reducir conflictos en el código. Se utilizó GitHub como herramienta principal de control de versiones, gestionando el trabajo mediante ramas feature y commits individuales revisados antes de integrarse a develop.


La integración del trabajo se realizó de manera progresiva, consolidando las distintas secciones en una única versión funcional del Landing Page.

![GitHub Insights del Sprint 1|500](../assets/images/github-demo.png)

### 5.2.2. Sprint 2

En esta sección se registra y explica el avance en términos de producto y trabajo colaborativo para el Sprint 2. A diferencia del Sprint 1, enfocado exclusivamente en el Landing Page, este sprint entrega la primera versión completa de la Web Application de Flotix: los 9 Bounded Contexts definidos en el Capítulo IV (Identity, Fleet, Fuel Control, Maintenance, Incidents, Tracking, Alerts, IoT Commerce y Analytics), navegables de extremo a extremo para los tres roles (Dueño, Conductor, Mecánica), construida sobre una capa de persistencia local que replica el contrato de la futura API Application.

#### 5.2.2.1. Sprint Planning 2

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 2 |
| **Sprint Planning Background** | |
| Date | 2026-09-21 |
| Time | 17:30 |
| Location | Reunión virtual (Google Meet) |
| Prepared By | Jaime Forcelledo, Gonzalo Alexander |
| Attendees (to planning meeting) | Jaime Forcelledo, Gonzalo Alexander · Ramirez Rodriguez, Mauricio Joao · Lechuga Aguilar, Joaquin Andre · Olivares Lao, Gustavo Alonso |
| Sprint 1 Review Summary | Durante el Sprint 1 se implementó y desplegó correctamente el Landing Page responsive de Flotix en GitHub Pages, cumpliendo las historias iniciales planificadas (US43–US48). El equipo validó la navegación entre secciones y la adaptación a dispositivos móviles, y consolidó GitFlow y Conventional Commits como estándar de trabajo. |
| Sprint 1 Retrospective Summary | El equipo identificó como fortaleza la división del trabajo por sección del Landing Page. Como oportunidad de mejora, se acordó no bloquear el desarrollo del frontend a la espera del API Application: se definiría una capa de persistencia local que replique el contrato del backend real, permitiendo avanzar con los Bounded Contexts en paralelo y reemplazar la implementación por un cliente HTTP una vez el API esté disponible. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Our focus is on enabling fleet owners, drivers, and mechanic workshops to operate end-to-end fleet workflows—covering vehicle and driver administration, fuel efficiency tracking with anomaly detection, workshop maintenance coordination, route incident reporting, real-time monitoring with speed alerts, IoT device ordering, and fleet analytics—through dedicated role views. We believe it delivers centralized operational visibility, faster owner–workshop coordination, and streamlined daily field reporting to fleet owners, drivers, and affiliated mechanic workshops. This will be confirmed when owners register vehicles, approve maintenance quotes, detect anomalous fuel records, and review analytics; drivers log fuel refills and route incidents; and mechanics quote, start, and complete repairs with automatic vehicle-availability updates and alerts across all three roles. |
| User Stories / Epics incluidos | EP01 Gestión de Flota y Conductores (vehículos, conductores)<br>EP02 Control de Combustible (registro, historial y detección de consumo anómalo)<br>EP03 Gestión de Mantenimiento (solicitudes, cotizaciones, talleres) · EP04 Gestión de Incidencias (reporte y seguimiento)<br>EP05 Monitoreo en Tiempo Real (tracking IoT) · EP06 Alertas y Notificaciones<br>EP07 Comercio de Dispositivos IoT (tienda y pedidos) · EP08 Reportes y Analítica |
| Sprint 2 Velocity | 33 Story Points |
| Sum of Story Points | 33 Story Points |

#### 5.2.2.2. Aspect Leaders and Collaborators

En esta sección se define la matriz de liderazgo y colaboración (LACX) del Sprint 2. Dado que el alcance cubre los 9 Bounded Contexts del frontend, los aspectos se organizan por Bounded Context en lugar de por sección visual.

| Team Member | GitHub Username | Identity + Platform Shell | Fleet + Analytics | Fuel + Maintenance | Tracking + Alerts + Commerce |
|---|---|:---:|:---:|:---:|:---:|
| Jaime Forcelledo, Gonzalo Alexander | gonzalojaimeforcelledo | L | C | C | C |
| Ramirez Rodriguez, Mauricio | MauRicio1321rr | C | L | C | C |
| Lechuga Aguilar, Joaquin | joaquin-aguilar | C | C | L | C |
| Olivares Lao, Gustavo | GeGuMaGu25 | C | C | C | L |

#### 5.2.2.3. Sprint Backlog 2

El Sprint 2 tuvo como objetivo principal construir la Web Application completa de Flotix siguiendo Domain-Driven Design, con una carpeta independiente por Bounded Context (domain / application / infrastructure / presentation), autenticación por rol y una capa de persistencia local que mantiene el mismo contrato que tendrá el futuro cliente HTTP contra el API Application.

**URL del Board:** https://trello.com/invite/b/6ac1585ab6a4d7605848bae2/ATTI1c6deef09403b58e03ceda301a4bbe43F73C7F73/developer-team-sprint-backlog-2

> ![Tablero Trello del Sprint 2: tareas en To do](../assets/images/sprint2.png)
> *Tablero Trello del Sprint 2: tareas en To do*

> ![Tablero Trello del Sprint 2: tareas en Done](../assets/images/sprint2_1.png)
> *Tablero Trello del Sprint 2: tareas en Done*

| Bounded Context | Work-Item / Task | Descripción | Hrs | Assigned To | Status |
|---|---|---|:---:|---|:---:|
| Shared / Platform | Kernel compartido: `BaseEntity`, `LocalStorageRepository`, `session.js` | Infraestructura base reutilizada por los 9 Bounded Contexts | 5 | Gonzalo | Done |
| Platform Shell | `main-layout.component.vue`, dashboards por rol, `settings.view.vue`, `not-found.view.vue` | Layout principal, navegación y dashboards diferenciados por rol | 8 | Gonzalo | Done |
| Fleet | `fleet-list.view.vue`, `vehicle-form.view.vue`, `drivers-list.view.vue` | Registro, edición y listado de vehículos y conductores | 6 | Mauricio | Done |
| Analytics | `analytics-dashboard.view.vue`, `report.entity.js` | Dashboard de reportes comparativos de rendimiento por vehículo | 4 | Mauricio | Done |
| Fuel Control | `fuel-list.view.vue`, `fuel-form.view.vue`, `fuel-record.entity.js` | Registro e historial de combustible, detección de consumo anómalo (&lt;70% del promedio) | 5 | Joaquin | Done |
| Maintenance | `maintenance-*-form.view.vue`, `workshops-list.view.vue`, `workshop-request-form.view.vue` | Solicitud, cotización y seguimiento de mantenimientos; sincroniza estado Fleet ↔ Maintenance | 9 | Joaquin | Done |
| Incidents | `incidents-list.view.vue`, `incident-form.view.vue` | Reporte de incidencias; dispara notificación automática al Dueño | 4 | Joaquin | Done |
| Tracking | `tracking-dashboard.view.vue`, `iot-device.entity.js`, `telemetry-data.entity.js` | Monitoreo en tiempo real simulado, evaluación de límite de velocidad (90 km/h) | 6 | Gustavo | Done |
| Alerts | `alerts-list.view.vue`, `alert.entity.js`, `notification.entity.js` | Listado centralizado de alertas y notificaciones (Tracking + Incidents) | 3 | Gustavo | Done |
| IoT Commerce | `commerce-store.view.vue`, `iot-order.entity.js` | Tienda del dispositivo IoT; confirma pago simulado y cambia pedido a "En preparación" | 4 | Gustavo | Done |
| Platform Shell | `plugins/i18n.js`, `content.js`, `theme/flotix-preset.js` | Internacionalización (EN por defecto / ES-419) y theme preset de PrimeVue | 4 | Gonzalo | Done |

#### 5.2.2.4. Development Evidence for Sprint Review

En este Sprint se implementó la estructura completa de la Web Application en Vue 3 + Vite, con Pinia para el estado, PrimeVue/PrimeFlex para los componentes de UI y vue-i18n para la internacionalización. El desarrollo se organizó mediante una rama `feature/<bounded-context>` por cada uno de los 9 Bounded Contexts, integradas a `develop` a través de Pull Requests.

| Repository | Branch | Committed By | Date |
|---|---|---|:---:|
| flotix-webapp | develop | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/shared-kernel | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | develop | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/identity | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/identity | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | develop | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/platform-shell | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/platform-shell | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | feature/platform-shell | gonzalojaimeforcelledo | 2026-10-03 |
| flotix-webapp | develop | MauRicio1321rr | 2026-10-03 |
| flotix-webapp | feature/fleet | MauRicio1321rr | 2026-10-03 |
| flotix-webapp | feature/fleet | MauRicio1321rr | 2026-10-03 |
| flotix-webapp | develop | MauRicio1321rr | 2026-10-03 |
| flotix-webapp | feature/analytics | MauRicio1321rr | 2026-10-03 |
| flotix-webapp | develop | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | feature/fuel-control | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | feature/fuel-control | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | develop | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | feature/maintenance | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | feature/maintenance | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | feature/incidents | joaquin-aguilar | 2026-10-03 |
| flotix-webapp | develop | GeGuMaGu25 | 2026-10-03 |
| flotix-webapp | feature/tracking | GeGuMaGu25 | 2026-10-03 |
| flotix-webapp | feature/tracking | GeGuMaGu25 | 2026-10-03 |
| flotix-webapp | develop | GeGuMaGu25 | 2026-10-03 |
| flotix-webapp | feature/alerts | GeGuMaGu25 | 2026-10-03 |
| flotix-webapp | feature/iot-commerce | GeGuMaGu25 | 2026-10-03 |

#### 5.2.2.5. Execution Evidence for Sprint Review

En el Sprint 2 se logró implementar y navegar de extremo a extremo la primera versión de la Web Application de Flotix para los tres roles. Las reglas de negocio centrales ya operan sobre la UI: licencia obligatoria para Conductor, sincronización de estado Fleet ↔ Maintenance durante una reparación, detección de consumo anómalo de combustible, disparo de alertas desde Incidents y Tracking, confirmación de pago en IoT Commerce, y exclusión de vehículos con menos de 2 registros históricos en Analytics.

**Video de Demostración de Navegación (Web Application):** https://acortar.link/h01YBa

**Screenshots de la Web Application**

**Dueño:**

> ![Dashboard del Dueño](../assets/images/web_app_dueño.png)
> *Dashboard del Dueño*

**Conductor:**

> ![Dashboard del Conductor](../assets/images/web_app_conductor.png)
> *Dashboard del Conductor*

**Mecánica:**

> ![Dashboard de la Mecánica](../assets/images/web_app_mecanica.png)
> *Dashboard de la Mecánica*

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

En este Sprint no se implementaron Web Services reales: el API Application (C# / .NET Core Minimal APIs, descrita en el Container Diagram del Capítulo IV) se desarrollará en un sprint posterior. Para no bloquear el avance del frontend, cada Bounded Context persiste sus datos mediante LocalStorageRepository, una clase de infraestructura genérica que replica exactamente el contrato que expondrá el repositorio real contra la API (getAll, getById, findBy, add, update, remove).

| Método del contrato | Equivalente futuro en la API |
|---|---|
| `getAll()` | `GET /api/<recurso>` |
| `getById(id)` | `GET /api/<recurso>/{id}` |
| `add(record)` | `POST /api/<recurso>` |
| `update(id, patch)` | `PUT /api/<recurso>/{id}` |
| `remove(id)` | `DELETE /api/<recurso>/{id}` |

Esto permite que, cuando el API Application esté disponible, solo se reemplace la capa de infraestructura de cada Bounded Context (el repositorio) por un cliente HTTP sin tocar las capas de aplicación ni de presentación.

**Repositorio del frontend:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-webapp

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Al ser, por ahora, una SPA sin backend real, el despliegue del Sprint 2 se limita a publicar el build estático de la Web Application.

**Infraestructura utilizada**

- GitHub como repositorio principal (`flotix-webapp`).
- GitHub Pages para el despliegue del Landing Page.
- Vue.js + Vite para la construcción de la Web Application.

**Proceso de Deployment**

1. **Build de producción:** se generó el build de la Web Application con Vite (`npm run build`), produciendo la carpeta `dist/`.
2. **Publicación:** se desplegó el contenido de `dist/` en la plataforma de hosting estático elegida.
3. **Verificación:** se probó el flujo (Owner, Driver, Mechanic), confirmando que cada rol ve únicamente su dashboard y navegación correspondiente.
4. **Persistencia:** se documentó que los datos se almacenan en `localStorage` del navegador (con datos semilla), por lo que cada visitante parte de un estado demo independiente hasta la integración con el API Application real.

**Resultado**

Se logró desplegar la primera versión completa de la Web Application de Flotix, cubriendo los 9 Bounded Contexts definidos en el Capítulo IV, navegable de extremo a extremo para los tres roles sobre datos de demostración.

**URL Web Application:** *https://flotix-app-web.netlify.app/dashboard*

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2, el equipo Developers Team distribuyó el trabajo por Bounded Context siguiendo estrictamente la arquitectura DDD definida en el Capítulo IV: Gonzalo Jaime Forcelledo lideró el kernel compartido, Identity y el shell de la plataforma (layout, dashboards por rol, i18n y theme); Mauricio Ramirez Rodriguez lideró Fleet y Analytics; Joaquin Lechuga Aguilar lideró Fuel Control, Maintenance e Incidents; y Gustavo Olivares Lao lideró Tracking, Alerts e IoT Commerce.

Siguiendo la retrospectiva del Sprint 1, el equipo decidió no esperar al API Application para avanzar: se acordó un contrato de repositorio único que los cuatro integrantes reutilizaron en sus respectivos Bounded Contexts, lo que permitió que los 9 módulos se desarrollaran en paralelo sin bloqueos entre sí. El trabajo se organizó mediante GitHub con GitFlow, una rama `feature/<bounded-context>` por módulo, y Pull Requests revisados por al menos un integrante antes de cada merge a `develop`.

> ![Commits](../assets/images/app_web_frontend.png)


### 5.2.3. Sprint 3

En esta sección se registra y explica el avance en términos de producto y trabajo colaborativo del Sprint 3. A diferencia del Sprint 1, enfocado en el Landing Page, y del Sprint 2, que entregó la Web Application sobre una capa de persistencia local, este sprint entrega la primera versión desplegada de los Web Services de Flotix: el API Application en C# con ASP.NET Core y PostgreSQL, documentado con OpenAPI (Scalar) y desplegado en la nube, junto con la integración de los ocho bounded contexts operativos en la Web Application y las historias pendientes del Landing Page (EP09): videos, cambio de idioma y accesibilidad.

#### 5.2.3.1. Sprint Planning 3

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 3 |
| **Sprint Planning Background** | |
| Date | 2026-10-28|
| Time | 18:00 |
| Location | Reunión virtual (Google Meet) |
| Prepared By | Jaime Forcelledo, Gonzalo Alexander |
| Attendees (to planning meeting) | Jaime Forcelledo, Gonzalo Alexander · Ramirez Rodriguez, Mauricio Joao · Lechuga Aguilar, Joaquin Andre · Olivares Lao, Gustavo Alonso |
| Sprint 2 Review Summary | Durante el Sprint 2 se implementó la primera versión de la Web Application de Flotix en Vue 3 con una carpeta independiente por Bounded Context, navegable de extremo a extremo para los tres roles (Dueño, Conductor y Mecánica) y desplegada en Netlify. Los datos se persistieron mediante `LocalStorageRepository`, que replica el contrato del futuro API (`getAll`, `getById`, `findBy`, `add`, `update`, `remove`). No se implementaron Web Services reales. |
| Sprint 2 Retrospective Summary | El equipo identificó como fortaleza el contrato de repositorio único reutilizado por los cuatro integrantes, que permitió desarrollar los módulos en paralelo sin bloqueos. Como oportunidad de mejora, se acordó implementar el API Application para reemplazar la capa local por un cliente HTTP sin modificar las capas de aplicación ni de presentación, documentar los endpoints con OpenAPI desde el inicio y completar las historias pendientes del Landing Page requeridas para la entrega. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Our focus is on providing persistent, synchronized fleet, fuel, maintenance, incident, IoT telemetry, alert, commerce, and reporting capabilities across owners, drivers, and mechanic workshops, offering a bilingual and accessible Landing Page featuring product and team videos, and exposing standardized self-service API capabilities for frontend integration. We believe it delivers reliable shared operational data with automated business-rule validation to fleet owners, drivers, and workshops, an inclusive multilingual overview of Flotix to prospective visitors, and autonomous integration of core fleet workflows to frontend developers. This will be confirmed when vehicle, fuel, maintenance, incident, telemetry, alert, order, and report records persist across user sessions with real-time updates and anomaly detection; frontend developers integrate the core modules via the interactive OpenAPI documentation in Scalar without backend team intervention; and visitors play both videos, switch between English and Spanish, and navigate the Landing Page using keyboard and screen reader controls. |
| User Stories incluidas en el Sprint | **Web Services:** TS01 (3) · TS02 (8) · TS03 (5) · TS04 (5) · TS05 (2) · TS06 (3) · TS08 (3) · TS09 (3) · TS10 (3) · TS12 (3) · TS13 (3) · TS14 (2) · TS15 (1) · TS16 (3) · TS17 (2) · TS18 (2) · TS28 (3) · TS31 (2)<br>**Landing Page (EP09):** US49: Ver video About the Product (2) · US51: Ver video About the Team (2) · US53: Cambiar idioma (3) · US54: Acceder al contenido de forma accesible (2) |
| Fuera del alcance del Sprint | El bounded context `Identity, Profiles & Security` (EP10: autenticación externa con Google, gestión de perfiles por rol y autorización con JWT), las consultas de conductores y talleres respaldadas por usuarios reales en base de datos (`TS07`), el catálogo IoT vía API (`TS24`), la suscripción en tiempo real a `/hubs/notifications` en el Frontend (`TS21–TS23`) y las mejoras surgidas de las entrevistas de validación (`5.3`) quedan planificados para el Sprint 4. |
| Sprint 3 Velocity | 65 Story Points |
| Sum of Story Points | 65 Story Points |

#### 5.2.3.2. Aspect Leaders and Collaborators

En esta sección se define la matriz de liderazgo y colaboración (LACX) del Sprint 3. Los aspectos se organizan por área de responsabilidad y respetan la distribución de bounded contexts del Sprint 2: Gonzalo conserva la plataforma, Mauricio Fleet y Analytics, Joaquin Maintenance, y Gustavo Tracking.

*L = Leader · C = Collaborator*

| Team Member (Last Name, First Name) | GitHub Username | Platform, OpenAPI & Deployment | Fleet & Reports | Maintenance & Landing Page | IoT Telemetry |
|---|---|:---:|:---:|:---:|:---:|
| Jaime Forcelledo, Gonzalo Alexander | gonzalojaimeforcelledo | L | C | C | C |
| Ramirez Rodriguez, Mauricio | MauRicio1321rr | C | L | C | C |
| Lechuga Aguilar, Joaquin | joaquin-aguilar | C | C | L | C |
| Olivares Lao, Gustavo | GeGuMaGu25 | C | C | C | L |

#### 5.2.3.3. Sprint Backlog 3

El Sprint 3 tuvo como objetivo principal implementar, documentar y desplegar la primera versión del API Application de Flotix, integrarla con los módulos de la Web Application y distribuir el trabajo por bounded context entre los cuatro integrantes. La gestión del Sprint Backlog se realiza en Trello, con las columnas To-do / In-Process / To-Review / Done.

**URL del Board:** https://trello.com/invite/b/6adf70a966d4291bccf690d2/ATTIc667f3a211184f0a0f5333d95c73e66c8A418E19/developer-team-sprint-backlog-3

> ![Tablero Trello del Sprint 3: tareas en To do](../assets/images/sprint3.png)
> *Tablero Trello del Sprint 3: tareas en To do*

> ![Tablero Trello del Sprint 3: tareas en Done](../assets/images/sprint3_1.png)
> *Tablero Trello del Sprint 3: tareas en Done*

**Sprint #:** Sprint 3

| Story Id | Story Title | Task Id | Task Title | Task Description | Assigned To | Estimation (Hours) |     Status      |
|---|---|:---:|---|---|---|:---:|:---------------:|
| General | Constraint técnico del API | TASK01 | Solución, base de datos y datos semilla | Creación de la solución .NET con Minimal APIs organizada por bounded context, esquemas lógicos en PostgreSQL, migraciones con Entity Framework Core y datos semilla de `users`, `vehicles`, `fuel_records`, `maintenance_requests`, `incidents` e `iot_devices` | Gonzalo Jaime Forcelledo | 8 |        Done        |
| General | Constraint técnico del API | TASK02 | Cliente HTTP compartido en el frontend | Implementación del cliente HTTP base en `flotix-webapp` con el mismo contrato de `LocalStorageRepository`, para reemplazar la capa local por módulo | Gonzalo Jaime Forcelledo | 5 | Done |
| General | Constraint técnico del API | TASK03 | Despliegue del API y la base de datos | Configuración del servicio en la nube, variables de entorno, cadena de conexión, CORS y publicación desde la rama principal | Gonzalo Jaime Forcelledo | 6 | Done |
| TS31 | Documentar el RESTful API con OpenAPI | TASK04 | Documentación OpenAPI | Generación de la especificación OpenAPI y configuración de Scalar como interfaz de consulta, con inglés como idioma por defecto, agrupación por bounded context y ejemplos de request y response | Gonzalo Jaime Forcelledo | 4 | Done |
| TS01 | Implementar registro y consulta de vehículos vía API | TASK05 | Endpoints de vehículos e integración de Fleet | Agregado `Vehicle`, repositorio, endpoints `POST` y `GET` de `/vehicles` con respuestas 201 y 400, e integración de las vistas de registro y listado | Gonzalo Jaime Forcelledo | 8 | Done |
| TS05 | Implementar actualización y eliminación de vehículos vía API | TASK06 | Actualización y eliminación de vehículos | Endpoints `PUT` y `DELETE` de `/vehicles/{id}` con respuestas 200, 204 y 404, e integración de la edición y eliminación en Fleet | Gonzalo Jaime Forcelledo | 4 | Done |
| TS06 | Implementar asignación de conductores a vehículos vía API | TASK07 | Asignación de conductores | Endpoints de asignación y desasignación de conductor, con actualización del estado "En ruta" e integración en Fleet | Gonzalo Jaime Forcelledo | 5 |Done |
| TS28 | Implementar panel general de operación | TASK08 | Endpoint e integración del dashboard | Endpoint que consolida vehículos disponibles y en mantenimiento, gasto de combustible, alertas abiertas, incidencias urgentes y mantenimientos pendientes, e integración del dashboard | Gonzalo Jaime Forcelledo | 8 | Done |
| TS08 | Implementar registro de recargas de combustible vía API | TASK09 | Registro de recargas e integración | Endpoint `POST` de `/fuel-records` con validación de litros, costo y kilometraje, respuestas 201, 400 y 404, e integración del formulario de combustible | Mauricio Ramirez Rodriguez | 6 | Done |
| TS09 | Implementar historial y cálculo de rendimiento de combustible | TASK10 | Historial y rendimiento km/L | Endpoint de historial por vehículo ordenado de la más reciente a la más antigua, con cálculo de rendimiento desde la segunda recarga e integración del listado | Mauricio Ramirez Rodriguez | 6 | Done |
| TS10 | Implementar detección de consumo anómalo | TASK11 | Regla de consumo anómalo | Marcado de recargas con rendimiento inferior al 70% del promedio histórico del vehículo e integración del indicador en la vista | Mauricio Ramirez Rodriguez | 4 | Done |
| TS12 | Implementar creación y consulta de solicitudes de mantenimiento vía API | TASK12 | Creación y consulta de solicitudes | Endpoints `POST` y `GET` de `/maintenance-requests`, con taller destino opcional, estado inicial "Pendiente" e integración de las vistas del Dueño | Mauricio Ramirez Rodriguez | 7 | Done |
| TS02 | Implementar ingesta de datos IoT en tiempo real | TASK13 | Endpoint de telemetría | Endpoint de recepción de paquetes con validación de esquema, descarte de paquetes corruptos y registro en el log de errores | Gustavo Olivares Lao | 8 | Done |
| TS02 | Implementar ingesta de datos IoT en tiempo real | TASK14 | Procesamiento de telemetría | Servicio en segundo plano que actualiza la posición y los indicadores del vehículo asociado al dispositivo | Gustavo Olivares Lao | 5 | Done |
| TS02 | Implementar ingesta de datos IoT en tiempo real | TASK15 | Integración del módulo Tracking | Endpoint de última lectura de telemetría y consumo en el dashboard de monitoreo | Gustavo Olivares Lao | 4 |Done |
| TS03 | Implementar flujo de solicitud de mantenimiento entre Dueño y Mecánica | TASK16 | Transiciones de la solicitud | Endpoints de diagnóstico y cotización, aprobación o rechazo, inicio y cierre, con máquina de estados y respuesta 409 en transiciones inválidas, e integración de las vistas de la Mecánica | Gustavo Olivares Lao | 9 | Done |
| TS04 | Implementar generación de reportes | TASK17 | Endpoints de reportes | Endpoints de reportes de combustible y mantenimiento por rango de fechas, con respuesta informativa cuando no existen datos | Gustavo Olivares Lao | 8 |Done|
| TS04 | Implementar generación de reportes | TASK18 | Integración del módulo Analytics | Consumo de los endpoints de reportes en el dashboard de Analytics | Gustavo Olivares Lao | 4 | Done |
| TS13 | Implementar sincronización del estado del vehículo con el mantenimiento | TASK19 | Sincronización Fleet y Maintenance | Actualización del estado del vehículo a "En mantenimiento" al iniciar la reparación y a "Disponible" al completarla, dentro de la misma operación | Joaquin Lechuga Aguilar | 5 | Done |
| TS14 | Implementar consulta y búsqueda de talleres afiliados | TASK20 | Talleres afiliados | Endpoint `GET` de `/workshops` con búsqueda por nombre o ciudad e integración del listado de talleres | Joaquin Lechuga Aguilar | 4 | Done |
| TS15 | Implementar eliminación de solicitudes de mantenimiento vía API | TASK21 | Eliminación de solicitudes | Endpoint `DELETE` de `/maintenance-requests/{id}` con respuestas 204 y 404 e integración en la vista | Joaquin Lechuga Aguilar | 2 | Done |
| TS16 | Implementar registro de incidencias y generación de notificación | TASK22 | Registro de incidencias | Endpoint `POST` de `/incidents` con estado inicial "Abierto", registro de la notificación para el Dueño e integración del formulario del Conductor | Joaquin Lechuga Aguilar | 6 | Done |
| TS17 | Implementar ciclo de vida de incidencias | TASK23 | Estados de la incidencia | Endpoints para pasar la incidencia a "En revisión" y "Resuelto", con respuesta 409 en transiciones inválidas | Joaquin Lechuga Aguilar | 4 | Done |
| TS18 | Implementar consulta y eliminación de incidencias | TASK24 | Consulta y eliminación de incidencias | Endpoints `GET` y `DELETE` de `/incidents` con totales por estado e integración de la lista del Dueño | Joaquin Lechuga Aguilar | 5 | Done |

#### 5.2.3.4. Development Evidence for Sprint Review

En este Sprint se implementó la primera versión del API Application en el repositorio `flotix-platform`, desarrollado en C# con ASP.NET Core sobre .NET 10, con PostgreSQL como base de datos mediante Entity Framework Core y Npgsql, documentación OpenAPI con Scalar y notificación de ubicación en tiempo real con SignalR. El código se organiza por bounded context (Fleet, Fuel, Maintenance Management, Incidents, Notifications, Commerce, Analytics, Monitoring y Shared) con las capas de dominio, aplicación, infraestructura e interfaces. El desarrollo siguió GitFlow: cada funcionalidad se trabajó en una rama `feature/<nombre>` que se integró a `develop` mediante Pull Request, y `develop` se integró a `main` mediante los Pull Requests #27 y #29. Entre el 21 de octubre y el 11 de noviembre de 2026 el repositorio registró 94 commits de trabajo y 28 Pull Requests integrados.

**Repositorio:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-platform

**Ramas creadas**

| Branch | Responsable | Fecha del primer commit | Fecha de integración | Pull Request | Commits |
|---|---|:---:|:---:|:---:|:---:|
| `main` | Joaquin Lechuga Aguilar | 2026-10-21 | - | - | 2 |
| `feature/fleet` | Gonzalo Jaime Forcelledo | 2026-10-29 | 2026-11-02 | #2 | 12 |
| `feature/Shared` | Gonzalo Jaime Forcelledo | 2026-10-31 | 2026-11-02 | #1 | 3 |
| `feature/maintenance-management` | Joaquin Lechuga Aguilar | 2026-11-02 | 2026-11-02 | #8 | 15 |
| `feature/fuel` | Mauricio Ramirez Rodriguez | 2026-11-02 | 2026-11-02 | #4 | 4 |
| `feature/docs` | Gonzalo Jaime Forcelledo | 2026-11-02 | 2026-11-02 | #3 | 4 |
| `feature/incidents` | Mauricio Ramirez Rodriguez | 2026-11-02 | 2026-11-02 | #5 | 4 |
| `feature/migrations` | Gonzalo Jaime Forcelledo, Gustavo Olivares Lao | 2026-11-02 | 2026-11-02, 2026-11-11 | #6, merge directo | 4 |
| `feature/changelog-and-license` | Gonzalo Jaime Forcelledo | 2026-11-02 | 2026-11-02 | #7 | 1 |
| `feature/notifications` | Gonzalo Jaime Forcelledo | 2026-11-03 | 2026-11-03 | #9 | 4 |
| `feature/resources` | Gonzalo Jaime Forcelledo | 2026-11-03 | 2026-11-03 | #10 | 1 |
| `feature/commerce` | Joaquin Lechuga Aguilar | 2026-11-03 | 2026-11-03 | #11 | 14 |
| `develop` | Gonzalo Jaime Forcelledo | 2026-11-03 | 2026-11-06 y 2026-11-11 | #27, #29 | 1 |
| `feature/analytics` | Gonzalo Jaime Forcelledo | 2026-11-03 | 2026-11-03 | #12 | 4 |
| `feature/monitoring` | Gonzalo Jaime Forcelledo, Gustavo Olivares Lao | 2026-11-03 | 2026-11-04 | #13 | 9 |
| `feature/update-share` | Gonzalo Jaime Forcelledo | 2026-11-04 | 2026-11-04 | #14 | 1 |
| `feature/path-fix` | Joaquin Lechuga Aguilar | 2026-11-04 | 2026-11-04 | #15, #17, #24 | 2 |
| `feature/update-fuel` | Mauricio Ramirez Rodriguez | 2026-11-04 | 2026-11-04 | #16 | 1 |
| `feature/update-incidents` | Mauricio Ramirez Rodriguez | 2026-11-04 | 2026-11-04 | #18 | 1 |
| `feature/update-fleet` | Gonzalo Jaime Forcelledo | 2026-11-04 | 2026-11-04 | #20 | 1 |
| `revert-18-feature/update-incidents` | Mauricio Ramirez Rodriguez | 2026-11-04 | 2026-11-04 | #19 | 1 |
| `feature/update-notifications` | Gonzalo Jaime Forcelledo | 2026-11-04 | 2026-11-04 | #21 | 1 |
| `feature/update-analytics` | Mauricio Ramirez Rodriguez | 2026-11-04 | 2026-11-04 | #22 | 1 |
| `feature/editing-errors` | Gonzalo Jaime Forcelledo | 2026-11-04 | 2026-11-04 | #25 | 1 |
| `feature/conexion-db` | Gonzalo Jaime Forcelledo | 2026-11-04 | 2026-11-04 | #26 | 1 |
| `feature/general-improvements` | Gonzalo Jaime Forcelledo | 2026-11-11 | 2026-11-11 | #28 | 1 |

La rama `feature/update-incidents` (Pull Request #18) fue revertida mediante la rama `revert-18-feature/update-incidents` (Pull Request #19). La rama `feature/migrations` se utilizó en dos momentos: el 2 de noviembre para las migraciones iniciales y el 11 de noviembre para los archivos de migración de la base de datos.

**Commits por rama**

| Repository | Branch | Commit Message | Committed on (Date) |
|---|---|---|:---:|
| flotix-platform | `main` | `chore: inital commit` | 2026-10-21 |
| flotix-platform | `main` | `feat(build): add dependencies on csproj file` | 2026-10-21 |
| flotix-platform | `feature/fleet` | `feat(fleet): add IVehicleRepository.cs` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): add file Vehicle.cs and VehicleAudit.cs` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): add directory commands` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): add directory Queries` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): add directory Value Objects` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): update file vehicle.cs, UpdateVehicleCommand.cs and CreateVehicleCommand.cs` | 2026-10-29 |
| flotix-platform | `feature/fleet` | `feat(fleet): add FleetContextFacade.cs of application` | 2026-10-30 |
| flotix-platform | `feature/fleet` | `feat(fleet): add CreateVehicleError.cs, DeleteVehicleError.cs and UpdateVehicleError.cs of Application` | 2026-10-30 |
| flotix-platform | `feature/fleet` | `feat(fleet): add VehicleCommandService.cs and VehicleQueryService.cs` | 2026-10-30 |
| flotix-platform | `feature/fleet` | `feat(fleet): add VehicleQueryService.cs and IVehicleCommandService.cs` | 2026-10-30 |
| flotix-platform | `feature/fleet` | `feat(fleet): add ModelBuilderExtensions.cs and VehicleRepository.cs` | 2026-10-31 |
| flotix-platform | `feature/fleet` | `feat(fleet): aggregate interfaces, rest and ACL` | 2026-10-31 |
| flotix-platform | `feature/Shared` | `feat(shared): aggregate domain in Shared` | 2026-10-31 |
| flotix-platform | `feature/Shared` | `feat(shared): aggregate Result.cs of Application` | 2026-11-02 |
| flotix-platform | `feature/Shared` | `feat(shared): aggregate layer infrastructure of shared` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Maintenance Request Status value object` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add commands Approve Budget, Complete Maintenance, Delete Maintenance Request, Request Diagnostic, Submit Maintenance Request, Update Repair Status` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add queries Request by Mechanic Id, Request By Vehicle Id, All Requests, Request by Id` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add aggregate Maintenance Request and Maintenance Request Audit` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Model Builder Extensions` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Maintenance Request Repository` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Errors` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Request Command Service` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Request Query Service` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Comand and Query services` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Maintance Context Facade` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add IMaintenanceContextFacade` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add transforms` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add resources` | 2026-11-02 |
| flotix-platform | `feature/maintenance-management` | `feat(maintenance-management): add Request controller` | 2026-11-02 |
| flotix-platform | `feature/fuel` | `feat(fuel): add domain of bounded context fuel` | 2026-11-02 |
| flotix-platform | `feature/fuel` | `feat(fuel): add application of bounded context fuel` | 2026-11-02 |
| flotix-platform | `feature/fuel` | `feat(fuel): add infrastructure of bounded context fuel` | 2026-11-02 |
| flotix-platform | `feature/fuel` | `feat(fuel): add Interfaces of bounded context fuel` | 2026-11-02 |
| flotix-platform | `feature/docs` | `feat(docs): aggregate adrs.md` | 2026-11-02 |
| flotix-platform | `feature/docs` | `feat(docs): aggregate README.md` | 2026-11-02 |
| flotix-platform | `feature/docs` | `feat(docs): aggregate db.json` | 2026-11-02 |
| flotix-platform | `feature/docs` | `docs(docs): aggregate class-diagram.puml, fake-api.md and user stories.md(TS)` | 2026-11-02 |
| flotix-platform | `feature/incidents` | `feat(Incidents): add domain of bounded contexts Incidents` | 2026-11-02 |
| flotix-platform | `feature/incidents` | `feat(Incidents): add applications of bounded contexts Incidents` | 2026-11-02 |
| flotix-platform | `feature/incidents` | `feat(Incidents): add infrastructure of bounded contexts Incidents` | 2026-11-02 |
| flotix-platform | `feature/incidents` | `feat(Incidents): add interfaces of bounded contexts Incidents` | 2026-11-02 |
| flotix-platform | `feature/migrations` | `feat(migrations): aggregate migrations` | 2026-11-02 |
| flotix-platform | `feature/migrations` | `feat(migrations): add InitialCreate migration file` | 2026-11-11 |
| flotix-platform | `feature/migrations` | `feat(migrations): add InitialCreate.Designer migration file` | 2026-11-11 |
| flotix-platform | `feature/migrations` | `feat(migrations): add AppDbContextModeSnapshot migration file` | 2026-11-11 |
| flotix-platform | `feature/changelog-and-license` | `feat(changelog-and-license):  aggregate changelog.md and LICENSE.md` | 2026-11-02 |
| flotix-platform | `feature/notifications` | `feat(notifications): aggregate domain` | 2026-11-03 |
| flotix-platform | `feature/notifications` | `feat(notifications): aggregate application in bounded context notifications` | 2026-11-03 |
| flotix-platform | `feature/notifications` | `feat(notifications): aggregate infrastructure in bounded context notifications` | 2026-11-03 |
| flotix-platform | `feature/notifications` | `feat(notifications): aggregate interfaces in bounded context notifications` | 2026-11-03 |
| flotix-platform | `feature/resources` | `feat(resources): aggregate file resources .cs and .resx` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Order Status value object` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add commands` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add queries` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add IoT Order Aggregate` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add IoT Order Audit Aggregate` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add IoT Order Repository` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Command and Query serivices` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Command and Query service contracts` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Create and Update IoT Order Error` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Model Builder Extensions` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add IoT Order Repository` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add assemblers` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add Create Ior Order, IoT Order and Update IoT Order resources` | 2026-11-03 |
| flotix-platform | `feature/commerce` | `feat(commerce): add IoT Orders api REST interface` | 2026-11-03 |
| flotix-platform | `develop` | `feat(develop): aggregate to develop fleet` | 2026-11-03 |
| flotix-platform | `feature/analytics` | `feat(analytics): aggregate domaiin in bounded context analytics` | 2026-11-03 |
| flotix-platform | `feature/analytics` | `feat(analytics): aggregate application in bounded context analytics` | 2026-11-03 |
| flotix-platform | `feature/analytics` | `feat(analytics): aggregate infrastructure in bounded context analytics` | 2026-11-03 |
| flotix-platform | `feature/analytics` | `feat(analytics): aggregate interfaces in bounded context analytics` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): aggregate domain in bounded context monitoring` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): aggregate application in bounded context monitoring` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(database): organize tables in a schema per bounded context with foreign keys` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): list the telemetry of a device from the most recent reading` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): add the IoT Telemetry Processor with a channel queue and a SignalR location notifier` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): add the IoT Telemetry Processor with a channel queue and a SignalR location notifier` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): add the IoT Telemetry Processor with a channel queue and a SignalR location notifier` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): add the interface layer for the monitoring bounded context` | 2026-11-03 |
| flotix-platform | `feature/monitoring` | `feat(monitoring): update file API to Api extensions` | 2026-11-04 |
| flotix-platform | `feature/update-share` | `feat(update-share): update file API to Api extensions` | 2026-11-04 |
| flotix-platform | `feature/path-fix` | `feat(path-fix): change Commerce boundend context namespaces` | 2026-11-04 |
| flotix-platform | `feature/path-fix` | `feat(path-fix): change Maintenance boundend context namespaces` | 2026-11-04 |
| flotix-platform | `feature/update-fuel` | `feat(update-fuel): update FuelContextFacade and IFuelContextFacade` | 2026-11-04 |
| flotix-platform | `feature/update-incidents` | `feat(update-incidents): update IncidentRepository` | 2026-11-04 |
| flotix-platform | `feature/update-fleet` | `feat(update-fleet): update file API to Api extensions` | 2026-11-04 |
| flotix-platform | `revert-18-feature/update-incidents` | `Revert "Feature/update incidents"` | 2026-11-04 |
| flotix-platform | `feature/update-notifications` | `feat(update-notifications): update file API to Api extensions` | 2026-11-04 |
| flotix-platform | `feature/update-analytics` | `feat(update-analytics): update IReportQueryService, ReportCommandService and ReportsController` | 2026-11-04 |
| flotix-platform | `feature/editing-errors` | `feat(editing-errors): Error editing with extensions` | 2026-11-04 |
| flotix-platform | `feature/conexion-db` | `feat(conexion-db): conexion database` | 2026-11-04 |
| flotix-platform | `feature/general-improvements` | `docs: add CONTRBUTING.md` | 2026-11-11 |

#### 5.2.3.5. Execution Evidence for Sprint Review

En el Sprint 3 se logró poner en funcionamiento el API Application de Flotix y verificar sus reglas de negocio principales: validación de datos de vehículos y recargas, asignación de conductores, cálculo de rendimiento en km/L, marcado de consumo anómalo bajo el 70% del promedio histórico, transiciones válidas e inválidas de las solicitudes de mantenimiento y de las incidencias, sincronización del estado del vehículo con el mantenimiento, descarte de paquetes de telemetría corruptos y generación de reportes y del panel general. La Web Application consume el API en los módulos integrados.

**Video de demostración de navegación (Web Application):** https://gly.lat/r/N0xWXS

**Screenshots**

> ![Web Application: dashboard](../assets/images/s3-webapp-dashboard.png)
> *Web Application: dashboard*


> ![Web Application: API Scalar](../assets/images/s3-webapp-scalar.png)
> *Web Application: En Scalar*

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

En este Sprint se documentaron con OpenAPI, mediante Scalar, los endpoints del API Application incluidos en el alcance. La documentación, redactada en inglés como idioma por defecto, agrupa los endpoints por bounded context e incluye parámetros, cuerpos de request, códigos de respuesta y ejemplos con datos de muestra.

**Repositorio de Web Services:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-platform

**Documentación Scalar desplegada:** https://flotix-platform-production.up.railway.app/scalar

Todas las rutas parten de `{baseUrl}/api/v1`.

| Endpoint | Verbo | Sintaxis de llamada | Parámetros | Response |
|---|:---:|---|---|---|
| `/vehicles` (TS01) | POST | `POST /api/v1/vehicles` | Body: `plate`, `type`, `mileage`, `status`, `driverId` (opcional) | 201 con el vehículo creado. 400 con el detalle del error si los datos están incompletos |
| `/vehicles` (TS01) | GET | `GET /api/v1/vehicles` | Ninguno | 200 con la lista de vehículos, su estado y kilometraje |
| `/vehicles/{id}` (TS05) | PUT | `PUT /api/v1/vehicles/{id}` | Path: `id`. Body: `plate`, `type`, `mileage`, `status`, `driverId` | 200 con el vehículo actualizado. 400 si los datos son inválidos. 404 si no existe |
| `/vehicles/{id}` (TS05) | DELETE | `DELETE /api/v1/vehicles/{id}` | Path: `id` | 204 sin contenido. 404 si no existe |
| `/vehicles/{id}/driver` (TS06) | PUT | `PUT /api/v1/vehicles/{id}/driver` | Path: `id`. Body: `driverId` | 200 con la asignación y el conductor en estado "En ruta". 404 si el vehículo o el conductor no existen |
| `/vehicles/{id}/driver` (TS06) | DELETE | `DELETE /api/v1/vehicles/{id}/driver` | Path: `id` | 200 con el vehículo en conductor "Sin asignar" |
| `/fuel-records` (TS08) | POST | `POST /api/v1/fuel-records` | Body: `vehicleId`, `liters`, `totalCost`, `odometer`, `date` | 201 con la recarga creada. 400 si los datos son inválidos o el kilometraje es menor al de la última recarga. 404 si el vehículo no existe |
| `/vehicles/{vehicleId}/fuel-records` (TS09, TS10) | GET | `GET /api/v1/vehicles/{vehicleId}/fuel-records` | Path: `vehicleId` | 200 con las recargas de la más reciente a la más antigua, con `efficiencyKmPerLiter` (nulo en la primera recarga) e `isAnomalous` |
| `/maintenance-requests` (TS12) | POST | `POST /api/v1/maintenance-requests` | Body: `vehicleId`, `description`, `workshopId` (opcional) | 201 con la solicitud en estado "Pendiente". 404 si el vehículo o el taller no existen |
| `/maintenance-requests` (TS12) | GET | `GET /api/v1/maintenance-requests` | Ninguno | 200 con las solicitudes, su estado y presupuesto, junto con las abiertas, en reparación y completadas |
| `/maintenance-requests/{id}/diagnosis` (TS03) | PUT | `PUT /api/v1/maintenance-requests/{id}/diagnosis` | Path: `id`. Body: `diagnosis`, `estimatedCost` | 200 con la solicitud en estado "Presupuestado". 409 si la solicitud no está en "Pendiente" |
| `/maintenance-requests/{id}/approval` (TS03) | PATCH | `PATCH /api/v1/maintenance-requests/{id}/approval` | Path: `id`. Body: `decision` (`approved` o `rejected`) | 200 con la solicitud en "Aprobado" o "Rechazado". 409 si no está en "Presupuestado" |
| `/maintenance-requests/{id}/start` (TS03, TS13) | PATCH | `PATCH /api/v1/maintenance-requests/{id}/start` | Path: `id` | 200 con la solicitud en "En reparación" y el vehículo en "En mantenimiento". 409 si no está en "Aprobado" |
| `/maintenance-requests/{id}/completion` (TS03, TS13) | PATCH | `PATCH /api/v1/maintenance-requests/{id}/completion` | Path: `id` | 200 con la solicitud en "Completado" y el vehículo en "Disponible". 409 si la solicitud ya está cerrada o no está en reparación |
| `/maintenance-requests/{id}` (TS15) | DELETE | `DELETE /api/v1/maintenance-requests/{id}` | Path: `id` | 204 sin contenido. 404 si no existe |
| `/workshops` (TS14) | GET | `GET /api/v1/workshops?search={text}` | Query: `search` (opcional, nombre o ciudad) | 200 con los talleres que coinciden y su cantidad. Sin coincidencias, 200 con una lista vacía |
| `/incidents` (TS16) | POST | `POST /api/v1/incidents` | Body: `vehicleId`, `description` | 201 con la incidencia en estado "Abierto" y notificación para el Dueño. 400 si faltan datos. 404 si el vehículo no existe |
| `/incidents/{id}/review` (TS17) | PATCH | `PATCH /api/v1/incidents/{id}/review` | Path: `id` | 200 con la incidencia en "En revisión" |
| `/incidents/{id}/resolution` (TS17) | PATCH | `PATCH /api/v1/incidents/{id}/resolution` | Path: `id` | 200 con la incidencia en "Resuelto". 409 si no está en "En revisión" |
| `/incidents` (TS18) | GET | `GET /api/v1/incidents` | Ninguno | 200 con las incidencias y los totales por estado |
| `/incidents/{id}` (TS18) | DELETE | `DELETE /api/v1/incidents/{id}` | Path: `id` | 204 sin contenido. 404 si no existe |
| `/telemetry` (TS02) | POST | `POST /api/v1/telemetry` | Body: `deviceId`, `latitude`, `longitude`, `speed`, `timestamp` | 202 si el paquete es válido y se procesa. 400 si no cumple el esquema (se descarta y se registra en el log de errores) |
| `/telemetry/latest` (TS02) | GET | `GET /api/v1/telemetry/latest` | Ninguno | 200 con la última posición y velocidad de cada vehículo con dispositivo |
| `/reports/fuel` (TS04) | GET | `GET /api/v1/reports/fuel?from={date}&to={date}` | Query: `from`, `to` (YYYY-MM-DD) | 200 con el reporte de combustible. Si no hay registros, 200 con un mensaje informativo |
| `/reports/maintenance` (TS04) | GET | `GET /api/v1/reports/maintenance?from={date}&to={date}` | Query: `from`, `to` (YYYY-MM-DD) | 200 con el reporte de mantenimiento. Si no hay registros, 200 con un mensaje informativo |
| `/dashboard` (TS28) | GET | `GET /api/v1/dashboard` | Ninguno | 200 con vehículos disponibles y en mantenimiento, gasto de combustible, alertas abiertas, incidencias urgentes y mantenimientos pendientes |


**Capturas de la interacción con la documentación**

> ![Scalar: POST /vehicles con datos de muestra](../assets/images/s3-scalar-post-vehicles.png)
> *Scalar: ejecución de `POST /vehicles` con datos de muestra*

> ![Scalar: GET fuel-records con rendimiento](../assets/images/s3-scalar-get-fuel.png)
> *Scalar: respuesta de `GET /vehicles/{vehicleId}/fuel-records`*

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

En este Sprint se desplegó por primera vez el API Application junto con su base de datos PostgreSQL, y se actualizó el despliegue de la Web Application para que consuma el API.

**Infraestructura utilizada**

- Repositorio del backend: GitHub (`flotix-platform`).
- Plataforma de hosting del backend: Railway.
- Base de datos PostgreSQL: Neon Console.
- Web Application: Netlify.

1. **Creación de cuentas y recursos:** se creó la cuenta en el proveedor de nube y se aprovisionó el servicio del API y la instancia de PostgreSQL.
2. **Configuración del proyecto:** se definieron las variables de entorno (cadena de conexión y orígenes permitidos por CORS) y el comando de build del proyecto .NET. 
3. **Migraciones y datos semilla:** se aplicaron las migraciones de Entity Framework Core y se cargaron los datos semilla sobre la base de datos desplegada.
4. **Publicación automática:** cada push a la rama `main` dispara el build y la publicación del servicio.
5. **Web Application:** se configuró la URL del API en el build de producción y se volvió a publicar en Netlify.
6. **Verificación:** se comprobó el acceso a la documentación en Scalar y la respuesta de los endpoints desde el entorno desplegado.
> ![Servicio del API desplegado](../assets/images/s3-deploy-backend.png)
> *Servicio del backend desplegado*

> ![Base de datos PostgreSQL aprovisionada](../assets/images/s3-deploy-db.png)
> *Base de datos PostgreSQL aprovisionada*

**URL del Backend:** https://flotix-platform-production.up.railway.app

**URL de Scalar:** https://flotix-platform-production.up.railway.app/scalar

**URL de la Web Application:** https://flotix-app-web.netlify.app

#### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3, el equipo Developers Team distribuyó el trabajo por bounded context. Gonzalo Jaime Forcelledo lideró la plataforma (estructura del API, base de datos, despliegue y cliente HTTP compartido), Vehicle & Fleet Management y el dashboard; Mauricio Ramirez Rodriguez lideró Fuel Control y la creación y consulta de solicitudes de mantenimiento; Gustavo Olivares Lao lideró Real-Time Monitoring, Reporting & Analytics y las transiciones de estado del mantenimiento; y Joaquin Lechuga Aguilar lideró Incident Management y la sincronización del mantenimiento con el estado del vehículo, los talleres y la eliminación de solicitudes.

Siguiendo la retrospectiva del Sprint 2, el contrato de repositorio definido para el frontend se mantuvo como guía de los endpoints, lo que permitió reemplazar la capa local por el cliente HTTP módulo por módulo sin tocar las capas de aplicación ni de presentación. El trabajo se organizó con GitFlow, una rama `feature/<nombre>` por funcionalidad y Pull Requests revisados por al menos un integrante antes de cada merge a `develop`. Todos los integrantes participaron en los Web Services y en la Web Application.

| Team Member | Web Application | Web Services |
|---|---|---|
| Jaime Forcelledo, Gonzalo Alexander | Cliente HTTP compartido, Fleet y dashboard | Plataforma, OpenAPI, despliegue, vehículos y panel general |
| Ramirez Rodriguez, Mauricio | Fuel Control y solicitudes de mantenimiento | Combustible y creación y consulta de solicitudes |
| Olivares Lao, Gustavo | Tracking, Analytics y acciones de la Mecánica | Telemetría IoT, reportes y transiciones del mantenimiento |
| Lechuga Aguilar, Joaquin | Incidents, talleres y eliminación de solicitudes | Incidencias, sincronización del vehículo y talleres |

> ![Commits por integrante en flotix-api](../assets/images/s3-insights-platform.png)
> *GitHub Insights: contribuciones en `flotix-platform`*

> ![Commits por integrante en flotix-webapp](../assets/images/s3-insights-webapp.png)
> *GitHub Insights: contribuciones en `flotix-webapp`*


### 5.2.4. Sprint 4

En esta sección se registra y explica la planificación y el avance del Sprint 4 (último sprint del proyecto, correspondiente al Release Review TB2). A diferencia de los sprints previos, este sprint completa el noveno bounded context de la arquitectura (`Identity, Profiles & Security` — EP10) incorporando la integración con el servicio externo de terceros (**Google Login**), emite y valida tokens JWT por rol para eliminar la persistencia local de usuarios, cierra las historias técnicas pendientes en la integración real (`TS07`, `TS21–TS23`, `TS24` y actualización de `TS31`), incorpora las mejoras de usabilidad derivadas de las entrevistas de validación heurística (`5.3`) y publica la versión final de los productos digitales.

#### 5.2.4.1. Sprint Planning 4

| Campo | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|---|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint #** | Sprint 4                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Sprint Planning Background** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Date | 2026-11-24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Time | 17:55                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Location | Reunión virtual (Google Meet)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Prepared By | Jaime Forcelledo, Gonzalo Alexander                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Attendees (to planning meeting) | Jaime Forcelledo, Gonzalo Alexander · Lechuga Aguilar, Joaquin Andre · Olivares Lao, Gustavo Alonso · Munayco Apolaya, Maria Luisa   ·Jaramillo Mayta, Jhon Jordy                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Sprint 3 Review Summary | Durante el Sprint 3 se implementó, documentó en Scalar y desplegó en Railway + Neon PostgreSQL la primera versión del API Application (`flotix-platform`) cubriendo los ocho bounded contexts operativos (`Fleet`, `Fuel`, `Maintenance`, `Incidents`, `Monitoring` con SignalR, `Notifications`, `Commerce` y `Analytics`), y se integraron en `flotix-webapp` (desplegada en Netlify). Asimismo, se realizaron las entrevistas de validación (`5.3`), cuyos hallazgos heurísticos identificaron seis oportunidades concretas de mejora (tres de severidad 3 y tres de severidad 2). Quedó pendiente el bounded context `Identity, Profiles & Security` (autenticación real por rol) y el consumo de un servicio externo de terceros.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Sprint 3 Retrospective Summary | El equipo destacó como fortaleza la arquitectura modular por bounded contexts con OpenAPI (Scalar) y SignalR, que permitió desplegar los ocho módulos operativos de forma estable. Como oportunidades de mejora para el sprint final (TB2), se acordó: (1) incorporar Google Login como servicio externo junto con IAM/JWT para eliminar el último rezago en `localStorage`; (2) cerrar las historias técnicas aún no conectadas con datos reales de usuarios/notificaciones en tiempo real; (3) aplicar las mejoras detectadas en las entrevistas de validación; y (4) mantener coherencia entre la matriz LACX, el Sprint Backlog, las rutas reales de Scalar y los commits de GitHub.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Sprint Goal & User Stories** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Sprint 4 Goal | Our focus is on providing fleet owners, drivers, and mechanic workshops with secure one-click Google sign-in and role-based access to the complete Flotix experience—incorporating real driver and affiliated-workshop directories, real-time external browser notifications for speed and anomalous-fuel alerts, IoT catalog availability, validated usability refinements (budget-approval confirmation, direct driver assignment, clear approval status labels, and vehicle technical details in maintenance requests), final product and team videos on the Landing Page, and complete self-service OpenAPI capabilities for developers. We believe it delivers frictionless secure onboarding, error-proof maintenance approvals, proactive alert awareness outside the dashboard, and full role-isolated operational control to fleet owners, drivers, and affiliated mechanic workshops, while giving frontend developers autonomous access to every authenticated endpoint. This will be confirmed when users of all three roles sign in with their Google account, complete their role profile, and operate 100% of their workflows against persisted data without local demo profiles; owners receive browser notifications for critical alerts and confirm maintenance budgets via an explicit summary dialog before approval; visitors watch the final videos and see mobile compatibility on the Landing Page; and developers test all new authentication and directory endpoints in Scalar without backend team intervention. |
| User Stories incluidas en el Sprint | **Nuevas (`EP10` — Google Login & IAM):** US55: Iniciar sesión con Google (3) · US56: Configurar rol y perfil de usuario (3) · TS32: Implementar autenticación con Google y emisión de JWT vía API (5) · TS33: Implementar autorización por roles y consulta de usuarios vía API (3)<br>**Pendientes reales / cierre API:** TS07: Implementar consulta y búsqueda de conductores vía API (2) · TS21: Implementar generación de alertas de exceso de velocidad (3) · TS22: Implementar consulta de alertas y notificaciones (2) · TS23: Implementar marcado de notificaciones como leídas (1) · TS24: Implementar catálogo de dispositivos IoT vía API (2) · TS31: Documentar el RESTful API con OpenAPI — actualización Escenario 2 (2)<br>**Refinamientos por Validación Heurística (5.3) y cierre TB2:** US05 (asignación desde Conductores — P#3) · US13 (datos técnicos del vehículo en solicitud — P#6) · US15 (confirmación antes de aprobar/rechazar y etiqueta "Presupuesto por aprobar" — P#2 y P#4) · US30 / US32 (notificaciones fuera del dashboard — P#1) · US49 y US51 (versiones finales de videos en Landing Page).                                                                                                                                                                                                                                                                                                                                                                                                         |
| Sprint 4 Velocity | 26 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Sum of Story Points | 26 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

#### 5.2.4.2. Aspect Leaders and Collaborators

En esta sección se define la matriz de liderazgo y colaboración (LACX) del Sprint 4. Los aspectos se organizan según los bloques de cierre del último sprint: autenticación externa e IAM (`EP10`), directorios reales y catálogo en API (`TS07`, talleres reales, `TS24`), mejoras de usabilidad derivadas de validación y notificaciones en tiempo real (`P#1–P#4`, `P#6`, `TS21–TS23`), y calidad, documentación OpenAPI (Scalar), pruebas y despliegue final (`TS31`, `US49`, `US51`).

*L = Leader · C = Collaborator*

| Team Member (Last Name, First Name) | GitHub Username | IAM & Google Login (EP10) | Conductores, Talleres y Catálogo API | Mejoras UX de Validación y Notificaciones | Calidad, Pruebas, OpenAPI y Release Final |
|---|---|:-------------------------:|:------------------------------------:|:-----------------------------------------:|:-----------------------------------------:|
| Jaime Forcelledo, Gonzalo Alexander | gonzalojaimeforcelledo |             C             |                  C                   |                     C                     |                     L                     |
| Jaramillo Mayta, Jhon Jordy | Marklnz1 |             C             |                  C                   |                     L                     |                     C                     |
| Lechuga Aguilar, Joaquin Andre | joaquin-aguilar |             C             |                  L                   |                     C                     |                     C                     |
| Munayco Apolaya, Maria Luisa | malumunayco |             C             |                  C                   |                     C                     |                     C                     |
| Olivares Lao, Gustavo Alonso | GeGuMaGu25 |             L             |                  C                   |                     C                     |                     C                     |
#### 5.2.4.3. Sprint Backlog 4

El Sprint 4 tiene como objetivo cerrar el ciclo de vida del producto integrando Google Login como servicio externo junto con los bounded contexts `Iam` y `Profiles` (`EP10`), eliminando la dependencia residual de `localStorage` en usuarios y sesiones, aislando los datos operativos por propietario autenticado (`ownerId`), incorporando el monitoreo GPS sobre mapa interactivo y las mejoras de usabilidad obtenidas en las entrevistas de validación (`5.3`), y desplegando la versión final en la nube. La gestión de tareas se realiza en Trello con las columnas To-do / In-Process / To-Review / Done.

**URL del Board:** https://trello.com/invite/b/6b05eb0c697409d9e9cf81d3/ATTI2efdae52b0d148a5549638a060e4009aA093B97E/developer-team-sprint-backlog-4

> ![Tablero Trello del Sprint 4: tareas en To do](../assets/images/sprint_4.png)
> *Tablero Trello del Sprint 4: tareas en To do*

> ![Tablero Trello del Sprint 4: tareas en In Process](../assets/images/sprint_4_1.png)
> *Tablero Trello del Sprint 4: tareas en In Process*

> ![Tablero Trello del Sprint 4: tareas en Done](../assets/images/sprint_4_2.png)
> *Tablero Trello del Sprint 4: tareas en Done*

**Sprint #:** Sprint 4

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|:---:|---|:---:|
| TS32 | Implementar autenticación con Google y emisión de JWT vía API | TASK01 | Bounded Contexts IAM y Profiles en PostgreSQL | Creación de los bounded contexts `Iam` y `Profiles` en `flotix-platform`, incluyendo agregados auditables `User` y `Profile`, roles Owner, Driver y Mechanic, planes de suscripción y migraciones mediante EF Core en PostgreSQL. | 6 | Gustavo Alonso Olivares Lao | Done |
| TS32 | Implementar autenticación con Google y emisión de JWT vía API | TASK02 | Validación de Google ID Token y emisión de JWT | Implementación de los endpoints `POST /api/v1/tokens` y `POST /api/v1/tokens/google`, verificación OpenID Connect del token de Google y emisión de JWT con vinculación de cuenta y `ownerId`. | 6 | Gustavo Alonso Olivares Lao | Done |
| TS33 | Implementar autorización por roles y consulta de usuarios vía API | TASK03 | Middleware de autorización y consulta de cuentas y perfiles | Configuración del middleware Bearer JWT, atributos `[Authorize]` / `[AllowAnonymous]` y exposición de los endpoints `GET /api/v1/users` y `GET /api/v1/profiles` para resolver usuarios y perfiles por rol. | 5 | Gustavo Alonso Olivares Lao | Done |
| US55 | Iniciar sesión con Google | TASK04 | Integración de Google Sign-In en el frontend | Integración de Google Identity Services en `flotix-webapp` (`google-auth.service.js`), vistas `/login` y `/register` con selección de rol/plan e interceptor `Authorization: Bearer` en `http-client.js`. | 5 | Maria Luisa Munayco Apolaya | Done |
| US56 | Configurar rol y perfil de usuario | TASK05 | Flujo de primer acceso, roles, aislamiento por dueño y cierre de sesión | Integración de `register.vue` y `session.store.js` con el API de IAM y Profiles, validación de campos por rol, aislamiento de flota por `ownerId`, guards de rutas privadas y eliminación del selector demo de roles. | 5 | Jhon Jordy Jaramillo Mayta | Done |
| TS07 | Implementar consulta y búsqueda de conductores vía API | TASK06 | Poblado automático de flota e historial operativo por cuenta | Incorporación de funciones PL/pgSQL y `IDemoDataSeeder` para aprovisionar conductores, vehículos y 90 días de historial operativo al registrar nuevas cuentas en la base de datos. | 4 | Joaquin Andre Lechuga Aguilar | Done |
| TS24 | Implementar catálogo de dispositivos IoT vía API | TASK07 | Checkout de hardware IoT y vinculación de dispositivos | Incorporación del diálogo de compra de hardware en `iot-commerce`, integración con `/api/v1/iot-orders` y aprovisionamiento de dispositivos vinculables en el módulo de monitoreo. | 3 | Joaquin Andre Lechuga Aguilar | Done |
| TS21 / TS22 / TS23 | Alertas y notificaciones en tiempo real | TASK08 | Mapa interactivo Leaflet y telemetría SignalR en tiempo real | Reemplazo del radar estático por mapa interactivo Leaflet con rutas viales de Lima, gestión del estado SignalR (`/hubs/monitoring` y `/hubs/notifications`) y alertas en tiempo real. | 5 | Jhon Jordy Jaramillo Mayta | Done |
| US15 | Aprobar o rechazar presupuesto | TASK09 | Confirmación de cotización y estado del presupuesto | Incorporación de confirmación explícita para aprobar o rechazar presupuestos mostrando vehículo y monto estimado, junto con textos claros de estado pendientes de aprobación. | 3 | Jhon Jordy Jaramillo Mayta | Done |
| US05 | Asignar conductor a vehículo | TASK10 | Refinamiento de formularios por rol y recuperación de acceso | Incorporación de validaciones específicas de licencia y plan de suscripción en el registro, modales legales bilingües y pantalla de recuperación de contraseña. | 3 | Maria Luisa Munayco Apolaya | Done |
| US13 | Enviar solicitud de mantenimiento | TASK11 | Enlaces directos de planes entre Landing Page y registro | Conexión de las tarjetas de planes (`Starter`, `Growth`, `Fleet`) del Landing Page con `/register?plan=` en la Web Application para precargar la suscripción del propietario. | 3 | Gonzalo Alexander Jaime Forcelledo | Done |
| TS31 | Documentar el RESTful API con OpenAPI | TASK12 | Actualización de OpenAPI / Scalar | Registro y documentación en inglés de los nuevos endpoints de `Iam` (`Tokens` y `Users`) y `Profiles` en Scalar, incluyendo esquemas de solicitud, códigos HTTP y respuestas tipadas. | 3 | Gonzalo Alexander Jaime Forcelledo | Done |
| US49 / US51 | Videos finales y visibilidad móvil en Landing Page | TASK13 | Actualización final de `flotix-website` | Actualización de la sección del equipo con los seis integrantes, incrustación del reproductor del video *About the Product* y redirección de los llamados a la acción hacia AWS Amplify. | 3 | Maria Luisa Munayco Apolaya | Done |
| General | Constraint técnico de calidad y auditoría | TASK14 | Entidades auditables, Dockerización y depuración de repositorios | Incorporación de auditoría en los nueve bounded contexts, ajuste de `Dockerfile` y `docker-compose`, y eliminación de archivos residuales y configuraciones locales en frontend y backend. | 5 | Gonzalo Alexander Jaime Forcelledo | Done |
| General | Constraint técnico de despliegue TB2 | TASK15 | Despliegue final en la nube y configuración OAuth | Publicación del frontend en AWS Amplify, configuración de contenedor Docker para Amazon ECS, variables de entorno (`DATABASE_URL`, `TOKEN_SECRET`, `GOOGLE_CLIENT_ID`) y verificación con GitHub Pages. | 3 | Gonzalo Alexander Jaime Forcelledo | Done |

#### 5.2.4.4. Development Evidence for Sprint Review

En este Sprint se completó la versión final del ecosistema Flotix en sus tres repositorios de producto (`flotix-platform`, `flotix-webapp` y `flotix-website`). En el backend (`flotix-platform`, ASP.NET Core sobre .NET 10 y PostgreSQL) se implementaron los bounded contexts `Iam` (hash BCrypt, emisión y validación de JWT Bearer, verificación OpenID Connect de Google ID Tokens) y `Profiles` (perfiles por rol Owner, Driver y Mechanic con planes de suscripción), se estandarizaron las entidades auditables en todos los módulos y se incorporaron funciones PL/pgSQL para aprovisionar tres meses de historial operativo por cuenta. En el frontend (`flotix-webapp`, Vue 3 + PrimeVue + Pinia) se reemplazó el acceso simulado por autenticación real contra el API y Google Identity Services, se aislaron los recursos por `ownerId`, y se incorporaron el mapa interactivo Leaflet con telemetría SignalR y el flujo de compra en la tienda IoT. En `flotix-website` se actualizó el carrusel del equipo, se incrustó el video *About the Product* y se conectaron los planes de suscripción con el despliegue en AWS Amplify. Siguiendo GitFlow y Conventional Commits, entre el 24 y el 28 de noviembre de 2026 se registraron **202 commits de trabajo** y **46 Pull Requests** integrados en los tres repositorios.

**Repositorios:**
- **Web Services:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-platform
- **Web Application:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-webapp
- **Landing Page:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-website

**Ramas creadas**

| Branch | Responsable | Fecha del primer commit | Fecha de integración | Pull Request | Commits |
|---|---|:---:|:---:|:---:|:---:|
| `flotix-platform: feature/update-shared` | Gonzalo Jaime Forcelledo | 2026-11-24 | 2026-11-25 | #32 | 4 |
| `flotix-platform: feature/iam` | Gustavo Olivares Lao, Joaquín Lechuga Aguilar | 2026-11-25 | 2026-11-25 | merge directo, #31 | 22 |
| `flotix-platform: feature/profiles` | Jhon Jaramillo Mayta, Maria Luisa Munayco | 2026-11-25 | 2026-11-25, 2026-11-26 | #33, #35 | 27 |
| `flotix-platform: feat-integration` | Joaquín Lechuga Aguilar | 2026-11-25 | 2026-11-25 | #34 | 17 |
| `flotix-platform: feature/seed-demo-data-on-sign-up` | Gonzalo Jaime Forcelledo | 2026-11-26 | 2026-11-26 | #36 | 1 |
| `flotix-platform: feature/update-file` | Gonzalo Jaime Forcelledo | 2026-11-26 | 2026-11-26 | #37, #38 | 2 |
| `flotix-platform: feature/registration-plan-links` | Gonzalo Jaime Forcelledo | 2026-11-26 | 2026-11-26 | #39 | 1 |
| `flotix-platform: feature/update-file-all` | Gonzalo Jaime Forcelledo | 2026-11-26 | 2026-11-26 | #41, #43, #45, #47, #49, #51 | 6 |
| `flotix-platform: feature/seed-demo-data-history` | Gustavo Olivares Lao | 2026-11-27 | 2026-11-27 | #53 | 8 |
| `flotix-platform: feat/google-sign-in` | Joaquín Lechuga Aguilar | 2026-11-28 | 2026-11-28 | #55 | 8 |
| `flotix-webapp: feature/sign-in` | Maria Luisa Munayco Apolaya | 2026-11-25 | 2026-11-26, 2026-11-27 | #32, #35 | 87 |
| `flotix-webapp: feature/registration-plan-links` | Gonzalo Jaime Forcelledo | 2026-11-26 | 2026-11-26 | #33 | 2 |
| `flotix-webapp: feature/iot-commerce-and-tracking` | Jhon Jaramillo Mayta | 2026-11-27 | 2026-11-27 | #36 | 7 |
| `flotix-webapp: feat/google-sign-in` | Joaquín Lechuga Aguilar | 2026-11-28 | 2026-11-28 | #38 | 4 |
| `flotix-website: feature/update-section` | Gonzalo Jaime Forcelledo | 2026-11-25 | 2026-11-25 al 2026-11-27 | #28, #30, #32, #34 | 4 |
| `flotix-website: feature/free-workshop-registration` | Maria Luisa Munayco Apolaya | 2026-11-27 | 2026-11-27, 2026-11-28 | #36, #38 | 2 |

**Commits por repositorio**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---:|---|---|:---:|
| flotix-platform | `feature/update-shared` | `2722f9c` | `feat(update-shared): update file extensions \|\|` | Actualiza extensiones compartidas de configuración del API. | 2026-11-24 |
| flotix-platform | `feature/update-shared` | `5b66f46` | `feat(update-shared): aggregate errors \|\|` | Agrega definiciones base de errores en el kernel compartido. | 2026-11-24 |
| flotix-platform | `feature/update-shared` | `d801992` | `feat(update-shared): aggregate common messages \|\|` | Incorpora recursos de mensajes comunes localizados. | 2026-11-24 |
| flotix-platform | `feature/update-shared` | `5d12375` | `feat(update-shared): update and add kebabcase and string extensions \|\|` | Añade conversión a kebab-case para rutas REST. | 2026-11-24 |
| flotix-platform | `feature/iam` | `73ac4c6` | `feat(iam): add UserId value object and base IamError model \|\|` | Define value object UserId y modelo base de error en IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `4140172` | `feat(iam): add localized domain error resources and definitions \|\|` | Agrega catálogo localizado de errores de dominio para IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `eae9aa0` | `feat(iam): add UserRegisteredEvent domain event \|\|` | Incorpora evento de dominio al registrar un usuario. | 2026-11-25 |
| flotix-platform | `feature/iam` | `b95a561` | `feat(iam): add SignIn and SignUp domain commands \|\|` | Define comandos de dominio SignIn y SignUp. | 2026-11-25 |
| flotix-platform | `feature/iam` | `4e23887` | `feat(iam): add user retrieval domain queries \|\|` | Agrega consultas de dominio para recuperación de usuarios. | 2026-11-25 |
| flotix-platform | `feature/iam` | `0eeb77a` | `feat(iam): add User and UserAudit domain aggregates \|\|` | Implementa agregados User y UserAudit en el dominio IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `c667ce8` | `feat(iam): add IUserRepository domain interface \|\|` | Define contrato de repositorio IUserRepository. | 2026-11-25 |
| flotix-platform | `feature/iam` | `6eebb34` | `feat(iam): add outbound service interfaces for hashing and tokens \|\|` | Declara interfaces de servicios externos de hash y tokens. | 2026-11-25 |
| flotix-platform | `feature/iam` | `539b7ca` | `feat(iam): add IUserCommandService and IUserQueryService interfaces \|\|` | Define interfaces de servicios de comandos y consultas IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `aa24c49` | `feat(iam): implement UserQueryService for user retrieval \|\|` | Implementa servicio de consultas de usuarios IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `00609b8` | `feat(iam): implement UserCommandService for sign-in and sign-up \|\|` | Implementa servicio de comandos para registro e inicio de sesión. | 2026-11-25 |
| flotix-platform | `feature/iam` | `2ac6517` | `feat(iam): add IamContextFacade for cross-context communication \|\|` | Expone fachada ACL IamContextFacade entre contextos. | 2026-11-25 |
| flotix-platform | `feature/iam` | `4e17870` | `feat(iam): add BCrypt Hasing Service and dependency BCrypt.Net-Next \|\|` | Integra servicio de hash BCrypt para contraseñas. | 2026-11-25 |
| flotix-platform | `feature/iam` | `a3045d2` | `feat(iam): add Token Settings and Service \|\|` | Implementa configuración y servicio emisor de tokens JWT. | 2026-11-25 |
| flotix-platform | `feature/iam` | `dcda919` | `feat(iam): add Request Authorization Middleawre \|\|` | Agrega middleware de autorización por token Bearer en solicitudes. | 2026-11-25 |
| flotix-platform | `feature/iam` | `e7378a0` | `feat(iam): add Authorize and Anonymous attributes \|\|` | Define atributos Authorize y AllowAnonymous personalizados. | 2026-11-25 |
| flotix-platform | `feature/iam` | `5c463bc` | `feat(iam): add Model Builder Extension for IAM bc \|\|` | Configura mapeo Entity Framework Core del esquema IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `65f5429` | `feat(iam): add dependencies Microsoft.IdentityModel.JsonWebTokens and Microsoft.AspNetCore.Authentication.JwtBearer \|\|` | Añade paquetes NuGet de autenticación JWT Bearer. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `da214f4` | `feat(profiles): add ModelBuilderExtensions for profiles persistence \|\|` | Configura mapeo de persistencia para el contexto Profiles. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `420c156` | `feat(profiles): add ProfileRepository implementation \|\|` | Implementa repositorio ProfileRepository con EF Core. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `8c432b0` | `feat(profiles): add IProfilesContextFacade interface \|\|` | Define interfaz ACL IProfilesContextFacade. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `5bb11fb` | `feat(profiles): add REST request and response resources \|\|` | Agrega recursos REST de solicitud y respuesta de perfiles. | 2026-11-25 |
| flotix-platform | `feature/iam` | `cdb08cb` | `feat(iam): add interface Context Facade anti corruption layer \|\|` | Incorpora capa anticorrupción en interfaces del contexto IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `75a5fa1` | `feat(iam): add intface resources \|\|` | Agrega recursos DTO para endpoints de autenticación y usuarios. | 2026-11-25 |
| flotix-platform | `feature/iam` | `2014cad` | `feat(iam): add interface assemblers \|\|` | Implementa ensambladores de recursos y comandos en IAM. | 2026-11-25 |
| flotix-platform | `feature/iam` | `38cb23c` | `feat(iam): add Tokens and Users rest controllers \|\|` | Expone controladores REST TokensController y UsersController. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `b37c855` | `feat(profiles): add REST assemblers and action result transforms \|\|` | Implementa ensambladores REST y manejo de resultados en Profiles. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `d694c53` | `feat(profiles): add ProfilesController REST endpoints \|\|` | Expone endpoints REST en ProfilesController documentados en OpenAPI. | 2026-11-25 |
| flotix-platform | `feat-integration` | `3dfd818` | `feat(integration): update .csproj added Cortex.Mediator and dotnenv.net \|\|` | Agrega dependencias Cortex.Mediator y carga de variables .env. | 2026-11-25 |
| flotix-platform | `feat-integration` | `708bb18` | `feat(integration): add Commerce auditable entities \|\|` | Incorpora auditoría automática en entidades de Commerce. | 2026-11-25 |
| flotix-platform | `feat-integration` | `defcdef` | `feat(integration): add Fleet auditable entities \|\|` | Incorpora auditoría automática en entidades de Fleet. | 2026-11-25 |
| flotix-platform | `feat-integration` | `5c07cf8` | `feat(integration): add Fuel auditable entities \|\|` | Incorpora auditoría automática en entidades de Fuel. | 2026-11-25 |
| flotix-platform | `feat-integration` | `44a0ffa` | `feat(integration): add Incidents auditable entities \|\|` | Incorpora auditoría automática en entidades de Incidents. | 2026-11-25 |
| flotix-platform | `feat-integration` | `4cb1f84` | `feat(integration): add Maintenance auditable entities \|\|` | Incorpora auditoría automática en entidades de Maintenance. | 2026-11-25 |
| flotix-platform | `feat-integration` | `0ee006e` | `feat(integration): add Monitoring auditable entities \|\|` | Incorpora auditoría automática en entidades de Monitoring. | 2026-11-25 |
| flotix-platform | `feat-integration` | `4240c81` | `feat(integration): add Notifications auditable entities \|\|` | Incorpora auditoría automática en entidades de Notifications. | 2026-11-25 |
| flotix-platform | `feat-integration` | `6c6da19` | `feat(integration): updated Iam auditable persistency \|\|` | Actualiza persistencia auditable del contexto IAM. | 2026-11-25 |
| flotix-platform | `feat-integration` | `24542fb` | `feat(integration): add Result pattern \|\|` | Unifica patrón Result en el kernel compartido. | 2026-11-25 |
| flotix-platform | `feat-integration` | `7a122a4` | `feat(integration): add find by id async method for auditable entities \|\|` | Añade búsqueda asíncrona por identificador en repositorio base. | 2026-11-25 |
| flotix-platform | `feat-integration` | `116a38a` | `feat(integration): delete mockup profiles on DbContext and changed with IAM implementation \|\|` | Reemplaza perfiles simulados en DbContext por entidades IAM reales. | 2026-11-25 |
| flotix-platform | `feat-integration` | `c595ed3` | `feat(integration): add facade for dependency injection and enviroment var consumption \|\|` | Centraliza registro de inyección de dependencias y variables de entorno. | 2026-11-25 |
| flotix-platform | `feat-integration` | `6d7aa8c` | `feat(integration): change program.cs dependency injection, env vars and iam implementation \|\|` | Integra servicios IAM, CORS y configuración en Program.cs. | 2026-11-25 |
| flotix-platform | `feat-integration` | `fd7a9ef` | `feat(integration): add Analytics auditable entities \|\|` | Incorpora auditoría automática en entidades de Analytics. | 2026-11-25 |
| flotix-platform | `feat-integration` | `fa0218f` | `feat(integration): update Migrations version \|\|` | Actualiza migraciones de base de datos con el esquema IAM. | 2026-11-25 |
| flotix-platform | `feat-integration` | `0a65ee1` | `feat(integration): add docker compose file \|\|` | Agrega archivo docker-compose para ejecución local con contenedores. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `81117ab` | `feat(profiles): add profiles context facade \|\|` | Implementa fachada ProfilesContextFacade en la capa de aplicación. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `a0ab193` | `feat(profiles): add iprofile command service \|\|` | Define interfaz IProfileCommandService para comandos de perfiles. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `c5bdf44` | `feat(profiles): add profile command service \|\|` | Implementa servicio de comandos para creación de perfiles y planes. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `6e5c4c9` | `feat(profiles): add profile created event handler \|\|` | Agrega manejador de evento de dominio al crear un perfil. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `1aaf360` | `feat(profiles): add user registered event handler \|\|` | Vincula evento de registro de usuario con el contexto Profiles. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `da92bed` | `feat(profiles): add profile query service \|\|` | Implementa servicio de consultas de perfiles por ID y correo. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `24b95b2` | `feat(profiles): add iprofile query service \|\|` | Define interfaz IProfileQueryService. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `101c6f5` | `feat(profiles): add profile \|\|` | Implementa agregado Profile con rol y datos de suscripción. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `d2ed2bf` | `feat(profiles): add profile audit \|\|` | Agrega entidad de auditoría ProfileAudit. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `01e8bda` | `feat(profiles): add create profile command \|\|` | Define comando CreateProfileCommand con validaciones. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `cf05848` | `feat(profiles): add profile errors \|\|` | Agrega catálogo de errores de validación de perfiles. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `8e5399f` | `feat(profiles): add profile created event \|\|` | Define evento de dominio ProfileCreatedEvent. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `f428f19` | `feat(profiles): add profiles error \|\|` | Define modelo tipado ProfileError. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `54f85c0` | `feat(profiles): add get all profiles query \|\|` | Agrega consulta GetAllProfilesQuery. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `72deb95` | `feat(profiles): add get profile by email query \|\|` | Agrega consulta GetProfileByEmailQuery. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `0bd9da0` | `feat(profiles): add get profile by id query \|\|` | Agrega consulta GetProfileByIdQuery. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `e98640b` | `feat(profiles): add email address \|\|` | Implementa value object EmailAddress con validación de formato. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `f5648b5` | `feat(profiles): add eprofile role \|\|` | Define enumeración EProfileRole para Owner, Driver y Mechanic. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `42db1ef` | `feat(profiles): add person name \|\|` | Implementa value object PersonName para nombres y apellidos. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `8a9ef33` | `feat(profiles): add profile id \|\|` | Implementa value object ProfileId. | 2026-11-25 |
| flotix-platform | `feature/profiles` | `d52ecd0` | `feat(profiles): add iprofile repository \|\|` | Define contrato de repositorio IProfileRepository. | 2026-11-25 |
| flotix-platform | `feature/seed-demo-data-on-sign-up` | `9107f78` | `feat(seed-demo-data-on-sign-up): add PL/pgSQL functions that generate a demo fleet per user \|\|` | Agrega funciones PL/pgSQL para generar flota inicial por cuenta. | 2026-11-26 |
| flotix-platform | `feature/update-file` | `04bc039` | `feat(update-file): delete files that do not belong in the folder \|\|` | Elimina archivos residuales fuera de la carpeta del proyecto API. | 2026-11-26 |
| flotix-platform | `feature/update-file` | `c4de135` | `feat(update-file): delete README.md \|\|` | Limpia archivo README duplicado en la raíz secundaria. | 2026-11-26 |
| flotix-platform | `feature/registration-plan-links` | `1390931` | `feat(registration-plan-links): file updates for user registration \|\|` | Actualiza recursos de registro con campos de plan y tarjeta. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `753755e` | `feat(update-file-all): update file errors \|\|` | Corrige referencias de recursos de error entre contextos. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `7e73d06` | `fix: remove duplicated sln and nested files, point Dockerfile to csproj \|\|` | Elimina solución duplicada y apunta el Dockerfile al csproj. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `ca1a249` | `fix: restore Program.cs and clean csproj \|\|` | Restaura Program.cs y depura referencias del archivo csproj. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `2a9ffb7` | `fix: profiles migration snapshot and ignore pending model warning \|\|` | Actualiza snapshot de migración de Profiles en EF Core. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `9732369` | `fix: register Profiles services in DI \|\|` | Registra repositorios y servicios de Profiles en el contenedor DI. | 2026-11-26 |
| flotix-platform | `feature/update-file-all` | `82acb4c` | `fix: add audit columns to profiles \|\|` | Agrega columnas de auditoría faltantes en la tabla de perfiles. | 2026-11-26 |
| flotix-platform | `feature/seed-demo-data-history` | `cfdc82a` | `feat(demo-data): add PL/pgSQL functions that generate 3 months of demo history` | Agrega funciones PL/pgSQL embebidas para poblar 90 días de historial demo por cuenta. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `574905a` | `feat(demo-data): add PL/pgSQL functions that generate 3 months of demo history` | Registra filas demo en public.demo_data_rows para limpieza aislada sin afectar datos reales. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `95420d8` | `feat(demo-data): add migration that installs the functions and seeds existing accounts` | Añade migración que instala funciones SQL y puebla cuentas existentes al iniciar. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `9766538` | `feat(demo-data): add demo data seeder service and settings` | Implementa servicio IDemoDataSeeder, opciones DemoData y derivación determinista de ownerId. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `b46ebf1` | `feat(iam): generate demo data for new accounts on sign-up` | Ejecuta generación automática de flota demo al registrar nuevas cuentas en IAM. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `8cfb142` | `feat(iam): expose ownerId in user and token resources` | Expone UUID ownerId en UserResource y AuthenticatedUserResource para filtrar recursos. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `97d75bf` | `chore(demo-data): update backfill and clear helper scripts \|\|` | Actualiza scripts auxiliares de carga y limpieza de datos de demostración. | 2026-11-27 |
| flotix-platform | `feature/seed-demo-data-history` | `dc6ccc8` | `docs: document demo data with 3 months of history \|\|` | Documenta la generación automática de historial de tres meses en README. | 2026-11-27 |
| flotix-platform | `feat/google-sign-in` | `0191377` | `feat(google-sign-in): add Sign In command and error handling \|\|` | Agrega comando inicial de inicio de sesión con Google y manejo de errores. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `4bfa708` | `feat(google-sign-in): add Sign In command and errors \|\|` | Refina comando SignInWithGoogleCommand y códigos de error asociados. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `53ecb34` | `feat(google-sign-in): add google origin tokens \|\|` | Incorpora verificador de ID Token de Google mediante OpenID Connect. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `3b0b901` | `feat(google-sign-in): add sign in controller and assemblys \|\|` | Expone endpoint POST /api/v1/tokens/google y ensambladores REST. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `1eba000` | `feat(google-sign-in): add sign in commands \|\|` | Integra flujo de vinculación o alta automática de usuario Google en IAM. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `1a98bc5` | `feat(google-sign-in): change Program.cs to get google client id \|\|` | Configura lectura de GOOGLE_CLIENT_ID desde variables de entorno en Program.cs. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `c8e92da` | `feat(google-sign-in): add auth google clientId in enviroments \|\|` | Agrega sección Authentication:Google:ClientId en archivos appsettings. | 2026-11-28 |
| flotix-platform | `feat/google-sign-in` | `0acb83d` | `feat(google-sign-in): add auth google error handlers \|\|` | Incorpora traducción de errores de autenticación con Google (400 y 503). | 2026-11-28 |
| flotix-webapp | `feature/sign-in` | `c2c2964` | `feat(auth): add local demo sign-in and registration \|\|` | Agrega flujo base de inicio de sesión y registro local. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6d5ee71` | `feat(auth): expose local auth actions in session store \|\|` | Expone acciones de autenticación en el store de sesión Pinia. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `478af7a` | `feat(auth): add bilingual sign-in copy \|\|` | Incorpora textos bilingües (EN/ES) para la vista de inicio de sesión. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `79ca7df` | `feat(auth): add Google demo account picker \|\|` | Agrega selector preliminar de cuenta Google para pruebas de interfaz. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `b4c642e` | `feat(auth): connect sign-in screen to demo session \|\|` | Conecta el formulario de inicio de sesión con el store de sesión. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `f9c1ee6` | `feat(auth): clarify local demo credentials \|\|` | Aclara mensajes informativos sobre credenciales de prueba. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `7d6c29d` | `feat(auth): add local registration and Google preview \|\|` | Incorpora vista de registro y flujo preliminar con Google. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `e2515f8` | `feat(auth): complete bilingual registration copy \|\|` | Completa traducciones bilingües del formulario de registro. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `cd4e1af` | `feat(auth): prefill email from Google demo flow \|\|` | Autocompleta correo electrónico al provenir del flujo de Google. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `0d1badf` | `feat(auth): route app entry through sign-in \|\|` | Redirige el ingreso principal de la aplicación hacia /login. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6abe458` | `fix(auth): load role translations in register form \|\|` | Corrige carga de traducciones de roles en el formulario de registro. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6a4d653` | `fix(auth): remove duplicate registration labels \|\|` | Elimina etiquetas duplicadas en los campos de registro. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6e834d3` | `docs(auth): clarify local preview authentication \|\|` | Documenta el modo de vista previa local de autenticación. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `35e8b69` | `docs(auth): describe preview session store \|\|` | Describe el comportamiento del store de sesión en modo vista previa. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `31287e1` | `docs(auth): clarify local profile storage \|\|` | Documenta el almacenamiento temporal de perfiles en desarrollo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `cedb00c` | `docs(auth): clarify demo session storage \|\|` | Aclara la persistencia de sesión en el entorno de demostración. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `24a845c` | `fix(auth): mark Google signup preview route \|\|` | Identifica la ruta de registro asociada al flujo preliminar de Google. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `9d05b13` | `fix(auth): skip password fields for Google preview \|\|` | Omite campos de contraseña cuando el registro proviene de Google. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `a8cd20a` | `feat(auth): add prototype brand lockup \|\|` | Agrega logotipo compuesto oficial para la cabecera de autenticación. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `817ede0` | `feat(auth): add prototype mobile brand mark \|\|` | Incorpora isotipo adaptable para dispositivos móviles en autenticación. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `c372e28` | `feat(auth): add prototype fleet hero image \|\|` | Añade imagen hero de flota en el panel lateral de autenticación. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `0fa0dd8` | `feat(auth): add shared prototype auth shell \|\|` | Implementa componente compartido auth-shell para login y registro. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `08b8460` | `feat(auth): match Google account picker prototype \|\|` | Alinea diseño del selector de cuenta Google con el prototipo Figma. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `7e07c71` | `feat(auth): match sign-in prototype layout \|\|` | Alinea maquetación de la vista /login con el prototipo UX/UI. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `ce49294` | `feat(auth): match sign-up prototype layout \|\|` | Alinea maquetación de la vista /register con el prototipo UX/UI. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `578c413` | `feat(auth): add prototype bilingual copy \|\|` | Actualiza textos bilingües conforme a la guía de estilo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `e0493fd` | `fix(auth): accept prototype demo credentials \|\|` | Valida credenciales de demostración alineadas con el prototipo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `aa7d687` | `fix(auth): escape email placeholders in translations \|\|` | Escapa marcadores de correo electrónico en cadenas de vue-i18n. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `b054ce5` | `feat(auth): add legal document modal \|\|` | Crea cuadro de diálogo modal para documentos legales. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `7ab746b` | `feat(auth): add bilingual legal document content \|\|` | Agrega contenido bilingüe de Términos y Política de Privacidad. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `c218453` | `feat(auth): open terms and privacy modals \|\|` | Conecta enlaces legales del formulario con sus cuadros modales. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `8f261f3` | `feat(auth): clear local session on sign-out \|\|` | Limpia el almacenamiento de sesión al cerrar sesión. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `78d6e89` | `feat(auth): add session sign-out action \|\|` | Agrega acción signOut en el store central de sesión. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `d735e5b` | `feat(auth): protect app routes after sign-out \|\|` | Protege rutas privadas mediante guard de navegación tras cerrar sesión. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `0d186bc` | `feat(auth): translate sign-out action \|\|` | Traduce la acción de cierre de sesión en inglés y español. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `338fa75` | `feat(auth): add sign-out control to sidebar \|\|` | Incorpora botón de cierre de sesión en la barra lateral. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `0f9a0f9` | `style(auth): polish sidebar sign-out control \|\|` | Ajusta estilos visuales del control de salida en el sidebar. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `84aa69d` | `refactor(auth): replace demo authentication with provider contract \|\|` | Reemplaza autenticación simulada por un contrato desacoplado de proveedor. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `448d034` | `fix(auth): remove demo credentials from sign-in view \|\|` | Retira credenciales fijas de demostración en la vista /login. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `ba0cb8f` | `refactor(auth): expose future profile provider actions \|\|` | Expone operaciones de consulta y creación de perfil en el contrato. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `ebea3cc` | `fix(auth): await provider authentication actions \|\|` | Maneja de forma asíncrona las respuestas del proveedor de identidad. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `5d924f2` | `refactor(auth): version provider session storage \|\|` | Versiona la clave de almacenamiento de sesión en el navegador. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `38c2391` | `fix(auth): remove demo identity flow from registration \|\|` | Elimina el flujo simulado de identidad en la vista de registro. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `ec65c92` | `fix(auth): explain unavailable authentication in both locales \|\|` | Muestra mensaje localizado cuando el servicio de autenticación no responde. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `00daa3c` | `refactor(auth): remove simulated Google account picker \|\|` | Retira el selector simulado de cuentas Google del código productivo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `888063f` | `fix(api): remove hardcoded local API host \|\|` | Elimina URL local fija en el cliente HTTP en favor de VITE_API_BASE_URL. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `443f261` | `feat(auth): allow configuring an identity provider \|\|` | Permite seleccionar el proveedor de identidad por configuración. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `1578124` | `style(auth): simplify session store comment \|\|` | Simplifica comentarios internos en session.store.js. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `de225eb` | `feat(auth): add local preview provider \|\|` | Implementa proveedor local de respaldo aislado para entorno dev. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6bd7911` | `feat(auth): gate local preview behind development config \|\|` | Restringe el proveedor de vista previa exclusivamente a desarrollo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `dfd7378` | `feat(auth): expose local preview session action \|\|` | Expone acción controlada de vista previa local en desarrollo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `cf12dcd` | `feat(auth): add local panel preview entry \|\|` | Agrega acceso opcional de vista previa cuando VITE_AUTH_PREVIEW está activo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `a42669a` | `feat(auth): localize preview mode guidance \|\|` | Traduce avisos del modo de desarrollo en ambos idiomas. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `24b6721` | `feat(platform): allow preview without API connection \|\|` | Permite previsualizar el panel en local sin requerir backend activo. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `b18c75d` | `docs(config): document local preview toggle \|\|` | Documenta la variable VITE_AUTH_PREVIEW para desarrollo local. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `265ff04` | `chore(config): ignore local preview cache \|\|` | Excluye archivos de caché local en .gitignore. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `8b8b7cd` | `chore: remove environment example file \|\|` | Retira archivo .env.example obsoleto del repositorio. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `6239525` | `chore: ignore environment example file \|\|` | Actualiza reglas de .gitignore para archivos de entorno. | 2026-11-25 |
| flotix-webapp | `feature/sign-in` | `d288502` | `feat(auth): configure API authentication provider \|\|` | Configura el proveedor HTTP real contra los endpoints del API. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `ae0cf60` | `feat(auth): add API authentication provider \|\|` | Implementa ApiAuthenticationProvider consumiendo /tokens, /users y /profiles. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `86950aa` | `feat(auth): pass remember session preference \|\|` | Soporta preferencia de recordar sesión al autenticar usuario. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `a21fc1a` | `feat(auth): wire login to API session \|\|` | Conecta la vista /login con la sesión autenticada del API. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `ab7f2d3` | `feat(auth): show signup fields by role \|\|` | Muestra campos dinámicos en registro según el rol elegido. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `74bbfa9` | `feat(auth): add profile lookup error message \|\|` | Agrega mensaje localizado cuando una cuenta no posee perfil asociado. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `f4d7b0b` | `feat(auth): attach session token to API requests \|\|` | Adjunta encabezado Authorization: Bearer <token> en http-client.js. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `a5f5c6b` | `feat(auth): support persistent and temporary sessions \|\|` | Distingue persistencia en localStorage o sessionStorage según preferencia. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `15683d2` | `feat(auth): require role-specific signup fields \|\|` | Valida campos obligatorios específicos de cada rol en el registro. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `6c9548f` | `feat(auth): add role signup examples and validation copy \|\|` | Añade ejemplos de formato y textos de ayuda por rol en registro. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `c2d5497` | `fix(auth): align driver license signup fields \|\|` | Alinea campos de número y vencimiento de licencia para conductores. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `3a8e47b` | `fix(auth): shorten driver license field label \|\|` | Ajusta etiqueta compacta en el campo de licencia de conducir. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `d1d0db4` | `feat(auth): fall back to local development accounts \|\|` | Gestiona respaldo controlado de cuentas en entorno local. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `2bae99a` | `feat(auth): persist local development credentials \|\|` | Sincroniza credenciales locales únicamente en modo desarrollo. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `2aa6fdf` | `feat(auth): explain local development sign-in \|\|` | Aclara textos de ayuda en inicio de sesión de desarrollo. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `df2f4cb` | `feat(auth): validate local registration passwords \|\|` | Valida longitud y confirmación de contraseña en el registro. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `adceea6` | `feat(auth): explain local account storage \|\|` | Documenta el alcance del almacenamiento de sesión en el cliente. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `b645d7b` | `style(content): clear localDevelopmentNotice text \|\|` | Limpia avisos de desarrollo de los textos visibles en producción. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `64eef28` | `feat(i18n): force default locale to English \|\|` | Establece inglés (en) como idioma por defecto de la aplicación. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `539e3e5` | `fix(login): remove local development notice \|\|` | Retira aviso de entorno local en la pantalla de inicio de sesión. | 2026-11-26 |
| flotix-webapp | `feature/sign-in` | `14bbb3c` | `fix(register): remove local development notice \|\|` | Retira aviso de entorno local en la pantalla de registro. | 2026-11-26 |
| flotix-webapp | `feature/registration-plan-links` | `69fc66e` | `feat(registration-plan-links): file updates for user registration \|\|` | Lee parámetro ?plan= en /register para precargar el plan elegido en Landing. | 2026-11-26 |
| flotix-webapp | `feature/registration-plan-links` | `1ef8aa7` | `feat(registration-plan-links): remove .env \|\|` | Elimina archivo .env versionado por seguridad. | 2026-11-26 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `950e403` | `feat(tracking): add road-snapped Lima routes telemetry simulator \|\|` | Implementa simulador de telemetría GPS sobre rutas viales reales de Lima. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `f6035bb` | `feat(tracking): manage SignalR status and telemetry loop in store \|\|` | Gestiona conexión SignalR y ciclo de telemetría en tiempo real en el store. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `a965766` | `feat(tracking): replace radar with Leaflet map and link-device modal \|\|` | Reemplaza radar estático por mapa interactivo Leaflet y modal de vinculación IoT. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `8db7b3c` | `feat(commerce): add hardware checkout dialog and store-level fulfillment \|\|` | Agrega diálogo de compra de hardware IoT y aprovisionamiento automático. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `19bab88` | `feat(auth): add optional password reset operations \|\|` | Incorpora operaciones de restablecimiento de contraseña en autenticación. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `f10276d` | `refactor(auth): remove unused role switching \|\|` | Elimina lógica residual de cambio manual de rol sin sesión. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `ea31028` | `feat(auth): link recovery and use theme-aware title color \|\|` | Enlaza recuperación de contraseña y adapta contraste del título al tema. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `044b765` | `feat(auth): support plan and free role registration \|\|` | Habilita registro con plan para Dueño y registro gratuito para Conductor/Mecánica. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `3eb05f4` | `fix(dashboard): remove view-as role switcher \|\|` | Elimina selector demo "ver como rol" de la cabecera del dashboard. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `df1a98f` | `feat(auth): add password recovery routes \|\|` | Registra rutas públicas para recuperación de contraseña en Vue Router. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `1bcf5b3` | `feat(i18n): add plan and recovery messages \|\|` | Agrega traducciones EN/ES para planes de suscripción y recuperación. | 2026-11-27 |
| flotix-webapp | `feature/sign-in` | `39c9743` | `feat(auth): add password recovery screen \|\|` | Implementa vista interactiva de recuperación de contraseña. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `fb7270f` | `feat(i18n): add en/es messages for IoT checkout and live tracking \|\|` | Agrega mensajes EN/ES para checkout IoT y monitoreo GPS en vivo. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `1b89c65` | `fix(auth): persist ownerId UUID and use it in business payloads \|\|` | Persiste UUID ownerId de la sesión y lo envía en las operaciones al API. | 2026-11-27 |
| flotix-webapp | `feature/iot-commerce-and-tracking` | `8d15ca8` | `fix(fleet): scope fleet and module data to authenticated owner \|\|` | Aísla vehículos y registros operativos según el ownerId autenticado. | 2026-11-27 |
| flotix-webapp | `feat/google-sign-in` | `5f79ff1` | `feat(google-sign-in): add views for google sign in \|\|` | Incorpora botón oficial Google Identity Services y paso de selección de rol/plan. | 2026-11-28 |
| flotix-webapp | `feat/google-sign-in` | `81f1f59` | `feat(google-sign-in): change user authentication for google case \|\|` | Extiende caso de uso de autenticación para soportar inicio con Google. | 2026-11-28 |
| flotix-webapp | `feat/google-sign-in` | `48441b0` | `feat(google-sign-in): add user auth service and handlers \|\|` | Implementa google-auth.service.js e integración con POST /api/v1/tokens/google. | 2026-11-28 |
| flotix-webapp | `feat/google-sign-in` | `130eed0` | `feat(google-sign-in): added localization for google sign in \|\|` | Añade textos localizados EN/ES para el flujo de acceso con Google. | 2026-11-28 |
| flotix-website | `feature/update-section` | `8d4707c` | `feat(update-section): update section of team \|\|` | Actualiza integrantes y tarjetas en la sección About the Team. | 2026-11-25 |
| flotix-website | `feature/update-section` | `04e36e8` | `feat(update-section): update style of section of team \|\|` | Refina estilos responsivos y carrusel de la sección del equipo. | 2026-11-25 |
| flotix-website | `feature/update-section` | `02fd04c` | `feat(update-section): plans and pricing links \|\|` | Conecta botones de planes y precios con /register?plan= en la Web App. | 2026-11-26 |
| flotix-website | `feature/update-section` | `e11fe45` | `feat(update-section): open plan links in new tab and move Mauricio to last in team carousel \|\|` | Abre enlaces de planes en nueva pestaña y reordena el carrusel del equipo. | 2026-11-27 |
| flotix-website | `feature/free-workshop-registration` | `990cb0b` | `feat(landing): embed About the Product video \|\|` | Incrusta el reproductor del video About the Product en el Landing Page. | 2026-11-27 |
| flotix-website | `feature/free-workshop-registration` | `95a19e9` | `fix(landing): point app links to Amplify \|\|` | Actualiza enlaces de acceso y registro hacia el despliegue en AWS Amplify. | 2026-11-28 |

#### 5.2.4.5. Execution Evidence for Sprint Review

En el Sprint 4 se consolidó la operación integral de extremo a extremo entre el Landing Page, la Web Application y el RESTful API. Los usuarios ahora se registran e inician sesión mediante credenciales propias o con su cuenta de Google (Google Identity Services), configuran su rol (`Owner`, `Driver` o `Mechanic`) y plan de suscripción al ingresar desde el Landing Page, y operan sobre una flota aislada por `ownerId` con datos persistidos en PostgreSQL. Asimismo, el módulo de monitoreo visualiza el desplazamiento en vivo sobre un mapa interactivo Leaflet alimentado por SignalR, la tienda IoT permite adquirir y vincular dispositivos desde un cuadro de diálogo de compra, y se eliminaron los selectores locales de demostración para garantizar el control de acceso real por rol.

**Video de Demostración de Navegación (Versión Final TB2):** Pendiente

**Screenshots de la Versión Final**

<!-- Insertar capturas de Google Login, selección de rol/plan, mapa Leaflet con SignalR, tienda IoT y vistas operativas finales -->

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

En este Sprint se amplió la especificación OpenAPI 3.1 expuesta mediante Scalar para documentar en inglés los nuevos bounded contexts `Iam` (*Available Authentication and Token endpoints* y *Available User endpoints*) y `Profiles` (*Available Profile Endpoints*). Cada endpoint incluye resumen descriptivo, validaciones de esquema mediante anotaciones de datos y tipado explícito de códigos de respuesta HTTP (`200`, `201`, `400`, `404`, `409` y `503`).

**Repositorio de Web Services:** https://github.com/upc-pre-202620-1asi0730-8150-DevsTeam/flotix-platform

**Documentación Scalar desplegada:** https://flotix-platform-production.up.railway.app/scalar <!-- Actualizar con la URL final de Amazon ECS una vez conectado -->

**Commits de documentación OpenAPI (Sprint 4):** `38cb23c`, `d694c53`, `dc6ccc8`, `3b0b901`

Todas las rutas parten de `{baseUrl}/api/v1`.

| Endpoint | Verbo | Sintaxis de llamada | Parámetros | Ejemplo y explicación del Response |
|---|:---:|---|---|---|
| `/tokens` (TS32) | POST | `POST /api/v1/tokens` | Body: `username` (email), `password` | `200 OK` con `{"id": 1, "username": "owner@flotix.pe", "token": "eyJ...", "ownerId": "8f14..."}`. `400` si las credenciales son inválidas. |
| `/tokens/google` (TS32) | POST | `POST /api/v1/tokens/google` | Body: `idToken` (credencial OIDC emitida por Google Identity Services) | `200 OK` con `{"id": 2, "username": "user@gmail.com", "token": "eyJ...", "ownerId": "3c91...", "email": "user@gmail.com", "firstName": "Ana", "lastName": "Soto"}`. `400` si el token es inválido; `503` si Google no está configurado. |
| `/users` (TS33) | POST | `POST /api/v1/users` | Body: `username` (email), `password` | `201 Created` con `{"id": 3, "username": "driver@flotix.pe", "ownerId": "9a20..."}` y generación inicial de datos demo. `400` por datos inválidos; `409` si el correo ya existe. |
| `/users/{id}` (TS33) | GET | `GET /api/v1/users/{id}` | Path: `id` (entero) | `200 OK` con el recurso `UserResource` (`id`, `username`, `ownerId`). `404` si el usuario no existe. |
| `/users` (TS33) | GET | `GET /api/v1/users` | Header: `Authorization: Bearer <token>` | `200 OK` con el arreglo de cuentas registradas en IAM (`[{"id": 1, "username": "...", "ownerId": "..."}]`). |
| `/profiles` (US56) | POST | `POST /api/v1/profiles` | Body: `firstName`, `lastName`, `email`, `role` (`Owner`, `Driver`, `Mechanic`), opcionales: `plan` (`Starter`, `Growth`, `Fleet`), `paymentCardLast4`, `paymentCardExpiry` | `201 Created` con `{"id": 1, "fullName": "Ana Soto", "email": "user@gmail.com", "role": "Owner", "plan": "Growth", "planPriceMonthly": 149.00}`. `400` si el formato es inválido; `409` si ya existe un perfil con ese correo. |
| `/profiles/{profileId}` (US56) | GET | `GET /api/v1/profiles/{profileId}` | Path: `profileId` (entero) | `200 OK` con el recurso `ProfileResource` correspondiente al identificador. `404` si no existe. |
| `/profiles` (TS07, US56) | GET | `GET /api/v1/profiles` | Ninguno | `200 OK` con el listado completo de perfiles registrados, su rol operativo y detalle de suscripción activa. |

**Capturas de la interacción con Scalar (Sprint 4)**

> ![Scalar sprint 4](../assets/images/scalar_sprint_4.png)
> *Scalar (Sprint 4)*

<!-- Reemplazar/ampliar captura de Scalar apuntando al despliegue final en AWS ECS con prueba de /api/v1/tokens/google -->

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

En este Sprint se migró el despliegue de la solución hacia infraestructura cloud en AWS para la entrega final (TB2), manteniendo el Landing Page en GitHub Pages e integrando la autenticación externa con Google Cloud Platform.

**Infraestructura utilizada**

- **Landing Page:** GitHub Pages (`flotix-website`).
- **Web Application (Frontend):** AWS Amplify Hosting (`flotix-webapp`).
- **Web Services (Backend):** contenedor Docker sobre Amazon ECS Express Mode (`flotix-platform`, puerto `8080`).
- **Base de datos relacional:** PostgreSQL en la nube con migraciones automáticas mediante Entity Framework Core.
- **Proveedor externo de identidad:** Google Cloud Console (OAuth 2.0 / Google Identity Services).

1. **Contenedorización del API:** se ajustó el `Dockerfile` multi-etapa con el SDK e imagen runtime de .NET 10 exponiendo el puerto HTTP `8080` y la ruta de verificación `/health/db`.
2. **Credenciales OAuth 2.0:** se configuró el cliente web en Google Cloud Console autorizando el dominio HTTPS publicado por AWS Amplify para la emisión de ID Tokens.
3. **Despliegue de Web Services en Amazon ECS:** se publicó la imagen Docker del backend en ECS Express Mode configurando las variables de entorno de conexión (`DATABASE_URL`), firma JWT (`TOKEN_SECRET`), cliente Google (`GOOGLE_CLIENT_ID`) y orígenes permitidos en CORS (`Cors__Origins__0`).
4. **Despliegue de Web Application en AWS Amplify:** se conectó la rama `main` de `flotix-webapp` en AWS Amplify Hosting definiendo `VITE_API_BASE_URL` y `VITE_GOOGLE_CLIENT_ID` en la fase de compilación de Vite (`npm ci && npm run build`, salida `dist`).
5. **Actualización del Landing Page:** se actualizaron los botones de acceso, registro y selección de planes en `flotix-website` para redirigir hacia el dominio productivo de AWS Amplify, publicándose automáticamente vía GitHub Pages.
6. **Verificación integral:** se comprobó la conectividad entre el Landing Page, la aplicación en AWS Amplify, los endpoints protegidos y públicos en Scalar y la persistencia en PostgreSQL.

- **URL Landing Page (GitHub Pages):** https://upc-pre-202620-1asi0730-8150-devsteam.github.io/flotix-website/
- **URL Web Application (AWS Amplify):** https://main.d2ugxmfadmfqab.amplifyapp.com
- **URL Backend API (Amazon ECS):** Pendiente de conexión final <!-- Reemplazar URL al finalizar el despliegue en ECS -->
- **URL Documentación Scalar:** Pendiente de conexión final <!-- Reemplazar URL /scalar de ECS -->

<!-- Insertar capturas del despliegue final en AWS Amplify, Amazon ECS, PostgreSQL y GitHub Pages -->

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, el equipo Developer Team incorporó a dos nuevos integrantes (Jhon Jordy Jaramillo Mayta y Maria Luisa Munayco Apolaya) y organizó el cierre técnico sobre los tres repositorios de producto aplicando estrictamente GitFlow (`feature/*` → `develop` → `main`) y revisiones mediante Pull Requests. Joaquín Lechuga Aguilar implementó la infraestructura JWT/BCrypt de IAM, las entidades auditables transversales y la integración de Google Sign-In en backend y frontend; Gustavo Olivares Lao desarrolló el dominio y servicios de aplicación de IAM junto con las funciones PL/pgSQL y migraciones de historial operativo de tres meses; Maria Luisa Munayco Apolaya desarrolló el dominio y aplicación de Profiles en el backend, construyó las vistas, validaciones por rol, modales legales y proveedor HTTP de autenticación en `flotix-webapp`, e integró el video y los enlaces de AWS Amplify en `flotix-website`; Jhon Jordy Jaramillo Mayta implementó la infraestructura y endpoints REST de Profiles, el mapa interactivo Leaflet con telemetría SignalR, el checkout de hardware IoT y el aislamiento de datos por `ownerId`; y Gonzalo Jaime Forcelledo actualizó el kernel compartido, vinculó los planes de suscripción entre el Landing Page y el registro, depuró el `Dockerfile` y las migraciones para producción, y coordinó la integración de los 46 Pull Requests hacia `develop` y `main`.

| Team Member | Landing Page (`flotix-website`) | Web Application (`flotix-webapp`) | Web Services (`flotix-platform`) |
|---|---|---|---|
| Jaime Forcelledo, Gonzalo Alexander | Actualización de sección del equipo, estilos y enlaces de planes (`4` commits) | Captura de plan en registro, limpieza de entorno y merges de PRs | Kernel compartido, `Dockerfile`, registro DI/auditoría de Profiles y semilla inicial (`14` commits) |
| Jaramillo Mayta, Jhon Jordy | — | Mapa Leaflet, telemetría SignalR, checkout IoT, i18n y filtro por `ownerId` (`7` commits) | Persistencia EF Core, repositorio, recursos REST y `ProfilesController` (`6` commits) |
| Lechuga Aguilar, Joaquin Andre | — | Botón, servicio OIDC, vistas y localización de Google Sign-In (`4` commits) | Infraestructura JWT/BCrypt, `Tokens`/`Users` REST, auditoría transversal y Google Sign-In (`35` commits) |
| Munayco Apolaya, Maria Luisa | Incrustación de video del producto y redirección a AWS Amplify (`2` commits) | Vistas de login/registro/recuperación, proveedor API, sesión JWT, guards y textos legales (`87` commits) | Dominio, comandos, consultas, eventos y fachada del contexto `Profiles` (`21` commits) |
| Olivares Lao, Gustavo Alonso | — | — | Dominio y servicios de `Iam`, funciones PL/pgSQL y sembrado de 90 días de historial (`20` commits) |
| Ramirez Rodriguez, Mauricio Joao | — | — | — |

> ![Commits por integrante en flotix-platform](../assets/images/s4-insights-platform.png)
> *GitHub Insights: contribuciones en `flotix-platform`*

> ![Commits por integrante en flotix-webapp](../assets/images/s4-insights-webapp.png)
> *GitHub Insights: contribuciones en `flotix-webapp`*

> ![Commits por integrante en flotix-website](../assets/images/s4-insights-website.png)
> *GitHub Insights: contribuciones en `flotix-website`*
