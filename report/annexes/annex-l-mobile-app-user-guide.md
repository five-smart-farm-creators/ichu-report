## Anexo L. Guía de uso de la aplicación móvil

Esta guía muestra, paso a paso, cómo el ganadero y el médico veterinario usan la aplicación móvil de ICHU en el campo: ingresar, elegir la unidad productiva, consultar el hato, revisar las alertas y registrar la atención. La aplicación consume la misma API que la aplicación web, de modo que los datos coinciden en ambos productos.

Las capturas se generaron con las pruebas de interfaz del repositorio [https://github.com/five-smart-farm-creators/ichu-mobile-app](https://github.com/five-smart-farm-creators/ichu-mobile-app), que dibujan cada pantalla con datos de ejemplo. Por eso muestran identificadores ficticios y la marca «DEBUG» en la esquina superior derecha.

### L.1. Instalar la aplicación

- **Android:** el equipo envía una invitación de Firebase App Distribution. El usuario abre el correo en su teléfono, acepta la invitación con su cuenta de Google, descarga la aplicación y permite la instalación de aplicaciones de origen desconocido.
- **iOS:** el flujo de pruebas genera un IPA sin firmar, que cada probador firma con su Apple ID; la instalación con un Apple ID gratuito vence a los siete días.

### L.2. Iniciar sesión

El usuario ingresa con el mismo correo y contraseña de la aplicación web. El botón de idioma, arriba a la derecha, cambia entre español e inglés.

<p align="center">
  <img src="../assets/images/user-guide/mobile/01-login.png" alt="Pantalla de inicio de sesión de la aplicación móvil" width="280">
</p>

<p align="center"><em>Figura L.1. Inicio de sesión.</em></p>

### L.3. Elegir la unidad productiva

La aplicación lista solo las unidades productivas que la plataforma autoriza para la cuenta, con el tipo de acceso de cada una. El usuario pulsa **Use this ranch** («Usar esta unidad») en la que trabajará durante la sesión.

<p align="center">
  <img src="../assets/images/user-guide/mobile/02-ranch-selection.png" alt="Lista de unidades productivas autorizadas" width="280">
</p>

<p align="center"><em>Figura L.2. Selección de la unidad productiva.</em></p>

### L.4. Consultar y registrar animales

1. La lista del hato muestra los animales de la unidad productiva con su arete y su estado.
2. Para agregar un animal, el usuario completa el formulario de registro con el arete, la raza, el sexo, la etapa productiva y la fecha de nacimiento, y pulsa **Save** («Guardar»). El animal se guarda solo cuando la plataforma lo acepta.
3. Al tocar un animal se abre su ficha.

<p align="center">
  <img src="../assets/images/user-guide/mobile/03-cattle-list.png" alt="Lista de animales del hato" width="240">
  <img src="../assets/images/user-guide/mobile/04-cattle-register-form.png" alt="Formulario de registro de un animal" width="240">
  <img src="../assets/images/user-guide/mobile/05-cattle-profile.png" alt="Ficha de un animal" width="240">
</p>

<p align="center"><em>Figura L.3. Lista del hato, registro de un animal y ficha del animal.</em></p>

### L.5. Revisar el monitoreo de un animal

Desde la ficha, **Animal monitoring** muestra los últimos valores válidos del collar: temperatura corporal, índice de actividad, ritmo cardíaco, índice de metano y última posición, con la hora de cada captura. Un dato ausente se informa como «sin medición válida» y nunca como cero.

<p align="center">
  <img src="../assets/images/user-guide/mobile/06-animal-monitoring.png" alt="Monitoreo de un animal con sus últimos valores" width="280">
</p>

<p align="center"><em>Figura L.4. Monitoreo de un animal.</em></p>

### L.6. Revisar y atender las alertas

1. **Ranch alerts** lista las alertas de la unidad productiva con su tipo, severidad, animal y hora. El filtro de estado permite ver solo las pendientes.
2. En una alerta pendiente, **Reconocer alerta en la nube** abre un formulario donde el usuario escribe el hallazgo u observación y, si corresponde, la acción tomada, y pulsa **Guardar reconocimiento en la nube**. El reconocimiento queda registrado con la hora del servidor y se ve también en la aplicación web; no cierra la alerta ni reemplaza la evaluación clínica.
3. Cuando llega una alerta crítica nueva, la aplicación muestra una notificación en el teléfono.

<p align="center">
  <img src="../assets/images/user-guide/mobile/07-ranch-alerts.png" alt="Lista de alertas de la unidad productiva" width="280">
  <img src="../assets/images/user-guide/mobile/08-alert-acknowledgement.png" alt="Registro de la atención de una alerta" width="280">
</p>

<p align="center"><em>Figura L.5. Alertas de la unidad productiva y registro de su atención.</em></p>

### L.7. Trabajar en campo con el gateway del rancho

En el rancho, la aplicación puede consultar el detalle de una alerta generada por el Portable Edge Gateway y guardar un registro de campo, aun sin Internet. El registro se sincroniza con la plataforma cuando vuelve la conexión.

<p align="center">
  <img src="../assets/images/user-guide/mobile/09-edge-alert-detail.png" alt="Detalle de una alerta generada por el gateway del rancho" width="280">
  <img src="../assets/images/user-guide/mobile/10-field-record-es.png" alt="Registro de campo en español" width="280">
</p>

<p align="center"><em>Figura L.6. Detalle de una alerta del gateway y registro de campo.</em></p>

<div style="break-after: page; page-break-after: always;"></div>
