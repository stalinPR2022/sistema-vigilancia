# Manual de usuario
## Sistema de vigilancia con análisis de eventos

---

## 1. Introducción

El Sistema de vigilancia con análisis de eventos permite supervisar las aperturas de una puerta y detectar aquellas que ocurren fuera del horario autorizado. Cuando se detecta una apertura fuera de horario, el sistema genera una alerta, activa una alarma visual simulada y envía una notificación por correo electrónico y por Telegram.

Este manual está dirigido al **operador**, que es la persona encargada de configurar los horarios permitidos, simular aperturas y consultar los eventos registrados.

> **Importante:** este sistema es un prototipo académico. Las aperturas no provienen de un sensor físico, sino que se generan desde la propia aplicación mediante el botón **Simular apertura**.

---

## 2. Acceso al sistema

1. Abra un navegador web (Google Chrome, Microsoft Edge o Mozilla Firefox).
2. Ingrese la dirección del sistema: `http://sistema-vigilancia.test`
   (o la dirección indicada por el administrador del equipo).
3. Utilice el menú superior para moverse entre las secciones:

| Opción del menú | Para qué sirve |
|---|---|
| **Horarios** | Definir los días y horas en que se permite abrir la puerta. |
| **Simulación** | Generar una apertura de la puerta y ver su resultado. |
| **Historial** | Consultar todas las aperturas registradas, sus alertas y notificaciones. |

No se requiere usuario ni contraseña para utilizar el prototipo.

---

## 3. Configurar los horarios permitidos

Antes de simular aperturas, se debe definir en qué días y horas está autorizado abrir la puerta.

### Pasos

1. Seleccione **Horarios** en el menú superior.
2. Marque las casillas de los **días** en que se permiten aperturas (por ejemplo, de lunes a viernes).
3. Indique la **hora de inicio** y la **hora de finalización** del horario permitido.
4. Presione **Guardar**.
5. El sistema mostrará un mensaje de confirmación y la tabla inferior mostrará los horarios registrados.

### Modificar o quitar un horario

- **Para cambiar las horas**, establezca los nuevos valores y presione **Guardar**. Los horarios existentes se actualizan sin crear duplicados.
- **Para quitar un día**, desmarque su casilla y presione **Guardar**. Ese día quedará sin horario.
- **Para dar a un día un horario distinto**, marque solo ese día, establezca sus horas y guarde.

### Reglas que debe conocer

| Regla | Ejemplo |
|---|---|
| Todos los días marcados comparten el mismo intervalo al guardarlos. | Lunes a viernes de 08:00 a 18:00. |
| La hora de inicio está **incluida** en el horario permitido. | Una apertura a las 08:00 es autorizada. |
| La hora de finalización **no está incluida**. | Una apertura a las 18:00 en punto es anómala. |
| Un día **sin horario** se considera no autorizado. | Si el domingo no está marcado, cualquier apertura ese día es anómala. |
| Cada día admite un solo intervalo, y no puede cruzar la medianoche. | No es posible configurar de 22:00 a 06:00. |
| Cambiar un horario solo afecta a las aperturas **posteriores**. | Los eventos ya registrados conservan su clasificación. |

### Mensajes de error frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| No se seleccionó ningún día | Marque al menos un día antes de guardar. |
| Falta la hora de inicio o de finalización | Complete ambos campos. |
| La hora de inicio es igual o posterior a la hora final | Corrija el intervalo para que la hora de inicio sea anterior. |

Si ocurre un error, los horarios guardados anteriormente no se modifican.

---

## 4. Simular una apertura

### Pasos

1. Seleccione **Simulación** en el menú superior.
2. Presione el botón **Simular apertura**.
3. El sistema registra la apertura con la fecha y hora actuales (hora de El Salvador) y muestra el resultado en la misma pantalla.

Puede repetir la simulación las veces que necesite; cada una genera un evento nuevo.

### Cómo interpretar el resultado

**Si la apertura está dentro del horario permitido**, el sistema muestra:

- Clasificación **AUTORIZADO** (en verde).
- Un mensaje indicando que no se generó ninguna alerta.
- No se envían notificaciones.

**Si la apertura está fuera del horario permitido**, el sistema muestra:

- Clasificación **ANOMALO** (en rojo).
- Un recuadro de **¡Alerta de seguridad!** con el número de alerta.
- El estado de la **alarma simulada: ACTIVADA**.
- El resultado de la **notificación por correo electrónico**.
- El resultado de la **notificación por Telegram**.

### Estados de las notificaciones

| Estado | Significado |
|---|---|
| **ENVIADO** | El servicio (correo o Telegram) aceptó el mensaje. |
| **FALLIDO** | Ocurrió un error al intentar enviar el mensaje por ese canal. |
| **PENDIENTE** | El envío todavía no se ha intentado. |

Si un canal falla, el sistema de todas formas intenta enviar por el otro canal. La alerta y el evento quedan registrados en cualquier caso.

### Dónde se reciben las notificaciones

- **Correo electrónico:** en la bandeja de pruebas de Mailtrap configurada para el sistema.
- **Telegram:** en la conversación con el bot del sistema. El mensaje incluye la puerta, el número de evento y de alerta, la fecha y hora, la clasificación y el estado de la alarma.

---

## 5. Consultar el historial

### Ver la lista de eventos

1. Seleccione **Historial** en el menú superior.
2. Se mostrará una tabla con todas las aperturas registradas, ordenadas de la más reciente a la más antigua. Cada fila indica:
   - Número de evento
   - Fecha y hora (hora de El Salvador)
   - Puerta
   - Clasificación (AUTORIZADO, ANOMALO o PENDIENTE)
3. La lista muestra 10 eventos por página. Use los controles de paginación al pie de la tabla para ver más.

### Ver el detalle de un evento

1. En la fila del evento que desea consultar, presione **Ver detalle**.
2. Se mostrará la información del evento:
   - **Evento autorizado:** sus datos y un mensaje indicando que no tiene alerta asociada.
   - **Evento anómalo:** sus datos, la alerta generada, el estado de la alarma simulada y una tabla con los resultados de las notificaciones por correo (SMTP) y por Telegram, incluida la fecha del intento y el detalle del resultado.
3. Presione **Volver al historial** para regresar a la lista.

La consulta del historial es solo de lectura: revisar los eventos no modifica ningún registro.

---

## 6. Significado de las clasificaciones

| Clasificación | Significado |
|---|---|
| **AUTORIZADO** | La apertura ocurrió dentro del horario permitido. |
| **ANOMALO** | La apertura ocurrió fuera del horario permitido o en un día sin horario. Genera una alerta y notificaciones. |
| **PENDIENTE** | El evento se registró, pero todavía no se evaluó. En condiciones normales no debería aparecer en eventos nuevos. |

---

## 7. Preguntas frecuentes

**¿Por qué una apertura salió ANOMALO si creo que estaba dentro del horario?**
Revise en **Horarios** que el día actual esté marcado y que la hora de la apertura sea anterior a la hora de finalización (la hora final no está incluida). Recuerde también que los cambios de horario solo afectan a las aperturas nuevas.

**Una notificación aparece como FALLIDO. ¿Se perdió la alerta?**
No. La alerta y el evento quedan registrados aunque falle uno o ambos canales. El estado FALLIDO indica un problema de conexión o de configuración del servicio externo; comuníquelo al administrador del sistema.

**¿Puedo cambiar la clasificación de un evento ya registrado?**
No. La clasificación se asigna automáticamente al momento de la apertura y se conserva como registro histórico.

**¿Puedo supervisar más de una puerta?**
No. El prototipo supervisa únicamente la Puerta principal.
