# Conclusiones

## Conclusiones y recomendaciones

### AV1 – Sprint 1

Para la primera entrega (AV1), el equipo Developer Team completó la definición inicial del problema, la propuesta de valor y el primer incremento de producto de Flotix, sentando las bases del ciclo de vida del proyecto conforme al proceso Lean UX.

Respecto al Problem Statement planteado en el Capítulo I, el análisis documental y competitivo confirma que la gestión de vehículos y flotas en el Perú sigue apoyada mayoritariamente en procesos manuales —hojas de cálculo, cuadernos, llamadas y mensajería instantánea—, tanto para el control de combustible y mantenimiento como para la coordinación entre dueños y talleres mecánicos.

Asimismo, dado que el alcance técnico de esta entrega se limitó a la primera versión del Landing Page, los criterios de éxito definidos en el proceso Lean UX —como la reducción del 20% en el gasto de combustible por unidad o la disminución del 30% en el tiempo de coordinación de un mantenimiento— aún no pueden contrastarse contra resultados reales de uso.

En cuanto al trabajo técnico realizado durante el Sprint 1, se logró implementar y desplegar exitosamente la primera versión del Landing Page de Flotix mediante GitHub Pages, cumpliendo las seis User Stories planificadas (US43–US48) y validando la viabilidad del flujo de trabajo GitFlow con Conventional Commits definido en el Capítulo V. Esto permite al equipo contar con una base técnica y de proceso ordenada para escalar el desarrollo en los siguientes sprints.

### TB1 – Sprint 2

Para la entrega TB1, el equipo corrigió y mejoró los artefactos presentados en AV1 a partir de la retroalimentación recibida. Se actualizaron los wireframes y mock-ups del Landing Page y de la Web Application. Además, se reorganizó la especificación de requisitos: las User Stories se agruparon en Epics alineadas con los bounded contexts de la solución, se reordenó el Product Backlog según el valor para el negocio y se elaboró el Impact Mapping para los tres segmentos objetivo (Dueño, Conductor y Mecánica).

El problema identificado en el Problem Statement se mantiene vigente. La primera versión de la Web Application concreta la estrategia propuesta, pues reúne en una sola plataforma el control de combustible, el ciclo completo de mantenimiento entre Dueño y Mecánica y el reporte de incidencias desde el Conductor.

En cuanto al trabajo técnico del Sprint 2, se publicó una nueva versión del Landing Page. Esta versión incorpora el cambio de idioma entre inglés y español, la sección del equipo, los espacios para los videos About the Product y About the Team, y los términos y condiciones en el footer. Asimismo, se implementó la primera versión de la Web Application con Vue 3, Vue Router y Pinia, organizada por bounded contexts siguiendo Domain-Driven Design, con capas de dominio, aplicación, infraestructura y presentación. Esta versión cubre gestión de flota y conductores, control de combustible con detección de consumo anómalo, gestión de mantenimiento con talleres afiliados, gestión de incidencias, monitoreo simulado en tiempo real, alertas y notificaciones, compra de dispositivos IoT, y reportes. La persistencia se resolvió de forma provisional en el almacenamiento local del navegador, a la espera del RESTful API previsto para el siguiente sprint.

Los Hypothesis Statements y los criterios de éxito definidos en el proceso Lean UX aún no pueden contrastarse con resultados reales, ya que la solución todavía no ha sido utilizada por usuarios de los segmentos objetivo. Esa comprobación se realizará mediante las entrevistas de validación programadas para AV2.

### AV2 – Sprint 3

Para la entrega AV2, el equipo Developer Team entregó la primera versión desplegada de los Web Services de Flotix y la integró con la Web Application, reemplazando en los módulos cubiertos la persistencia local del Sprint 2 por consumo del API.

Respecto al Problem Statement del Capítulo I, el problema se mantiene vigente. El API Application concreta la estrategia propuesta al centralizar en un backend único la gestión de vehículos, el registro y la detección de consumo anómalo de combustible, el ciclo de solicitudes de mantenimiento entre Dueño y Mecánica, el ciclo de vida de las incidencias, la ingesta de telemetría IoT y la generación de reportes. Las reglas de negocio definidas en los Capítulos I y III ya se verifican en el servidor: validación de datos de vehículos y recargas, rendimiento en km/L, marcado de consumo inferior al 70% del promedio histórico, transiciones válidas e inválidas de estado (respuesta 409), sincronización del estado del vehículo con el mantenimiento y descarte de paquetes de telemetría corruptos.

En cuanto al trabajo técnico del Sprint 3, se implementó el API en C# con ASP.NET Core sobre .NET 10, organizado por bounded contexts con capas de dominio, aplicación, infraestructura e interfaces, con PostgreSQL mediante Entity Framework Core y notificación de ubicación en tiempo real con SignalR. Los endpoints se documentaron con OpenAPI mediante Scalar, con parámetros, códigos de respuesta y ejemplos de request y response. El API se desplegó en Railway con su base de datos en Neon, y la Web Application se republicó en Netlify consumiendo el API. Se completaron además las historias pendientes del Landing Page (EP09): videos About the Product y About the Team, cambio de idioma y accesibilidad. El trabajo siguió GitFlow y Conventional Commits, con 28 Pull Requests integrados y 94 commits de trabajo en `flotix-platform` entre el 21 de octubre y el 11 de noviembre de 2026.

Como limitación, la gestión de usuarios y roles continúa sobre la capa de persistencia local; la autenticación con JWT y la integración de identidad con el API quedan para el Sprint 4. Las entrevistas de validación y la evaluación heurística con un representante de cada segmento (sección `5.3`) respaldan los User Assumptions sobre la coordinación manual y la necesidad de un canal digital con los talleres, e identificaron seis problemas de usabilidad (tres de severidad 3 y tres de severidad 2) que pasan al Sprint 4. Los Hypothesis Statements y el criterio de éxito del Problem Statement aún no pueden contrastarse cuantitativamente, porque se requieren datos de uso real.

### TB2 – Sprint 4

Para la entrega final (TB2), el equipo Developer Team completó el ciclo de vida del proyecto integrando la totalidad de los nueve bounded contexts de Flotix, el acceso mediante un servicio externo de terceros y el despliegue distribuido en la nube.

Respecto al Problem Statement establecido en el Capítulo I, la versión final resuelve de extremo a extremo la brecha identificada en la operación de pequeñas flotas y talleres mecánicos independientes: elimina la coordinación dispersa al articular en una sola plataforma web adaptable y bilingüe (`EN`/`ES`) la gestión de flota, el control de combustible con detección de anomalías, el ciclo de aprobación y seguimiento de mantenimiento, el reporte de incidencias, el monitoreo GPS en vivo y la adquisición de dispositivos IoT, ahora bajo cuentas reales aisladas por propietario (`ownerId`).

En el plano técnico, durante el Sprint 4 se implementaron en `flotix-platform` los bounded contexts `Iam` (autenticación con BCrypt, emisión de tokens JWT y validación OpenID Connect de credenciales de Google) y `Profiles` (perfiles diferenciados para Dueño, Conductor y Mecánica con planes de suscripción), junto con entidades auditables transversales y funciones PL/pgSQL que generan tres meses de historial operativo para facilitar la evaluación inmediata de nuevas cuentas. En `flotix-webapp` se sustituyó la sesión simulada por Google Identity Services y el proveedor HTTP autenticado, se incorporó el mapa interactivo Leaflet conectado por SignalR y se aplicaron las mejoras de usabilidad derivadas de las sesiones de validación (`5.3`). Asimismo, se vincularon los planes del Landing Page con el registro productivo desplegado en AWS Amplify. El trabajo colaborativo mantuvo GitFlow y Conventional Commits con 202 commits de trabajo y 46 Pull Requests integrados en los tres repositorios de producto.

Frente a los Assumptions e Hypothesis Statements del proceso Lean UX, las validaciones cualitativas con representantes de los tres segmentos confirmaron la pertinencia funcional de la propuesta, la claridad del flujo de cotización y reparación con talleres afiliados y el valor de las alertas automáticas de consumo y telemetría; mientras que la medición cuantitativa sostenida de los indicadores de negocio (como el porcentaje exacto de ahorro mensual en combustible o tiempos medios de parada) queda proyectada para la etapa de operación comercial continua con flotas en ruta.

### Recomendaciones

- Integrar servicios externos de terceros adicionales; por ejemplo, un servicio de mapas con geocercas y tráfico en tiempo real para el monitoreo de la flota.
- Complementar la Web Application adaptable con una aplicación móvil nativa (Android/iOS) con soporte *offline* para que los conductores registren combustible e incidencias en zonas sin cobertura celular.
- Evolucionar el dispositivo IoT hacia lectura directa del puerto OBD-II / CAN-Bus del vehículo para capturar odómetro electrónico y códigos de diagnóstico mecánico de forma automática.
- Incorporar pasarela de pagos recurrentes y facturación electrónica para automatizar las suscripciones mensuales por vehículo gestionado y la compra de dispositivos IoT.

## Video About-the-Team

El video *About-the-Team* inicia con la presentación de **Flotix** correspondiente al Sprint 4 y continúa con los testimonios ante cámara de los cuatro integrantes de **Developer Team** que ejecutaron las entregas AV1, TB1 y AV2, TB2. En sus intervenciones individuales, Maria, Jhon, Joaquín, Gonzalo y Gustavo exponen sus aportes en el descubrimiento del negocio, User Stories, diseño UX/UI, desarrollo frontend en Vue y backend en C# bajo Domain-Driven Design (bounded contexts, endpoints y telemetría con SignalR), destacando el trabajo colaborativo, el liderazgo compartido y el cumplimiento del *ABET Student Outcome 5*.

- **URL del video:** https://youtu.be/lTzAHxCmI_o
- **Duración (timing):** `00:05:43`

> **Figura 68.** Presentación del equipo Developer Team asociada a la sección About-the-Team.
>
> ![Presentación del equipo Developer Team asociada a la sección About-the-Team](../assets/images/about-the-team.png)

# Bibliografía

América Televisión. (n.d.). *El 67% del transporte en Lima es informal.* https://www.americatv.com.pe/noticias/actualidad/67-transporte-lima-informal-n496993

Asociación Automotriz del Perú. (2025). *Parque automotor nacional 2025* [Revista Movilidad, Ed. N.° 6]. https://aap.org.pe/storage/revistas/pdfs/movilidad-edicion-n6-1.pdf

Chen, M.-C., Yeh, C.-T., & Wang, Y.-S. (2020). Eco-driving for urban bus with big data analytics. *Journal of Ambient Intelligence and Humanized Computing.* https://doi.org/10.1007/s12652-020-02287-2

Fleetistics. (n.d.). *Fleet telematics ROI calculator: Estimate your savings.* https://fleetistics.com/fleet-telematics-roi-calculator/

Gestión. (2023, noviembre). *ATU: En cuatro meses aumentó en más del 600% los taxistas formales en Lima y Callao.* https://gestion.pe/peru/atu-en-cuatro-meses-aumento-en-mas-del-600-los-taxistas-formales-en-lima-y-callao-noticia/

Gestión. (n.d.-a). *El 89% de empresas de transporte interprovincial sería informal.* https://gestion.pe/economia/empresas/89-empresas-transporte-interprovincial-seria-informal-263053-noticia/

Gestión. (n.d.-b). *Transformación digital avanza entre las pymes, aunque seis de cada diez aún no culminan el proceso.* https://gestion.pe/economia/empresas/transformacion-digital-avanza-entre-las-pymes-aunque-seis-de-cada-diez-aun-no-culminan-el-proceso-noticia/

Instituto Nacional de Estadística e Informática. (2025). *Lima Metropolitana concentra el 42,2% de las empresas que existen en el país* [Nota de prensa]. Plataforma del Estado Peruano. https://www.gob.pe/institucion/inei/noticias/1334404-lima-metropolitana-concentra-el-42-2-de-las-empresas-que-existen-en-el-pais

Lima Cómo Vamos. (2014). *Cuarto informe de resultados sobre calidad de vida: Evaluando la gestión en Lima.* https://www.limacomovamos.org/trabajo/descarga-evaluando-la-gestion-en-lima-2013/

Loyalty Logistics. (n.d.). *Fuel costs and operating expenses in freight transportation.* https://www.whyloyalty.com/

Pinals, L., Guo, F., Ahn, K., Madden, S., & Rakha, H. (2025). Safe driving is sustainable driving: An interpretable telematics methodology. *Transportation Research Record: Journal of the Transportation Research Board.* https://doi.org/10.1177/03611981251346774

RCR Perú. (n.d.). *Transformación digital avanza, pero aún el 60% de las pymes no completa el proceso.* https://www.rcrperu.com/transformacion-digital-avanza-pero-aun-el-60-de-las-pymes-no-completa-el-proceso/

Repositorio Institucional UPN. (n.d.). *Monitoreo y control de consumo de combustible en flotas de transporte* [Tesis de pregrado, Universidad Privada del Norte]. https://repositorio.upn.edu.pe/handle/11537/24292

vLex Perú. (n.d.). *Normativa del Servicio de Taxi Metropolitano (SETAME) en Lima Metropolitana.* https://vlex.com.pe/

Zonar Systems Perú. (n.d.). *Control y monitoreo de combustible mediante telemetría y GPS en el Perú.* https://zonar.com.pe/blog/osinergmin-precio-combustible-peru-2026/
