[← SailorBridge](README.md)

# Flujos y eventos programados

¿Haces la misma comprobación cada viernes? Busca un flujo que te sirva en el proyecto antes de programar el mensaje que lo ejecuta.

**Detalles** → **Personalizar proyecto** → **Flujos del proyecto**

Un flujo permite a tu proyecto repetir una tarea. Tiene un nombre que puedes escribir en el chat y pasos y opciones guardados para ese proyecto. Un evento programado envía un mensaje al chat del proyecto a la hora que elijas. El mensaje puede hacer una pregunta al líder o iniciar un flujo.

## Buscar y ejecutar un flujo

Escribe `/` para ver accesos activos como `/agent` y `/write-review`. Elige **Todos los comandos** o sigue escribiendo el nombre.

Cuando envías un comando de flujo en segundo plano, el **Líder** suele usar la conversación para redactar la descripción y poner la tarea en cola. Si **Iniciar directamente** está activado para ese flujo, tu texto pasa a ser la descripción y la tarea entra en cola de inmediato. La opción está desactivada de forma predeterminada en los flujos integrados en segundo plano. Cuando el líder propone una tarea por su cuenta, elige **Sí, Hazlo** para iniciarla.

| Flujo integrado | Cuándo usarlo y qué obtienes |
| --- | --- |
| `/ask` | Aclara una decisión. Responde a una pregunta cada vez para recibir un resumen de requisitos. |
| `/plan` | Planifica un trabajo que requiere varias tareas. Lee el plan y el lote propuesto, y elige **Poner Todas en Cola**, **Revisar Plan** o **Ahora No**. El plan es en sí una tarea que puedes seguir. |
| `/agent` | Encarga a un trabajador un trabajo mecánico o que lleve tiempo. Un trabajador lo realiza e informa del resultado sin una ronda de revisión. |
| `/write-review` | Encarga una implementación al proyecto e indica cómo comprobarla. Quien escribe hace el trabajo. Se ejecutan las comprobaciones y tanto quien escribe como quien revisa examinan el resultado. |
| `/write-flow` y `/edit-flow` | Describe una tarea repetible para crear un flujo o indica cómo debe cambiar uno existente. El resultado se guarda para tu proyecto. |

## Escribir y revisar

Para pedir una revisión independiente, abre **Escribir y revisar** en el chat. Elige a quien escribe y a otro revisor que cumpla los requisitos, por ejemplo otra ventana o familia de modelos. Guarda si se solicita. Los roles se aplican al proyecto entero, incluso en distintos equipos.

Comprueba el destino y pulsa **Preparar solicitud**. Lee la solicitud antes de enviarla. El envío puede autorizar la ejecución en ese momento.

[Escribir y revisar](roles-and-rules.md)

## Escribir o editar un flujo del proyecto

1. `/write-flow Enumera solo los archivos Markdown modificados.`
2. Si quien escribe necesita una decisión, responde a la pregunta en el chat. Una vez escrito y comprobado el flujo, el chat muestra el nombre con el que se ha guardado. Elige **Ver flujo** para leer su descripción, sus pasos y sus opciones. Su nombre ya está disponible en el menú **Todos los comandos**.
3. Para modificar el flujo, elige **Editar en el chat** o envía `/edit-flow <name> <change>`. Indica qué debe cambiar y qué debe conservarse. Editar un flujo personalizado sustituye la versión del proyecto. Editar uno integrado crea uno personalizado con otro nombre. Consulta la entrega para ver los valores efectivos de las opciones y las reglas de pasos que se quitaron al editarlo.

También puedes editar las opciones de un flujo en su página de detalles. Si sigue instrucciones guardadas, puedes editarlas allí para la próxima ejecución. Desactiva **Activado** para retirar el flujo del menú del proyecto para nuevas ejecuciones. Las tareas en cola y en curso pueden terminar. Los dos comandos de escritura de flujos siguen disponibles.

## Programar un mensaje

1. **Detalles** → **Personalizar proyecto** → **Eventos programados** → **+**

   > Resume las tareas pendientes.

2. Selecciona **Frecuencia**. Elige **Una vez** para una fecha y hora locales futuras, **Cada día** para una hora cada día o **Días laborables** de lunes a viernes. Con **Cada pocos minutos**, fija **Intervalo (minutos)** entre 5 y 720. Usa **Desde** y **Hasta** para limitarlo a una parte del día.
3. Comprueba **Zona horaria**, que al principio es la de tu navegador, y guarda. La lista muestra la primera línea del mensaje y la próxima hora de ejecución. Crear el evento autoriza el mensaje. A la hora fijada, aparece en el chat bajo tu nombre con la marca **Programado**. Cada activación usa un turno completo del líder.

Las horas siguen la zona horaria seleccionada. Si un cambio de hora omite una hora programada, el evento usa la siguiente hora válida. Si el reloj repite esa hora, usa la primera aparición. Un evento por intervalos con una franja horaria omite las ejecuciones fuera de ella.

Abre el evento para cambiar su mensaje o su horario. Al guardar se vuelve a calcular la próxima ejecución. Desactiva el evento para detener los futuros mensajes y actívalo cuando quieras reanudarlo. Al reactivarse, empieza desde ese momento. Tras una interrupción del servicio de programación, solo se envía la ejecución omitida más reciente. Busca un evento por su texto o número exacto, como `#6`. Usa **Completado** para encontrar un evento de una sola vez que ya terminó.

## Si algo falla

- Un proyecto puede tener 30 flujos personalizados. Al llegar al límite, elimina uno que ya no necesites antes de crear otro. Si un nombre ya está en uso, edita ese flujo o elige otro nombre. Si la edición indica que una regla de paso eliminada es demasiado larga para incluirla en la entrega, acórtala o muévela en la página del flujo y vuelve a intentar el cambio.
- Un proyecto puede tener hasta 20 eventos programados. Al llegar al límite, elimina un evento antes de añadir otro. Si un evento de una sola vez ya se ejecutó, crea otro para repetirlo. Usa una hora futura y un intervalo dentro del rango indicado.
- Si un mensaje programado menciona un flujo ausente o deshabilitado o un elemento numerado que falta, esa ejecución se consume. Corrige el mensaje o habilita el flujo antes de la próxima ejecución. Si un flujo interactivo programado indica que otro está ocupado, espera a una activación posterior.
