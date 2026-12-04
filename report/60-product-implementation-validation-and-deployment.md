# Capítulo VI: Product Implementation, Validation & Deployment

Este capítulo registra la configuración del software y las evidencias de implementación, validación y despliegue de ICHU. El Sprint 1 entregó la Landing Page y la primera versión del frontend web; el Sprint 2 integró la API central, el Edge, los dispositivos embebidos y las aplicaciones web y móvil.

## 6.1. Software Configuration Management

### 6.1.1. Software Development Environment Configuration

Cada producto de ICHU tiene su propio repositorio en la organización `five-smart-farm-creators` y su README documenta cómo prepararlo y ejecutarlo. El equipo usa Git y GitHub para el control de versiones, GitHub Actions para validar cada pull request y Wokwi para simular los dispositivos.

| Producto (repositorio) | Lenguajes y frameworks | Herramientas y comandos principales |
|---|---|---|
| Landing Page (`ichu-website`) | HTML5, CSS3 y JavaScript, sin framework ni compilación | Servidor estático local, por ejemplo Live Server de VS Code. Las traducciones se cargan desde `locales/en.json` y `locales/es.json`. |
| Web Application (`ichu-web-app`) | Angular 22 con TypeScript 6 y Angular Material 22; mapas con Leaflet | Node.js 22 y npm: `npm start`, `npm run build`, `npm test` (Vitest) y `npm run typecheck`. |
| API central (`ichu-web-service`) | C# 14 con ASP.NET Core 10 y Entity Framework Core 10 sobre PostgreSQL 17 | .NET 10 SDK: `dotnet build`, `dotnet run` y `dotnet test` (pruebas unitarias, de integración HTTP y BDD con Gherkin). Swagger UI documenta el contrato OpenAPI. |
| Aplicación móvil (`ichu-mobile-app`) | Dart 3.12 con Flutter 3.44 para Android e iOS | Flutter SDK: `flutter pub get`, `flutter gen-l10n`, `flutter test` y `flutter run` con la configuración de Firebase y de la API pasada como `--dart-define-from-file`. |
| Edge API (`ichu-edge-service`) | Python 3.13 con Flask 3.1, Peewee 4.5, Pydantic 2 y SQLite | Entorno virtual de Python: `pip install -r requirements.txt`, `python app.py`, `flask --app app synchronize` y `python -m unittest discover -s tests`. |
| Aplicaciones embebidas (`ichu-cattle-band-embedded-app` y `ichu-alert-panel-embedded-app`) | C++ (Arduino) para ESP32-S3 y ESP32 con el Modest IoT Nano Framework 1.3.0 | arduino-cli con el core `esp32:esp32` 3.3.4; Wokwi web, Wokwi para VS Code y Wokwi CI; Cirkit Designer para el circuito. |
| Informe (`ichu-report`) | Markdown, PlantUML y Structurizr DSL | Cualquier editor de Markdown; los diagramas se generan desde las fuentes de `report/assets/diagram-sources`. |

Las claves de Firebase, Stripe y de los dispositivos se entregan como variables de entorno o archivos excluidos de Git; ningún repositorio las contiene.

### 6.1.2. Source Code Management

El código de cada producto y el informe se mantienen en repositorios Git separados, de modo que cada uno conserva su propio historial, sus versiones y sus revisiones.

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

Los ocho repositorios aplican el modelo GitFlow de Vincent Driessen, Conventional Commits y Semantic Versioning 2.0.0. Un flujo de GitHub Actions valida en cada pull request el nombre de la rama y el formato de cada mensaje de commit.

| Rama | Origen y destino | Uso |
|---|---|---|
| `main` | Recibe solo `release/*` y `hotfix/*` | Versiones publicadas; cada merge lleva un tag `vX.Y.Z` |
| `develop` | Recibe `feature/*`, `bugfix/*` y el back-merge de cada release | Integración del trabajo del sprint |
| `feature/<scope>` | Nace de `develop` y vuelve a `develop` por pull request | Una funcionalidad o un bloque del informe, con un nombre en inglés y kebab-case, por ejemplo `feature/stripe-checkout` |
| `bugfix/<scope>` | Nace de `develop` y vuelve a `develop` | Corrección de un defecto encontrado durante el sprint |
| `release/vX.Y.Z` | Nace de `develop` y se integra en `main` y `develop` | Preparación de una entrega: versión, CHANGELOG y tag |
| `hotfix/vX.Y.Z` | Nace de `main` y se integra en `main` y `develop` | Corrección urgente de una versión publicada |

Los mensajes de commit siguen la forma `type(scope): subject`, en inglés, en minúsculas, en modo imperativo y sin punto final; por ejemplo, `feat(subscription-plans): pay subscriptions with stripe checkout`. El cuerpo explica el porqué del cambio. Las versiones siguen `MAJOR.MINOR.PATCH`: cada entrega del curso publica un MINOR y la entrega final publica `v1.0.0` del software.

### 6.1.3. Source Code Style Guide & Conventions

Todo el código, los nombres y los comentarios están en inglés y usan los términos del Ubiquitous Language de la sección 2.5. Cada producto adopta la guía de estilo estándar de su lenguaje:

| Producto | Guía adoptada | Convenciones aplicadas |
|---|---|---|
| Landing Page | Google HTML/CSS Style Guide | HTML semántico, estilos compartidos en `assets/styles/style.css`, tokens de color como variables CSS para los temas claro y oscuro, etiquetas ARIA y textos alternativos, imágenes WebP con dimensiones declaradas. |
| Web Application | Angular Style Guide y Google TypeScript Style Guide | Una carpeta por bounded context con capas `domain`, `application`, `infrastructure` y `presentation`; componentes standalone; textos traducidos en inglés y español. |
| API central | Convenciones de codificación de C# y .NET | Una carpeta por bounded context con capas `Domain`, `Application`, `Infrastructure` e `Interfaces`; errores de negocio con `Result<T>`; rutas `api/v1/<plural-kebab-case>`; mensajes en archivos `.resx` en inglés y español. |
| Aplicación móvil | Effective Dart y `flutter_lints` | Una carpeta por bounded context con capas `domain`, `application`, `infrastructure` y `presentation`; textos en archivos ARB en inglés y español. |
| Edge API | PEP 8 | Un paquete por bounded context (`iam` y `monitoring`) con capas `domain`, `application`, `infrastructure`, `integration` e `interfaces`. |
| Aplicaciones embebidas | C++ Core Guidelines | Una clase por responsabilidad (dispositivo, sensor, cliente del Edge); configuración en `CollarConfig.h` y `PanelConfig.h`; claves en un archivo excluido de Git. |
| Pruebas de aceptación | Gherkin Conventions for Readable Specifications | Escenarios `Given`/`When`/`Then` en presente y en tercera persona, sin detalles de interfaz. |

Los comentarios y docstrings tienen una o dos líneas y explican el porqué de una decisión, no lo que hace el código.

### 6.1.4. Software Deployment Configuration

Cada producto tiene su propio destino de despliegue.

| Producto | Despliegue | Dirección o comando |
|---|---|---|
| Landing Page (`ichu-website`) | GitHub Pages, publicada desde la rama `main`. | [https://five-smart-farm-creators.github.io/ichu-website/](https://five-smart-farm-creators.github.io/ichu-website/) |
| Web Application (`ichu-web-app`) | Firebase Hosting. El script compila Angular en modo de producción, escribe `config.json` con la URL de la API y publica el resultado. | [https://ichu-smartfarm.web.app](https://ichu-smartfarm.web.app) · `scripts/deploy-hosting.ps1` |
| API central (`ichu-web-service`) | Render, con la imagen Docker construida desde `main` y el Blueprint `render.yaml`. Swagger UI en `/swagger`. | [https://ichu-web-service.onrender.com](https://ichu-web-service.onrender.com) |
| Edge API (`ichu-edge-service`) | Gateway local con variables de entorno y base de datos SQLite. El sincronizador corre como proceso aparte. | `python app.py` y `flask --app app synchronize` |
| Aplicaciones embebidas (`ichu-cattle-band-embedded-app` y `ichu-alert-panel-embedded-app`) | Firmware compilado con arduino-cli (core `esp32:esp32` 3.3.4) y cargado en la placa o ejecutado en Wokwi. | `arduino-cli compile --fqbn esp32:esp32:esp32s3` (collar) y `--fqbn esp32:esp32:esp32` (panel) |
| Aplicación móvil (`ichu-mobile-app`) | El flujo `Test builds` de GitHub Actions compila un APK de release para Android y un IPA sin firmar para iOS, ambos configurados contra la API de producción, y los publica como artefactos del flujo. | Flujo `.github/workflows/test-builds.yml` |

El diagrama de despliegue C4 de la arquitectura de producción se presenta en la Figura 4.6, en la sección 4.1.3.4.

## 6.2. Landing Page, Services & Applications Implementation

### 6.2.1. Sprint 1

El Capítulo III asigna ocho historias al Sprint 1, con un total estimado de 33 puntos: siete para la Landing Page y una para la primera versión del frontend web. Los recorridos de acceso, perfil y ficha del animal de US-58 usan datos de ejemplo; la autenticación, los permisos y la persistencia se integran en el Sprint 2.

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
      <td><em>Our focus is on</em> letting ranchers and veterinarians discover ICHU, compare its plans in English or Spanish and try a first version of the herd and clinical views.<br/><em>We believe it delivers</em> a clear idea of how ICHU watches over their cattle and what each plan costs to ranchers and veterinarians who are evaluating the solution.<br/><em>This will be confirmed when</em> visitors choose their segment on the landing page, compare the plans and send a demonstration request, and ranchers and veterinarians browse a sample herd and its clinical records in the web application.</td>
    </tr>
    <tr>
      <td>Sprint 1 Velocity</td>
      <td>33 Story Points planificados, primera estimación de la capacidad del equipo.</td>
    </tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>33 Story Points distribuidos en ocho historias del Sprint Backlog 1.</td>
    </tr>
  </tbody>
</table>

#### 6.2.1.2. Aspect Leaders and Collaborators

La siguiente distribución asigna a cada integrante un aspecto del proyecto. Las 21 tareas se registraron en Jira como planificación transversal del ciclo; en el Sprint 1 el equipo trabajó sobre las ocho historias de 6.2.1.3.

Consulta del conjunto de tareas en Jira: [https://tinyurl.com/2xs98v8n](https://tinyurl.com/2xs98v8n)

| Responsable | Tareas en Jira |
|---|---|
| Contreras Leon, Flor de María | SF-96 — Capítulo V, diseño UI/UX y Landing Page; SF-106 — Dashboard & Analytics, indicadores e informes. |
| Avalos Cordova, Diego Andres | SF-97 — Capítulo VI, frontend, pruebas y despliegue; SF-102 — Operations & Monitoring; SF-109 — Portable Edge Gateway; SF-112 — integración del frontend web/móvil con las APIs. |
| Arrieta Quispe, Alison Jimena | SF-98 — correcciones editoriales; SF-103 — Cattle Information; SF-107 — Identity & Access Management; SF-116 — trazabilidad entre Bounded Contexts, APIs, Jira e informe. |
| Sanchez Arenas, Manuel Angel | SF-99 — correcciones de requisitos y trazabilidad; SF-105 — Planning; SF-113 — contratos OpenAPI/Swagger; SF-114 — pruebas de integración entre frontend, API y Edge. |
| Awad Vargas, Giorgio Marzouk | SF-100 — correcciones de pruebas y despliegue; SF-108 — Subscription Plans; SF-115 — verificación de entornos y despliegues. |

Cada uno de los siete Bounded Contexts tiene un responsable; el Portable Edge Gateway y los prototipos IoT se registran como tareas transversales que se implementan desde el Sprint 2.

#### 6.2.1.3. Sprint Backlog 1

La tabla contiene las ocho historias seleccionadas del Product Backlog del Capítulo III, con el mismo orden y estimación.

![Sprint 1 en Jira](assets/images/collaboration/jira-sprint-1-board.png)

*Figura 6.1. Lista de las historias del sprint ICHU Sprint 1 en Jira, todas en estado Listo.*

URL del Sprint 1 en Jira: [https://tinyurl.com/5fwpp7sc](https://tinyurl.com/5fwpp7sc)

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

##### Tabla de control de estado del Sprint 1

La tabla de control de estado descompone cada historia del Sprint 1 en tareas por producto, con su estimación en horas, el responsable según los líderes de la sección 6.2.1.2 y la autoría de los commits de cada producto, y su estado. La estimación reparte dos horas por Story Point entre las tareas de cada historia.

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---:|---|---|
| US-32 | Conocer la propuesta de ICHU | US-32-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 3 | Contreras Leon, Flor de María | Done |
| US-32 | Conocer la propuesta de ICHU | US-32-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-33 | Acceder al destino correspondiente a mi segmento | US-33-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 2 | Contreras Leon, Flor de María | Done |
| US-33 | Acceder al destino correspondiente a mi segmento | US-33-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-35 | Comparar los planes y estimar el costo | US-35-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 5 | Contreras Leon, Flor de María | Done |
| US-35 | Comparar los planes y estimar el costo | US-35-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-36 | Consultar los términos y condiciones del servicio | US-36-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 2 | Contreras Leon, Flor de María | Done |
| US-36 | Consultar los términos y condiciones del servicio | US-36-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-59 | Solicitar una demostración desde la Landing Page | US-59-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 3 | Contreras Leon, Flor de María | Done |
| US-59 | Solicitar una demostración desde la Landing Page | US-59-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-37 | Consultar la experiencia en mi idioma | US-37-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 5 | Contreras Leon, Flor de María | Done |
| US-37 | Consultar la experiencia en mi idioma | US-37-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-38 | Acceder a la experiencia con tecnología de asistencia | US-38-T1 | Landing: sección, i18n y accesibilidad | Maquetar en la Landing Page el contenido de la historia en inglés y español, con navegación por teclado y textos alternativos. | 5 | Contreras Leon, Flor de María | Done |
| US-38 | Acceder a la experiencia con tecnología de asistencia | US-38-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-58 | Explorar la primera versión del frontend web | US-58-T1 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 8 | Avalos Cordova, Diego Andres | Done |
| US-58 | Explorar la primera versión del frontend web | US-58-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Avalos Cordova, Diego Andres | Done |

#### 6.2.1.4. Development Evidence for Sprint Review

Las capturas siguientes muestran la Landing Page en español e inglés, el tema oscuro y la vista en un viewport móvil. La tercera captura presenta la sección para ganaderos, que ilustra la ficha de un animal.

![Portada de ICHU en español en navegador de escritorio](assets/images/implementation/landing-page-es-desktop.png)

*Figura 6.2. Portada de la Landing Page en español vista en escritorio. Captura de navegador proporcionada por el equipo.*

![Sección de presentación de ICHU en inglés en navegador de escritorio](assets/images/implementation/landing-page-en-desktop.png)

*Figura 6.3. Sección «What is ICHU?» en inglés, abierta desde un archivo local en el navegador. Captura de navegador proporcionada por el equipo.*

![Sección para ganaderos con tema oscuro](assets/images/implementation/landing-page-en-dark-theme.png)

*Figura 6.4. Vista en inglés con tema oscuro y contenido dirigido a ganaderos. La ficha del animal es una ilustración de la Landing Page.*

![Portada de ICHU adaptada a una vista móvil](assets/images/implementation/landing-page-en-mobile.png)

*Figura 6.5. Portada en inglés en un viewport móvil emulado de 360 × 800 píxeles.*

El dashboard del frontend web, con indicadores de muestra, se presenta en la Figura 6.8.

#### 6.2.1.5. Testing Suite Evidence for Sprint Review

En el Sprint 1 se realizó una prueba manual de renderizado con Chrome DevTools en el preset **iPad Mini**, viewport de 768 × 1024 píxeles, al 75 % y sin limitación de red. Las pruebas automatizadas comienzan en el Sprint 2 (6.2.2.5).

| Caso | Resultado observado | Estado |
|---|---|---|
| Renderizado del preview en viewport iPad Mini (768 × 1024) | La portada carga en Chrome incógnito; la URL del preview se ve en la barra y el contenido se adapta al viewport emulado. | Aprobado, comprobación visual |
| Consola en la primera inspección | Se vio `[Violation] Permissions policy violation: unload is not allowed in this document.`, con fuente `content.d0f3cf01.js`. | Observado una vez; origen no confirmado |
| Consola en la repetición de incógnito | No aparecen errores ni advertencias en la consola de la captura. El mensaje anterior no se reproduce; esto sugiere que pudo provenir de una extensión o estado del navegador, pero no confirma su origen. | Aprobado en esta repetición |
| Idioma y tema | Las capturas de desarrollo muestran los estados español, inglés y tema oscuro. | Estados visuales capturados |

![Prueba manual preliminar en emulación de iPad Mini con la consola de DevTools abierta](assets/images/tests/landing-preview-ipad-mini-console.png)

*Figura 6.6. La página se renderiza en un viewport móvil emulado; DevTools muestra una violación de Permissions Policy procedente de `content.d0f3cf01.js`, cuyo origen debe confirmarse.*

![Repetición de la prueba en incógnito con viewport iPad Mini y consola limpia](assets/images/tests/landing-preview-ipad-mini-incognito.png)

*Figura 6.7. Repetición de la inspección en Chrome incógnito: la dirección del preview aparece en la barra, la portada se renderiza en el viewport iPad Mini y DevTools no muestra errores ni advertencias.*

#### 6.2.1.6. Execution Evidence for Sprint Review

Las Figuras 6.1 a 6.4 muestran la Landing Page en sus dos idiomas, en tema oscuro y en un viewport móvil. La Figura 6.8 muestra el dashboard del frontend web publicado en Vercel, que respondió con HTTP 200 en la fecha de la revisión.

#### 6.2.1.7. Services Documentation Evidence for Sprint Review

El incremento del Sprint 1 comprende interfaces frontend. La Landing Page es un sitio estático cuyo formulario prepara una solicitud de demostración y abre WhatsApp para enviarla. El frontend web publicado en Vercel presenta un dashboard y las vistas de gestión con datos de muestra. Los servicios web se documentan con OpenAPI desde el Sprint 2 (6.2.2.7).

| Interfaz o servicio | Documentación disponible | Alcance en el Sprint 1 |
|---|---|---|
| Landing Page | Páginas estáticas `index.html`, `media.html` y `como-funciona.html`; navegación, alternancia de idioma y tema, contenido informativo y formulario que abre WhatsApp. | Sitio estático sin servidor propio. |
| Frontend web de la plataforma | Dashboard con indicadores del hato y navegación a animales, ubicación, monitoreo, alertas e historial clínico. URL publicada: [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/) | Datos de muestra, sin API. |
| Backend y contratos de servicios | La API central y su contrato OpenAPI se implementan en el Sprint 2. | Fuera del alcance del Sprint 1. |

En el Sprint 1, el preview de la Landing Page se publicó en FPM Desk (https://smartfarm-ichu-preview.fpm.it.com/), servicio que ya no está disponible; la versión vigente está en [https://five-smart-farm-creators.github.io/ichu-website/](https://five-smart-farm-creators.github.io/ichu-website/). La aplicación frontend de Vercel está disponible en [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/). Las capturas de despliegue correspondientes se encuentran en las Figuras 6.1–6.4, 6.7 y 6.8.

#### 6.2.1.8. Software Deployment Evidence for Sprint Review

Esta evidencia corresponde al Sprint 1. Desde el Sprint 2, la Landing Page se publica en GitHub Pages y la aplicación web en Firebase Hosting (ver 6.1.4 y 6.2.2.8).

La aplicación web de ICHU tiene un despliegue de producción separado de la Landing Page alojada en el preview de FPM Desk. La consola de Vercel muestra el deployment como **Ready**, asociado a `main` y al commit `1d6994c` (`Merge pull request #10 from SmartFarm-8733/feature/app-integration`). El dominio de producción mostrado es [https://web-frontend-smart-farm.vercel.app/](https://web-frontend-smart-farm.vercel.app/); durante la verificación de este informe respondió con HTTP 200. La ruta de dashboard capturada en el navegador es [https://tinyurl.com/26dp62g7](https://tinyurl.com/26dp62g7) y también respondió con HTTP 200.

![Deployment de producción del frontend de ICHU en Vercel](assets/images/deployment/vercel-production-deployment.png)

*Figura 6.8. Panel de Vercel: deployment de producción en estado Ready, rama `main`, commit `1d6994c` y dominio `web-frontend-smart-farm.vercel.app`.*

![Dashboard del frontend de ICHU abierto desde Vercel](assets/images/deployment/vercel-dashboard-app.png)

*Figura 6.9. Dashboard del frontend cargado desde la URL de Vercel, con cifras de muestra.*

#### 6.2.1.9. Team Collaboration Insights during Sprint

El equipo coordinó el Sprint 1 mediante cambios versionados en el repositorio del informe, el despliegue del frontend y la distribución de tareas en Jira. Avalos Cordova, Diego Andres (`diegodev-22`) registró el diseño de la Landing Page y los flujos de la aplicación; Contreras Leon, Flor de María (`FlorDeMa`) incorporó el diseño de los dispositivos IoT y el avance de la documentación. El historial se consulta en [https://tinyurl.com/2d28emyf](https://tinyurl.com/2d28emyf). La integración del frontend a `main` se realizó con el Pull Request #10 de `feature/app-integration`.

| Evidencia | Aporte a la coordinación |
|---|---|
| Historial Git del informe | Cambios de Diego en wireframes, flujos y visuales de la Landing Page; cambios de Flor en el diseño IoT y en la documentación de los capítulos V y VI. |
| Deployment Vercel | Pull Request #10 de `feature/app-integration` integrado en `main`, commit `1d6994c`. |
| Distribución de tareas en Jira | Reparto de 21 tareas entre los cinco integrantes, con un responsable por aspecto. |

### 6.2.2. Sprint 2

#### 6.2.2.1. Sprint Planning 2

El Sprint 2 tiene como objetivo integrar los recorridos del frontend con los servicios de cuenta, acceso, gestión del hato y suscripción, y habilitar el flujo de telemetría y alertas entre el collar, el Portable Edge Gateway, la API central y las aplicaciones. El equipo confirmó como alcance de esta iteración las **32 historias** agrupadas para Sprint 2 en el Product Backlog del Capítulo III, con una estimación total de **174 Story Points**.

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
      <td>El Sprint 1 entregó la Landing Page bilingüe y el frontend web con datos de ejemplo, ambos publicados (6.2.1). Para el Sprint 2 quedaron pendientes la autenticación, la persistencia y la integración con los servicios.</td>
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
      <td><em>Our focus is on</em> letting a rancher register the herd, put a collar on each animal and follow its readings and alerts on the web and on the phone, share that information with an authorized veterinarian, and subscribe to a plan online.<br/><em>We believe it delivers</em> early detection of health problems in each animal, even while the ranch is offline, to ranchers and the veterinarians they authorize.<br/><em>This will be confirmed when</em> a rancher follows on the phone and the web the readings and alerts of an animal wearing a collar, the panel on the ranch warns of a critical alert while the ranch has no Internet, the authorized veterinarian sees the same alert, and a new customer activates a plan after paying online.</td>
    </tr>
    <tr>
      <td>Sprint 2 Velocity</td>
      <td>174 Story Points planificados. La velocidad observada se calcula en el Sprint Planning 3 con las historias aceptadas en la Sprint Review 2.</td>
    </tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>174 Story Points estimados, distribuidos en las 32 historias seleccionadas del Sprint Backlog 2.</td>
    </tr>
  </tbody>
</table>

La selección debe respetar las dependencias del Capítulo III: registro, acceso y permisos antes de consumir datos del hato; solicitud y confirmación de suscripción antes de habilitar capacidades del plan; asignaciones y configuración antes de evaluar telemetría; persistencia y confirmación antes de retirar registros pendientes. El collar se comunica con el Edge por Wi-Fi local.

El periodo de la iteración, la distribución de líderes y colaboradores por entregable y el alcance de 32 historias están confirmados.

Fuente: [Product Backlog del Capítulo III](30-requirements-specification.md#33-product-backlog) y [evidencias del Sprint 1](#621-sprint-1).

#### 6.2.2.2. Aspect Leaders and Collaborators

Para el Sprint 2, el equipo confirmó la siguiente distribución de líderes y colaboradores por entregable. Cada líder coordina el trabajo de su aspecto con el apoyo de los colaboradores indicados.

| Aspecto | Líder | Colaboradores |
|---|---|---|
| Mobile Application | Avalos Cordova, Diego Andres | Arrieta Quispe, Alison Jimena; Sanchez Arenas, Manuel Angel; Awad Vargas, Giorgio Marzouk |
| Project Report | Sanchez Arenas, Manuel Angel | Arrieta Quispe, Alison Jimena; Awad Vargas, Giorgio Marzouk |
| Website | Awad Vargas, Giorgio Marzouk | Arrieta Quispe, Alison Jimena; Sanchez Arenas, Manuel Angel |

El Sprint 1 asignaba responsables por tareas y áreas técnicas; esta distribución organiza la colaboración del Sprint 2 por entregable.

#### 6.2.2.3. Sprint Backlog 2

La tabla reúne las 32 historias seleccionadas y confirmadas para Sprint 2 a partir del Product Backlog del Capítulo III, conservando sus identificadores, títulos, orden de prioridad y estimaciones. Los resultados esperados resumen el alcance; la aceptación debe comprobar todos los criterios de cada historia en 3.1. El reparto de líderes y colaboradores por entregable está confirmado en 6.2.2.2.

![Sprint 2 en Jira](assets/images/collaboration/jira-sprint-2-board.png)

*Figura 6.10. Lista de las 32 historias del sprint ICHU Sprint 2 en Jira, con su responsable y estado.*

URL del Sprint 2 en Jira: [https://tinyurl.com/yfbhbt85](https://tinyurl.com/yfbhbt85)

| Prioridad | Historia | Resultado esperado | Puntos | Sprint asignado |
|---:|---|---|---:|---|
| 9 | US-01 — Registrar una cuenta de unidad productiva | Crear la cuenta pendiente de verificación y vincular al administrador propietario; rechazar correos duplicados. | 3 | Sprint 2 |
| 10 | US-02 — Acceder a la plataforma | Iniciar sesión con rol y alcance autorizados y aplicar el bloqueo temporal ante intentos fallidos. | 3 | Sprint 2 |
| 11 | US-03 — Completar el perfil profesional | Conservar especialidad, colegiatura y experiencia, con validación de duplicidad de colegiatura. | 3 | Sprint 2 |
| 12 | US-04 — Autorizar a un médico veterinario sobre el hato | Registrar el alcance y la vigencia de la autorización y rechazar consultas tras su vencimiento. | 5 | Sprint 2 |
| 13 | US-06 — Registrar un animal en el hato | Incorporar el animal activo con identificador único y datos productivos, sin duplicar el arete dentro de la unidad. | 5 | Sprint 2 |
| 14 | US-07 — Consultar la ficha de un animal | Consultar identificación, etapa, estado y collar del animal autorizado; indicar cuando no existe dispositivo asociado. | 3 | Sprint 2 |
| 15 | TS-10 — Solicitar y consultar suscripciones desde la aplicación web | Exponer catálogo, estimación y solicitud persistida e idempotente; mantener la solicitud pendiente hasta que se confirme su pago (TS-20). | 8 | Sprint 2 |
| 16 | TS-20 — Pagar una suscripción mediante el proveedor de pagos | Crear la sesión de Stripe Checkout en soles y activar la suscripción cuando un webhook firmado confirma el pago. | 5 | Sprint 2 |
| 17 | US-34 — Iniciar la contratación de un plan | Conservar el plan elegido durante el acceso y registrar la solicitud con estimación y términos vigentes, sin afirmar un cobro ni una activación. | 5 | Sprint 2 |
| 18 | US-10 — Asignar un collar inteligente a un animal | Registrar la asignación y su vigencia para atribuir lecturas, respetando el límite de collares del plan. | 3 | Sprint 2 |
| 19 | US-15 — Definir las zonas de pastoreo permitidas | Guardar la zona y el lote al que aplica, rechazando polígonos abiertos o con lados cruzados. | 5 | Sprint 2 |
| 20 | TS-15 — Actualizar la configuración local del nodo de borde portátil | Obtener y conservar revisiones de reglas y asignaciones para la evaluación local; completar los permisos locales de duración acotada requeridos. | 5 | Sprint 2 |
| 21 | TS-01 — Capturar biometría y ubicación en el collar | Generar lecturas identificables con tiempo de captura, unidades y validez por campo y transmitirlas al Edge por Wi-Fi local sin depender de Internet. | 8 | Sprint 2 |
| 22 | TS-04 — Recibir telemetría del collar en el nodo de borde portátil | Validar y persistir lecturas localmente antes de confirmarlas, reconociendo reintentos idénticos y rechazando conflictos. | 8 | Sprint 2 |
| 23 | TS-03 — Conservar las lecturas no transmitidas en el collar | Mantener la cola y los identificadores durante reintentos, persistirla en LittleFS y descartar la lectura más antigua cuando está llena. | 5 | Sprint 2 |
| 24 | TS-05 — Evaluar umbrales y generar alertas en el nodo de borde portátil | Evaluar lecturas y geocercas con configuración vigente, conservar la identidad de las alertas y marcar datos insuficientes como no concluyentes. | 8 | Sprint 2 |
| 25 | TS-21 — Mostrar el estado de las alertas en el panel local | Consultar las alertas activas del Edge cada 3 s y avisar con LEDs, zumbador y pantalla LCD; mostrar la falta de conexión. | 5 | Sprint 2 |
| 26 | TS-07 — Validar y persistir los registros sincronizados del nodo de borde | Validar los registros en la API central y conservar identidad y atribución temporal, con resultados individuales sin duplicados ni sustituciones por conflicto. | 8 | Sprint 2 |
| 27 | TS-06 — Sincronizar el nodo de borde portátil con la API central | Enviar los registros pendientes y confirmar cada resultado; conservar fallos y conflictos para reintento o revisión sin detener la operación local. | 8 | Sprint 2 |
| 28 | TS-08 — Consultar telemetría autorizada desde la aplicación web | Entregar lecturas autorizadas por periodo con unidades, validez y tiempos de captura y recepción, sin inventar mediciones ausentes. | 5 | Sprint 2 |
| 29 | TS-17 — Consultar telemetría local desde la aplicación móvil | Consultar lecturas por la API local del Edge con permisos vigentes y distinguir datos actuales, antiguos o descargados. | 5 | Sprint 2 |
| 30 | US-13 — Consultar la telemetría reciente de un animal | Presentar valores, origen, antigüedad y estado de sincronización; indicar mediciones inválidas o ausentes y la última ubicación conocida. | 3 | Sprint 2 |
| 31 | TS-16 — Consultar y atender alertas locales desde la aplicación móvil | Consultar y atender alertas sin Internet mediante el Edge, con autoría, persistencia, idempotencia y control de versiones y permisos. | 5 | Sprint 2 |
| 32 | TS-09 — Consultar y atender alertas en la nube desde la aplicación móvil | Consultar alertas autorizadas y registrar su atención en la API central sin duplicar operaciones ni sobrescribir versiones vigentes. | 8 | Sprint 2 |
| 33 | TS-11 — Solicitar notificaciones externas desde el servicio central de ICHU | Solicitar y seguir notificaciones con clave estable y reintentos, diferenciando aceptación del proveedor y entrega al destinatario. | 5 | Sprint 2 |
| 34 | US-16 — Recibir una alerta por anomalía de salud | Generar alertas locales sustentadas en lecturas y umbrales válidos, relacionar eventos repetidos y conservar identidad al sincronizar. | 8 | Sprint 2 |
| 35 | US-19 — Atender una alerta | Conservar hallazgo, acción, autor y hora de atención en Edge o nube, con sincronización pendiente y resolución explícita de conflictos. | 3 | Sprint 2 |
| 36 | US-17 — Recibir una alerta por salida del área permitida | Registrar salida y retorno respecto a la geocerca con ubicación, hora y duración; descartar conclusiones cuando la precisión es insuficiente. | 5 | Sprint 2 |
| 37 | US-20 — Localizar un animal extraviado | Consultar la última ubicación registrada, su hora y la distancia al operario, indicando cuando no hay posición disponible. | 5 | Sprint 2 |
| 38 | TS-18 — Sincronizar los registros sin conexión de la aplicación móvil | Descargar fichas autorizadas y sincronizar eventos persistidos con resultados individuales, sin duplicados y conservando rechazos y conflictos. | 8 | Sprint 2 |
| 39 | US-21 — Registrar un evento de salud durante la faena | Conservar animal, tipo de evento, observación, fecha, autor y estado de sincronización, validando los datos obligatorios. | 3 | Sprint 2 |
| 40 | US-22 — Operar sin cobertura y sincronizar al recuperarla | Consultar fichas descargadas y conservar eventos sin Internet con permisos vigentes; sincronizar al recuperar conectividad sin perder conflictos. | 8 | Sprint 2 |
|  | **Total planificado** | **32 historias confirmadas.** | **174** |  |

El alcance no incorpora las historias del Sprint 3 ni del roadmap.

Fuente: [Product Backlog](30-requirements-specification.md#33-product-backlog) y [criterios de aceptación](30-requirements-specification.md#31-épicas-e-historias-de-usuario) del Capítulo III.

##### Tabla de control de estado del Sprint 2

La tabla de control de estado descompone cada historia del Sprint 2 en tareas por producto, con su estimación en horas, el responsable según los líderes de la sección 6.2.2.2 y la autoría de los commits de cada producto, y su estado. La estimación reparte dos horas por Story Point entre las tareas de cada historia.

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---:|---|---|
| US-01 | Registrar una cuenta de unidad productiva | US-01-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-01 | Registrar una cuenta de unidad productiva | US-01-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-01 | Registrar una cuenta de unidad productiva | US-01-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-02 | Acceder a la plataforma | US-02-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 3 | Arrieta Quispe, Alison Jimena | Done |
| US-02 | Acceder a la plataforma | US-02-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 1 | Contreras Leon, Flor de María | Done |
| US-02 | Acceder a la plataforma | US-02-T3 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 1 | Avalos Cordova, Diego Andres | Done |
| US-02 | Acceder a la plataforma | US-02-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 1 | Arrieta Quispe, Alison Jimena | Done |
| US-03 | Completar el perfil profesional | US-03-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-03 | Completar el perfil profesional | US-03-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-03 | Completar el perfil profesional | US-03-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-04 | Autorizar a un médico veterinario sobre el hato | US-04-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Arrieta Quispe, Alison Jimena | Done |
| US-04 | Autorizar a un médico veterinario sobre el hato | US-04-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-04 | Autorizar a un médico veterinario sobre el hato | US-04-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Arrieta Quispe, Alison Jimena | Done |
| US-06 | Registrar un animal en el hato | US-06-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Arrieta Quispe, Alison Jimena | Done |
| US-06 | Registrar un animal en el hato | US-06-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-06 | Registrar un animal en el hato | US-06-T3 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 2 | Avalos Cordova, Diego Andres | Done |
| US-06 | Registrar un animal en el hato | US-06-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-07 | Consultar la ficha de un animal | US-07-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 3 | Arrieta Quispe, Alison Jimena | Done |
| US-07 | Consultar la ficha de un animal | US-07-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 1 | Contreras Leon, Flor de María | Done |
| US-07 | Consultar la ficha de un animal | US-07-T3 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 1 | Avalos Cordova, Diego Andres | Done |
| US-07 | Consultar la ficha de un animal | US-07-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 1 | Arrieta Quispe, Alison Jimena | Done |
| TS-10 | Solicitar y consultar suscripciones desde la aplicación web | TS-10-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 6 | Awad Vargas, Giorgio Marzouk | Done |
| TS-10 | Solicitar y consultar suscripciones desde la aplicación web | TS-10-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 5 | Contreras Leon, Flor de María | Done |
| TS-10 | Solicitar y consultar suscripciones desde la aplicación web | TS-10-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Awad Vargas, Giorgio Marzouk | Done |
| TS-20 | Pagar una suscripción mediante el proveedor de pagos | TS-20-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Awad Vargas, Giorgio Marzouk | Done |
| TS-20 | Pagar una suscripción mediante el proveedor de pagos | TS-20-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| TS-20 | Pagar una suscripción mediante el proveedor de pagos | TS-20-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Awad Vargas, Giorgio Marzouk | Done |
| US-34 | Iniciar la contratación de un plan | US-34-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Awad Vargas, Giorgio Marzouk | Done |
| US-34 | Iniciar la contratación de un plan | US-34-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-34 | Iniciar la contratación de un plan | US-34-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Awad Vargas, Giorgio Marzouk | Done |
| US-10 | Asignar un collar inteligente a un animal | US-10-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-10 | Asignar un collar inteligente a un animal | US-10-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-10 | Asignar un collar inteligente a un animal | US-10-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Arrieta Quispe, Alison Jimena | Done |
| US-15 | Definir las zonas de pastoreo permitidas | US-15-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-15 | Definir las zonas de pastoreo permitidas | US-15-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-15 | Definir las zonas de pastoreo permitidas | US-15-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| TS-15 | Actualizar la configuración local del nodo de borde portátil | TS-15-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 5 | Contreras Leon, Flor de María | Done |
| TS-15 | Actualizar la configuración local del nodo de borde portátil | TS-15-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| TS-01 | Capturar biometría y ubicación en el collar | TS-01-T1 | Collar: firmware | Implementar en el firmware del collar (ESP32) el comportamiento de la historia y su escenario de simulación en Wokwi. | 8 | Contreras Leon, Flor de María | Done |
| TS-01 | Capturar biometría y ubicación en el collar | TS-01-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Contreras Leon, Flor de María | Done |
| TS-04 | Recibir telemetría del collar en el nodo de borde portátil | TS-04-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 8 | Contreras Leon, Flor de María | Done |
| TS-04 | Recibir telemetría del collar en el nodo de borde portátil | TS-04-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Contreras Leon, Flor de María | Done |
| TS-03 | Conservar las lecturas no transmitidas en el collar | TS-03-T1 | Collar: firmware | Implementar en el firmware del collar (ESP32) el comportamiento de la historia y su escenario de simulación en Wokwi. | 5 | Contreras Leon, Flor de María | Done |
| TS-03 | Conservar las lecturas no transmitidas en el collar | TS-03-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| TS-05 | Evaluar umbrales y generar alertas en el nodo de borde portátil | TS-05-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 8 | Contreras Leon, Flor de María | Done |
| TS-05 | Evaluar umbrales y generar alertas en el nodo de borde portátil | TS-05-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Contreras Leon, Flor de María | Done |
| TS-21 | Mostrar el estado de las alertas en el panel local | TS-21-T1 | Panel: firmware | Implementar en el firmware del panel de alertas el comportamiento de la historia y su escenario de simulación en Wokwi. | 5 | Contreras Leon, Flor de María | Done |
| TS-21 | Mostrar el estado de las alertas en el panel local | TS-21-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| TS-07 | Validar y persistir los registros sincronizados del nodo de borde | TS-07-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 8 | Contreras Leon, Flor de María | Done |
| TS-07 | Validar y persistir los registros sincronizados del nodo de borde | TS-07-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Contreras Leon, Flor de María | Done |
| TS-06 | Sincronizar el nodo de borde portátil con la API central | TS-06-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 8 | Contreras Leon, Flor de María | Done |
| TS-06 | Sincronizar el nodo de borde portátil con la API central | TS-06-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Contreras Leon, Flor de María | Done |
| TS-08 | Consultar telemetría autorizada desde la aplicación web | TS-08-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| TS-08 | Consultar telemetría autorizada desde la aplicación web | TS-08-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| TS-08 | Consultar telemetría autorizada desde la aplicación web | TS-08-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| TS-17 | Consultar telemetría local desde la aplicación móvil | TS-17-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 4 | Contreras Leon, Flor de María | In-Process |
| TS-17 | Consultar telemetría local desde la aplicación móvil | TS-17-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 3 | Avalos Cordova, Diego Andres | In-Process |
| TS-17 | Consultar telemetría local desde la aplicación móvil | TS-17-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | In-Process |
| US-13 | Consultar la telemetría reciente de un animal | US-13-T1 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-13 | Consultar la telemetría reciente de un animal | US-13-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 2 | Avalos Cordova, Diego Andres | Done |
| US-13 | Consultar la telemetría reciente de un animal | US-13-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| TS-16 | Consultar y atender alertas locales desde la aplicación móvil | TS-16-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 4 | Contreras Leon, Flor de María | In-Process |
| TS-16 | Consultar y atender alertas locales desde la aplicación móvil | TS-16-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 3 | Sanchez Arenas, Manuel Angel | In-Process |
| TS-16 | Consultar y atender alertas locales desde la aplicación móvil | TS-16-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | In-Process |
| TS-09 | Consultar y atender alertas en la nube desde la aplicación móvil | TS-09-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 6 | Contreras Leon, Flor de María | Done |
| TS-09 | Consultar y atender alertas en la nube desde la aplicación móvil | TS-09-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 5 | Sanchez Arenas, Manuel Angel | Done |
| TS-09 | Consultar y atender alertas en la nube desde la aplicación móvil | TS-09-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| TS-11 | Solicitar notificaciones externas desde el servicio central de ICHU | TS-11-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 5 | Contreras Leon, Flor de María | In-Process |
| TS-11 | Solicitar notificaciones externas desde el servicio central de ICHU | TS-11-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | In-Process |
| US-16 | Recibir una alerta por anomalía de salud | US-16-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 4 | Contreras Leon, Flor de María | Done |
| US-16 | Recibir una alerta por anomalía de salud | US-16-T2 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-16 | Recibir una alerta por anomalía de salud | US-16-T3 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 4 | Contreras Leon, Flor de María | Done |
| US-16 | Recibir una alerta por anomalía de salud | US-16-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 4 | Contreras Leon, Flor de María | Done |
| US-19 | Atender una alerta | US-19-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-19 | Atender una alerta | US-19-T2 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 1 | Contreras Leon, Flor de María | Done |
| US-19 | Atender una alerta | US-19-T3 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 1 | Contreras Leon, Flor de María | Done |
| US-19 | Atender una alerta | US-19-T4 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 1 | Avalos Cordova, Diego Andres | Done |
| US-19 | Atender una alerta | US-19-T5 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 1 | Contreras Leon, Flor de María | Done |
| US-17 | Recibir una alerta por salida del área permitida | US-17-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 4 | Contreras Leon, Flor de María | Done |
| US-17 | Recibir una alerta por salida del área permitida | US-17-T2 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-17 | Recibir una alerta por salida del área permitida | US-17-T3 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-17 | Recibir una alerta por salida del área permitida | US-17-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-20 | Localizar un animal extraviado | US-20-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-20 | Localizar un animal extraviado | US-20-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 3 | Avalos Cordova, Diego Andres | Done |
| US-20 | Localizar un animal extraviado | US-20-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| TS-18 | Sincronizar los registros sin conexión de la aplicación móvil | TS-18-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 6 | Contreras Leon, Flor de María | Done |
| TS-18 | Sincronizar los registros sin conexión de la aplicación móvil | TS-18-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 5 | Avalos Cordova, Diego Andres | Done |
| TS-18 | Sincronizar los registros sin conexión de la aplicación móvil | TS-18-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-21 | Registrar un evento de salud durante la faena | US-21-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-21 | Registrar un evento de salud durante la faena | US-21-T2 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 2 | Avalos Cordova, Diego Andres | Done |
| US-21 | Registrar un evento de salud durante la faena | US-21-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-22 | Operar sin cobertura y sincronizar al recuperarla | US-22-T1 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 8 | Avalos Cordova, Diego Andres | Done |
| US-22 | Operar sin cobertura y sincronizar al recuperarla | US-22-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Avalos Cordova, Diego Andres | Done |

#### 6.2.2.4. Development Evidence for Sprint Review

La tabla reúne los commits de mayor impacto a nivel técnico:

- 40 commits de `ichu-web-service`
- 40 commits de `ichu-web-app`
- 40 commits de `ichu-mobile-app`
- 40 commits de `ichu-website`
- 40 commits de `ichu-edge-service`
- 21 commits de `ichu-cattle-band-embedded-app`
- 9 commits de `ichu-alert-panel-embedded-app`

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| ichu-web-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/7052e84](https://github.com/five-smart-farm-creators/ichu-web-service/commit/7052e84) | feat(monitoring): add methane alerts and critical threshold levels | — | 2026-11-14 |
| ichu-web-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ae5aa6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ae5aa6) | feat(monitoring): record heart rate and methane index readings | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/edd29fa](https://github.com/five-smart-farm-creators/ichu-web-service/commit/edd29fa) | feat: change water monitoring endpoints | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/bc3adcc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/bc3adcc) | feat: change water monitoring query service | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f94a225](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f94a225) | feat: change iot water monitoring facade | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/7964a99](https://github.com/five-smart-farm-creators/ichu-web-service/commit/7964a99) | feat: change water reading repository implementation | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8201f2b](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8201f2b) | feat: change water reading database mapping | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccbabcb](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccbabcb) | feat: change water reading request validation | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/53660b3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/53660b3) | feat: change water reading domain validation | — | 2026-11-14 |
| ichu-web-service | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/506b1c1](https://github.com/five-smart-farm-creators/ichu-web-service/commit/506b1c1) | feat(subscription-plans): expose plan catalog, quotes and subscriptions | — | 2026-11-07 |
| ichu-web-service | `feature/stripe-checkout` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/63000ce](https://github.com/five-smart-farm-creators/ichu-web-service/commit/63000ce) | feat(subscription-plans): pay subscriptions with stripe checkout | A ranch manager opens a Stripe Checkout session for a pending subscription, charged in PEN by card, and a signature-verified Stripe webhook activates the subscription once the payment completes. Stripe stays behind the payment gateway port. | 2026-11-10 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/079380c](https://github.com/five-smart-farm-creators/ichu-web-service/commit/079380c) | feat: add subscription plan quotes endpoint | — | 2026-11-12 |
| ichu-web-service | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3fe5a39](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3fe5a39) | feat(iam): add persistence and Firebase identity adapters | — | 2026-11-05 |
| ichu-web-service | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/6745002](https://github.com/five-smart-farm-creators/ichu-web-service/commit/6745002) | feat(iam): expose REST resources and register module services | — | 2026-11-05 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4da544b](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4da544b) | feat: add veterinary access request endpoints | — | 2026-11-12 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/658a010](https://github.com/five-smart-farm-creators/ichu-web-service/commit/658a010) | feat(iam): find a ranch by its access code | A veterinarian enters the code that the manager shares to find the ranch before requesting advisory access (US-39). Only veterinarians may search, and an unknown or malformed code gets the same 404 so codes cannot be probed by format. | 2026-11-11 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/600d67d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/600d67d) | feat(iam): issue a unique access code for each ranch | A veterinarian cannot know a ranch identifier, so each ranch now carries an 8-character code from an unambiguous alphabet that its manager can share. Registration draws the code through a domain port and checks it for uniqueness; the migration backfills existing ranches… | 2026-11-11 |
| ichu-web-service | `feature/cattle-information` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2b74959](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2b74959) | feat(cattle-information): add services API and persistence | — | 2026-11-05 |
| ichu-web-service | `feature/cattle-information` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2a5d518](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2a5d518) | feat(cattle-information): model cattle lifecycle and lot membership | — | 2026-11-05 |
| ichu-web-service | `feature/cattle-iot-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/9552620](https://github.com/five-smart-farm-creators/ichu-web-service/commit/9552620) | feat(iot-assets): connect cattle, collar limits and collar release | Collar limits come from the subscription plan; deactivating an animal now frees its collar. | 2026-11-07 |
| ichu-web-service | `feature/edge-gateway-registry` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d451ff9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d451ff9) | feat(iot-assets): add edge gateway registry with one-time keys | — | 2026-11-08 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2313f54](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2313f54) | feat: add validated partial cattle update resource | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/bbf3545](https://github.com/five-smart-farm-creators/ichu-web-service/commit/bbf3545) | feat: support atomic partial cattle updates | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/0c7342e](https://github.com/five-smart-farm-creators/ichu-web-service/commit/0c7342e) | feat: expose cattle patch endpoint by unique identifier | — | 2026-11-13 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8251d9c](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8251d9c) | feat(cattle-information): expose animal placements to trusted code | An Edge Gateway is not a user, so the gateway query needs each active animal's lot and life stage without the ranch access check; the caller authorizes the gateway itself. | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c67f662](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c67f662) | feat(iot-assets): list open collar assignments for trusted callers | — | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9) | feat(operations-monitoring): publish collar assignments to edge gateways | The edge evaluated no rule for a collar it did not know, and only the development seed told it which lot and life stage each collar serves. | 2026-11-12 |
| ichu-web-service | `feature/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4b5f8c7](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4b5f8c7) | feat: base controller and planning controllers (activities, calendar, campaigns and periods) added | — | 2026-11-06 |
| ichu-web-service | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a24522](https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a24522) | feat(planning): plan lot nutrition with ration changes | Covers US-46: a new plan closes the lot's open plan the day before it starts, so the ration change date is kept; overlaps return 409 and the check runs in a serializable transaction. | 2026-11-12 |
| ichu-web-service | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c4c884d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c4c884d) | feat(operations-monitoring): record reproductive events and history | Covers US-45 and confirms US-18: natural mating, pregnancy diagnosis, abortion and observed heat join insemination and calving, only for females. The history derives conception services, days open and services per pregnancy, counting rechecks once and closing a gestation on… | 2026-11-12 |
| ichu-web-service | `feature/analytics-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4addf07](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4addf07) | feat: expose herd and ranch monitoring reads for analytics | — | 2026-11-08 |
| ichu-web-service | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d1018e6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d1018e6) | feat(dashboard-analytics): expose analytics REST endpoints | — | 2026-11-06 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/bbb0d8d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/bbb0d8d) | feat(monitoring): authorize ranch operations through the IAM context facade | — | 2026-11-06 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d90693d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d90693d) | feat(monitoring): add EF Core repositories and entity configurations | — | 2026-11-05 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4dd2bcb](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4dd2bcb) | feat(monitoring): add command services | — | 2026-11-05 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3b15a51](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3b15a51) | feat(monitoring): add query services | — | 2026-11-05 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/be74bfd](https://github.com/five-smart-farm-creators/ichu-web-service/commit/be74bfd) | feat(monitoring): add REST controllers and service registration | — | 2026-11-05 |
| ichu-web-service | `feature/cattle-iot-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/86a95ee](https://github.com/five-smart-farm-creators/ichu-web-service/commit/86a95ee) | feat: add cattle and iot schemas and register both modules | — | 2026-11-07 |
| ichu-web-service | `feature/shared-kernel` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/885a8d6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/885a8d6) | feat(shared): add the application database context with audit timestamps | — | 2026-11-06 |
| ichu-web-service | `feature/api-integration-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/de4aca4](https://github.com/five-smart-farm-creators/ichu-web-service/commit/de4aca4) | ci: run unit and integration tests against postgresql | — | 2026-11-09 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9997c3f](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9997c3f) | feat(operations-monitoring): add methane alerts and two-level ranges | The backend now keeps one Warning and one Critical range per stage and metric and raises methane alerts. The thresholds screen edits both levels, checks that Critical contains Warning, and the charts measure against the Warning range. | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/79da639](https://github.com/five-smart-farm-creators/ichu-web-app/commit/79da639) | feat(operations-monitoring): show heart rate and methane index readings | — | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/163d7c3](https://github.com/five-smart-farm-creators/ichu-web-app/commit/163d7c3) | revert(iot-assets): drop the water trough status and history | Flor decided to focus on the collar and the alert display, so this reverts 3a3cc2b. | 2026-11-14 |
| ichu-web-app | `feature/hide-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7997479](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7997479) | feat(iot-assets): hide water troughs and water controllers from the web | ICHU now focuses on the collar and the alert display; the API types still parse water controllers so other device families do not break the inventory. | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fac6e7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fac6e7) | fix(planning): call the lot, activity and campaign routes now served | — | 2026-11-14 |
| ichu-web-app | `feature/visual-redesign` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc](https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc) | feat(dashboard): read recent alerts, collars and lot temperature | — | 2026-11-13 |
| ichu-web-app | `bugfix/register-head-count-min` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f80be83](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f80be83) | fix(iam): drop the head-count min attribute that blocked vets | Angular turns min="1" on the input into a validator that stays on the control after the field is hidden, so the veterinarian form stayed invalid even without the class validator. The spec now renders the page, and fails with the attribute back. | 2026-11-12 |
| ichu-web-app | `bugfix/hosting-html-cache` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7f5e4d7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7f5e4d7) | fix(iam): let veterinarians register without ranch details | The head count kept a min(1) validator although its field is hidden for veterinarians, so the form stayed invalid with no visible error and Review account did nothing. | 2026-11-12 |
| ichu-web-app | `bugfix/hosting-html-cache` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/52789bd](https://github.com/five-smart-farm-creators/ichu-web-app/commit/52789bd) | fix(shared): revalidate the page served for every route | Only /index.html was marked no-cache, while routes such as /register are rewritten to it and kept the default one-hour cache, so visitors kept the previous release. | 2026-11-12 |
| ichu-web-app | `bugfix/leaflet-production-import` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/138f508](https://github.com/five-smart-farm-creators/ichu-web-app/commit/138f508) | fix(shared): wait for a sleeping api to start | Render's free tier sleeps and needs about a minute to wake: the app pings it on load, waits up to 60 s per request and explains the delay instead of failing sign-up after 15 s. | 2026-11-12 |
| ichu-web-app | `bugfix/leaflet-production-import` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/225f0b7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/225f0b7) | fix(shared): unwrap leaflet from its production module | The production bundle exposes the UMD library only as default, so the map never initialized once deployed; the test stub now mirrors that shape. | 2026-11-12 |
| ichu-web-app | `feature/firebase-hosting` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8b6ff](https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8b6ff) | build: deploy the web app to firebase hosting | The script swaps the local runtime configuration for the production one in the build output, so local keys and URLs never reach the hosted site. | 2026-11-12 |
| ichu-web-app | `feature/release-hardening` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/96312b0](https://github.com/five-smart-farm-creators/ichu-web-app/commit/96312b0) | ci: build and test the web app on pull requests | — | 2026-11-12 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0883f2b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0883f2b) | fix(iam): harden session lifecycle and request handling | — | 2026-11-06 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/1e94738](https://github.com/five-smart-farm-creators/ichu-web-app/commit/1e94738) | feat(planning): show each lot's nutrition plan and rumination | Covers US-46: the current ration with an estimated daily amount for the lot, the plan history with ration changes, and mean rumination before and after a change. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/119ac06](https://github.com/five-smart-farm-creators/ichu-web-app/commit/119ac06) | feat(operations-monitoring): follow the reproductive history of females | Covers US-45 and the confirmation of US-18: services with sire, pregnancy diagnoses with expected calving, calvings, abortions and observed heat, with confirmed pregnancies, services per pregnancy and days open. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/a56e98c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/a56e98c) | feat(shared): expose animal sex and lot trends through acl facades | Reproduction only lists females and nutrition reads the lot rumination trend without importing other contexts. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f1ff78d](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f1ff78d) | feat(shared): mark dated events on line charts | A ration change must be visible on the rumination curve it splits. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2c812d9](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2c812d9) | feat(subscription-plans): contract plans per collar and pay with stripe | Covers US-34, US-35 and TS-10: collars times unit price plus the annual plan fee, terms acceptance, Stripe Checkout, activation after payment, a PDF receipt or quote, and cancellation. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8c7146e](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8c7146e) | feat(subscription-plans): add plan, quote and subscription adapters | Every amount comes from the API; the collar unit price falls back to devices cost over head count until the API sends it. | 2026-11-12 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/756db12](https://github.com/five-smart-farm-creators/ichu-web-app/commit/756db12) | feat(dashboard-analytics): show herd indicators, trends and reports | Covers US-29 to US-31, US-49, US-52 and US-53: My herd becomes the home page, every indicator shows its formula or why it is unavailable, and charts offer a data table. | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/72fc308](https://github.com/five-smart-farm-creators/ichu-web-app/commit/72fc308) | feat(dashboard-analytics): add indicator, trend and report adapters | Lot statistics, moving averages and attack rates are pure domain functions; the API values stay authoritative when both exist. | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/da1aa21](https://github.com/five-smart-farm-creators/ichu-web-app/commit/da1aa21) | feat(shared): expose lot members and upcoming work through acl facades | The dashboard and lot trends read them without importing another context's internals. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/77a713e](https://github.com/five-smart-farm-creators/ichu-web-app/commit/77a713e) | feat(operations-monitoring): keep the clinical history of each animal | Covers US-23 and US-24: field events and clinical interventions with an idempotent operation id, a care summary with latest values, pending alerts and the current withdrawal, and a PDF clinical report. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b398a8c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b398a8c) | feat(planning): plan campaigns, calendar work and withdrawal periods | Covers US-26, US-27, US-41, US-50 and US-51: month calendar with reminders and overdue work, campaigns with their activities, applications, follow-ups and withdrawal periods. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/db961e2](https://github.com/five-smart-farm-creators/ichu-web-app/commit/db961e2) | feat(operations-monitoring): monitor the herd, alerts and grazing zones | Covers US-13 to US-17, US-19 and US-20: herd overview, per-animal history with charts and statistics, alert queue with acknowledgement, thresholds, and geofences drawn on Google Maps. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2eb3560](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2eb3560) | feat(operations-monitoring): add telemetry, alert and geofence adapters | Statistics over the loaded readings (mean, deviation, share outside the threshold band) are pure domain functions. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0877476](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0877476) | feat(iot-assets): manage devices, water troughs and edge gateways | Covers US-10 to US-12 and US-54: register collars and water controllers, assign and release them, track battery and communication, set trough temperature ranges, and register or revoke gateways whose key is shown once. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/caf1cf1](https://github.com/five-smart-farm-creators/ichu-web-app/commit/caf1cf1) | feat(cattle-information): manage the herd inventory, profiles and lots | Covers US-06 to US-09 with real API data: register, search and page cattle, edit, change life stage, record exits, and group animals in lots. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8ab58](https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8ab58) | feat(cattle-information): add cattle and lot api adapters | — | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/3190a01](https://github.com/five-smart-farm-creators/ichu-web-app/commit/3190a01) | feat(iam): request and decide herd advisories by ranch | Veterinarians request access after confirming the ranch found by its code; managers review the current ranch's requests, grant with a scope and end date, reject or revoke (US-04, US-05, US-39). | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/dcad8bd](https://github.com/five-smart-farm-creators/ichu-web-app/commit/dcad8bd) | feat(iam): show ranches, access codes and the professional profile | Ranches appear by name with the code a manager shares; veterinarians complete their profile with Material fields (US-03). | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/736ea75](https://github.com/five-smart-farm-creators/ichu-web-app/commit/736ea75) | feat(iam): find a ranch by its access code | Veterinarians identify a ranch with the code its manager shares (US-39); ranch access now carries the name, region, district and, for managers, the code. | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/d5e5025](https://github.com/five-smart-farm-creators/ichu-web-app/commit/d5e5025) | feat(i18n): translate the account and advisory pages | — | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/22ae075](https://github.com/five-smart-farm-creators/ichu-web-app/commit/22ae075) | feat(shared): add localized dates and a confirmation dialog | — | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/5f7b8dc](https://github.com/five-smart-farm-creators/ichu-web-app/commit/5f7b8dc) | feat(i18n): translate sign-in, registration and legal pages | The terms now describe what the app actually stores. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0832831](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0832831) | feat(shared): add the application shell and translated page titles | Authenticated pages share Material navigation, the ranch selector and a footer with the terms; titles and meta tags follow the report's SEO table. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/22af0b5](https://github.com/five-smart-farm-creators/ichu-web-app/commit/22af0b5) | refactor(iam): sign in with firebase only and scope advisories by ranch | The agreed contract sends the Firebase ID token as a bearer token, so the password no longer reaches the API. Herd advisories follow the v0.4.0 routes under the ranch, and the direct grant is removed because it required a veterinarian identifier that a manager cannot know. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b7e5041](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b7e5041) | feat(i18n): add english and spanish runtime translations | English stays the default; the choice persists in the browser and updates the document language and description. | 2026-11-11 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/757222b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/757222b) | feat(iam): add Firebase authentication and account API adapters | — | 2026-11-06 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4065dda](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4065dda) | feat: authentication for client | — | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/05d0abe](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/05d0abe) | feat(iam): expose session-bound authorized ranch context | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/19533fb](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/19533fb) | feat(iam): bind explicit ranch selection to validated sessions | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a2bed33](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a2bed33) | feat(iam): add accessible authorized ranch selection screens | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fea6555](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fea6555) | feat(iam): add secure account creation and reconciliation adapters | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b80924](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b80924) | feat(iam): add localized account registration and verification flows | — | 2026-11-12 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7641636](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7641636) | feat: herd advisory implemented | — | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/aa5713a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/aa5713a) | feat: infrastructure herd advisory implemented | — | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cff299e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cff299e) | test: repository test updated with iam account authentication | — | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/884cae0](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/884cae0) | feat(cattle-information): adapt ranch-scoped animal reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ce92a29](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ce92a29) | feat(cattle-information): add accessible animal read views | — | 2026-11-12 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358) | feat(cattle-information): add animal management screens | List and profile pages show write actions only with an optional management service and a manage grant, so current app composition is unchanged until integration. | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a7e7c41](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a7e7c41) | feat(cattle-information): send version-checked animal writes | Writes reuse the guarded transport, are never retried because the API has no idempotency key, and report an unknown outcome once a request was sent. | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1dd7522](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1dd7522) | feat(operations-monitoring): adapt authorized latest telemetry reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5277f17](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5277f17) | feat(operations-monitoring): add accessible monitoring snapshots | — | 2026-11-12 |
| ichu-mobile-app | `feature/historical-telemetry` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/855409a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/855409a) | feat(operations-monitoring): present paginated telemetry history | — | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/55ee6cc](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/55ee6cc) | feat(operations-monitoring): define paginated ranch alert reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/276fd26](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/276fd26) | feat(operations-monitoring): fetch authorized ranch alert pages | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/63c8b22](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/63c8b22) | feat(operations-monitoring): add accessible alert event views | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f9a5278](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f9a5278) | feat(operations-monitoring): add cloud alert acknowledgement | — | 2026-11-13 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b37731e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b37731e) | feat(operations-monitoring): model synchronized edge alerts | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1e35c12](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1e35c12) | feat(operations-monitoring): adapt authorized edge alert reads | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0dc89c6](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0dc89c6) | feat(operations-monitoring): fence edge reads by ranch session | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/42a0dcc](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/42a0dcc) | feat(operations-monitoring): show edge alert read states | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3bb0914](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3bb0914) | feat(operations-monitoring): add edge alert account route | — | 2026-11-14 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/771ba70](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/771ba70) | feat(operations-monitoring): add field record domain model | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ade1a8e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ade1a8e) | feat(operations-monitoring): persist field records in preferences | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ec02340](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ec02340) | feat(operations-monitoring): coordinate offline field record saves | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d581019](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d581019) | feat(operations-monitoring): add localized field record page | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8099bf7](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8099bf7) | feat(operations-monitoring): wire offline field records into app | — | 2026-11-13 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5d10b2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5d10b2d) | feat(operations-monitoring): add authorized mobile sync transport | — | 2026-11-13 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548) | feat(operations-monitoring): synchronize pending field records | — | 2026-11-13 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440) | feat(operations-monitoring): integrate waterer navigation | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cbfe03e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cbfe03e) | feat(operations-monitoring): add waterer list and detail views | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b9cecf8](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b9cecf8) | feat(operations-monitoring): add paginated waterer history panel | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/584909c](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/584909c) | feat(operations-monitoring): add waterer status widgets | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a43979a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a43979a) | feat(operations-monitoring): add session-bound waterer reads | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/53035d6](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/53035d6) | test(operations-monitoring): add waterer api contract coverage | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d) | test(operations-monitoring): cover edge alert route integration | — | 2026-11-14 |
| ichu-mobile-app | `feature/backend-contract-alignment` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4eed777](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4eed777) | feat: align mobile clients with backend contracts | — | 2026-11-14 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/be9e6bd](https://github.com/five-smart-farm-creators/ichu-website/commit/be9e6bd) | chore: configura el repositorio | — | 2026-10-28 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/fa6b2ab](https://github.com/five-smart-farm-creators/ichu-website/commit/fa6b2ab) | feat: agrega la portada y su estructura visual | — | 2026-10-28 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/bbd08e1](https://github.com/five-smart-farm-creators/ichu-website/commit/bbd08e1) | feat: habilita idioma e interacciones del sitio | — | 2026-10-28 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/7f4de18](https://github.com/five-smart-farm-creators/ichu-website/commit/7f4de18) | feat: añade páginas de funcionamiento y medios | — | 2026-10-28 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/a210501](https://github.com/five-smart-farm-creators/ichu-website/commit/a210501) | docs: documenta estructura y puesta en marcha | — | 2026-10-28 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/a57bb22](https://github.com/five-smart-farm-creators/ichu-website/commit/a57bb22) | refactor(paths): use English names for pages and assets | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/c362812](https://github.com/five-smart-farm-creators/ichu-website/commit/c362812) | feat(i18n): add English and Spanish locale resources | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/0fc640f](https://github.com/five-smart-farm-creators/ichu-website/commit/0fc640f) | fix(i18n): support standalone pages and nested routes | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/30f5a4f](https://github.com/five-smart-farm-creators/ichu-website/commit/30f5a4f) | feat(404): add a localized recovery page | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/1c6cd4b](https://github.com/five-smart-farm-creators/ichu-website/commit/1c6cd4b) | refactor(i18n): use semantic translation keys | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/0d5810d](https://github.com/five-smart-farm-creators/ichu-website/commit/0d5810d) | ci(i18n): validate locale resources and references | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/4b47ca8](https://github.com/five-smart-farm-creators/ichu-website/commit/4b47ca8) | docs(i18n): document locale conventions | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/944c66b](https://github.com/five-smart-farm-creators/ichu-website/commit/944c66b) | refactor(i18n): move locale catalogs to root directory | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/af4b8fe](https://github.com/five-smart-farm-creators/ichu-website/commit/af4b8fe) | docs(website): document locale layout and directory policy | — | 2026-10-29 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/f81ac9a](https://github.com/five-smart-farm-creators/ichu-website/commit/f81ac9a) | fix(navigation): close the drawer after contact actions | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/47777e2](https://github.com/five-smart-farm-creators/ichu-website/commit/47777e2) | fix(chat): prioritize selected and specific topics | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/f7fbdf9](https://github.com/five-smart-farm-creators/ichu-website/commit/f7fbdf9) | fix(forms): validate phone digits and formatting | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/b19abff](https://github.com/five-smart-farm-creators/ichu-website/commit/b19abff) | fix(layout): prevent overflow on narrow screens | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/55bbd40](https://github.com/five-smart-farm-creators/ichu-website/commit/55bbd40) | fix(a11y): add main headings to secondary pages | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/27ab5dc](https://github.com/five-smart-farm-creators/ichu-website/commit/27ab5dc) | fix(docs): clarify WhatsApp contact form behavior | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/167fa6a](https://github.com/five-smart-farm-creators/ichu-website/commit/167fa6a) | refactor(i18n): simplify locale rendering and validation | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/58faa92](https://github.com/five-smart-farm-creators/ichu-website/commit/58faa92) | refactor(interactions): reuse page state and response handlers | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/243d378](https://github.com/five-smart-farm-creators/ichu-website/commit/243d378) | fix(partials): resolve shared links from the site root | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/dc18d3b](https://github.com/five-smart-farm-creators/ichu-website/commit/dc18d3b) | refactor(ui): reuse shared layout and stylesheet | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/6cccaad](https://github.com/five-smart-farm-creators/ichu-website/commit/6cccaad) | refactor(dom): standardize element IDs in kebab-case | — | 2026-10-30 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/c305a9b](https://github.com/five-smart-farm-creators/ichu-website/commit/c305a9b) | fix(i18n): keep image alt fallback in English | — | 2026-10-30 |
| ichu-website | `fix/restore-website-content` | [https://github.com/five-smart-farm-creators/ichu-website/commit/fcb2b04](https://github.com/five-smart-farm-creators/ichu-website/commit/fcb2b04) | fix(rendering): keep content visible when scripts fail | — | 2026-11-06 |
| ichu-website | `fix/load-shared-layout` | [https://github.com/five-smart-farm-creators/ichu-website/commit/d9f5b97](https://github.com/five-smart-farm-creators/ichu-website/commit/d9f5b97) | fix(partials): resolve shared components from page base | — | 2026-11-06 |
| ichu-website | `feature/contribution-standards` | [https://github.com/five-smart-farm-creators/ichu-website/commit/3a4db83](https://github.com/five-smart-farm-creators/ichu-website/commit/3a4db83) | ci: enforce git flow branches and conventional commits | Add a commit-msg hook and a pull request workflow that validate branch names, pull request targets and commit messages. | 2026-11-07 |
| ichu-website | `feature/contribution-standards` | [https://github.com/five-smart-farm-creators/ichu-website/commit/e952fa8](https://github.com/five-smart-farm-creators/ichu-website/commit/e952fa8) | fix(seo): add keywords meta tag to every page | — | 2026-11-07 |
| ichu-website | `bugfix/release-commit-range` | [https://github.com/five-smart-farm-creators/ichu-website/commit/0b8a2ea](https://github.com/five-smart-farm-creators/ichu-website/commit/0b8a2ea) | ci: validate only release branch commits on release pull requests | — | 2026-11-07 |
| ichu-website | `feature/commit-guidelines` | [https://github.com/five-smart-farm-creators/ichu-website/commit/b70cfc2](https://github.com/five-smart-farm-creators/ichu-website/commit/b70cfc2) | ci: enforce commit conventions from their adoption date | — | 2026-11-07 |
| ichu-website | `bugfix/deployed-assets` | [https://github.com/five-smart-farm-creators/ichu-website/commit/6c82be2](https://github.com/five-smart-farm-creators/ichu-website/commit/6c82be2) | fix(assets): publish shared fragments on GitHub Pages | — | 2026-11-13 |
| ichu-website | `bugfix/deployed-assets` | [https://github.com/five-smart-farm-creators/ichu-website/commit/2a68500](https://github.com/five-smart-farm-creators/ichu-website/commit/2a68500) | fix(layout): resolve recovery assets under the Pages project path | — | 2026-11-13 |
| ichu-website | `bugfix/deployed-assets` | [https://github.com/five-smart-farm-creators/ichu-website/commit/10513a6](https://github.com/five-smart-farm-creators/ichu-website/commit/10513a6) | refactor(layout): keep recovery navigation in shared scripts | — | 2026-11-14 |
| ichu-website | `feature/about-the-team` | [https://github.com/five-smart-farm-creators/ichu-website/commit/1329a2e](https://github.com/five-smart-farm-creators/ichu-website/commit/1329a2e) | fix: replace media video with team placeholder | — | 2026-11-14 |
| ichu-website | `feature/about-the-team` | [https://github.com/five-smart-farm-creators/ichu-website/commit/32be741](https://github.com/five-smart-farm-creators/ichu-website/commit/32be741) | feat: update team video content in english | — | 2026-11-14 |
| ichu-website | `feature/about-the-team` | [https://github.com/five-smart-farm-creators/ichu-website/commit/3197ba1](https://github.com/five-smart-farm-creators/ichu-website/commit/3197ba1) | feat: update video content in spanish | — | 2026-11-14 |
| ichu-website | `feature/about-the-team` | [https://github.com/five-smart-farm-creators/ichu-website/commit/f5b8b69](https://github.com/five-smart-farm-creators/ichu-website/commit/f5b8b69) | feat: style disabled media links | — | 2026-11-14 |
| ichu-website | `feature/website-foundation` | [https://github.com/five-smart-farm-creators/ichu-website/commit/de0ae91](https://github.com/five-smart-farm-creators/ichu-website/commit/de0ae91) | docs(contributing): document the team Gitflow workflow | — | 2026-10-29 |
| ichu-edge-service | `feature/collar-and-panel-scope` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/2a585b3](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/2a585b3) | Merge pull request #14 from five-smart-farm-creators/feature/collar-and-panel-scope | docs: limit the edge scope to the collar and the alert panel | 2026-11-14 |
| ichu-edge-service | `feature/collar-and-panel-scope` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b7307a6](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b7307a6) | docs: limit the edge scope to the collar and the alert panel | — | 2026-11-14 |
| ichu-edge-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ba444a8](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ba444a8) | Merge pull request #13 from five-smart-farm-creators/feature/methane-alerts | feat(monitoring): raise methane alerts and escalate to critical levels | 2026-11-14 |
| ichu-edge-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/86cc9b0](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/86cc9b0) | feat(monitoring): raise methane alerts and escalate to critical levels | — | 2026-11-14 |
| ichu-edge-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4e4473d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4e4473d) | Merge pull request #12 from five-smart-farm-creators/feature/heart-rate-and-methane | feat(monitoring): accept heart rate and methane index readings | 2026-11-14 |
| ichu-edge-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/112eaa9](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/112eaa9) | feat(monitoring): accept heart rate and methane index readings | — | 2026-11-14 |
| ichu-edge-service | `feature/local-e2e-guide` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ab11b0a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ab11b0a) | Merge pull request #11 from five-smart-farm-creators/feature/local-e2e-guide | docs: add a local end-to-end demo guide with troubleshooting | 2026-11-13 |
| ichu-edge-service | `feature/local-e2e-guide` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f) | docs: add a local end-to-end demo guide with troubleshooting | — | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fb5ad72](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fb5ad72) | Merge pull request #10 from five-smart-farm-creators/feature/collar-simulator | feat(tools): add a collar simulator for local end-to-end tests | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fe94df5](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fe94df5) | docs: explain how to run the collar simulator | — | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ecb5cd0](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ecb5cd0) | feat(tools): add a collar simulator for local end-to-end tests | — | 2026-11-13 |
| ichu-edge-service | `feature/measurement-validity` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0322f28](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0322f28) | Merge pull request #9 from five-smart-farm-creators/feature/measurement-validity | feat(monitoring): accept per-field sensor failures and gps accuracy | 2026-11-12 |
| ichu-edge-service | `feature/measurement-validity` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b86bbfe](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b86bbfe) | docs: document sensor failures and accuracy-aware geofences | — | 2026-11-12 |
| ichu-edge-service | `feature/measurement-validity` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3576156](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3576156) | feat(monitoring): accept per-field sensor failures and gps accuracy | — | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/52e3517](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/52e3517) | Merge pull request #8 from five-smart-farm-creators/feature/device-assignments | feat(monitoring): refresh collar assignments from the cloud | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/18bcaa2](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/18bcaa2) | docs: document collar assignments and collar registration | — | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4445f69](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4445f69) | feat(iam): register cloud collars from the command line | The cloud generates collar ids, so the edge needs a way to register them besides the development seed; the key comes from DEVICE_API_KEY and is never printed. | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0866d1a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0866d1a) | feat(monitoring): refresh collar assignments from the cloud | Only the development seed told the edge which lot and life stage each collar serves, so collars registered in the cloud raised no alerts. The cloud list now replaces the local assignments on every synchronization. | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e99794b](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e99794b) | Merge pull request #7 from five-smart-farm-creators/feature/sync-worker | feat(monitoring): add the periodic synchronizer command | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/9a1dfac](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/9a1dfac) | docs: document periodic synchronization and bounded retries | — | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/515eaac](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/515eaac) | feat(monitoring): add the periodic synchronizer command | Readings only reached the cloud on a manual request. The command runs every SYNC_INTERVAL_SECONDS and backs off while the cloud is down or waking up. | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d3a7730](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d3a7730) | feat(monitoring): retry conflicts and isolate refused batches | The cloud answers a transient race with Conflict, and one invalid entry made it refuse the whole batch. Entries now get five attempts, and a refused batch is split until the invalid entry is alone. | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3c5b00a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3c5b00a) | Merge pull request #6 from five-smart-farm-creators/feature/cloud-configuration | refactor(config): derive the gateway id from the issued key | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e644e5b](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e644e5b) | ci: run the test suite on pull requests | — | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/6cd0d5f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/6cd0d5f) | build(persistence): run sqlite in wal mode | Readers keep working while another process writes, which the periodic synchronizer needs. | 2026-11-12 |
| ichu-edge-service | `feature/gateway-key-format` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ff1c116](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ff1c116) | Merge pull request #5 from five-smart-farm-creators/feature/gateway-key-format | docs: document the backend gateway key format | 2026-11-08 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0191d26](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0191d26) | refactor(config): derive the gateway id from the issued key | The backend issues keys as {gatewayId}.{secret}, so a separate EDGE_GATEWAY_ID could drift from the key. Production also requires an https cloud URL because the key travels in a header. | 2026-11-12 |
| ichu-edge-service | `feature/gateway-key-format` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e4ee5ed](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e4ee5ed) | docs: document the backend gateway key format | — | 2026-11-08 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7b3f6b3](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7b3f6b3) | Merge pull request #2 from five-smart-farm-creators/feature/telemetry-monitoring | feat(monitoring): add telemetry ingestion, local alerts and cloud sync | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d23f7ab](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d23f7ab) | docs: document edge architecture, api contract and decisions | — | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/12eb506](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/12eb506) | test(monitoring): cover cloud synchronization outcomes | — | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66) | feat(monitoring): ingest telemetry and sync pending records | Readings raise deduplicated local alerts and are kept until the ICHU cloud confirms each entry, so nothing is lost while the ranch is offline. | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f315b13](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f315b13) | feat(monitoring): persist readings, alerts and cached rules | — | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b9654bd](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b9654bd) | feat(monitoring): evaluate thresholds and geofences at the edge | Geofence distance uses a local planar projection, accurate at ranch scale. | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7e5620d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7e5620d) | feat(monitoring): add telemetry reading and alert domain model | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b18b590](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b18b590) | Merge pull request #1 from five-smart-farm-creators/feature/device-authentication | feat(iam): add device authentication | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3e03bdb](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3e03bdb) | feat(iam): persist devices and expose device authentication | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/5240f7d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/5240f7d) | feat(iam): add device aggregate with salted api credentials | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3a34ee1](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3a34ee1) | build(config): add environment settings and shared sqlite database | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/01eae1a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/01eae1a) | chore: initialize repository with contribution standards | Add the proprietary license, Git Flow and Conventional Commits enforcement, contributor identities and the contribution guide. | 2026-11-07 |
| ichu-cattle-band-embedded-app | `feature/wokwi-project-link` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/c6ca890](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/c6ca890) | docs: link the published wokwi project | — | 2026-11-15 |
| ichu-cattle-band-embedded-app | `feature/device-id-in-secrets` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/bd4f1bd](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/bd4f1bd) | refactor: read the collar device id from the secrets file | — | 2026-11-15 |
| ichu-cattle-band-embedded-app | `release/v0.1.1` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/e0f988a](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/e0f988a) | chore(release): prepare v0.1.1 | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `feature/end-to-end-simulation` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a7830ef](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a7830ef) | ci: run the collar firmware against a real edge api in wokwi | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `release/v0.1.0` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/c4ce846](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/c4ce846) | chore(release): prepare v0.1.0 | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `feature/heart-rate-and-gas-sensors` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/5c1dbbd](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/5c1dbbd) | ci: simulate the collar sensors in wokwi ci | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `feature/heart-rate-and-gas-sensors` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/baa875e](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/baa875e) | docs(readme): note the pulse sampling gap during blocking calls | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `feature/heart-rate-and-gas-sensors` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/d78b3a0](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/d78b3a0) | chore(wokwi): add the pulse sensor chip and the mq-2 gas sensor | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `feature/heart-rate-and-gas-sensors` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a40f5a7](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a40f5a7) | feat(sensors): add heart rate and methane index readings | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `bugfix/wokwi-gps-chip` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/8f2b68c](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/8f2b68c) | fix(wokwi): commit the compiled gps chip so a fresh clone simulates it | — | 2026-11-14 |
| ichu-cattle-band-embedded-app | `bugfix/temperature-plausibility` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/fc633f9](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/fc633f9) | fix(telemetry): report out-of-range temperature as an invalid reason | — | 2026-11-13 |
| ichu-cattle-band-embedded-app | `bugfix/temperature-plausibility` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f2cb5e0](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f2cb5e0) | chore: start the wokwi temperature sensor at body temperature | — | 2026-11-13 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/135fa03](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/135fa03) | docs: document secrets, the nvs queue and invalid readings | — | 2026-11-13 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f3c3ea5](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f3c3ea5) | ci: compile the firmware on every pull request | — | 2026-11-13 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a22a7f0](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a22a7f0) | feat(telemetry): persist the queue and report failed sensors | — | 2026-11-13 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f8d2bb2](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/f8d2bb2) | feat(config): move device secrets to a git-ignored header | BLE is now off by default; the demo and Wokwi use the Wi-Fi route. | 2026-11-13 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/4175556](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/4175556) | docs: document the collar firmware | — | 2026-11-09 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/4aab8e2](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/4aab8e2) | feat(simulation): add the wokwi circuit and gps chip | — | 2026-11-09 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/aca0e19](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/aca0e19) | feat(connectivity): send readings over ble or wi-fi http | — | 2026-11-09 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/6115b01](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/6115b01) | feat(sensors): read temperature, motion, position and battery | — | 2026-11-09 |
| ichu-cattle-band-embedded-app | `feature/cattle-band-firmware` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/b1fd284](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/b1fd284) | feat(telemetry): add the reading model, activity index and buffer | — | 2026-11-09 |
| ichu-alert-panel-embedded-app | `feature/wokwi-project-link` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/8243b08](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/8243b08) | docs: link the published wokwi project | — | 2026-11-15 |
| ichu-alert-panel-embedded-app | `release/v0.1.1` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/4f49e27](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/4f49e27) | chore(release): prepare v0.1.1 | — | 2026-11-14 |
| ichu-alert-panel-embedded-app | `feature/end-to-end-simulation` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/b5aa932](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/b5aa932) | ci: set the edge database path inside a step | — | 2026-11-14 |
| ichu-alert-panel-embedded-app | `feature/end-to-end-simulation` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/3dc8eab](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/3dc8eab) | ci: run the panel against a real edge api in wokwi | — | 2026-11-14 |
| ichu-alert-panel-embedded-app | `feature/wokwi-ci-scenario` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/d872f6c](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/d872f6c) | ci: simulate the offline panel in wokwi on every pull request | — | 2026-11-14 |
| ichu-alert-panel-embedded-app | `release/v0.1.0` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/afe7180](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/afe7180) | chore(release): prepare v0.1.0 | — | 2026-11-14 |
| ichu-alert-panel-embedded-app | `feature/alert-panel-firmware` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/f8c9fec](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/f8c9fec) | docs: document the alert panel firmware | — | 2026-11-13 |
| ichu-alert-panel-embedded-app | `feature/alert-panel-firmware` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/f6f2264](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/f6f2264) | ci: compile the panel firmware on every pull request | — | 2026-11-13 |
| ichu-alert-panel-embedded-app | `feature/alert-panel-firmware` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/17798a2](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/17798a2) | feat: show edge alerts on the ranch alert panel | — | 2026-11-13 |

#### 6.2.2.5. Testing Suite Evidence for Sprint Review

La identificación y registro de los commits incluyen cambios a pruebas unitarias e integración; componentes de soporte, fixtures, mocks y stubs; configuración o CI que habilita pruebas; y guías explícitas de pruebas locales. Los merges se incluyen cuando su diff respecto al primer padre incorpora o modifica artefactos de testing. La rama se informa cuando puede inferirse del mensaje o de la relación con un merge; las celdas vacías indican que el historial no permite determinarla con suficiente certeza.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| ichu-web-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a9a36f2](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a9a36f2) | Merge pull request #54 from five-smart-farm-creators/feature/methane-alerts | feat(monitoring): add methane alerts and critical threshold levels | 2026-11-14 |
| ichu-web-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/7052e84](https://github.com/five-smart-farm-creators/ichu-web-service/commit/7052e84) | feat(monitoring): add methane alerts and critical threshold levels | — | 2026-11-14 |
| ichu-web-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/05b1c26](https://github.com/five-smart-farm-creators/ichu-web-service/commit/05b1c26) | Merge pull request #51 from five-smart-farm-creators/feature/heart-rate-and-methane | feat(monitoring): record heart rate and methane index readings | 2026-11-14 |
| ichu-web-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/87f5f1f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/87f5f1f) | Merge branch 'bugfix/water-trough-error-messages' into feature/heart-rate-and-methane | — | 2026-11-14 |
| ichu-web-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ae5aa6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ae5aa6) | feat(monitoring): record heart rate and methane index readings | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b96dacb](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b96dacb) | Merge pull request #50 from five-smart-farm-creators/fix/rest-endpoint-paths | Fix/rest endpoint paths | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d7540f3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d7540f3) | feat: update api contract test | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/04c0ebf](https://github.com/five-smart-farm-creators/ichu-web-service/commit/04c0ebf) | fix: update water monitoring openapi contract tests | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f94a225](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f94a225) | feat: change iot water monitoring facade | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2369ddc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2369ddc) | fix: update planning api regression tests | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b9f0faa](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b9f0faa) | fix: update planned activity regression tests | — | 2026-11-14 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/18f2883](https://github.com/five-smart-farm-creators/ichu-web-service/commit/18f2883) | Merge pull request #49 from five-smart-farm-creators/fix/rest-endpoint-paths | Fix/rest endpoint paths | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/12a1cfc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/12a1cfc) | fix: add missing lot lookup method to test double | — | 2026-11-13 |
| ichu-web-service | `develop` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a986f58](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a986f58) | Merge pull request #48 from five-smart-farm-creators/develop | Develop | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/1420d94](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1420d94) | fix: verify reviewed openapi contracts and compatibility routes | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4a03d16](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4a03d16) | fix: verify calendar requests require both time bounds | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ca2059](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8ca2059) | fix: verify lot permissions and openapi contract | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5ec4cca](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5ec4cca) | fix: verify lot criterion normalization and length limits | — | 2026-11-13 |
| ichu-web-service | `bugfix/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/36fb6de](https://github.com/five-smart-farm-creators/ichu-web-service/commit/36fb6de) | Merge pull request #47 from five-smart-farm-creators/bugfix/planning | Bugfix/planning | 2026-11-13 |
| ichu-web-service | `fix/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a0ac5fe](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a0ac5fe) | Merge remote-tracking branch 'origin/develop' into fix/planning | # Conflicts: # CHANGELOG.md | 2026-11-13 |
| ichu-web-service | `fix/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2554bc8](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2554bc8) | test(planning): update nutrition plan routes | — | 2026-11-13 |
| ichu-web-service | `fix/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5965e58](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5965e58) | test: planning services integral test update | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d43f91](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d43f91) | fix: verify partial cattle updates and concurrent requests | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f7114ed](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f7114ed) | fix: verify cattle patch permissions and save behavior | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3abc9a8](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3abc9a8) | fix: verify atomic cattle updates and stage history | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/67c387a](https://github.com/five-smart-farm-creators/ichu-web-service/commit/67c387a) | fix: add regression coverage for swagger quotes and bearer authorization | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/e87c8e5](https://github.com/five-smart-farm-creators/ichu-web-service/commit/e87c8e5) | fix: verify veterinary access permissions and request conflicts | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccd8570](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccd8570) | fix: use explicit access request routes in acceptance scenarios | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/fa29e57](https://github.com/five-smart-farm-creators/ichu-web-service/commit/fa29e57) | fix: use veterinary access request routes in test setup | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/61e51fa](https://github.com/five-smart-farm-creators/ichu-web-service/commit/61e51fa) | fix: verify quotes do not create subscriptions or start checkout | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2ce4ecf](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2ce4ecf) | fix: verify quote pricing equivalence and parameter validation | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d41bb9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d41bb9) | fix: use quotes endpoint in subscription acceptance scenarios | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d3a4672](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d3a4672) | fix: use quotes endpoint when preparing subscriptions | — | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8e92053](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8e92053) | Merge pull request #46 from five-smart-farm-creators/feature/edge-device-assignments | feat(operations-monitoring): publish collar assignments to edge gateways | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9) | feat(operations-monitoring): publish collar assignments to edge gateways | The edge evaluated no rule for a collar it did not know, and only the development seed told it which lot and life stage each collar serves. | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c67f662](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c67f662) | feat(iot-assets): list open collar assignments for trusted callers | — | 2026-11-12 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8251d9c](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8251d9c) | feat(cattle-information): expose animal placements to trusted code | An Edge Gateway is not a user, so the gateway query needs each active animal's lot and life stage without the ranch access check; the caller authorizes the gateway itself. | 2026-11-12 |
| ichu-web-service | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b79619a](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b79619a) | Merge pull request #43 from five-smart-farm-creators/feature/reproduction-and-nutrition | feat(operations-monitoring): reproductive history and lot nutrition plans | 2026-11-12 |
| ichu-web-service | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a24522](https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a24522) | feat(planning): plan lot nutrition with ration changes | Covers US-46: a new plan closes the lot's open plan the day before it starts, so the ration change date is kept; overlaps return 409 and the check runs in a serializable transaction. | 2026-11-12 |
| ichu-web-service | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c4c884d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c4c884d) | feat(operations-monitoring): record reproductive events and history | Covers US-45 and confirms US-18: natural mating, pregnancy diagnosis, abortion and observed heat join insemination and calving, only for females. The history derives conception services, days open and services per pregnancy, counting rechecks once and closing a gestation on… | 2026-11-12 |
| ichu-web-service | `feature/itemized-checkout` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f870149](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f870149) | Merge pull request #42 from five-smart-farm-creators/feature/itemized-checkout | feat(subscription-plans): itemize checkout by collar and annual fee | 2026-11-12 |
| ichu-web-service | `feature/itemized-checkout` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/cb2e412](https://github.com/five-smart-farm-creators/ichu-web-service/commit/cb2e412) | feat(subscription-plans): itemize checkout by collar and annual fee | Stripe Checkout charged a single line with the total, so the receipt hid the per-collar price. It now sends one smart collar per head plus the annual fee, and subscriptions expose deviceUnitPrice. | 2026-11-12 |
| ichu-web-service | `bugfix/pending-account-activation-conflict` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ddbb584](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ddbb584) | Merge pull request #41 from five-smart-farm-creators/bugfix/pending-account-activation-conflict | fix(iam): tolerate parallel activation of a pending account | 2026-11-11 |
| ichu-web-service | `bugfix/pending-account-activation-conflict` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/9d78134](https://github.com/five-smart-farm-creators/ichu-web-service/commit/9d78134) | fix(iam): tolerate parallel activation of a pending account | Parallel first requests of a newly verified account raced to activate it, and every loser answered 409. The losers now reload the stored account and continue when it is active. | 2026-11-11 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3c4daaf](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3c4daaf) | Merge pull request #40 from five-smart-farm-creators/feature/ranch-display-details | feat(iam): ranch display details and ranch access code | 2026-11-11 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/658a010](https://github.com/five-smart-farm-creators/ichu-web-service/commit/658a010) | feat(iam): find a ranch by its access code | A veterinarian enters the code that the manager shares to find the ranch before requesting advisory access (US-39). Only veterinarians may search, and an unknown or malformed code gets the same 404 so codes cannot be probed by format. | 2026-11-11 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/7235aa7](https://github.com/five-smart-farm-creators/ichu-web-service/commit/7235aa7) | feat(iam): return ranch details in the account ranches | Clients must show a ranch by name instead of its identifier, so accounts/me/ranches now includes the name, region and district, and the access code only for ranches the account manages. | 2026-11-11 |
| ichu-web-service | `feature/ranch-display-details` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/600d67d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/600d67d) | feat(iam): issue a unique access code for each ranch | A veterinarian cannot know a ranch identifier, so each ranch now carries an 8-character code from an unambiguous alphabet that its manager can share. Registration draws the code through a domain port and checks it for uniqueness; the migration backfills existing ranches… | 2026-11-11 |
| ichu-web-service | `feature/render-deployment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/05c1ba6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/05c1ba6) | Merge pull request #37 from five-smart-farm-creators/feature/render-deployment | build(shared): deploy the api to render with docker | 2026-11-10 |
| ichu-web-service | `feature/render-deployment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f) | build(shared): deploy the api to render with docker | A multi-stage Dockerfile, a Render Blueprint with a PostgreSQL database, a database health check, forwarded headers for Render's proxy and an OpenApi:Enabled switch so Swagger is public on Render. The workflow builds the image on every pull request. | 2026-11-10 |
| ichu-web-service | `feature/stripe-checkout` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/1b1bd7b](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1b1bd7b) | Merge pull request #36 from five-smart-farm-creators/feature/stripe-checkout | feat(subscription-plans): pay subscriptions with stripe checkout | 2026-11-10 |
| ichu-web-service | `feature/stripe-checkout` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/63000ce](https://github.com/five-smart-farm-creators/ichu-web-service/commit/63000ce) | feat(subscription-plans): pay subscriptions with stripe checkout | A ranch manager opens a Stripe Checkout session for a pending subscription, charged in PEN by card, and a signature-verified Stripe webhook activates the subscription once the payment completes. Stripe stays behind the payment gateway port. | 2026-11-10 |
| ichu-web-service | `feature/development-demo-account` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/8448034](https://github.com/five-smart-farm-creators/ichu-web-service/commit/8448034) | Merge pull request #35 from five-smart-farm-creators/feature/development-demo-account | feat(iam): seed a development demo account for a firebase user | 2026-11-10 |
| ichu-web-service | `feature/development-demo-account` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4cc0ac6](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4cc0ac6) | feat(iam): seed a development demo account for a firebase user | Development links the Firebase user named by DevelopmentSeed__Manager__* to the seeded ranch, a developer script verifies the email and copies an ID token, and Swagger UI loads the built-in document so the Authorize button and Try it out work. | 2026-11-10 |
| ichu-web-service | `feature/ranch-scoped-routes` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/36503e7](https://github.com/five-smart-farm-creators/ichu-web-service/commit/36503e7) | Merge pull request #34 from five-smart-farm-creators/feature/ranch-scoped-routes | refactor(shared)!: scope ranch resources under the ranch route | 2026-11-10 |
| ichu-web-service | `feature/ranch-scoped-routes` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/0d9e8d2](https://github.com/five-smart-farm-creators/ichu-web-service/commit/0d9e8d2) | refactor(shared)!: scope ranch resources under the ranch route | Planning, Operations and Monitoring, herd advisories and subscriptions move under api/v1/ranches/{ranchId}, cattle routes use cattle instead of animals, and enums travel as names. A record of another ranch answers 404. The edge gateway routes are unchanged. | 2026-11-10 |
| ichu-web-service | `feature/iam-alignment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/e477fd1](https://github.com/five-smart-farm-creators/ichu-web-service/commit/e477fd1) | Merge pull request #33 from five-smart-farm-creators/feature/iam-alignment | refactor(iam): align with shared patterns and localize failures | 2026-11-10 |
| ichu-web-service | `feature/iam-alignment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b5af21b](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b5af21b) | refactor(iam): align with shared patterns and localize failures | IAM failures are results with stable Iam.* codes and English and Spanish messages, the single repository becomes one per aggregate, and the Firebase adapter returns results instead of throwing. Routes, payloads, status codes and the context facade are unchanged. | 2026-11-09 |
| ichu-web-service | `feature/bdd-acceptance-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4203f33](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4203f33) | Merge pull request #32 from five-smart-farm-creators/feature/bdd-acceptance-tests | test(shared): add gherkin acceptance tests for the report user stories | 2026-11-09 |
| ichu-web-service | `feature/bdd-acceptance-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/df4383f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/df4383f) | test(shared): add gherkin acceptance tests for the report user stories | Reqnroll features mirror the acceptance criteria of US-14, US-15, US-16, US-17, US-21, US-34, US-35, TS-06 and TS-07, tagged by story and run against the API with the integration harness. | 2026-11-09 |
| ichu-web-service | `feature/api-integration-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a8ea9e1](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a8ea9e1) | Merge pull request #31 from five-smart-farm-creators/feature/api-integration-tests | test(shared): add http integration tests for every bounded context | 2026-11-09 |
| ichu-web-service | `feature/api-integration-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/de4aca4](https://github.com/five-smart-farm-creators/ichu-web-service/commit/de4aca4) | ci: run unit and integration tests against postgresql | — | 2026-11-09 |
| ichu-web-service | `feature/api-integration-tests` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5f5ce4e](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5f5ce4e) | test(shared): add http integration tests for every bounded context | — | 2026-11-09 |
| ichu-web-service | `feature/demo-monitoring-rules` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a61140](https://github.com/five-smart-farm-creators/ichu-web-service/commit/6a61140) | Merge pull request #30 from five-smart-farm-creators/feature/demo-monitoring-rules | feat(operations-monitoring): seed demonstration monitoring rules | 2026-11-09 |
| ichu-web-service | `feature/demo-monitoring-rules` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/e6f5d56](https://github.com/five-smart-farm-creators/ichu-web-service/commit/e6f5d56) | feat(operations-monitoring): seed demonstration monitoring rules | Development now seeds temperature and activity thresholds for the seeded life stages and a geofence for the seeded lot, so the edge raises alerts in demos. The values are placeholders, not validated clinical ranges. | 2026-11-08 |
| ichu-web-service | `feature/analytics-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f9ddb93](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f9ddb93) | Merge pull request #27 from five-smart-farm-creators/feature/analytics-wiring | refactor(dashboard-analytics): align with shared patterns and wire data | 2026-11-08 |
| ichu-web-service | `feature/analytics-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e8f58c](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e8f58c) | refactor(dashboard-analytics): align with shared patterns and wire data | — | 2026-11-08 |
| ichu-web-service | `feature/analytics-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4addf07](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4addf07) | feat: expose herd and ranch monitoring reads for analytics | — | 2026-11-08 |
| ichu-web-service | `feature/planning-alignment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d2e59d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5d2e59d) | Merge pull request #24 from five-smart-farm-creators/feature/planning-alignment | refactor(planning): align with shared patterns and wire contexts | 2026-11-08 |
| ichu-web-service | `feature/planning-alignment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ae8516d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ae8516d) | refactor(planning): align with shared patterns and wire contexts | — | 2026-11-08 |
| ichu-web-service | `feature/planning-alignment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c36dd52](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c36dd52) | feat(operations-monitoring): expose clinical interventions to planning | — | 2026-11-08 |
| ichu-web-service | `feature/edge-gateway-registry` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c1616bd](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c1616bd) | Merge pull request #23 from five-smart-farm-creators/feature/edge-gateway-registry | feat: register edge gateways and resolve monitoring via facades | 2026-11-08 |
| ichu-web-service | `feature/edge-gateway-registry` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/e607106](https://github.com/five-smart-farm-creators/ichu-web-service/commit/e607106) | feat(operations-monitoring): resolve cattle and devices via facades | Replaces the configuration-based simulation with the Cattle Information and IoT Assets facades, authenticates gateways through the IoT Assets registry and seeds the Development ranch into the database with the identifiers the edge service uses. | 2026-11-08 |
| ichu-web-service | `feature/edge-gateway-registry` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d451ff9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d451ff9) | feat(iot-assets): add edge gateway registry with one-time keys | — | 2026-11-08 |
| ichu-web-service | `feature/operations-monitoring-quality` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/4775158](https://github.com/five-smart-farm-creators/ichu-web-service/commit/4775158) | Merge pull request #22 from five-smart-farm-creators/feature/operations-monitoring-quality | refactor(operations-monitoring): apply the quality checklist | 2026-11-07 |
| ichu-web-service | `feature/operations-monitoring-quality` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/48e54a0](https://github.com/five-smart-farm-creators/ichu-web-service/commit/48e54a0) | test(operations-monitoring): cover alerts, rules, readings and sync | — | 2026-11-07 |
| ichu-web-service | `feature/cattle-iot-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/92bc2f2](https://github.com/five-smart-farm-creators/ichu-web-service/commit/92bc2f2) | Merge pull request #21 from five-smart-farm-creators/feature/cattle-iot-wiring | feat: connect cattle information and iot assets | 2026-11-07 |
| ichu-web-service | `feature/cattle-iot-wiring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/40c0c9d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/40c0c9d) | test: cover cattle, iot rules and module composition | — | 2026-11-07 |
| ichu-web-service | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/bc4bfa2](https://github.com/five-smart-farm-creators/ichu-web-service/commit/bc4bfa2) | Merge pull request #20 from five-smart-farm-creators/feature/subscription-plans | feat(subscription-plans): add subscription plans bounded context | 2026-11-07 |
| ichu-web-service | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c6341cb](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c6341cb) | test(subscription-plans): cover pricing, lifecycle and requests | — | 2026-11-07 |
| ichu-web-service | `feature/planning` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3225a19](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3225a19) | build: swashbuckle package for swagger ui (endpoint test) | — | 2026-11-06 |
| ichu-web-service | `feature/backend-documentation` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/dbbe333](https://github.com/five-smart-farm-creators/ichu-web-service/commit/dbbe333) | chore: initial commit | — | 2026-10-23 |
| ichu-web-app | `feature/hide-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/16ca591](https://github.com/five-smart-farm-creators/ichu-web-app/commit/16ca591) | Merge pull request #24 from five-smart-farm-creators/feature/hide-water-troughs | feat(iot-assets): hide water troughs and water controllers from the web | 2026-11-14 |
| ichu-web-app | `feature/hide-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7997479](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7997479) | feat(iot-assets): hide water troughs and water controllers from the web | ICHU now focuses on the collar and the alert display; the API types still parse water controllers so other device families do not break the inventory. | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9961b2d](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9961b2d) | Merge pull request #23 from five-smart-farm-creators/feature/heart-rate-and-routes | feat: heart rate, methane, water troughs and moved planning routes | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/163d7c3](https://github.com/five-smart-farm-creators/ichu-web-app/commit/163d7c3) | revert(iot-assets): drop the water trough status and history | Flor decided to focus on the collar and the alert display, so this reverts 3a3cc2b. | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9997c3f](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9997c3f) | feat(operations-monitoring): add methane alerts and two-level ranges | The backend now keeps one Warning and one Critical range per stage and metric and raises methane alerts. The thresholds screen edits both levels, checks that Critical contains Warning, and the charts measure against the Warning range. | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/3a3cc2b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/3a3cc2b) | feat(iot-assets): show water trough status and its reading history | — | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/79da639](https://github.com/five-smart-farm-creators/ichu-web-app/commit/79da639) | feat(operations-monitoring): show heart rate and methane index readings | — | 2026-11-14 |
| ichu-web-app | `feature/heart-rate-and-routes` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fac6e7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fac6e7) | fix(planning): call the lot, activity and campaign routes now served | — | 2026-11-14 |
| ichu-web-app | `feature/visual-redesign` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/06e5e3f](https://github.com/five-smart-farm-creators/ichu-web-app/commit/06e5e3f) | Merge pull request #20 from five-smart-farm-creators/feature/visual-redesign | feat(ui): puna visual redesign and dashboard overview | 2026-11-13 |
| ichu-web-app | `feature/visual-redesign` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b3b70dd](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b3b70dd) | feat(dashboard): add toned cards, period chips and overview panels | — | 2026-11-13 |
| ichu-web-app | `feature/visual-redesign` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc](https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc) | feat(dashboard): read recent alerts, collars and lot temperature | — | 2026-11-13 |
| ichu-web-app | `feature/visual-redesign` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/a332319](https://github.com/five-smart-farm-creators/ichu-web-app/commit/a332319) | feat(ui): add puna tokens, dark theme and dialog motion | Retune the design tokens with light and dark values, theme Material from them, add the theme service and toggle, animate dialogs and route changes, and keep the dialog module out of the initial bundle. | 2026-11-12 |
| ichu-web-app | `bugfix/register-head-count-min` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/32d7b8b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/32d7b8b) | Merge pull request #19 from five-smart-farm-creators/bugfix/register-head-count-min | fix(iam): drop the head-count min attribute that blocked vets | 2026-11-12 |
| ichu-web-app | `bugfix/register-head-count-min` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f80be83](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f80be83) | fix(iam): drop the head-count min attribute that blocked vets | Angular turns min="1" on the input into a validator that stays on the control after the field is hidden, so the veterinarian form stayed invalid even without the class validator. The spec now renders the page, and fails with the attribute back. | 2026-11-12 |
| ichu-web-app | `bugfix/hosting-html-cache` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/432031c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/432031c) | Merge pull request #18 from five-smart-farm-creators/bugfix/hosting-html-cache | fix(iam): veterinarian sign-up and fresh pages on the deployed site | 2026-11-12 |
| ichu-web-app | `bugfix/hosting-html-cache` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7f5e4d7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7f5e4d7) | fix(iam): let veterinarians register without ranch details | The head count kept a min(1) validator although its field is hidden for veterinarians, so the form stayed invalid with no visible error and Review account did nothing. | 2026-11-12 |
| ichu-web-app | `bugfix/leaflet-production-import` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f756d4c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f756d4c) | Merge pull request #17 from five-smart-farm-creators/bugfix/leaflet-production-import | fix(shared): map and sign-up on the deployed site | 2026-11-12 |
| ichu-web-app | `bugfix/leaflet-production-import` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/225f0b7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/225f0b7) | fix(shared): unwrap leaflet from its production module | The production bundle exposes the UMD library only as default, so the map never initialized once deployed; the test stub now mirrors that shape. | 2026-11-12 |
| ichu-web-app | `feature/release-hardening` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/96d49a2](https://github.com/five-smart-farm-creators/ichu-web-app/commit/96d49a2) | Merge pull request #15 from five-smart-farm-creators/feature/release-hardening | perf(iam): release hardening for the web app | 2026-11-12 |
| ichu-web-app | `feature/release-hardening` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/96312b0](https://github.com/five-smart-farm-creators/ichu-web-app/commit/96312b0) | ci: build and test the web app on pull requests | — | 2026-11-12 |
| ichu-web-app | `feature/release-hardening` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/d03c6a7](https://github.com/five-smart-farm-creators/ichu-web-app/commit/d03c6a7) | fix(i18n): pluralize counts and translate the date picker | Counts read '1 animal', not '1 animales', and Material's calendar buttons follow the interface language. | 2026-11-12 |
| ichu-web-app | `feature/release-hardening` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7009857](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7009857) | perf(iam): load the firebase sdk on demand | Firebase was 137 kB of the initial bundle; loading it in parallel drops the initial total from 499.6 kB to 380.7 kB while sign-in and session restore behave the same. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/cd3cb1e](https://github.com/five-smart-farm-creators/ichu-web-app/commit/cd3cb1e) | Merge pull request #14 from five-smart-farm-creators/feature/reproduction-and-nutrition | feat(planning): reproduction and nutrition screens | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/1e94738](https://github.com/five-smart-farm-creators/ichu-web-app/commit/1e94738) | feat(planning): show each lot's nutrition plan and rumination | Covers US-46: the current ration with an estimated daily amount for the lot, the plan history with ration changes, and mean rumination before and after a change. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/119ac06](https://github.com/five-smart-farm-creators/ichu-web-app/commit/119ac06) | feat(operations-monitoring): follow the reproductive history of females | Covers US-45 and the confirmation of US-18: services with sire, pregnancy diagnoses with expected calving, calvings, abortions and observed heat, with confirmed pregnancies, services per pregnancy and days open. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/a56e98c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/a56e98c) | feat(shared): expose animal sex and lot trends through acl facades | Reproduction only lists females and nutrition reads the lot rumination trend without importing other contexts. | 2026-11-12 |
| ichu-web-app | `feature/reproduction-and-nutrition` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f1ff78d](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f1ff78d) | feat(shared): mark dated events on line charts | A ration change must be visible on the rumination curve it splits. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/cc6c6e9](https://github.com/five-smart-farm-creators/ichu-web-app/commit/cc6c6e9) | Merge pull request #13 from five-smart-farm-creators/feature/subscription-plans | feat(subscription-plans): plans per collar, stripe checkout and receipts | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2c812d9](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2c812d9) | feat(subscription-plans): contract plans per collar and pay with stripe | Covers US-34, US-35 and TS-10: collars times unit price plus the annual plan fee, terms acceptance, Stripe Checkout, activation after payment, a PDF receipt or quote, and cancellation. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8c7146e](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8c7146e) | feat(subscription-plans): add plan, quote and subscription adapters | Every amount comes from the API; the collar unit price falls back to devices cost over head count until the API sends it. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/f3178b6](https://github.com/five-smart-farm-creators/ichu-web-app/commit/f3178b6) | refactor(shared): share the pdf libraries and expose the account email | The payment receipt needs both, without another context reading IAM services or loading jsPDF twice. | 2026-11-12 |
| ichu-web-app | `feature/subscription-plans` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/c7d4cf5](https://github.com/five-smart-farm-creators/ichu-web-app/commit/c7d4cf5) | feat(iam): change the account password | Firebase requires a recent sign-in, so the current password reauthenticates the session first; the form never keeps the passwords after submitting. | 2026-11-12 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9093d06](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9093d06) | Merge pull request #12 from five-smart-farm-creators/feature/dashboard-analytics | feat(dashboard-analytics): herd dashboard, trends and executive reports | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/756db12](https://github.com/five-smart-farm-creators/ichu-web-app/commit/756db12) | feat(dashboard-analytics): show herd indicators, trends and reports | Covers US-29 to US-31, US-49, US-52 and US-53: My herd becomes the home page, every indicator shows its formula or why it is unavailable, and charts offer a data table. | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/72fc308](https://github.com/five-smart-farm-creators/ichu-web-app/commit/72fc308) | feat(dashboard-analytics): add indicator, trend and report adapters | Lot statistics, moving averages and attack rates are pure domain functions; the API values stay authoritative when both exist. | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/da1aa21](https://github.com/five-smart-farm-creators/ichu-web-app/commit/da1aa21) | feat(shared): expose lot members and upcoming work through acl facades | The dashboard and lot trends read them without importing another context's internals. | 2026-11-11 |
| ichu-web-app | `feature/dashboard-analytics` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9d83d72](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9d83d72) | feat(shared): add bar charts and blob downloads | Daily case counts read better as bars, and the executive report CSV arrives as a file from the API. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/98cc952](https://github.com/five-smart-farm-creators/ichu-web-app/commit/98cc952) | Merge pull request #11 from five-smart-farm-creators/feature/health-and-planning | feat(planning): clinical history and health planning | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/77a713e](https://github.com/five-smart-farm-creators/ichu-web-app/commit/77a713e) | feat(operations-monitoring): keep the clinical history of each animal | Covers US-23 and US-24: field events and clinical interventions with an idempotent operation id, a care summary with latest values, pending alerts and the current withdrawal, and a PDF clinical report. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b398a8c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b398a8c) | feat(planning): plan campaigns, calendar work and withdrawal periods | Covers US-26, US-27, US-41, US-50 and US-51: month calendar with reminders and overdue work, campaigns with their activities, applications, follow-ups and withdrawal periods. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7db1bd3](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7db1bd3) | feat(planning): add campaign, activity and withdrawal adapters | Campaign status, overdue activities and withdrawal state are pure domain rules over dates. | 2026-11-11 |
| ichu-web-app | `feature/health-and-planning` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/5b0ad05](https://github.com/five-smart-farm-creators/ichu-web-app/commit/5b0ad05) | refactor(shared): share bounded concurrency and date-time input | Planning needs both, and a context may not import another context's application code. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b65fa19](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b65fa19) | Merge pull request #10 from five-smart-farm-creators/feature/operations-monitoring | feat(operations-monitoring): herd monitoring, alerts and geofences | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fc48c4](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8fc48c4) | refactor(operations-monitoring): draw geofences on openstreetmap | Vertices are draggable markers because the editor no longer relies on a vendor drawing library; dragged positions are read back before saving. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/8e31c18](https://github.com/five-smart-farm-creators/ichu-web-app/commit/8e31c18) | refactor(shared): load leaflet maps instead of google maps | Google Maps requires a billing account; Leaflet with OpenStreetMap tiles is free, needs no key and still loads only when a map is shown. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/db961e2](https://github.com/five-smart-farm-creators/ichu-web-app/commit/db961e2) | feat(operations-monitoring): monitor the herd, alerts and grazing zones | Covers US-13 to US-17, US-19 and US-20: herd overview, per-animal history with charts and statistics, alert queue with acknowledgement, thresholds, and geofences drawn on Google Maps. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2eb3560](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2eb3560) | feat(operations-monitoring): add telemetry, alert and geofence adapters | Statistics over the loaded readings (mean, deviation, share outside the threshold band) are pure domain functions. | 2026-11-11 |
| ichu-web-app | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2ffb50b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2ffb50b) | feat(shared): load google maps and line charts on demand | Maps boots through Google's ready callback because the script load event can fire before the API is usable; both libraries stay out of the initial bundle. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/04c8508](https://github.com/five-smart-farm-creators/ichu-web-app/commit/04c8508) | Merge pull request #9 from five-smart-farm-creators/feature/cattle-and-devices | feat(cattle-information): herd, lots and iot devices with excel and pdf export | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0877476](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0877476) | feat(iot-assets): manage devices, water troughs and edge gateways | Covers US-10 to US-12 and US-54: register collars and water controllers, assign and release them, track battery and communication, set trough temperature ranges, and register or revoke gateways whose key is shown once. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/cada385](https://github.com/five-smart-farm-creators/ichu-web-app/commit/cada385) | feat(cattle-information): expose lot summaries to other contexts | — | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/caf1cf1](https://github.com/five-smart-farm-creators/ichu-web-app/commit/caf1cf1) | feat(cattle-information): manage the herd inventory, profiles and lots | Covers US-06 to US-09 with real API data: register, search and page cattle, edit, change life stage, record exits, and group animals in lots. | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8ab58](https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8ab58) | feat(cattle-information): add cattle and lot api adapters | — | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2cd12b5](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2cd12b5) | feat(shared): translate the paginator and the date picker | — | 2026-11-11 |
| ichu-web-app | `feature/cattle-and-devices` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b8bf830](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b8bf830) | feat(shared): download tables as excel or pdf | Ranch staff take herd and device lists to meetings and audits; the libraries load only when a download starts, so the first page stays light. | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/632fd7c](https://github.com/five-smart-farm-creators/ichu-web-app/commit/632fd7c) | Merge pull request #8 from five-smart-farm-creators/feature/iam-workspace | feat(iam): account and herd-advisory pages with ranch access codes | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/7b497e9](https://github.com/five-smart-farm-creators/ichu-web-app/commit/7b497e9) | test(iam): load ranches after the account in the stale-user case | — | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/3190a01](https://github.com/five-smart-farm-creators/ichu-web-app/commit/3190a01) | feat(iam): request and decide herd advisories by ranch | Veterinarians request access after confirming the ranch found by its code; managers review the current ranch's requests, grant with a scope and end date, reject or revoke (US-04, US-05, US-39). | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/dcad8bd](https://github.com/five-smart-farm-creators/ichu-web-app/commit/dcad8bd) | feat(iam): show ranches, access codes and the professional profile | Ranches appear by name with the code a manager shares; veterinarians complete their profile with Material fields (US-03). | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/22ae075](https://github.com/five-smart-farm-creators/ichu-web-app/commit/22ae075) | feat(shared): add localized dates and a confirmation dialog | — | 2026-11-11 |
| ichu-web-app | `feature/iam-workspace` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/736ea75](https://github.com/five-smart-farm-creators/ichu-web-app/commit/736ea75) | feat(iam): find a ranch by its access code | Veterinarians identify a ranch with the code its manager shares (US-39); ranch access now carries the name, region, district and, for managers, the code. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b458540](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b458540) | Merge pull request #7 from five-smart-farm-creators/feature/app-foundation | feat(shared): application foundation with i18n, shell and v0.4.0 iam | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0832831](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0832831) | feat(shared): add the application shell and translated page titles | Authenticated pages share Material navigation, the ranch selector and a footer with the terms; titles and meta tags follow the report's SEO table. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/32de4af](https://github.com/five-smart-farm-creators/ichu-web-app/commit/32de4af) | feat(iam): publish the current ranch to other contexts | Other bounded contexts read the selected ranch through this facade instead of IAM internals. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/22af0b5](https://github.com/five-smart-farm-creators/ichu-web-app/commit/22af0b5) | refactor(iam): sign in with firebase only and scope advisories by ranch | The agreed contract sends the Firebase ID token as a bearer token, so the password no longer reaches the API. Herd advisories follow the v0.4.0 routes under the ranch, and the direct grant is removed because it required a veterinarian identifier that a manager cannot know. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/463a5be](https://github.com/five-smart-farm-creators/ichu-web-app/commit/463a5be) | feat(shared): map api problem details and send the interface language | Screens need the stable error code and the title the API already localizes through Accept-Language. | 2026-11-11 |
| ichu-web-app | `feature/app-foundation` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/b7e5041](https://github.com/five-smart-farm-creators/ichu-web-app/commit/b7e5041) | feat(i18n): add english and spanish runtime translations | English stays the default; the choice persists in the browser and updates the document language and description. | 2026-11-11 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/3c5621f](https://github.com/five-smart-farm-creators/ichu-web-app/commit/3c5621f) | Merge pull request #4 from five-smart-farm-creators/feature/iam | feat(iam): add account access and authentication | 2026-11-07 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0883f2b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0883f2b) | fix(iam): harden session lifecycle and request handling | — | 2026-11-06 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/757222b](https://github.com/five-smart-farm-creators/ichu-web-app/commit/757222b) | feat(iam): add Firebase authentication and account API adapters | — | 2026-11-06 |
| ichu-web-app | `feature/iam` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/9fb8026](https://github.com/five-smart-farm-creators/ichu-web-app/commit/9fb8026) | build(web): configure application foundation and runtime settings | — | 2026-11-06 |
| ichu-web-app | `feature/contribution-standards` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/0b3b1b8](https://github.com/five-smart-farm-creators/ichu-web-app/commit/0b3b1b8) | chore: initial commit | — | 2026-10-30 |
| ichu-mobile-app | `feature/backend-contract-alignment` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/abb688e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/abb688e) | Merge pull request #24 from five-smart-farm-creators/feature/backend-contract-alignment | Align mobile clients with backend contracts | 2026-11-14 |
| ichu-mobile-app | `feature/backend-contract-alignment` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4eed777](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/4eed777) | feat: align mobile clients with backend contracts | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/33417f9](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/33417f9) | Merge pull request #23 from five-smart-farm-creators/feature/tasks-reminders-waterers | Feature/tasks reminders waterers | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440) | feat(operations-monitoring): integrate waterer navigation | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cbfe03e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cbfe03e) | feat(operations-monitoring): add waterer list and detail views | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a43979a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a43979a) | feat(operations-monitoring): add session-bound waterer reads | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/53035d6](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/53035d6) | test(operations-monitoring): add waterer api contract coverage | — | 2026-11-14 |
| ichu-mobile-app | `feature/tasks-reminders-waterers` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e8f52a4](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e8f52a4) | feat(operations-monitoring): add water history query validation | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1ddf4ea](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1ddf4ea) | Merge pull request #22 from five-smart-farm-creators/feature/edge-alerts-notifications | feat(operations-monitoring): add Edge Gateway alert view | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/04be18d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/04be18d) | chore: merge develop into edge alerts notifications | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d) | test(operations-monitoring): cover edge alert route integration | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cc3d8d7](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cc3d8d7) | test(operations-monitoring): cover edge alert page states | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e923ba5](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e923ba5) | test(operations-monitoring): cover edge read session boundaries | — | 2026-11-14 |
| ichu-mobile-app | `feature/edge-alerts-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/06cfd2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/06cfd2d) | test(operations-monitoring): verify edge alert response mapping | — | 2026-11-14 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/58b6288](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/58b6288) | Merge pull request #21 from five-smart-farm-creators/feature/offline-field-record-sync | feat(operations-monitoring): synchronize offline field records | 2026-11-13 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548) | feat(operations-monitoring): synchronize pending field records | — | 2026-11-13 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5d10b2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5d10b2d) | feat(operations-monitoring): add authorized mobile sync transport | — | 2026-11-13 |
| ichu-mobile-app | `feature/offline-field-record-sync` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/c70b16a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/c70b16a) | feat(operations-monitoring): persist field sync decisions safely | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/baf4732](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/baf4732) | Merge pull request #20 from five-smart-farm-creators/feature/field-offline-records | feat(operations-monitoring): integrate offline field records | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8099bf7](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8099bf7) | feat(operations-monitoring): wire offline field records into app | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/37e6d5e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/37e6d5e) | test(operations-monitoring): cover localized field record page | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/115566d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/115566d) | test(operations-monitoring): verify offline field record service | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0e57c02](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0e57c02) | test(operations-monitoring): add in-memory field record repository | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d60f274](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d60f274) | test(operations-monitoring): cover preferences persistence | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/293a477](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/293a477) | test(operations-monitoring): cover field record domain rules | — | 2026-11-13 |
| ichu-mobile-app | `feature/field-offline-records` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7d4120d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7d4120d) | test(iam): verify account id in authorized ranch context | — | 2026-11-13 |
| ichu-mobile-app | `feature/historical-telemetry` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3d0e954](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3d0e954) | Merge pull request #19 from five-smart-farm-creators/feature/historical-telemetry | feat(operations-monitoring): add historical telemetry | 2026-11-13 |
| ichu-mobile-app | `feature/historical-telemetry` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/855409a](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/855409a) | feat(operations-monitoring): present paginated telemetry history | — | 2026-11-13 |
| ichu-mobile-app | `feature/historical-telemetry` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9e25548](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9e25548) | test(operations-monitoring): verify historical telemetry REST mapping | — | 2026-11-13 |
| ichu-mobile-app | `feature/historical-telemetry` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e9db620](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e9db620) | feat(operations-monitoring): add historical telemetry contract | — | 2026-11-13 |
| ichu-mobile-app | `bugfix/cattle-management-wiring` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d919c9c](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d919c9c) | Merge pull request #18 from five-smart-farm-creators/bugfix/cattle-management-wiring | fix(cattle-information): wire management service into app | 2026-11-13 |
| ichu-mobile-app | `bugfix/cattle-management-wiring` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/91f457e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/91f457e) | fix(cattle-information): wire management service into app | — | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f4beb37](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f4beb37) | Merge pull request #17 from five-smart-farm-creators/feature/ranch-administration-ready | feat(iam): integrate ranch advisory flows | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a040eb6](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a040eb6) | feat(iam): integrate ranch advisory flows | — | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cff299e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/cff299e) | test: repository test updated with iam account authentication | — | 2026-11-13 |
| ichu-mobile-app | `feature/ranch-administration-ready` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9d34b15](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9d34b15) | test: unit tests for herd advisory | — | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/65cf851](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/65cf851) | Merge pull request #16 from five-smart-farm-creators/feature/cattle-management | feat(cattle-information): add animal management | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358) | feat(cattle-information): add animal management screens | List and profile pages show write actions only with an optional management service and a manage grant, so current app composition is unchanged until integration. | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9da6bc3](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9da6bc3) | feat(cattle-information): coordinate animal management requests | One write runs at a time and its result is dropped when the ranch context changes before it completes. | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a7e7c41](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a7e7c41) | feat(cattle-information): send version-checked animal writes | Writes reuse the guarded transport, are never retried because the API has no idempotency key, and report an unknown outcome once a request was sent. | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e30f56d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e30f56d) | feat(cattle-information): add animal management contracts | Mirror the server's ear tag, birth, stage and exit rules so invalid writes are refused locally, and add localized messages for write failures. | 2026-11-13 |
| ichu-mobile-app | `feature/cattle-management` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/85ed0d1](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/85ed0d1) | feat(iam): expose server-issued manage grant on ranch context | Cattle management needs a server-issued hint to decide which write actions to show without inferring permission from the account role. | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/82de673](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/82de673) | Merge pull request #15 from five-smart-farm-creators/feature/operations-alert-actions | feat(operations-monitoring): add cloud alert acknowledgement | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f9a5278](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f9a5278) | feat(operations-monitoring): add cloud alert acknowledgement | — | 2026-11-13 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2985132](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2985132) | feat(operations-monitoring): merge ranch alerts (#14) | feat(operations-monitoring): add authorized ranch alerts | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a8ce581](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a8ce581) | feat(operations-monitoring): guard ranch alert navigation | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/63c8b22](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/63c8b22) | feat(operations-monitoring): add accessible alert event views | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ee2b812](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ee2b812) | feat(operations-monitoring): isolate alert query lifecycles | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/276fd26](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/276fd26) | feat(operations-monitoring): fetch authorized ranch alert pages | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/55ee6cc](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/55ee6cc) | feat(operations-monitoring): define paginated ranch alert reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/96d522c](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/96d522c) | feat(operations-monitoring): merge latest telemetry reads (#13) | feat(operations-monitoring): add authorized latest telemetry reads | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1d31f17](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1d31f17) | feat(operations-monitoring): guard animal monitoring navigation | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5277f17](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/5277f17) | feat(operations-monitoring): add accessible monitoring snapshots | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b255a9d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b255a9d) | feat(operations-monitoring): isolate latest summary lifecycles | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1dd7522](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/1dd7522) | feat(operations-monitoring): adapt authorized latest telemetry reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9bc16da](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9bc16da) | feat(operations-monitoring): add latest observation contracts | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d2b5342](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d2b5342) | feat(cattle-information): merge authorized animal reads (#12) | feat(cattle-information): add authorized animal read views | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/12ed557](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/12ed557) | feat(cattle-information): guard selected-ranch animal navigation | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ce92a29](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ce92a29) | feat(cattle-information): add accessible animal read views | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e8aa09c](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e8aa09c) | feat(cattle-information): isolate animal query lifecycles | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/884cae0](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/884cae0) | feat(cattle-information): adapt ranch-scoped animal reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/05d0abe](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/05d0abe) | feat(iam): expose session-bound authorized ranch context | — | 2026-11-12 |
| ichu-mobile-app | `feature/operations-alert-actions` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8999c86](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8999c86) | feat(cattle-information): add read-only animal contracts | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/39eb97f](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/39eb97f) | Merge pull request #11 from five-smart-farm-creators/feature/iam-ranch-selection | feat(iam): add authorized mobile ranch selection | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a2bed33](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a2bed33) | feat(iam): add accessible authorized ranch selection screens | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/19533fb](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/19533fb) | feat(iam): bind explicit ranch selection to validated sessions | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-ranch-selection` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9ac2e83](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/9ac2e83) | feat(iam): validate authorized ranch metadata and expiry | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fa84dad](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fa84dad) | Merge pull request #10 from five-smart-farm-creators/feature/iam-professional-profile | feat(iam): add read-only mobile professional profiles | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/81a1c1f](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/81a1c1f) | feat(iam): add accessible read-only mobile profile screens | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/73e5bdb](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/73e5bdb) | feat(iam): isolate profile reads within validated sessions | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3746246](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3746246) | feat(iam): add authenticated own-profile read adapters | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d3d8463](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/d3d8463) | fix(iam): restrict mobile professional profiles to reads | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-professional-profile` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/47f5f90](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/47f5f90) | feat(iam): define own-account professional profile contracts | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/196f80d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/196f80d) | Merge pull request #9 from five-smart-farm-creators/feature/iam-registration | feat(iam): add verified mobile account registration | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b80924](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b80924) | feat(iam): add localized account registration and verification flows | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f40b65c](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f40b65c) | feat(iam): coordinate verified registration and safe recovery | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fea6555](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fea6555) | feat(iam): add secure account creation and reconciliation adapters | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8791a8d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8791a8d) | feat(iam): add isolated native registration and verification | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-registration` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ae00b64](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ae00b64) | feat(iam): define backend-aligned account registration contracts | — | 2026-11-12 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7170858](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/7170858) | Merge pull request #8 from five-smart-farm-creators/feature/iam-authentication | feat(iam): add native mobile authentication | 2026-11-11 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/23c307b](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/23c307b) | fix(iam): preserve cleanup and honor backend access decisions | — | 2026-11-11 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/db1c059](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/db1c059) | feat(iam): add localized authentication screens and guarded routes | — | 2026-11-11 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a9cdadc](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/a9cdadc) | feat(iam): coordinate verified sessions and safe sign-out | — | 2026-11-11 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e1908f5](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/e1908f5) | feat(iam): add native Firebase and secure account API adapters | — | 2026-11-11 |
| ichu-mobile-app | `feature/iam-authentication` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/95468b3](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/95468b3) | feat(iam): define identity and account validation contracts | — | 2026-11-11 |
| ichu-mobile-app | `feature/mobile-foundation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/c34ea3d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/c34ea3d) | Merge pull request #7 from five-smart-farm-creators/feature/mobile-foundation | feat(shared): add ICHU mobile foundation | 2026-11-11 |
| ichu-mobile-app | `feature/mobile-foundation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b56997](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/8b56997) | feat(iam): add branded public mobile preview and terms | — | 2026-11-11 |
| ichu-mobile-app | `feature/mobile-foundation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/093dd82](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/093dd82) | feat(i18n): persist device language selection with safe fallbacks | — | 2026-11-11 |
| ichu-mobile-app | `feature/mobile-foundation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3ee9073](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/3ee9073) | build(shared): bundle brand assets and localization catalogs | — | 2026-11-11 |
| ichu-mobile-app | `feature/mobile-foundation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/85120c1](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/85120c1) | feat(shared): validate mobile API build configuration | — | 2026-11-11 |
| ichu-mobile-app | `feature/documentation` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ecd7add](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/ecd7add) | chore: initialize Flutter app for Android and iOS | — | 2026-11-06 |
| ichu-edge-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ba444a8](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ba444a8) | Merge pull request #13 from five-smart-farm-creators/feature/methane-alerts | feat(monitoring): raise methane alerts and escalate to critical levels | 2026-11-14 |
| ichu-edge-service | `feature/methane-alerts` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/86cc9b0](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/86cc9b0) | feat(monitoring): raise methane alerts and escalate to critical levels | — | 2026-11-14 |
| ichu-edge-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4e4473d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4e4473d) | Merge pull request #12 from five-smart-farm-creators/feature/heart-rate-and-methane | feat(monitoring): accept heart rate and methane index readings | 2026-11-14 |
| ichu-edge-service | `feature/heart-rate-and-methane` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/112eaa9](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/112eaa9) | feat(monitoring): accept heart rate and methane index readings | — | 2026-11-14 |
| ichu-edge-service | `feature/local-e2e-guide` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f) | docs: add a local end-to-end demo guide with troubleshooting | — | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fb5ad72](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fb5ad72) | Merge pull request #10 from five-smart-farm-creators/feature/collar-simulator | feat(tools): add a collar simulator for local end-to-end tests | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fe94df5](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/fe94df5) | docs: explain how to run the collar simulator | — | 2026-11-13 |
| ichu-edge-service | `feature/collar-simulator` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ecb5cd0](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/ecb5cd0) | feat(tools): add a collar simulator for local end-to-end tests | — | 2026-11-13 |
| ichu-edge-service | `feature/measurement-validity` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0322f28](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0322f28) | Merge pull request #9 from five-smart-farm-creators/feature/measurement-validity | feat(monitoring): accept per-field sensor failures and gps accuracy | 2026-11-12 |
| ichu-edge-service | `feature/measurement-validity` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3576156](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3576156) | feat(monitoring): accept per-field sensor failures and gps accuracy | — | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/52e3517](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/52e3517) | Merge pull request #8 from five-smart-farm-creators/feature/device-assignments | feat(monitoring): refresh collar assignments from the cloud | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4445f69](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4445f69) | feat(iam): register cloud collars from the command line | The cloud generates collar ids, so the edge needs a way to register them besides the development seed; the key comes from DEVICE_API_KEY and is never printed. | 2026-11-12 |
| ichu-edge-service | `feature/device-assignments` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0866d1a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0866d1a) | feat(monitoring): refresh collar assignments from the cloud | Only the development seed told the edge which lot and life stage each collar serves, so collars registered in the cloud raised no alerts. The cloud list now replaces the local assignments on every synchronization. | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e99794b](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e99794b) | Merge pull request #7 from five-smart-farm-creators/feature/sync-worker | feat(monitoring): add the periodic synchronizer command | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/515eaac](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/515eaac) | feat(monitoring): add the periodic synchronizer command | Readings only reached the cloud on a manual request. The command runs every SYNC_INTERVAL_SECONDS and backs off while the cloud is down or waking up. | 2026-11-12 |
| ichu-edge-service | `feature/sync-worker` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d3a7730](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d3a7730) | feat(monitoring): retry conflicts and isolate refused batches | The cloud answers a transient race with Conflict, and one invalid entry made it refuse the whole batch. Entries now get five attempts, and a refused batch is split until the invalid entry is alone. | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3c5b00a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3c5b00a) | Merge pull request #6 from five-smart-farm-creators/feature/cloud-configuration | refactor(config): derive the gateway id from the issued key | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e644e5b](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/e644e5b) | ci: run the test suite on pull requests | — | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/6cd0d5f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/6cd0d5f) | build(persistence): run sqlite in wal mode | Readers keep working while another process writes, which the periodic synchronizer needs. | 2026-11-12 |
| ichu-edge-service | `feature/cloud-configuration` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0191d26](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0191d26) | refactor(config): derive the gateway id from the issued key | The backend issues keys as {gatewayId}.{secret}, so a separate EDGE_GATEWAY_ID could drift from the key. Production also requires an https cloud URL because the key travels in a header. | 2026-11-12 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7b3f6b3](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7b3f6b3) | Merge pull request #2 from five-smart-farm-creators/feature/telemetry-monitoring | feat(monitoring): add telemetry ingestion, local alerts and cloud sync | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/12eb506](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/12eb506) | test(monitoring): cover cloud synchronization outcomes | — | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66) | feat(monitoring): ingest telemetry and sync pending records | Readings raise deduplicated local alerts and are kept until the ICHU cloud confirms each entry, so nothing is lost while the ranch is offline. | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b9654bd](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b9654bd) | feat(monitoring): evaluate thresholds and geofences at the edge | Geofence distance uses a local planar projection, accurate at ranch scale. | 2026-11-07 |
| ichu-edge-service | `feature/telemetry-monitoring` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7e5620d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7e5620d) | feat(monitoring): add telemetry reading and alert domain model | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b18b590](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b18b590) | Merge pull request #1 from five-smart-farm-creators/feature/device-authentication | feat(iam): add device authentication | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/5240f7d](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/5240f7d) | feat(iam): add device aggregate with salted api credentials | — | 2026-11-07 |
| ichu-edge-service | `feature/device-authentication` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3a34ee1](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/3a34ee1) | build(config): add environment settings and shared sqlite database | — | 2026-11-07 |

##### Pruebas de aceptación BDD (Gherkin)

Los escenarios de aceptación de la API central están escritos en Gherkin y se ejecutan con Reqnroll dentro del proyecto de pruebas de integración, contra la API levantada en memoria y una base PostgreSQL de prueba. Cada archivo `.feature` lleva la etiqueta de la historia del Capítulo III que verifica. El código corresponde a la rama `develop` en el commit [https://github.com/five-smart-farm-creators/ichu-web-service/commit/e17e23a](https://github.com/five-smart-farm-creators/ichu-web-service/commit/e17e23a).

| Bounded Context | Archivo | Historia | Escenarios |
|---|---|---|---|
| Iam | `RequestAdvisoryAccessWithAccessCode.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/Iam/RequestAdvisoryAccessWithAccessCode.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/Iam/RequestAdvisoryAccessWithAccessCode.feature)) | US-39 | 1 |
| OperationsMonitoring | `DefinePermittedGrazingZones.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/DefinePermittedGrazingZones.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/DefinePermittedGrazingZones.feature)) | US-15 | 3 |
| OperationsMonitoring | `QueryAnimalBiometricHistory.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/QueryAnimalBiometricHistory.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/QueryAnimalBiometricHistory.feature)) | US-14 | 6 |
| OperationsMonitoring | `QueryReproductiveHistory.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/QueryReproductiveHistory.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/QueryReproductiveHistory.feature)) | US-45 | 1 |
| OperationsMonitoring | `ReceiveAlertForLeavingPermittedArea.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ReceiveAlertForLeavingPermittedArea.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ReceiveAlertForLeavingPermittedArea.feature)) | US-17 | 2 |
| OperationsMonitoring | `ReceiveHealthAnomalyAlert.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ReceiveHealthAnomalyAlert.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ReceiveHealthAnomalyAlert.feature)) | US-16 | 5 |
| OperationsMonitoring | `RecordHealthEventDuringFieldWork.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/RecordHealthEventDuringFieldWork.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/RecordHealthEventDuringFieldWork.feature)) | US-21 | 2 |
| OperationsMonitoring | `SynchronizeEdgeNodeWithCentralApi.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/SynchronizeEdgeNodeWithCentralApi.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/SynchronizeEdgeNodeWithCentralApi.feature)) | TS-06 | 2 |
| OperationsMonitoring | `ValidateAndPersistSynchronizedRecords.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ValidateAndPersistSynchronizedRecords.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/OperationsMonitoring/ValidateAndPersistSynchronizedRecords.feature)) | TS-07 | 8 |
| Planning | `QueryCurrentNutritionPlan.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/Planning/QueryCurrentNutritionPlan.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/Planning/QueryCurrentNutritionPlan.feature)) | US-46 | 1 |
| SubscriptionPlans | `ComparePlansAndEstimateCost.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/SubscriptionPlans/ComparePlansAndEstimateCost.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/SubscriptionPlans/ComparePlansAndEstimateCost.feature)) | US-35 | 4 |
| SubscriptionPlans | `StartPlanSubscription.feature` ([https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/SubscriptionPlans/StartPlanSubscription.feature](https://github.com/five-smart-farm-creators/ichu-web-service/blob/e17e23aae7250a0053e5fe276b7abd295e1c7216/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests/Features/SubscriptionPlans/StartPlanSubscription.feature)) | US-34 | 4 |

<details>
<summary><code>RequestAdvisoryAccessWithAccessCode.feature</code> (US-39)</summary>

```gherkin
@US-39
Feature: Request advisory access to a ranch with its access code
  As a veterinarian, I want to find a ranch by the access code that its manager shares,
  so that I can request advisory access without knowing the ranch identifier.

  Background:
    Given a verified ranch manager with a ranch

  Scenario: A veterinarian with a complete profile finds the ranch by its code and requests advisory access
    Given a veterinarian with a complete profile
    When the veterinarian looks up the ranch with the access code of the ranch manager
    Then the request returns status 200
    And the response has:
      | field    | value     |
      | ranchId  | <ranch>   |
      | name     | Los Andes |
      | region   | Cusco     |
      | district | Urubamba  |
    When the veterinarian requests advisory access to the ranch found by its code
    Then the request returns status 201
    And the response has:
      | field  | value   |
      | status | Pending |
    When the ranch manager lists the herd advisories of the ranch
    Then the response lists 1 items
    And the herd advisory of the veterinarian has:
      | field  | value   |
      | status | Pending |
```

</details>

<details>
<summary><code>DefinePermittedGrazingZones.feature</code> (US-15)</summary>

```gherkin
@US-15
Feature: Define the permitted grazing zones
  As a livestock administrator, I want to delimit the permitted geofences of my farm,
  so that the system can determine when cattle are outside them.

  Background:
    Given a ranch manager with monitored cattle
    And a lot "North pasture" exists in the ranch

  Scenario: A closed area of at least three vertices is saved for a lot and reaches the edge gateway
    When the ranch manager defines the geofence "North boundary" for the lot "North pasture" with the boundary:
      | latitude | longitude |
      | -13.50   | -72.10    |
      | -13.50   | -72.09    |
      | -13.49   | -72.09    |
      | -13.49   | -72.10    |
    Then the request returns status 201
    And the response has:
      | field | value           |
      | name  | North boundary  |
      | lotId | <North pasture> |
    When the edge gateway reads its monitoring rules
    Then the monitoring rules include the geofence "North boundary"

  Scenario: A boundary whose sides cross is refused and nothing is stored
    When the ranch manager defines the geofence "Crossing boundary" for the lot "North pasture" with the boundary:
      | latitude | longitude |
      | -13.50   | -72.10    |
      | -13.46   | -72.06    |
      | -13.50   | -72.06    |
      | -13.48   | -72.09    |
    Then the request is refused with status 400 and code "OperationsMonitoring.GeofenceBoundaryCrossing"
    When the ranch manager lists the geofences of the ranch
    Then the response lists 0 items

  Scenario: A boundary with fewer than three vertices is refused
    When the ranch manager defines the geofence "Segment" for the lot "North pasture" with the boundary:
      | latitude | longitude |
      | -13.50   | -72.10    |
      | -13.49   | -72.09    |
    Then the request is refused with status 400 and code "OperationsMonitoring.GeofenceVertexCount"
```

</details>

<details>
<summary><code>QueryAnimalBiometricHistory.feature</code> (US-14)</summary>

```gherkin
@US-14
Feature: Query the biometric history of cattle
  As a veterinarian, I want to review the temperature, activity and rumination of cattle over a period,
  so that my diagnosis rests on data instead of a single observation.

  Background:
    Given a ranch manager with monitored cattle

  Scenario: An authorized veterinarian reads the valid readings of the period with units and capture time
    Given a veterinarian with a valid authorization over the ranch
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    And the veterinarian requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the response has:
      | field      | value |
      | totalCount | 1     |
    And the telemetry item "first" has:
      | field                  | value           |
      | recordedAt             | <time of first> |
      | bodyTemperature.value  | 38.6            |
      | bodyTemperature.unit   | celsius         |
      | bodyTemperature.status | Valid           |

  Scenario: Rumination is reported when a validated measurement exists
    Given a veterinarian with a valid authorization over the ranch
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    And the reading "first" also reports rumination of 420 minutes
    When the edge gateway synchronizes its pending records
    And the veterinarian requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the telemetry item "first" has:
      | field                    | value   |
      | ruminationMinutes.value  | 420     |
      | ruminationMinutes.unit   | minutes |
      | ruminationMinutes.status | Valid   |

  Scenario: Rumination is marked absent without an invented value when no measurement exists
    Given a veterinarian with a valid authorization over the ranch
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    And the veterinarian requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the telemetry item "first" has:
      | field                    | value  |
      | ruminationMinutes.status | Absent |
      | ruminationMinutes.value  | null   |

  Scenario: The veterinarian reads the alerts and clinical events of the cattle next to its readings
    Given the ranch has the fever threshold configured
    And a veterinarian with a valid authorization over the ranch
    And the edge gateway holds a reading "fever" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "fever alert" citing the reading "fever"
    When the edge gateway synchronizes its pending records
    And the ranch manager records the clinical intervention "vaccination" of type "Vaccination" for the cattle "monitored cattle" with product "Foot-and-mouth vaccine" and dose "2 ml"
    And the veterinarian lists the alerts of the ranch
    Then the alert "fever alert" has:
      | field  | value   |
      | status | Pending |
    When the veterinarian requests the livestock operations of the cattle "monitored cattle" for the last 1 days
    Then the response lists 1 items
    And the operation "vaccination" has:
      | field      | value                  |
      | isClinical | true                   |
      | product    | Foot-and-mouth vaccine |

  Scenario: A period longer than the retained data returns the oldest retained reading
    Given a veterinarian with a valid authorization over the ranch
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    And the veterinarian requests the telemetry of the cattle "monitored cattle" for the last 730 days
    Then the response has:
      | field                    | value           |
      | oldestRetainedRecordedAt | <time of first> |
      | totalCount               | 1               |

  Scenario: A revoked authorization rejects the history query
    Given a veterinarian with a valid authorization over the ranch
    When the ranch owner revokes the authorization of the veterinarian
    And the veterinarian requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the request is refused with status 403 and code "OperationsMonitoring.Forbidden"
```

</details>

<details>
<summary><code>QueryReproductiveHistory.feature</code> (US-45)</summary>

```gherkin
@US-45
Feature: Query the reproductive history of a female
  As a veterinarian, I want to review the breeding services, pregnancies and calvings of a female,
  so that my reproductive decisions rest on its recorded history.

  Background:
    Given a ranch manager with monitored cattle
    And a veterinarian with a valid authorization over the ranch

  Scenario: A veterinarian reads a confirmed pregnancy after a service and a calving
    When the ranch manager records the breeding service "first service" for the cattle "monitored cattle" 200 days ago with sire "Bull 07"
    And the ranch manager records the pregnancy diagnosis "pregnancy check" for the cattle "monitored cattle" 180 days ago with result "Pregnant"
    And the ranch manager records the calving "calving" for the cattle "monitored cattle" 10 days ago
    And the veterinarian requests the reproductive history of the cattle "monitored cattle"
    Then the request returns status 200
    And the response has:
      | field                | value      |
      | sex                  | Female     |
      | lifeStage            | MilkingCow |
      | hasHistory           | true       |
      | pregnanciesConfirmed | 1          |
      | servicesPerPregnancy | 1          |
```

</details>

<details>
<summary><code>ReceiveAlertForLeavingPermittedArea.feature</code> (US-17)</summary>

```gherkin
@US-17
Feature: Receive an alert when cattle leave the permitted area
  As a livestock administrator, I want to be alerted when cattle leave their assigned geofence,
  so that I reduce the risk of cattle rustling or loss.

  Background:
    Given a ranch manager with monitored cattle
    And a lot "North pasture" exists in the ranch
    And the cattle "monitored cattle" belongs to the lot "North pasture"
    And the lot "North pasture" has the geofence "North boundary"

  Scenario: Cattle outside its geofence raises a security alert with its position and distance to the boundary
    Given the edge gateway holds a reading "outside" from the collar "monitored collar" at latitude -13.52 and longitude -72.12
    And the edge gateway holds a geofence alert "exit" citing the reading "outside" at 12.5 meters from the boundary of the geofence "North boundary"
    When the edge gateway synchronizes its pending records
    Then the entry "exit" is "Accepted"
    When the ranch manager lists the alerts of the ranch
    Then the alert "exit" has:
      | field                    | value              |
      | type                     | Geofence           |
      | status                   | Pending            |
      | cattleId                 | <monitored cattle> |
      | geofenceId               | <North boundary>   |
      | latitude                 | -13.52             |
      | longitude                | -72.12             |
      | distanceToBoundaryMeters | 12.5               |
      | raisedAt                 | <time of outside>  |

  Scenario: The return to the geofence closes the alert and keeps the total time outside
    Given the edge gateway holds a reading "outside" from the collar "monitored collar" at latitude -13.52 and longitude -72.12
    And the edge gateway holds a geofence alert "exit" citing the reading "outside" at 12.5 meters from the boundary of the geofence "North boundary"
    When the edge gateway synchronizes its pending records
    And the edge gateway records the return to the geofence of the alert "exit" as "return"
    And the edge gateway synchronizes its pending records
    Then the entry "return" is "Accepted"
    When the ranch manager lists the alerts of the ranch
    Then the alert "exit" has:
      | field     | value            |
      | clearedAt | <time of return> |
    And the exit duration of the alert "exit" equals the time from its raising to its return
```

</details>

<details>
<summary><code>ReceiveHealthAnomalyAlert.feature</code> (US-16)</summary>

```gherkin
@US-16
Feature: Receive an alert for a health anomaly
  As a livestock administrator, I want to be alerted when the temperature or activity of cattle deviates,
  so that I can review the cattle and request professional care when needed.

  Background:
    Given a ranch manager with monitored cattle

  Scenario: The alert carries the cattle, the value, the threshold, the reading and the capture time
    Given the ranch has the fever threshold configured
    And the edge gateway holds a reading "fever" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "fever alert" citing the reading "fever"
    When the edge gateway synchronizes its pending records
    Then the entry "fever alert" is "Accepted"
    When the ranch manager lists the alerts of the ranch
    Then the alert "fever alert" has:
      | field             | value              |
      | cattleId          | <monitored cattle> |
      | type              | Temperature        |
      | status            | Pending            |
      | detectedValue     | 40.2               |
      | thresholdMinValue | 37.5               |
      | thresholdMaxValue | 39.5               |
      | unit              | celsius            |
      | readingIds        | <fever>            |
      | raisedAt          | <time of fever>    |

  Scenario: A later reading of the same condition joins the open alert instead of raising another one
    Given the ranch has the fever threshold configured
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "first alert" citing the reading "first"
    When the edge gateway synchronizes its pending records
    Then the entry "first alert" is "Accepted"
    Given the edge gateway holds a reading "second" from the collar "monitored collar" with body temperature 40.4
    And the edge gateway holds a fever alert "second alert" citing the reading "second"
    When the edge gateway synchronizes its pending records
    Then the entry "second alert" is "Duplicate" and joins the alert "first alert"
    When the ranch manager lists the alerts of the ranch
    Then the response lists 1 items
    And the alert "first alert" has:
      | field      | value             |
      | readingIds | <first>, <second> |

  Scenario: An invalid measurement never supports an alert
    Given the ranch has the fever threshold configured
    And the edge gateway holds a reading "faulty" from the collar "monitored collar" with an invalid body temperature because "sensor fault"
    And the edge gateway holds a fever alert "faulty alert" citing the reading "faulty"
    When the edge gateway synchronizes its pending records
    Then the entry "faulty" is "Accepted"
    And the entry "faulty alert" is "Rejected" with a reason containing "does not support"
    When the ranch manager lists the alerts of the ranch
    Then the response lists 0 items

  Scenario: Evidence captured while the collar was not assigned cannot raise an alert
    Given the ranch has the fever threshold configured
    And a collar "unassigned collar" is registered without an assignment
    And the edge gateway holds a reading "loose" from the collar "unassigned collar" with body temperature 40.2
    And the edge gateway holds a fever alert "loose alert" citing the reading "loose"
    When the edge gateway synchronizes its pending records
    Then the entry "loose" is "Accepted"
    And the entry "loose alert" is "Rejected" with a reason containing "attributed to an animal"
    When the ranch manager lists the alerts of the ranch
    Then the response lists 0 items

  Scenario: No alert is raised before a threshold has been published
    Given the edge gateway holds a reading "untreated" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "untreated alert" citing the reading "untreated"
    When the edge gateway synchronizes its pending records
    Then the entry "untreated alert" is "Rejected" with a reason containing "never published"
    When the ranch manager lists the alerts of the ranch
    Then the response lists 0 items
```

</details>

<details>
<summary><code>RecordHealthEventDuringFieldWork.feature</code> (US-21)</summary>

```gherkin
@US-21
Feature: Record a health event during field work
  As a field operator, I want to record what I observe in cattle at the moment I observe it,
  so that the information is not lost at the end of the working day.

  Background:
    Given a ranch manager with monitored cattle

  Scenario: A field event is stored with its cattle, type, date and author and joins the cattle's history
    When the ranch manager records the field event "health check" of type "HealthEvent" for the cattle "monitored cattle" with observation "Mild lameness"
    Then the request returns status 201
    And the response has:
      | field       | value                  |
      | cattleId    | <monitored cattle>     |
      | type        | HealthEvent            |
      | isClinical  | false                  |
      | authorId    | <manager account>      |
      | observation | Mild lameness          |
      | occurredAt  | <time of health check> |
    When the ranch manager requests the livestock operations of the cattle "monitored cattle" for the last 1 days
    Then the response lists 1 items
    And the operation "health check" has:
      | field | value       |
      | type  | HealthEvent |

  Scenario Outline: A field event without its mandatory <missing> is not recorded
    When the ranch manager records a field event without its <missing>
    Then the request is refused with status 400 and code "OperationsMonitoring.RequiredFieldsMissing"
    When the ranch manager requests the livestock operations of the cattle "monitored cattle" for the last 1 days
    Then the response lists 0 items

    Examples:
      | missing |
      | cattle  |
      | type    |
```

</details>

<details>
<summary><code>SynchronizeEdgeNodeWithCentralApi.feature</code> (TS-06)</summary>

```gherkin
@TS-06
Feature: Synchronize the portable edge node with the central API
  As a portable edge node, I want to send my readings, alerts and pending changes to the central API,
  so that the local records reach the applications when connectivity exists.

  Background:
    Given a ranch manager with monitored cattle

  Scenario: Every entry of a batch receives its own result and a rejected entry does not block the others
    Given the ranch has the fever threshold configured
    And a collar "foreign collar" is registered in another ranch
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "fever alert" citing the reading "first"
    And the edge gateway holds a reading "stray" from the collar "foreign collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Then the entry "first" is "Accepted"
    And the entry "fever alert" is "Accepted"
    And the entry "stray" is "Rejected"

  Scenario: Resending the same batch confirms the stored records without duplicating them
    Given the ranch has the fever threshold configured
    And the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 40.2
    And the edge gateway holds a fever alert "fever alert" citing the reading "first"
    When the edge gateway synchronizes its pending records
    And the edge gateway resends the last batch
    Then the entry "first" is "Duplicate"
    And the entry "fever alert" is "Duplicate"
    When the ranch manager lists the alerts of the ranch
    Then the response lists 1 items
```

</details>

<details>
<summary><code>ValidateAndPersistSynchronizedRecords.feature</code> (TS-07)</summary>

```gherkin
@TS-07
Feature: Validate and persist the records synchronized by the edge node
  As a portable edge node, I need the central API to validate and confirm my synchronized records,
  so that the cloud keeps the information captured offline without duplicating it.

  Background:
    Given a ranch manager with monitored cattle

  Scenario: A reading is attributed to the cattle whose collar was assigned at its capture time
    Given the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Then the entry "first" is "Accepted"
    When the ranch manager requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the response has:
      | field      | value |
      | totalCount | 1     |
    And the telemetry item "first" has:
      | field                 | value           |
      | recordedAt            | <time of first> |
      | receivedAt            | not null        |
      | bodyTemperature.value | 38.6            |

  Scenario: A repeated identifier with the same content is a duplicate
    Given the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Given the edge gateway holds a copy "again" of the reading "first"
    When the edge gateway synchronizes its pending records
    Then the entry "again" is "Duplicate"

  Scenario: A repeated identifier with different content is a conflict that keeps the original reading
    Given the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 40.2
    When the edge gateway synchronizes its pending records
    Given the edge gateway holds a copy "altered" of the reading "first" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Then the entry "altered" is "Conflict"
    When the ranch manager requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the telemetry item "first" has:
      | field                 | value |
      | bodyTemperature.value | 40.2  |

  Scenario: A reading captured without an effective assignment is kept as device data and left out of the cattle's history
    Given a collar "unassigned collar" is registered without an assignment
    And the edge gateway holds a reading "unassigned reading" from the collar "unassigned collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Then the entry "unassigned reading" is "Accepted" with a reason containing "No device assignment"
    When the ranch manager requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the response has:
      | field      | value |
      | totalCount | 0     |

  Scenario: A later reassignment keeps the attribution that the reading had at its capture
    Given the edge gateway holds a reading "first" from the collar "monitored collar" with body temperature 38.6
    And cattle "second cattle" is registered in the ranch
    When the edge gateway synchronizes its pending records
    And the ranch manager releases the collar "monitored collar"
    And the ranch manager assigns the collar "monitored collar" to the cattle "second cattle"
    And the ranch manager requests the telemetry of the cattle "monitored cattle" for the last 1 days
    Then the response has:
      | field      | value |
      | totalCount | 1     |
    When the ranch manager requests the telemetry of the cattle "second cattle" for the last 1 days
    Then the response has:
      | field      | value |
      | totalCount | 0     |

  Scenario: A collar of another ranch is rejected while the valid entries of the batch are accepted
    Given a collar "foreign collar" is registered in another ranch
    And the edge gateway holds a reading "foreign reading" from the collar "foreign collar" with body temperature 38.6
    And the edge gateway holds a reading "valid reading" from the collar "monitored collar" with body temperature 38.6
    When the edge gateway synchronizes its pending records
    Then the entry "foreign reading" is "Rejected" with a reason containing "no access"
    And the entry "valid reading" is "Accepted"

  Scenario: A capture time beyond the clock tolerance is rejected
    Given the edge gateway holds a reading "future reading" from the collar "monitored collar" with body temperature 38.6 captured 10 minutes from now
    When the edge gateway synchronizes its pending records
    Then the entry "future reading" is "Rejected" with a reason containing "ahead of the server clock"

  Scenario: An old capture is not rejected merely because it arrives late
    Given the edge gateway holds a reading "old reading" from the collar "monitored collar" with body temperature 38.6 captured -2880 minutes from now
    When the edge gateway synchronizes its pending records
    Then the entry "old reading" is "Accepted"
```

</details>

<details>
<summary><code>QueryCurrentNutritionPlan.feature</code> (US-46)</summary>

```gherkin
@US-46
Feature: Query the current nutrition plan of a lot
  As a veterinarian, I want to read the nutrition plan in force for a lot on a given date,
  so that I can compare its ration with the evolution of the lot.

  Background:
    Given a ranch manager with monitored cattle
    And a lot "North pasture" exists in the ranch
    And a veterinarian with a valid authorization over the ranch

  Scenario: A ration change keeps the earlier plan in force until the day before the change
    When the ranch manager registers the nutrition plan "Dry season ration" for the lot "North pasture" valid from "2026-11-01" with the feed "Alfalfa hay" of kind "Forage" at 6 kilograms per head per day
    And the ranch manager registers the nutrition plan "Rainy season ration" for the lot "North pasture" valid from "2026-11-15" with the feed "Maize silage" of kind "Forage" at 8 kilograms per head per day
    And the veterinarian requests the nutrition plan of the lot "North pasture" in force on "2026-11-14"
    Then the request returns status 200
    And the response has:
      | field   | value             |
      | name    | Dry season ration |
      | validTo | 2026-11-14        |
    When the veterinarian requests the nutrition plan of the lot "North pasture" in force on "2026-11-15"
    Then the response has:
      | field   | value               |
      | name    | Rainy season ration |
      | validTo | null                |
```

</details>

<details>
<summary><code>ComparePlansAndEstimateCost.feature</code> (US-35)</summary>

```gherkin
@US-35
Feature: Compare the plans and estimate the cost
  As a livestock administrator, I want to compare the plans according to my herd size,
  so that I know the coverage and the estimated cost before subscribing.

  Scenario Outline: Each plan shows its device limit, features, currency, recurring fee and device price separately
    When a visitor lists the subscription plans
    Then the plan "<plan>" has:
      | field                  | value         |
      | deviceLimit            | <deviceLimit> |
      | features               | <features>    |
      | annualFee.amount       | <annualFee>   |
      | annualFee.currency     | PEN           |
      | deviceUnitPrice.amount | 120           |

    Examples:
      | plan     | deviceLimit | annualFee | features                                              |
      | Basic    | 50          | 600       | Monitoring, Alerts                                    |
      | Standard | 200         | 1800      | Monitoring, Alerts, Planning, Analytics               |
      | Pro      | 500         | 3900      | Monitoring, Alerts, Planning, Analytics, ReportExport |

  Scenario: The estimate for a valid head count breaks the total into the annual fee and the devices cost
    When a visitor requests a quote for the "Standard" plan with the head count "10"
    Then the request returns status 200
    And the response has:
      | field                  | value      |
      | planId                 | <Standard> |
      | headCount              | 10         |
      | annualFee.amount       | 1800       |
      | devicesCost.amount     | 1200       |
      | deviceUnitPrice.amount | 120        |
      | total.amount           | 3000       |
      | total.currency         | PEN        |

  Scenario Outline: An estimate for a head count the plan does not admit yields no quote
    When a visitor requests a quote for the "<plan>" plan with the head count "<headCount>"
    Then the request is refused with status 400 and code "<code>"

    Examples:
      | plan     | headCount | code                                   |
      | Standard | 0         | SubscriptionPlans.InvalidHeadCount     |
      | Standard | -3        | SubscriptionPlans.InvalidHeadCount     |
      | Basic    | 51        | SubscriptionPlans.HeadCountExceedsPlan |

  Scenario: A head count that is not a whole number yields no quote
    When a visitor requests a quote for the "Standard" plan with the head count "2.5"
    Then the request is refused with status 400
```

</details>

<details>
<summary><code>StartPlanSubscription.feature</code> (US-34)</summary>

```gherkin
@US-34
Feature: Start the subscription of a plan
  As a visitor from the livestock segment, I want to start the subscription of the plan I chose,
  so that I register my production unit and move toward an ICHU subscription.

  Background:
    Given a verified ranch manager with a ranch

  Scenario: A verified manager's request is recorded as pending without activating the coverage
    When the ranch manager requests a subscription to the "Standard" plan for the head count "10" with terms "2026-11" and an expected total of 3000
    Then the request returns status 201
    And the response has:
      | field          | value      |
      | status         | Pending    |
      | planId         | <Standard> |
      | total.amount   | 3000       |
      | total.currency | PEN        |
      | requestedAt    | not null   |
      | activatedAt    | null       |
      | validUntil     | null       |
    When the ranch manager reads the subscription of the ranch
    Then the response has:
      | field  | value   |
      | status | Pending |

  Scenario: A request with outdated terms is refused and nothing is recorded
    When the ranch manager requests a subscription to the "Standard" plan for the head count "10" with terms "2020-01" and an expected total of 3000
    Then the request is refused with status 409 and code "SubscriptionPlans.TermsVersionOutdated"
    When the ranch manager reads the subscription of the ranch
    Then the request is refused with status 404 and code "SubscriptionPlans.SubscriptionNotFound"

  Scenario: A request with a stale estimate is refused and nothing is recorded
    When the ranch manager requests a subscription to the "Standard" plan for the head count "10" with terms "2026-11" and an expected total of 2999
    Then the request is refused with status 409 and code "SubscriptionPlans.QuoteChanged"
    When the ranch manager reads the subscription of the ranch
    Then the request is refused with status 404 and code "SubscriptionPlans.SubscriptionNotFound"

  Scenario Outline: A request with a head count the plan does not admit is refused and nothing is recorded
    When the ranch manager requests a subscription to the "<plan>" plan for the head count "<headCount>" with terms "2026-11" and an expected total of 0
    Then the request is refused with status 400 and code "<code>"
    When the ranch manager reads the subscription of the ranch
    Then the request is refused with status 404 and code "SubscriptionPlans.SubscriptionNotFound"

    Examples:
      | plan     | headCount | code                                   |
      | Standard | 0         | SubscriptionPlans.InvalidHeadCount     |
      | Basic    | 51        | SubscriptionPlans.HeadCountExceedsPlan |
```

</details>

##### Pruebas de simulación en Wokwi CI

| Repositorio | Escenario | Qué verifica |
|---|---|---|
| `ichu-cattle-band-embedded-app` | `tests/collar-sensors.test.yaml` | Calentamiento del MQ-2 y pulso sin contacto o fuera de rango. |
| `ichu-cattle-band-embedded-app` | `tests/collar-edge.test.yaml` (job `end-to-end`) | El firmware entrega lecturas a un Edge API real; a 41 °C el Edge genera una alerta crítica de temperatura. |
| `ichu-alert-panel-embedded-app` | `tests/panel-offline.test.yaml` | Sin Edge, el panel queda en Sin comunicación con los LED apagados. |
| `ichu-alert-panel-embedded-app` | `tests/panel-urgent.test.yaml` (job `end-to-end`) | Con una alerta crítica en el Edge, el panel pasa a Urgencia, enciende el LED rojo y activa el buzzer. |

Las pruebas se ejecutan en cada pull request. Los trabajos `end-to-end` inician un Edge API real, como se muestra en las Figuras 6.29 y 6.30.

##### Verificación local de la aplicación móvil

El 15 de noviembre de 2026, sobre el commit base `abb688e` de `ichu-mobile-app`, `flutter test` finalizó con **813 pruebas aprobadas**, `flutter analyze` informó **No issues found** y `flutter build apk --debug` compiló el APK. La aplicación se instaló y abrió en un AVD Android 17, API 37, x86_64. Tras añadir el ejecutable auxiliar para capturar los estados de interfaz, se repitieron `flutter test` (**813 aprobadas**) y `flutter analyze` (**No issues found**); también se compiló y abrió el target de capturas. Las seis imágenes documentan los estados revisados en el AVD. Sin opciones aprobadas de Firebase, la ejecución conectada permaneció en la pantalla de acceso y no permitió verificar autenticación, integración con servicios ni flujos autenticados; estas comprobaciones tampoco equivalen a publicación ni a pruebas de aceptación con usuarios.

#### 6.2.2.6. Execution Evidence for Sprint Review

Al cierre del Sprint 2, la aplicación web publicada en [https://ichu-smartfarm.web.app](https://ichu-smartfarm.web.app) inicia sesión con Firebase Authentication y trabaja con los datos de la API central: animales, lotes, collares, telemetría, alertas, ubicación e historial clínico. El collar, el Edge y el panel de alertas completan el recorrido de una alerta desde la lectura hasta el aviso en el predio y en la web.

**A. Vistas del ganadero**

![Dashboard del ganadero en la aplicación web](assets/images/web-app-evidence/web-app-rancher-dashboard.png)

*Figura 6.11. Dashboard del ganadero con los indicadores del hato.*

![Listado de animales en la aplicación web](assets/images/web-app-evidence/web-app-rancher-animals.png)

*Figura 6.12. Listado de animales del hato.*

![Alertas del hato en la aplicación web](assets/images/web-app-evidence/web-app-rancher-alerts.png)

*Figura 6.13. Alertas del hato con su severidad y estado.*

![Monitoreo de telemetría en la aplicación web](assets/images/web-app-evidence/web-app-rancher-monitoring.png)

*Figura 6.14. Monitoreo de la telemetría de un animal.*

![Inventario de collares en la aplicación web](assets/images/web-app-evidence/web-app-rancher-iot-devices.png)

*Figura 6.15. Inventario de collares y su asignación.*

![Lotes del hato en la aplicación web](assets/images/web-app-evidence/web-app-rancher-lots.png)

*Figura 6.16. Lotes de la unidad productiva.*

![Ubicación de los animales en la aplicación web](assets/images/web-app-evidence/web-app-rancher-location.png)

*Figura 6.17. Ubicación de los animales y geocercas en el mapa.*

**B. Vistas del veterinario**

![Historial clínico en la aplicación web](assets/images/web-app-evidence/web-app-veterinarian-clinical-history.png)

*Figura 6.18. Historial clínico de un animal en la vista del veterinario.*

![Historial reproductivo en la aplicación web](assets/images/web-app-evidence/web-app-veterinarian-reproduction.png)

*Figura 6.19. Historial reproductivo de una hembra en la vista del veterinario.*

##### Demostración IoT con la API desplegada

El collar envía sus lecturas al Edge local, el Edge sincroniza con la API en Render y la aplicación web muestra la alerta; el panel consulta el mismo Edge y pasa a Urgencia.

![Nodo de borde activo en la aplicación web](assets/images/iot-demo/web-edge-gateway.png)

*Figura 6.20. Nodo de borde activo en la aplicación web.*

![Collar ICHU-DEV-0001 en servicio y asignado a PE-0001](assets/images/iot-demo/web-collar-assigned.png)

*Figura 6.21. Collar ICHU-DEV-0001 en servicio y asignado al animal PE-0001.*

![Alerta crítica de metano de PE-0001](assets/images/iot-demo/web-methane-alert.png)

*Figura 6.22. Alerta crítica de metano de PE-0001, sincronizada desde el Edge.*

![Panel simulado en Wokwi con URGENT en el LCD y el LED rojo encendido](assets/images/iot-demo/wokwi-panel-urgent.png)

*Figura 6.23. Panel de alertas en Wokwi en estado Urgent, con el LED rojo encendido.*

#### 6.2.2.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 2, ICHU configuró la publicación del contrato OpenAPI 3.1 de la API central en Render y habilitó Swagger UI para consultar y ejecutar las operaciones. El contrato documenta el acceso con Firebase y con la clave del Edge Gateway, los resultados individuales de los lotes de sincronización y las rutas de compatibilidad en desuso. La documentación desplegada se consultó el 15 de noviembre de 2026. Swagger UI ([https://ichu-web-service.onrender.com/swagger/index.html](https://ichu-web-service.onrender.com/swagger/index.html)) · [https://ichu-web-service.onrender.com/openapi/v1.json](https://ichu-web-service.onrender.com/openapi/v1.json)

##### Endpoints documentados con OpenAPI

Las rutas son relativas a `https://ichu-web-service.onrender.com`. Los identificadores de ruta son UUID. Las operaciones requieren un token Bearer de Firebase salvo donde se indica acceso público u otra credencial. Los cuerpos de solicitud usan JSON. Los ejemplos muestran campos de las respuestas del contrato y de los casos de prueba versionados. Las capturas del catálogo y la cotización muestran las respuestas obtenidas directamente en Swagger UI. Pruebas de integración en v0.6.0 ([https://github.com/five-smart-farm-creators/ichu-web-service/tree/v0.6.0/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests](https://github.com/five-smart-farm-creators/ichu-web-service/tree/v0.6.0/tests/FiveSmartFarmCreators.Ichu.Platform.IntegrationTests))

**Identidad, perfil y acceso al hato**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| US-01 | `POST /api/v1/accounts` | Registra la cuenta con `role` y, para `RanchManager`, `ranchName`, `region`, `district` y `estimatedHeadCount`. La identidad de Firebase aporta el correo. | `201` con `account.status: "PendingVerification"` y `ranchId` de la unidad creada. `409` con `Iam.AccountAlreadyExists` si la cuenta ya existe. | [https://tinyurl.com/23f3oowm](https://tinyurl.com/23f3oowm) |
| US-02 | `POST /api/v1/accounts/sessions` | Inicia sesión con `email` y `password` en el cuerpo. Operación pública. | `200` con `tokenType: "Bearer"` e `idToken` de Firebase para las llamadas protegidas. | [https://tinyurl.com/22x39fzc](https://tinyurl.com/22x39fzc) |
| US-02 | `GET /api/v1/accounts/me` | Consulta la cuenta autenticada y activa la cuenta pendiente cuando el correo ya está verificado. | `200` con `role: "RanchManager"` y `status: "Active"` en el caso de una cuenta verificada. | [https://tinyurl.com/22o3h3ph](https://tinyurl.com/22o3h3ph) |
| US-02, US-04 | `GET /api/v1/accounts/me/ranches` | Lista las unidades a las que puede acceder la cuenta autenticada. | `200` con una lista de unidades, por ejemplo `name: "Los Andes"`, `scope: "Manage"` y `expiresAt: null` para el propietario. | [https://tinyurl.com/2ymqpyoo](https://tinyurl.com/2ymqpyoo) |
| US-03 | `GET /api/v1/profiles/me` | Consulta la cuenta y su perfil profesional. | `200` con `profile: null` para una cuenta sin perfil profesional. | [https://tinyurl.com/2adthpbz](https://tinyurl.com/2adthpbz) |
| US-03 | `PUT /api/v1/profiles/me` | Completa el perfil veterinario con `specialty`, `licenseNumber` y `yearsOfExperience`. | `200` con el perfil de la cuenta, por ejemplo `profile.specialty: "Bovine health"`. `409` si la colegiatura pertenece a otra cuenta. | [https://tinyurl.com/2clkr39v](https://tinyurl.com/2clkr39v) |
| US-04 | `POST /api/v1/ranches/{ranchId}/herd-advisories/grants` | El propietario autoriza a un veterinario con perfil completo. El cuerpo incluye `veterinarianId`, `scope` (`Read` o `ClinicalWrite`) y `expiresAt` futuro. | `201` con `status: "Granted"`, el alcance y el vencimiento. `409` si ya existe una autorización activa. | [https://tinyurl.com/239vwz2s](https://tinyurl.com/239vwz2s) |

**Planes y suscripciones**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| TS-10, US-34 | `GET /api/v1/plans` | Lista el catálogo público. La llamada no requiere parámetros. | `200` con Basic, Standard y Pro. Basic incluye `deviceLimit: 50`, la tarifa anual y el precio unitario del collar. | [https://tinyurl.com/2xn7jdxt](https://tinyurl.com/2xn7jdxt) |
| TS-10, US-34 | `GET /api/v1/plans/{planId}` | Consulta un plan por su identificador. Operación pública. | `200` con el plan, por ejemplo `name: "Basic"` y `features: ["Alerts", "Monitoring"]`. `404` si el plan no existe. | [https://tinyurl.com/2d5pn4ab](https://tinyurl.com/2d5pn4ab) |
| TS-10, US-34 | `GET /api/v1/quotes?planId={planId}&headCount={headCount}` | Calcula una cotización pública. Ambos parámetros de consulta son obligatorios. `planId` es un UUID y `headCount` un entero admitido por el plan. | `200` con `headCount: 10`, `devicesCost.amount: 1200` y `total.amount: 1800` en `PEN` para Basic. Es una estimación anual. | [https://tinyurl.com/2xu2vx7l](https://tinyurl.com/2xu2vx7l) |
| TS-10, US-34 | `GET /api/v1/plans/{planId}/quote?headCount={headCount}` | Conserva la cotización pública anterior para clientes existentes. Recibe `planId` en la ruta y `headCount` en la consulta. OpenAPI la marca en desuso. | `200` con el mismo contrato de cotización, incluidos `annualFee`, `devicesCost`, `total` y `periodicity: "Annual"`. | [https://tinyurl.com/2bayhkfh](https://tinyurl.com/2bayhkfh) |
| TS-10, US-34 | `POST /api/v1/ranches/{ranchId}/subscriptions` | Registra la solicitud con `planId`, `headCount`, `expectedTotal`, `termsVersion`, `operationId` y `acquisitionSource` opcional. | `201` con `status: "Pending"` y `activatedAt: null`. El escenario Standard de 10 cabezas registra `total.amount: 3000` en `PEN`. El reintento idéntico devuelve el registro guardado con `200`. | [https://tinyurl.com/22k86f35](https://tinyurl.com/22k86f35) |
| TS-10 | `GET /api/v1/ranches/{ranchId}/subscriptions` | Consulta la suscripción de la unidad. | `200` con `status: "Pending"` tras la solicitud, además del plan, los importes y la vigencia. `404` si aún no hay suscripción. | [https://tinyurl.com/29fjqls5](https://tinyurl.com/29fjqls5) |
| TS-10 | `POST /api/v1/ranches/{ranchId}/subscriptions/{subscriptionId}/checkout-sessions` | Genera una sesión de Stripe Checkout para una suscripción pendiente. Recibe los dos UUID en la ruta y no requiere cuerpo. | `201` con `sessionId: "cs_test_fake"` en la prueba con el proveedor simulado. El contrato también entrega `url` y `expiresAt`. | [https://tinyurl.com/25rzlepd](https://tinyurl.com/25rzlepd) |
| TS-10 | `POST /api/v1/payments/stripe/webhooks` | Recibe el JSON original del evento y valida `Stripe-Signature`. Una confirmación aplicable activa la suscripción pendiente. | `200` sin cuerpo como acuse del webhook. La prueba comprueba `status: "Active"` al consultar posteriormente la suscripción cuyo pago se confirmó. | [https://tinyurl.com/2yx2vvpy](https://tinyurl.com/2yx2vvpy) |

**Hato, collares y reglas de monitoreo**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| US-06 | `POST /api/v1/ranches/{ranchId}/cattle` | Registra el animal con `earTag`, `breed`, `sex`, `birthDate` y `lifeStage`. | `201` con el identificador y los datos del animal, por ejemplo `earTag: "PE-0001"`, `currentStage: "Heifer"` y `status: "Active"`. | [https://tinyurl.com/22ycoxpr](https://tinyurl.com/22ycoxpr) |
| US-07, TS-18, US-22 | `GET /api/v1/ranches/{ranchId}/cattle` | Busca animales autorizados. Admite `earTag`, `status`, `lotId`, `page` y `pageSize`. | `200` con la lista de coincidencias. La prueba por arete devuelve un animal con `earTag: "PE-0011"`. | [https://tinyurl.com/28jeqqo6](https://tinyurl.com/28jeqqo6) |
| US-07, TS-18, US-22 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}` | Obtiene la ficha de un animal y su relación con el collar. | `200` con `cattle.earTag: "PE-0002"` y `device.collarId: null` en el caso sin collar. `device.lastReadingReceivedAt` indica la última recepción cuando está disponible. | [https://tinyurl.com/277x7koq](https://tinyurl.com/277x7koq) |
| US-10 | `POST /api/v1/ranches/{ranchId}/devices` | Registra el collar antes de asignarlo. Recibe `serial`, `type` (`SmartCollar` para el collar) y `firmwareVersion` cuando se conoce. | `201` con `type: "SmartCollar"`, `status: "Available"` y `currentAssignment: null`. | [https://tinyurl.com/26q9hdb9](https://tinyurl.com/26q9hdb9) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices` | Lista el inventario autorizado para seleccionar el collar. | `200` con la lista de dispositivos y sus estados. El caso de inventario vacío devuelve `[]`. | [https://tinyurl.com/2b5au8l6](https://tinyurl.com/2b5au8l6) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices/{deviceId}` | Consulta el dispositivo y obtiene su `version` para la asignación. | `200` con el estado, la versión y `currentAssignment`, que es `null` si el collar está sin asignar. | [https://tinyurl.com/23md878u](https://tinyurl.com/23md878u) |
| US-10 | `POST /api/v1/ranches/{ranchId}/devices/{deviceId}/assignments` | Asigna el collar al animal `targetId`. El cuerpo requiere `expectedVersion` del dispositivo. | `201` con `status: "InService"` y `currentAssignment.targetType: "Cattle"`. La asignación incluye su fecha de inicio y el animal de destino. | [https://tinyurl.com/27o53lp6](https://tinyurl.com/27o53lp6) |
| US-10 | `GET /api/v1/ranches/{ranchId}/devices/{deviceId}/assignments` | Consulta el historial de asignaciones del dispositivo. | `200` con la lista de asignaciones, sus destinos y los campos `startedAt` y `endedAt`. El ejemplo cerrado conserva `releaseReason: "Collar maintenance"`. | [https://tinyurl.com/28bo5gcf](https://tinyurl.com/28bo5gcf) |
| US-15 | `GET /api/v1/ranches/{ranchId}/lots` | Lista los lotes autorizados para seleccionar el lote de una geocerca. | `200` con una lista de lotes, por ejemplo `name: "Calving pen"` y su identificador. | [https://tinyurl.com/2xk7zegg](https://tinyurl.com/2xk7zegg) |
| US-15 | `POST /api/v1/ranches/{ranchId}/geofences` | Crea la zona para `lotId` con `name`, `toleranceMeters`, `severity` y `vertices` con `latitude` y `longitude`. | `201` con la zona y su lote, por ejemplo `name: "North boundary"`. `400` con `OperationsMonitoring.GeofenceBoundaryCrossing` si el perímetro se cruza. | [https://tinyurl.com/2brkzgzd](https://tinyurl.com/2brkzgzd) |
| US-15 | `GET /api/v1/ranches/{ranchId}/geofences` | Lista las zonas configuradas, con sus lotes y límites. | `200` con una lista de zonas. Tras rechazar un polígono cruzado en una unidad sin geocercas, el escenario comprueba `[]`. | [https://tinyurl.com/26l4p6ef](https://tinyurl.com/26l4p6ef) |
| US-15 | `PUT /api/v1/ranches/{ranchId}/geofences/{geofenceId}` | Reemplaza `name`, `toleranceMeters`, `severity` y `vertices` de la zona identificada. | `200` con la geocerca actualizada, incluidos `lotId`, `vertices` y la `revision` de las reglas. | [https://tinyurl.com/25n95vxz](https://tinyurl.com/25n95vxz) |
| TS-15, US-16 | `PUT /api/v1/ranches/{ranchId}/monitoring-thresholds` | Crea o reemplaza un umbral con `lifeStage`, `metric`, `minValue`, `maxValue` y `severity`. | `200` con `metric: "BodyTemperature"`, `minValue: 37.5`, `maxValue: 39.5` y `severity: "Warning"` en la prueba. | [https://tinyurl.com/27jxbesc](https://tinyurl.com/27jxbesc) |
| TS-15, US-16 | `GET /api/v1/ranches/{ranchId}/monitoring-thresholds` | Consulta los umbrales de la unidad autorizada. | `200` con la lista de umbrales por etapa y métrica. La prueba devuelve una regla con `lifeStage: "MilkingCow"`. | [https://tinyurl.com/225m6hhm](https://tinyurl.com/225m6hhm) |

**Edge Gateway, telemetría, alertas y sincronización móvil**

| Historia | Verbo y sintaxis de llamada | Acción y parámetros | Ejemplo y explicación de la respuesta | Documentación |
|---|---|---|---|---|
| TS-06, TS-15 | `POST /api/v1/ranches/{ranchId}/edge-gateways` | Registra el nodo con `name` para aprovisionar su clave de enlace con la API central. | `201` con `status: "Active"` y `key` en formato `{gatewayId}.{secret}`, devuelta una sola vez. | [https://tinyurl.com/29lufnfa](https://tinyurl.com/29lufnfa) |
| TS-15 | `GET /api/v1/edge-gateways/{gatewayId}/monitoring-rules` | Descarga umbrales y geocercas. Requiere `X-Gateway-Key` y admite `afterRevision` en la consulta. | `200` con `revision: 2`, `thresholds` y `geofences` en la prueba. `304` sin cuerpo si la revisión local sigue vigente. | [https://tinyurl.com/25njq2zu](https://tinyurl.com/25njq2zu) |
| TS-15 | `GET /api/v1/edge-gateways/{gatewayId}/device-assignments` | Descarga las asignaciones de collares a animales activos. Requiere `X-Gateway-Key`. | `200` con `ranchId` y `assignments`. Cada entrada identifica dispositivo, animal, lote y etapa, por ejemplo `lifeStage: "MilkingCow"`. | [https://tinyurl.com/259t2s5d](https://tinyurl.com/259t2s5d) |
| TS-06, TS-07, TS-05, US-16, US-17 | `POST /api/v1/telemetry/batch` | Recibe `readings`, `alerts` y `alertChanges` con `X-Gateway-Key`. La lectura usa `readingId`, `deviceId`, `recordedAt` y las mediciones capturadas. Las alertas usan `alertId` y los cambios usan `operationId`. Los reintentos conservan los identificadores. | `200` con resultados por entrada, por ejemplo `kind: "Reading"` y `status: "Accepted"`. Cada entrada puede indicar `Accepted`, `Duplicate`, `Rejected` o `Conflict`, con el motivo cuando aplica. | [https://tinyurl.com/22n4mn3e](https://tinyurl.com/22n4mn3e) |
| TS-08, US-13 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry?from={from}&to={to}` | Consulta el intervalo `from, to)` con ambos límites de fecha y hora y paginación opcional con `page` y `pageSize`. | `200` con `totalCount` e `items` que incluyen captura, recepción, origen y estado de los indicadores. La prueba incluye `bodyTemperature.value: 38.6` y `bodyTemperature.status: "Valid"`. | [Swagger ([https://tinyurl.com/25rxvt5q](https://tinyurl.com/25rxvt5q)) |
| US-13, US-20 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry/latest` | Recupera los últimos valores válidos y la última posición conocida con sus tiempos de captura. | `200` con `bodyTemperature.value: 38.6` y `bodyTemperature.unit: "celsius"` en el caso con una lectura. `lastKnownPosition.status: "Unavailable"` indica ausencia de una posición utilizable. | [https://tinyurl.com/2acunbmf](https://tinyurl.com/2acunbmf) |
| TS-09, US-16, US-17 | `GET /api/v1/ranches/{ranchId}/alerts` | Consulta las alertas del hato en orden del evento más reciente. Admite `status` (`Pending` o `Acknowledged`), `cattleId`, `page` y `pageSize`. | `200` con `items` y `totalCount`. La alerta de temperatura de la prueba incluye `status: "Pending"`, `detectedValue: 40.2` y `thresholdMaxValue: 39.5`. | [https://tinyurl.com/2avq5pwq](https://tinyurl.com/2avq5pwq) |
| TS-09, US-19 | `PATCH /api/v1/ranches/{ranchId}/alerts/{alertId}` | Registra la atención con `status: "Acknowledged"`, `finding`, `action`, `operationId` y `expectedVersion`. | `200` con `status: "Acknowledged"`, `acknowledgedBy` y `version: 2` en la prueba. `409` devuelve la alerta vigente si la versión quedó desactualizada. | [https://tinyurl.com/26jopumt](https://tinyurl.com/26jopumt) |
| US-21 | `POST /api/v1/ranches/{ranchId}/field-events` | Registra el evento con `operationId`, `cattleId`, `type`, `occurredAt` y los detalles del tipo, como `observation`. | `201` con `type: "HealthEvent"`, `observation: "Mild lameness"` y el autor. Un reintento con la misma operación devuelve el registro guardado con `200`. | [https://tinyurl.com/2ygn5e5r](https://tinyurl.com/2ygn5e5r) |
| US-21, US-22 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/livestock-operations?from={from}&to={to}` | Consulta los eventos e intervenciones del animal entre dos fechas y horas en el intervalo `from, to)`. | `200` con una lista de operaciones. El escenario de faena recupera el evento `type: "HealthEvent"` registrado previamente. | [Swagger ([https://tinyurl.com/28cypkur](https://tinyurl.com/28cypkur)) |
| TS-18, US-21, US-22 | `POST /api/v1/mobile-sync/batch` | Envía `operations` con las entradas de la cola móvil. Cada entrada conserva su `operationId`, `cattleId`, `type`, `occurredAt` y los detalles según el tipo. El servidor resuelve la unidad desde el animal y verifica permisos. | `200` con `results` por operación. La prueba devuelve una entrada `Accepted` y otra `Rejected`. Los casos de reintento devuelven `Duplicate` o `Conflict`. | [https://tinyurl.com/226s3c8x](https://tinyurl.com/226s3c8x) |

El servicio local del Edge v0.2.0 describe en su README la recepción de lecturas del collar, el listado de alertas para el panel y la sincronización. La revisión de esa versión encontró el contrato HTTP en Markdown. Los permisos locales móviles de TS-15, las operaciones móviles locales de TS-16 y TS-17 y el envío a un proveedor de TS-11 quedan fuera de la cobertura OpenAPI verificada. TS-01 y TS-03 corresponden a la captura de lecturas y a la cola de reintentos en el firmware del collar. Contrato HTTP del Edge ([https://github.com/five-smart-farm-creators/ichu-edge-service/blob/d85e43368614dadcb0013e285ece8c69a32aa67d/README.md#api-contract](https://github.com/five-smart-farm-creators/ichu-edge-service/blob/d85e43368614dadcb0013e285ece8c69a32aa67d/README.md#api-contract))

| Endpoint | Uso | Respuesta |
|---|---|---|
| `POST /api/v1/monitoring/telemetry-readings` | Recibe una lectura del collar con `X-API-Key`. | `201` si la lectura es nueva; `200` si es un reenvío idéntico; `409` si el `event_id` ya se usó con otra telemetría. |
| `GET /api/v1/monitoring/alerts?device_id=…&limit=…` | Lista las alertas recientes para el panel, con `X-API-Key`. | `200` con `alerts`; `400` si `limit` no está entre 1 y 100; `401` si las credenciales no coinciden. |
| `GET /api/v1/status` | Informa el estado del servicio, la revisión de reglas y los registros pendientes. No requiere autenticación. | `200` con `status`, `rulesRevision`, `pendingReadings` y `pendingAlerts`. |
| `POST /api/v1/synchronizations` | Sincroniza reglas, asignaciones y registros pendientes con la API central. Es una acción local sin credenciales de dispositivo. | `200` con el resultado; `502` si la nube rechaza las credenciales del gateway; `503` si no está configurada o no responde. |

##### Evidencia de interacción con Swagger UI

![Swagger UI muestra HTTP 200 y el plan Basic en la respuesta del catálogo](assets/images/implementation/sprint-2-swagger-plan-catalog.jpg)

*Figura 6.24. Desde Swagger UI se ejecutó `GET /api/v1/plans`. El servidor devolvió HTTP 200. El primer elemento muestra el identificador de Basic, su límite de 50 collares, la tarifa anual de 600 PEN y el precio unitario de 120 PEN. El identificador de este resultado se usó para la consulta siguiente.*

![Swagger UI muestra HTTP 200 y el desglose de la cotización Basic para diez cabezas](assets/images/implementation/sprint-2-swagger-plan-quote.jpg)

*Figura 6.25. Se ejecutó `GET /api/v1/quotes` en Swagger UI con el `planId` de Basic y `headCount=10` como dato de muestra. El servidor devolvió HTTP 200 con una tarifa anual de 600 PEN y 1 200 PEN por los diez collares, para un total de 1 800 PEN.*

##### Evidencia del Edge API

El Edge sincroniza con la API central mediante `POST /api/v1/telemetry/batch`, documentado en Swagger UI. Su estado local muestra la revisión de reglas descargada y los registros pendientes.

![Swagger UI con los endpoints de umbrales y telemetría, incluido POST /api/v1/telemetry/batch](assets/images/iot-demo/swagger-telemetry-batch.png)

*Figura 6.26. Endpoints de umbrales y telemetría en Swagger UI, incluido el lote de sincronización del Edge.*

![Respuesta de GET /api/v1/status del Edge API](assets/images/iot-demo/edge-status.png)

*Figura 6.27. Estado del Edge API: servicio activo, revisión de reglas 7 y sin registros pendientes.*

##### Repositorio y commits de documentación del Sprint 2

Los commits registran los cambios de documentación, publicación y verificación del contrato en el repositorio de servicios. [https://github.com/five-smart-farm-creators/ichu-web-service](https://github.com/five-smart-farm-creators/ichu-web-service)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a6adf29](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a6adf29) | feat(shared): replace the Scalar API reference with Swagger UI | — | 2026-11-06 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/a823ea0](https://github.com/five-smart-farm-creators/ichu-web-service/commit/a823ea0) | feat(shared): document the bearer security scheme in OpenAPI | — | 2026-11-06 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/9601dd7](https://github.com/five-smart-farm-creators/ichu-web-service/commit/9601dd7) | feat(monitoring): document the X-Gateway-Key header in OpenAPI | Add an operation transformer that declares the required gateway key header on the telemetry batch and Edge Gateway monitoring rules operations, so Swagger UI shows an input for it. | 2026-11-06 |
| ichu-web-service | `feature/operations-monitoring` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e84cc3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e84cc3) | docs(monitoring): describe the gateway key input in Swagger UI | Note the X-Gateway-Key input in the README and record the OpenAPI header in the changelog. | 2026-11-06 |
| ichu-web-service | `feature/render-deployment` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f) | build(shared): deploy the api to render with docker | A multi-stage Dockerfile, a Render Blueprint with a PostgreSQL database, a database health check, forwarded headers for Render's proxy and an OpenApi:Enabled switch so Swagger is public on Render. The workflow builds the image on every pull request. | 2026-11-10 |
| ichu-web-service | `feature/edge-device-assignments` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9) | feat(operations-monitoring): publish collar assignments to edge gateways | The edge evaluated no rule for a collar it did not know, and only the development seed told it which lot and life stage each collar serves. | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/eaa7d60](https://github.com/five-smart-farm-creators/ichu-web-service/commit/eaa7d60) | fix: accept integer head counts in swagger quotes and preserve authorize - | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/67c387a](https://github.com/five-smart-farm-creators/ichu-web-service/commit/67c387a) | fix: add regression coverage for swagger quotes and bearer authorization | — | 2026-11-12 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/c9b5a12](https://github.com/five-smart-farm-creators/ichu-web-service/commit/c9b5a12) | fix: clarify lot creation and listing in swagger | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/d754c50](https://github.com/five-smart-farm-creators/ichu-web-service/commit/d754c50) | fix: explain mobile synchronization inputs and entry results | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc) | fix: clarify edge telemetry authentication and batch results | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/57e621f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/57e621f) | fix: remove bearer requirements from anonymous operations | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b2a9c05](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b2a9c05) | fix: document stripe webhook signatures and request bodies | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b1603d3](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b1603d3) | fix: expose deprecated operations in openapi | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/74cdc32](https://github.com/five-smart-farm-creators/ichu-web-service/commit/74cdc32) | fix: register openapi authentication and deprecation transformers | — | 2026-11-13 |
| ichu-web-service | `fix/rest-endpoint-paths` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/1420d94](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1420d94) | fix: verify reviewed openapi contracts and compatibility routes | — | 2026-11-13 |

El 13 de noviembre de 2026, hora de Lima, el repositorio del servicio Edge incorporó la guía local del flujo collar, Edge y nube. [https://github.com/five-smart-farm-creators/ichu-edge-service](https://github.com/five-smart-farm-creators/ichu-edge-service) · [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/c60215f)

#### 6.2.2.8. Software Deployment Evidence for Sprint Review

Durante el Sprint 2, del 4 al 14 de noviembre de 2026, el equipo publicó una actualización de la Landing Page en GitHub Pages y nuevas versiones de la aplicación web en Firebase Hosting. También configuró el despliegue de la API central en Render con PostgreSQL y automatizó el arranque del Edge en GitHub Actions para las pruebas de integración del collar y el panel de alertas.

En el Sprint 2, la aplicación móvil se verificó con un APK de depuración en un emulador Android (6.2.2.5). Su distribución de prueba se incorpora en el Sprint 3.

##### Landing Page en GitHub Pages

GitHub Pages publicó los archivos estáticos desde la raíz de la rama `main` del repositorio `ichu-website`. El ajuste de publicación incorporó `.nojekyll` para que GitHub Pages sirviera los fragmentos compartidos del encabezado y pie de página. El 14 de noviembre, la ejecución n.º 6 construyó el artefacto y lo desplegó con estado **Success** desde el commit `78d2120`. El sitio publicado respondió HTTP 200 al consultarlo el 15 de noviembre. Ajustes de publicación del sitio ([https://github.com/five-smart-farm-creators/ichu-website/blob/78d21204efd8f07f699d6573396d7da1c2840ab8/README.md#deployment](https://github.com/five-smart-farm-creators/ichu-website/blob/78d21204efd8f07f699d6573396d7da1c2840ab8/README.md#deployment)) · Ejecución de GitHub Actions ([https://github.com/five-smart-farm-creators/ichu-website/actions/runs/43562156744](https://github.com/five-smart-farm-creators/ichu-website/actions/runs/43562156744)) · Landing Page publicada ([https://five-smart-farm-creators.github.io/ichu-website/](https://five-smart-farm-creators.github.io/ichu-website/))

![GitHub Actions muestra el despliegue exitoso de la Landing Page desde main](assets/images/deployment/sprint-2-github-pages.jpg)

*Figura 6.28. Ejecución de GitHub Pages para el commit `78d2120`. Los trabajos `build`, `report-build-status` y `deploy` finalizaron correctamente.*

##### Aplicación web en Firebase Hosting

El 12 de noviembre se incorporaron `firebase.json` y `scripts/deploy-hosting.ps1` al repositorio `ichu-web-app`. El script compila la aplicación Angular, escribe la configuración de producción en el directorio de salida y publica `dist/ichu-web-app/browser` mediante Firebase CLI. Hosting sirve `index.html` para las rutas de la aplicación. En la verificación del 15 de noviembre, el sitio respondió HTTP 200 y su configuración publicada apuntó a la API de Render. [https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8b6ff](https://github.com/five-smart-farm-creators/ichu-web-app/commit/bf8b6ff) · Aplicación web publicada ([https://ichu-smartfarm.web.app/](https://ichu-smartfarm.web.app/))

El historial de Firebase Hosting registra las publicaciones del **12 de noviembre** con hash `c5bbff` a las 12:21 p. m. y `536113` a las 12:33 p. m., y la del **13 de noviembre** con hash `638a24` a la 1:17 a. m. La primera fila de la captura muestra la publicación posterior al cierre del sprint, del 15 de noviembre.

![Historial de Firebase Hosting con los hashes y las fechas de publicación de ICHU](assets/images/deployment/sprint-2-firebase-hosting.png)

*Figura 6.29. Historial de versiones del sitio Ichu-SmartFarm en Firebase Hosting. La captura conserva las fechas, los hashes y el total de archivos de cada versión.*

##### API central y PostgreSQL en Render

El 10 de noviembre, el commit `b8dc73f` incorporó el `Dockerfile` y el Blueprint `render.yaml`. El Dockerfile compila la API en una etapa con el SDK de .NET y ejecuta el artefacto publicado en una imagen de ASP.NET Core, con un usuario sin privilegios y en el puerto `8080`. El Blueprint define el servicio web `ichu-web-service` y la base PostgreSQL 17 `ichu-db` en la región de Oregon. Render quedó configurado para desplegar los cambios de `main`, consultar `/health` y habilitar la documentación OpenAPI en el entorno de producción. El 11 de noviembre, GitHub registró como exitosa la operación asociada a `main - ichu-db`. El 15 de noviembre, `GET /health` devolvió **HTTP 200** y `Healthy`, lo que acredita que la API desplegada pudo conectarse a su base de datos en esa comprobación. [https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f](https://github.com/five-smart-farm-creators/ichu-web-service/commit/b8dc73f) · Registro de estado de la base ([https://api.github.com/repos/five-smart-farm-creators/ichu-web-service/deployments/7702886599/statuses](https://api.github.com/repos/five-smart-farm-creators/ichu-web-service/deployments/7702886599/statuses)) · Estado de la API ([https://ichu-web-service.onrender.com/health](https://ichu-web-service.onrender.com/health))

![Blueprint de Render con el Dockerfile, el health check y el despliegue automático desde main](assets/images/deployment/sprint-2-render-blueprint.jpg)

*Figura 6.30. Blueprint versionado para construir en Render con `Dockerfile`, verificar `/health` y desplegar automáticamente desde `main`.*

##### Entorno de integración del Edge, collar y panel

El 14 de noviembre, hora de Lima, los trabajos `end-to-end` de ambos repositorios de firmware prepararon un entorno temporal en GitHub Actions. Instalaron las dependencias del Edge, cargaron las reglas y la asignación del collar para la prueba y arrancaron la API local en el ejecutor. El trabajo del collar compiló el firmware, lo ejecutó en Wokwi contra el Edge y comprobó una alerta crítica de temperatura. El trabajo del panel generó una alerta crítica con el simulador del collar y ejecutó en Wokwi el firmware del panel conectado al mismo entorno de prueba de ese trabajo. Ambos trabajos finalizaron correctamente. Ejecución del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/actions/runs/43678278990/job/132703971532](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/actions/runs/43678278990/job/132703971532)) · Ejecución del panel ([https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/actions/runs/43678289266/job/132703645150](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/actions/runs/43678289266/job/132703645150))

![GitHub Actions muestra el arranque del Edge, la simulación del collar y la verificación de una alerta crítica](assets/images/deployment/sprint-2-edge-collar-ci.jpg)

*Figura 6.31. Registro del trabajo del collar. Se observa el arranque de la API del Edge, la simulación en Wokwi y la comprobación de la alerta crítica de temperatura.*

![GitHub Actions muestra el arranque del Edge, la generación de una alerta y la simulación del panel](assets/images/deployment/sprint-2-edge-panel-ci.jpg)

*Figura 6.32. Registro del trabajo del panel de alertas. Se observa la generación de la alerta de prueba y la ejecución del firmware en Wokwi contra el Edge.*

#### 6.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint 2, del **4 al 14 de noviembre de 2026**, los cinco integrantes trabajaron sobre ramas de funcionalidad y corrección. Los pull requests del sitio, la API y las aplicaciones muestran cómo se incorporaron los cambios a `develop` y cómo se ajustaron las aplicaciones a los contratos del backend. La publicación del sitio siguió su rama de release hacia `main`, según la evidencia de la sección 6.2.2.8. Integración del sitio ([https://github.com/five-smart-farm-creators/ichu-website/pull/17](https://github.com/five-smart-farm-creators/ichu-website/pull/17)) · Correcciones de rutas de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/49](https://github.com/five-smart-farm-creators/ichu-web-service/pull/49)) · Alineación del cliente móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24))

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
| `ichu-website` ([https://github.com/five-smart-farm-creators/ichu-website](https://github.com/five-smart-farm-creators/ichu-website)) | [https://github.com/five-smart-farm-creators/ichu-website/commits/78d2120](https://github.com/five-smart-farm-creators/ichu-website/commits/78d2120) | [https://github.com/five-smart-farm-creators/ichu-website/commits/95add4a](https://github.com/five-smart-farm-creators/ichu-website/commits/95add4a) |
| `ichu-web-service` ([https://github.com/five-smart-farm-creators/ichu-web-service](https://github.com/five-smart-farm-creators/ichu-web-service)) | [https://github.com/five-smart-farm-creators/ichu-web-service/commits/5633425](https://github.com/five-smart-farm-creators/ichu-web-service/commits/5633425) | [https://github.com/five-smart-farm-creators/ichu-web-service/commits/e17e23a](https://github.com/five-smart-farm-creators/ichu-web-service/commits/e17e23a) |
| `ichu-web-app` ([https://github.com/five-smart-farm-creators/ichu-web-app](https://github.com/five-smart-farm-creators/ichu-web-app)) | [https://github.com/five-smart-farm-creators/ichu-web-app/commits/34ada2b](https://github.com/five-smart-farm-creators/ichu-web-app/commits/34ada2b) | [https://github.com/five-smart-farm-creators/ichu-web-app/commits/b67c4fc](https://github.com/five-smart-farm-creators/ichu-web-app/commits/b67c4fc) |
| `ichu-mobile-app` ([https://github.com/five-smart-farm-creators/ichu-mobile-app](https://github.com/five-smart-farm-creators/ichu-mobile-app)) | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/24b1520](https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/24b1520) | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/abb688e](https://github.com/five-smart-farm-creators/ichu-mobile-app/commits/abb688e) |
| `ichu-edge-service` ([https://github.com/five-smart-farm-creators/ichu-edge-service](https://github.com/five-smart-farm-creators/ichu-edge-service)) | [https://github.com/five-smart-farm-creators/ichu-edge-service/commits/d85e433](https://github.com/five-smart-farm-creators/ichu-edge-service/commits/d85e433) | [https://github.com/five-smart-farm-creators/ichu-edge-service/commits/3bc6a67](https://github.com/five-smart-farm-creators/ichu-edge-service/commits/3bc6a67) |
| `ichu-cattle-band-embedded-app` ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app)) | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/8a9671f](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/8a9671f) | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/4c6031e](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commits/4c6031e) |
| `ichu-alert-panel-embedded-app` ([https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app)) | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/353039b](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/353039b) | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/144393b](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commits/144393b) |
| `ichu-report` ([https://github.com/five-smart-farm-creators/ichu-report](https://github.com/five-smart-farm-creators/ichu-report)) | [https://github.com/five-smart-farm-creators/ichu-report/commits/6ae1982](https://github.com/five-smart-farm-creators/ichu-report/commits/6ae1982) | [https://github.com/five-smart-farm-creators/ichu-report/commits/10dee2b](https://github.com/five-smart-farm-creators/ichu-report/commits/10dee2b) |

</details>

##### Aportes verificables por integrante

- **Arrieta Quispe, Alison Jimena.** Actualizó el contenido de la página del equipo, precisó en OpenAPI la autenticación y las respuestas del lote de telemetría del Edge, y conectó la navegación de las vistas de bebederos en la aplicación móvil. [https://github.com/five-smart-farm-creators/ichu-website/commit/3197ba1](https://github.com/five-smart-farm-creators/ichu-website/commit/3197ba1) · [https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc](https://github.com/five-smart-farm-creators/ichu-web-service/commit/1fa7dbc) · [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/79c3440)
- **Avalos Cordova, Diego Andres.** Corrigió la carga de componentes compartidos en la Landing Page, aportó los adaptadores de persistencia e identidad Firebase de la API y desarrolló pantallas de cuenta y asesoría en la aplicación web. En la aplicación móvil integró la sincronización de registros de campo y la alineación de los clientes de alertas y telemetría con el backend. [https://github.com/five-smart-farm-creators/ichu-website/commit/d9f5b97](https://github.com/five-smart-farm-creators/ichu-website/commit/d9f5b97) · [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3fe5a39](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3fe5a39) · [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2856679](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2856679) · [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2a58548)
- **Awad Vargas, Giorgio Marzouk.** Corrigió la publicación de los fragmentos compartidos en GitHub Pages y la carga de recursos de la página de recuperación. En la API aportó los servicios y la persistencia de Cattle Information. En el informe incorporó el diseño de las entrevistas de validación. [https://github.com/five-smart-farm-creators/ichu-website/commit/6c82be2](https://github.com/five-smart-farm-creators/ichu-website/commit/6c82be2) · [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2b74959](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2b74959) · [https://github.com/five-smart-farm-creators/ichu-report/commit/03ca151](https://github.com/five-smart-farm-creators/ichu-report/commit/03ca151)
- **Contreras Leon, Flor de María.** Incorporó la consulta de asignaciones de collares para el Edge en la API central, conectó el dashboard web con alertas y datos del hato, y añadió las pantallas móviles de gestión de animales. En el Edge implementó la recepción y sincronización de telemetría y automatizó la integración de ambos firmwares con el servicio en Wokwi. [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ada0ae9) · [https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc](https://github.com/five-smart-farm-creators/ichu-web-app/commit/88c0cbc) · [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2396358) · [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/f8fba66) · [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a7830ef](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a7830ef) · [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/3dc8eab](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/3dc8eab)
- **Sanchez Arenas, Manuel Angel.** Ajustó rutas y pruebas de integración de Planning en la API. En la aplicación móvil desarrolló el modelo y la consulta autorizada de alertas del Edge y cubrió la integración de la ruta con pruebas. Commits de Planning ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits](https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits)) · Commits de alertas del Edge ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits)) · [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f195f2d)

##### Capturas de GitHub Insights y commits

Las Figuras 6.31 y 6.32 muestran la actividad semanal que GitHub Insights presenta para `main` con el intervalo del sprint. La tabla utiliza además `develop` para incluir el trabajo de desarrollo integrado en esa rama. Alcance del gráfico de colaboradores de GitHub ([https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-a-projects-contributors](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-a-projects-contributors))

![GitHub Insights del sitio web con contribuciones semanales a main del 4 al 14 de noviembre de 2026](assets/images/collaboration/commits/sprint-2-insights-website.jpg)

*Figura 6.33. GitHub Insights de la Landing Page. Se observa la actividad semanal de commits en `main` para el intervalo seleccionado. Gráfico del sitio ([https://github.com/five-smart-farm-creators/ichu-website/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z](https://github.com/five-smart-farm-creators/ichu-website/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z))*

![GitHub Insights de la aplicación web con contribuciones semanales a main del 4 al 14 de noviembre de 2026](assets/images/collaboration/commits/sprint-2-insights-web-app.jpg)

*Figura 6.34. GitHub Insights de la aplicación web. En el intervalo seleccionado, la barra de la segunda semana de noviembre concentra la mayor actividad visible. Gráfico de la aplicación web ([https://github.com/five-smart-farm-creators/ichu-web-app/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z](https://github.com/five-smart-farm-creators/ichu-web-app/graphs/contributors?from=2026-11-04T05%3A00%3A00Z&to=2026-11-15T04%3A59%3A59Z))*

![Historial de commits del sitio web con cambios de contenido de Alison y ajustes de publicación de Giorgio](assets/images/collaboration/commits/sprint-2-commits-website.jpg)

*Figura 6.35. Historial de `develop` de la Landing Page. Se identifican los cambios de Alison en contenidos y las correcciones e integraciones de Giorgio en los recursos publicados. Historial del sitio ([https://github.com/five-smart-farm-creators/ichu-website/commits/95add4a](https://github.com/five-smart-farm-creators/ichu-website/commits/95add4a))*

![Pull request 47 de la API central con commits registrados para las correcciones de Planning](assets/images/collaboration/commits/sprint-2-commits-api-planning.jpg)

*Figura 6.36. Commits del PR 47 de la API central. GitHub muestra los ajustes de rutas realizados por Manuel y la integración a `develop` efectuada por Diego. Historial del PR 47 ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits](https://github.com/five-smart-farm-creators/ichu-web-service/pull/47/commits))*

![Pull request 8 de la aplicación web con commits sobre cuentas, perfiles y acceso al hato](assets/images/collaboration/commits/sprint-2-commits-web-app.jpg)

*Figura 6.37. Commits del PR 8 de la aplicación web. Los cambios de Flor incorporan la búsqueda de unidades por código de acceso, las traducciones y las vistas de cuenta y asesoría. Historial del PR 8 ([https://github.com/five-smart-farm-creators/ichu-web-app/pull/8/commits](https://github.com/five-smart-farm-creators/ichu-web-app/pull/8/commits))*

![Pull request 22 de la aplicación móvil con commits de la vista de alertas del Edge](assets/images/collaboration/commits/sprint-2-commits-mobile-edge-alerts.jpg)

*Figura 6.38. Commits del PR 22 de la aplicación móvil. El listado muestra el modelo y la lectura autorizada de alertas desarrollados por Manuel. Diego integró la rama en `develop`. Historial del PR 22 ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22/commits))*

##### Interpretación de la colaboración

La API central reunió commits de los cinco integrantes. Junto con las aplicaciones web y móvil sumó **490 de los 568 commits** registrados en repositorios de software. La colaboración también se observa dentro de cambios concretos. En el PR 47 de la API, Manuel ajustó las rutas de Planning y Diego actualizó las pruebas de planes de nutrición. En el PR 22 de la aplicación móvil, el modelo y la lectura autorizada de alertas del Edge se integraron en la misma rama que la vista que las presenta. El PR 24 registró después los ajustes a los contratos de telemetría, alertas y asesoría del backend. [https://github.com/five-smart-farm-creators/ichu-web-service/commit/2554bc8](https://github.com/five-smart-farm-creators/ichu-web-service/commit/2554bc8) · Integración móvil de alertas ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/22)) · Alineación de contratos ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/24))

En el Edge, el collar y el panel, la autoría de los commits revisados se concentró en Flor. Los flujos de GitHub Actions enlazaron el trabajo de esos tres repositorios mediante ejecuciones del Edge y simulaciones de los firmwares, documentadas en la sección 6.2.2.8. Los recuentos reflejan actividad de versionado y se interpretan junto con el contenido de los cambios y las integraciones observadas.

### 6.2.3. Sprint 3

El informe sitúa el inicio del Sprint 3 el 15 de noviembre de 2026. El inventario del sprint identifica 12 de las 15 historias iniciales con código del Sprint 2. La incorporación de cuatro historias de EP-12, relativas al controlador del abrevadero, elevó el alcance a 19 historias y 86 Story Points. El sprint incluye la migración del collar y el panel al Modest IoT Nano Framework y las notificaciones locales de la aplicación móvil. El estado de las integraciones citado en esta sección corresponde al 3 de diciembre de 2026.

#### 6.2.3.1. Sprint Planning 3

<table>
  <colgroup>
    <col style="width: 34%;"/>
    <col style="width: 66%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th align="left" scope="row" width="34%">Sprint #</th>
      <td>Sprint 3</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Planning Background</th>
    </tr>
    <tr>
      <td>Date</td>
      <td>2026-12-02</td>
    </tr>
    <tr>
      <td>Time</td>
      <td>01:14 AM (hora de Lima, UTC-5)</td>
    </tr>
    <tr>
      <td>Location</td>
      <td>Virtual, por videollamada en Discord.</td>
    </tr>
    <tr>
      <td>Prepared By</td>
      <td>Contreras Leon, Flor de María</td>
    </tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>Arrieta Quispe, Alison Jimena<br/>Avalos Cordova, Diego Andres<br/>Awad Vargas, Giorgio Marzouk<br/>Contreras Leon, Flor de María<br/>Sanchez Arenas, Manuel Angel</td>
    </tr>
    <tr>
      <td>Sprint Period</td>
      <td>Del 15 de noviembre de 2026 a la entrega final.</td>
    </tr>
    <tr>
      <td>Sprint 2 Review Summary</td>
      <td>El Sprint 2 integró la API central con la aplicación web y la aplicación móvil, el Edge, el collar y el panel de alertas, y publicó la API en Render, la web en Firebase Hosting y la Landing Page en GitHub Pages. De las 32 historias del Sprint 2, 29 cuentan con endpoints y pantallas implementados en el código; quedan TS-11 (notificaciones por un proveedor externo), TS-16 y TS-17 (consultas de la aplicación móvil al Edge por la red local). Además se adelantaron 12 historias del Sprint 3.</td>
    </tr>
    <tr>
      <td>Sprint 2 Retrospective Summary</td>
      <td>Según los commits del Sprint 2 (6.2.2.9), los cinco integrantes aportaron a la API central y la aplicación móvil avanzó con Diego (67), Manuel (32), Flor (14) y Alison (13). Como aspecto por mejorar, la aplicación web, el Edge, el collar y el panel concentraron sus commits en una sola integrante (Flor: 91, 30, 20 y 9), y 3 de las 32 historias quedaron sin completar (TS-11, TS-16 y TS-17). El equipo acordó revisar en pareja cada pull request antes de fusionarlo en <code>develop</code>, repartir el trabajo de los dispositivos IoT y cerrar primero las historias pendientes.</td>
    </tr>
    <tr>
      <th align="left" colspan="2">Sprint Goal &amp; User Stories</th>
    </tr>
    <tr>
      <td>Sprint 3 Goal</td>
      <td><em>Our focus is on</em> letting ranchers and veterinarians receive every new critical alert of the herd on their phones and use the mobile application in the field.<br/><em>We believe it delivers</em> timely care of animals at risk, wherever the rancher is, to ranchers and their veterinarians.<br/><em>This will be confirmed when</em> ranchers and veterinarians receive on their phones the notification of a critical alert raised by a collar, open it and register the finding and the action taken, and the test users install the mobile application from the shared invitation and use it with their own herd.</td>
    </tr>
    <tr>
      <td>Sprint 3 Velocity</td>
      <td>En el Sprint Planning 3 el equipo acordó una capacidad de 86 Story Points. Como antecedente, el inventario de código del Sprint 2 suma 208 Story Points: 159 de historias de esa iteración y 49 de historias adelantadas del Sprint 3. Su aceptación queda sujeta a la Sprint Review.</td>
    </tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>86 Story Points en 19 historias del alcance actualizado. El subconjunto inicial de TS-02, US-18 y US-27 suma 16 Story Points. La tabla de 6.2.3.3 registra los cambios de alcance y el estado de cada historia.</td>
    </tr>
  </tbody>
</table>

![Videollamada del Sprint Planning 3 en Discord con los integrantes del equipo](assets/images/collaboration/sprint-3-planning-meeting.png)

*Figura 6.39. Videollamada del Sprint Planning 3 en Discord, el 2 de diciembre de 2026 a la 01:14 AM.*

#### 6.2.3.2. Aspect Leaders and Collaborators

La distribución se deriva de los commits de autoría de cada repositorio desde el 15 de noviembre de 2026, en todas sus ramas y sin commits de fusión. El líder es el integrante con más commits; los colaboradores son los demás integrantes del equipo, con sus commits en ese repositorio. Entre paréntesis figura la cantidad de commits.

| Aspecto | Líder | Colaboradores |
|---|---|---|
| Embedded Applications: collar y panel de alertas | Contreras Leon, Flor de María (20) | Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Embedded Application: controlador del abrevadero | Arrieta Quispe, Alison Jimena (55) | Contreras Leon, Flor de María (4); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Edge Service | Contreras Leon, Flor de María (10) | Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Web Services | Contreras Leon, Flor de María (14) | Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Web Application | Contreras Leon, Flor de María (14) | Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Mobile Application | Contreras Leon, Flor de María (17) | Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Awad Vargas, Giorgio Marzouk (0); Sanchez Arenas, Manuel Angel (0) |
| Landing Page | Avalos Cordova, Diego Andres (4) | Arrieta Quispe, Alison Jimena (2); Awad Vargas, Giorgio Marzouk (0); Contreras Leon, Flor de María (0); Sanchez Arenas, Manuel Angel (0) |
| Project Report | Contreras Leon, Flor de María (33) | Awad Vargas, Giorgio Marzouk (7); Arrieta Quispe, Alison Jimena (0); Avalos Cordova, Diego Andres (0); Sanchez Arenas, Manuel Angel (0) |

#### 6.2.3.3. Sprint Backlog 3

La primera tabla muestra el estado de las 19 historias que el Capítulo III asigna al Sprint 3, con la evidencia que lo respalda. La segunda reúne el trabajo técnico que el equipo incorporó al sprint.

![Backlog del Sprint 3 en Jira](assets/images/collaboration/jira-sprint-3-backlog.png)

*Figura 6.40. Backlog del sprint ICHU Sprint 3 (15 de noviembre al 6 de diciembre de 2026) en Jira, con 22 actividades. El contador del sprint marca 0 puntos por hacer, 23 en curso y 78 terminados; las historias visibles figuran en Listo.*

URL del Sprint 3 en Jira: [https://tinyurl.com/2pyp64yh](https://tinyurl.com/2pyp64yh)

| Historia | Estado | Evidencia | Puntos |
|---|---|---|---:|
| TS-02 — Operar el collar en modo de bajo consumo | Hecha | El cambio incorpora suspensión profunda, reanudación por temporizador o movimiento y una prueba de simulación; se fusionó el 3 de diciembre de 2026. La autonomía física queda por medir. PR #17 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17)) | 5 |
| TS-19 — Consultar indicadores autorizados desde la aplicación web | Implementada en el Sprint 2 | `GET /api/v1/ranches/{ranchId}/dashboard` | 5 |
| US-29 — Consultar los indicadores del hato | Implementada en el Sprint 2 | Dashboard de la aplicación web | 5 |
| US-08 — Actualizar la etapa productiva de un animal | Implementada en el Sprint 2 | `PATCH /api/v1/ranches/{ranchId}/cattle/{cattleId}/life-stage` | 2 |
| US-09 — Registrar la baja de un animal | Implementada en el Sprint 2 | `POST /api/v1/ranches/{ranchId}/cattle/{cattleId}/deactivations` | 3 |
| US-18 — Identificar un posible evento reproductivo | Hecha | La API calcula un indicador de posible celo a partir de telemetría y la web presenta las lecturas que lo sustentan para la evaluación profesional. PR #59 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/59](https://github.com/five-smart-farm-creators/ichu-web-service/pull/59)) · PR #29 de la web ([https://github.com/five-smart-farm-creators/ichu-web-app/pull/29](https://github.com/five-smart-farm-creators/ichu-web-app/pull/29)) | 8 |
| US-30 — Analizar tendencias y distribución del hato | Implementada en el Sprint 2 | `GET /api/v1/ranches/{ranchId}/trends` y `epidemiological-curves` | 5 |
| US-31 — Exportar un reporte ejecutivo | Implementada en el Sprint 2 | `GET /api/v1/ranches/{ranchId}/reports/executive` | 5 |
| US-39 — Solicitar autorización sobre una nueva unidad productiva | Implementada en el Sprint 2 | `POST /api/v1/veterinary-access-requests` | 3 |
| US-23 — Registrar una intervención clínica | Implementada en el Sprint 2 | `POST /api/v1/ranches/{ranchId}/clinical-interventions` | 5 |
| US-41 — Consultar el periodo de retiro vigente de un animal | Implementada en el Sprint 2 | `GET /api/v1/ranches/{ranchId}/withdrawal-periods` | 3 |
| US-24 — Preparar una atención con información previa | Implementada en el Sprint 2 | Telemetría y operaciones del animal | 3 |
| US-14 — Consultar el historial biométrico de un animal | Implementada en el Sprint 2 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry?from&to` | 5 |
| US-26 — Programar una campaña sanitaria | Implementada en el Sprint 2 | `POST /api/v1/ranches/{ranchId}/planning-campaigns` | 5 |
| US-27 — Recibir el recordatorio de una faena programada | Hecha | La API lista faenas próximas con animales pendientes, la web las muestra en el calendario y el móvil genera avisos locales mientras está en primer plano. PR #58 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/58](https://github.com/five-smart-farm-creators/ichu-web-service/pull/58)) · PR #28 de la web ([https://github.com/five-smart-farm-creators/ichu-web-app/pull/28](https://github.com/five-smart-farm-creators/ichu-web-app/pull/28)) · PR #30 del móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/30](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/30)) | 3 |
| TS-13 — Capturar la temperatura del agua y controlar el calentamiento | Hecha | La rama principal contiene el control local. El PR #3, fusionado el 3 de diciembre de 2026, agrega el envío de lecturas al Edge. Versión del controlador en main ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/773937c](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/773937c)) · PR #3 del controlador ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3)) | 8 |
| TS-14 — Sincronizar los registros del abrevadero desde el nodo de borde | Integrada; falta confirmar la sincronización con la API central | El PR se fusionó el 3 de diciembre de 2026. La prueba manual registró la recepción y el reenvío idempotente en el Edge. La API central rechazó la lectura porque faltaba registrar y asignar el controlador al abrevadero. PR #18 del Edge ([https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18](https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18)) | 8 |
| US-54 — Consultar la temperatura del agua del abrevadero | Hecha | La rama `feature/restore-water-troughs`, fusionada el 2 de diciembre de 2026, recupera la vista y agrega el estado actual y un historial de 24 horas. PR #27 de la web ([https://github.com/five-smart-farm-creators/ichu-web-app/pull/27](https://github.com/five-smart-farm-creators/ichu-web-app/pull/27)) | 3 |
| US-56 — Verificar el estado del abrevadero durante la faena | Implementada en el Sprint 2 | Vista de abrevaderos de la aplicación móvil | 2 |
|  | **Total previsto** |  | **86** |

| Historia relacionada | Trabajo del sprint | Estado | Evidencia |
|---|---|---|---|
| TS-01, TS-21 | Migrar el collar y el panel de alertas al Modest IoT Nano Framework | Hecha | Versiones `v0.2.0` de ambos firmwares |
| TS-04 | Aceptar la clave del collar en la cabecera `Authorization: ApiKey` | Hecha | PR #17 de `ichu-edge-service` |
| US-16 | Mostrar notificaciones locales de las alertas nuevas con la aplicación móvil en primer plano | Publicada en `v0.2.0` | PR #25 de la aplicación móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/25](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/25)) |
| — | Compilar un APK de release y un IPA sin firmar configurados contra producción | Integrada en `develop` | PR #28 de la aplicación móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/28](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/28)) · Ejecución de Test builds ([https://github.com/five-smart-farm-creators/ichu-mobile-app/actions/runs/45710023437](https://github.com/five-smart-farm-creators/ichu-mobile-app/actions/runs/45710023437)) |
| US-29 | Contar las preñeces confirmadas por diagnóstico en el dashboard | Hecha | PR #57 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/57](https://github.com/five-smart-farm-creators/ichu-web-service/pull/57)) |
| — | Mostrar dos paneles en tabletas de la aplicación móvil | Hecha | PR #29 de la aplicación móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/29](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/29)) |
| TS-01 | Mapa de pines del ESP32 clásico para el prototipo físico del collar | Hecha | PR #15 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/15](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/15)) |
| TS-01 | Iniciar el contador de arranques con un valor aleatorio tras un flasheo nuevo, para no repetir identificadores de evento | Hecha | PR #16 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/16](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/16)) |
| TS-21 | Soportar el LCD paralelo del prototipo físico del panel | Hecha | PR #12 del panel ([https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/pull/12](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/pull/12)) |
| — | Corregir el informe para la entrega final | En revisión | PR #57 del informe ([https://github.com/five-smart-farm-creators/ichu-report/pull/57](https://github.com/five-smart-farm-creators/ichu-report/pull/57)) |

##### Tabla de control de estado del Sprint 3

La tabla de control de estado descompone cada historia del Sprint 3 en tareas por producto, con su estimación en horas, el responsable según los líderes de la sección 6.2.3.2 y la autoría de los commits de cada producto, y su estado. La estimación reparte dos horas por Story Point entre las tareas de cada historia.

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---:|---|---|
| TS-02 | Operar el collar en modo de bajo consumo | TS-02-T1 | Collar: firmware | Implementar en el firmware del collar (ESP32) el comportamiento de la historia y su escenario de simulación en Wokwi. | 5 | Contreras Leon, Flor de María | Done |
| TS-02 | Operar el collar en modo de bajo consumo | TS-02-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| TS-19 | Consultar indicadores autorizados desde la aplicación web | TS-19-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 5 | Contreras Leon, Flor de María | Done |
| TS-19 | Consultar indicadores autorizados desde la aplicación web | TS-19-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-29 | Consultar los indicadores del hato | US-29-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-29 | Consultar los indicadores del hato | US-29-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-29 | Consultar los indicadores del hato | US-29-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-08 | Actualizar la etapa productiva de un animal | US-08-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-08 | Actualizar la etapa productiva de un animal | US-08-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 1 | Contreras Leon, Flor de María | Done |
| US-08 | Actualizar la etapa productiva de un animal | US-08-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 1 | Contreras Leon, Flor de María | Done |
| US-09 | Registrar la baja de un animal | US-09-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-09 | Registrar la baja de un animal | US-09-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-09 | Registrar la baja de un animal | US-09-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-18 | Identificar un posible evento reproductivo | US-18-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 6 | Contreras Leon, Flor de María | Done |
| US-18 | Identificar un posible evento reproductivo | US-18-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 5 | Contreras Leon, Flor de María | Done |
| US-18 | Identificar un posible evento reproductivo | US-18-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Contreras Leon, Flor de María | Done |
| US-30 | Analizar tendencias y distribución del hato | US-30-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-30 | Analizar tendencias y distribución del hato | US-30-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-30 | Analizar tendencias y distribución del hato | US-30-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-31 | Exportar un reporte ejecutivo | US-31-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-31 | Exportar un reporte ejecutivo | US-31-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-31 | Exportar un reporte ejecutivo | US-31-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-39 | Solicitar autorización sobre una nueva unidad productiva | US-39-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-39 | Solicitar autorización sobre una nueva unidad productiva | US-39-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-39 | Solicitar autorización sobre una nueva unidad productiva | US-39-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-23 | Registrar una intervención clínica | US-23-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-23 | Registrar una intervención clínica | US-23-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-23 | Registrar una intervención clínica | US-23-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-41 | Consultar el periodo de retiro vigente de un animal | US-41-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-41 | Consultar el periodo de retiro vigente de un animal | US-41-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-41 | Consultar el periodo de retiro vigente de un animal | US-41-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-24 | Preparar una atención con información previa | US-24-T1 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-24 | Preparar una atención con información previa | US-24-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-14 | Consultar el historial biométrico de un animal | US-14-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-14 | Consultar el historial biométrico de un animal | US-14-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-14 | Consultar el historial biométrico de un animal | US-14-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-26 | Programar una campaña sanitaria | US-26-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 4 | Contreras Leon, Flor de María | Done |
| US-26 | Programar una campaña sanitaria | US-26-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 3 | Contreras Leon, Flor de María | Done |
| US-26 | Programar una campaña sanitaria | US-26-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 3 | Contreras Leon, Flor de María | Done |
| US-27 | Recibir el recordatorio de una faena programada | US-27-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 3 | Contreras Leon, Flor de María | Done |
| US-27 | Recibir el recordatorio de una faena programada | US-27-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 1 | Contreras Leon, Flor de María | Done |
| US-27 | Recibir el recordatorio de una faena programada | US-27-T3 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 1 | Contreras Leon, Flor de María | Done |
| US-27 | Recibir el recordatorio de una faena programada | US-27-T4 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 1 | Contreras Leon, Flor de María | Done |
| TS-13 | Capturar la temperatura del agua y controlar el calentamiento | TS-13-T1 | Abrevadero: firmware del controlador | Implementar en el firmware del controlador del abrevadero el comportamiento de la historia y su envío al Edge. | 8 | Arrieta Quispe, Alison Jimena | Done |
| TS-13 | Capturar la temperatura del agua y controlar el calentamiento | TS-13-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 8 | Arrieta Quispe, Alison Jimena | Done |
| TS-14 | Sincronizar los registros del abrevadero desde el nodo de borde | TS-14-T1 | Edge: servicio y endpoint local | Implementar en el Edge Service (Flask) la lógica local, su persistencia en SQLite y el endpoint correspondiente. | 6 | Arrieta Quispe, Alison Jimena | Done |
| TS-14 | Sincronizar los registros del abrevadero desde el nodo de borde | TS-14-T2 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 5 | Arrieta Quispe, Alison Jimena | Done |
| TS-14 | Sincronizar los registros del abrevadero desde el nodo de borde | TS-14-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 5 | Arrieta Quispe, Alison Jimena | To-Review |
| US-54 | Consultar la temperatura del agua del abrevadero | US-54-T1 | API: dominio, aplicación y endpoint | Implementar en la API central las reglas del bounded context, el servicio de comandos o consultas y el endpoint documentado en Swagger. | 2 | Contreras Leon, Flor de María | Done |
| US-54 | Consultar la temperatura del agua del abrevadero | US-54-T2 | Web: vista e integración | Construir la vista de la aplicación web con Angular Material, sus textos en inglés y español y la llamada al servicio correspondiente. | 2 | Contreras Leon, Flor de María | Done |
| US-54 | Consultar la temperatura del agua del abrevadero | US-54-T3 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |
| US-56 | Verificar el estado del abrevadero durante la faena | US-56-T1 | Móvil: pantalla e integración | Construir la pantalla de la aplicación móvil en Flutter y su integración con la API central o el Edge. | 2 | Contreras Leon, Flor de María | Done |
| US-56 | Verificar el estado del abrevadero durante la faena | US-56-T2 | Pruebas y verificación | Escribir las pruebas unitarias, de integración o de aceptación de la historia y verificar sus criterios de aceptación. | 2 | Contreras Leon, Flor de María | Done |

#### 6.2.3.4. Development Evidence for Sprint Review

La tabla reúne los principales commits de desarrollo desde el 15 de noviembre de 2026. Incluye cambios publicados y cambios que continúan en revisión según el estado de cada historia en 6.2.3.3.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| ichu-mobile-app | `release/v0.2.0` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fbbfd51](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/fbbfd51) | chore(release): prepare v0.2.0 | — | 2026-11-25 |
| ichu-mobile-app | `feature/iot-alert-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f984757](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/f984757) | fix(operations-monitoring): decode stored alert ids as strings | Also builds iOS for the simulator in CI, since device builds need an Apple signing team. | 2026-11-25 |
| ichu-mobile-app | `feature/iot-alert-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0eb06f6](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/0eb06f6) | feat(operations-monitoring): notify new iot alerts on android and ios | Foreground polling of pending ranch alerts with local notifications, production config template, com.smartfarm.ichu app ids and Flutter CI jobs for Android tests and an iOS build. | 2026-11-25 |
| ichu-web-app | `feature/restore-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/2973a18](https://github.com/five-smart-farm-creators/ichu-web-app/commit/2973a18) | feat(iot-assets): show water trough status and its 24-hour history | The statuses are read beside the troughs, so a failed status read keeps the list visible behind a notice. | 2026-11-30 |
| ichu-web-app | `feature/restore-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/6069264](https://github.com/five-smart-farm-creators/ichu-web-app/commit/6069264) | feat(operations-monitoring): expose water trough status and readings | The API reads a controller's period with microsecond precision, so the repository pads the millisecond timestamps before sending them. | 2026-11-30 |
| ichu-web-app | `feature/restore-water-troughs` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/da40f7a](https://github.com/five-smart-farm-creators/ichu-web-app/commit/da40f7a) | feat(iot-assets): show water troughs and water controllers again | Reverts the hiding of commit 7997479, because the water trough controller is back in scope. | 2026-11-30 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d8cdd9f](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/d8cdd9f) | fix(monitoring): accept the full ds18b20 range for water readings | — | 2026-12-01 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7929b93](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/7929b93) | fix(monitoring): keep water readings pending during cloud outages | — | 2026-11-30 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b81b4c5](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/b81b4c5) | feat(monitoring): synchronize water readings with the ICHU cloud | Each water reading goes in its own request, so a refusal rejects only that reading. An outage counts an attempt on the reading it interrupted and ends the cycle, leaving the rest pending for the next one. | 2026-11-30 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/dca4c54](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/dca4c54) | feat(monitoring): accept water readings from trough controllers | — | 2026-11-30 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0384e87](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/0384e87) | feat(monitoring): persist water readings idempotently | — | 2026-11-30 |
| ichu-edge-service | `feature/water-readings` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/427ad8a](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/427ad8a) | feat(monitoring): add water reading domain model | — | 2026-11-30 |
| ichu-edge-service | `feature/authorization-api-key` | [https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4c1de3e](https://github.com/five-smart-farm-creators/ichu-edge-service/commit/4c1de3e) | feat(iam): accept the device key in an Authorization ApiKey header | — | 2026-11-24 |
| ichu-cattle-band-embedded-app | `release/v0.2.0` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a3d5e34](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/a3d5e34) | chore(release): prepare v0.2.0 | — | 2026-11-25 |
| ichu-cattle-band-embedded-app | `feature/modest-iot-framework` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/abc82a3](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/abc82a3) | fix: keep the dallastemperature driver and flash the merged wokwi image | — | 2026-11-25 |
| ichu-cattle-band-embedded-app | `feature/modest-iot-framework` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/65d0926](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/65d0926) | refactor: run the collar on the modest iot nano framework | — | 2026-11-24 |
| ichu-alert-panel-embedded-app | `release/v0.2.0` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/e4cfe5e](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/e4cfe5e) | chore(release): prepare v0.2.0 | — | 2026-11-25 |
| ichu-alert-panel-embedded-app | `feature/modest-iot-framework` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/944a60d](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/944a60d) | refactor: run the alert panel on the modest iot nano framework | — | 2026-11-24 |
| ichu-water-temperature-controller-embedded-app | `feature/edge-water-readings` | [https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/d346ed0](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/d346ed0) | feat(connectivity): report water readings to the edge | Regulation keeps running without the network: a task pinned to core 0 posts the latest reading and heater state, while loop() only hands over one pending snapshot under a mutex. | 2026-12-01 |
| ichu-water-temperature-controller-embedded-app | `feature/edge-water-readings` | [https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/ca0b982](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/ca0b982) | build(config): copy the credentials headers into the compile folder | The sketch includes its credentials header from the folder that holds sketch.ino, so the build scripts and the CI compile step copy the template and any local copy. | 2026-12-01 |
| ichu-water-temperature-controller-embedded-app | `feature/edge-water-readings` | [https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/c837ce5](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/commit/c837ce5) | chore(config): ignore local secrets and add the template header | Wi-Fi and Edge credentials stay out of Git; the committed template only holds placeholders that the local copy replaces. | 2026-12-01 |
| ichu-web-service | `feature/heat-indicator` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/f364c4d](https://github.com/five-smart-farm-creators/ichu-web-service/commit/f364c4d) | feat(operations-monitoring): expose the heat indicator endpoint | GET api/v1/ranches/{ranchId}/cattle/{cattleId}/heat-indicator returns the evaluation with its criterion, baseline, recent window and supporting readings. The response is a hypothesis for professional assessment. | 2026-12-01 |
| ichu-web-app | `feature/heat-indicator` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/c32e555](https://github.com/five-smart-farm-creators/ichu-web-app/commit/c32e555) | feat(operations-monitoring): show possible heat card on reproduction | — | 2026-12-01 |
| ichu-web-service | `feature/planning-reminders` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccfeaa2](https://github.com/five-smart-farm-creators/ichu-web-service/commit/ccfeaa2) | feat(planning): expose planning reminders endpoint | GET api/v1/ranches/{ranchId}/planning-reminders lists the due reminders. leadDays accepts whole days from 1 to 30 and defaults to 3. | 2026-12-01 |
| ichu-web-app | `feature/planning-reminders` | [https://github.com/five-smart-farm-creators/ichu-web-app/commit/c56d2f9](https://github.com/five-smart-farm-creators/ichu-web-app/commit/c56d2f9) | feat(planning): show upcoming reminders with a lead-days selector | — | 2026-12-01 |
| ichu-mobile-app | `feature/planning-reminders` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/33ab9e5](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/33ab9e5) | feat(planning): announce each due planning reminder once | — | 2026-12-01 |
| ichu-cattle-band-embedded-app | `feature/low-power-profile` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/1f9cbda](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/1f9cbda) | feat(connectivity): sleep after rest and wake on the timer | — | 2026-12-01 |
| ichu-cattle-band-embedded-app | `feature/low-power-profile` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/cec039d](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/cec039d) | feat(sensors): wake the collar from deep sleep on motion | — | 2026-12-01 |
| ichu-cattle-band-embedded-app | `feature/fresh-flash-event-ids` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/ba16d3b](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/ba16d3b) | fix(clock): start the boot counter at a random value on a fresh flash | — | 2026-11-27 |
| ichu-cattle-band-embedded-app | `feature/classic-esp32-pins` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/58baf68](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/58baf68) | feat(config): add the classic esp32 pin map for the physical prototype | — | 2026-11-30 |
| ichu-alert-panel-embedded-app | `feature/parallel-lcd-panel` | [https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/e3b72ea](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/commit/e3b72ea) | feat(display): support the parallel lcd of the physical prototype | — | 2026-11-30 |
| ichu-cattle-band-embedded-app | `feature/low-power-profile` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/50f564d](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/50f564d) | Merge remote-tracking branch 'origin/develop' into feature/low-power-profile | — | 2026-12-03 |

#### 6.2.3.5. Testing Suite Evidence for Sprint Review

La versión `v0.2.0` de la aplicación móvil incluye pruebas de widgets y de unidad. Los firmwares del collar y del panel cuentan con los escenarios de Wokwi CI descritos en 6.2.2.5. Las comprobaciones adicionales del Sprint 3 se registraron en los PR de cada producto.

| Historia | Comprobación | Resultado registrado |
|---|---|---|
| TS-02 | Compilación ESP32-S3 y nuevo escenario `tests/collar-power.test.yaml` | En CI, el firmware compiló y el escenario de Wokwi registró la suspensión, el despertar por temporizador y el rechazo de un intervalo fuera de límites. La prueba de extremo a extremo con el Edge no se ejecutó porque el servicio público de túneles `bore.pub` estaba caído desde el 1 de diciembre de 2026. En la ejecución previa a la fusión, el 3 de diciembre, la simulación no corrió porque se agotaron los minutos gratuitos de CI de Wokwi del mes; el firmware sí compiló en local para el ESP32 clásico. PR #17 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17)) · Ejecución de CI ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/actions/runs/46811609058](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/actions/runs/46811609058)) |
| US-18 | Pruebas unitarias del indicador de posible celo | El PR de la API informa que las unitarias pasaron. Las pruebas de integración y BDD quedaron a cargo de CI. PR #59 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/59](https://github.com/five-smart-farm-creators/ichu-web-service/pull/59)) |
| US-27 | Pruebas unitarias de Planning y escenario BDD `ReceivePlanningReminders.feature` | El PR de la API informa 107 pruebas unitarias aprobadas en local. La integración y el escenario BDD quedaron a cargo de CI. PR #58 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/58](https://github.com/five-smart-farm-creators/ichu-web-service/pull/58)) |
| TS-13 | Pruebas nativas de regulación y verificación del firmware | El PR informa que las pruebas nativas pasaron en local. El flujo Firmware checks finalizó correctamente. PR #3 del controlador ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3)) · Ejecución de CI ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/actions/runs/46605975320](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/actions/runs/46605975320)) |
| TS-14 | Pruebas unitarias del Edge y envío de una lectura a la API central | El PR registra 239 pruebas unitarias aprobadas en local. En la prueba manual, el Edge respondió `201` y `200` al reintento. Quedó pendiente confirmar la sincronización de una lectura con un controlador registrado y asignado. PR #18 del Edge ([https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18](https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18)) |
| US-54 | Flujo CI de la rama que restablece la vista del abrevadero | El flujo CI finalizó correctamente. Ejecución de la web ([https://github.com/five-smart-farm-creators/ichu-web-app/actions/runs/46605968590](https://github.com/five-smart-farm-creators/ichu-web-app/actions/runs/46605968590)) |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| ichu-mobile-app | `—` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/83716bc](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/83716bc) | ci: render the main screens from the widget tests | Runs only on this branch: it inserts captures into existing widget tests and uploads the PNGs, which the report uses as mobile mock-ups. Not meant to be merged. | 2026-11-25 |
| ichu-mobile-app | `feature/mobile-test-builds` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b3a761b](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/b3a761b) | ci: publish production apk and unsigned ipa test builds | — | 2026-11-25 |
| ichu-mobile-app | `feature/iot-alert-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/deed159](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/deed159) | test(operations-monitoring): cancel alert polling before timer checks | — | 2026-11-25 |
| ichu-mobile-app | `feature/iot-alert-notifications` | [https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2b2f174](https://github.com/five-smart-farm-creators/ichu-mobile-app/commit/2b2f174) | test(operations-monitoring): disable alert polling in app widget tests | — | 2026-11-25 |
| ichu-cattle-band-embedded-app | `feature/modest-iot-framework` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/971c70b](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/971c70b) | ci: give wokwi a trimmed full flash image of the collar | — | 2026-11-25 |
| ichu-web-service | `feature/heat-indicator` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/5b43a6b](https://github.com/five-smart-farm-creators/ichu-web-service/commit/5b43a6b) | test(operations-monitoring): cover the heat indicator | Unit tests cover the calculator rules, the criterion and the query service, including every page of the eight days. An API test and a BDD scenario cover the endpoint contract for an animal without enough readings. | 2026-12-01 |
| ichu-web-service | `feature/planning-reminders` | [https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e59762](https://github.com/five-smart-farm-creators/ichu-web-service/commit/3e59762) | test(planning): cover planning reminders with unit, API and BDD tests | Unit tests cover the lead time, the reminder policy, the pending count and the query service. An API test and a BDD scenario cover the endpoint contract. | 2026-12-01 |
| ichu-cattle-band-embedded-app | `feature/low-power-profile` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/222a0fb](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/222a0fb) | test(simulation): add the collar power scenario | — | 2026-12-01 |
| ichu-cattle-band-embedded-app | `feature/low-power-profile` | [https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/2d6c75d](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/commit/2d6c75d) | ci(simulation): run the collar power scenario in wokwi | — | 2026-12-01 |

#### 6.2.3.6. Execution Evidence for Sprint Review

Las capturas generadas desde las pruebas de widgets de la aplicación móvil se presentan en la sección 5.4.3. En Android e iOS, con la aplicación en primer plano, el cliente consulta cada 30 s las alertas pendientes sincronizadas con la API y emite una notificación local por alerta nueva. PR #25 de la aplicación móvil ([https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/25](https://github.com/five-smart-farm-creators/ichu-mobile-app/pull/25))

**Guías de uso de las aplicaciones.** Al cierre del Sprint 3, el uso de las dos aplicaciones queda documentado paso a paso con capturas de las versiones publicadas:

- [Anexo K. Guía de uso de la aplicación web](annexes/annex-k-web-app-user-guide.md): el administrador ganadero revisa su hato en **Mi hato**, registra animales y collares, agrupa el hato en lotes, dibuja las zonas de pastoreo, ajusta los rangos normales del monitoreo, atiende las alertas con su hallazgo y acción, y consulta los reportes y su plan.
- [Anexo L. Guía de uso de la aplicación móvil](annexes/annex-l-mobile-app-user-guide.md): en el campo, el usuario elige la unidad productiva, consulta y registra animales, revisa el monitoreo de cada uno, reconoce las alertas en la nube y guarda registros de campo con el gateway del rancho, aun sin Internet.

<p align="center">
  <img src="assets/images/user-guide/web/01-dashboard.jpg" alt="Panel Mi hato de la aplicación web" width="520">
  <img src="assets/images/user-guide/mobile/07-ranch-alerts.png" alt="Alertas de la unidad productiva en la aplicación móvil" width="180">
</p>

<p align="center"><em>Referencia: Mi hato en la aplicación web (Figura K.1) y alertas en la aplicación móvil (Figura L.5).</em></p>

##### Prototipo físico del collar y del panel de alertas

Durante el Sprint 3 el equipo armó en protoboard el collar y el panel de alertas. El collar usa un ESP32 clásico (ESP32-WROOM-32) en lugar del ESP32-S3 de la simulación, con la sonda DS18B20, el GPS NEO-6M, el sensor de pulso y el MQ-2; el MPU-6050 no forma parte de este prototipo. El panel usa una LCD 1602A paralela, sin el adaptador I2C de la simulación, junto con los tres LEDs y el buzzer. El firmware de cada dispositivo selecciona sus pines según la placa, de modo que la simulación en Wokwi no cambia:

| Dispositivo | Cambio para el prototipo físico | Pines en la placa física |
|---|---|---|
| Collar | PR #15 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/15](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/15)), fusionado el 3 de diciembre de 2026. | DS18B20 `GPIO4`, GPS RX `GPIO16` y TX `GPIO17`, batería `GPIO33`, pulso `GPIO34`, MQ-2 `GPIO35`. |
| Panel de alertas | PR #12 del panel ([https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/pull/12](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/pull/12)), fusionado el 3 de diciembre de 2026. | LCD en modo de 4 bits: RS `GPIO19`, E `GPIO23`, D4 `GPIO18`, D5 `GPIO5`, D6 `GPIO13`, D7 `GPIO32`. |

<p align="center">
  <img src="assets/images/iot/physical-prototype/01-collar-and-panel-boards.jpg" alt="Protoboards del collar y del panel de alertas sobre la mesa, con la LCD del panel sostenida en la mano" width="300">
  <img src="assets/images/iot/physical-prototype/04-collar-esp32-board.jpg" alt="Protoboard del collar con el ESP32, el GPS, el MQ-2 y el sensor de pulso encendido" width="300">
</p>

<p align="center"><em>Figura 6.41. Protoboards del collar (adelante) y del panel de alertas (atrás). Figura 6.42. Collar con el ESP32 alimentado por USB, el GPS NEO-6M, el MQ-2 y el sensor de pulso.</em></p>

<p align="center">
  <img src="assets/images/iot/physical-prototype/02-collar-sensors-close-up.jpg" alt="Detalle del sensor de pulso encendido, el MQ-2 y el GPS del collar" width="420">
  <img src="assets/images/iot/physical-prototype/05-collar-side-view.jpg" alt="Vista lateral del collar en protoboard con el MQ-2 encendido" width="230">
</p>

<p align="center"><em>Figura 6.43. Detalle del sensor de pulso, el MQ-2 y el GPS. Figura 6.44. Vista lateral del collar con el MQ-2 encendido.</em></p>

<p align="center">
  <img src="assets/images/iot/physical-prototype/03-panel-wiring.jpg" alt="Integrante del equipo cableando el panel de alertas con LEDs, buzzer y LCD" width="300">
  <img src="assets/images/iot/physical-prototype/06-panel-wiring-lcd.jpg" alt="Panel de alertas en protoboard con la LCD conectada por cable plano" width="300">
</p>

<p align="center"><em>Figura 6.45 y Figura 6.46. Cableado del panel de alertas: LEDs verde, amarillo y rojo, buzzer y LCD 1602A.</em></p>

<p align="center">
  <img src="assets/images/iot/physical-prototype/07-integrated-lcd-test.jpg" alt="Montaje con ESP32, MQ-2, GPS, sensor de pulso, sonda DS18B20 y LCD con el texto ICHU LCD TEST" width="620">
</p>

<p align="center"><em>Figura 6.47. Montaje con la LCD 1602A mostrando un texto de prueba (`ICHU LCD TEST`), junto con el MQ-2, el GPS, el sensor de pulso y la sonda DS18B20.</em></p>

<p align="center">
  <img src="assets/images/iot/physical-prototype/08-collar-and-panel-powered.jpg" alt="Collar y panel de alertas encendidos en dos protoboards, con la LCD del panel iluminada" width="420">
  <img src="assets/images/iot/physical-prototype/09-panel-lcd-backlight.jpg" alt="Panel de alertas con el ESP32 alimentado por USB, la LCD 1602A iluminada, los tres LEDs y el buzzer" width="315">
</p>

<p align="center"><em>Figura 6.48. Collar (izquierda) y panel de alertas (derecha) encendidos al mismo tiempo, cada uno con su ESP32 alimentado por USB. Figura 6.49. Panel de alertas con la LCD 1602A iluminada, los LEDs verde, amarillo y rojo y el buzzer.</em></p>

Resultados de la prueba del collar físico del 3 de diciembre de 2026, con el firmware del PR #15 cargado en la placa:

| Elemento | Resultado registrado |
|---|---|
| Envío al Edge y a la nube | El collar se conectó por Wi-Fi a un punto de acceso móvil y envió sus lecturas al Edge por un túnel ngrok. El Edge respondió `201` y su sincronizador marcó las lecturas como `synced` en la API central. |
| MQ-2 | Entregó un índice relativo de 19 a 27 en aire limpio, después del calentamiento de 60 s. |
| GPS NEO-6M | Envió sus tramas NMEA al ESP32 por `GPIO16`. |
| Sensor de pulso | Entregó lecturas analógicas en `GPIO34`. |
| DS18B20 | Respondió en `GPIO4` en el primer escaneo. Después de recablear la alimentación del GPS dejó de detectarse; queda pendiente revisar su conexión y la resistencia pull-up de 4,7 kΩ. |
| LCD del panel | Mostró el texto de prueba de la Figura 6.47. |
| Alimentación | Con el GPS, el MQ-2 y el Wi-Fi activos, el USB de la laptop no bastó: el GPS se reiniciaba y el puerto USB se desconectaba. El collar funcionó con el GPS en 3V3 y el MQ-2 en VIN; para la demostración con todos los sensores, la placa debe alimentarse con un cargador de 2 A o un power bank. |

El perfil de bajo consumo del PR #17 del collar ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/pull/17)) compiló para la placa física, pero no se cargó en ella. En esa placa, el despertar por movimiento usa `GPIO36`, porque `GPIO7` pertenece a la memoria flash.

##### Entorno de la prueba del collar físico

La prueba usó el mismo Edge API del repositorio `ichu-edge-service`, ejecutado en una laptop con Windows 11 en lugar de un gateway dedicado. Para que el firmware no dependiera de la dirección IP local de la laptop, que cambia con cada red, el Edge se publicó en Internet con un túnel de ngrok. El collar envió sus lecturas a la dirección pública del túnel; ngrok las reenvió al puerto local del Edge, y el sincronizador del Edge las subió a la API central en Render.

```mermaid
flowchart LR
  C["Collar físico<br/>ESP32 + sensores"] -- "Wi-Fi 2,4 GHz" --> H["Punto de acceso<br/>de un celular"]
  H -- "HTTP POST /api/v1/monitoring/telemetry-readings<br/>Authorization: ApiKey" --> N["Túnel ngrok<br/>dominio estático gratuito"]
  N -- "localhost:5000" --> E["Edge API (Flask)<br/>SQLite en la laptop"]
  E -- "Sincronizador cada 15 s<br/>clave del gateway" --> A["API central<br/>ichu-web-service en Render"]
  A --> W["Aplicación web<br/>y aplicación móvil"]
```

*Figura 6.50. Recorrido de una lectura del collar físico hasta la API central durante la prueba del 3 de diciembre de 2026.*

El script de arranque abre tres ventanas que deben quedar abiertas durante la prueba:

| Ventana | Comando | Función |
|---|---|---|
| 1 EDGE | `python app.py` con `HOST=0.0.0.0` y `PORT=5000` | Recibe las lecturas del collar, valida la clave del dispositivo, evalúa las reglas de alerta y guarda cada lectura en SQLite con su estado de sincronización. |
| 2 SINCRONIZADOR | `flask --app app synchronize` | Cada 15 s envía a la API central hasta 100 registros pendientes con la clave del gateway y marca cada lectura como `synced`; ante una falla de red deja la lectura pendiente y la reintenta, hasta 5 intentos. |
| 3 NGROK | `ngrok http --url <dominio estático> 5000` | Publica el puerto 5000 de la laptop en un dominio fijo de ngrok, de modo que el firmware compilado no cambia entre sesiones. |

Al terminar de abrir las ventanas, el script consulta `GET /api/v1/status` a través del túnel para confirmar que el Edge responde desde Internet.

**Componentes y herramientas utilizados**

| Elemento | Detalle | Uso en la prueba |
|---|---|---|
| Placa del collar | ESP32 DevKit con chip ESP32-D0WD-V3, puente USB-serie CP210x y conector USB-C | Ejecuta el firmware del collar; se alimentó desde el USB de la laptop. |
| Sonda DS18B20 | Versión sumergible, con resistencia pull-up de 4,7 kΩ entre `DQ` y 3V3 | Temperatura en `GPIO4` (bus OneWire). |
| GPS NEO-6M | Módulo u-blox con antena cerámica, alimentado desde 3V3 | Tramas NMEA por UART2 (`GPIO16` RX, `GPIO17` TX). |
| Sensor de pulso | Sensor óptico (PPG) de salida analógica | Pulso en `GPIO34` (ADC1). |
| MQ-2 | Módulo con salida analógica, alimentado desde VIN (5 V) | Índice relativo de gas en `GPIO35` (ADC1), tras 60 s de calentamiento. |
| Panel de alertas | LCD 1602A paralela, LEDs verde, amarillo y rojo con resistencias, y buzzer | Prueba de texto en la LCD (Figura 6.47). |
| Controlador USB | Silicon Labs CP210x, instalado en Windows | Permite programar la placa y leer su monitor serie en `COM5`. |
| MicroPython 1.29 | Firmware temporal | Escanear los buses I2C y OneWire, la UART del GPS y las entradas analógicas antes de cargar el firmware del collar. |
| arduino-cli 1.1.1 con el núcleo `esp32:esp32` 3.3.4 | Compilación con `--fqbn esp32:esp32:esp32` | Compilar el firmware del collar con el mapa de pines del ESP32 clásico. |
| esptool 5.7 | `write-flash 0x0` con la imagen combinada (`merged.bin`) | Cargar el firmware en la placa. |
| Modest IoT Nano Framework 1.3.0 | Biblioteca del firmware | Planificación de tareas, sensores y conectividad del collar. |
| Python 3.13 y Flask | Entorno virtual del Edge | Ejecutar el Edge API y su sincronizador. |
| ngrok 3.39 | Plan gratuito con dominio estático | Exponer el Edge local a Internet. |

**Configuración del firmware.** La red Wi-Fi, la dirección del túnel, el identificador del collar y su clave se escriben en `CollarSecrets.h`, un archivo que Git ignora; el repositorio solo publica una plantilla con valores de ejemplo. El collar toma una lectura cada 10 s y la envía con la cabecera `Authorization: ApiKey`. Si el envío falla, guarda la lectura en LittleFS, con capacidad para 60 lecturas, y la reenvía cuando recupera la conexión.

**Procedimiento seguido**

1. Instalar el controlador CP210x y confirmar que la placa aparece como `COM5`.
2. Cargar MicroPython y escanear cada sensor por separado para confirmar sus pines.
3. Cargar el firmware del collar y revisar en el monitor serie la conexión Wi-Fi y el envío de cada lectura.
4. Comprobar en la ventana del Edge las respuestas `201` y, en la base SQLite, el cambio de las lecturas a `synced` después del ciclo del sincronizador.

**Limitaciones de este entorno.** El tramo entre el collar y el túnel usa HTTP sin cifrar, por lo que la clave del dispositivo viaja en texto plano; un despliegue real requiere HTTPS o una red local del predio. El plan gratuito de ngrok depende de que la laptop y las tres ventanas sigan activas. La dirección del túnel no se publica en este informe porque permite enviar lecturas al Edge.

**Video de navegación del Sprint 3:** aplicación móvil Android, publicado en YouTube con el título «Interfaz movil Ichu-2026» (1 minuto 58 segundos): [https://tinyurl.com/292bp2vb](https://tinyurl.com/292bp2vb).

Resumen del recorrido:

| Tramo | Qué se muestra |
|---|---|
| 0:00 a 0:17 | Inicio de sesión y tarjeta de cuenta verificada, con el rol y las unidades productivas autorizadas. |
| 0:17 a 0:24 | Elección de la unidad productiva Fundo ICHU para la sesión. |
| 0:25 a 0:39 | Asesorías veterinarias: concesión directa de acceso con alcance y fecha de vencimiento, e historial de asesorías. |
| 0:40 a 0:52 | Animales y ficha del animal PE-0003, con su etapa productiva, el collar asignado y el historial de etapas. |
| 0:53 a 1:03 | Alertas del fundo con su severidad, estado de gestión, detalle del evento y la opción de reconocerlas en la nube. |
| 1:04 a 1:15 | Alertas sincronizadas desde el Edge Gateway, con el valor detectado y el rango de umbral evaluado. |
| 1:15 a 1:40 | Registro de un evento de campo sin conexión y la sección para sincronizar los registros pendientes. |
| 1:40 a 1:45 | Bebederos de la unidad productiva. |
| 1:46 a 1:58 | Cambio de idioma a inglés y cierre de sesión. |

Los correos y la contraseña del inicio de sesión aparecen difuminados en el video.

<p align="center">
  <a href="https://tinyurl.com/292bp2vb"><img src="assets/images/user-guide/mobile/sprint-3-navigation-video-youtube.jpg" alt="Video «Interfaz movil Ichu-2026» publicado en YouTube, con la pantalla de inicio de sesión de ICHU y los campos difuminados" width="260"></a>
</p>

<p align="center"><em>Figura 6.51. Video de navegación del Sprint 3 publicado en YouTube, con los campos de inicio de sesión difuminados.</em></p>

#### 6.2.3.7. Services Documentation Evidence for Sprint Review

La tabla reúne rutas de la API central que ya respaldaban historias del Sprint 3 y la actualización de autenticación integrada en el Edge. La documentación de la API central está disponible en Swagger UI ([https://ichu-web-service.onrender.com/swagger/index.html](https://ichu-web-service.onrender.com/swagger/index.html)) y en el contrato OpenAPI ([https://ichu-web-service.onrender.com/openapi/v1.json](https://ichu-web-service.onrender.com/openapi/v1.json)).

| Historia | Endpoint | Uso |
|---|---|---|
| TS-19, US-29 | `GET /api/v1/ranches/{ranchId}/dashboard` | Indicadores del hato en un periodo. |
| US-30 | `GET /api/v1/ranches/{ranchId}/trends` | Tendencias de temperatura, actividad y alertas. |
| US-30 | `GET /api/v1/ranches/{ranchId}/epidemiological-curves` | Curva epidemiológica de un evento sanitario. |
| US-31 | `GET /api/v1/ranches/{ranchId}/reports/executive` | Reporte ejecutivo del periodo. |
| US-08 | `PATCH /api/v1/ranches/{ranchId}/cattle/{cattleId}/life-stage` | Cambio de etapa productiva. |
| US-09 | `POST /api/v1/ranches/{ranchId}/cattle/{cattleId}/deactivations` | Baja del animal con su motivo. |
| US-23 | `POST /api/v1/ranches/{ranchId}/clinical-interventions` | Registro de una intervención clínica. |
| US-14, US-24 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/telemetry?from={from}&to={to}` | Historial biométrico del animal. |
| US-41 | `GET /api/v1/ranches/{ranchId}/withdrawal-periods` | Periodos de retiro vigentes. |
| US-26 | `POST /api/v1/ranches/{ranchId}/planning-campaigns` | Programación de una campaña sanitaria. |
| US-39 | `POST /api/v1/veterinary-access-requests` | Solicitud de acceso de un veterinario con el código de la unidad productiva. |
| TS-04 | `POST /api/v1/monitoring/telemetry-readings` (Edge) | Acepta la clave del collar en `Authorization: ApiKey <clave>` además de `X-API-Key`. |
| TS-14 | `POST /api/v1/water-controllers/{controllerId}/readings` | Recibe las lecturas de un controlador registrado en la API central. |
| US-54 | `GET /api/v1/ranches/{ranchId}/water-troughs/status` | Consulta el estado de los abrevaderos del rancho. La ruta figura en OpenAPI y la aplicación web muestra el estado y el historial de 24 horas. |

| Historia | Ruta incorporada en el sprint | Parámetros y respuesta registrada | Evidencia |
|---|---|---|---|
| TS-14 | `POST /api/v1/monitoring/water-readings` (Edge) | Identifica el equipo mediante `device_id` y la clave del dispositivo. Responde `201` al registrar una lectura y `200` al repetir el mismo evento. | PR #18 del Edge ([https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18](https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18)) |
| US-18 | `GET /api/v1/ranches/{ranchId}/cattle/{cattleId}/heat-indicator` | Identifica el rancho y el animal. `PossibleHeat` incluye el inicio estimado y las lecturas de respaldo. El contrato también contempla `NoDeviation`, `InsufficientBaseline` y `NotEligible`. | PR #59 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/59](https://github.com/five-smart-farm-creators/ichu-web-service/pull/59)) |
| US-27 | `GET /api/v1/ranches/{ranchId}/planning-reminders?leadDays=3` | `leadDays` acepta de 1 a 30 días y toma 3 por defecto. Devuelve actividades con su tipo de campaña, fecha y cantidad de animales pendientes. | PR #58 de la API ([https://github.com/five-smart-farm-creators/ichu-web-service/pull/58](https://github.com/five-smart-farm-creators/ichu-web-service/pull/58)) |

#### 6.2.3.8. Software Deployment Evidence for Sprint Review

| Producto | Despliegue del Sprint 3 |
|---|---|
| Firmware del collar y del panel | Versiones `v0.2.0` publicadas en GitHub el 25 de noviembre de 2026. El bajo consumo del collar, su mapa de pines del ESP32 clásico y la LCD paralela del panel se integraron en `develop` el 3 de diciembre de 2026; la versión `v1.0.0` de ambos firmwares queda por publicar. Collar v0.2.0 ([https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/tree/v0.2.0](https://github.com/five-smart-farm-creators/ichu-cattle-band-embedded-app/tree/v0.2.0)) · Panel v0.2.0 ([https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/tree/v0.2.0](https://github.com/five-smart-farm-creators/ichu-alert-panel-embedded-app/tree/v0.2.0)) |
| Aplicación móvil | Versión `v0.2.0` publicada en GitHub el 25 de noviembre de 2026. Los recordatorios de faenas (PR #30) y la vista de dos paneles en tabletas (PR #29) se integraron en `develop` el 2 de diciembre de 2026; la versión `v1.0.0` queda por publicar. El flujo `Test builds` generó un APK de release y un IPA sin firmar configurados contra la API de producción. Queda por acreditar la distribución en Firebase App Distribution y la instalación en dispositivos físicos. Versión v0.2.0 ([https://github.com/five-smart-farm-creators/ichu-mobile-app/tree/v0.2.0](https://github.com/five-smart-farm-creators/ichu-mobile-app/tree/v0.2.0)) · Ejecución de Test builds ([https://github.com/five-smart-farm-creators/ichu-mobile-app/actions/runs/45710023437](https://github.com/five-smart-farm-creators/ichu-mobile-app/actions/runs/45710023437)) |
| Edge API | La actualización de autenticación y la recepción y sincronización de lecturas del abrevadero se integraron en `develop`; esta última, el 3 de diciembre de 2026. En la prueba del prototipo físico, el Edge se ejecutó en una laptop y el collar lo alcanzó mediante un túnel ngrok. La versión `v1.0.0` queda por publicar. PR #17 ([https://github.com/five-smart-farm-creators/ichu-edge-service/pull/17](https://github.com/five-smart-farm-creators/ichu-edge-service/pull/17)) · PR #18 ([https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18](https://github.com/five-smart-farm-creators/ichu-edge-service/pull/18)) |
| Controlador del abrevadero | El control local está en la rama `main` y cuenta con simulación. El envío de lecturas al Edge se integró el 3 de diciembre de 2026. El repositorio aún no tiene versiones publicadas. Rama principal del firmware ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/tree/773937c](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/tree/773937c)) · PR #3 ([https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3](https://github.com/five-smart-farm-creators/ichu-water-temperature-controller-embedded-app/pull/3)) |
| API central y aplicación web | Versiones `v1.0.0` publicadas en GitHub el 2 de diciembre de 2026, con la API desplegada en Render y la aplicación web en Firebase Hosting (direcciones en 6.2.2.8). API v1.0.0 ([https://github.com/five-smart-farm-creators/ichu-web-service/releases/tag/v1.0.0](https://github.com/five-smart-farm-creators/ichu-web-service/releases/tag/v1.0.0)) · Web v1.0.0 ([https://github.com/five-smart-farm-creators/ichu-web-app/releases/tag/v1.0.0](https://github.com/five-smart-farm-creators/ichu-web-app/releases/tag/v1.0.0)) |
| Landing Page | La versión `v0.1.3` se integró en `main` y actualiza el enlace principal hacia la aplicación web. La versión `v1.0.0` se publicó el 2 de diciembre de 2026 ([%sichu-website/releases/tag/v1.0.0](%sichu-website/releases/tag/v1.0.0)). PR #23 de la Landing Page ([https://github.com/five-smart-farm-creators/ichu-website/pull/23](https://github.com/five-smart-farm-creators/ichu-website/pull/23)) · Sitio publicado ([https://five-smart-farm-creators.github.io/ichu-website/](https://five-smart-farm-creators.github.io/ichu-website/)) |

#### 6.2.3.9. Team Collaboration Insights during Sprint

Commits de autoría por repositorio desde el 16 de noviembre de 2026, el día siguiente a la entrega AV2, hasta el 4 de diciembre de 2026, sin contar los commits de fusión. En el informe se cuentan las ramas `develop` y `feature/tb2-report-corrections`; en los demás repositorios, la rama `develop`.

| Repositorio | Integrante | Commits |
|---|---|---:|
| `ichu-report` | Contreras Leon, Flor de María (`FlorDeMa`) | 64 |
| `ichu-report` | Awad Vargas, Giorgio Marzouk (`GiorgioAwad`) | 8 |
| `ichu-report` | Arrieta Quispe, Alison Jimena | 1 |
| `ichu-website` | Avalos Cordova, Diego Andres (`diegodev-22`) | 3 |
| `ichu-website` | Contreras Leon, Flor de María | 2 |
| `ichu-web-app` | Contreras Leon, Flor de María | 15 |
| `ichu-web-service` | Contreras Leon, Flor de María | 15 |
| `ichu-mobile-app` | Contreras Leon, Flor de María | 19 |
| `ichu-edge-service` | Contreras Leon, Flor de María | 11 |
| `ichu-cattle-band-embedded-app` | Contreras Leon, Flor de María | 20 |
| `ichu-alert-panel-embedded-app` | Contreras Leon, Flor de María | 6 |
| `ichu-water-temperature-controller-embedded-app` | Arrieta Quispe, Alison Jimena | 55 |
| `ichu-water-temperature-controller-embedded-app` | Contreras Leon, Flor de María | 4 |

Los commits de Flor Contreras en el informe pertenecen al PR #57 ([https://github.com/five-smart-farm-creators/ichu-report/pull/57/commits](https://github.com/five-smart-farm-creators/ichu-report/pull/57/commits)). Los 8 commits de Giorgio Awad en el informe corresponden a la evidencia del Sprint 3, integrada en el PR #57, y a la tercera entrevista veterinaria del PR #59 ([https://github.com/five-smart-farm-creators/ichu-report/pull/59](https://github.com/five-smart-farm-creators/ichu-report/pull/59)). El commit de Alison Arrieta en el informe actualiza las entrevistas de validación (PR #58), y sus 55 commits del controlador del abrevadero se registraron entre el 25 y el 27 de noviembre de 2026. Los 3 commits de Diego Avalos en la Landing Page incorporan el video About-the-Team desde YouTube.

Capturas de GitHub Insights (Contributors) de cada repositorio, con el periodo del Sprint 3 (15 de noviembre al 6 de diciembre de 2026). GitHub cuenta los commits que llegaron a `main`, sin los commits de merge, y agrupa las semanas desde el 14 de noviembre. La captura del informe se tomó después de fusionar el PR #57 con `main`.

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-report.png" alt="GitHub Insights Contributors del repositorio ichu-report durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.52. GitHub Insights del repositorio <code>ichu-report</code> (informe) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-website.png" alt="GitHub Insights Contributors del repositorio ichu-website durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.53. GitHub Insights del repositorio <code>ichu-website</code> (Landing Page) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-web-app.png" alt="GitHub Insights Contributors del repositorio ichu-web-app durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.54. GitHub Insights del repositorio <code>ichu-web-app</code> (aplicación web) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-web-service.png" alt="GitHub Insights Contributors del repositorio ichu-web-service durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.55. GitHub Insights del repositorio <code>ichu-web-service</code> (API central) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-mobile-app.png" alt="GitHub Insights Contributors del repositorio ichu-mobile-app durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.56. GitHub Insights del repositorio <code>ichu-mobile-app</code> (aplicación móvil) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-edge-service.png" alt="GitHub Insights Contributors del repositorio ichu-edge-service durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.57. GitHub Insights del repositorio <code>ichu-edge-service</code> (Edge API) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-cattle-band-embedded-app.png" alt="GitHub Insights Contributors del repositorio ichu-cattle-band-embedded-app durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.58. GitHub Insights del repositorio <code>ichu-cattle-band-embedded-app</code> (firmware del collar) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-alert-panel-embedded-app.png" alt="GitHub Insights Contributors del repositorio ichu-alert-panel-embedded-app durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.59. GitHub Insights del repositorio <code>ichu-alert-panel-embedded-app</code> (firmware del panel de alertas) durante el Sprint 3.</em></p>

<p align="center">
  <img src="assets/images/collaboration/insights-sprint-3/ichu-water-temperature-controller-embedded-app.png" alt="GitHub Insights Contributors del repositorio ichu-water-temperature-controller-embedded-app durante el Sprint 3" width="640">
</p>

<p align="center"><em>Figura 6.60. GitHub Insights del repositorio <code>ichu-water-temperature-controller-embedded-app</code> (firmware del controlador del abrevadero) durante el Sprint 3.</em></p>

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

*Figura 6.61. Alberto Pérez durante la revisión de la aplicación web. El fotograma de 00:17:14 muestra la vista de historial clínico.*

##### Entrevista a Zahir Sánchez

| Edad | Distrito de residencia | Inicio en el video | Duración |
|---|---|---|---|
| 24 años | Lurín | 00:21:02 | 00:08:05 |

Zahir identificó en la Landing Page el seguimiento individual mediante collares y destacó la utilidad de consultar la temperatura, el movimiento y los eventos de cada animal frente a los registros manuales que usa en el predio. Para ingresar a la aplicación verificó su correo y volvió a iniciar sesión. Ya en el panel, reconoció los filtros por periodo, las alertas y la opción de exportar información. Planteó migrar sus registros de manera gradual y probar el sistema en su trabajo diario.

[![Zahir Sánchez revisa el panel Mi hato en la aplicación web](assets/images/validation-interviews/zahir-sanchez.jpg)](https://tinyurl.com/validation-interviews-ichu)

*Figura 6.62. Zahir Sánchez durante la revisión del panel «Mi hato» después de ingresar a la aplicación. Fotograma de 00:26:42.*

##### Entrevista a Jorge Chumpitaz

| Edad | Distrito de residencia | Inicio en el video | Duración |
|---|---|---|---|
| 24 años | Oxapampa | 00:29:07 | 00:12:24 |

Durante la demostración, Jorge valoró el seguimiento de los animales por etapa y mostró interés en las cercas virtuales. Preguntó cómo se conectaría la ubicación con los dispositivos y cómo se repartiría con el veterinario el registro de la información clínica. Consideró que la aplicación ayudaría a ordenar los procesos del predio y señaló que conversaría con los demás propietarios para evaluar su viabilidad.

[![Jorge Chumpitaz observa la vista Ubicación y cercas durante la demostración](assets/images/validation-interviews/jorge-chumpitaz.jpg)](https://tinyurl.com/validation-interviews-ichu)

*Figura 6.63. Demostración de la vista «Ubicación y cercas» durante la entrevista a Jorge Chumpitaz. Fotograma de 00:32:54.*

#### Segmento 2. Médicos veterinarios

##### Entrevista a Claudia Sifuentes

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 34 años | Pachacámac, Lima | 0:00 | 00:08:41 |

**Link de entrevista completa:** video de validación de entrevistas ([https://tinyurl.com/validation-interviews-ichu](https://tinyurl.com/validation-interviews-ichu))

Claudia indicó que lleva seis años ejerciendo y asesora cinco fundos de ganado bovino, donde realiza atenciones clínicas y controles de seguimiento. Utiliza un celular Android y el navegador Chrome. Lleva un cuaderno de campo y organiza los controles de cada fundo en Excel.

Al revisar la Landing Page, identificó la consulta del historial de la vaca y el seguimiento entre visitas como apoyos para su trabajo y para compartir información con el ganadero. Para registrarse, señaló la ruta «Ir a la aplicación web» y «Crear una cuenta» en la pantalla de acceso.

En la aplicación web se recorrieron la ficha de AR-012 y el monitoreo de los últimos siete días. Claudia explicó que compararía temperatura, actividad y rumia, y que preguntaría al ganadero por el apetito y otros cambios observados. Para confiar en la información, revisaría las fechas y la continuidad de las lecturas. Ante la ausencia de mediciones en pantalla, señaló que necesitaría datos de varios días para comparar la evolución del animal. También se mostraron el registro de una intervención clínica con datos de ensayo y el registro de su periodo de retiro. Para continuar un caso atendido por otro colega, consideró importante conocer qué se aplicó, cuándo y hasta qué fecha se indicó el retiro. Propuso agregar una indicación clara para el próximo control.

En el bloque móvil se explicó la búsqueda del fundo mediante un código, el motivo de la solicitud y la consulta del historial de asesorías. Claudia identificó el mensaje de recepción y el estado «Pendiente» como señales de envío; interpretó «Concedida» como autorización y señaló que comprobaría el alcance y el vencimiento del permiso. Para confirmar la aceptación, verificaría nuevamente la sesión, elegiría el fundo autorizado y consultaría su historial de asesorías.

En su valoración final destacó relacionar el historial con el seguimiento entre visitas y sugirió hacer más visible la observación más reciente del animal. Recomendaría ICHU si mantiene los datos actualizados y facilita la gestión del acceso veterinario, comenzando por probarlo en uno de los fundos que asesora. Autorizó el uso de su opinión en el video del producto.

![Claudia Sifuentes durante la revisión de los periodos de retiro de AR-012 en la aplicación web](assets/images/validation-interviews/claudia-sifuentes.jpg)

*Figura 6.64. Claudia Sifuentes durante la revisión de los periodos de retiro en ICHU. Fotograma de 00:07:30 de la grabación individual video1130779209.mp4.*

##### Entrevista a Alex Avila

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 29 años | Lurín, Lima | 0:00 | 00:08:21 |

**Link de entrevista completa:** video de validación de entrevistas ([https://tinyurl.com/validation-interviews-ichu](https://tinyurl.com/validation-interviews-ichu))

Alex indicó que lleva seis años ejerciendo y asesora cuatro fundos de ganado bovino lechero, donde realiza atenciones clínicas y controles sanitarios. Utiliza Android y Chrome. Registra las atenciones en un cuaderno y después traslada parte de la información a Excel.

Al revisar la Landing Page, identificó como propuesta reunir el historial de cada vaca y consultar los datos del collar para preparar las visitas y dar seguimiento a las atenciones. Para registrarse, indicó que entraría por «Ir a la aplicación web» y buscaría «Crear una cuenta» en la pantalla de acceso.

Durante el recorrido de la aplicación web se consultaron la ficha de AR-012, el monitoreo y el formulario de periodos de retiro. Alex explicó que compararía la temperatura con la actividad y la rumia, y que revisaría al animal durante la visita. Para confiar en los datos, necesitaría conocer su fecha de captura y comprobar que estén completos. Frente a la ausencia de lecturas, solicitó mediciones de varios días y sus fechas para comparar los cambios del animal. En la revisión del registro clínico y del retiro, valoró identificar producto, dosis y fechas, y propuso agregar la vía de administración y el lote del producto.

En el bloque de Android se explicó el acceso a «Asesorías veterinarias», la búsqueda de una unidad productiva con su código, el ingreso del motivo y la consulta del estado de la asesoría. Alex reconoció el mensaje de recepción y el estado «Pendiente» como confirmación del envío. Explicó que «Concedida» indica la autorización del ganadero y que revisaría el alcance y la fecha de vencimiento. Para comprobar la aceptación, actualizaría la sesión, revisaría las unidades autorizadas y verificaría los permisos de la asesoría.

Al cierre, destacó reunir la información de la vaca y sus atenciones, y propuso mejorar la visibilidad del estado de las solicitudes. Consideraría recomendar ICHU si mantiene los datos actualizados y facilita el trabajo en campo, después de probarlo en un fundo antes de extender la recomendación a sus demás clientes.

![Alex Avila durante la revisión del formulario de periodos de retiro de AR-012](assets/images/validation-interviews/alex-avila.jpg)

*Figura 6.65. Alex Avila durante la revisión del formulario de periodos de retiro y su vínculo con una intervención clínica. Fotograma de 00:04:30 de la grabación individual video2259381573.mp4.*

##### Entrevista a Franz Toledo

**Fecha de la entrevista:** 3 de diciembre de 2026.

**Segmento objetivo:** Médicos veterinarios.

**Entrevistador:** Giorgio Awad.

| Edad | Distrito de residencia | Inicio en el video | Duración de la grabación |
|---|---|---|---|
| 34 años | Pachacámac, Lima | 0:00 | 00:09:00 |

**Link de entrevista completa:** veterinario3.mp4 en Google Drive ([https://tinyurl.com/24y7c9ce](https://tinyurl.com/24y7c9ce))

Franz es médico veterinario con seis años de ejercicio. Atiende cinco fundos de ganado bovino, donde realiza atenciones clínicas y controles de seguimiento, y anota su trabajo en un cuaderno de campo. Trabaja con un celular Android y el navegador Chrome.

En la Landing Page reconoció tres usos para su trabajo: consultar el historial de una vaca, saber qué ocurrió entre una visita y otra, y compartir esa información con el ganadero. Para crear su cuenta, fue al botón de acceso a la aplicación y eligió «Crear una cuenta».

Con el caso de prueba AR-012 abierto en la aplicación web, revisó las lecturas de los últimos siete días. Su criterio fue buscar cambios simultáneos en temperatura, actividad y rumia, y complementarlos con lo que el ganadero haya observado en el fundo, como el apetito. Antes de llevar esos datos a una visita, comprobaría sus fechas y que la serie de lecturas no tenga interrupciones.

En el recorrido clínico se registró un tratamiento de prueba con producto y dosis, y se abrió la pestaña «Periodos de retiro» de Planificación sanitaria con las fechas de inicio y fin del retiro de leche. Franz explicó que, cuando continúa la atención de otro veterinario, lo primero que necesita es el producto, la dosis y la fecha final del retiro, y pidió que la ficha incluya una instrucción explícita para el siguiente control.

Sobre la solicitud de asesoría en Android, tomó el aviso de recepción y el estado «Pendiente» como prueba del envío. Con el estado «Concedida», revisaría qué acciones le habilitó el ganadero y por cuánto tiempo; para confirmarlo, iniciaría sesión otra vez, elegiría el fundo y abriría el historial de asesorías. La pantalla compartida siguió mostrando la aplicación web, y en 00:08:47 Franz mostró a la cámara su cuenta verificada en la aplicación Android.

Como aspecto más valioso señaló conectar el historial con el seguimiento entre visitas; como mejora, pidió destacar la última observación registrada de cada animal. Recomendaría ICHU siempre que los datos estén al día y el acceso veterinario sea sencillo de gestionar, y su primer paso sería probarlo en uno de sus fundos. Autorizó el uso de su opinión en el video del producto.

![Franz Toledo y Giorgio Awad durante la revisión de los periodos de retiro en ICHU](assets/images/validation-interviews/franz-toledo.jpg)

*Figura 6.66. Franz Toledo y Giorgio Awad durante la revisión de los periodos de retiro en la aplicación web. Fotograma de 00:05:25 de la grabación individual veterinario3.mp4.*

### 6.3.3. Evaluaciones según heurísticas

En esta sección se evalúa preliminarmente la experiencia de usuario, considerando usabilidad, arquitectura de información y diseño inclusivo. La inspección de los seis hallazgos se basa en el código móvil y los contratos del servicio web. Las seis capturas corresponden a vistas de la aplicación Flutter ejecutadas en un AVD Android 17 (API 37, x86_64) y documentan los estados analizados. La inspección permite evaluar la interfaz frente a los flujos y contratos; no constituye una verificación de autenticación Firebase, integración de servicios en producción ni observación de participantes. Los hallazgos proceden de esa inspección técnica. Las tres entrevistas a médicos veterinarios, registradas en 6.3.2, recogen apreciaciones sobre el flujo de asesorías móviles mientras la pantalla compartida muestra la aplicación web. Las severidades son provisionales y requieren contraste en recorridos autorizados con personas usuarias.

| Campo | Valor |
|---|---|
| **CARRERA** | Ingeniería de Software |
| **CURSO** | 1ASI0572 Desarrollo de Soluciones IoT |
| **SECCIÓN** | NRC 8733 |
| **PROFESORES** | Velásquez Núñez, Ángel Augusto |
| **AUDITOR** | Sanchez Arenas, Manuel Angel |
| **CLIENTE(S)** | Administrador ganadero y médico veterinario (segmentos 1 y 2) |
| **SITE o APP A EVALUAR** | ICHU Mobile Application (Flutter, Android) |

**TAREAS A EVALUAR**

El alcance de la evaluación incluye las siguientes tareas:

1. Priorizar y atender una alerta.
2. Consultar el animal afectado por una alerta.
3. Registrar un evento de campo sin conexión y sincronizarlo.
4. Otorgar, revisar y revocar el acceso de un veterinario.

Las siguientes tareas no están incluidas en esta versión de la evaluación:

1. Recorrer la Landing Page y comparar los planes.
2. Registrar una cuenta y pagar una suscripción.
3. Consultar indicadores y reportes en la aplicación web.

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

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-01-alert-uuid.png" alt="Vista móvil de una alerta que identifica al animal con un UUID" width="280">
</p>

*Figura 6.67. Vista móvil de alertas que identifica al animal mediante un UUID y no muestra el arete.*

##### PROBLEMA #2: La lista no ayuda a priorizar alertas por gravedad

* **Severidad:** 2
* **Heurística violada:** Flexibilidad y eficiencia de uso; reconocimiento antes que recuerdo.
* **Tarea relacionada:** Tarea 2 — Atención de una alerta.
* **Descripción del problema:** El servicio devuelve las alertas de más reciente a más antigua. La aplicación móvil carga 20 por página y permite filtrar por estado, pero no por severidad ni por animal. La gravedad aparece en cada tarjeta, de modo que el usuario puede leerla, pero una alerta crítica más antigua puede quedar en una página posterior entre alertas menos urgentes. La tarea de elegir la alerta más urgente requiere inspeccionar y comparar la lista manualmente.
* **Recomendación:** Dar prioridad visible a las alertas pendientes críticas y permitir filtrar o agrupar por severidad. Mantener la fecha, el estado y la paginación visibles para conservar contexto.

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-02-alert-filters.png" alt="Vista móvil de los filtros de alertas disponibles" width="280">
</p>

*Figura 6.68. La vista expone un filtro por estado, sin un control visible para filtrar por severidad.*

##### PROBLEMA #3: No hay una ruta de recuperación para registros rechazados o en conflicto

* **Severidad:** 3.
* **Heurística violada:** Ayuda para reconocer, diagnosticar y recuperarse de errores; control y libertad del usuario.
* **Tarea relacionada:** Tarea 4 — Registro de campo sin conexión.
* **Descripción del problema:** La sincronización conserva los registros rechazados o en conflicto, pero la lista de pendientes solo presenta un mensaje de estado. El elemento no ofrece acciones para editar, corregir, descartar o volver a crear el registro. El aviso general indica que la sincronización no los modifica, por lo que el usuario puede comprender que existe un problema sin tener una forma de resolverlo desde la aplicación.
* **Recomendación:** Explicar el motivo en términos comprensibles y ofrecer una acción segura de corrección o resolución, conservando la trazabilidad de la operación original y evitando duplicados. Si el registro no puede corregirse, explicar cómo registrar una operación nueva.

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-03-field-conflict.png" alt="Vista móvil de un registro de campo en conflicto sin acción de resolución" width="280">
</p>

*Figura 6.69. Registro pendiente con conflicto y sin controles para corregirlo o resolverlo en esta vista.*

##### PROBLEMA #4: La preparación offline requiere precargar animales uno por uno

* **Severidad:** 2.
* **Heurística violada:** Flexibilidad y eficiencia de uso.
* **Tarea relacionada:** Tarea 4 — Registro de campo sin conexión.
* **Descripción del problema:** Para poder seleccionar un animal sin conexión, primero hay que localizarlo por su arete exacto cuando hay red; la aplicación guarda esa opción localmente. Si el animal no está en caché y el teléfono no tiene conectividad, la búsqueda depende del servicio y no puede completarse. El texto de ayuda informa esta condición, pero la preparación se realiza animal por animal y no se encontró un flujo para precargar un lote o todo el hato.
* **Recomendación:** Ofrecer una acción explícita para descargar los animales de un lote o hato antes de salir a campo, mostrar cuántos quedaron disponibles sin conexión y confirmar su vigencia.

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-04-field-preload.png" alt="Vista móvil del formulario de campo que solicita un arete exacto" width="280">
</p>

*Figura 6.70. Formulario de campo con búsqueda por arete exacto.*

##### PROBLEMA #5: Los flujos de acceso dependen de UUID difíciles de reconocer

* **Severidad:** 3.
* **Heurística violada:** Correspondencia con el mundo real; prevención de errores.
* **Tarea relacionada:** Solicitar acceso a un rancho; otorgar o revisar acceso de un veterinario.
* **Descripción del problema:** La concesión directa requiere ingresar manualmente el UUID de la cuenta veterinaria, y las tarjetas de historial muestran ese UUID cuando no hay un perfil legible disponible. Esto obliga al administrador a obtener y comparar identificadores fuera de la aplicación y deja margen para errores al elegir a la persona. El flujo de solicitud del veterinario usa un código de acceso del rancho, no el UUID del rancho.
* **Recomendación:** Permitir buscar al veterinario por correo o nombre, mostrar datos legibles para confirmar la persona elegida y conservar el UUID solo en una vista técnica o secundaria.

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-05-access-uuid.png" alt="Vista móvil de la concesión de acceso mediante identificador de cuenta" width="280">
</p>

*Figura 6.71. Formulario de concesión directa que solicita el identificador de cuenta del veterinario.*

##### PROBLEMA #6: La confirmación de revocación no identifica el acceso afectado

* **Severidad:** 2.
* **Heurística violada:** Prevención de errores; control y libertad del usuario.
* **Tarea relacionada:** Revocar el acceso de un veterinario.
* **Descripción del problema:** El botón “Revoke access” sí abre un diálogo de confirmación antes de enviar la operación, pero el texto del diálogo es genérico: no identifica el veterinario, el rancho, el alcance ni la fecha de expiración. El administrador no puede verificar desde esa confirmación cuál permiso se retirará.
* **Recomendación:** Mantener la confirmación existente y añadir el nombre o identificador legible del veterinario, rancho, alcance y fecha de expiración; comunicar el resultado y facilitar la restauración del acceso autorizado.

<p align="center">
  <img src="assets/images/implementation/mobile-heuristic-06-revoke-confirmation.png" alt="Vista móvil del diálogo de confirmación al revocar un acceso" width="280">
</p>

*Figura 6.72. Diálogo de confirmación presente en la app, pero sin detalles del permiso que se revocará.*

## 6.4. Video About-the-Product

El video About-the-Product está dirigido a los visitantes de la Landing Page que quieren conocer ICHU y a los ganaderos que usarán la aplicación web. Funciona como una guía de uso: recorre la aplicación web con la cuenta de un administrador ganadero y muestra cómo ICHU reúne en un solo lugar la información del hato que hoy se lleva en cuadernos y hojas de cálculo.

El recorrido parte de la selección de la unidad productiva y avanza por los grupos del menú lateral. En **Hato** se consultan el resumen del hato, los animales, su ubicación en el mapa con las zonas de pastoreo y los dispositivos IoT. En **Salud** se revisan el monitoreo de los collares, las alertas, el historial clínico y la planificación sanitaria. En **Producción** se registran la reproducción y la nutrición, y se obtienen los reportes. Así, el video muestra el problema que resuelve el producto: el ganadero detecta a tiempo un animal en riesgo, sabe dónde está y deja registro de cada atención sin depender de la observación visual ni de los registros en papel.

[![Fotograma del video About-the-Product en la vista Ubicación y cercas de la aplicación web](assets/images/about-the-product-video.png)](https://tinyurl.com/2yq4d4rg)

*Figura 6.73. Fotograma del video About-the-Product en el minuto 01:18, en la vista Ubicación y cercas de la aplicación web.*

| Dato | Valor |
|---|---|
| Duración | 03:30 |
| Publicación | 15 de noviembre de 2026, en Microsoft Stream (SharePoint de la UPC) |
| Video en Microsoft Stream | Ver video About-the-Product ([https://tinyurl.com/2yq4d4rg](https://tinyurl.com/2yq4d4rg)) |
| Versión en YouTube para la Landing Page | Ver video About-the-Product en YouTube ([http| Testimonio de los participantes de las entrevistas de validación | En las entrevistas de validación (6.3.2), los ganaderos valoraron reunir en un solo lugar la salud, la ubicación y los eventos de cada animal, en lugar de los registros manuales o en Excel, y consideraron que ICHU les ayudaría a atender a tiempo y a ordenar los procesos del predio. Los médicos veterinarios destacaron la utilidad de comparar la temperatura y la actividad de un animal con días anteriores y de recuperar las intervenciones previas antes de una visita. |enos un testimonio positivo; lo incorpora el equipo.</em> |
