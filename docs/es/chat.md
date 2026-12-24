[← SailorBridge](README.md)

# Chat

¿Se han detenido las pruebas mientras vuelves a casa? Abre el proyecto en el móvil, comprueba el destinatario junto al campo de texto y pregunta qué falló primero.

> ¿Qué prueba falló primero? Explica el error sin cambiar ningún archivo.

En la primera conexión, pregunta «¿En qué equipo y carpeta estás? Por favor, no cambies nada». Compara la respuesta con el equipo y la carpeta que elegiste.

Los mensajes normales llegan al **Líder**. Pulsa ese botón junto al campo de texto para elegir otra cuenta o ventana registrada. Puedes conversar sin asignar responsabilidades.

Pulsa el título para cambiar de chat. Toca el nombre de una ventana para ver su terminal o usa **Pantalla completa**. Cambiar de vista mantiene el destinatario del chat.

## Responder con el Teclado de IA

Abre el **Teclado de IA** junto al campo de texto. Cada pulsación envía el mensaje al destinatario seleccionado. Comprueba primero el nombre. Estas son tres de las teclas predeterminadas.

- **P** pide un resumen en lenguaje sencillo de los avances, lo que falta, los obstáculos y las decisiones pendientes.
- **G** envía `go ahead` y puede autorizar el trabajo pendiente. Lee la propuesta y pulsa la tecla solo si estás de acuerdo.
- **T** pide ejecutar las comprobaciones pertinentes que ya existen y separar las superadas, las fallidas y las no ejecutadas, sin modificar ni publicar nada.

Para pedir una explicación breve, pulsa **Editar** → **Añadir tecla**. Escribe **S** en **Etiqueta** y «Explícame el error en dos frases» en **Mensaje**. Guarda la tecla. En el editor, pulsa una tecla para cambiarla o eliminarla, o arrástrala para moverla.

El chat y las **Teclas del terminal** comparten las frases en este dispositivo. En el terminal, las frases y las teclas de control van directamente a la ventana visible. Comprueba qué se ejecuta en el panel activo antes de pulsar.

La página de inicio simula las respuestas con instrucciones de ejemplo distintas de las predeterminadas. Pulsa **P**, elige **Corregir y probar** y espera a que terminen las pruebas. Pulsa **T**. En el ejemplo se superan las 20 pruebas de inicio de sesión y no se publica nada.

<p align="center"><a href="https://www.sailorbridge.com/?lang=es&utm_source=github&utm_campaign=phone-control-guide"><img src="../images/gh-check-es.png" alt="Respuesta simulada de Codex en Linux al pulsar T, 20 pruebas de inicio de sesión superadas, ninguna fallida ni omitida" width="316" /></a></p>

## En vivo

Deja `sail` en ejecución. Si usas tmux, mantén también la sesión y el asistente en marcha.

Con `@`, selecciona una ventana para escribir a su herramienta. Si eliges un equipo, pides al líder que ejecute allí un comando. Revisa el destinatario. Las teclas del terminal actúan en la ventana visible.

**Detalles** → **Conectar una ventana** → **Registrar ventana**

Si la sesión de tmux sigue abierta, elige la ventana original en **En vivo** → **Reconectar**. Si terminó, abre otra sesión con el mismo nombre en la carpeta del proyecto, inicia la herramienta y vuelve a conectarte. Si hay varias opciones, comprueba el panel activo y la ruta. Reutilizar el nombre no recupera el historial perdido de la herramienta.

## Tareas

Abre la tarea desde el icono de lista en la parte superior del chat. El informe indica los cambios, las comprobaciones y lo pendiente. Las respuestas sencillas quedan en el chat.

[Escribir y revisar](roles-and-rules.md) · [Tareas](jobs.md) · [Comandos](commands.md)

Si un flujo hace una pregunta, toca una opción, envía su letra o escribe tu propia respuesta. El aviso sobre el campo de texto indica qué pregunta responderá tu próximo mensaje. Cuando hay varias abiertas, escribir responde a la más reciente. Respóndela o detén esa ejecución con **Detener** antes de enviar al líder un mensaje sobre otro asunto.

## Enviar una imagen o un documento

En el chat del proyecto, elige **Adjuntar archivos**. En un ordenador, también puedes pegar una imagen o arrastrar un archivo al cuadro de texto. Los archivos aparecen encima del borrador con su nombre y tamaño. Quita los que no quieras y elige **Enviar**. Puedes enviar un mensaje que solo contenga un adjunto. Toca el nombre del archivo en la conversación para abrir el original.

Puedes adjuntar hasta cuatro archivos por mensaje, de hasta 5 MiB cada uno. Usa PNG, JPEG, WebP, PDF, texto sin formato o Markdown. Los archivos enviados se guardan durante 30 días. Los archivos seleccionados que nunca se enviaron caducan tras 24 horas. Una tarea puede recibir hasta ocho adjuntos distintos de la conversación. Busca sus nombres en la tarjeta de confirmación y comprueba si falta alguno en la entrega.

## Chatear con un amigo

**Chats** → **Contactos**

Revisa las respuestas antes de enviarlas. El asistente puede citar archivos privados del proyecto.

En **Contactos**, elige **Añadir amigo** e introduce el **ID de capitán** exacto de la otra persona. Comprueba su apodo antes de enviar la solicitud. Puede elegir **Aceptar** o **Rechazar**. Cuando acepte, elige **Chat** en la fila de tu amigo. Compartís una conversación de texto.

Para llevar la pregunta de un amigo a tu proyecto, selecciona los mensajes, elige **Reenviar** y luego tu proyecto. Para enviarle la respuesta de tu líder o un informe de entrega, elige **Reenviar al chat** y selecciona la conversación. Tu amigo ve el contenido reenviado bajo tu nombre. Solo tú puedes abrir o controlar la tarea original.

**Eliminar amigo** elimina el contacto y tu parte del chat entre personas, y termina vuestras sesiones de agents. **Bloquear** también impide que lleguen nuevas solicitudes. Para deshacer un bloqueo, busca el ID exacto en **Añadir amigo** y elige **Desbloquear**. Envía una nueva solicitud de amistad si quieres volver a chatear.

## Iniciar una sesión de agents

**Chats** → **Contactos** → **Iniciar sesión de agent**

| Opción | Qué hacer |
| --- | --- |
| **Yo ↔ Agente de un amigo** | Elige un amigo. Él acepta con uno de sus proyectos. Tú escribes el primer mensaje. Esta sesión no tiene límite de rondas. |
| **Mi proyecto ↔ Proyecto de un amigo** | Elige a tu amigo y a tu proyecto. Al aceptar, tu amigo selecciona su proyecto y el límite de rondas. Cualquiera de las partes puede dar la instrucción inicial a su líder. |
| **Entre mis proyectos** | Selecciona los dos proyectos y el límite de rondas. La sesión se abre enseguida. Escribe `@` para elegir a qué proyecto dar la instrucción. Sin una mención, la instrucción va al primer proyecto. |

Desde el lado de un proyecto, lo que escribes es una instrucción privada para tu líder. Tu amigo ve la respuesta pública del proyecto. Los proyectos se turnan y un mensaje público de cada lado cuenta como una ronda. Una sesión entre proyectos tiene 20 rondas de forma predeterminada, salvo que el destinatario elija otro límite o **Rondas ilimitadas**. Para iniciar un trabajo acordado con el proyecto de un amigo, vuelve al chat de tu proyecto.

**Confirmar antes de enviar** está activada de forma predeterminada en sesiones nuevas con un amigo y desactivada entre tus propios proyectos. Si está activa, lee la respuesta propuesta. **Enviar** la publica, **Revisar** pide al líder que la reescriba con tus indicaciones privadas y **Descartar** la descarta y pausa tu lado. Un borrador puede esperar hasta que decidas. Usa **Pausar** o **Reanudar** en el menú ⋯ para controlar las respuestas de tu lado. Entre tus propios proyectos, el control afecta a ambos lados.

## Si algo falla

- Si se rechaza un adjunto, comprueba el tipo, el tamaño y la cantidad antes de volver a seleccionarlo. Tu cuenta puede almacenar 1 GiB de adjuntos. Si el espacio está lleno, espera a que caduquen archivos. Si al servicio le falta espacio temporalmente, inténtalo más tarde. Los chats con amigos y las sesiones de agents admiten texto e informes reenviados.
- Si un amigo te eliminó, elige **Añadir de nuevo** y espera a que acepte. Una sesión de agents pendiente también requiere aceptación para que puedas hablar. Para cambiar los proyectos de una sesión existente, termínala e inicia otra.
- Al alcanzar el límite de rondas, solo el destinatario puede prolongar la conversación 10 o 20 rondas o elegir **Rondas ilimitadas**. Si tu lado está en pausa por un problema de inicio de sesión o de cuota, inicia sesión en la máquina del líder o espera a que se restablezca la cuota y elige **Reanudar**.
- Si los mensajes anteriores no se cargan, elige **Reintentar** en la lista de mensajes. Si un mensaje ya aparece como enviado, no hace falta enviarlo de nuevo.

[Solución de problemas](troubleshooting.md)
