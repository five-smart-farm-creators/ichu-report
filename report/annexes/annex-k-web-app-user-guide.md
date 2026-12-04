## Anexo K. Guía de uso de la aplicación web

Esta guía muestra, paso a paso, cómo el administrador ganadero usa la aplicación web de ICHU ([https://ichu-smartfarm.web.app](https://ichu-smartfarm.web.app)): consultar el hato, registrar animales y collares, definir las zonas de pastoreo, revisar el monitoreo y atender las alertas. Las capturas se tomaron en la aplicación publicada, con la unidad productiva «Fundo ICHU» y el idioma en español.

### K.1. Ingresar y elegir la unidad productiva

1. El usuario ingresa con su correo y contraseña.
2. En la parte superior elige la **unidad productiva**; a su lado aparece su rol (por ejemplo, **Administrador ganadero** o **Veterinario**). Los botones de la derecha cambian el idioma (ES/EN) y el tema claro u oscuro.
3. **Mi hato** resume el periodo elegido: animales monitoreados, alertas abiertas por tipo, animales fuera de la geocerca, tasa de mortalidad, nacimientos y preñeces confirmadas. Cada indicador explica cómo se calcula.

<p align="center">
  <img src="../assets/images/user-guide/web/01-dashboard.jpg" alt="Panel Mi hato con los indicadores del periodo" width="720">
</p>

<p align="center"><em>Figura K.1. Mi hato.</em></p>

### K.2. Registrar los animales

1. En **Animales**, la lista se filtra por arete, estado o lote.
2. **Registrar animal** abre un formulario con el arete, la fecha de nacimiento, la raza, el sexo y la etapa productiva. El arete debe ser único en la unidad productiva.

<p align="center">
  <img src="../assets/images/user-guide/web/02-cattle-list.jpg" alt="Lista de animales con filtros" width="720">
</p>

<p align="center"><em>Figura K.2. Lista de animales.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/03-register-animal.jpg" alt="Formulario de registro de un animal" width="720">
</p>

<p align="center"><em>Figura K.3. Registro de un animal.</em></p>

### K.3. Agrupar los animales en lotes

En **Animales → Lotes**, **Crear lote** agrupa animales para su manejo. Al abrir un lote, **Agregar al lote** incorpora un animal activo. Las zonas de pastoreo y algunos reportes se definen por lote.

<p align="center">
  <img src="../assets/images/user-guide/web/04-lots.jpg" alt="Lotes de la unidad productiva" width="720">
</p>

<p align="center"><em>Figura K.4. Lotes.</em></p>

### K.4. Registrar y asignar los collares

1. En **Dispositivos IoT**, **Registrar dispositivo** pide el número de serie impreso en el collar, el tipo de dispositivo y la versión de firmware.
2. **Asignar** vincula un collar disponible con un animal activo que no tenga collar. Desde ese momento el collar reporta la actividad y la ubicación de ese animal.
3. La tabla muestra el estado de cada collar, su comunicación, su batería y el animal asignado; **Liberar** lo desvincula.

<p align="center">
  <img src="../assets/images/user-guide/web/05-iot-devices.jpg" alt="Lista de dispositivos IoT con su estado" width="720">
</p>

<p align="center"><em>Figura K.5. Dispositivos IoT.</em></p>

### K.5. Definir las zonas de pastoreo

1. En **Ubicación y cercas**, el mapa muestra la última posición conocida de cada animal activo.
2. **Dibujar zona de pastoreo** activa el dibujo: cada clic en el mapa agrega un vértice (se necesitan al menos tres). El formulario pide el lote, el nombre, la tolerancia de GPS en metros y la severidad.
3. **Redefinir** cambia los vértices de una zona existente. Cuando un animal del lote sale de su zona, el gateway del rancho genera una alerta de geocerca.

<p align="center">
  <img src="../assets/images/user-guide/web/06-locations-and-fences.jpg" alt="Mapa con la zona de pastoreo y la posición de los animales" width="720">
</p>

<p align="center"><em>Figura K.6. Ubicación y cercas.</em></p>

### K.6. Revisar el monitoreo y los rangos normales

1. **Monitoreo → Resumen** muestra, por animal, la última temperatura corporal, frecuencia cardiaca, índice de actividad, índice de metano y posición. Un valor antiguo se marca como «Desactualizado» y un dato ausente como «Sin lectura», nunca como cero.
2. **Monitoreo → Umbrales** define los rangos normales por etapa productiva y métrica, con severidad de advertencia o crítica. Una lectura fuera de rango genera una alerta.

<p align="center">
  <img src="../assets/images/user-guide/web/07-herd-monitoring.jpg" alt="Monitoreo del hato con los últimos valores por animal" width="720">
</p>

<p align="center"><em>Figura K.7. Monitoreo del hato.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/08-thresholds.jpg" alt="Rangos normales por etapa productiva y métrica" width="720">
</p>

<p align="center"><em>Figura K.8. Umbrales de monitoreo.</em></p>

### K.7. Atender las alertas

1. **Alertas** lista las alertas generadas por temperatura, frecuencia cardiaca, actividad, metano y geocerca, con su severidad y estado. Los filtros permiten ver solo las pendientes o las de un animal.
2. **Abrir** muestra el detalle: valor detectado y rango normal. El usuario escribe el **hallazgo** y, si corresponde, la **acción** tomada, y pulsa **Atender alerta**. La alerta pasa a «Atendida» y la atención queda visible para el veterinario autorizado y en la aplicación móvil.

<p align="center">
  <img src="../assets/images/user-guide/web/09-alerts.jpg" alt="Lista de alertas con severidad y estado" width="720">
</p>

<p align="center"><em>Figura K.9. Alertas.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/10-attend-alert.jpg" alt="Detalle de una alerta con el formulario de atención" width="720">
</p>

<p align="center"><em>Figura K.10. Atención de una alerta.</em></p>

### K.8. Consultar reportes y el plan contratado

1. **Reportes** ofrece las tendencias del lote, la curva epidemiológica y el reporte ejecutivo del periodo elegido. En las tendencias, un animal se marca como atípico cuando su promedio se aleja del promedio del lote más de las desviaciones estándar elegidas.
2. **Mi plan** muestra la suscripción vigente, el número de collares, los importes y las funciones incluidas, y permite descargar el comprobante.

<p align="center">
  <img src="../assets/images/user-guide/web/11-reports.jpg" alt="Reportes con tendencias del lote" width="720">
</p>

<p align="center"><em>Figura K.11. Reportes.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/12-my-plan.jpg" alt="Suscripción vigente con importes y funciones" width="720">
</p>

<p align="center"><em>Figura K.12. Mi plan.</em></p>

### K.9. Uso por el médico veterinario

El veterinario ingresa con su propia cuenta y solo ve las unidades productivas que el ganadero le autorizó. Usa las mismas pantallas de monitoreo, alertas e historial clínico, y registra hallazgos e intervenciones sobre los animales.

1. Junto a la unidad productiva aparece el rol **Médico veterinario**. En **Alertas** ve las mismas alertas de la unidad y las atiende con su hallazgo.
2. **Abrir** muestra el valor detectado frente al rango normal, por ejemplo un índice de metano de 88.6 cuando el rango es de 0 a 80.
3. **Historial clínico** reúne, por animal, el resumen de salud (etapa productiva, últimos valores y alertas pendientes) y la línea de tiempo de eventos de campo e intervenciones clínicas.

<p align="center">
  <img src="../assets/images/user-guide/web/13-vet-alerts.jpg" alt="Alertas vistas desde la cuenta del médico veterinario" width="720">
</p>

<p align="center"><em>Figura K.13. Alertas en la sesión del veterinario.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/14-vet-alert-detail.jpg" alt="Detalle de una alerta de metano con su rango normal" width="720">
</p>

<p align="center"><em>Figura K.14. Detalle de una alerta.</em></p>

<p align="center">
  <img src="../assets/images/user-guide/web/15-vet-clinical-history.jpg" alt="Historial clínico de un animal con su línea de tiempo" width="720">
</p>

<p align="center"><em>Figura K.15. Historial clínico.</em></p>

<div style="break-after: page; page-break-after: always;"></div>
