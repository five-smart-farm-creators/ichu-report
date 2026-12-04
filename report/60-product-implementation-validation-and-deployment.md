# Capítulo VI: Product Implementation, Validation & Deployment

Este capítulo registra la configuración del software y las evidencias de implementación y despliegue de ICHU. En el Sprint 1, las evidencias corresponden a la Landing Page y al frontend web con datos de muestra. En el Sprint 2, la sección 6.2.2.7 documenta el contrato OpenAPI de la API central desplegada.

## 6.1. Software Configuration Management

### 6.1.1. Software Development Environment Configuration

La Landing Page de ICHU se desarrolla como un sitio estático con **HTML, CSS y JavaScript**, sin framework ni proceso de compilación. El código está organizado en páginas HTML, una hoja de estilos compartida (`css/styles.css`) y dos módulos JavaScript: `js/i18n.js`, para idioma, y `js/main.js`, para navegación e interacciones. Los recursos gráficos y de video se mantienen en carpetas propias.

Para una revisión local, el README del repositorio permite abrir `index.html` directamente en un navegador o iniciar un servidor estático con `npx serve .` o `python -m http.server 8080`. El README también menciona una comprobación con jsdom para identificar IDs duplicados, recursos faltantes, anclas rotas y estilos inline; sin embargo, en la copia del proyecto revisada no se encontró el script ni un `package.json` que permita ejecutarla. Por tanto, esa comprobación no es reproducible con el material disponible y no se presenta como una prueba ejecutada.

El frontend web de la plataforma es un segundo artefacto, desarrollado con Angular y TypeScript, con componentes de Angular Material. Su repositorio de código ([https://tinyurl.com/26pp9tjq](https://tinyurl.com/26pp9tjq)) incluye el manifiesto de dependencias y los comandos del proyecto. En la revisión del manifiesto se observaron Angular y Angular Material 22.2.2, TypeScript 6.0.3 y Playwright 1.64.0; las versiones corresponden al estado del repositorio consultado y no implican que exista un backend conectado. Las capturas disponibles muestran la interfaz de inicio de sesión y un dashboard con datos de muestra.

La aplicación móvil nativa está desarrollada con Flutter 3.44.6 y Dart 3.12.2 para Android e iOS. Sus opciones de Firebase y la URL de la API se suministran durante la compilación; la configuración local aprobada no debe incorporarse al repositorio ni al informe. El README de `ichu-mobile-app` documenta `flutter pub get`, `flutter gen-l10n` y `flutter run` con los parámetros de entorno correspondientes.

| Elemento | Configuración documentada |
|---|---|
| Landing Page — lenguajes y ejecución | HTML, CSS y JavaScript; navegador web, con servidor estático opcional |
| Landing Page — organización | Páginas HTML, `css/styles.css`, `js/i18n.js` y `js/main.js`; no utiliza framework ni proceso de compilación |
| Web Application — tecnologías verificadas | Angular 22.2.2, TypeScript 6.0.3 y Angular Material 22.2.2, según el manifiesto del repositorio ([https://tinyurl.com/26pp9tjq](https://tinyurl.com/26pp9tjq)) |
| Web Application — comandos del manifiesto | `npm start`, `npm run build`, `npm run typecheck` y `npm run test:e2e`; este último ejecuta Playwright |
| Aplicación móvil (`ichu-mobile-app`) | Flutter 3.44.6 y Dart 3.12.2; Android e iOS. Firebase y API se configuran mediante opciones de compilación locales aprobadas; no se incluyen credenciales en el repositorio |
| Backend — API central | ASP.NET Core 10, EF Core y PostgreSQL; contrato OpenAPI 3.1 con Swagger UI. |
| Edge API | Flask 3.1, Peewee 4.5 y SQLite con Python 3.13. |
| Embedded Applications | C++ (Arduino) para ESP32-S3 (collar) y ESP32 (panel), compilado con arduino-cli. |
| Simulación | Wokwi web, Wokwi para VS Code y Wokwi CI (GitHub Actions). |
| Diseño de circuitos | Cirkit Designer. |
| Landing Page — validación automatizada | El README menciona jsdom, pero no se encontró el script ni su configuración en la copia revisada; no es reproducible desde esa copia |

Fuente: README del repositorio LandingPageSmartFarm, [https://tinyurl.com/27vbhfce](https://tinyurl.com/27vbhfce)

Fuente: READMEs de los repositorios `ichu-web-service`, `ichu-web-app`, `ichu-edge-service`, `ichu-cattle-band-embedded-app` e `ichu-alert-panel-embedded-app`, en la organización `five-smart-farm-creators`.

### 6.1.2. Source Code Management

El código de la Landing Page y el informe se mantienen en repositorios Git separados: [https://tinyurl.com/27vbhfce](https://tinyurl.com/27vbhfce) y [https://tinyurl.com/2dhmo9ou](https://tinyurl.com/2dhmo9ou). Esta separación permite revisar la evolución del producto web y la documentación de manera independiente.

| Repositorio | Producto | URL |
|---|---|---|
| `ichu-website` | Landing Page | [https://github.com/five-smart-farm-creators/ichu-website](https://github.com/five-smart-farm-creators/ichu-website) |
| `ichu-web-app` | Aplicación web (Angular) | [https://github.com/five-smart-farm-creators/ichu-web-app](https://github.com/five-smart-farm-creators/ichu-web-app) |
| `ichu-web-service` | API central (ASP.NET Core) | [https://github.com/five-smart-farm-creators/ichu-web-service](https://github.com/five-smart-farm-creators/ichu-web-service) |
| `ichu-mobile-app` | Aplicación móvil (Flutter) | [https://github.com/five-smart-farm-creators/ichu-mobile-app](https://github.com/five-smart-farm-creators/ichu-mobile-app) |
| `ichu-edge-service` | Edge API (Flask) | [https://github.com/five-smart-farm-creators/ichu-edge-service](https://github.com/five-smart-farm-creators/ichu-edge-service) |
| `ichu-cattle-band-embedded-app` | Firmware del collar (ESP32-S3) | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app) |
| `ichu-alert-panel-embedded-app` | Firmware del panel de alertas (ESP32) | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app) |
| `ichu-report` | Informe del proyecto | [https://github.com/five-smart-farm-creators/ichu-report](https://github.com/five-smart-farm-creators/ichu-report) |

Los ocho repositorios siguen GitFlow (`main`, `develop`, `feature/*`, `bugfix/*`, `release/vX.Y.Z` y `hotfix/vX.Y.Z`), Conventional Commits y Semantic Versioning. Un flujo de GitHub Actions valida el nombre de la rama y los mensajes de commit en cada pull request.

Para el repositorio del informe, la guía de contribución define `main` para entregas publicadas, `develop` para integración y ramas `feature/<alcance>` o `bugfix/<alcance>` para cambios de trabajo. Las contribuciones se integran mediante Pull Request con revisión de otro integrante, y los commits siguen Conventional Commits. Esta auditoría del Capítulo VI se trabaja en `feature/chapter-vi-sprint-2-audit`, basada en `feature/second-progress-update`; no se ha integrado en `main`.

| Práctica | Convención del repositorio del informe |
|---|---|
| Ramas de trabajo | `feature/<alcance>` o `bugfix/<alcance>`, creadas desde `develop` |
| Integración | Pull Request hacia la rama correspondiente y revisión por otro integrante |
| Mensajes de commit | Conventional Commits, en minúsculas, con alcance opcional |
| Rama de entrega | `main` |

Fuente: archivo CONTRIBUTING.md del repositorio ichu-report. La convención anterior describe el repositorio del informe; cualquier diferencia en el flujo del repositorio de la Landing Page debe confirmarse con su configuración y responsables.

### 6.1.3. Source Code Style Guide & Conventions

Las convenciones identificables en la documentación del proyecto son:

- Mantener la estructura semántica de cada página en HTML y centralizar los estilos compartidos en `css/styles.css`.
- Mantener separadas las traducciones (`js/i18n.js`) y las interacciones de interfaz (`js/main.js`).
- Definir la paleta mediante variables CSS y reutilizar esos tokens para los temas claro y oscuro.
- Incluir nombres accesibles, etiquetas ARIA y alternativas textuales donde correspondan; el README señala navegación por teclado y soporte para movimiento reducido.
- Mantener imágenes optimizadas en WebP, declarar sus dimensiones y usar carga diferida cuando corresponda.

Estas convenciones resumen la guía del repositorio de la Landing Page. No se afirma que se haya ejecutado una auditoría automatizada de accesibilidad o estilo para este informe.

### 6.1.4. Software Deployment Configuration

Los productos tienen distintos destinos de despliegue. La tabla distingue los destinos publicados de los productos para los que no se encontró evidencia de distribución.

| Producto | Despliegue | Dirección o comando |
|---|---|---|
| Landing Page (`ichu-website`) | GitHub Pages, publicada desde la rama `main`. | [https://five-smart-farm-creators.github.io/ichu-website/](https://five-smart-farm-creators.github.io/ichu-website/) |
| Web Application (`ichu-web-app`) | Firebase Hosting. El script compila Angular en modo de producción, escribe `config.json` con la URL de la API y publica el resultado. | [https://ichu-smartfarm.web.app](https://ichu-smartfarm.web.app) · `scripts/deploy-hosting.ps1` |
| API central (`ichu-web-service`) | Render, con la imagen Docker construida desde `main` y el Blueprint `render.yaml`. Swagger UI en `/swagger`. | [https://ichu-web-service.onrender.com](https://ichu-web-service.onrender.com) |
| Edge API (`ichu-edge-service`) | Gateway local con variables de entorno y base de datos SQLite. El sincronizador corre como proceso aparte. | `python app.py` y `flask --app app synchronize` |
| Aplicaciones embebidas (`ichu-cattle-band-embedded-app` y `ichu-alert-panel-embedded-app`) | Firmware compilado con arduino-cli (core `esp32:esp32` 3.3.4) y cargado en la placa o ejecutado en Wokwi. | `arduino-cli compile --fqbn esp32:esp32:esp32s3` (collar) y `--fqbn esp32:esp32:esp32` (panel) |
| Aplicación móvil (`ichu-mobile-app`) | No se encontró evidencia de una publicación Android o iOS. La compilación debug y la ejecución local en un AVD, documentadas en 6.2.2.5–6.2.2.6, no constituyen un despliegue de producción. | Sin enlace de distribución verificado |

El diagrama de despliegue C4 de la arquitectura de producción se presenta en la Figura 4.6, en la sección 4.1.3.4.

## 6.2. Landing Page, Services & Applications Implementation

### 6.2.1. Sprint 1

El Capítulo III asigna ocho historias al Sprint 1, con un total estimado de 33 puntos: siete para la Landing Page y una para la primera versión del frontend web. Esta selección es la **línea base del backlog planificado**, no trabajo aceptado ni velocidad validada del equipo. Los recorridos de acceso, perfil y ficha del animal de US-58 utilizan datos de ejemplo y validación local; no completan las historias de autenticación, autorización, persistencia ni contratación real previstas para la integración posterior.

#### 6.2.1.1. Sprint Planning 1

El Sprint 1 se orienta a presentar la propuesta de ICHU y habilitar los primeros recorridos de la plataforma web para ganaderos y médicos veterinarios.

<table>
  <colgroup>
    <col style="width: 34%;"/>
    <col style="width: 66%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th align="left" scope="row" width="34%">Sprint #</th>
      <td>Sprint 1</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Planning Background</th>
    </tr>
    <tr>
      <td>Date</td>
      <td>2026-10-02</td>
    </tr>
    <tr>
      <td>Time</td>
      <td>08:00 PM (hora de Lima, UTC-5)</td>
    </tr>
    <tr>
      <td>Location</td>
      <td>Lima, Perú.</td>
    </tr>
    <tr>
      <td>Prepared By</td>
      <td>Avalos Cordova, Diego Andres</td>
    </tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>Arrieta Quispe, Alison Jimena<br/>Sanchez Arenas, Manuel Angel<br/>Contreras Leon, Flor de María<br/>Awad Vargas, Giorgio Marzouk<br/>Avalos Cordova, Diego Andres</td>
    </tr>
    <tr>
      <td>Sprint 0 Review Summary</td>
      <td>No aplica: es el primer Sprint del proyecto y no existe una revisión de un Sprint anterior.</td>
    </tr>
    <tr>
      <td>Sprint 0 Retrospective Summary</td>
      <td>No aplica: es el primer Sprint del proyecto y no existe una retrospectiva de un Sprint anterior.</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Goal &amp; User Stories</th>
    </tr>
    <tr>
      <td>Sprint 1 Goal</td>
      <td>Publicar la primera versión de la Landing Page y del frontend web para conocer ICHU, comparar planes, solicitar una demostración y recorrer la experiencia inicial con datos de ejemplo.<br/><strong>Métrica de cumplimiento:</strong> ambas interfaces publicadas y navegables, con verificación de los criterios de las ocho historias seleccionadas, sin requerir backend, aplicación móvil nativa ni dispositivos conectados.</td>
    </tr>
    <tr>
      <td>Sprint 1 Velocity</td>
      <td>33 Story Points propuestos para el alcance frontend. La capacidad real se contrasta con los puntos de las historias aceptadas al cierre; no se declara una velocidad observada.</td>
    </tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>33 Story Points distribuidos en ocho historias del Sprint Backlog 1.</td>
    </tr>
  </tbody>
</table>

#### 6.2.1.2. Aspect Leaders and Collaborators

La siguiente distribución es una **planificación transversal simulada** agregada en Jira. Las 21 tareas seleccionadas llevan la etiqueta `simulado` y permanecen en estado **Por hacer**. Los nombres de la tabla son responsables propuestos, no evidencia de asignación ni de trabajo completado. En el proyecto, SF-96 es la única de estas tareas asignada a una cuenta de integrante; las demás siguen sin asignar. Al intentar añadir integrantes, Jira confirmó la incorporación de una cuenta existente y notificó dos solicitudes de acceso pendientes de aprobación administrativa. El aviso no identificó a quiénes corresponden esas solicitudes ni confirmó individualmente el estado de las otras dos cuentas. No se inició un sprint. Este conjunto no equivale al Sprint Backlog 1: la selección de implementación del Sprint 1 es de ocho historias y 33 SP; las tareas de APIs, Edge, integración móvil y hardware quedan fuera de ella.

Consulta del conjunto de tareas en Jira: [https://tinyurl.com/2xs98v8n](https://tinyurl.com/2xs98v8n)

| Responsable propuesto | Tareas simuladas en Jira |
|---|---|
| Contreras Leon, Flor de María | SF-96 — Capítulo V, diseño UI/UX y Landing Page; SF-106 — Dashboard & Analytics, indicadores e informes. |
| Avalos Cordova, Diego Andres | SF-97 — Capítulo VI, frontend, pruebas y despliegue; SF-102 — Operations & Monitoring; SF-109 — Portable Edge Gateway; SF-112 — integración del frontend web/móvil con las APIs. |
| Arrieta Quispe, Alison Jimena | SF-98 — correcciones editoriales; SF-103 — Cattle Information; SF-107 — Identity & Access Management; SF-116 — trazabilidad entre Bounded Contexts, APIs, Jira e informe. |
| Sanchez Arenas, Manuel Angel | SF-99 — correcciones de requisitos y trazabilidad; SF-105 — Planning; SF-113 — contratos OpenAPI/Swagger; SF-114 — pruebas de integración entre frontend, API y Edge. |
| Awad Vargas, Giorgio Marzouk | SF-100 — correcciones de pruebas y despliegue; SF-108 — Subscription Plans; SF-115 — verificación de entornos y despliegues. |
| Romero Meza, Jhimy Pool | SF-101 — correcciones de figuras; SF-104 — IoT Assets; SF-110 — prototipo conceptual del collar IoT; SF-117 — auditoría de criterios y evidencias de entrega. |

Los siete Bounded Contexts de la arquitectura se reflejan como trabajo propuesto del monolito modular; Portable Edge Gateway y los prototipos IoT se registran como tareas transversales, no como implementación del Sprint 1. El diseño conceptual de dispositivos del Capítulo V se conserva como documentación de TB1 y no acredita sensores, Edge ni APIs implementados o conectados.

#### 6.2.1.3. Sprint Backlog 1

La tabla contiene únicamente las ocho historias seleccionadas del Product Backlog del Capítulo III, con el mismo orden y estimación. El resultado esperado se limita a la Landing Page y al primer frontend; no declara las historias como completadas ni acredita integración de servicios.

| Prioridad | Historia | Resultado esperado | Puntos | Sprint asignado |
|---:|---|---|---:|---|
| 1 | US-32 — Conocer la propuesta de ICHU | Presentar la propuesta, los beneficios por segmento y los productos digitales. | 3 | Sprint 1 |
| 2 | US-33 — Acceder al destino correspondiente a mi segmento | Dirigir al registro o acceso del segmento y conservar la selección de plan, sin crear una cuenta ni activar permisos. | 2 | Sprint 1 |
| 3 | US-35 — Comparar los planes y estimar el costo | Comparar planes y calcular una estimación informativa con valores publicados y validación local; sin cobro ni contratación. | 5 | Sprint 1 |
| 4 | US-36 — Consultar los términos y condiciones del servicio | Publicar condiciones de uso, tratamiento de datos y fecha de actualización. | 2 | Sprint 1 |
| 5 | US-59 — Solicitar una demostración desde la Landing Page | Validar los datos en el navegador y preparar la solicitud en el canal de contacto; el usuario decide enviarla. | 3 | Sprint 1 |
| 6 | US-37 — Consultar la experiencia en mi idioma | Presentar el contenido en inglés o español latinoamericano y conservar la preferencia. | 5 | Sprint 1 |
| 7 | US-38 — Acceder a la experiencia con tecnología de asistencia | Permitir el recorrido por teclado y lector de pantalla, con nombres y alternativas textuales accesibles. | 5 | Sprint 1 |
| 8 | US-58 — Explorar la primera versión del frontend web | Ofrecer los recorridos iniciales del frontend web con datos de ejemplo y validación local, sin API ni dispositivos conectados. | 8 | Sprint 1 |
|  | **Total planificado** |  | **33** |  |

Fuente: Product Backlog y alcance por iteración y roadmap, Capítulo III.

#### 6.2.1.4. Development Evidence for Sprint Review

Las capturas siguientes documentan la presentación de la Landing Page en español e inglés, el tema oscuro y una vista móvil simulada. La tercera captura muestra una sección de contenido para ganaderos con una ficha visual de ejemplo; esta ficha forma parte de la presentación de la propuesta y no demuestra que exista una aplicación funcional de gestión del hato.

![Portada de ICHU en español en navegador de escritorio](assets/images/implementation/landing-page-es-desktop.png)

*Figura 6.1. Portada de la Landing Page en español vista en escritorio. Captura de navegador proporcionada por el equipo.*

![Sección de presentación de ICHU en inglés en navegador de escritorio](assets/images/implementation/landing-page-en-desktop.png)

*Figura 6.2. Sección «What is ICHU?» en inglés, abierta desde un archivo local en el navegador. Captura de navegador proporcionada por el equipo.*

![Sección para ganaderos con tema oscuro](assets/images/implementation/landing-page-en-dark-theme.png)

*Figura 6.3. Vista en inglés con tema oscuro y contenido dirigido a ganaderos. La ficha del animal en la imagen es un recurso ilustrativo de la Landing Page, no evidencia de una función conectada a datos.*

![Portada de ICHU adaptada a una vista móvil](assets/images/implementation/landing-page-en-mobile.png)

*Figura 6.4. Portada en inglés en la emulación de un viewport móvil de 360 × 800 píxeles. La captura muestra una vista emulada en navegador, no una prueba en un dispositivo físico.*

La interfaz web de la plataforma también se muestra en el dashboard de la Figura 6.8. Esa captura acredita la presentación del frontend; los indicadores son datos de muestra y no evidencian conexión con un backend.

#### 6.2.1.5. Testing Suite Evidence for Sprint Review

Se realizó una comprobación manual preliminar de renderizado con Chrome DevTools en el preset **iPad Mini**, viewport de 768 × 1024 píxeles, al 75 % y sin limitación de red. La primera captura permite ver la portada, la navegación móvil y el comienzo de la sección siguiente, pero no permite evaluar los controles ni muestra la barra con la URL.

| Caso | Resultado observado | Estado |
|---|---|---|
| Renderizado del preview en viewport iPad Mini (768 × 1024) | La portada carga en Chrome incógnito; la URL del preview se ve en la barra y el contenido se adapta al viewport emulado. | Aprobado, comprobación visual |
| Consola en la primera inspección | Se vio `[Violation] Permissions policy violation: unload is not allowed in this document.`, con fuente `content.d0f3cf01.js`. | Observado una vez; origen no confirmado |
| Consola en la repetición de incógnito | No aparecen errores ni advertencias en la consola de la captura. El mensaje anterior no se reproduce; esto sugiere que pudo provenir de una extensión o estado del navegador, pero no confirma su origen. | Aprobado en esta repetición |
| Cambio de idioma, tema, menú y validación del formulario | Las capturas de desarrollo muestran los estados español, inglés y tema oscuro, pero no registran la activación de esos controles. El menú y el envío del formulario tampoco se probaron. | Estados visuales capturados; comportamiento no verificado |
| Suite automatizada descrita en el README | En la copia revisada no están el script jsdom ni su configuración, así que no fue posible ejecutar ni reproducir esa suite. | Pendiente; no ejecutada |

![Prueba manual preliminar en emulación de iPad Mini con la consola de DevTools abierta](assets/images/tests/landing-preview-ipad-mini-console.png)

*Figura 6.5. La página se renderiza en un viewport móvil emulado; DevTools muestra una violación de Permissions Policy procedente de `content.d0f3cf01.js`, cuyo origen debe confirmarse.*

![Repetición de la prueba en incógnito con viewport iPad Mini y consola limpia](assets/images/tests/landing-preview-ipad-mini-incognito.png)

*Figura 6.6. Repetición de la inspección en Chrome incógnito: la dirección del preview aparece en la barra, la portada se renderiza en el viewport iPad Mini y DevTools no muestra errores ni advertencias.*

#### 6.2.1.6. Execution Evidence for Sprint Review

Las Figuras 6.2 y 6.4 muestran la Landing Page cargada localmente; la primera deja visible la ruta del archivo y la segunda la emulación de un viewport móvil. La Figura 6.8 muestra el dashboard del frontend web de Vercel; su URL también respondió con HTTP 200 en esa fecha. Estas evidencias acreditan renderizado y disponibilidad de las interfaces en ese momento; no demuestran una prueba en teléfono físico, la conexión con servicios backend ni el funcionamiento integral de idioma, tema o formulario.

#### 6.2.1.7. Services Documentation Evidence for Sprint Review

El alcance de este incremento comprende interfaces frontend. La Landing Page es un sitio estático que presenta ICHU; su formulario prepara una solicitud y abre WhatsApp para que la persona la envíe. No procesa ni almacena la solicitud en un backend propio. El frontend web publicado en Vercel presenta un dashboard y otras vistas de gestión, pero la captura disponible indica que no hay conexión meteorológica en vivo y sus cifras se identifican como datos de muestra.

| Interfaz o servicio | Documentación disponible | Límite comprobado |
|---|---|---|
| Landing Page | Páginas estáticas `index.html`, `media.html` y `como-funciona.html`; navegación, alternancia de idioma y tema, contenido informativo y formulario que abre WhatsApp. | Se verifican archivos y pantallas; las capturas no demuestran que se haya probado cada interacción ni que exista procesamiento en servidor. |
| Frontend web de la plataforma | Dashboard con indicadores del hato y navegación a animales, ubicación, monitoreo, alertas e historial clínico. URL publicada: [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/) | La captura muestra datos de ejemplo y señala que no hay conexión meteorológica en vivo. No demuestra persistencia ni consumo de una API. |
| Backend y contratos de servicios | No se implementaron backend ni endpoints API dentro del alcance documentado; no hay contratos OpenAPI/Swagger que adjuntar para este incremento. | No se presentan servicios ni integración backend como implementados o probados. |

El preview de la Landing Page está disponible en [https://smartfarm-ichu-preview.fpm.it.com/](https://smartfarm-ichu-preview.fpm.it.com/). La aplicación frontend de Vercel está disponible en [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/). Las capturas de despliegue correspondientes se encuentran en las Figuras 6.1–6.4 y 6.11–6.12.

#### 6.2.1.8. Software Deployment Evidence for Sprint Review

Esta evidencia corresponde al Sprint 1. Desde el Sprint 2, la Landing Page se publica en GitHub Pages y la aplicación web en Firebase Hosting (ver 6.1.4 y 6.2.2.8).

La aplicación web de ICHU tiene un despliegue de producción separado de la Landing Page alojada en el preview de FPM Desk. La consola de Vercel muestra el deployment como **Ready**, asociado a `main` y al commit `1d6994c` (`Merge pull request #10 from SmartFarm-8733/feature/app-integration`). El dominio de producción mostrado es [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/); durante la verificación de este informe respondió con HTTP 200. La ruta de dashboard capturada en el navegador es [https://tinyurl.com/26dp62g7](https://tinyurl.com/26dp62g7) y también respondió con HTTP 200.

![Deployment de producción del frontend de ICHU en Vercel](assets/images/deployment/vercel-production-deployment.png)

*Figura 6.7. Panel de Vercel: deployment de producción en estado Ready, rama `main`, commit `1d6994c` y dominio `web-frontend-smart-farm.vercel.app`.*

![Dashboard del frontend de ICHU abierto desde Vercel](assets/images/deployment/vercel-dashboard-app.png)

*Figura 6.8. Dashboard del frontend cargado desde la URL de Vercel. Las cifras del hato que aparecen en pantalla son datos de muestra de la interfaz; esta captura no demuestra su persistencia ni conexión con un backend productivo.*

#### 6.2.1.9. Team Collaboration Insights during Sprint

La evidencia disponible muestra coordinación mediante cambios versionados, despliegues y una distribución de tareas propuesta. En el historial del informe, Avalos Cordova, Diego Andres (`diegodev-22`) registró cambios de diseño para la Landing Page y los flujos de la aplicación; Contreras Leon, Flor de María (`FlorDeMa`) incorporó el diseño de dispositivos IoT y el avance de documentación. El historial se consulta en [https://tinyurl.com/2d28emyf](https://tinyurl.com/2d28emyf). La captura de Vercel registra la integración del frontend a `main` desde el Pull Request #10 de `feature/app-integration`.

El plan documentado no fija las fechas oficiales ni la duración del Sprint 1. Por ello, estos commits y el deployment se presentan como evidencia de colaboración del proyecto, sin afirmar que ocurrieron dentro de un Sprint con fechas confirmadas.

La distribución transversal de 21 tareas seleccionadas en Jira es simulada y no equivale a las ocho historias seleccionadas para Sprint 1: las tareas siguen como **Por hacer** y los responsables de la tabla de 6.2.1.2 son propuestos. Por tanto, esa planificación no prueba que las tareas hayan sido completadas por esas personas. Tampoco hay actas o registros que acrediten reuniones diarias, una Sprint Review formal o una retrospectiva; no se reportan como celebradas.

| Evidencia | Aporte a la coordinación | Alcance de lo que demuestra |
|---|---|---|
| Historial Git del informe | Cambios de Diego en wireframes, flujos y visuales de la Landing Page; cambios de Flor en diseño IoT y documentación de capítulos V y VI. | Acredita contribuciones versionadas al informe y sus artefactos; no demuestra por sí sola la implementación del frontend de la plataforma. |
| Deployment Vercel | Pull Request #10 de `feature/app-integration` integrado en `main`, commit `1d6994c`. | Acredita un artefacto frontend publicado; no acredita backend ni integración de datos. |
| Distribución de tareas en Jira | Reparto propuesto de 21 tareas para Flor, Diego y los demás integrantes. | Datos simulados, estado **Por hacer**; no son evidencia de asignación formal o finalización. |
| Registros de ceremonias | No se encontraron actas de planificación, reuniones diarias, revisión ni retrospectiva. | La colaboración se describe solo desde artefactos verificables; no se infieren ceremonias. |

### 6.2.2. Sprint 2

#### 6.2.2.1. Sprint Planning 2

El Sprint 2 tiene como objetivo integrar los recorridos del frontend con los servicios de cuenta, acceso, gestión del hato y suscripción, y habilitar el flujo de telemetría y alertas entre el collar, el Portable Edge Gateway, la API central y las aplicaciones. El equipo confirmó como alcance de esta iteración las **30 historias** agrupadas para Sprint 2 en el Product Backlog del Capítulo III, con una estimación total de **164 Story Points**.

<table>
  <colgroup>
    <col style="width: 34%;"/>
    <col style="width: 66%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th align="left" scope="row" width="34%">Sprint #</th>
      <td>Sprint 2</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Planning Background</th>
    </tr>
    <tr>
      <td>Date</td>
      <td>2026-11-04</td>
    </tr>
    <tr>
      <td>Time</td>
      <td>10:00 PM (hora de Lima, UTC-5)</td>
    </tr>
    <tr>
      <td>Location</td>
      <td>Virtual.</td>
    </tr>
    <tr>
      <td>Prepared By</td>
      <td>Avalos Cordova, Diego Andres</td>
    </tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>Awad Vargas, Giorgio Marzouk<br/>Sanchez Arenas, Manuel Angel<br/>Contreras Leon, Flor de María<br/>Arrieta Quispe, Alison Jimena<br/>Avalos Cordova, Diego Andres</td>
    </tr>
    <tr>
      <td>Sprint Period</td>
      <td>Del 4 al 14 de noviembre de 2026.</td>
    </tr>
    <tr>
      <td>Sprint 1 Review Summary</td>
      <td>La evidencia de 6.2.1 muestra la Landing Page y el frontend web con datos de ejemplo y sus despliegues. Las comprobaciones registradas son preliminares y no acreditan autenticación, persistencia ni integración con servicios. No se dispone de un acta de Sprint Review ni de una relación de historias aceptadas.</td>
    </tr>
    <tr>
      <td>Sprint 1 Retrospective Summary</td>
      <td>No se dispone de un acta de retrospectiva. A partir de las limitaciones documentadas, se propone confirmar responsables por entregable, realizar revisiones cruzadas y vincular cada historia seleccionada con sus criterios y evidencias de prueba. Estas acciones quedan sujetas al acuerdo del equipo.</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Goal &amp; User Stories</th>
    </tr>
    <tr>
      <td>Sprint 2 Goal</td>
      <td>Habilitar un recorrido integrado y autorizado de gestión del hato, desde el registro y acceso hasta la consulta de telemetría y atención de alertas, con captura local y sincronización al recuperar conectividad.<br/><strong>Métrica de cumplimiento propuesta:</strong> verificar los criterios de aceptación del Capítulo III para las 30 historias seleccionadas, con registros persistidos, control de acceso y evidencia del recorrido entre collar, Edge, API y clientes; comprobar los reintentos y la operación sin Internet de las historias correspondientes. La cantidad de historias y puntos aceptados se registrará al cierre.</td>
    </tr>
    <tr>
      <td>Sprint 2 Velocity</td>
      <td>Se calculará a partir de los puntos de las historias aceptadas al cierre. Los 164 SP corresponden al esfuerzo estimado del alcance confirmado; los 33 SP planificados del Sprint 1 no constituyen velocidad observada.</td>
    </tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>164 Story Points estimados, distribuidos en las 30 historias seleccionadas del Sprint Backlog 2.</td>
    </tr>
  </tbody>
</table>

La selección debe respetar las dependencias del Capítulo III: registro, acceso y permisos antes de consumir datos del hato; solicitud y confirmación de suscripción antes de habilitar capacidades del plan; asignaciones y configuración antes de evaluar telemetría; persistencia y confirmación antes de retirar registros pendientes. El enlace del collar al Edge se plantea por Wi-Fi local; BLE permanece como alternativa prevista.

El periodo de la iteración, la distribución de líderes y colaboradores por entregable y el alcance de 30 historias están confirmados. Los 164 SP expresan la estimación del trabajo planificado. La ejecución y la aceptación de las historias se documentarán con sus evidencias de revisión.

Fuente: [Product Backlog del Capítulo III](30-requirements-specification.md#33-product-backlog) y [evidencias del Sprint 1](#621-sprint-1).

#### 6.2.2.2. Aspect Leaders and Collaborators

Para el Sprint 2, el equipo confirmó la siguiente distribución de líderes y colaboradores por entregable. Cada líder coordina el trabajo de su aspecto con el apoyo de los colaboradores indicados.

| Aspecto | Líder | Colaboradores |
|---|---|---|
| Mobile Application | Avalos Cordova, Diego Andres | Arrieta Quispe, Alison Jimena; Sanchez Arenas, Manuel Angel; Awad Vargas, Giorgio Marzouk |
| Project Report | Sanchez Arenas, Manuel Angel | Arrieta Quispe, Alison Jimena; Awad Vargas, Giorgio Marzouk |
| Website | Awad Vargas, Giorgio Marzouk | Arrieta Quispe, Alison Jimena; Sanchez Arenas, Manuel Angel |

El Sprint 1 registraba responsables propuestos por tareas y áreas técnicas; esta distribución organiza la colaboración del Sprint 2 por entregable. Las tareas simuladas SF-96 a SF-117 se conservan como antecedente. La confirmación de estos roles no acredita estados de Jira ni la aceptación de las historias del backlog.

#### 6.2.2.3. Sprint Backlog 2

La tabla reúne las 30 historias seleccionadas y confirmadas para Sprint 2 a partir del Product Backlog del Capítulo III, conservando sus identificadores, títulos, orden de prioridad y estimaciones. Los resultados esperados resumen el alcance; la aceptación debe comprobar todos los criterios de cada historia en 3.1. El reparto de líderes y colaboradores por entregable está confirmado en 6.2.2.2.

| Prioridad | Historia | Resultado esperado | Puntos | Sprint asignado |
|---:|---|---|---:|---|
| 9 | US-01 — Registrar una cuenta de unidad productiva | Crear la cuenta pendiente de verificación y vincular al administrador propietario; rechazar correos duplicados. | 3 | Sprint 2 |
| 10 | US-02 — Acceder a la plataforma | Iniciar sesión con rol y alcance autorizados y aplicar el bloqueo temporal ante intentos fallidos. | 3 | Sprint 2 |
| 11 | US-03 — Completar el perfil profesional | Conservar especialidad, colegiatura y experiencia, con validación de duplicidad de colegiatura. | 3 | Sprint 2 |
| 12 | US-04 — Autorizar a un médico veterinario sobre el hato | Registrar el alcance y la vigencia de la autorización y rechazar consultas tras su vencimiento. | 5 | Sprint 2 |
| 13 | US-06 — Registrar un animal en el hato | Incorporar el animal activo con identificador único y datos productivos, sin duplicar el arete dentro de la unidad. | 5 | Sprint 2 |
| 14 | US-07 — Consultar la ficha de un animal | Consultar identificación, etapa, estado y collar del animal autorizado; indicar cuando no existe dispositivo asociado. | 3 | Sprint 2 |
| 15 | TS-10 — Solicitar y consultar suscripciones desde la aplicación web | Exponer catálogo, estimación y solicitud persistida e idempotente; mantener la solicitud pendiente hasta una confirmación comercial verificada. | 8 | Sprint 2 |
| 16 | US-34 — Iniciar la contratación de un plan | Conservar el plan elegido durante el acceso y registrar la solicitud con estimación y términos vigentes, sin afirmar un cobro ni una activación. | 5 | Sprint 2 |
| 17 | US-10 — Asignar un collar inteligente a un animal | Registrar la asignación y su vigencia para atribuir lecturas, respetando el límite de collares del plan. | 3 | Sprint 2 |
| 18 | US-15 — Definir las zonas de pastoreo permitidas | Guardar la zona y el lote al que aplica, rechazando polígonos abiertos o con lados cruzados. | 5 | Sprint 2 |
| 19 | TS-15 — Actualizar la configuración local del nodo de borde portátil | Obtener y conservar revisiones de reglas y asignaciones para la evaluación local; completar los permisos locales de duración acotada requeridos. | 5 | Sprint 2 |
| 20 | TS-01 — Capturar biometría y ubicación en el collar | Generar lecturas identificables con tiempo de captura, unidades y validez por campo y transmitirlas al Edge por Wi-Fi local sin depender de Internet. | 8 | Sprint 2 |
| 21 | TS-04 — Recibir telemetría del collar en el nodo de borde portátil | Validar y persistir lecturas localmente antes de confirmarlas, reconociendo reintentos idénticos y rechazando conflictos. | 8 | Sprint 2 |
| 22 | TS-03 — Conservar las lecturas no transmitidas en el collar | Mantener la cola y los identificadores durante reintentos, completar su persistencia en memoria no volátil y registrar descartes por capacidad. | 5 | Sprint 2 |
| 23 | TS-05 — Evaluar umbrales y generar alertas en el nodo de borde portátil | Evaluar lecturas y geocercas con configuración vigente, conservar la identidad de las alertas y marcar datos insuficientes como no concluyentes. | 8 | Sprint 2 |
| 24 | TS-07 — Validar y persistir los registros sincronizados del nodo de borde | Validar los registros en la API central y conservar identidad y atribución temporal, con resultados individuales sin duplicados ni sustituciones por conflicto. | 8 | Sprint 2 |
| 25 | TS-06 — Sincronizar el nodo de borde portátil con la API central | Enviar los registros pendientes y confirmar cada resultado; conservar fallos y conflictos para reintento o revisión sin detener la operación local. | 8 | Sprint 2 |
| 26 | TS-08 — Consultar telemetría autorizada desde la aplicación web | Entregar lecturas autorizadas por periodo con unidades, validez y tiempos de captura y recepción, sin inventar mediciones ausentes. | 5 | Sprint 2 |
| 27 | TS-17 — Consultar telemetría local desde la aplicación móvil | Consultar lecturas por la API local del Edge con permisos vigentes y distinguir datos actuales, antiguos o descargados. | 5 | Sprint 2 |
| 28 | US-13 — Consultar la telemetría reciente de un animal | Presentar valores, origen, antigüedad y estado de sincronización; indicar mediciones inválidas o ausentes y la última ubicación conocida. | 3 | Sprint 2 |
| 29 | TS-16 — Consultar y atender alertas locales desde la aplicación móvil | Consultar y atender alertas sin Internet mediante el Edge, con autoría, persistencia, idempotencia y control de versiones y permisos. | 5 | Sprint 2 |
| 30 | TS-09 — Consultar y atender alertas en la nube desde la aplicación móvil | Consultar alertas autorizadas y registrar su atención en la API central sin duplicar operaciones ni sobrescribir versiones vigentes. | 8 | Sprint 2 |
| 31 | TS-11 — Solicitar notificaciones externas desde el servicio central de ICHU | Solicitar y seguir notificaciones con clave estable y reintentos, diferenciando aceptación del proveedor y entrega al destinatario. | 5 | Sprint 2 |
| 32 | US-16 — Recibir una alerta por anomalía de salud | Generar alertas locales sustentadas en lecturas y umbrales válidos, relacionar eventos repetidos y conservar identidad al sincronizar. | 8 | Sprint 2 |
| 33 | US-19 — Atender una alerta | Conservar hallazgo, acción, autor y hora de atención en Edge o nube, con sincronización pendiente y resolución explícita de conflictos. | 3 | Sprint 2 |
| 34 | US-17 — Recibir una alerta por salida del área permitida | Registrar salida y retorno respecto a la geocerca con ubicación, hora y duración; descartar conclusiones cuando la precisión es insuficiente. | 5 | Sprint 2 |
| 35 | US-20 — Localizar un animal extraviado | Consultar la última ubicación registrada, su hora y la distancia al operario, indicando cuando no hay posición disponible. | 5 | Sprint 2 |
| 36 | TS-18 — Sincronizar los registros sin conexión de la aplicación móvil | Descargar fichas autorizadas y sincronizar eventos persistidos con resultados individuales, sin duplicados y conservando rechazos y conflictos. | 8 | Sprint 2 |
| 37 | US-21 — Registrar un evento de salud durante la faena | Conservar animal, tipo de evento, observación, fecha, autor y estado de sincronización, validando los datos obligatorios. | 3 | Sprint 2 |
| 38 | US-22 — Operar sin cobertura y sincronizar al recuperarla | Consultar fichas descargadas y conservar eventos sin Internet con permisos vigentes; sincronizar al recuperar conectividad sin perder conflictos. | 8 | Sprint 2 |
|  | **Total planificado** | **30 historias confirmadas.** | **164** |  |

La persistencia de la cola del collar y las autorizaciones locales acotadas se incluyen como resultados por completar según TS-03 y TS-15; no se consideran resueltas por esta planificación. El alcance no incorpora las historias de Sprint 3 ni del roadmap, y la presencia de una historia en esta tabla no acredita su aceptación.

Fuente: [Product Backlog](30-requirements-specification.md#33-product-backlog) y [criterios de aceptación](30-requirements-specification.md#31-épicas-e-historias-de-usuario) del Capítulo III.

#### 6.2.2.4. Development Evidence for Sprint Review

La tabla reúne los commits de mayor impacto a nivel técnico:

- 40 commits de `ichu-web-service`
- 40 commits de `ichu-web-app`
- 40 commits de `ichu-mobile-app`
- 40 commits de `ichu-website`
- 40 commits de `ichu-edge-service`
- 21 commits de `ichu-cattle-band-embedded-app`
- 9 commits de `ichu-alert-panel-embedded-app`

| Repositorio | ID de Commit | Mensaje de Commit | Descripción de Commit | Fecha |
|---|---|---|---|---|
| ichu-web-service | 7052e84 | feat(monitoring): add methane alerts and critical threshold levels | Añade alertas de metano y niveles de umbral crítico. | 2026-11-14 |
| ichu-web-service | 8ae5aa6 | feat(monitoring): record heart rate and methane index readings | Registra lecturas de frecuencia cardiaca e índice de metano. | 2026-11-14 |
| ichu-web-service | edd29fa | feat: change water monitoring endpoints | Actualiza los endpoints de monitoreo de bebederos. | 2026-11-14 |
| ichu-web-service | bc3adcc | feat: change water monitoring query service | Actualiza el servicio de consultas de monitoreo de agua. | 2026-11-14 |
| ichu-web-service | f94a225 | feat: change iot water monitoring facade | Integra la fachada de monitoreo de agua con IoT Assets. | 2026-11-14 |
| ichu-web-service | 7964a99 | feat: change water reading repository implementation | Implementa el repositorio de lecturas de agua. | 2026-11-14 |
| ichu-web-service | 8201f2b | feat: change water reading database mapping | Configura el mapeo de lecturas de agua a persistencia. | 2026-11-14 |
| ichu-web-service | ccbabcb | feat: change water reading request validation | Valida las solicitudes de registro de lecturas de agua. | 2026-11-14 |
| ichu-web-service | 53660b3 | feat: change water reading domain validation | Añade validaciones de dominio para lecturas de agua. | 2026-11-14 |
| ichu-web-service | 506b1c1 | feat(subscription-plans): expose plan catalog, quotes and subscriptions | Expone el catálogo de planes, cotizaciones y suscripciones. | 2026-11-07 |
| ichu-web-service | 63000ce | feat(subscription-plans): pay subscriptions with stripe checkout | Integra el pago de suscripciones mediante Stripe Checkout. | 2026-11-10 |
| ichu-web-service | 079380c | feat: add subscription plan quotes endpoint | Añade el endpoint de cotización de planes. | 2026-11-12 |
| ichu-web-service | 3fe5a39 | feat(iam): add persistence and Firebase identity adapters | Añade persistencia IAM y adaptadores de identidad Firebase. | 2026-11-05 |
| ichu-web-service | 6745002 | feat(iam): expose REST resources and register module services | Expone recursos REST de IAM y registra sus servicios. | 2026-11-05 |
| ichu-web-service | 4da544b | feat: add veterinary access request endpoints | Añade endpoints para solicitar acceso veterinario a ranchos. | 2026-11-12 |
| ichu-web-service | 658a010 | feat(iam): find a ranch by its access code | Permite localizar ranchos mediante código de acceso. | 2026-11-11 |
| ichu-web-service | 600d67d | feat(iam): issue a unique access code for each ranch | Emite un código de acceso único para cada rancho. | 2026-11-11 |
| ichu-web-service | 2b74959 | feat(cattle-information): add services API and persistence | Añade API y persistencia para información del ganado. | 2026-11-05 |
| ichu-web-service | 2a5d518 | feat(cattle-information): model cattle lifecycle and lot membership | Modela el ciclo de vida de animales y su pertenencia a lotes. | 2026-11-05 |
| ichu-web-service | 9552620 | feat(iot-assets): connect cattle, collar limits and collar release | Vincula animales y collares, aplica límites y libera asignaciones. | 2026-11-07 |
| ichu-web-service | d451ff9 | feat(iot-assets): add edge gateway registry with one-time keys | Registra gateways Edge con claves de uso único. | 2026-11-08 |
| ichu-web-service | 2313f54 | feat: add validated partial cattle update resource | Define un recurso validado para actualizar parcialmente un animal. | 2026-11-13 |
| ichu-web-service | bbf3545 | feat: support atomic partial cattle updates | Implementa actualizaciones parciales atómicas del ganado. | 2026-11-13 |
| ichu-web-service | 0c7342e | feat: expose cattle patch endpoint by unique identifier | Expone el endpoint PATCH de ganado por identificador único. | 2026-11-13 |
| ichu-web-service | 8251d9c | feat(cattle-information): expose animal placements to trusted code | Expone ubicaciones de animales para integraciones autorizadas. | 2026-11-12 |
| ichu-web-service | c67f662 | feat(iot-assets): list open collar assignments for trusted callers | Lista asignaciones de collar abiertas para clientes confiables. | 2026-11-12 |
| ichu-web-service | ada0ae9 | feat(operations-monitoring): publish collar assignments to edge gateways | Publica asignaciones de collar hacia gateways Edge. | 2026-11-12 |
| ichu-web-service | 4b5f8c7 | feat: base controller and planning controllers (activities, calendar, campaigns and periods) added | Añade controladores base para actividades, calendario, campañas y periodos. | 2026-11-06 |
| ichu-web-service | 6a24522 | feat(planning): plan lot nutrition with ration changes | Planifica nutrición por lote y cambios de ración. | 2026-11-12 |
| ichu-web-service | c4c884d | feat(operations-monitoring): record reproductive events and history | Registra eventos reproductivos e historial asociado. | 2026-11-12 |
| ichu-web-service | 4addf07 | feat: expose herd and ranch monitoring reads for analytics | Provee lecturas de monitoreo de hato y rancho para analítica. | 2026-11-08 |
| ichu-web-service | d1018e6 | feat(dashboard-analytics): expose analytics REST endpoints | Expone endpoints REST para analítica del dashboard. | 2026-11-06 |
| ichu-web-service | bbb0d8d | feat(monitoring): authorize ranch operations through the IAM context facade | Autoriza operaciones sobre ranchos mediante la fachada IAM. | 2026-11-06 |
| ichu-web-service | d90693d | feat(monitoring): add EF Core repositories and entity configurations | Añade repositorios Entity Framework Core y configuración de entidades para monitoreo. | 2026-11-05 |
| ichu-web-service | 4dd2bcb | feat(monitoring): add command services | Añade servicios de comandos para operaciones de monitoreo. | 2026-11-05 |
| ichu-web-service | 3b15a51 | feat(monitoring): add query services | Añade servicios de consulta para operaciones de monitoreo. | 2026-11-05 |
| ichu-web-service | be74bfd | feat(monitoring): add REST controllers and service registration | Añade controladores REST y registro del contexto de monitoreo. | 2026-11-05 |
| ichu-web-service | 86a95ee | feat: add cattle and iot schemas and register both modules | Crea esquemas de ganado e IoT y registra ambos módulos. | 2026-11-07 |
| ichu-web-service | 885a8d6 | feat(shared): add the application database context with audit timestamps | Añade el contexto de base de datos compartido con marcas de auditoría. | 2026-11-06 |
| ichu-web-service | de4aca4 | ci: run unit and integration tests against postgresql | Configura CI para ejecutar pruebas unitarias y de integración con PostgreSQL. | 2026-11-09 |
| ichu-web-app | 9997c3f | feat(operations-monitoring): add methane alerts and two-level ranges | Añade alertas de metano con rangos de severidad de dos niveles. | 2026-11-14 |
| ichu-web-app | 79da639 | feat(operations-monitoring): show heart rate and methane index readings | Muestra lecturas de frecuencia cardiaca e índice de metano. | 2026-11-14 |
| ichu-web-app | 163d7c3 | revert(iot-assets): drop the water trough status and history | Revierte la visualización web del estado e historial de bebederos. | 2026-11-14 |
| ichu-web-app | 7997479 | feat(iot-assets): hide water troughs and water controllers from the web | Oculta bebederos y controladores de agua en la aplicación web. | 2026-11-14 |
| ichu-web-app | 8fac6e7 | fix(planning): call the lot, activity and campaign routes now served | Conecta la planificación con las rutas disponibles para lotes, actividades y campañas. | 2026-11-14 |
| ichu-web-app | 88c0cbc | feat(dashboard): read recent alerts, collars and lot temperature | Incorpora alertas recientes, collares y temperatura de lotes al dashboard. | 2026-11-13 |
| ichu-web-app | f80be83 | fix(iam): drop the head-count min attribute that blocked vets | Corrige el mínimo de tamaño de hato que impedía registrar veterinarios. | 2026-11-12 |
| ichu-web-app | 7f5e4d7 | fix(iam): let veterinarians register without ranch details | Permite que veterinarios se registren sin ingresar datos de rancho. | 2026-11-12 |
| ichu-web-app | 52789bd | fix(shared): revalidate the page served for every route | Revalida la página servida para cada ruta del sitio. | 2026-11-12 |
| ichu-web-app | 138f508 | fix(shared): wait for a sleeping api to start | Espera a que la API vuelva a estar disponible antes de iniciar solicitudes. | 2026-11-12 |
| ichu-web-app | 225f0b7 | fix(shared): unwrap leaflet from its production module | Ajusta Leaflet para su carga en el entorno de producción. | 2026-11-12 |
| ichu-web-app | bf8b6ff | build: deploy the web app to firebase hosting | Despliega la aplicación web en Firebase Hosting. | 2026-11-12 |
| ichu-web-app | 96312b0 | ci: build and test the web app on pull requests | Configura CI para compilar y probar la aplicación en Pull Requests. | 2026-11-12 |
| ichu-web-app | 0883f2b | fix(iam): harden session lifecycle and request handling | Refuerza el ciclo de vida de sesión y el manejo de solicitudes. | 2026-11-06 |
| ichu-web-app | 1e94738 | feat(planning): show each lot's nutrition plan and rumination | Muestra el plan nutricional de cada lote y sus datos de rumia. | 2026-11-12 |
| ichu-web-app | 119ac06 | feat(operations-monitoring): follow the reproductive history of females | Presenta el historial reproductivo de las hembras. | 2026-11-12 |
| ichu-web-app | a56e98c | feat(shared): expose animal sex and lot trends through acl facades | Expone sexo del animal y tendencias de lotes mediante fachadas ACL. | 2026-11-12 |
| ichu-web-app | f1ff78d | feat(shared): mark dated events on line charts | Marca eventos con fecha en los gráficos de líneas. | 2026-11-12 |
| ichu-web-app | 2c812d9 | feat(subscription-plans): contract plans per collar and pay with stripe | Permite contratar planes por collar y pagar con Stripe. | 2026-11-12 |
| ichu-web-app | 8c7146e | feat(subscription-plans): add plan, quote and subscription adapters | Añade adaptadores para planes, cotizaciones y suscripciones. | 2026-11-12 |
| ichu-web-app | 756db12 | feat(dashboard-analytics): show herd indicators, trends and reports | Presenta indicadores del hato, tendencias e informes. | 2026-11-11 |
| ichu-web-app | 72fc308 | feat(dashboard-analytics): add indicator, trend and report adapters | Integra adaptadores de indicadores, tendencias e informes. | 2026-11-11 |
| ichu-web-app | da1aa21 | feat(shared): expose lot members and upcoming work through acl facades | Comparte integrantes de lotes y actividades próximas con otros contextos. | 2026-11-11 |
| ichu-web-app | 77a713e | feat(operations-monitoring): keep the clinical history of each animal | Presenta el historial clínico de cada animal. | 2026-11-11 |
| ichu-web-app | b398a8c | feat(planning): plan campaigns, calendar work and withdrawal periods | Planifica campañas, actividades del calendario y periodos de retiro. | 2026-11-11 |
| ichu-web-app | db961e2 | feat(operations-monitoring): monitor the herd, alerts and grazing zones | Permite monitorear el hato, las alertas y las zonas de pastoreo. | 2026-11-11 |
| ichu-web-app | 2eb3560 | feat(operations-monitoring): add telemetry, alert and geofence adapters | Integra adaptadores de telemetría, alertas y geocercas. | 2026-11-11 |
| ichu-web-app | 0877476 | feat(iot-assets): manage devices, water troughs and edge gateways | Permite gestionar dispositivos, bebederos y gateways Edge. | 2026-11-11 |
| ichu-web-app | caf1cf1 | feat(cattle-information): manage the herd inventory, profiles and lots | Permite gestionar inventario, perfiles de animales y lotes. | 2026-11-11 |
| ichu-web-app | bf8ab58 | feat(cattle-information): add cattle and lot api adapters | Añade adaptadores API para animales y lotes. | 2026-11-11 |
| ichu-web-app | 3190a01 | feat(iam): request and decide herd advisories by ranch | Permite solicitar y decidir asesorías vinculadas a ranchos. | 2026-11-11 |
| ichu-web-app | dcad8bd | feat(iam): show ranches, access codes and the professional profile | Muestra ranchos, códigos de acceso y el perfil profesional. | 2026-11-11 |
| ichu-web-app | 736ea75 | feat(iam): find a ranch by its access code | Permite encontrar un rancho mediante su código de acceso. | 2026-11-11 |
| ichu-web-app | d5e5025 | feat(i18n): translate the account and advisory pages | Traduce las páginas de cuenta y asesorías. | 2026-11-11 |
| ichu-web-app | 22ae075 | feat(shared): add localized dates and a confirmation dialog | Añade fechas localizadas y un diálogo de confirmación. | 2026-11-11 |
| ichu-web-app | 5f7b8dc | feat(i18n): translate sign-in, registration and legal pages | Traduce inicio de sesión, registro y páginas legales. | 2026-11-11 |
| ichu-web-app | 0832831 | feat(shared): add the application shell and translated page titles | Añade el shell de la aplicación y títulos de página traducidos. | 2026-11-11 |
| ichu-web-app | 22af0b5 | refactor(iam): sign in with firebase only and scope advisories by ranch | Usa Firebase para autenticar y limita asesorías al rancho activo. | 2026-11-11 |
| ichu-web-app | b7e5041 | feat(i18n): add english and spanish runtime translations | Añade traducciones en tiempo de ejecución en inglés y español. | 2026-11-11 |
| ichu-web-app | 757222b | feat(iam): add Firebase authentication and account API adapters | Añade adaptadores de autenticación Firebase y API de cuenta. | 2026-11-06 |
| ichu-mobile-app | 4065dda | feat: authentication for client | Añade autenticación para el cliente móvil. | 2026-11-13 |
| ichu-mobile-app | 05d0abe | feat(iam): expose session-bound authorized ranch context | Expone el contexto de ranchos autorizados vinculado a la sesión. | 2026-11-12 |
| ichu-mobile-app | 19533fb | feat(iam): bind explicit ranch selection to validated sessions | Vincula la selección explícita de rancho con sesiones validadas. | 2026-11-12 |
| ichu-mobile-app | a2bed33 | feat(iam): add accessible authorized ranch selection screens | Añade pantallas accesibles para seleccionar un rancho autorizado. | 2026-11-12 |
| ichu-mobile-app | fea6555 | feat(iam): add secure account creation and reconciliation adapters | Añade adaptadores seguros para crear y reconciliar cuentas. | 2026-11-12 |
| ichu-mobile-app | 8b80924 | feat(iam): add localized account registration and verification flows | Incorpora registro localizado y verificación de cuenta. | 2026-11-12 |
| ichu-mobile-app | 7641636 | feat: herd advisory implemented | Define modelos de asesoría ganadera para el repositorio. | 2026-11-13 |
| ichu-mobile-app | aa5713a | feat: infrastructure herd advisory implemented | Implementa la integración de infraestructura para asesorías. | 2026-11-13 |
| ichu-mobile-app | cff299e | test: repository test updated with iam account authentication | Integra los flujos de asesoría por rancho en la app. | 2026-11-13 |
| ichu-mobile-app | 884cae0 | feat(cattle-information): adapt ranch-scoped animal reads | Adapta consultas de animales delimitadas por rancho. | 2026-11-12 |
| ichu-mobile-app | ce92a29 | feat(cattle-information): add accessible animal read views | Añade vistas accesibles de solo lectura para animales. | 2026-11-12 |
| ichu-mobile-app | 2396358 | feat(cattle-information): add animal management screens | Añade pantallas para gestionar animales. | 2026-11-13 |
| ichu-mobile-app | a7e7c41 | feat(cattle-information): send version-checked animal writes | Envía cambios de animales con control de versión. | 2026-11-13 |
| ichu-mobile-app | 1dd7522 | feat(operations-monitoring): adapt authorized latest telemetry reads | Adapta consultas autorizadas de telemetría reciente. | 2026-11-12 |
| ichu-mobile-app | 5277f17 | feat(operations-monitoring): add accessible monitoring snapshots | Añade vistas accesibles para resúmenes de monitoreo. | 2026-11-12 |
| ichu-mobile-app | 855409a | feat(operations-monitoring): present paginated telemetry history | Presenta historial de telemetría paginado. | 2026-11-13 |
| ichu-mobile-app | 55ee6cc | feat(operations-monitoring): define paginated ranch alert reads | Define consultas paginadas de alertas por rancho. | 2026-11-12 |
| ichu-mobile-app | 276fd26 | feat(operations-monitoring): fetch authorized ranch alert pages | Obtiene páginas de alertas del rancho autorizado. | 2026-11-12 |
| ichu-mobile-app | 63c8b22 | feat(operations-monitoring): add accessible alert event views | Añade vistas accesibles de eventos de alerta. | 2026-11-12 |
| ichu-mobile-app | f9a5278 | feat(operations-monitoring): add cloud alert acknowledgement | Permite registrar la atención de alertas en la nube. | 2026-11-13 |
| ichu-mobile-app | b37731e | feat(operations-monitoring): model synchronized edge alerts | Modela alertas sincronizadas desde Edge. | 2026-11-14 |
| ichu-mobile-app | 1e35c12 | feat(operations-monitoring): adapt authorized edge alert reads | Adapta consultas autorizadas de alertas Edge. | 2026-11-14 |
| ichu-mobile-app | 0dc89c6 | feat(operations-monitoring): fence edge reads by ranch session | Limita las consultas Edge a la sesión y rancho activos. | 2026-11-14 |
| ichu-mobile-app | 42a0dcc | feat(operations-monitoring): show edge alert read states | Muestra los estados de lectura de alertas Edge. | 2026-11-14 |
| ichu-mobile-app | 3bb0914 | feat(operations-monitoring): add edge alert account route | Añade la ruta de alertas Edge dentro de la cuenta. | 2026-11-14 |
| ichu-mobile-app | 771ba70 | feat(operations-monitoring): add field record domain model | Define el modelo de dominio para registros de campo. | 2026-11-13 |
| ichu-mobile-app | ade1a8e | feat(operations-monitoring): persist field records in preferences | Persiste registros de campo en las preferencias locales. | 2026-11-13 |
| ichu-mobile-app | ec02340 | feat(operations-monitoring): coordinate offline field record saves | Coordina el guardado local de eventos de campo. | 2026-11-13 |
| ichu-mobile-app | d581019 | feat(operations-monitoring): add localized field record page | Añade una pantalla localizada para registros de campo. | 2026-11-13 |
| ichu-mobile-app | 8099bf7 | feat(operations-monitoring): wire offline field records into app | Integra los registros de campo offline en la aplicación. | 2026-11-13 |
| ichu-mobile-app | 5d10b2d | feat(operations-monitoring): add authorized mobile sync transport | Añade transporte autorizado para sincronización móvil. | 2026-11-13 |
| ichu-mobile-app | 2a58548 | feat(operations-monitoring): synchronize pending field records | Sincroniza registros de campo pendientes. | 2026-11-13 |
| ichu-mobile-app | 79c3440 | feat(operations-monitoring): integrate waterer navigation | Integra la navegación hacia los bebederos. | 2026-11-14 |
| ichu-mobile-app | cbfe03e | feat(operations-monitoring): add waterer list and detail views | Añade vistas de lista y detalle de bebederos. | 2026-11-14 |
| ichu-mobile-app | b9cecf8 | feat(operations-monitoring): add paginated waterer history panel | Añade historial paginado de lecturas de agua. | 2026-11-14 |
| ichu-mobile-app | 584909c | feat(operations-monitoring): add waterer status widgets | Añade indicadores visuales del estado del bebedero. | 2026-11-14 |
| ichu-mobile-app | a43979a | feat(operations-monitoring): add session-bound waterer reads | Vincula las lecturas de bebederos con la sesión activa. | 2026-11-14 |
| ichu-mobile-app | 53035d6 | test(operations-monitoring): add waterer api contract coverage | Cubre los contratos API de bebederos con pruebas. | 2026-11-14 |
| ichu-mobile-app | f195f2d | test(operations-monitoring): cover edge alert route integration | Cubre con pruebas la integración de rutas de alertas Edge. | 2026-11-14 |
| ichu-mobile-app | 4eed777 | feat: align mobile clients with backend contracts | Alinea los clientes móviles con los contratos del backend. | 2026-11-14 |
| ichu-website | be9e6bd | chore: configura el repositorio | Configura la estructura inicial del repositorio. | 2026-10-28 |
| ichu-website | fa6b2ab | feat: agrega la portada y su estructura visual | Implementa la portada y su estructura visual. | 2026-10-28 |
| ichu-website | bbd08e1 | feat: habilita idioma e interacciones del sitio | Incorpora selector de idioma e interacciones del sitio. | 2026-10-28 |
| ichu-website | 7f4de18 | feat: añade páginas de funcionamiento y medios | Añade páginas de funcionamiento y contenido multimedia. | 2026-10-28 |
| ichu-website | a210501 | docs: documenta estructura y puesta en marcha | Documenta la estructura del proyecto y su puesta en marcha. | 2026-10-28 |
| ichu-website | a57bb22 | refactor(paths): use English names for pages and assets | Renombra páginas y recursos con nombres en inglés. | 2026-10-29 |
| ichu-website | c362812 | feat(i18n): add English and Spanish locale resources | Añade recursos de idioma en inglés y español. | 2026-10-29 |
| ichu-website | 0fc640f | fix(i18n): support standalone pages and nested routes | Adapta la localización a páginas independientes y rutas anidadas. | 2026-10-29 |
| ichu-website | 30f5a4f | feat(404): add a localized recovery page | Añade una página 404 localizada. | 2026-10-29 |
| ichu-website | 1c6cd4b | refactor(i18n): use semantic translation keys | Estandariza las claves de traducción con nombres semánticos. | 2026-10-29 |
| ichu-website | 0d5810d | ci(i18n): validate locale resources and references | Valida recursos de idioma y sus referencias mediante CI. | 2026-10-29 |
| ichu-website | 4b47ca8 | docs(i18n): document locale conventions | Documenta convenciones para los recursos de idioma. | 2026-10-29 |
| ichu-website | 944c66b | refactor(i18n): move locale catalogs to root directory | Traslada los catálogos de idioma al directorio raíz. | 2026-10-29 |
| ichu-website | af4b8fe | docs(website): document locale layout and directory policy | Documenta la estructura de idiomas y la política de directorios. | 2026-10-29 |
| ichu-website | f81ac9a | fix(navigation): close the drawer after contact actions | Cierra el menú lateral después de acciones de contacto. | 2026-10-30 |
| ichu-website | 47777e2 | fix(chat): prioritize selected and specific topics | Prioriza temas específicos en el chat de contacto. | 2026-10-30 |
| ichu-website | f7fbdf9 | fix(forms): validate phone digits and formatting | Valida los dígitos y el formato telefónico en los formularios. | 2026-10-30 |
| ichu-website | b19abff | fix(layout): prevent overflow on narrow screens | Evita desbordamientos de diseño en pantallas estrechas. | 2026-10-30 |
| ichu-website | 55bbd40 | fix(a11y): add main headings to secondary pages | Añade encabezados principales accesibles a las páginas secundarias. | 2026-10-30 |
| ichu-website | 27ab5dc | fix(docs): clarify WhatsApp contact form behavior | Aclara el comportamiento del formulario de contacto por WhatsApp. | 2026-10-30 |
| ichu-website | 167fa6a | refactor(i18n): simplify locale rendering and validation | Simplifica el renderizado de idiomas y su validación. | 2026-10-30 |
| ichu-website | 58faa92 | refactor(interactions): reuse page state and response handlers | Reutiliza el estado de página y los manejadores de respuesta. | 2026-10-30 |
| ichu-website | 243d378 | fix(partials): resolve shared links from the site root | Corrige la resolución de enlaces compartidos desde la raíz del sitio. | 2026-10-30 |
| ichu-website | dc18d3b | refactor(ui): reuse shared layout and stylesheet | Reutiliza la estructura y la hoja de estilos comunes. | 2026-10-30 |
| ichu-website | 6cccaad | refactor(dom): standardize element IDs in kebab-case | Estandariza los identificadores de elementos del DOM. | 2026-10-30 |
| ichu-website | c305a9b | fix(i18n): keep image alt fallback in English | Mantiene en inglés el texto alternativo cuando falta una traducción. | 2026-10-30 |
| ichu-website | fcb2b04 | fix(rendering): keep content visible when scripts fail | Mantiene visible el contenido cuando fallan los scripts. | 2026-11-06 |
| ichu-website | d9f5b97 | fix(partials): resolve shared components from page base | Resuelve componentes compartidos desde la ruta base de cada página. | 2026-11-06 |
| ichu-website | 3a4db83 | ci: enforce git flow branches and conventional commits | Configura CI para ramas Gitflow y commits Conventional. | 2026-11-07 |
| ichu-website | e952fa8 | fix(seo): add keywords meta tag to every page | Añade metadatos de palabras clave SEO a todas las páginas. | 2026-11-07 |
| ichu-website | 0b8a2ea | ci: validate only release branch commits on release pull requests | Limita la validación de commits a la rama release en sus pull requests. | 2026-11-07 |
| ichu-website | b70cfc2 | ci: enforce commit conventions from their adoption date | Aplica la convención de commits desde su fecha de adopción. | 2026-11-07 |
| ichu-website | 6c82be2 | fix(assets): publish shared fragments on GitHub Pages | Publica fragmentos compartidos en GitHub Pages. | 2026-11-13 |
| ichu-website | 2a68500 | fix(layout): resolve recovery assets under the Pages project path | Corrige las rutas de recursos de recuperación bajo la ruta del proyecto Pages. | 2026-11-13 |
| ichu-website | 10513a6 | refactor(layout): keep recovery navigation in shared scripts | Centraliza la navegación de recuperación en los scripts compartidos. | 2026-11-14 |
| ichu-website | 1329a2e | fix: replace media video with team placeholder | Sustituye el video de medios por un marcador del equipo. | 2026-11-14 |
| ichu-website | 32be741 | feat: update team video content in english | Actualiza el contenido del video del equipo en inglés. | 2026-11-14 |
| ichu-website | 3197ba1 | feat: update video content in spanish | Actualiza el contenido del video del equipo en español. | 2026-11-14 |
| ichu-website | f5b8b69 | feat: style disabled media links | Aplica estilos a los enlaces multimedia deshabilitados. | 2026-11-14 |
| ichu-website | de0ae91 | docs(contributing): document the team Gitflow workflow | Documenta el flujo Gitflow del equipo. | 2026-10-29 |
| ichu-edge-service | 2a585b3 | Merge pull request #14 from five-smart-farm-creators/feature/collar-and-panel-scope | Integra en develop el PR sobre el alcance del collar y el panel de alertas. | 2026-11-14 |
| ichu-edge-service | b7307a6 | docs: limit the edge scope to the collar and the alert panel | Delimita el alcance de Edge al collar y al panel de alertas. | 2026-11-14 |
| ichu-edge-service | ba444a8 | Merge pull request #13 from five-smart-farm-creators/feature/methane-alerts | Integra en develop el PR de alertas de metano. | 2026-11-14 |
| ichu-edge-service | 86cc9b0 | feat(monitoring): raise methane alerts and escalate to critical levels | Genera alertas de metano y escala su severidad hasta el nivel crítico. | 2026-11-14 |
| ichu-edge-service | 4e4473d | Merge pull request #12 from five-smart-farm-creators/feature/heart-rate-and-methane | Integra en develop el PR de lecturas de frecuencia cardiaca e índice de metano. | 2026-11-14 |
| ichu-edge-service | 112eaa9 | feat(monitoring): accept heart rate and methane index readings | Acepta lecturas de frecuencia cardiaca e índice de metano. | 2026-11-14 |
| ichu-edge-service | ab11b0a | Merge pull request #11 from five-smart-farm-creators/feature/local-e2e-guide | Integra en develop la guía de demostración end-to-end local. | 2026-11-13 |
| ichu-edge-service | c60215f | docs: add a local end-to-end demo guide with troubleshooting | Añade una guía local de demostración end-to-end con solución de problemas. | 2026-11-13 |
| ichu-edge-service | fb5ad72 | Merge pull request #10 from five-smart-farm-creators/feature/collar-simulator | Integra en develop el simulador de collar para pruebas end-to-end locales. | 2026-11-13 |
| ichu-edge-service | fe94df5 | docs: explain how to run the collar simulator | Explica cómo ejecutar el simulador de collar. | 2026-11-13 |
| ichu-edge-service | ecb5cd0 | feat(tools): add a collar simulator for local end-to-end tests | Añade un simulador de collar para pruebas end-to-end locales. | 2026-11-13 |
| ichu-edge-service | 0322f28 | Merge pull request #9 from five-smart-farm-creators/feature/measurement-validity | Integra en develop la validación de mediciones y geocercas según precisión. | 2026-11-12 |
| ichu-edge-service | b86bbfe | docs: document sensor failures and accuracy-aware geofences | Documenta fallos de sensores y geocercas que consideran la precisión. | 2026-11-12 |
| ichu-edge-service | 3576156 | feat(monitoring): accept per-field sensor failures and gps accuracy | Registra fallos por sensor y precisión GPS para cada medición. | 2026-11-12 |
| ichu-edge-service | 52e3517 | Merge pull request #8 from five-smart-farm-creators/feature/device-assignments | Integra en develop la asignación de dispositivos. | 2026-11-12 |
| ichu-edge-service | 18bcaa2 | docs: document collar assignments and collar registration | Documenta la asignación y el registro de collares. | 2026-11-12 |
| ichu-edge-service | 4445f69 | feat(iam): register cloud collars from the command line | Permite registrar collares en la nube mediante la CLI. | 2026-11-12 |
| ichu-edge-service | 0866d1a | feat(monitoring): refresh collar assignments from the cloud | Actualiza desde la nube las asignaciones de collares. | 2026-11-12 |
| ichu-edge-service | e99794b | Merge pull request #7 from five-smart-farm-creators/feature/sync-worker | Integra en develop el worker de sincronización. | 2026-11-12 |
| ichu-edge-service | 9a1dfac | docs: document periodic synchronization and bounded retries | Documenta la sincronización periódica y los reintentos acotados. | 2026-11-12 |
| ichu-edge-service | 515eaac | feat(monitoring): add the periodic synchronizer command | Añade un comando de sincronización periódica. | 2026-11-12 |
| ichu-edge-service | d3a7730 | feat(monitoring): retry conflicts and isolate refused batches | Reintenta conflictos y separa los lotes rechazados. | 2026-11-12 |
| ichu-edge-service | 3c5b00a | Merge pull request #6 from five-smart-farm-creators/feature/cloud-configuration | Integra en develop la configuración de la nube. | 2026-11-12 |
| ichu-edge-service | e644e5b | ci: run the test suite on pull requests | Ejecuta la suite de pruebas en pull requests. | 2026-11-12 |
| ichu-edge-service | 6cd0d5f | build(persistence): run sqlite in wal mode | Configura SQLite en modo WAL para la persistencia. | 2026-11-12 |
| ichu-edge-service | ff1c116 | Merge pull request #5 from five-smart-farm-creators/feature/gateway-key-format | Integra en develop el formato de claves de gateway. | 2026-11-08 |
| ichu-edge-service | 0191d26 | refactor(config): derive the gateway id from the issued key | Deriva el ID del gateway a partir de la clave emitida. | 2026-11-12 |
| ichu-edge-service | e4ee5ed | docs: document the backend gateway key format | Documenta el formato de la clave de gateway del backend. | 2026-11-08 |
| ichu-edge-service | 7b3f6b3 | Merge pull request #2 from five-smart-farm-creators/feature/telemetry-monitoring | Integra en develop el monitoreo de telemetría. | 2026-11-07 |
| ichu-edge-service | d23f7ab | docs: document edge architecture, api contract and decisions | Documenta la arquitectura Edge, el contrato API y las decisiones técnicas. | 2026-11-07 |
| ichu-edge-service | 12eb506 | test(monitoring): cover cloud synchronization outcomes | Prueba los resultados de sincronización con la nube. | 2026-11-07 |
| ichu-edge-service | f8fba66 | feat(monitoring): ingest telemetry and sync pending records | Ingiere telemetría y sincroniza registros pendientes. | 2026-11-07 |
| ichu-edge-service | f315b13 | feat(monitoring): persist readings, alerts and cached rules | Persiste lecturas, alertas y reglas en caché. | 2026-11-07 |
| ichu-edge-service | b9654bd | feat(monitoring): evaluate thresholds and geofences at the edge | Evalúa umbrales y geocercas localmente en Edge. | 2026-11-07 |
| ichu-edge-service | 7e5620d | feat(monitoring): add telemetry reading and alert domain model | Define el modelo de dominio para lecturas y alertas. | 2026-11-07 |
| ichu-edge-service | b18b590 | Merge pull request #1 from five-smart-farm-creators/feature/device-authentication | Integra en develop la autenticación de dispositivos. | 2026-11-07 |
| ichu-edge-service | 3e03bdb | feat(iam): persist devices and expose device authentication | Persiste dispositivos y expone su autenticación. | 2026-11-07 |
| ichu-edge-service | 5240f7d | feat(iam): add device aggregate with salted api credentials | Añade un agregado de dispositivo con credenciales API cifradas con sal. | 2026-11-07 |
| ichu-edge-service | 3a34ee1 | build(config): add environment settings and shared sqlite database | Configura las variables de entorno y una base de datos SQLite compartida. | 2026-11-07 |
| ichu-edge-service | 01eae1a | chore: initialize repository with contribution standards | Inicializa el repositorio con estándares de contribución. | 2026-11-07 |
| ichu-cattle-band-embedded-app | c6ca890 | docs: link the published wokwi project | Enlaza el proyecto publicado de Wokwi. | 2026-11-15 |
| ichu-cattle-band-embedded-app | bd4f1bd | refactor: read the collar device id from the secrets file | Lee el identificador del collar desde el archivo de secretos. | 2026-11-15 |
| ichu-cattle-band-embedded-app | e0f988a | chore(release): prepare v0.1.1 | Prepara la versión v0.1.1. | 2026-11-14 |
| ichu-cattle-band-embedded-app | a7830ef | ci: run the collar firmware against a real edge api in wokwi | Ejecuta el firmware del collar contra un Edge API real en Wokwi. | 2026-11-14 |
| ichu-cattle-band-embedded-app | c4ce846 | chore(release): prepare v0.1.0 | Prepara la versión v0.1.0. | 2026-11-14 |
| ichu-cattle-band-embedded-app | 5c1dbbd | ci: simulate the collar sensors in wokwi ci | Simula los sensores del collar en Wokwi CI. | 2026-11-14 |
| ichu-cattle-band-embedded-app | baa875e | docs(readme): note the pulse sampling gap during blocking calls | Documenta el hueco de muestreo del pulso durante las llamadas bloqueantes. | 2026-11-14 |
| ichu-cattle-band-embedded-app | d78b3a0 | chore(wokwi): add the pulse sensor chip and the mq-2 gas sensor | Añade a Wokwi el chip del sensor de pulso y el sensor de gas MQ-2. | 2026-11-14 |
| ichu-cattle-band-embedded-app | a40f5a7 | feat(sensors): add heart rate and methane index readings | Añade lecturas de frecuencia cardiaca e índice de metano. | 2026-11-14 |
| ichu-cattle-band-embedded-app | 8f2b68c | fix(wokwi): commit the compiled gps chip so a fresh clone simulates it | Incluye el chip GPS compilado para que un clon nuevo lo simule. | 2026-11-14 |
| ichu-cattle-band-embedded-app | fc633f9 | fix(telemetry): report out-of-range temperature as an invalid reason | Reporta la temperatura fuera de rango como motivo inválido. | 2026-11-13 |
| ichu-cattle-band-embedded-app | f2cb5e0 | chore: start the wokwi temperature sensor at body temperature | Inicia el sensor de temperatura de Wokwi en temperatura corporal. | 2026-11-13 |
| ichu-cattle-band-embedded-app | 135fa03 | docs: document secrets, the nvs queue and invalid readings | Documenta los secretos, la cola en NVS y las lecturas inválidas. | 2026-11-13 |
| ichu-cattle-band-embedded-app | f3c3ea5 | ci: compile the firmware on every pull request | Compila el firmware en cada pull request. | 2026-11-13 |
| ichu-cattle-band-embedded-app | a22a7f0 | feat(telemetry): persist the queue and report failed sensors | Persiste la cola de envío e informa los sensores que fallan. | 2026-11-13 |
| ichu-cattle-band-embedded-app | f8d2bb2 | feat(config): move device secrets to a git-ignored header | Mueve los secretos del dispositivo a un encabezado ignorado por Git. | 2026-11-13 |
| ichu-cattle-band-embedded-app | 4175556 | docs: document the collar firmware | Documenta el firmware del collar. | 2026-11-09 |
| ichu-cattle-band-embedded-app | 4aab8e2 | feat(simulation): add the wokwi circuit and gps chip | Añade el circuito de Wokwi y el chip GPS. | 2026-11-09 |
| ichu-cattle-band-embedded-app | aca0e19 | feat(connectivity): send readings over ble or wi-fi http | Envía lecturas por BLE o por HTTP sobre Wi-Fi. | 2026-11-09 |
| ichu-cattle-band-embedded-app | 6115b01 | feat(sensors): read temperature, motion, position and battery | Lee temperatura, movimiento, posición y batería. | 2026-11-09 |
| ichu-cattle-band-embedded-app | b1fd284 | feat(telemetry): add the reading model, activity index and buffer | Añade el modelo de lectura, el índice de actividad y el búfer. | 2026-11-09 |
| ichu-alert-panel-embedded-app | 8243b08 | docs: link the published wokwi project | Enlaza el proyecto publicado de Wokwi. | 2026-11-15 |
| ichu-alert-panel-embedded-app | 4f49e27 | chore(release): prepare v0.1.1 | Prepara la versión v0.1.1. | 2026-11-14 |
| ichu-alert-panel-embedded-app | b5aa932 | ci: set the edge database path inside a step | Define la ruta de la base de datos del Edge dentro de un paso del flujo. | 2026-11-14 |
| ichu-alert-panel-embedded-app | 3dc8eab | ci: run the panel against a real edge api in wokwi | Ejecuta el panel contra un Edge API real en Wokwi. | 2026-11-14 |
| ichu-alert-panel-embedded-app | d872f6c | ci: simulate the offline panel in wokwi on every pull request | Simula el panel sin Edge en Wokwi en cada pull request. | 2026-11-14 |
| ichu-alert-panel-embedded-app | afe7180 | chore(release): prepare v0.1.0 | Prepara la versión v0.1.0. | 2026-11-14 |
| ichu-alert-panel-embedded-app | f8c9fec | docs: document the alert panel firmware | Documenta el firmware del panel de alertas. | 2026-11-13 |
| ichu-alert-panel-embedded-app | f6f2264 | ci: compile the panel firmware on every pull request | Compila el firmware del panel en cada pull request. | 2026-11-13 |
| ichu-alert-panel-embedded-app | 17798a2 | feat: show edge alerts on the ranch alert panel | Muestra en el panel las alertas del Edge. | 2026-11-13 |

#### 6.2.2.5. Testing Suite Evidence for Sprint Review

La identificación y registro de los commits incluyen cambios a pruebas unitarias e integración; componentes de soporte, fixtures, mocks y stubs; configuración o CI que habilita pruebas; y guías explícitas de pruebas locales. Los merges se incluyen cuando su diff respecto al primer padre incorpora o modifica artefactos de testing. La rama se informa cuando puede inferirse del mensaje o de la relación con un merge; las celdas vacías indican que el historial no permite determinarla con suficiente certeza.

| Repositorio | Rama | ID de Commit | Mensaje | Fecha |
|---|---|---|---|---|
| ichu-web-service | feature/methane-alerts | a9a36f2 | Merge pull request #54 from five-smart-farm-creators/feature/methane-alerts | 2026-11-14 |
| ichu-web-service | feature/methane-alerts | 7052e84 | feat(monitoring): add methane alerts and critical threshold levels | 2026-11-14 |
| ichu-web-service | feature/heart-rate-and-methane | 05b1c26 | Merge pull request #51 from five-smart-farm-creators/feature/heart-rate-and-methane | 2026-11-14 |
| ichu-web-service | bugfix/water-trough-error-messages | 87f5f1f | Merge branch 'bugfix/water-trough-error-messages' into feature/heart-rate-and-methane | 2026-11-14 |
| ichu-web-service | feature/heart-rate-and-methane | 8ae5aa6 | feat(monitoring): record heart rate and methane index readings | 2026-11-14 |
| ichu-web-service | fix/rest-endpoint-paths | b96dacb | Merge pull request #50 from five-smart-farm-creators/fix/rest-endpoint-paths | 2026-11-14 |
| ichu-web-service |  | d7540f3 | feat: update api contract test | 2026-11-14 |
| ichu-web-service |  | 04c0ebf | fix: update water monitoring openapi contract tests | 2026-11-14 |
| ichu-web-service |  | f94a225 | feat: change iot water monitoring facade | 2026-11-14 |
| ichu-web-service |  | 2369ddc | fix: update planning api regression tests | 2026-11-14 |
| ichu-web-service |  | b9f0faa | fix: update planned activity regression tests | 2026-11-14 |
| ichu-web-service | fix/rest-endpoint-paths | 18f2883 | Merge pull request #49 from five-smart-farm-creators/fix/rest-endpoint-paths | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 12a1cfc | fix: add missing lot lookup method to test double | 2026-11-13 |
| ichu-web-service | develop | a986f58 | Merge pull request #48 from five-smart-farm-creators/develop | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 1420d94 | fix: verify reviewed openapi contracts and compatibility routes | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 4a03d16 | fix: verify calendar requests require both time bounds | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 8ca2059 | fix: verify lot permissions and openapi contract | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 5ec4cca | fix: verify lot criterion normalization and length limits | 2026-11-13 |
| ichu-web-service | bugfix/planning | 36fb6de | Merge pull request #47 from five-smart-farm-creators/bugfix/planning | 2026-11-13 |
| ichu-web-service | develop | a0ac5fe | Merge remote-tracking branch 'origin/develop' into fix/planning | 2026-11-13 |
| ichu-web-service |  | 2554bc8 | test(planning): update nutrition plan routes | 2026-11-13 |
| ichu-web-service |  | 5965e58 | test: planning services integral test update | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 5d43f91 | fix: verify partial cattle updates and concurrent requests | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | f7114ed | fix: verify cattle patch permissions and save behavior | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 3abc9a8 | fix: verify atomic cattle updates and stage history | 2026-11-13 |
| ichu-web-service | fix/rest-endpoint-paths | 67c387a | fix: add regression coverage for swagger quotes and bearer authorization | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | e87c8e5 | fix: verify veterinary access permissions and request conflicts | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | ccd8570 | fix: use explicit access request routes in acceptance scenarios | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | fa29e57 | fix: use veterinary access request routes in test setup | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | 61e51fa | fix: verify quotes do not create subscriptions or start checkout | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | 2ce4ecf | fix: verify quote pricing equivalence and parameter validation | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | 5d41bb9 | fix: use quotes endpoint in subscription acceptance scenarios | 2026-11-12 |
| ichu-web-service | fix/rest-endpoint-paths | d3a4672 | fix: use quotes endpoint when preparing subscriptions | 2026-11-12 |
| ichu-web-service | feature/edge-device-assignments | 8e92053 | Merge pull request #46 from five-smart-farm-creators/feature/edge-device-assignments | 2026-11-12 |
| ichu-web-service |  | ada0ae9 | feat(operations-monitoring): publish collar assignments to edge gateways | 2026-11-12 |
| ichu-web-service |  | c67f662 | feat(iot-assets): list open collar assignments for trusted callers | 2026-11-12 |
| ichu-web-service |  | 8251d9c | feat(cattle-information): expose animal placements to trusted code | 2026-11-12 |
| ichu-web-service | feature/reproduction-and-nutrition | b79619a | Merge pull request #43 from five-smart-farm-creators/feature/reproduction-and-nutrition | 2026-11-12 |
| ichu-web-service | feature/reproduction-and-nutrition | 6a24522 | feat(planning): plan lot nutrition with ration changes | 2026-11-12 |
| ichu-web-service | feature/reproduction-and-nutrition | c4c884d | feat(operations-monitoring): record reproductive events and history | 2026-11-12 |
| ichu-web-service | feature/itemized-checkout | f870149 | Merge pull request #42 from five-smart-farm-creators/feature/itemized-checkout | 2026-11-12 |
| ichu-web-service | feature/itemized-checkout | cb2e412 | feat(subscription-plans): itemize checkout by collar and annual fee | 2026-11-12 |
| ichu-web-service | bugfix/pending-account-activation-conflict | ddbb584 | Merge pull request #41 from five-smart-farm-creators/bugfix/pending-account-activation-conflict | 2026-11-11 |
| ichu-web-service | bugfix/pending-account-activation-conflict | 9d78134 | fix(iam): tolerate parallel activation of a pending account | 2026-11-11 |
| ichu-web-service | feature/ranch-display-details | 3c4daaf | Merge pull request #40 from five-smart-farm-creators/feature/ranch-display-details | 2026-11-11 |
| ichu-web-service | feature/ranch-display-details | 658a010 | feat(iam): find a ranch by its access code | 2026-11-11 |
| ichu-web-service | feature/ranch-display-details | 7235aa7 | feat(iam): return ranch details in the account ranches | 2026-11-11 |
| ichu-web-service | feature/ranch-display-details | 600d67d | feat(iam): issue a unique access code for each ranch | 2026-11-11 |
| ichu-web-service | feature/render-deployment | 05c1ba6 | Merge pull request #37 from five-smart-farm-creators/feature/render-deployment | 2026-11-10 |
| ichu-web-service | feature/render-deployment | b8dc73f | build(shared): deploy the api to render with docker | 2026-11-10 |
| ichu-web-service | feature/stripe-checkout | 1b1bd7b | Merge pull request #36 from five-smart-farm-creators/feature/stripe-checkout | 2026-11-10 |
| ichu-web-service | feature/stripe-checkout | 63000ce | feat(subscription-plans): pay subscriptions with stripe checkout | 2026-11-10 |
| ichu-web-service | feature/development-demo-account | 8448034 | Merge pull request #35 from five-smart-farm-creators/feature/development-demo-account | 2026-11-10 |
| ichu-web-service | feature/development-demo-account | 4cc0ac6 | feat(iam): seed a development demo account for a firebase user | 2026-11-10 |
| ichu-web-service | feature/ranch-scoped-routes | 36503e7 | Merge pull request #34 from five-smart-farm-creators/feature/ranch-scoped-routes | 2026-11-10 |
| ichu-web-service | feature/ranch-scoped-routes | 0d9e8d2 | refactor(shared)!: scope ranch resources under the ranch route | 2026-11-10 |
| ichu-web-service | feature/iam-alignment | e477fd1 | Merge pull request #33 from five-smart-farm-creators/feature/iam-alignment | 2026-11-10 |
| ichu-web-service | feature/iam-alignment | b5af21b | refactor(iam): align with shared patterns and localize failures | 2026-11-09 |
| ichu-web-service | feature/bdd-acceptance-tests | 4203f33 | Merge pull request #32 from five-smart-farm-creators/feature/bdd-acceptance-tests | 2026-11-09 |
| ichu-web-service | feature/bdd-acceptance-tests | df4383f | test(shared): add gherkin acceptance tests for the report user stories | 2026-11-09 |
| ichu-web-service | feature/api-integration-tests | a8ea9e1 | Merge pull request #31 from five-smart-farm-creators/feature/api-integration-tests | 2026-11-09 |
| ichu-web-service | feature/api-integration-tests | de4aca4 | ci: run unit and integration tests against postgresql | 2026-11-09 |
| ichu-web-service | feature/api-integration-tests | 5f5ce4e | test(shared): add http integration tests for every bounded context | 2026-11-09 |
| ichu-web-service | feature/demo-monitoring-rules | 6a61140 | Merge pull request #30 from five-smart-farm-creators/feature/demo-monitoring-rules | 2026-11-09 |
| ichu-web-service | feature/demo-monitoring-rules | e6f5d56 | feat(operations-monitoring): seed demonstration monitoring rules | 2026-11-08 |
| ichu-web-service | feature/analytics-wiring | f9ddb93 | Merge pull request #27 from five-smart-farm-creators/feature/analytics-wiring | 2026-11-08 |
| ichu-web-service | feature/analytics-wiring | 3e8f58c | refactor(dashboard-analytics): align with shared patterns and wire data | 2026-11-08 |
| ichu-web-service | feature/analytics-wiring | 4addf07 | feat: expose herd and ranch monitoring reads for analytics | 2026-11-08 |
| ichu-web-service | feature/planning-alignment | 5d2e59d | Merge pull request #24 from five-smart-farm-creators/feature/planning-alignment | 2026-11-08 |
| ichu-web-service | feature/planning-alignment | ae8516d | refactor(planning): align with shared patterns and wire contexts | 2026-11-08 |
| ichu-web-service | feature/planning-alignment | c36dd52 | feat(operations-monitoring): expose clinical interventions to planning | 2026-11-08 |
| ichu-web-service | feature/edge-gateway-registry | c1616bd | Merge pull request #23 from five-smart-farm-creators/feature/edge-gateway-registry | 2026-11-08 |
| ichu-web-service | feature/edge-gateway-registry | e607106 | feat(operations-monitoring): resolve cattle and devices via facades | 2026-11-08 |
| ichu-web-service | feature/edge-gateway-registry | d451ff9 | feat(iot-assets): add edge gateway registry with one-time keys | 2026-11-08 |
| ichu-web-service | feature/operations-monitoring-quality | 4775158 | Merge pull request #22 from five-smart-farm-creators/feature/operations-monitoring-quality | 2026-11-07 |
| ichu-web-service | feature/operations-monitoring-quality | 48e54a0 | test(operations-monitoring): cover alerts, rules, readings and sync | 2026-11-07 |
| ichu-web-service | feature/cattle-iot-wiring | 92bc2f2 | Merge pull request #21 from five-smart-farm-creators/feature/cattle-iot-wiring | 2026-11-07 |
| ichu-web-service | feature/cattle-iot-wiring | 40c0c9d | test: cover cattle, iot rules and module composition | 2026-11-07 |
| ichu-web-service | feature/subscription-plans | bc4bfa2 | Merge pull request #20 from five-smart-farm-creators/feature/subscription-plans | 2026-11-07 |
| ichu-web-service | feature/subscription-plans | c6341cb | test(subscription-plans): cover pricing, lifecycle and requests | 2026-11-07 |
| ichu-web-service |  | 3225a19 | build: swashbuckle package for swagger ui (endpoint test) | 2026-11-06 |
| ichu-web-service |  | dbbe333 | chore: initial commit | 2026-10-23 |
| ichu-web-app | feature/hide-water-troughs | 16ca591 | Merge pull request #24 from five-smart-farm-creators/feature/hide-water-troughs | 2026-11-14 |
| ichu-web-app | feature/hide-water-troughs | 7997479 | feat(iot-assets): hide water troughs and water controllers from the web | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 9961b2d | Merge pull request #23 from five-smart-farm-creators/feature/heart-rate-and-routes | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 163d7c3 | revert(iot-assets): drop the water trough status and history | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 9997c3f | feat(operations-monitoring): add methane alerts and two-level ranges | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 3a3cc2b | feat(iot-assets): show water trough status and its reading history | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 79da639 | feat(operations-monitoring): show heart rate and methane index readings | 2026-11-14 |
| ichu-web-app | feature/heart-rate-and-routes | 8fac6e7 | fix(planning): call the lot, activity and campaign routes now served | 2026-11-14 |
| ichu-web-app | feature/visual-redesign | 06e5e3f | Merge pull request #20 from five-smart-farm-creators/feature/visual-redesign | 2026-11-13 |
| ichu-web-app | feature/visual-redesign | b3b70dd | feat(dashboard): add toned cards, period chips and overview panels | 2026-11-13 |
| ichu-web-app | feature/visual-redesign | 88c0cbc | feat(dashboard): read recent alerts, collars and lot temperature | 2026-11-13 |
| ichu-web-app | feature/visual-redesign | a332319 | feat(ui): add puna tokens, dark theme and dialog motion | 2026-11-12 |
| ichu-web-app | bugfix/register-head-count-min | 32d7b8b | Merge pull request #19 from five-smart-farm-creators/bugfix/register-head-count-min | 2026-11-12 |
| ichu-web-app | bugfix/register-head-count-min | f80be83 | fix(iam): drop the head-count min attribute that blocked vets | 2026-11-12 |
| ichu-web-app | bugfix/hosting-html-cache | 432031c | Merge pull request #18 from five-smart-farm-creators/bugfix/hosting-html-cache | 2026-11-12 |
| ichu-web-app | bugfix/hosting-html-cache | 7f5e4d7 | fix(iam): let veterinarians register without ranch details | 2026-11-12 |
| ichu-web-app | bugfix/leaflet-production-import | f756d4c | Merge pull request #17 from five-smart-farm-creators/bugfix/leaflet-production-import | 2026-11-12 |
| ichu-web-app | bugfix/leaflet-production-import | 225f0b7 | fix(shared): unwrap leaflet from its production module | 2026-11-12 |
| ichu-web-app | feature/release-hardening | 96d49a2 | Merge pull request #15 from five-smart-farm-creators/feature/release-hardening | 2026-11-12 |
| ichu-web-app | feature/release-hardening | 96312b0 | ci: build and test the web app on pull requests | 2026-11-12 |
| ichu-web-app | feature/release-hardening | d03c6a7 | fix(i18n): pluralize counts and translate the date picker | 2026-11-12 |
| ichu-web-app | feature/release-hardening | 7009857 | perf(iam): load the firebase sdk on demand | 2026-11-12 |
| ichu-web-app | feature/reproduction-and-nutrition | cd3cb1e | Merge pull request #14 from five-smart-farm-creators/feature/reproduction-and-nutrition | 2026-11-12 |
| ichu-web-app | feature/reproduction-and-nutrition | 1e94738 | feat(planning): show each lot's nutrition plan and rumination | 2026-11-12 |
| ichu-web-app | feature/reproduction-and-nutrition | 119ac06 | feat(operations-monitoring): follow the reproductive history of females | 2026-11-12 |
| ichu-web-app | feature/reproduction-and-nutrition | a56e98c | feat(shared): expose animal sex and lot trends through acl facades | 2026-11-12 |
| ichu-web-app | feature/reproduction-and-nutrition | f1ff78d | feat(shared): mark dated events on line charts | 2026-11-12 |
| ichu-web-app | feature/subscription-plans | cc6c6e9 | Merge pull request #13 from five-smart-farm-creators/feature/subscription-plans | 2026-11-12 |
| ichu-web-app | feature/subscription-plans | 2c812d9 | feat(subscription-plans): contract plans per collar and pay with stripe | 2026-11-12 |
| ichu-web-app | feature/subscription-plans | 8c7146e | feat(subscription-plans): add plan, quote and subscription adapters | 2026-11-12 |
| ichu-web-app | feature/subscription-plans | f3178b6 | refactor(shared): share the pdf libraries and expose the account email | 2026-11-12 |
| ichu-web-app | feature/subscription-plans | c7d4cf5 | feat(iam): change the account password | 2026-11-12 |
| ichu-web-app | feature/dashboard-analytics | 9093d06 | Merge pull request #12 from five-smart-farm-creators/feature/dashboard-analytics | 2026-11-11 |
| ichu-web-app | feature/dashboard-analytics | 756db12 | feat(dashboard-analytics): show herd indicators, trends and reports | 2026-11-11 |
| ichu-web-app | feature/dashboard-analytics | 72fc308 | feat(dashboard-analytics): add indicator, trend and report adapters | 2026-11-11 |
| ichu-web-app | feature/dashboard-analytics | da1aa21 | feat(shared): expose lot members and upcoming work through acl facades | 2026-11-11 |
| ichu-web-app | feature/dashboard-analytics | 9d83d72 | feat(shared): add bar charts and blob downloads | 2026-11-11 |
| ichu-web-app | feature/health-and-planning | 98cc952 | Merge pull request #11 from five-smart-farm-creators/feature/health-and-planning | 2026-11-11 |
| ichu-web-app | feature/health-and-planning | 77a713e | feat(operations-monitoring): keep the clinical history of each animal | 2026-11-11 |
| ichu-web-app | feature/health-and-planning | b398a8c | feat(planning): plan campaigns, calendar work and withdrawal periods | 2026-11-11 |
| ichu-web-app | feature/health-and-planning | 7db1bd3 | feat(planning): add campaign, activity and withdrawal adapters | 2026-11-11 |
| ichu-web-app | feature/health-and-planning | 5b0ad05 | refactor(shared): share bounded concurrency and date-time input | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | b65fa19 | Merge pull request #10 from five-smart-farm-creators/feature/operations-monitoring | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | 8fc48c4 | refactor(operations-monitoring): draw geofences on openstreetmap | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | 8e31c18 | refactor(shared): load leaflet maps instead of google maps | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | db961e2 | feat(operations-monitoring): monitor the herd, alerts and grazing zones | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | 2eb3560 | feat(operations-monitoring): add telemetry, alert and geofence adapters | 2026-11-11 |
| ichu-web-app | feature/operations-monitoring | 2ffb50b | feat(shared): load google maps and line charts on demand | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | 04c8508 | Merge pull request #9 from five-smart-farm-creators/feature/cattle-and-devices | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | 0877476 | feat(iot-assets): manage devices, water troughs and edge gateways | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | cada385 | feat(cattle-information): expose lot summaries to other contexts | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | caf1cf1 | feat(cattle-information): manage the herd inventory, profiles and lots | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | bf8ab58 | feat(cattle-information): add cattle and lot api adapters | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | 2cd12b5 | feat(shared): translate the paginator and the date picker | 2026-11-11 |
| ichu-web-app | feature/cattle-and-devices | b8bf830 | feat(shared): download tables as excel or pdf | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | 632fd7c | Merge pull request #8 from five-smart-farm-creators/feature/iam-workspace | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | 7b497e9 | test(iam): load ranches after the account in the stale-user case | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | 3190a01 | feat(iam): request and decide herd advisories by ranch | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | dcad8bd | feat(iam): show ranches, access codes and the professional profile | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | 22ae075 | feat(shared): add localized dates and a confirmation dialog | 2026-11-11 |
| ichu-web-app | feature/iam-workspace | 736ea75 | feat(iam): find a ranch by its access code | 2026-11-11 |
| ichu-web-app | feature/app-foundation | b458540 | Merge pull request #7 from five-smart-farm-creators/feature/app-foundation | 2026-11-11 |
| ichu-web-app | feature/app-foundation | 0832831 | feat(shared): add the application shell and translated page titles | 2026-11-11 |
| ichu-web-app | feature/app-foundation | 32de4af | feat(iam): publish the current ranch to other contexts | 2026-11-11 |
| ichu-web-app | feature/app-foundation | 22af0b5 | refactor(iam): sign in with firebase only and scope advisories by ranch | 2026-11-11 |
| ichu-web-app | feature/app-foundation | 463a5be | feat(shared): map api problem details and send the interface language | 2026-11-11 |
| ichu-web-app | feature/app-foundation | b7e5041 | feat(i18n): add english and spanish runtime translations | 2026-11-11 |
| ichu-web-app | feature/iam | 3c5621f | Merge pull request #4 from five-smart-farm-creators/feature/iam | 2026-11-07 |
| ichu-web-app | feature/iam | 0883f2b | fix(iam): harden session lifecycle and request handling | 2026-11-06 |
| ichu-web-app | feature/iam | 757222b | feat(iam): add Firebase authentication and account API adapters | 2026-11-06 |
| ichu-web-app | feature/iam | 9fb8026 | build(web): configure application foundation and runtime settings | 2026-11-06 |
| ichu-web-app |  | 0b3b1b8 | chore: initial commit | 2026-10-30 |
| ichu-mobile-app | feature/backend-contract-alignment | abb688e | Merge pull request #24 from five-smart-farm-creators/feature/backend-contract-alignment | 2026-11-14 |
| ichu-mobile-app | feature/backend-contract-alignment | 4eed777 | feat: align mobile clients with backend contracts | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | 33417f9 | Merge pull request #23 from five-smart-farm-creators/feature/tasks-reminders-waterers | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | 79c3440 | feat(operations-monitoring): integrate waterer navigation | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | cbfe03e | feat(operations-monitoring): add waterer list and detail views | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | a43979a | feat(operations-monitoring): add session-bound waterer reads | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | 53035d6 | test(operations-monitoring): add waterer api contract coverage | 2026-11-14 |
| ichu-mobile-app | feature/tasks-reminders-waterers | e8f52a4 | feat(operations-monitoring): add water history query validation | 2026-11-14 |
| ichu-mobile-app | feature/edge-alerts-notifications | 1ddf4ea | Merge pull request #22 from five-smart-farm-creators/feature/edge-alerts-notifications | 2026-11-14 |
| ichu-mobile-app |  | 04be18d | chore: merge develop into edge alerts notifications | 2026-11-14 |
| ichu-mobile-app | feature/edge-alerts-notifications | f195f2d | test(operations-monitoring): cover edge alert route integration | 2026-11-14 |
| ichu-mobile-app | feature/edge-alerts-notifications | cc3d8d7 | test(operations-monitoring): cover edge alert page states | 2026-11-14 |
| ichu-mobile-app | feature/edge-alerts-notifications | e923ba5 | test(operations-monitoring): cover edge read session boundaries | 2026-11-14 |
| ichu-mobile-app | feature/edge-alerts-notifications | 06cfd2d | test(operations-monitoring): verify edge alert response mapping | 2026-11-14 |
| ichu-mobile-app | feature/offline-field-record-sync | 58b6288 | Merge pull request #21 from five-smart-farm-creators/feature/offline-field-record-sync | 2026-11-13 |
| ichu-mobile-app | feature/offline-field-record-sync | 2a58548 | feat(operations-monitoring): synchronize pending field records | 2026-11-13 |
| ichu-mobile-app | feature/offline-field-record-sync | 5d10b2d | feat(operations-monitoring): add authorized mobile sync transport | 2026-11-13 |
| ichu-mobile-app | feature/offline-field-record-sync | c70b16a | feat(operations-monitoring): persist field sync decisions safely | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | baf4732 | Merge pull request #20 from five-smart-farm-creators/feature/field-offline-records | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 8099bf7 | feat(operations-monitoring): wire offline field records into app | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 37e6d5e | test(operations-monitoring): cover localized field record page | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 115566d | test(operations-monitoring): verify offline field record service | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 0e57c02 | test(operations-monitoring): add in-memory field record repository | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | d60f274 | test(operations-monitoring): cover preferences persistence | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 293a477 | test(operations-monitoring): cover field record domain rules | 2026-11-13 |
| ichu-mobile-app | feature/field-offline-records | 7d4120d | test(iam): verify account id in authorized ranch context | 2026-11-13 |
| ichu-mobile-app | feature/historical-telemetry | 3d0e954 | Merge pull request #19 from five-smart-farm-creators/feature/historical-telemetry | 2026-11-13 |
| ichu-mobile-app | feature/historical-telemetry | 855409a | feat(operations-monitoring): present paginated telemetry history | 2026-11-13 |
| ichu-mobile-app | feature/historical-telemetry | 9e25548 | test(operations-monitoring): verify historical telemetry REST mapping | 2026-11-13 |
| ichu-mobile-app | feature/historical-telemetry | e9db620 | feat(operations-monitoring): add historical telemetry contract | 2026-11-13 |
| ichu-mobile-app | bugfix/cattle-management-wiring | d919c9c | Merge pull request #18 from five-smart-farm-creators/bugfix/cattle-management-wiring | 2026-11-13 |
| ichu-mobile-app | bugfix/cattle-management-wiring | 91f457e | fix(cattle-information): wire management service into app | 2026-11-13 |
| ichu-mobile-app | feature/ranch-administration-ready | f4beb37 | Merge pull request #17 from five-smart-farm-creators/feature/ranch-administration-ready | 2026-11-13 |
| ichu-mobile-app | feature/ranch-administration-ready | a040eb6 | feat(iam): integrate ranch advisory flows | 2026-11-13 |
| ichu-mobile-app | feature/ranch-administration-ready | cff299e | test: repository test updated with iam account authentication | 2026-11-13 |
| ichu-mobile-app | feature/ranch-administration-ready | 9d34b15 | test: unit tests for herd advisory | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | 65cf851 | Merge pull request #16 from five-smart-farm-creators/feature/cattle-management | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | 2396358 | feat(cattle-information): add animal management screens | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | 9da6bc3 | feat(cattle-information): coordinate animal management requests | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | a7e7c41 | feat(cattle-information): send version-checked animal writes | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | e30f56d | feat(cattle-information): add animal management contracts | 2026-11-13 |
| ichu-mobile-app | feature/cattle-management | 85ed0d1 | feat(iam): expose server-issued manage grant on ranch context | 2026-11-13 |
| ichu-mobile-app | feature/operations-alert-actions | 82de673 | Merge pull request #15 from five-smart-farm-creators/feature/operations-alert-actions | 2026-11-13 |
| ichu-mobile-app | feature/operations-alert-actions | f9a5278 | feat(operations-monitoring): add cloud alert acknowledgement | 2026-11-13 |
| ichu-mobile-app |  | 2985132 | feat(operations-monitoring): merge ranch alerts (#14) | 2026-11-12 |
| ichu-mobile-app |  | a8ce581 | feat(operations-monitoring): guard ranch alert navigation | 2026-11-12 |
| ichu-mobile-app |  | 63c8b22 | feat(operations-monitoring): add accessible alert event views | 2026-11-12 |
| ichu-mobile-app |  | ee2b812 | feat(operations-monitoring): isolate alert query lifecycles | 2026-11-12 |
| ichu-mobile-app |  | 276fd26 | feat(operations-monitoring): fetch authorized ranch alert pages | 2026-11-12 |
| ichu-mobile-app |  | 55ee6cc | feat(operations-monitoring): define paginated ranch alert reads | 2026-11-12 |
| ichu-mobile-app |  | 96d522c | feat(operations-monitoring): merge latest telemetry reads (#13) | 2026-11-12 |
| ichu-mobile-app |  | 1d31f17 | feat(operations-monitoring): guard animal monitoring navigation | 2026-11-12 |
| ichu-mobile-app |  | 5277f17 | feat(operations-monitoring): add accessible monitoring snapshots | 2026-11-12 |
| ichu-mobile-app |  | b255a9d | feat(operations-monitoring): isolate latest summary lifecycles | 2026-11-12 |
| ichu-mobile-app |  | 1dd7522 | feat(operations-monitoring): adapt authorized latest telemetry reads | 2026-11-12 |
| ichu-mobile-app |  | 9bc16da | feat(operations-monitoring): add latest observation contracts | 2026-11-12 |
| ichu-mobile-app |  | d2b5342 | feat(cattle-information): merge authorized animal reads (#12) | 2026-11-12 |
| ichu-mobile-app |  | 12ed557 | feat(cattle-information): guard selected-ranch animal navigation | 2026-11-12 |
| ichu-mobile-app |  | ce92a29 | feat(cattle-information): add accessible animal read views | 2026-11-12 |
| ichu-mobile-app |  | e8aa09c | feat(cattle-information): isolate animal query lifecycles | 2026-11-12 |
| ichu-mobile-app |  | 884cae0 | feat(cattle-information): adapt ranch-scoped animal reads | 2026-11-12 |
| ichu-mobile-app |  | 05d0abe | feat(iam): expose session-bound authorized ranch context | 2026-11-12 |
| ichu-mobile-app |  | 8999c86 | feat(cattle-information): add read-only animal contracts | 2026-11-12 |
| ichu-mobile-app | feature/iam-ranch-selection | 39eb97f | Merge pull request #11 from five-smart-farm-creators/feature/iam-ranch-selection | 2026-11-12 |
| ichu-mobile-app | feature/iam-ranch-selection | a2bed33 | feat(iam): add accessible authorized ranch selection screens | 2026-11-12 |
| ichu-mobile-app | feature/iam-ranch-selection | 19533fb | feat(iam): bind explicit ranch selection to validated sessions | 2026-11-12 |
| ichu-mobile-app | feature/iam-ranch-selection | 9ac2e83 | feat(iam): validate authorized ranch metadata and expiry | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | fa84dad | Merge pull request #10 from five-smart-farm-creators/feature/iam-professional-profile | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | 81a1c1f | feat(iam): add accessible read-only mobile profile screens | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | 73e5bdb | feat(iam): isolate profile reads within validated sessions | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | 3746246 | feat(iam): add authenticated own-profile read adapters | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | d3d8463 | fix(iam): restrict mobile professional profiles to reads | 2026-11-12 |
| ichu-mobile-app | feature/iam-professional-profile | 47f5f90 | feat(iam): define own-account professional profile contracts | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | 196f80d | Merge pull request #9 from five-smart-farm-creators/feature/iam-registration | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | 8b80924 | feat(iam): add localized account registration and verification flows | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | f40b65c | feat(iam): coordinate verified registration and safe recovery | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | fea6555 | feat(iam): add secure account creation and reconciliation adapters | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | 8791a8d | feat(iam): add isolated native registration and verification | 2026-11-12 |
| ichu-mobile-app | feature/iam-registration | ae00b64 | feat(iam): define backend-aligned account registration contracts | 2026-11-12 |
| ichu-mobile-app | feature/iam-authentication | 7170858 | Merge pull request #8 from five-smart-farm-creators/feature/iam-authentication | 2026-11-11 |
| ichu-mobile-app | feature/iam-authentication | 23c307b | fix(iam): preserve cleanup and honor backend access decisions | 2026-11-11 |
| ichu-mobile-app | feature/iam-authentication | db1c059 | feat(iam): add localized authentication screens and guarded routes | 2026-11-11 |
| ichu-mobile-app | feature/iam-authentication | a9cdadc | feat(iam): coordinate verified sessions and safe sign-out | 2026-11-11 |
| ichu-mobile-app | feature/iam-authentication | e1908f5 | feat(iam): add native Firebase and secure account API adapters | 2026-11-11 |
| ichu-mobile-app | feature/iam-authentication | 95468b3 | feat(iam): define identity and account validation contracts | 2026-11-11 |
| ichu-mobile-app | feature/mobile-foundation | c34ea3d | Merge pull request #7 from five-smart-farm-creators/feature/mobile-foundation | 2026-11-11 |
| ichu-mobile-app | feature/mobile-foundation | 8b56997 | feat(iam): add branded public mobile preview and terms | 2026-11-11 |
| ichu-mobile-app | feature/mobile-foundation | 093dd82 | feat(i18n): persist device language selection with safe fallbacks | 2026-11-11 |
| ichu-mobile-app | feature/mobile-foundation | 3ee9073 | build(shared): bundle brand assets and localization catalogs | 2026-11-11 |
| ichu-mobile-app | feature/mobile-foundation | 85120c1 | feat(shared): validate mobile API build configuration | 2026-11-11 |
| ichu-mobile-app |  | ecd7add | chore: initialize Flutter app for Android and iOS | 2026-11-06 |
| ichu-edge-service | feature/methane-alerts | ba444a8 | Merge pull request #13 from five-smart-farm-creators/feature/methane-alerts | 2026-11-14 |
| ichu-edge-service | feature/methane-alerts | 86cc9b0 | feat(monitoring): raise methane alerts and escalate to critical levels | 2026-11-14 |
| ichu-edge-service | feature/heart-rate-and-methane | 4e4473d | Merge pull request #12 from five-smart-farm-creators/feature/heart-rate-and-methane | 2026-11-14 |
| ichu-edge-service | feature/heart-rate-and-methane | 112eaa9 | feat(monitoring): accept heart rate and methane index readings | 2026-11-14 |
| ichu-edge-service | feature/local-e2e-guide | c60215f | docs: add a local end-to-end demo guide with troubleshooting | 2026-11-13 |
| ichu-edge-service | feature/collar-simulator | fb5ad72 | Merge pull request #10 from five-smart-farm-creators/feature/collar-simulator | 2026-11-13 |
| ichu-edge-service | feature/collar-simulator | fe94df5 | docs: explain how to run the collar simulator | 2026-11-13 |
| ichu-edge-service | feature/collar-simulator | ecb5cd0 | feat(tools): add a collar simulator for local end-to-end tests | 2026-11-13 |
| ichu-edge-service | feature/measurement-validity | 0322f28 | Merge pull request #9 from five-smart-farm-creators/feature/measurement-validity | 2026-11-12 |
| ichu-edge-service | feature/measurement-validity | 3576156 | feat(monitoring): accept per-field sensor failures and gps accuracy | 2026-11-12 |
| ichu-edge-service | feature/device-assignments | 52e3517 | Merge pull request #8 from five-smart-farm-creators/feature/device-assignments | 2026-11-12 |
| ichu-edge-service | feature/device-assignments | 4445f69 | feat(iam): register cloud collars from the command line | 2026-11-12 |
| ichu-edge-service | feature/device-assignments | 0866d1a | feat(monitoring): refresh collar assignments from the cloud | 2026-11-12 |
| ichu-edge-service | feature/sync-worker | e99794b | Merge pull request #7 from five-smart-farm-creators/feature/sync-worker | 2026-11-12 |
| ichu-edge-service | feature/sync-worker | 515eaac | feat(monitoring): add the periodic synchronizer command | 2026-11-12 |
| ichu-edge-service | feature/sync-worker | d3a7730 | feat(monitoring): retry conflicts and isolate refused batches | 2026-11-12 |
| ichu-edge-service | feature/cloud-configuration | 3c5b00a | Merge pull request #6 from five-smart-farm-creators/feature/cloud-configuration | 2026-11-12 |
| ichu-edge-service | feature/cloud-configuration | e644e5b | ci: run the test suite on pull requests | 2026-11-12 |
| ichu-edge-service | feature/cloud-configuration | 6cd0d5f | build(persistence): run sqlite in wal mode | 2026-11-12 |
| ichu-edge-service | feature/cloud-configuration | 0191d26 | refactor(config): derive the gateway id from the issued key | 2026-11-12 |
| ichu-edge-service | feature/telemetry-monitoring | 7b3f6b3 | Merge pull request #2 from five-smart-farm-creators/feature/telemetry-monitoring | 2026-11-07 |
| ichu-edge-service | feature/telemetry-monitoring | 12eb506 | test(monitoring): cover cloud synchronization outcomes | 2026-11-07 |
| ichu-edge-service | feature/telemetry-monitoring | f8fba66 | feat(monitoring): ingest telemetry and sync pending records | 2026-11-07 |
| ichu-edge-service | feature/telemetry-monitoring | b9654bd | feat(monitoring): evaluate thresholds and geofences at the edge | 2026-11-07 |
| ichu-edge-service | feature/telemetry-monitoring | 7e5620d | feat(monitoring): add telemetry reading and alert domain model | 2026-11-07 |
| ichu-edge-service | feature/device-authentication | b18b590 | Merge pull request #1 from five-smart-farm-creators/feature/device-authentication | 2026-11-07 |
| ichu-edge-service | feature/device-authentication | 5240f7d | feat(iam): add device aggregate with salted api credentials | 2026-11-07 |
| ichu-edge-service | feature/device-authentication | 3a34ee1 | build(config): add environment settings and shared sqlite database | 2026-11-07 |

##### Pruebas de simulación en Wokwi CI

| Repositorio | Escenario | Qué verifica |
|---|---|---|
| `ichu-cattle-band-embedded-app` | `tests/collar-sensors.test.yaml` | Calentamiento del MQ-2 y pulso sin contacto o fuera de rango. |
| `ichu-cattle-band-embedded-app` | `tests/collar-edge.test.yaml` (job `end-to-end`) | El firmware entrega lecturas a un Edge API real; a 41 °C el Edge genera una alerta crítica de temperatura. |
| `ichu-alert-panel-embedded-app` | `tests/panel-offline.test.yaml` | Sin Edge, el panel queda en Sin comunicación con los LED apagados. |
| `ichu-alert-panel-embedded-app` | `tests/panel-urgent.test.yaml` (job `end-to-end`) | Con una alerta crítica en el Edge, el panel pasa a Urgencia, enciende el LED rojo y activa el buzzer. |

Las pruebas se ejecutan en cada pull request. Los trabajos `end-to-end` inician un Edge API real, como se muestra en las Figuras 6.16 y 6.17.

##### Verificación local de la aplicación móvil

El 15 de noviembre de 2026, sobre el commit base `abb688e` de `ichu-mobile-app`, `flutter test` finalizó con **813 pruebas aprobadas**, `flutter analyze` informó **No issues found** y `flutter build apk --debug` compiló el APK. La aplicación se instaló y abrió en un AVD Android 17, API 37, x86_64. Tras añadir el ejecutable auxiliar para capturar los estados de interfaz, se repitieron `flutter test` (**813 aprobadas**) y `flutter analyze` (**No issues found**); también se compiló y abrió el target de capturas. Las seis imágenes documentan los estados revisados en el AVD. Sin opciones aprobadas de Firebase, la ejecución conectada permaneció en la pantalla de acceso y no permitió verificar autenticación, integración con servicios ni flujos autenticados; estas comprobaciones tampoco equivalen a publicación ni a pruebas de aceptación con usuarios.

#### 6.2.2.6. Execution Evidence for Sprint Review

A continuación, se presentan las evidencias de la ejecución de la aplicación web ICHU durante el sprint, mostrando las principales vistas y funcionalidades implementadas por segmento objetivo:

**A. Vistas de Ganadero:**

<ul>
  <li><strong>Dashboard</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-dashboard.png" alt="Dashboard View"></li>
  <li><strong>Animales</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-animals.png" alt="Animales View"></li>
  <li><strong>Alertas</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-alerts.png" alt="Alertas View"></li>
  <li><strong>Monitoreo</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-monitoring.png" alt="Monitoring View"></li>
  <li><strong>Collares</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-iot-devices.png" alt="IoT Devices View"></li>
  <li><strong>Lotes</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-lots.png" alt="Lots View"></li>
  <li><strong>Ubicación</strong><br><img src="./assets/images/web-app-evidence/web-app-rancher-location.png" alt="Settings View"></li>
</ul>

**B. Vistas de Veterinario:**

<ul>
  <li><strong>Historial Clínico</strong><br><img src="./assets/images/web-app-evidence/web-app-veterinarian-clinical-history.png" alt="Clinical History View"></li>
  <li><strong>Reproducción</strong><br><img src="./assets/images/web-app-evidence/web-app-veterinarian-reproduction.png" alt="Reproduction View"></li>
</ul>

**C. Despliegue de la Aplicación Web:**

El despliegue de la aplicación web ICHU se realizó en un entorno de producción accesible a través del siguiente enlace:
<a href="https://ichu-smartfarm.web.app/">ICHU Web Application</a></p>

##### Demostración IoT con la API desplegada

El collar envía sus lecturas al Edge local, el Edge sincroniza con la API en Render y la aplicación web muestra la alerta; el panel consulta el mismo Edge y pasa a Urgencia.

<ul>
  <li><strong>Nodo de borde activo</strong><br><img src="./assets/images/iot-demo/web-edge-gateway.png" alt="Nodo de borde activo en la aplicación web"></li>
  <li><strong>Collar asignado</strong><br><img src="./assets/images/iot-demo/web-collar-assigned.png" alt="Collar ICHU-DEV-0001 en servicio y asignado a PE-0001"></li>
  <li><strong>Alerta crítica en la web</strong><br><img src="./assets/images/iot-demo/web-methane-alert.png" alt="Alerta crítica de metano de PE-0001"></li>
  <li><strong>Panel en Urgencia (Wokwi)</strong><br><img src="./assets/images/iot-demo/wokwi-panel-urgent.png" alt="Panel simulado en Wokwi con URGENT en el LCD y el LED rojo encendido"></li>
</ul>

#### 6.2.2.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 2, ICHU configuró la publicación del contrato OpenAPI 3.1 de la API central en Render y habilitó Swagger UI para consultar y ejecutar las operaciones. El contrato documenta el acceso con Firebase y con la clave del Edge Gateway, los resultados individuales de los lotes de sincronización y las rutas de compatibilidad en desuso. La documentación desplegada se consultó el 15 de noviembre de 2026. [Swagger UI](https://ichu-web-service.onrender.com/swagger/index.html) · [OpenAPI](https://ichu-web-service.onrender.com/openapi/v1.json)

##### Endpoints documentados con OpenAPI

Las rutas son relativas a `https://ichu-web-service.onrender.com`. Los identificadores de ruta son UUID. Las operaciones requieren un token Bearer de Firebase salvo donde se indica acceso público u otra credencial. Los cuerpos de solicitud usan JSON. Los ejemplos muestran campos de las respuestas del contrato y de los casos de prueba versionados. Las capturas del catálogo y la cotización muestran las respuestas obtenidas directamente en Swagger UI. [Pruebas de integración en v0.6.0](https://github.com/five-smart-farm-creators/ichu-web-service/tree/v0.6.0/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests)

**Identidad, perfil y acceso al hato**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| US-01 | `POST /api/v1/accounts` | Registra la cuenta con `role` y, para `RanchManager`, `ranchName`, `region`, `district` y `estimatedHeadCount`. La identidad de Firebase aporta el correo. | `201` con `account.status: "PendingVerification"` y `ranchId` de la unidad creada. `409` con `Iam.AccountAlreadyExists` si la cuenta ya existe. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Accounts-post_api_v1_accounts) |
| US-02 | `POST /api/v1/accounts/sessions` | Inicia sesión con `email` y `password` en el cuerpo. Operación pública. | `200` con `tokenType: "Bearer"` e `idToken` de Firebase para las llamadas protegidas. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Accounts-post_api_v1_accounts_sessions) |
| US-02 | `GET /api/v1/accounts/me` | Consulta la cuenta autenticada y activa la cuenta pendiente cuando el correo ya está verificado. | `200` con `role: "RanchManager"` y `status: "Active"` en el caso de una cuenta verificada. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Accounts-get_api_v1_accounts_me) |
| US-02, US-04 | `GET /api/v1/accounts/me/ranches` | Lista las unidades a las que puede acceder la cuenta autenticada. | `200` con una lista de unidades, por ejemplo `name: "Los Andes"`, `scope: "Manage"` y `expiresAt: null` para el propietario. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Accounts-get_api_v1_accounts_me_ranches) |
| US-03 | `GET /api/v1/profiles/me` | Consulta la cuenta y su perfil profesional. | `200` con `profile: null` para una cuenta sin perfil profesional. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Profiles-get_api_v1_profiles_me) |
| US-03 | `PUT /api/v1/profiles/me` | Completa el perfil veterinario con `specialty`, `licenseNumber` y `yearsOfExperience`. | `200` con el perfil de la cuenta, por ejemplo `profile.specialty: "Bovine health"`. `409` si la colegiatura pertenece a otra cuenta. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Profiles-put_api_v1_profiles_me) |
| US-04 | `POST /api/v1/ranches/{ranchId}/herd-advisories/grants` | El propietario autoriza a un veterinario con perfil completo. El cuerpo incluye `veterinarianId`, `scope` (`Read` o `ClinicalWrite`) y `expiresAt` futuro. | `201` con `status: "Granted"`, el alcance y el vencimiento. `409` si ya existe una autorización activa. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Veterinary_Access_Requests-post_api_v1_ranches__ranchId__herd_advisories_grants) |

**Planes y suscripciones**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| TS-10, US-34 | `GET /api/v1/plans` | Lista el catálogo público. La llamada no requiere parámetros. | `200` con Basic, Standard y Pro. Basic incluye `deviceLimit: 50`, la tarifa anual y el precio unitario del collar. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscription_Plans-get_api_v1_plans) |
| TS-10, US-34 | `GET /api/v1/plans/{planId}` | Consulta un plan por su identificador. Operación pública. | `200` con el plan, por ejemplo `name: "Basic"` y `features: ["Alerts", "Monitoring"]`. `404` si el plan no existe. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscription_Plans-get_api_v1_plans__planId_) |
| TS-10, US-34 | `GET /api/v1/quotes?planId={planId}&headCount={headCount}` | Calcula una cotización pública. Ambos parámetros de consulta son obligatorios. `planId` es un UUID y `headCount` un entero admitido por el plan. | `200` con `headCount: 10`, `devicesCost.amount: 1200` y `total.amount: 1800` en `PEN` para Basic. Es una estimación anual. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscription_Plans-get_api_v1_quotes) |
| TS-10, US-34 | `GET /api/v1/plans/{planId}/quote?headCount={headCount}` | Conserva la cotización pública anterior para clientes existentes. Recibe `planId` en la ruta y `headCount` en la consulta. OpenAPI la marca en desuso. | `200` con el mismo contrato de cotización, incluidos `annualFee`, `devicesCost`, `total` y `periodicity: "Annual"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscription_Plans-get_api_v1_plans__planId__quote) |
| TS-10, US-34 | `POST /api/v1/ranches/{ranchId}/subscriptions` | Registra la solicitud con `planId`, `headCount`, `expectedTotal`, `termsVersion`, `operationId` y `acquisitionSource` opcional. | `201` con `status: "Pending"` y `activatedAt: null`. El escenario Standard de 10 cabezas registra `total.amount: 3000` en `PEN`. El reintento idéntico devuelve el registro guardado con `200`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscriptions-post_api_v1_ranches__ranchId__subscriptions) |
| TS-10 | `GET /api/v1/ranches/{ranchId}/subscriptions` | Consulta la suscripción de la unidad. | `200` con `status: "Pending"` tras la solicitud, además del plan, los importes y la vigencia. `404` si aún no hay suscripción. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscriptions-get_api_v1_ranches__ranchId__subscriptions) |
| TS-10 | `POST /api/v1/ranches/{ranchId}/subscriptions/{subscriptionId}/checkout-sessions` | Genera una sesión de Stripe Checkout para una suscripción pendiente. Recibe los dos UUID en la ruta y no requiere cuerpo. | `201` con `sessionId: "cs_test_fake"` en la prueba con el proveedor simulado. El contrato también entrega `url` y `expiresAt`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Subscriptions-post_api_v1_ranches__ranchId__subscriptions__subscriptionId__checkout_sessions) |
| TS-10 | `POST /api/v1/payments/stripe/webhooks` | Recibe el JSON original del evento y valida `Stripe-Signature`. Una confirmación aplicable activa la suscripción pendiente. | `200` sin cuerpo como acuse del webhook. La prueba comprueba `status: "Active"` al consultar posteriormente la suscripción cuyo pago se confirmó. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Payments-post_api_v1_payments_stripe_webhooks) |

**Hato, collares y reglas de monitoreo**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| US-06 | `POST /api/v1/ranches/{ranchId}/cattle` | Registra el animal con `earTag`, `breed`, `sex`, `birthDate` y `lifeStage`. | `201` con el identificador y los datos del animal, por ejemplo `earTag: "PE-0001"`, `currentStage: "Heifer"` y `status: "Active"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Cattle_Information-post_api_v1_ranches__ranchId__cattle) |
| US-07, TS-18, US-22 | `GET /api/v1/ranches/{ranchId}/cattle` | Busca animales autorizados. Admite `earTag`, `status`, `lotId`, `page` y `pageSize`. | `200` con la lista de coincidencias. La prueba por arete devuelve un animal con `earTag: "PE-0011"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Cattle_Information-get_api_v1_ranches__ranchId__cattle) |
| US-07, TS-18, US-22 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}` | Obtiene la ficha de un animal y su relación con el collar. | `200` con `cattle.earTag: "PE-0002"` y `device.collarId: null` en el caso sin collar. `device.lastReadingReceivedAt` indica la última recepción cuando está disponible. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Cattle_Information-get_api_v1_ranches__ranchId__cattle__cattleId_) |
| US-10 | `POST /api/v1/ranches/{ranchId}/devices` | Registra el collar antes de asignarlo. Recibe `serial`, `type` (`SmartCollar` para el collar) y `firmwareVersion` cuando se conoce. | `201` con `type: "SmartCollar"`, `status: "Available"` y `currentAssignment: null`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-IoT_Devices-post_api_v1_ranches__ranchId__devices) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices` | Lista el inventario autorizado para seleccionar el collar. | `200` con la lista de dispositivos y sus estados. El caso de inventario vacío devuelve `[]`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-IoT_Devices-get_api_v1_ranches__ranchId__devices) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices/{deviceId}` | Consulta el dispositivo y obtiene su `version` para la asignación. | `200` con el estado, la versión y `currentAssignment`, que es `null` si el collar está sin asignar. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-IoT_Devices-get_api_v1_ranches__ranchId__devices__deviceId_) |
| US-10 | `POST /api/v1/ranches/{ranchId}/devices/{deviceId}/assignments` | Asigna el collar al animal `targetId`. El cuerpo requiere `expectedVersion` del dispositivo. | `201` con `status: "InService"` y `currentAssignment.targetType: "Cattle"`. La asignación incluye su fecha de inicio y el animal de destino. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Device_Assignments-post_api_v1_ranches__ranchId__devices__deviceId__assignments) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices/{deviceId}/assignments` | Consulta el historial de asignaciones del dispositivo. | `200` con la lista de asignaciones, sus destinos y los campos `startedAt` y `endedAt`. El ejemplo cerrado conserva `releaseReason: "Collar maintenance"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Device_Assignments-get_api_v1_ranches__ranchId__devices__deviceId__assignments) |
| US-15 | `GET /api/v1/ranches/{ranchId}/lots` | Lista los lotes autorizados para seleccionar el lote de una geocerca. | `200` con una lista de lotes, por ejemplo `name: "Calving pen"` y su identificador. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Cattle_Lots-get_api_v1_ranches__ranchId__lots) |
| US-15 | `POST /api/v1/ranches/{ranchId}/geofences` | Crea la zona para `lotId` con `name`, `toleranceMeters`, `severity` y `vertices` con `latitude` y `longitude`. | `201` con la zona y su lote, por ejemplo `name: "North boundary"`. `400` con `OperationsMonitoring.GeofenceBoundaryCrossing` si el perímetro se cruza. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Geofences-post_api_v1_ranches__ranchId__geofences) |
| US-15 | `GET /api/v1/ranches/{ranchId}/geofences` | Lista las zonas configuradas, con sus lotes y límites. | `200` con una lista de zonas. Tras rechazar un polígono cruzado en una unidad sin geocercas, el escenario comprueba `[]`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Geofences-get_api_v1_ranches__ranchId__geofences) |
| US-15 | `PUT /api/v1/ranches/{ranchId}/geofences/{geofenceId}` | Reemplaza `name`, `toleranceMeters`, `severity` y `vertices` de la zona identificada. | `200` con la geocerca actualizada, incluidos `lotId`, `vertices` y la `revision` de las reglas. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Geofences-put_api_v1_ranches__ranchId__geofences__geofenceId_) |
| TS-15, US-16 | `PUT /api/v1/ranches/{ranchId}/monitoring-thresholds` | Crea o reemplaza un umbral con `lifeStage`, `metric`, `minValue`, `maxValue` y `severity`. | `200` con `metric: "BodyTemperature"`, `minValue: 37.5`, `maxValue: 39.5` y `severity: "Warning"` en la prueba. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Monitoring_Thresholds-put_api_v1_ranches__ranchId__monitoring_thresholds) |
| TS-15, US-16 | `GET /api/v1/ranches/{ranchId}/monitoring-thresholds` | Consulta los umbrales de la unidad autorizada. | `200` con la lista de umbrales por etapa y métrica. La prueba devuelve una regla con `lifeStage: "MilkingCow"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Monitoring_Thresholds-get_api_v1_ranches__ranchId__monitoring_thresholds) |

**Edge Gateway, telemetría, alertas y sincronización móvil**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| TS-06, TS-15 | `POST /api/v1/ranches/{ranchId}/edge-gateways` | Registra el nodo con `name` para aprovisionar su clave de enlace con la API central. | `201` con `status: "Active"` y `key` en formato `{gatewayId}.{secret}`, devuelta una sola vez. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-IoT_Edge_Gateways-post_api_v1_ranches__ranchId__edge_gateways) |
| TS-15 | `GET /api/v1/edge-gateways/{gatewayId}/monitoring-rules` | Descarga umbrales y geocercas. Requiere `X-Gateway-Key` y admite `afterRevision` en la consulta. | `200` con `revision: 2`, `thresholds` y `geofences` en la prueba. `304` sin cuerpo si la revisión local sigue vigente. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Edge_Gateways-get_api_v1_edge_gateways__gatewayId__monitoring_rules) |
| TS-15 | `GET /api/v1/edge-gateways/{gatewayId}/device-assignments` | Descarga las asignaciones de collares a animales activos. Requiere `X-Gateway-Key`. | `200` con `ranchId` y `assignments`. Cada entrada identifica dispositivo, animal, lote y etapa, por ejemplo `lifeStage: "MilkingCow"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Edge_Gateways-get_api_v1_edge_gateways__gatewayId__device_assignments) |
| TS-06, TS-07, TS-05, US-16, US-17 | `POST /api/v1/telemetry/batch` | Recibe `readings`, `alerts` y `alertChanges` con `X-Gateway-Key`. La lectura usa `readingId`, `deviceId`, `recordedAt` y las mediciones capturadas. Las alertas usan `alertId` y los cambios usan `operationId`. Los reintentos conservan los identificadores. | `200` con resultados por entrada, por ejemplo `kind: "Reading"` y `status: "Accepted"`. Cada entrada puede indicar `Accepted`, `Duplicate`, `Rejected` o `Conflict`, con el motivo cuando aplica. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Telemetry-post_api_v1_telemetry_batch) |
| TS-08, US-13 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry?from={from}&to={to}` | Consulta el intervalo `[from, to)` con ambos límites de fecha y hora y paginación opcional con `page` y `pageSize`. | `200` con `totalCount` e `items` que incluyen captura, recepción, origen y estado de los indicadores. La prueba incluye `bodyTemperature.value: 38.6` y `bodyTemperature.status: "Valid"`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Telemetry-get_api_v1_ranches__ranchId__cattle__cattleId__telemetry) |
| US-13, US-20 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry/latest` | Recupera los últimos valores válidos y la última posición conocida con sus tiempos de captura. | `200` con `bodyTemperature.value: 38.6` y `bodyTemperature.unit: "celsius"` en el caso con una lectura. `lastKnownPosition.status: "Unavailable"` indica ausencia de una posición utilizable. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Telemetry-get_api_v1_ranches__ranchId__cattle__cattleId__telemetry_latest) |
| TS-09, US-16, US-17 | `GET /api/v1/ranches/{ranchId}/alerts` | Consulta las alertas del hato en orden del evento más reciente. Admite `status` (`Pending` o `Acknowledged`), `cattleId`, `page` y `pageSize`. | `200` con `items` y `totalCount`. La alerta de temperatura de la prueba incluye `status: "Pending"`, `detectedValue: 40.2` y `thresholdMaxValue: 39.5`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Alerts-get_api_v1_ranches__ranchId__alerts) |
| TS-09, US-19 | `PATCH /api/v1/ranches/{ranchId}/alerts/{alertId}` | Registra la atención con `status: "Acknowledged"`, `finding`, `action`, `operationId` y `expectedVersion`. | `200` con `status: "Acknowledged"`, `acknowledgedBy` y `version: 2` en la prueba. `409` devuelve la alerta vigente si la versión quedó desactualizada. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Alerts-patch_api_v1_ranches__ranchId__alerts__alertId_) |
| US-21 | `POST /api/v1/ranches/{ranchId}/field-events` | Registra el evento con `operationId`, `cattleId`, `type`, `occurredAt` y los detalles del tipo, como `observation`. | `201` con `type: "HealthEvent"`, `observation: "Mild lameness"` y el autor. Un reintento con la misma operación devuelve el registro guardado con `200`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Livestock_Operations-post_api_v1_ranches__ranchId__field_events) |
| US-21, US-22 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/livestock-operations?from={from}&to={to}` | Consulta los eventos e intervenciones del animal entre dos fechas y horas en el intervalo `[from, to)`. | `200` con una lista de operaciones. El escenario de faena recupera el evento `type: "HealthEvent"` registrado previamente. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Livestock_Operations-get_api_v1_ranches__ranchId__cattle__cattleId__livestock_operations) |
| TS-18, US-21, US-22 | `POST /api/v1/mobile-sync/batch` | Envía `operations` con las entradas de la cola móvil. Cada entrada conserva su `operationId`, `cattleId`, `type`, `occurredAt` y los detalles según el tipo. El servidor resuelve la unidad desde el animal y verifica permisos. | `200` con `results` por operación. La prueba devuelve una entrada `Accepted` y otra `Rejected`. Los casos de reintento devuelven `Duplicate` o `Conflict`. | [Swagger](https://ichu-web-service.onrender.com/swagger/index.html#operations-Livestock_Operations-post_api_v1_mobile_sync_batch) |

El servicio local del Edge v0.2.0 describe en su README la recepción de lecturas del collar, el listado de alertas para el panel y la sincronización. La revisión de esa versión encontró el contrato HTTP en Markdown. Los permisos locales móviles de TS-15, las operaciones móviles locales de TS-16 y TS-17 y el envío a un proveedor de TS-11 quedan fuera de la cobertura OpenAPI verificada. TS-01 y TS-03 corresponden a la captura de lecturas y a la cola de reintentos en el firmware del collar. [Contrato HTTP del Edge](https://github.com/five-smart-farm-creators/ichu-edge-service/blob/d85e43368614dadcb0013e285ece8c69a32aa67d/README.md#api-contract)

| Endpoint | Uso | Respuesta |
|---|---|---|
| `POST /api/v1/monitoring/telemetry-readings` | Recibe una lectura del collar con `X-API-Key`. | `201` si la lectura es nueva; `200` si es un reenvío idéntico; `409` si el `event_id` ya se usó con otra telemetría. |
| `GET /api/v1/monitoring/alerts?device_id=…&limit=…` | Lista las alertas recientes para el panel, con `X-API-Key`. | `200` con `alerts`; `400` si `limit` no está entre 1 y 100; `401` si las credenciales no coinciden. |
| `GET /api/v1/status` | Informa el estado del servicio, la revisión de reglas y los registros pendientes. No requiere autenticación. | `200` con `status`, `rulesRevision`, `pendingReadings` y `pendingAlerts`. |
| `POST /api/v1/synchronizations` | Sincroniza reglas, asignaciones y registros pendientes con la API central. Es una acción local sin credenciales de dispositivo. | `200` con el resultado; `502` si la nube rechaza las credenciales del gateway; `503` si no está configurada o no responde. |

##### Evidencia de interacción con Swagger UI

![Swagger UI muestra HTTP 200 y el plan Basic en la respuesta del catálogo](assets/images/implementation/sprint-2-swagger-plan-catalog.jpg)

*Figura 6.9. Desde Swagger UI se ejecutó `GET /api/v1/plans`. El servidor devolvió HTTP 200. El primer elemento muestra el identificador de Basic, su límite de 50 collares, la tarifa anual de 600 PEN y el precio unitario de 120 PEN. El identificador de este resultado se usó para la consulta siguiente.*

![Swagger UI muestra HTTP 200 y el desglose de la cotización Basic para diez cabezas](assets/images/implementation/sprint-2-swagger-plan-quote.jpg)

*Figura 6.10. Se ejecutó `GET /api/v1/quotes` en Swagger UI con el `planId` de Basic y `headCount=10` como dato de muestra. El servidor devolvió HTTP 200 con una tarifa anual de 600 PEN y 1 200 PEN por los diez collares, para un total de 1 800 PEN.*

##### Evidencia del Edge API

El Edge sincroniza con la API central mediante `POST /api/v1/telemetry/batch`, documentado en Swagger UI. Su estado local muestra la revisión de reglas descargada y los registros pendientes.

![Swagger UI con los endpoints de umbrales y telemetría, incluido POST /api/v1/telemetry/batch](assets/images/iot-demo/swagger-telemetry-batch.png)

*Figura 6.11. Endpoints de umbrales y telemetría en Swagger UI, incluido el lote de sincronización del Edge.*

![Respuesta de GET /api/v1/status del Edge API](assets/images/iot-demo/edge-status.png)

*Figura 6.12. Estado del Edge API: servicio activo, revisión de reglas 7 y sin registros pendientes.*

##### Repositorio y commits de documentación del Sprint 2

Los commits registran los cambios de documentación, publicación y verificación del contrato en el repositorio de servicios. [five-smart-farm-creators/ichu-web-service](https://github.com/five-smart-farm-creators/ichu-web-service)

| Commit | Fecha | Aporte a la documentación |
|---|---|---|
| [a6adf29](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a6adf29135b2aa93e26b0991b407fa1ada2c6796) | 06/11/2026 | Sustituyó Scalar por Swagger UI para consultar el contrato. |
| [a823ea0](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a823ea07564d433cebf7913554cfc752c8f6ce46) | 06/11/2026 | Incorporó el esquema Bearer de Firebase a OpenAPI. |
| [9601dd7](https://github.com/five-smart-farm-creators/ichu-web-service/commit/9601dd7db2d9e87c2717153d87096c57a6598ea8) | 06/11/2026 | Declaró `X-Gateway-Key` en el contrato de las operaciones del Edge. |
| [3e84cc3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e84cc34fe583feebade15737a8ff713c3c02978) | 06/11/2026 | Explicó en el README cómo ingresar la clave del nodo en Swagger UI. |
| [b8dc73f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73fd1e0c0cc0cd69af297071895937c33057) | 10/11/2026 | Configuró la publicación del servicio y habilitó Swagger UI en Render. |
| [ada0ae9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae963a0e5b4fead2d145d87bb12120d2105e) | 12/11/2026 | Publicó el contrato de descarga de asignaciones de collares para el Edge Gateway. |
| [eaa7d60](https://github.com/five-smart-farm-creators/ichu-web-service/commit/eaa7d60be4cb7a21ff9b509ecc3d83c8f86681f6) | 12/11/2026 | Corrigió el parámetro entero de cotización en Swagger y preservó la autorización Bearer. |
| [67c387a](https://github.com/five-smart-farm-creators/ichu-web-service/commit/67c387a1b2de6f83d05e07d5b49a7341bde7e48b) | 12/11/2026 | Añadió pruebas de regresión para las cotizaciones y la autorización en Swagger. |
| [c9b5a12](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c9b5a12eb3e3baa3ba53e5960faee995565a0686) | 13/11/2026 | Aclaró los contratos de creación y consulta de lotes en Swagger. |
| [d754c50](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d754c5007bc0bf9a9e6fa06af43b4dff99f93341) | 13/11/2026 | Especificó los datos de entrada y los resultados por entrada de la sincronización móvil. |
| [1fa7dbc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc06c1f16c7192889ae057ac7f676571926) | 13/11/2026 | Detalló la autenticación del Edge y los resultados del lote de telemetría. |
| [57e621f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/57e621f4ecb4d34e2eab8c2f8434e5728d41fe9e) | 13/11/2026 | Declaró las operaciones públicas sin requisito Bearer en el contrato. |
| [b2a9c05](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b2a9c0515bc5deea5ff88ea9a48cb4d0c80fc0b5) | 13/11/2026 | Declaró la firma de Stripe y el cuerpo original del webhook. |
| [b1603d3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b1603d3a666fd39fefd307a03700ebab0dc8a0e6) | 13/11/2026 | Expuso en OpenAPI qué operaciones están en desuso. |
| [74cdc32](https://github.com/five-smart-farm-creators/ichu-web-service/commit/74cdc32468c3ed310a839f418d1602309af03aef) | 13/11/2026 | Registró los transformadores de autenticación y deprecación de OpenAPI. |
| [1420d94](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1420d94fd5717f71e382ef17780983baca11b6a9) | 13/11/2026 | Añadió comprobaciones de los contratos revisados y las rutas de compatibilidad. |

El 13 de noviembre de 2026, hora de Lima, el repositorio del servicio Edge incorporó la guía local del flujo collar, Edge y nube. [five-smart-farm-creators/ichu-edge-service](https://github.com/five-smart-farm-creators/ichu-edge-service) · [c60215f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f62384d297a4e3067667fd1ce7c3003d26)

#### 6.2.2.8. Software Deployment Evidence for Sprint Review

Durante el Sprint 2, del 4 al 14 de noviembre de 2026, el equipo publicó una actualización de la Landing Page en GitHub Pages y nuevas versiones de la aplicación web en Firebase Hosting. También configuró el despliegue de la API central en Render con PostgreSQL y automatizó el arranque del Edge en GitHub Actions para las pruebas de integración del collar y el panel de alertas.

No se encontró evidencia de una publicación de la aplicación móvil en Google Play, TestFlight u otro canal de distribución. El APK debug compilado y abierto localmente en un emulador es evidencia de ejecución para desarrollo, no una versión de producción. Tampoco acredita despliegue del servicio móvil ni acceso a funciones autenticadas.

##### Landing Page en GitHub Pages

GitHub Pages publicó los archivos estáticos desde la raíz de la rama `main` del repositorio `ichu-website`. El ajuste de publicación incorporó `.nojekyll` para que GitHub Pages sirviera los fragmentos compartidos del encabezado y pie de página. El 14 de noviembre, la ejecución n.º 6 construyó el artefacto y lo desplegó con estado **Success** desde el commit `78d2120`. El sitio publicado respondió HTTP 200 al consultarlo el 15 de noviembre. [Ajustes de publicación del sitio](https://github.com/five-smart-farm-creators/ichu-website/blob/78d21204efd8f07f699d6573396d7da1c2840ab8/README.md#deployment) · [Ejecución de GitHub Actions](https://github.com/five-smart-farm-creators/ichu-website/actions/runs/43562156744) · [Landing Page publicada](https://five-smart-farm-creators.github.io/ichu-website/)

![GitHub Actions muestra el despliegue exitoso de la Landing Page desde main](assets/images/deployment/sprint-2-github-pages.jpg)

*Figura 6.13. Ejecución de GitHub Pages para el commit `78d2120`. Los trabajos `build`, `report-build-status` y `deploy` finalizaron correctamente.*

##### Aplicación web en Firebase Hosting

El 12 de noviembre se incorporaron `firebase.json` y `scripts/deploy-hosting.ps1` al repositorio `ichu-web-app`. El script compila la aplicación Angular, escribe la configuración de producción en el directorio de salida y publica `dist/ichu-web-app/browser` mediante Firebase CLI. Hosting sirve `index.html` para las rutas de la aplicación. En la verificación del 15 de noviembre, el sitio respondió HTTP 200 y su configuración publicada apuntó a la API de Render. [Commit de configuración](https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8b6ff837ffdcbef67b5ed22e9c07635be7a195) · [Aplicación web publicada](https://ichu-smartfarm.web.app/)

El historial de Firebase Hosting registra las publicaciones del **12 de noviembre** con hash `c5bbff` a las 12:21 p. m. y `536113` a las 12:33 p. m., y la del **13 de noviembre** con hash `638a24` a la 1:17 a. m. La primera fila de la captura muestra la publicación posterior al cierre del sprint, del 15 de noviembre.

![Historial de Firebase Hosting con los hashes y las fechas de publicación de ICHU](assets/images/deployment/sprint-2-firebase-hosting.png)

*Figura 6.14. Historial de versiones del sitio Ichu-SmartFarm en Firebase Hosting. La captura conserva las fechas, los hashes y el total de archivos de cada versión.*

##### API central y PostgreSQL en Render

El 10 de noviembre, el commit `b8dc73f` incorporó el `Dockerfile` y el Blueprint `render.yaml`. El Dockerfile compila la API en una etapa con el SDK de .NET y ejecuta el artefacto publicado en una imagen de ASP.NET Core, con un usuario sin privilegios y en el puerto `8080`. El Blueprint define el servicio web `ichu-web-service` y la base PostgreSQL 17 `ichu-db` en la región de Oregon. Render quedó configurado para desplegar los cambios de `main`, consultar `/health` y habilitar la documentación OpenAPI en el entorno de producción. El 11 de noviembre, GitHub registró como exitosa la operación asociada a `main - ichu-db`. El 15 de noviembre, `GET /health` devolvió **HTTP 200** y `Healthy`, lo que acredita que la API desplegada pudo conectarse a su base de datos en esa comprobación. [Configuración y contenedor en GitHub](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73fd1e0c0cc0cd69af297071895937c33057) · [Registro de estado de la base](https://api.github.com/repos/five-smart-farm-creators/ichu-web-service/deployments/7702886599/statuses) · [Estado de la API](https://ichu-web-service.onrender.com/health)

![Blueprint de Render con el Dockerfile, el health check y el despliegue automático desde main](assets/images/deployment/sprint-2-render-blueprint.jpg)

*Figura 6.15. Blueprint versionado para construir en Render con `Dockerfile`, verificar `/health` y desplegar automáticamente desde `main`.*

##### Entorno de integración del Edge, collar y panel

El 14 de noviembre, hora de Lima, los trabajos `end-to-end` de ambos repositorios de firmware prepararon un entorno temporal en GitHub Actions. Instalaron las dependencias del Edge, cargaron las reglas y la asignación del collar para la prueba y arrancaron la API local en el ejecutor. El trabajo del collar compiló el firmware, lo ejecutó en Wokwi contra el Edge y comprobó una alerta crítica de temperatura. El trabajo del panel generó una alerta crítica con el simulador del collar y ejecutó en Wokwi el firmware del panel conectado al mismo entorno de prueba de ese trabajo. Ambos trabajos finalizaron correctamente. [Ejecución del collar](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/actions/runs/43678278990/job/132703971532) · [Ejecución del panel](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/actions/runs/43678289266/job/132703645150)

![GitHub Actions muestra el arranque del Edge, la simulación del collar y la verificación de una alerta crítica](assets/images/deployment/sprint-2-edge-collar-ci.jpg)

*Figura 6.16. Registro del trabajo del collar. Se observa el arranque de la API del Edge, la simulación en Wokwi y la comprobación de la alerta crítica de temperatura.*

![GitHub Actions muestra el arranque del Edge, la generación de una alerta y la simulación del panel](assets/images/deployment/sprint-2-edge-panel-ci.jpg)

*Figura 6.17. Registro del trabajo del panel de alertas. Se observa la generación de la alerta de prueba y la ejecución del firmware en Wokwi contra el Edge.*

#### 6.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint 2, del **4 al 14 de noviembre de 2026**, los cinco integrantes trabajaron sobre ramas de funcionalidad y corrección. Los pull requests del sitio, la API y las aplicaciones muestran cómo se incorporaron los cambios a `develop` y cómo se ajustaron las aplicaciones a los contratos del backend. La publicación del sitio siguió su rama de release hacia `main`, según la evidencia de la sección 6.2.2.8. [Integración del sitio](https://github.com/five-smart-farm-creators/ichu-website/pull/17) · [Correcciones de rutas de la API](https://github.com/five-smart-farm-creators/ichu-web-service/pull/49) · [Alineación del cliente móvil](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24)

##### Actividad por repositorio e integrante

Commits de autoría de cada integrante por repositorio, contados en `main` y `develop` sin incluir los commits de fusión. Un cero indica que no se registraron commits de ese integrante en el repositorio.

| Producto o entregable | Alison Arrieta | Diego Avalos | Flor Contreras | Giorgio Awad | Manuel Sanchez | Total |
|---|---:|---:|---:|---:|---:|---:|
| Landing Page | 4 | 2 | 9 | 4 | 0 | 19 |
| API central | 96 | 14 | 125 | 6 | 23 | 264 |
| Aplicación web | 0 | 9 | 91 | 0 | 0 | 100 |
| Aplicación móvil | 13 | 67 | 14 | 0 | 32 | 126 |
| Edge Service | 0 | 0 | 30 | 0 | 0 | 30 |
| Firmware del collar | 0 | 0 | 20 | 0 | 0 | 20 |
| Firmware del panel | 0 | 0 | 9 | 0 | 0 | 9 |
| Informe | 1 | 0 | 17 | 3 | 0 | 21 |
| **Total** | **114** | **92** | **315** | **13** | **55** | **589** |

<details>
<summary>Referencias de GitHub utilizadas para el recuento</summary>

| Repositorio | main | develop |
|---|---|---|
| [`ichu-website`](https://github.com/five-smart-farm-creators/ichu-website) | [78d2120](https://github.com/five-smart-farm-creators/ichu-website/commits/78d21204efd8f07f699d6573396d7da1c2840ab8/) | [95add4a](https://github.com/five-smart-farm-creators/ichu-website/commits/95add4abe6acc3bc6b6221ed725a4965a44d5dca/) |
| [`ichu-web-service`](https://github.com/five-smart-farm-creators/ichu-web-service) | [5633425](https://github.com/five-smart-farm-creators/ichu-web-service/commits/56334256512d342913b7edf770ac500e4fa72033/) | [e17e23a](https://github.com/five-smart-farm-creators/ichu-web-service/commits/e17e23aae7250a0053e5fe276b7abd295e1c7216/) |
| [`ichu-web-app`](https://github.com/five-smart-farm-creators/ichu-web-app) | [34ada2b](https://github.com/five-smart-farm-creators/ichu-web-app/commits/34ada2b19de6213014669e1d2fe1ec35c2f6d09d/) | [b67c4fc](https://github.com/five-smart-farm-creators/ichu-web-app/commits/b67c4fcccc03bb800b85fd760a35581ef836bd15/) |
| [`ichu-mobile-app`](https://github.com/five-smart-farm-creators/ichu-mobile-app) | [24b1520](https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/24b1520105eb49c291a5b1f860c24a43e36336df/) | [abb688e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/abb688e128217846e8aa0f73d0b43eeafb20b2ab/) |
| [`ichu-edge-service`](https://github.com/five-smart-farm-creators/ichu-edge-service) | [d85e433](https://github.com/five-smart-farm-creators/ichu-edge-service/commits/d85e43368614dadcb0013e285ece8c69a32aa67d/) | [3bc6a67](https://github.com/five-smart-farm-creators/ichu-edge-service/commits/3bc6a67d12efa85099f807b25ff94a31918664cd/) |
| [`ichu-cattle-band-embedded-app`](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app) | [8a9671f](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/8a9671f6ba5c62a7425d760d64eef6a3d7870bc2/) | [4c6031e](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/4c6031edc7683dbb0a2185262d51c999839964f7/) |
| [`ichu-alert-panel-embedded-app`](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app) | [353039b](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/353039bc2211a2d0b9a7c2539f864828e76574b5/) | [144393b](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/144393ba403744744b4b4981af5dd872f0318a3c/) |
| [`ichu-report`](https://github.com/five-smart-farm-creators/ichu-report) | [6ae1982](https://github.com/five-smart-farm-creators/ichu-report/commits/6ae1982b319224018c59c2f57938c50a6bfd334a/) | [10dee2b](https://github.com/five-smart-farm-creators/ichu-report/commits/10dee2bf7ee026d9da9fd961e24a34e93196e8ae/) |

</details>

##### Aportes verificables por integrante

- **Arrieta Quispe, Alison Jimena.** Actualizó el contenido de la página del equipo, precisó en OpenAPI la autenticación y las respuestas del lote de telemetría del Edge, y conectó la navegación de las vistas de bebederos en la aplicación móvil. [Commit del sitio](https://github.com/five-smart-farm-creators/ichu-website/commit/3197ba128f9f393df601801e47ac3e8b58268bca) · [Commit del contrato de telemetría](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc06c1f16c7192889ae057ac7f676571926) · [Commit de navegación móvil](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c34409715b1de3ccab4c75a5d2c355bbb7f70d)
- **Avalos Cordova, Diego Andres.** Corrigió la carga de componentes compartidos en la Landing Page, aportó los adaptadores de persistencia e identidad Firebase de la API y desarrolló pantallas de cuenta y asesoría en la aplicación web. En la aplicación móvil integró la sincronización de registros de campo y la alineación de los clientes de alertas y telemetría con el backend. [Commit del sitio](https://github.com/five-smart-farm-creators/ichu-website/commit/d9f5b977291810c6fca013de7f7bc5772023496e) · [Commit de identidad en la API](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3fe5a39a14e8b58841a367fad8b908adfce7c6d9) · [Commit de pantallas web](https://github.com/five-smart-farm-creators/ichu-web-app/commit/285667923abcfcd48f8c353aa82e5dfe6f1c5969) · [Commit de sincronización móvil](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a5854836a991e29d0d727d118f43b923da0a847)
- **Awad Vargas, Giorgio Marzouk.** Corrigió la publicación de los fragmentos compartidos en GitHub Pages y la carga de recursos de la página de recuperación. En la API aportó los servicios y la persistencia de Cattle Information. En el informe incorporó el diseño de las entrevistas de validación. [Commit de publicación](https://github.com/five-smart-farm-creators/ichu-website/commit/6c82be20cad7ac723e197562e01c25d926e8fc5b) · [Commit de Cattle Information](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2b749597230c0545c6fc93f98606065bd6f4a1c4) · [Commit del informe](https://github.com/five-smart-farm-creators/ichu-report/commit/03ca151628df67b1d9af8210ff5b231e6cd918ed)
- **Contreras Leon, Flor de María.** Incorporó la consulta de asignaciones de collares para el Edge en la API central, conectó el dashboard web con alertas y datos del hato, y añadió las pantallas móviles de gestión de animales. En el Edge implementó la recepción y sincronización de telemetría y automatizó la integración de ambos firmwares con el servicio en Wokwi. [Commit de asignaciones](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae963a0e5b4fead2d145d87bb12120d2105e) · [Commit del dashboard web](https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc78a3f05615b6b4eb9e56fe12147b1c232) · [Commit de gestión móvil](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358843efded6df5bce8d764685d698ac2c9b) · [Commit del Edge](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba664dd03ce07812468979933617a971ec0d3) · [Integración del collar](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a7830effba656d2937b4dcf46381ab095447e115) · [Integración del panel](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/3dc8eabe6f7b0749ca25af45ef7ae401bdf65998)
- **Sanchez Arenas, Manuel Angel.** Ajustó rutas y pruebas de integración de Planning en la API. En la aplicación móvil desarrolló el modelo y la consulta autorizada de alertas del Edge y cubrió la integración de la ruta con pruebas. [Commits de Planning](https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits) · [Commits de alertas del Edge](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits) · [Commit de pruebas móviles](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2df12bb688ecfb7aeec254683806fd5f84a)

##### Capturas de GitHub Insights y commits

Las Figuras 6.18 y 6.19 muestran la actividad semanal que GitHub Insights presenta para `main` con el intervalo del sprint. La tabla utiliza además `develop` para incluir el trabajo de desarrollo integrado en esa rama. [Alcance del gráfico de colaboradores de GitHub](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-a-projects-contributors)

![GitHub Insights del sitio web con contribuciones semanales a main del 4 al 14 de noviembre de 2026](assets/images/collaboration/commits/sprint-2-insights-website.jpg)

*Figura 6.18. GitHub Insights de la Landing Page. Se observa la actividad semanal de commits en `main` para el intervalo seleccionado. [Gráfico del sitio](https://github.com/five-smart-farm-creators/ichu-website/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z)*

![GitHub Insights de la aplicación web con contribuciones semanales a main del 4 al 14 de noviembre de 2026](assets/images/collaboration/commits/sprint-2-insights-web-app.jpg)

*Figura 6.19. GitHub Insights de la aplicación web. En el intervalo seleccionado, la barra de la segunda semana de noviembre concentra la mayor actividad visible. [Gráfico de la aplicación web](https://github.com/five-smart-farm-creators/ichu-web-app/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z)*

![Historial de commits del sitio web con cambios de contenido de Alison y ajustes de publicación de Giorgio](assets/images/collaboration/commits/sprint-2-commits-website.jpg)

*Figura 6.20. Historial de `develop` de la Landing Page. Se identifican los cambios de Alison en contenidos y las correcciones e integraciones de Giorgio en los recursos publicados. [Historial del sitio](https://github.com/five-smart-farm-creators/ichu-website/commits/95add4abe6acc3bc6b6221ed725a4965a44d5dca/)*

![Pull request 47 de la API central con commits registrados para las correcciones de Planning](assets/images/collaboration/commits/sprint-2-commits-api-planning.jpg)

*Figura 6.21. Commits del PR 47 de la API central. GitHub muestra los ajustes de rutas realizados por Manuel y la integración a `develop` efectuada por Diego. [Historial del PR 47](https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits)*

![Pull request 8 de la aplicación web con commits sobre cuentas, perfiles y acceso al hato](assets/images/collaboration/commits/sprint-2-commits-web-app.jpg)

*Figura 6.22. Commits del PR 8 de la aplicación web. Los cambios de Flor incorporan la búsqueda de unidades por código de acceso, las traducciones y las vistas de cuenta y asesoría. [Historial del PR 8](https://github.com/five-smart-farm-creators/ichu-web-app/pull/8/commits)*

![Pull request 22 de la aplicación móvil con commits de la vista de alertas del Edge](assets/images/collaboration/commits/sprint-2-commits-mobile-edge-alerts.jpg)

*Figura 6.23. Commits del PR 22 de la aplicación móvil. El listado muestra el modelo y la lectura autorizada de alertas desarrollados por Manuel. Diego integró la rama en `develop`. [Historial del PR 22](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits)*

##### Interpretación de la colaboración

La API central reunió commits de los cinco integrantes. Junto con las aplicaciones web y móvil sumó **490 de los 568 commits** registrados en repositorios de software. La colaboración también se observa dentro de cambios concretos. En el PR 47 de la API, Manuel ajustó las rutas de Planning y Diego actualizó las pruebas de planes de nutrición. En el PR 22 de la aplicación móvil, el modelo y la lectura autorizada de alertas del Edge se integraron en la misma rama que la vista que las presenta. El PR 24 registró después los ajustes a los contratos de telemetría, alertas y asesoría del backend. [Pruebas de Planning](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2554bc8) · [Integración móvil de alertas](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22) · [Alineación de contratos](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24)

En el Edge, el collar y el panel, la autoría de los commits revisados se concentró en Flor. Los flujos de GitHub Actions enlazaron el trabajo de esos tres repositorios mediante ejecuciones del Edge y simulaciones de los firmwares, documentadas en la sección 6.2.2.8. Los recuentos reflejan actividad de versionado y se interpretan junto con el contenido de los cambios y las integraciones observadas.

## 6.3. Validation Interviews

### 6.3.1. Diseño de Entrevistas

**Segmento 1:** Medianos y Grandes Ganaderos (Propietarios y Administradores de Estancias)

Este segmento representa al comprador principal y responsable de la gestión del predio. El objetivo es evaluar si comprende la propuesta de ICHU, puede priorizar una alerta, consultar la información de un animal y registrar una observación en campo sin conexión, además de conocer las condiciones bajo las cuales consideraría utilizar el servicio.

#### BLOQUE 1: Datos Demográficos y de Perfil

**Objetivo:** Identificar al participante, su responsabilidad sobre el hato y los dispositivos que utiliza para trabajar.

1. ¿Cuál es su nombre completo, edad y distrito de residencia?
2. ¿Cuántos animales maneja y cuál es su rol en el predio?
3. ¿Su celular es Android o iPhone? En la computadora, ¿qué navegador utiliza habitualmente?

---

#### BLOQUE 2: Comprensión de la Landing Page y Acceso a la Plataforma

**Objetivo:** Evaluar si la propuesta para ganaderos resulta comprensible y si el participante identifica cómo acceder al producto.

1. **Tarea 1 — Landing Page:** Abra el enlace proporcionado, cambie el idioma a español y explore la información dirigida a ganaderos. Con sus propias palabras, ¿qué le ofrece ICHU?
2. Si quisiera entrar ahora a la plataforma, ¿por dónde lo haría?

---

#### BLOQUE 3: Atención de Alertas y Consulta del Animal en la Aplicación Web

**Objetivo:** Evaluar la priorización de alertas, el registro de una atención y la comprensión de los datos individuales del ganado.

1. **Tarea 2 — Atención de una alerta:** Ingrese con la cuenta de prueba proporcionada, cambie el idioma a español y atienda la alerta que considere más urgente de su hato. Deje registrado qué encontró y qué hizo.
2. ¿Por qué eligió esa alerta? Del uno al siete, donde uno es muy difícil y siete es muy fácil, ¿qué tan fácil le resultó la tarea? ¿Qué facilitó o dificultó completarla?
3. **Tarea 3 — Consulta del animal:** El capataz indica que la vaca AR-012 está decaída. Encuéntrela en la plataforma y revise cómo ha cambiado su temperatura. ¿Qué interpreta de la información que ve?
4. ¿Esta herramienta le serviría para reemplazar o complementar su cuaderno o Excel? ¿Qué información o función le faltaría?

---

#### BLOQUE 4: Registro de Campo sin Conexión en la Aplicación Móvil

**Objetivo:** Evaluar si el participante puede registrar una observación sin señal y comprende el estado de ese registro.

1. **Tarea 4 — Registro sin conexión:** Abra la aplicación móvil y, con señal, busque la vaca AR-027 de su fundo. Luego active el modo avión y registre que observó al animal en celo.
2. ¿Cómo sabe si el registro quedó guardado y dónde cree que se encuentra?
3. ¿Qué cree que ocurrirá con ese registro cuando vuelva la señal?

---

#### BLOQUE 5: Valor Percibido y Cierre

**Objetivo:** Conocer la utilidad percibida, las condiciones de adopción y la opinión final del participante.

1. ¿Qué fue lo más útil de la experiencia y qué cambiaría?
2. ¿Consideraría pagar un plan anual por ICHU? ¿Hasta qué monto y bajo qué condiciones? Si no lo contrataría, ¿por qué?
3. En una frase, ¿qué le pareció ICHU? ¿Autoriza que utilicemos esta opinión en el video del producto?

**Segmento 2:** Zootecnistas y Médicos Veterinarios

Este segmento reúne a los profesionales que asesoran fundos desde la perspectiva de la atención clínica. El objetivo es evaluar si comprenden la propuesta de ICHU para su trabajo, pueden consultar las variables de un animal, registrar una intervención y solicitar acceso a una unidad productiva desde la aplicación móvil.

#### BLOQUE 1: Datos Demográficos y Ecosistema de Trabajo

**Objetivo:** Identificar al participante, su experiencia de asesoría y las herramientas que utiliza para registrar sus atenciones.

1. ¿Cuál es su nombre completo, edad y distrito de residencia?
2. ¿Cuántos años lleva ejerciendo y cuántos fundos asesora? ¿Qué responsabilidad tiene en ellos?
3. ¿Su celular es Android o iPhone? ¿Qué navegador utiliza y dónde anota actualmente lo que realiza en cada atención?

---

#### BLOQUE 2: Comprensión de la Landing Page y Acceso Profesional

**Objetivo:** Evaluar si el profesional se reconoce en la propuesta y encuentra cómo iniciar su acceso al servicio.

1. **Tarea 1 — Landing Page:** Abra el enlace proporcionado, cambie el idioma a español y explore la información dirigida a veterinarios. Con sus propias palabras, ¿qué le ofrece ICHU para su trabajo?
2. Si quisiera registrarse ahora, ¿por dónde lo haría?

---

#### BLOQUE 3: Consulta de Parámetros y Registro Clínico en la Aplicación Web

**Objetivo:** Evaluar la selección del fundo, la interpretación de las variables disponibles y el registro de una intervención en el historial del animal.

1. **Tarea 2 — Consulta de parámetros:** Ingrese con la cuenta de prueba proporcionada, cambie el idioma a español, seleccione el Fundo Demo ICHU y revise la temperatura, actividad y rumia de la vaca AR-012 durante los últimos siete días.
2. ¿Qué interpreta de estos datos y qué necesitaría comprobar durante una visita? ¿Qué le genera confianza o desconfianza en la información presentada?
3. **Tarea 3 — Registro clínico:** En el entorno de prueba, registre la intervención que consideraría para este caso, incluyendo producto, dosis y días de retiro de leche.
4. ¿Encontró los campos que necesita para documentar una atención? ¿Qué agregaría o cambiaría?

---

#### BLOQUE 4: Solicitud de Acceso desde la Aplicación Móvil

**Objetivo:** Evaluar si el profesional puede solicitar autorización sobre un fundo y comprende cómo consultar el estado de su solicitud.

1. **Tarea 4 — Solicitud de asesoría:** Un ganadero del fundo Los Andes lo ha contratado y le ha proporcionado un código de acceso de prueba. Desde la aplicación móvil, busque esa unidad productiva y envíe una solicitud de acceso indicando el motivo.
2. ¿Cómo sabe si la solicitud fue enviada?
3. ¿Cómo comprobaría si el ganadero aceptó su solicitud?

---

#### BLOQUE 5: Valor Percibido y Cierre

**Objetivo:** Conocer la utilidad percibida para la asesoría profesional y las condiciones bajo las cuales recomendaría la herramienta.

1. ¿Qué fue lo más útil de la experiencia y qué cambiaría?
2. ¿Recomendaría ICHU a los ganaderos que asesora? ¿Por qué y bajo qué condiciones?
3. En una frase, ¿qué le pareció ICHU? ¿Autoriza que utilicemos esta opinión en el video del producto?

Con esta estructura, cada entrevista comienza con el perfil del participante, continúa con tareas sobre la Landing Page y las aplicaciones, y termina con su valoración de la experiencia. Las respuestas y dificultades se recogen tal como ocurran, sin asumir que las funciones se completarán correctamente ni que la opinión final será favorable.

### 6.3.2. Registro de Entrevistas

El registro de validación reúne a tres ganaderos y tres médicos veterinarios. Las sesiones con Claudia Sifuentes, Alex Avila y Franz Toledo se realizaron el 3 de diciembre de 2026. Incluyeron preguntas de perfil, una revisión guiada de la Landing Page y de la aplicación web, y comentarios sobre el flujo de asesorías en Android. Durante la explicación del flujo móvil, la pantalla compartida continuó mostrando la aplicación web.

Cada ficha incluye los datos declarados por el participante, una captura representativa, el inicio, la duración y un resumen de sus apreciaciones. En las tres entrevistas a médicos veterinarios, **0:00** corresponde al inicio de cada grabación individual. Sus duraciones se obtuvieron de los archivos MP4 y se redondearon al segundo. Las marcas de los tres ganaderos se conservan respecto del video enlazado en sus fichas.

El registro alcanza el mínimo de tres entrevistas por segmento establecido en el statement. Para la entrega audiovisual, su Anexo C establece un único video MP4 de validación en Microsoft Stream/Clipchamp y señala considerar una edición de tres a cinco minutos por entrevista, con títulos que identifiquen al participante, su segmento y la fecha.

#### Segmento 1. Medianos y grandes ganaderos

##### Entrevista a Alberto Pérez

| Edad | Distrito de residencia | Inicio en el video | Duración |
|---|---|---|---|
| 40 años | Olmos | 00:13:31 | 00:07:31 |

Al revisar la Landing Page, Alberto identificó con rapidez qué ofrece ICHU y valoró que el contenido pudiera consultarse en español e inglés. Durante la revisión de la aplicación web destacó el monitoreo de la salud del ganado y la posibilidad de obtener indicadores a partir de los dispositivos. Explicó que en su empresa cada área mantiene archivos de Excel o Word por separado y que reunirlos demora la consulta. Consideró que centralizar la información facilitaría la atención oportuna de los animales.

[![Alberto Pérez durante la revisión del historial clínico en la aplicación web](assets/images/validation-interviews/alberto-perez.jpg)](https://tinyurl.com/validation-interviews-ichu)

*Figura 6.24. Alberto Pérez durante la revisión de la aplicación web. El fotograma de 00:17:14 muestra la vista de historial clínico.*

##### Entrevista a Zahir Sánchez

| Edad | Distrito de residencia | Inicio en el video | Duración |
|---|---|---|---|
| 24 años | Lurín | 00:21:02 | 00:08:05 |

Zahir identificó en la Landing Page el seguimiento individual mediante collares y destacó la utilidad de consultar la temperatura, el movimiento y los eventos de cada animal frente a los registros manuales que usa en el predio. Para ingresar a la aplicación verificó su correo y volvió a iniciar sesión. Ya en el panel, reconoció los filtros por periodo, las alertas y la opción de exportar información. Planteó migrar sus registros de manera gradual y probar el sistema en su trabajo diario.

[![Zahir Sánchez revisa el panel Mi hato en la aplicación web](assets/images/validation-interviews/zahir-sanchez.jpg)](https://tinyurl.com/validation-interviews-ichu)

*Figura 6.25. Zahir Sánchez durante la revisión del panel «Mi hato» después de ingresar a la aplicación. Fotograma de 00:26:42.*

##### Entrevista a Jorge Chumpitaz

| Edad | Distrito de residencia | Inicio en el video | Duración |
|---|---|---|---|
| 24 años | Oxapampa | 00:29:07 | 00:12:24 |

Durante la demostración, Jorge valoró el seguimiento de los animales por etapa y mostró interés en las cercas virtuales. Preguntó cómo se conectaría la ubicación con los dispositivos y cómo se repartiría con el veterinario el registro de la información clínica. Consideró que la aplicación ayudaría a ordenar los procesos del predio y señaló que conversaría con los demás propietarios para evaluar su viabilidad.

[![Jorge Chumpitaz observa la vista Ubicación y cercas durante la demostración](assets/images/validation-interviews/jorge-chumpitaz.jpg)](https://tinyurl.com/validation-interviews-ichu)

*Figura 6.26. Demostración de la vista «Ubicación y cercas» durante la entrevista a Jorge Chumpitaz. Fotograma de 00:32:54.*

#### Segmento 2. Médicos veterinarios

##### Entrevista a Claudia Sifuentes

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 34 años | Pachacámac, Lima | 0:00 | 00:08:41 |

**Link de entrevista completa:** ___

Claudia indicó que lleva seis años ejerciendo y asesora cinco fundos de ganado bovino, donde realiza atenciones clínicas y controles de seguimiento. Utiliza un celular Android y el navegador Chrome. Lleva un cuaderno de campo y organiza los controles de cada fundo en Excel.

Al revisar la Landing Page, identificó la consulta del historial de la vaca y el seguimiento entre visitas como apoyos para su trabajo y para compartir información con el ganadero. Para registrarse, señaló la ruta «Ir a la aplicación web» y «Crear una cuenta» en la pantalla de acceso.

En la aplicación web se recorrieron la ficha de AR-012 y el monitoreo de los últimos siete días. Claudia explicó que compararía temperatura, actividad y rumia, y que preguntaría al ganadero por el apetito y otros cambios observados. Para confiar en la información, revisaría las fechas y la continuidad de las lecturas. Ante la ausencia de mediciones en pantalla, señaló que necesitaría datos de varios días para comparar la evolución del animal. También se mostraron el registro de una intervención clínica con datos de ensayo y el registro de su periodo de retiro. Para continuar un caso atendido por otro colega, consideró importante conocer qué se aplicó, cuándo y hasta qué fecha se indicó el retiro. Propuso agregar una indicación clara para el próximo control.

En el bloque móvil se explicó la búsqueda del fundo mediante un código, el motivo de la solicitud y la consulta del historial de asesorías. Claudia identificó el mensaje de recepción y el estado «Pendiente» como señales de envío; interpretó «Concedida» como autorización y señaló que comprobaría el alcance y el vencimiento del permiso. Para confirmar la aceptación, verificaría nuevamente la sesión, elegiría el fundo autorizado y consultaría su historial de asesorías.

En su valoración final destacó relacionar el historial con el seguimiento entre visitas y sugirió hacer más visible la observación más reciente del animal. Recomendaría ICHU si mantiene los datos actualizados y facilita la gestión del acceso veterinario, comenzando por probarlo en uno de los fundos que asesora. Autorizó el uso de su opinión en el video del producto.

![Claudia Sifuentes durante la revisión de los periodos de retiro de AR-012 en la aplicación web](assets/images/validation-interviews/claudia-sifuentes.jpg)

*Figura 6.27. Claudia Sifuentes durante la revisión de los periodos de retiro en ICHU. Fotograma de 00:07:30 de la grabación individual video1130779209.mp4.*

##### Entrevista a Alex Avila

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 29 años | Lurín, Lima | 0:00 | 00:08:21 |

**Link de entrevista completa:** ___

Alex indicó que lleva seis años ejerciendo y asesora cuatro fundos de ganado bovino lechero, donde realiza atenciones clínicas y controles sanitarios. Utiliza Android y Chrome. Registra las atenciones en un cuaderno y después traslada parte de la información a Excel.

Al revisar la Landing Page, identificó como propuesta reunir el historial de cada vaca y consultar los datos del collar para preparar las visitas y dar seguimiento a las atenciones. Para registrarse, indicó que entraría por «Ir a la aplicación web» y buscaría «Crear una cuenta» en la pantalla de acceso.

Durante el recorrido de la aplicación web se consultaron la ficha de AR-012, el monitoreo y el formulario de periodos de retiro. Alex explicó que compararía la temperatura con la actividad y la rumia, y que revisaría al animal durante la visita. Para confiar en los datos, necesitaría conocer su fecha de captura y comprobar que estén completos. Frente a la ausencia de lecturas, solicitó mediciones de varios días y sus fechas para comparar los cambios del animal. En la revisión del registro clínico y del retiro, valoró identificar producto, dosis y fechas, y propuso agregar la vía de administración y el lote del producto.

En el bloque de Android se explicó el acceso a «Asesorías veterinarias», la búsqueda de una unidad productiva con su código, el ingreso del motivo y la consulta del estado de la asesoría. Alex reconoció el mensaje de recepción y el estado «Pendiente» como confirmación del envío. Explicó que «Concedida» indica la autorización del ganadero y que revisaría el alcance y la fecha de vencimiento. Para comprobar la aceptación, actualizaría la sesión, revisaría las unidades autorizadas y verificaría los permisos de la asesoría.

Al cierre, destacó reunir la información de la vaca y sus atenciones, y propuso mejorar la visibilidad del estado de las solicitudes. Consideraría recomendar ICHU si mantiene los datos actualizados y facilita el trabajo en campo, después de probarlo en un fundo antes de extender la recomendación a sus demás clientes.

![Alex Avila durante la revisión del formulario de periodos de retiro de AR-012](assets/images/validation-interviews/alex-avila.jpg)

*Figura 6.28. Alex Avila durante la revisión del formulario de periodos de retiro y su vínculo con una intervención clínica. Fotograma de 00:04:30 de la grabación individual video2259381573.mp4.*

##### Entrevista a Franz Toledo

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

**Entrevistador:** Giorgio Awad.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 34 años | Pachacámac, Lima | 0:00 | 00:09:00 |

**Link de entrevista completa:** [veterinario3.mp4](https://drive.google.com/file/d/1Q4AVB4aHF9_8aWYkNJe04YUuAh5sn8B5/view)

Franz indicó que lleva seis años ejerciendo y que asesora cinco fundos de ganado bovino, donde realiza atenciones clínicas y controles de seguimiento. Usa un celular Android, navega con Chrome y lleva un cuaderno de campo.

Al revisar la Landing Page, identificó que ICHU le permitiría consultar el historial de una vaca, revisar lo ocurrido entre visitas y compartir información con el ganadero. Para registrarse, señaló el botón de acceso a la aplicación y la opción «Crear una cuenta».

En la aplicación web, buscó el animal del caso de prueba, AR-012, para revisar sus datos de los últimos siete días. Explicó que compararía temperatura, actividad y rumia para detectar cambios simultáneos, y que preguntaría al ganadero por el apetito y otros cambios observados en el fundo. Indicó que revisaría las fechas y la continuidad de las lecturas antes de usar esos datos en la visita.

En el recorrido clínico se registró un tratamiento de prueba con producto y dosis. Luego se abrió la pestaña «Periodos de retiro» en Planificación sanitaria y se revisaron los campos de inicio y fin del retiro de leche. Franz señaló que, para continuar la atención de otro veterinario, necesitaría saber qué producto se aplicó, en qué dosis y hasta cuándo se indicó el retiro. Sugirió añadir una instrucción clara para el próximo control.

En el bloque sobre Android, identificó el aviso de recepción y el estado «Pendiente» como señales de que la solicitud de asesoría fue enviada. Explicó que, al ver el estado «Concedida», comprobaría qué acciones le permite el ganadero y hasta cuándo. Para verificar la aceptación, volvería a iniciar sesión, seleccionaría el fundo autorizado y consultaría el estado y los permisos en el historial de asesorías. Durante la conversación se mantuvo compartida la aplicación web. Al cierre, en 00:08:47, Franz mostró por cámara la pantalla de cuenta verificada de la aplicación Android.

En su valoración final, destacó la posibilidad de relacionar el historial con el seguimiento entre visitas y sugirió dar mayor visibilidad a la observación más reciente de cada animal. Recomendaría ICHU si los datos se mantienen actualizados y se facilita la gestión del acceso veterinario. Empezaría con una prueba en uno de los fundos que asesora y autorizó el uso de su opinión en el video del producto.

![Franz Toledo y Giorgio Awad durante la revisión de los periodos de retiro en ICHU](assets/images/validation-interviews/franz-toledo.jpg)

*Figura 6.29. Franz Toledo y Giorgio Awad durante la revisión de los periodos de retiro en la aplicación web. Fotograma de 00:05:25 de la grabación individual veterinario3.mp4.*

### 6.3.3. Evaluaciones según heurísticas

En esta sección se evalúa preliminarmente la experiencia de usuario, considerando usabilidad, arquitectura de información y diseño inclusivo. La inspección de los seis hallazgos se basa en el código móvil y los contratos del servicio web. Las seis capturas corresponden a vistas de la aplicación Flutter ejecutadas en un AVD Android 17 (API 37, x86_64) y documentan los estados analizados. La inspección permite evaluar la interfaz frente a los flujos y contratos; no constituye una verificación de autenticación Firebase, integración de servicios en producción ni observación de participantes. Los hallazgos proceden de esa inspección técnica. Las tres entrevistas a médicos veterinarios, registradas en 6.3.2, recogen apreciaciones sobre el flujo de asesorías móviles mientras la pantalla compartida muestra la aplicación web. Las severidades son provisionales y requieren contraste en recorridos autorizados con personas usuarias.

#### ESCALA DE SEVERIDAD:

<table border="1" cellspacing="0" cellpadding="6">
    <thead>
        <tr align="center">
          <td><strong>Nivel</strong></td>
          <td><strong>Descripción</strong></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo.</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente reléase</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta.</td>
        </tr>
        <tr>
            <td>4</td>
            <td>Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento.</td>
        </tr>
    </tbody>
</table>

#### TABLA RESUMEN:

| # | Problema | Severidad provisional | Heurística / principio | Tarea core relacionada |
|---|---|---:|---|---|
| 1 | La tarjeta de alerta identifica al animal con su UUID interno y no permite abrir directamente su ficha. | 3 | Correspondencia con el mundo real; reconocimiento antes que recuerdo. | Priorizar una alerta e identificar al animal afectado. |
| 2 | Las alertas se muestran por fecha descendente y la aplicación solo permite filtrar por estado; no hay filtro ni agrupación por severidad. | 2 | Flexibilidad y eficiencia de uso; reconocimiento antes que recuerdo. | Encontrar la alerta más urgente entre muchas alertas. |
| 3 | Los registros offline rechazados o en conflicto quedan pendientes sin una acción para corregirlos o resolverlos desde la aplicación. | 3 | Ayuda para reconocer, diagnosticar y recuperarse de errores; control y libertad del usuario. | Sincronizar y resolver registros de campo. |
| 4 | La preparación para trabajar sin conexión exige buscar cada animal por arete exacto mientras hay conexión; no se identifica un flujo de precarga por lote o hato. | 2 | Flexibilidad y eficiencia de uso. | Preparar el teléfono antes de registrar eventos en campo. |
| 5 | La concesión directa y las tarjetas sin perfil legible identifican al veterinario mediante su UUID de cuenta. | 3 | Correspondencia con el mundo real; prevención de errores. | Otorgar o revisar el acceso de un veterinario. |
| 6 | El diálogo de confirmación de revocación no identifica al veterinario, rancho ni alcance afectados. | 2 | Prevención de errores; control y libertad del usuario. | Revocar el acceso de un veterinario. |

#### DESCRIPCIÓN DE PROBLEMAS:

##### PROBLEMA #1: El animal de la alerta solo aparece como identificador técnico

* **Severidad:** 3
* **Heurística violada:** Correspondencia entre el sistema y el mundo real; reconocimiento antes que recuerdo.
* **Tarea relacionada:** Tarea 2 — Atención de una alerta; Tarea 3 — Consulta del animal.
* **Descripción del problema:** La tarjeta principal muestra `cattleId`, que es un UUID, bajo la etiqueta de identificación del animal. No muestra el arete ni un nombre reconocible, y la tarjeta no ofrece una acción directa para abrir la ficha del animal. Para decidir a quién atender, el usuario tendría que recordar o buscar por separado a qué animal corresponde el UUID. Esto añade pasos y puede retrasar la respuesta ante una alerta.
* **Recomendación:** Mostrar el arete como identificador principal, acompañarlo con el nombre o descripción disponible y permitir abrir la ficha del animal y su monitoreo desde la alerta. Conservar el UUID en los detalles técnicos.

![Vista móvil de una alerta que identifica al animal con un UUID](assets/images/implementation/mobile-heuristic-01-alert-uuid.png)

*Figura 6.30. Vista móvil de alertas que identifica al animal mediante un UUID y no muestra el arete.*

##### PROBLEMA #2: La lista no ayuda a priorizar alertas por gravedad

* **Severidad:** 2
* **Heurística violada:** Flexibilidad y eficiencia de uso; reconocimiento antes que recuerdo.
* **Tarea relacionada:** Tarea 2 — Atención de una alerta.
* **Descripción del problema:** El servicio devuelve las alertas de más reciente a más antigua. La aplicación móvil carga 20 por página y permite filtrar por estado, pero no por severidad ni por animal. La gravedad aparece en cada tarjeta, de modo que el usuario puede leerla, pero una alerta crítica más antigua puede quedar en una página posterior entre alertas menos urgentes. La tarea de elegir la alerta más urgente requiere inspeccionar y comparar la lista manualmente.
* **Recomendación:** Dar prioridad visible a las alertas pendientes críticas y permitir filtrar o agrupar por severidad. Mantener la fecha, el estado y la paginación visibles para conservar contexto.

![Vista móvil de los filtros de alertas disponibles](assets/images/implementation/mobile-heuristic-02-alert-filters.png)

*Figura 6.31. La vista expone un filtro por estado, sin un control visible para filtrar por severidad.*

##### PROBLEMA #3: No hay una ruta de recuperación para registros rechazados o en conflicto

* **Severidad:** 3.
* **Heurística violada:** Ayuda para reconocer, diagnosticar y recuperarse de errores; control y libertad del usuario.
* **Tarea relacionada:** Tarea 4 — Registro de campo sin conexión.
* **Descripción del problema:** La sincronización conserva los registros rechazados o en conflicto, pero la lista de pendientes solo presenta un mensaje de estado. El elemento no ofrece acciones para editar, corregir, descartar o volver a crear el registro. El aviso general indica que la sincronización no los modifica, por lo que el usuario puede comprender que existe un problema sin tener una forma de resolverlo desde la aplicación.
* **Recomendación:** Explicar el motivo en términos comprensibles y ofrecer una acción segura de corrección o resolución, conservando la trazabilidad de la operación original y evitando duplicados. Si el registro no puede corregirse, explicar cómo registrar una operación nueva.

![Vista móvil de un registro de campo en conflicto sin acción de resolución](assets/images/implementation/mobile-heuristic-03-field-conflict.png)

*Figura 6.32. Registro pendiente con conflicto y sin controles para corregirlo o resolverlo en esta vista.*

##### PROBLEMA #4: La preparación offline requiere precargar animales uno por uno

* **Severidad:** 2.
* **Heurística violada:** Flexibilidad y eficiencia de uso.
* **Tarea relacionada:** Tarea 4 — Registro de campo sin conexión.
* **Descripción del problema:** Para poder seleccionar un animal sin conexión, primero hay que localizarlo por su arete exacto cuando hay red; la aplicación guarda esa opción localmente. Si el animal no está en caché y el teléfono no tiene conectividad, la búsqueda depende del servicio y no puede completarse. El texto de ayuda informa esta condición, pero la preparación se realiza animal por animal y no se encontró un flujo para precargar un lote o todo el hato.
* **Recomendación:** Ofrecer una acción explícita para descargar los animales de un lote o hato antes de salir a campo, mostrar cuántos quedaron disponibles sin conexión y confirmar su vigencia.

![Vista móvil del formulario de campo que solicita un arete exacto](assets/images/implementation/mobile-heuristic-04-field-preload.png)

*Figura 6.33. Formulario de campo con búsqueda por arete exacto.*

##### PROBLEMA #5: Los flujos de acceso dependen de UUID difíciles de reconocer

* **Severidad:** 3.
* **Heurística violada:** Correspondencia con el mundo real; prevención de errores.
* **Tarea relacionada:** Solicitar acceso a un rancho; otorgar o revisar acceso de un veterinario.
* **Descripción del problema:** La concesión directa requiere ingresar manualmente el UUID de la cuenta veterinaria, y las tarjetas de historial muestran ese UUID cuando no hay un perfil legible disponible. Esto obliga al administrador a obtener y comparar identificadores fuera de la aplicación y deja margen para errores al elegir a la persona. El flujo de solicitud del veterinario usa un código de acceso del rancho, no el UUID del rancho.
* **Recomendación:** Permitir buscar al veterinario por correo o nombre, mostrar datos legibles para confirmar la persona elegida y conservar el UUID solo en una vista técnica o secundaria.

![Vista móvil de la concesión de acceso mediante identificador de cuenta](assets/images/implementation/mobile-heuristic-05-access-uuid.png)

*Figura 6.34. Formulario de concesión directa que solicita el identificador de cuenta del veterinario.*

##### PROBLEMA #6: La confirmación de revocación no identifica el acceso afectado

* **Severidad:** 2.
* **Heurística violada:** Prevención de errores; control y libertad del usuario.
* **Tarea relacionada:** Revocar el acceso de un veterinario.
* **Descripción del problema:** El botón “Revoke access” sí abre un diálogo de confirmación antes de enviar la operación, pero el texto del diálogo es genérico: no identifica el veterinario, el rancho, el alcance ni la fecha de expiración. El administrador no puede verificar desde esa confirmación cuál permiso se retirará.
* **Recomendación:** Mantener la confirmación existente y añadir el nombre o identificador legible del veterinario, rancho, alcance y fecha de expiración; comunicar el resultado y facilitar la restauración del acceso autorizado.

![Vista móvil del diálogo de confirmación al revocar un acceso](assets/images/implementation/mobile-heuristic-06-revoke-confirmation.png)

*Figura 6.35. Diálogo de confirmación presente en la app, pero sin detalles del permiso que se revocará.*

## 6.4. Video About-the-Product

Ver video del producto en SharePoint ([https://upcedupe-my.sharepoint.com/:v:/g/personal/u201817507_upc_edu_pe/IQBxp7IEcc1kQYr2_OdxZOmHAefMN2xH4C3_9ANZI5CHL5I?e=DFeH5G&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u201817507_upc_edu_pe/IQBxp7IEcc1kQYr2_OdxZOmHAefMN2xH4C3_9ANZI5CHL5I?e=DFeH5G&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D))
