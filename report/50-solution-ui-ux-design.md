# Capítulo V: Solution UI/UX Design

## 5.1. Style Guidelines

### 5.1.1. General Style Guidelines

**SmartFarm** es la startup y **ICHU**, su producto. La identidad combina fondos cálidos, verdes y acentos ocres; usa el logotipo completo en espacios amplios y el monograma en espacios compactos. La interfaz prioriza datos legibles y acciones claras para ganaderos y veterinarios.

| Aspecto | Regla para ICHU |
|---|---|
| Color | Fondo `#F6F5F0`, superficie `#FFFFFF`, texto `#27271F` / `#6F6E60`, borde `#E1DED4`; marca `#22362A`, acciones `#33513E`, apoyo `#3F5F4A`, acentos `#A5813A` y `#E4B842`. |
| Estados | Éxito `#4C7A57`, advertencia `#96742C`, alerta `#A4463C` e información `#66716D`; comunicar cada estado también con texto o icono. |
| Tipografía | **Outfit** (600–700) para títulos y **Plus Jakarta Sans** (400–700) para lectura y controles; monoespaciada solo para datos técnicos. |
| Jerarquía y ritmo | Títulos 28–32 px, subtítulos 20–24 px, lectura 16 px y controles 14 px. Espaciado en escala de 4 px: 4, 8, 12, 16, 24 y 32 px. |
| Componentes | Bordes discretos, etiquetas claras y estados visibles de foco, selección y error. Verde para acciones operativas y dorado para la acción principal del onboarding. |

La Web Application usa una base de 16 px, Outfit para encabezados y Plus Jakarta Sans para lectura y controles. El tono es serio, cercano, profesional y sereno. Errores y alertas indican la situación y el siguiente paso sin presentar inferencias como diagnósticos. El diseño contempla contraste WCAG (4.5:1 en texto normal; 3:1 en texto grande), foco visible y objetivos táctiles de al menos 44 × 44 px (World Wide Web Consortium [W3C], 2023).

![Muestra de identidad visual y tokens de ICHU](assets/images/ichu-style-guidelines.svg)

*Figura 5.1.1. Paleta, jerarquía tipográfica y estados iniciales de ICHU. Elaboración propia a partir de los mockups de interfaz recibidos.*

### 5.1.2. Web, Mobile and IoT Style Guidelines

La identidad y el significado de los estados se mantienen entre pantallas; la composición y la interacción se adaptan al dispositivo.

| Experiencia | Guía visual y de interacción |
|---|---|
| **Web responsiva** | Navegación y paneles se reorganizan al reducirse el ancho (1080, 720 y 560 px en el mockup); en móvil, una columna y desplazamiento independiente para tablas. |
| **Aplicación móvil (Flutter)** | Priorizar una tarea por vista, tarjetas de una columna y controles táctiles amplios, manteniendo la identidad y el significado de los estados de ICHU. Las alertas nuevas se anuncian con una notificación local del sistema operativo. |
| **IoT digital** | Mostrar lectura, unidad, hora y vigencia; distinguir estados en línea, sin señal, almacenado y sincronizado, junto con batería y conectividad. |
| **IoT físico** | Indicadores inequívocos y coherentes con la app. La función de luces, botones y sonidos se especifica junto con el diseño físico en 5.6. |

Este capítulo desarrolla los artefactos de diseño de la Landing Page, la Web Application y la aplicación móvil. El diseño del collar y del panel de alertas se documenta en 5.6.

## 5.2. Information Architecture

La arquitectura de información de este capítulo corresponde a la Landing Page y a la Web Application ICHU; la aplicación móvil reutiliza sus etiquetas y organiza la navegación en una sola columna, con una tarea por vista (5.4). Se apoya en las tareas de César, administrador ganadero, y Leonardo, veterinario (2.3), las historias de usuario (3.1) y la arquitectura definida en 4.1.3.3. La estructura distingue la gestión del hato y la consulta clínica de unidades autorizadas. Las vistas descritas son decisiones de diseño; su implementación se identifica en 5.5.

### 5.2.1. Organization Systems

| Grupo de información | Organización y sustento |
|---|---|
| Landing Page | Jerarquía de propuesta, beneficios, tecnología y contacto; contenido por audiencia: ganaderos y veterinarios. La explicación de uso es secuencial: conocer ICHU, entender su funcionamiento, comparar planes e iniciar la contratación. |
| Hato y animales | Jerarquía hato → lote → animal → ficha. La ficha reúne identidad, historial, reproducción y monitoreo; potreros y nutrición se consultan desde el lote. Evita repetir datos entre módulos. |
| Monitoreo y atención | Por tópicos: lecturas, ubicación, alertas y registros de campo o clínicos. Alertas ordenadas por prioridad y fecha; historial y lecturas por fecha de captura, no de sincronización. |
| Planificación sanitaria y reportes | Campañas y seguimientos en orden cronológico. Filtros y resultados se reorganizan para anchos menores sin cambiar el contenido ni los permisos de la Web Application. |
| Dispositivos y cuenta | Inventario de collares separado de las fichas animales. Perfil, asesorías y plan en un área secundaria; visibilidad según permisos. |

Los nombres de hatos, lotes y potreros se ordenan alfabéticamente; los animales se identifican por arete. Registro, vinculación de collar e intervención usan pasos breves: seleccionar, completar y confirmar. El veterinario selecciona primero un hato autorizado; el administrador trabaja sobre su unidad y el operario sobre las tareas habilitadas.

El landing de referencia ([https://github.com/five-smart-farm-creators/ichu-website](https://github.com/five-smart-farm-creators/ichu-website)) contiene Inicio, Quiénes somos, Ganaderos, Veterinarios, Tecnología y Contacto, además de las páginas Cómo funciona y Web y Media. La propuesta incorpora Planes y Términos (US-35–US-36) y accesos diferenciados a la aplicación (US-33), sin confundir el arete de identificación con el collar IoT.

### 5.2.2. Labeling Systems

Las etiquetas nombran destinos y acciones, no componentes técnicos. Se mantienen entre encabezados, menús y botones, con iconos como apoyo y no como sustituto del texto.

| Etiqueta | Contenido o destino asociado |
|---|---|
| Inicio / Quiénes somos | Propuesta de ICHU / propósito y equipo SmartFarm. |
| Para ganaderos / Para veterinarios | Beneficios y acceso correspondiente a cada segmento. |
| Tecnología / Cómo funciona / Videos | Dispositivos y conectividad / pasos de uso / contenido audiovisual; Videos reemplaza la etiqueta ambigua Web y Media. |
| Planes / Contacto / Términos | Comparación de cobertura y límites / solicitud de demo / condiciones y tratamiento de datos. |
| Mi hato / Hatos autorizados | Resumen de la unidad propia / selector de unidades con acceso profesional vigente. |
| Animales / Ficha del animal | Inventario / identidad, lote, etapa, collar e historial del animal seleccionado. |
| Monitoreo / Alertas | Lecturas y última ubicación conocida / señales que requieren revisión y su estado de atención. |
| Historial clínico / Reproducción / Nutrición | Registros e intervenciones / eventos reproductivos del animal / plan nutricional del lote. |
| Planificación sanitaria / Reportes | Campañas, recordatorios y seguimientos / indicadores y exportación por periodo. |
| Dispositivos | Collares, asignación, batería y última comunicación. |
| Perfil / Asesorías / Mi plan | Datos de cuenta y profesionales / solicitudes y permisos de acceso / suscripción, cobertura y límites. |

Las acciones usan verbo y objeto: **Registrar animal**, **Vincular collar**, **Atender alerta**, **Registrar intervención** y **Exportar reporte**. Arete identifica al animal; collar identifica el equipo de telemetría. Una lectura muestra unidad y hora; Sin datos no equivale a Normal, ni Sin conexión a Sin alertas.

Las etiquetas se localizan de forma consistente en `en_US` y `es_419`, incluido el contenido de ayuda, errores, fechas y números (US-37). El idioma inicial definido por la historia es `en_US`, con preferencia persistente; los ejemplos de esta sección usan `es_419`. La configuración del idioma del documento y el tratamiento de formatos regionales siguen las pautas de internacionalización web del W3C (W3C, s. f.).

### 5.2.3. SEO Tags and Meta Tags

Se asignan los siguientes valores de diseño a las páginas principales. Title y Description se traducen junto con el contenido; los ejemplos corresponden a `es_419`.

| Página pública | Title | Meta Description |
|---|---|---|
| Inicio | ICHU · Ganadería inteligente | Conoce ICHU: monitoreo con collares IoT y gestión del hato para ganaderos y veterinarios. |
| Cómo funciona | Cómo funciona ICHU | Descubre cómo vincular un collar, consultar lecturas y revisar alertas del hato. |
| Videos | Videos de ICHU | Explora videos sobre la propuesta de ICHU y su uso en el trabajo ganadero. |
| Planes | Planes de ICHU | Compara cobertura, límites de dispositivos y condiciones de los planes de ICHU. |
| Términos | Términos de ICHU | Consulta las condiciones de uso, el tratamiento de datos y la fecha de actualización. |

Quiénes somos, los contenidos por segmento, Tecnología y Contacto son secciones de Inicio, no páginas independientes. Planes y Términos se proponen como páginas complementarias.

| Vista de la Web Application | Title | Meta Description |
|---|---|---|
| Acceso | Acceso · ICHU | Inicia sesión para acceder a tu espacio de trabajo en ICHU. |
| Mi hato / Hatos autorizados | Hatos · ICHU | Consulta el resumen de las unidades a las que tienes acceso. |
| Animales y ficha | Animales · ICHU | Consulta fichas, lotes e historial de los animales autorizados. |
| Monitoreo | Monitoreo · ICHU | Revisa lecturas y ubicaciones con su fecha de captura. |
| Alertas | Alertas · ICHU | Consulta señales, estados de atención y acciones registradas. |
| Planificación sanitaria | Planificación sanitaria · ICHU | Organiza campañas sanitarias, recordatorios y seguimientos. |
| Reportes | Reportes · ICHU | Consulta indicadores por periodo y exporta reportes autorizados. |
| Dispositivos | Dispositivos · ICHU | Consulta collares, asignaciones y conectividad. |
| Cuenta | Cuenta · ICHU | Gestiona tu perfil, asesorías y plan según tus permisos. |

| Metadato compartido | Valor |
|---|---|
| Author, en todas las páginas | SmartFarm |
| Keywords, páginas públicas | ICHU, SmartFarm, ganadería inteligente, Perú, IoT |
| Keywords, aplicación web | ICHU, gestión ganadera, hato, monitoreo, historial veterinario |
| Robots, páginas públicas | index, follow |
| Robots, aplicación web | noindex, nofollow |

Los metadatos de la aplicación son genéricos: no incluyen nombres de animales, propietarios ni datos clínicos. La exclusión de indexación no sustituye la autenticación ni los permisos por hato. La vista previa pública reutiliza Title y Description; la URL canónica se configurará con el dominio definitivo.

### 5.2.4. Searching Systems

El landing usa navegación directa y enlaces a secciones, sin buscador interno: su contenido informativo es reducido. En la Web Application, la búsqueda se limita al hato seleccionado y a los permisos vigentes; el veterinario puede consultar únicamente unidades autorizadas.

| Área | Búsqueda y filtros propuestos | Presentación del resultado |
|---|---|---|
| Animales | Arete; nombre si está registrado; lote, etapa y estado. | Lista con identificador, lote, etapa y collar; acceso a la ficha. El arete se interpreta dentro del hato. |
| Monitoreo | Animal, indicador y periodo. | Series de temperatura, actividad o rumia; mapa de última posición con hora de captura. |
| Historial clínico | Animal, periodo y tipo de registro. | Cronología de eventos, intervenciones, resultados y reproducción; autor, fecha y retiro vigente. |
| Alertas | Animal, tipo, prioridad, estado y periodo. | Lista priorizada, fecha, condición de atención y acceso al detalle. |
| Planificación sanitaria | Fecha, lote, tipo de campaña o seguimiento y estado. | Agenda con avance, recordatorios y días de atraso cuando corresponda. |
| Dispositivos | Identificador, animal asignado y estado de conexión. | Inventario con asignación, batería cuando esté disponible y última comunicación. |
| Reportes | Hato, lote, indicador y periodo. | Indicadores, tendencias y comparaciones; datos excluidos o incompletos identificados y opción de exportar. |

La Web Application presenta tablas con paginación y filtros visibles; en ventanas estrechas, los controles se reorganizan sin cambiar los criterios de selección. Se conserva la consulta al regresar del detalle y se permite limpiar los filtros. El portafolio veterinario resume solo los hatos autorizados (US-53).

Sin coincidencias, Sin lecturas y Acceso no autorizado son estados distintos, con orientación para el siguiente paso. La Web Application no presenta datos ausentes como valores cero ni ubicaciones antiguas como posiciones en tiempo real.

### 5.2.5. Navigation Systems

| Experiencia | Recorrido y técnica de navegación |
|---|---|
| Landing Page | Encabezado con enlaces a Inicio, Quiénes somos, los dos segmentos, Tecnología y Contacto. Cómo funciona y Videos abren páginas complementarias; a menor ancho, un menú compacto conserva los mismos destinos. Pie de página con Planes, Contacto y Términos. |
| Web Application | Menú lateral: Mi hato, Animales, Ubicación y geocercas, Monitoreo, Alertas, Historial clínico, Planificación sanitaria, Nutrición, Reproducción, Reportes, Dispositivos IoT, Asesorías, Mi plan y Mi cuenta. La cabecera conserva el hato y el rol activos; la sección seleccionada y la ruta de retorno se mantienen visibles. |

La acción del segmento ganadero lleva al acceso web; la del veterinario, al registro profesional. Si el destino no está disponible, se ofrece Contacto (US-33). Iniciar contratación conserva el plan y la cantidad de cabezas, dirige al registro o inicio de sesión y permite confirmar la solicitud con el importe y los términos vigentes (US-34). La solicitud queda pendiente de la confirmación comercial; no equivale a un pago ni a un plan activo.

| Tarea | Ruta propuesta |
|---|---|
| Administrador: revisar un animal | Mi hato → Animales → Ficha del animal → Monitoreo; Vincular collar aparece según plan y permisos. |
| Veterinario: preparar y registrar atención | Hatos autorizados → Animales → Ficha del animal → Historial → Registrar intervención → Programar seguimiento. |
| Administrador: dar acceso al asesor | Cuenta → Asesorías → Revisar solicitud → Autorizar o rechazar; acceso revocable desde el mismo destino. |

El registro operativo de aplicaciones y eventos de campaña (US-28) corresponde al operario y queda fuera de las rutas de los dos roles mostrados en este capítulo. El veterinario sin autorización permanece en Asesorías hasta obtener acceso; ocultar un enlace no sustituye el control de permisos. Cambiar de hato actualiza el contexto sin mezclar registros. Volver conserva filtros y posición; abandonar un formulario modificado exige confirmar el descarte. El recorrido por teclado, el foco visible, los nombres accesibles y los controles táctiles siguen 5.1 y US-38.

## 5.3. Landing Page UI Design

La propuesta de la landing page aplica la identidad visual y la arquitectura de información definidas en las secciones anteriores para presentar ICHU y orientar a ganaderos y veterinarios hacia sus contenidos y acciones principales.

### 5.3.1. Landing Page Wireframe

El wireframe organiza la propuesta de ICHU, la información para ganaderos y veterinarios, la explicación del servicio y el contacto. En escritorio conserva la navegación principal; en móvil prioriza un recorrido vertical y un menú compacto, manteniendo las mismas etiquetas y acciones.

![Wireframe de escritorio de ICHU](assets/images/landing-page/landing-wireframe-desktop.png)

*Figura 5.3.1.1. Wireframe de escritorio de la landing page ICHU.*

![Wireframe móvil web de ICHU](assets/images/landing-page/landing-wireframe-mobile.png)

*Figura 5.3.1.2. Adaptación móvil web de la landing page ICHU.*

Ambas vistas conservan el mismo contenido y las acciones principales; la versión estrecha reorganiza las secciones en una columna.

### 5.3.2. Landing Page Mock-up

La composición reúne siete capturas originales de la landing actual de ICHU, desde la portada hasta el pie de página. Se presentan en cascada para mostrar el recorrido visual y la jerarquía de sus secciones, conservando el diseño y el contenido del sitio.

Las capturas separan el recorrido para mantener legibles las secciones y conservar la composición original de la página.

![Inicio, hero y métricas de ICHU](assets/images/landing-page/landing-mockup-01-home-hero.png)

*Figura 5.3.2.1. Inicio, hero y métricas.*

![Quiénes somos y diagnóstico del campo](assets/images/landing-page/landing-mockup-02-about-and-field-diagnosis.png)

*Figura 5.3.2.2. Quiénes somos y diagnóstico del campo.*

![Propuesta de ICHU para ganaderos](assets/images/landing-page/landing-mockup-03-ichu-overview-and-rancher.png)

*Figura 5.3.2.3. Propuesta y vista para ganaderos.*

![Historia y tecnología de ICHU](assets/images/landing-page/landing-mockup-04-traceability-and-technology.png)

*Figura 5.3.2.4. Trazabilidad y tecnología.*

![Alertas y manejo integral del predio](assets/images/landing-page/landing-mockup-05-alerts-and-farm-management.png)

*Figura 5.3.2.5. Alertas y manejo integral del predio.*

![Contexto nacional y contacto](assets/images/landing-page/landing-mockup-06-national-context-and-contact.png)

*Figura 5.3.2.6. Contexto nacional y contacto.*

![Cierre y pie de página de ICHU](assets/images/landing-page/landing-mockup-07-closing-and-footer.png)

*Figura 5.3.2.7. Cierre y pie de página.*

## 5.4. Applications UX/UI Design

Esta sección presenta la experiencia de la Web Application y de la aplicación móvil de ICHU para el administrador ganadero, el operario de campo y el médico veterinario. Las vistas traducen la arquitectura de información de 5.2 y las pautas visuales de 5.1, con contenido y acciones según el rol y sus permisos. Cada subsección presenta primero la aplicación web y luego la aplicación móvil.

Los mockups móviles son capturas de las pantallas reales de la aplicación Flutter, generadas en GitHub Actions a partir de sus pruebas de widgets con datos de prueba; por eso muestran identificadores y nombres de ejemplo. Los wireframes móviles reproducen en baja fidelidad la estructura de esas mismas pantallas.

### 5.4.1. Applications Wireframes

Los wireframes de baja fidelidad organizan seis vistas de escritorio para las tareas del administrador ganadero y del médico veterinario, con navegación y jerarquía consistentes.

![Wireframe de acceso](assets/images/application-wireframes/webapp-wireframe-login.png)

*Figura 5.4.1.1. Acceso a la Web Application.*

![Wireframe del dashboard Mi hato](assets/images/application-wireframes/webapp-wireframe-dashboard.png)

*Figura 5.4.1.2. Resumen Mi hato.*

![Wireframe de animales](assets/images/application-wireframes/webapp-wireframe-animals.png)

*Figura 5.4.1.3. Inventario de animales.*

![Wireframe de alertas](assets/images/application-wireframes/webapp-wireframe-alerts.png)

*Figura 5.4.1.4. Lista de alertas.*

![Wireframe de planificación sanitaria](assets/images/application-wireframes/webapp-wireframe-planning.png)

*Figura 5.4.1.5. Planificación sanitaria.*

![Wireframe de historial clínico](assets/images/application-wireframes/webapp-wireframe-clinical-history.png)

*Figura 5.4.1.6. Historial clínico y registro.*

**Aplicación móvil**

Los wireframes móviles priorizan una tarea por pantalla, con controles de ancho completo y al menos 48 px de alto, fáciles de pulsar en el campo. La cabecera mantiene el logotipo, el regreso y el selector de idioma (inglés o español) en todas las vistas.

<p align="center">
  <img src="assets/images/mobile-design/wireframe-login.png" alt="Wireframe móvil de inicio de sesión" width="280">
</p>

<p align="center"><em>Figura 5.4.1.7. Inicio de sesión de la aplicación móvil.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-ranch-selection.png" alt="Wireframe móvil de selección de rancho" width="280">
</p>

<p align="center"><em>Figura 5.4.1.8. Selección de la unidad productiva autorizada.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-cattle-register.png" alt="Wireframe móvil de registro de animal" width="280">
</p>

<p align="center"><em>Figura 5.4.1.9. Registro de un animal.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-cattle-profile.png" alt="Wireframe móvil de ficha del animal" width="280">
</p>

<p align="center"><em>Figura 5.4.1.10. Ficha del animal con sus acciones de gestión.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-ranch-alerts.png" alt="Wireframe móvil de alertas" width="280">
</p>

<p align="center"><em>Figura 5.4.1.11. Alertas de la unidad productiva.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-alert-acknowledgement.png" alt="Wireframe móvil de atención de alerta" width="280">
</p>

<p align="center"><em>Figura 5.4.1.12. Diálogo de atención de una alerta.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireframe-field-record.png" alt="Wireframe móvil de registro de campo" width="280">
</p>

<p align="center"><em>Figura 5.4.1.13. Registro de un evento de campo sin conexión.</em></p>

### 5.4.2. Applications Wireflow Diagrams

Cada wireflow representa una meta de usuario y muestra las acciones, decisiones y pantallas de baja fidelidad que resultan de cada interacción. Las metas se vinculan con las historias de usuario del alcance web:

| User Persona | Meta de usuario | Historias relacionadas |
|---|---|---|
| César Flores, administrador ganadero | Revisar el hato y atender una alerta. | US-13, US-16, US-19 |
| César Flores, administrador ganadero | Consultar el hato y programar una campaña sanitaria. | US-07, US-26, US-27 |
| César Flores, administrador ganadero | Revisar indicadores y exportar un reporte. | US-29, US-31 |
| Leonardo Rosales, médico veterinario | Consultar un hato autorizado, preparar una atención y registrar una intervención. | US-04, US-14, US-23, US-24, US-39 |

Cada meta cuenta con un wireflow independiente. Las pantallas esquemáticas se conectan en el orden de interacción e incluyen los estados alternativos relevantes. La programación de campañas se atribuye al administrador (US-26–US-27); el registro de aplicaciones por operario (US-28) no se mezcla con ese flujo.

![Wireflow para revisar el hato y atender una alerta](assets/diagram-sources/chapter-v/wireflow-alert-response.svg)

*Figura 5.4.2.1. Wireflow de monitoreo y atención de alertas para el administrador ganadero. Elaboración propia.*

![Wireflow para consultar animales y programar una campaña](assets/diagram-sources/chapter-v/wireflow-health-campaign.svg)

*Figura 5.4.2.2. Wireflow de consulta animal y programación sanitaria. Elaboración propia.*

![Wireflow para consultar indicadores y exportar un reporte](assets/diagram-sources/chapter-v/wireflow-herd-report.svg)

*Figura 5.4.2.3. Wireflow de analítica y exportación para el administrador ganadero. Elaboración propia.*

![Wireflow de acceso veterinario y preparación de atención](assets/diagram-sources/chapter-v/wireflow-veterinary-care.svg)

*Figura 5.4.2.4. Wireflow de autorización, consulta clínica y registro veterinario. Elaboración propia.*

**Aplicación móvil**

*User goal 1 (administrador ganadero):* atender una alerta del hato desde el teléfono. El usuario inicia sesión, elige la unidad productiva, abre las alertas y registra su hallazgo en una alerta pendiente.

*User goal 2 (operario de campo):* registrar un evento de salud sin conexión. El operario elige la unidad productiva, busca el animal por su arete, guarda el evento en el teléfono y lo sincroniza al recuperar la señal.

<p align="center">
  <img src="assets/images/mobile-design/wireflow-attend-alert.png" alt="Wireflow móvil para atender una alerta" width="720">
</p>

<p align="center"><em>Figura 5.4.2.5. Wireflow móvil para atender una alerta. Elaboración propia.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/wireflow-field-record.png" alt="Wireflow móvil para registrar un evento de campo" width="720">
</p>

<p align="center"><em>Figura 5.4.2.6. Wireflow móvil para registrar un evento de campo sin conexión. Elaboración propia.</em></p>

### 5.4.3. Applications Mock-ups

Los mockups de alta fidelidad corresponden a capturas del frontend local. Muestran las vistas de administración y atención veterinaria con datos de muestra, la identidad visual y los controles definidos en 5.1 y 5.2.

Las capturas siguientes corresponden a vistas implementadas del frontend. Se presentan por separado para distinguir las tareas y los roles.

![Dashboard del administrador ganadero](assets/images/application-screens/dashboard-admin.png)

*Figura 5.4.3.1. Dashboard del administrador ganadero.*

![Inventario del hato](assets/images/application-screens/herd-inventory.png)

*Figura 5.4.3.2. Inventario y consulta de animales.*

![Vista de alertas](assets/images/application-screens/alerts-admin.png)

*Figura 5.4.3.3. Alertas y registro de respuesta.*

![Vista de planificación sanitaria](assets/images/application-screens/planning-admin.png)

*Figura 5.4.3.4. Campañas y calendario sanitario.*

![Vista de reportes](assets/images/application-screens/reports-admin.png)

*Figura 5.4.3.5. Indicadores y exportación de reportes.*

![Vista de historial clínico para veterinario](assets/images/application-screens/clinical-vet.png)

*Figura 5.4.3.6. Historial clínico desde el rol veterinario.*

**Aplicación móvil**

Los mockups aplican el design system de ICHU: la tipografía Outfit para títulos y Plus Jakarta Sans para textos, el verde oscuro de la marca en las acciones principales y tarjetas blancas sobre fondo claro. Los textos se traducen al inglés y al español.

<p align="center">
  <img src="assets/images/mobile-design/mockup-login.png" alt="Mockup móvil de inicio de sesión" width="280">
</p>

<p align="center"><em>Figura 5.4.3.7. Inicio de sesión con Firebase Authentication.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-ranch-selection.png" alt="Mockup móvil de selección de rancho" width="280">
</p>

<p align="center"><em>Figura 5.4.3.8. Unidades productivas autorizadas y su nivel de acceso.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-cattle-register-form.png" alt="Mockup móvil de registro de animal" width="280">
</p>

<p align="center"><em>Figura 5.4.3.9. Registro de un animal.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-cattle-profile.png" alt="Mockup móvil de ficha del animal" width="280">
</p>

<p align="center"><em>Figura 5.4.3.10. Ficha del animal con corrección, cambio de etapa y baja.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-ranch-alerts.png" alt="Mockup móvil de alertas del rancho" width="280">
</p>

<p align="center"><em>Figura 5.4.3.11. Alertas de la unidad productiva con su severidad y estado.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-alert-acknowledgement.png" alt="Mockup móvil de atención de alerta" width="280">
</p>

<p align="center"><em>Figura 5.4.3.12. Atención de una alerta, en español.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-edge-alert-detail.png" alt="Mockup móvil de detalle de alerta del Edge" width="280">
</p>

<p align="center"><em>Figura 5.4.3.13. Detalle de una alerta de frecuencia cardiaca generada por el Edge.</em></p>

<p align="center">
  <img src="assets/images/mobile-design/mockup-field-record-es.png" alt="Mockup móvil de registro de campo" width="280">
</p>

<p align="center"><em>Figura 5.4.3.14. Registro de un evento de campo sin conexión, en español.</em></p>

### 5.4.4. Applications User Flow Diagrams

Cada User Flow corresponde a una meta de 5.4.2 y muestra el recorrido principal, las decisiones, las rutas alternativas y el retorno a la tarea cuando procede. Los identificadores remiten a las historias de usuario de 3.1; los flujos describen el comportamiento previsto, no sustituyen las restricciones declaradas del prototipo en 5.5.

![User flow para revisar y atender una alerta](assets/diagram-sources/chapter-v/user-flow-alert-response.svg)

*Figura 5.4.4.1. User Flow de revisión y atención de alertas (US-13, US-16 y US-19).*

![User flow para programar una campaña sanitaria](assets/diagram-sources/chapter-v/user-flow-health-campaign.svg)

*Figura 5.4.4.2. User Flow de consulta animal y programación de campañas (US-07, US-26 y US-27).*

![User flow para revisar indicadores y exportar](assets/diagram-sources/chapter-v/user-flow-herd-report.svg)

*Figura 5.4.4.3. User Flow de indicadores y exportación de reportes (US-29 y US-31).*

![User flow de acceso veterinario y registro clínico](assets/diagram-sources/chapter-v/user-flow-veterinary-care.svg)

*Figura 5.4.4.4. User Flow de autorización, preparación de atención e intervención clínica (US-04, US-14, US-23, US-24 y US-39).*

Si ya existe una autorización o una solicitud pendiente, la Web Application conserva ese estado y evita crear una solicitud duplicada (US-39).

**Aplicación móvil**

Los user flows móviles usan los mockups de las pantallas y anotan en cada transición el camino feliz y el camino alternativo.

<p align="center">
  <img src="assets/images/mobile-design/userflow-attend-alert.png" alt="User flow móvil para atender una alerta" width="720">
</p>

<p align="center"><em>Figura 5.4.4.5. User Flow móvil de atención de alertas (US-16 y US-19).</em></p>

<p align="center">
  <img src="assets/images/mobile-design/userflow-field-record.png" alt="User flow móvil para registrar un evento de campo" width="720">
</p>

<p align="center"><em>Figura 5.4.4.6. User Flow móvil de registro de campo sin conexión (US-21 y US-22).</em></p>

## 5.5. Applications Prototyping

El prototipo de alta fidelidad documentado aquí corresponde a la Web Application de ICHU, construida con Angular (Google, s. f.-a). Se puede explorar en la versión desplegada en Firebase Hosting ([https://ichu-smartfarm.web.app](https://ichu-smartfarm.web.app)), que consume el ICHU Web Service publicado en Render; el repositorio [https://github.com/five-smart-farm-creators/ichu-web-app](https://github.com/five-smart-farm-creators/ichu-web-app) contiene su código fuente. Esta subsección cubre la aplicación web en navegadores de escritorio y ventanas estrechas. Su evidencia de ejecución se presenta en el Capítulo VI.

La navegación sigue la arquitectura de información de 5.2.5: el menú lateral organiza las áreas de trabajo y la cabecera conserva visibles el rol y el hato activos. Los recorridos se relacionan con las metas de usuario de 5.4.4. En escritorio y en ventanas estrechas se muestran las mismas funciones, con una disposición adaptable; los formularios presentan validación y confirmación de las acciones disponibles.

| Recorrido | Interacción representada |
|---|---|
| Revisión y atención de alertas (5.4.4.1). | Consultar el hato y las alertas, revisar el detalle y registrar una respuesta. |
| Consulta animal y campaña sanitaria (5.4.4.2). | Buscar animales y recorrer las vistas de planificación de campañas. |
| Indicadores y reportes (5.4.4.3). | Consultar indicadores y tendencias del hato, aplicar filtros y acceder a las opciones de reporte. |
| Atención veterinaria (5.4.4.4). | Consultar animales e historial clínico y recorrer el registro de una intervención. |

La versión desplegada inicia sesión con Firebase Authentication, consulta y registra la información en la API central, muestra la telemetría sincronizada desde el Edge y redirige a Stripe Checkout para pagar la suscripción. Los datos que muestra son los de la cuenta y la unidad productiva con la que se inicia sesión.

## 5.6. IoT Device Design

ICHU contempla dos elementos físicos relacionados: un collar de monitoreo para el animal y un receptor local que presenta alertas al personal. Los diagramas Cirkit de esta sección son propuestas conceptuales. El firmware de ambos dispositivos se ejecuta en Wokwi. En el Sprint 3 el equipo armó un prototipo en protoboard con un ESP32 clásico, sin el MPU-6050 y con una LCD paralela en el panel; sus fotos y resultados están en 6.2.3.6. La carcasa, la autonomía con batería y la validación eléctrica siguen pendientes.

### 5.6.1. System Overview

El collar adquiere temperatura, movimiento, ubicación, pulso y gas metano; el receptor convierte las alertas consultadas al Edge Gateway en señales visuales y sonoras.

| Dispositivo | Función | Elementos representados |
|---|---|---|
| Collar IoT | Capturar lecturas y ubicación del animal. | ESP32-S3 DevKit, sonda DS18B20, sensor de movimiento MPU-6050, GPS NEO-6M, sensor de pulso SP-203, sensor de gas MQ-2, batería Li-ion de 3,7 V y módulo de carga/protección. |
| Receptor de alertas | Presentar el estado de las alertas que consulta al Edge Gateway. | ESP32 DevKitC, LCD I2C de 16 × 2, conversor de nivel lógico, tres LEDs con resistencias y buzzer activo KY-012. |

La vista general reúne los circuitos propuestos para el collar y el receptor de alertas. Los bloques no comparten conexiones eléctricas entre sí: el collar envía sus lecturas al Edge Gateway por Wi-Fi y el receptor consulta las alertas al mismo Edge; no hay enlace directo collar–receptor.

![Vista general de los circuitos propuestos para el collar, el receptor de alertas y el abrevadero](assets/images/iot/system-circuit-overview.png)

*Figura 5.6.1. Composición de los circuitos conceptuales del collar y el receptor. Elaboración propia a partir de capturas de Cirkit Designer. La captura también muestra el bloque del abrevadero, cuyo controlador se detalla en el Anexo J (J.12).*

### 5.6.2. Collar IoT

El collar se ajusta al cuello con una correa ergonómica y un cierre de seguridad. La carcasa electrónica se divide en tapas superior e inferior; esta última protege la electrónica y dispone de una superficie de contacto para la medición térmica. La antena GPS queda orientada hacia el cielo y el botón lateral se reserva para encendido o emparejamiento, con un LED indicador. La ilustración es un concepto de forma y ubicación de componentes, no un plano dimensional de fabricación.

![Concepto físico del collar ICHU y vista explotada de sus componentes](assets/images/iot/collar-physical-concept.jpg)

*Figura 5.6.2. Concepto físico del collar IoT ICHU. Ilustración generada con Gemini a partir de los componentes propuestos.*

En el diagrama eléctrico, el ESP32-S3 DevKit concentra las lecturas. La sonda DS18B20 se usa para medir temperatura; su línea de datos se representa con una resistencia pull-up de 4,7 kΩ. El MPU-6050 aporta aceleración y giroscopio como indicadores de movimiento, y el NEO-6M aporta coordenadas GPS. Una batería Li-ion de 3,7 V y el módulo de carga/protección alimentan el conjunto. La ubicación final de la sonda y su método de contacto deberán revisarse en el prototipo para evitar lecturas afectadas por el montaje o el pelaje.

![Diagrama del circuito del collar IoT](assets/images/iot/collar-circuit.png)

*Figura 5.6.3. Circuito conceptual del collar en Cirkit Designer, con temperatura, movimiento, GPS y alimentación.*

La simulación en Wokwi añade el sensor de pulso SP-203 (`GPIO5`) y el sensor de gas MQ-2 (`GPIO6`), y está publicada en [https://wokwi.com/projects/480787162969005057](https://wokwi.com/projects/480787162969005057). El SP-203 entrega una frecuencia cardiaca válida de 30 a 200 bpm; el MQ-2 entrega un índice relativo de metano de 0 a 100, sin calibrar y no en ppm, y necesita unos 60 s de calentamiento tras el encendido.

![Circuito del collar simulado en Wokwi con ESP32-S3, sensores y batería](assets/images/iot/wokwi-collar-circuit.png)

*Figura 5.6.4. Circuito del collar simulado en Wokwi.*

En wokwi.com, el collar no alcanza el Edge local: la lectura queda en cola (`queued=1`) y el firmware reintenta el envío.

![Monitor serie del collar en wokwi.com con una lectura en cola y reintentos hacia el Edge](assets/images/iot/wokwi-collar-telemetry.png)

*Figura 5.6.5. Monitor serie del collar en wokwi.com con una lectura en cola y reintentos hacia el Edge.*

### 5.6.3. Alert Receiver and Indicators

El receptor es un módulo separado del collar. Consulta cada 3 s `GET /api/v1/monitoring/alerts` del Edge por Wi-Fi local y muestra el estado en una pantalla LCD I2C de 16 × 2. Los indicadores visuales se asignan a los estados **Normal** (verde), **Atención** (amarillo) y **Urgencia** (rojo). El estado **Sin comunicación** no enciende ningún LED y se activa cuando el panel no recibe una respuesta válida durante más de 30 s. El buzzer KY-012 complementa la alerta sonora: ante una alerta crítica nueva emite pulsos de 1 s durante 30 s. Los colores se acompañan con texto en la interfaz para no depender solo de la percepción del color.

En el esquema se asignan SDA y SCL de la pantalla a GPIO21 y GPIO22 del ESP32, a través de un conversor de nivel lógico para la interfaz I2C. Los LEDs verde, amarillo y rojo se conectan a GPIO25, GPIO26 y GPIO27, respectivamente, cada uno en serie con una resistencia de 220 Ω y retorno a tierra común. Para el módulo KY-012 se asignan PWM a GPIO14, VIN a 5 V y GND a tierra común.

![Concepto físico del panel local de alertas con LCD, LEDs y buzzer](assets/images/iot/alert-panel-physical-concept.jpg)

*Figura 5.6.6. Concepto físico del receptor de alertas. Ilustración generada con Gemini; sus vistas de conexiones son referenciales y la asignación de pines se documenta según el esquema Cirkit y el texto de esta sección.*

![Diagrama del circuito del receptor de alertas, LCD, LEDs y buzzer](assets/images/iot/alert-receiver-circuit.png)

*Figura 5.6.7. Circuito conceptual del receptor de alertas en Cirkit Designer.*

La simulación en Wokwi usa un ESP32 DevKitC con LCD, LEDs y buzzer, y está publicada en [https://wokwi.com/projects/480787196915608577](https://wokwi.com/projects/480787196915608577).

![Circuito del panel de alertas simulado en Wokwi con ESP32, LCD, LEDs y buzzer](assets/images/iot/wokwi-alert-panel-circuit.png)

*Figura 5.6.8. Circuito del panel de alertas simulado en Wokwi.*

En wokwi.com, sin Edge alcanzable, el panel muestra Sin comunicación en el LCD y el monitor serie registra los reintentos.

![Panel simulado en wokwi.com en estado Sin comunicación, con el LCD y el monitor serie](assets/images/iot/wokwi-alert-panel-no-connection.png)

*Figura 5.6.9. Panel simulado en wokwi.com en Sin comunicación, al no alcanzar el Edge local.*

### 5.6.4. Design Decisions and Edge Data Flow

Las ubicaciones y alimentaciones siguientes son decisiones de diseño propuestas. Los rieles regulados deben dimensionarse para los módulos finalmente comprados; la ilustración no sustituye las hojas de datos ni la validación eléctrica.

#### Wiring Color Convention

Para leer los diagramas con rapidez, se propone una convención cromática común para todos los circuitos ICHU. Es una leyenda gráfica del proyecto, no un código universal para instalaciones eléctricas. Los colores deben acompañarse con el nombre de la señal o el pin; el color por sí solo no identifica voltaje, sentido de datos ni conexión.

| Color de línea propuesto | Red o función | Etiquetas que deben acompañarla |
|---|---|---|
| Rojo `#D64545` | Positivo de alimentación DC. | `+3V3`, `+5V` o `VIN`, según el riel; no mezclar niveles sin indicarlos. |
| Negro `#2D3436` | Tierra común de baja tensión. | `GND`; indicar la unión común de ESP32, sensores y periféricos. |
| Verde `#27AE60` | Datos I2C. | `SDA`, por ejemplo entre LCD/MPU-6050 y ESP32. |
| Azul `#2F80ED` | Reloj I2C. | `SCL`, por ejemplo entre LCD/MPU-6050 y ESP32. |
| Amarillo `#E3B341` | Bus de datos OneWire del DS18B20. | `DQ` o `DATA`; señalar la resistencia pull-up de 4,7 kΩ en el esquema del collar. |
| Celeste `#35A7C8` | UART del GPS. | `TX` y `RX` en cada extremo, indicando su dirección. |
| Naranja `#F28C28` | Señales digitales de control del ESP32. | GPIO correspondiente, como `GPIO14 / PWM` para KY-012. |
| Gris discontinuo `#68737D` | Enlace de comunicación inalámbrica; no es un conductor físico. | `Wi-Fi → Edge Gateway`, tanto para el collar como para el panel de alertas. |

Las capturas Cirkit ya guardadas muestran colores asignados por la herramienta y aún no siguen esta leyenda de manera uniforme. Por tanto, la tabla define el estándar que se aplicará al recolorear y exportar los diagramas finales; no se debe inferir de esas capturas que, por ejemplo, un cable azul actual sea `SCL` o uno negro sea `GND` sin revisar sus pines.

| Componente | Qué mide o hace | Ubicación de montaje propuesta | Alimentación y transporte de datos |
|---|---|---|---|
| DS18B20 del collar | Registra temperatura superficial en el punto de contacto; no mide por sí solo temperatura corporal interna. | Fijado en la cara interna inferior de la carcasa, con la superficie sensible en contacto estable con el animal y protegida del agua. | Línea de datos al ESP32-S3 con resistencia pull-up de 4,7 kΩ, según el circuito. Riel regulado del conjunto Li-ion; nivel exacto por confirmar con el módulo. |
| MPU-6050 | Aporta aceleración y velocidad angular para estimar movimiento y actividad. | Fijado a la placa dentro de la carcasa, evitando que se mueva respecto del collar. | Bus I2C y riel regulado de baja tensión del ESP32-S3; sus lecturas forman el índice de actividad enviado en la telemetría. |
| GPS NEO-6M | Obtiene latitud y longitud cuando existe recepción satelital. | Dentro de la carcasa, con su antena orientada hacia el cielo y sin cubrirla con metal. | Riel regulado compatible con la placa del módulo; sus coordenadas se incorporan al paquete de telemetría. |
| SP-203 del collar | Mide el pulso por fotopletismografía (PPG); frecuencia cardiaca válida de 30 a 200 bpm. | Propuesto en la cara interna inferior de la carcasa, en contacto con la piel; ubicación por confirmar en el prototipo. | Alimentación de 3,3 V del riel regulado; salida analógica al ADC1 (`GPIO5`). |
| MQ-2 del collar | Entrega un índice relativo de metano de 0 a 100, sin calibrar y no en ppm; necesita unos 60 s de calentamiento. | Propuesto en la carcasa, con la superficie de detección expuesta al aire; ubicación por confirmar en el prototipo. | Calefactor de 5 V (unos 150 mA); salida `AO` a través de un divisor hasta 3,3 V, al ADC1 (`GPIO6`); la salida `DO` no se usa. |
| ESP32-S3 y batería del collar | Lee sensores, marca los registros y administra el enlace. El firmware mide la batería en `GPIO1` a través de un divisor 1:2, representado en Wokwi con un potenciómetro; el circuito de Cirkit aún no dibuja esa medición. | Placa y batería en la carcasa superior sellada, sujetas para resistir vibración. | Batería Li-ion de 3,7 V con módulo de carga/protección y regulación para cada componente; Wi-Fi integrado para enviar las lecturas al Edge Gateway, según la arquitectura de 4.1.3.3. |
| ESP32 DevKitC del receptor, LCD, LEDs y KY-012 | Presenta los estados Normal, Atención, Urgencia y Sin comunicación en pantalla y luces, y emite sonido en una urgencia. | Caja del panel en un lugar seco y visible para el operario; LEDs y pantalla en el frente, salida acústica del buzzer despejada. | Se propone una fuente regulada de 5 V para la placa y periféricos; las señales del ESP32 operan a 3,3 V, con el conversor I2C del esquema para la pantalla. Consulta cada 3 s `GET /api/v1/monitoring/alerts` del Edge por Wi-Fi local, con la cabecera `X-API-Key`. |

Para el collar, el flujo implementado es: **sensores → ESP32-S3 → Edge Gateway** por HTTP sobre la red Wi-Fi local, con `POST /api/v1/monitoring/telemetry-readings` y la clave del collar en la cabecera `Authorization: ApiKey`. Cada lectura lleva un `event_id` estable; el ESP32 conserva las lecturas pendientes si no logra entregarlas y las libera cuando Edge confirma la persistencia con `201 Created` o `200 OK`. El collar no transmite directamente al backend, aunque tenga Internet. El Edge Gateway almacena las lecturas en SQLite y evalúa las reglas críticas con la configuración local; un proceso de sincronización envía cada 15 s los registros pendientes a la API central por `POST /api/v1/telemetry/batch` (TS-03 a TS-06).

Cada registro del collar incluye `device_id`, `event_id`, `recorded_at` en UTC, `body_temperature`, `activity_index`, `heart_rate`, `methane_index`, `battery_level` y `position` con `latitude`, `longitude` y `accuracy_meters` (TS-01). Un campo que no se pudo medir se informa en `invalid_reasons` con su motivo en vez de presentarse como una medición normal; Edge no lo evalúa contra los umbrales. El firmware ya envía `invalid_reasons` para una temperatura fuera de 30–45 °C, un pulso sin contacto o fuera de rango, un sensor de gas en calentamiento y un sensor que no responde. La cola de hasta 60 lecturas se guarda en LittleFS y sobrevive a los reinicios. Las alertas locales de Edge se muestran en el panel de alertas del predio, que consulta el Edge por la red local, de acuerdo con 4.1.3.3.

El panel LCD/LED consulta cada 3 s `GET /api/v1/monitoring/alerts` del Edge Gateway por Wi-Fi local, con la cabecera `X-API-Key`, y muestra Normal, Atención, Urgencia o Sin comunicación. Sin respuesta válida durante más de 30 s, el panel pasa a Sin comunicación y no enciende LED. Cuando aparece una alerta crítica que aún no ha sonado, el buzzer emite pulsos de 1 s durante 30 s. El circuito de Cirkit no dibuja el transporte de radio. La lámina de Gemini que muestra una transmisión directa collar–receptor se considera ilustrativa; el flujo del sistema mantiene al Edge Gateway como punto local de recepción y evaluación.

El campo `battery_level` de la telemetría del collar se obtiene en el firmware con una entrada ADC (`GPIO1`) y un divisor 1:2, y se convierte a porcentaje con una aproximación lineal entre 3,0 V y 4,2 V. La captura Cirkit todavía no dibuja ese circuito y la medición no se ha verificado con una batería real.

En el alcance actual, **ambos trayectos están implementados y verificados en Wokwi CI**: el collar envía lecturas al Edge por HTTP sobre Wi-Fi local, y el panel consulta las alertas del mismo Edge.

### 5.6.5. Proposal and Verification Status

| Elemento | Estado | Evidencia disponible |
|---|---|---|
| Forma del collar, carcasa, ubicación de componentes y correa | Propuesta conceptual; no fabricada ni probada en un animal. | Lámina simulada, Figura 5.6.2. |
| Carcasa y disposición del panel de alertas | Propuesta conceptual; no se probó con usuarios. Integrado con el Edge API en simulación. | Lámina de simulacion, Figura 5.6.6; simulación en Wokwi, Figuras 5.6.8 y 5.6.9. Sus pines ilustrados no son referencia eléctrica. |
| Circuitos del collar y el receptor | Simulados en Wokwi: el firmware compila y se ejecuta (Figuras 5.6.4, 5.6.5, 5.6.8 y 5.6.9); el cableado con hardware real está pendiente. | Figuras 5.6.1, 5.6.3, 5.6.4, 5.6.5, 5.6.7, 5.6.8 y 5.6.9. |
| Flujo Wi-Fi hacia Edge y sincronización con la nube | Implementado y verificado en Wokwi CI: el collar envía lecturas al Edge API, que genera una alerta crítica de temperatura, y el panel consulta el Edge y pasa a Urgencia. El Edge API almacena, evalúa y sincroniza con la API central. Ni el collar ni el panel se han probado en hardware. | Repositorios `ichu-edge-service`, `ichu-cattle-band-embedded-app` y `ichu-alert-panel-embedded-app`, TS-01–TS-06, arquitectura de 4.1.3.3, Figuras 6.31 y 6.32, y capturas de ejecución en Wokwi, Figuras 5.6.5 y 5.6.9. |

Las capturas y conceptos versionados de esta sección documentan las propuestas visuales; no sustituyen la validación física ni las pruebas de extremo a extremo.
