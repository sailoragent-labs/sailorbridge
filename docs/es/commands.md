[← SailorBridge](README.md)

# Comandos

¿Por qué sigue esperando una tarea? Pregunta en el chat del proyecto con `/job` seguido del número de tarea. Escribe `/` para ver accesos activos como `/agent` y `/write-review`. Elige **Todos los comandos** o sigue escribiendo el nombre.

| Qué escribir | Qué ocurre |
| --- | --- |
| `/job #12 ¿Qué está esperando?` | El **Líder** recibe la tarea 12 y tu pregunta. |
| `/event #6 Pásalo a los días laborables.` | El **Líder** recibe el evento programado 6 y el cambio que pides. |
| `/memory #3 ¿Cuándo se aplica?` | El **Líder** recibe la entrada de memoria 3 y tu pregunta. |
| `/do ¿Qué rama está activa?` | El **Líder** hace el trabajo en este turno del chat e informa del resultado, incluido lo que no pudo hacer. |
| `/account` | Añadir, ver, quitar o restaurar cuentas de motor en una máquina |
| `/clear` | Borra el chat con un líder directo. Si el líder usa tmux, envía `/clear` a la herramienta. |

Con `@`, selecciona una ventana para escribir a su herramienta. Si eliges un equipo, pides al líder que ejecute allí un comando. Revisa el destinatario. Las teclas del terminal actúan en la ventana visible.

## Ejecutar un flujo por su nombre

| Comando | Qué obtienes |
| --- | --- |
| `/ask` | Una pregunta cada vez y, después, un resumen de requisitos en el chat. |
| `/plan` | Una tarea de planificación. Lee el plan y decide si quieres poner en cola las tareas propuestas. |
| `/agent` | Un trabajador realiza el trabajo e informa del resultado. |
| `/write-review` | Quien escribe hace el trabajo, ejecuta las comprobaciones y lo corrige según los ajustes de revisión del flujo. |
| `/write-flow` | Describe una tarea repetible. Cuando se completa correctamente, el flujo nuevo se guarda en el proyecto. |
| `/edit-flow` | Indica el nombre del flujo y el cambio. Una edición correcta sustituye un flujo personalizado. Editar un flujo integrado crea uno personalizado con un nombre nuevo. |

[Flujos y eventos programados](flows-and-scheduled-events.md)

## Instrucciones firmadas para acciones protegidas

SailorBridge firma automáticamente los mensajes que envías a tu proyecto, incluidos los comandos de flujo como `/agent` y las instrucciones privadas a tu proyecto en una sesión de agents. También firma las respuestas y aprobaciones en tarjetas, incluidas las de tareas y comandos, y las instrucciones que guardas en eventos programados. Las acciones de tareas como **Rehacer** y **Continuar** también se firman cuando están disponibles.

Cuando usas `sail exec`, la máquina vinculada que envía el comando a otra máquina del proyecto firma la solicitud. Una conversación con un amigo es un chat normal. Los mensajes reenviados y las respuestas de agentes pueden servir de contexto.

Antes de usar una instrucción protegida, la máquina que la recibe comprueba que procede de un dispositivo autorizado para la cuenta y que coincide con el proyecto y la acción previstos. Al aprobar un comando, también comprueba la tarjeta, el comando y el destino concretos. Si falta una firma obligatoria, ha caducado, entra en conflicto con una aprobación más reciente o no coincide con la acción, la máquina rechaza la acción. Un mensaje de proyecto que la máquina no puede verificar como tuyo no puede autorizar trabajo.

En **Seguridad**, abre **Eventos de seguridad recientes** para ver el aviso **Una máquina no pudo verificar el contenido** y el trabajo afectado. Revisa y vuelve a enviar la instrucción rechazada o inicia de nuevo la tarea. Si no se usó una respuesta, actualiza la tarjeta y responde de nuevo. Si se rechazó la aprobación de un comando, revísalo y vuelve a aprobarlo en una tarjeta vigente. Si se omitió un evento programado, revísalo y vuelve a guardarlo. Si `sail exec` indica que falló la verificación, el comando remoto no se ejecutó.

## Vincular, comprobar o quitar una máquina

| Comando de terminal | Cuándo usarlo |
| --- | --- |
| `sail login` | El comando de instalación lo ejecuta por ti. Ejecútalo de nuevo para obtener otro código de emparejamiento o restablecer el servicio en la misma dirección con las credenciales existentes. |
| `sail host status` | Comprueba la vinculación, la conexión, el servicio, la versión y la ubicación del registro. Añade `--trust` para ver la huella guardada de la clave del servidor. |
| `sail --version` | Muestra la versión instalada. |
| `sail upgrade` | Busca una actualización ahora. El resultado indica si instaló una versión nueva, si ya estaba al día o si la actualización falló. |
| `sail host service status` | Comprueba el servicio en segundo plano. Usa `sail host service install`, `sail host service restart` o `sail host service stop` para instalarlo, reiniciarlo o detenerlo. |
| `sail host run` | Ejecuta el servicio de la máquina en primer plano si no hay otra instancia en marcha. |
| `sail confirm` | Para **Confirma que eres tú**, obtén un código de inicio de sesión de un solo uso en el terminal de una máquina vinculada. |
| `sail recover` | Para **¿Olvidaste tu contraseña?**, obtén tu ID de capitán y un código de recuperación de contraseña de un solo uso en el terminal de una máquina vinculada. |
| `sail uninstall` | Elimina SailorBridge y sus datos locales, incluidas las copias de trabajo y los registros. Conserva tus directorios de proyecto y los inicios de sesión de los motores. |

Para los inicios de sesión de motores, `sail account list` muestra lo que reconoce la máquina. Usa `sail account add <name> <directory>` para registrar un directorio de inicio de sesión, `sail account remove <name>` para quitar un registro o ignorar un inicio de sesión predeterminado y `sail account restore <provider>` para volver a reconocer uno ignorado. Para un endpoint compatible, `sail account create <provider>` escribe una plantilla de configuración en `~/.sailorbridge/`, que `sail uninstall` elimina. [Configurar una cuenta de GLM, DeepSeek o Kimi desde una plantilla](engine-accounts-and-pacing.md#configurar-una-cuenta-de-glm-deepseek-o-kimi-desde-una-plantilla)

## Trabajar con elementos numerados del proyecto

En el terminal de una máquina vinculada, ejecuta los comandos siguientes en el directorio de proyecto configurado para el proyecto. Usa los números de los elementos de tu proyecto. Por ejemplo, la tarea que aparece como `#12` en el chat es `12` en un comando de terminal.

| Tarea | Comandos que puedes ejecutar en el terminal |
| --- | --- |
| Buscar una tarea | `sail job list` enumera las tareas abiertas. Añade `--all` para incluir las finalizadas. `sail job get 12` muestra la tarea 12. Añade `--json` para ver todos los detalles. |
| Detener o eliminar una tarea | `sail job stop 12` detiene la tarea. `sail job delete 12` elimina el registro de una tarea finalizada. |
| Buscar un evento | `sail event list` enumera los eventos habilitados aún pendientes de ejecución. Añade `--all` para incluir los deshabilitados o completados. `sail event get 6` muestra el mensaje y el horario. |
| Eliminar un evento | `sail event delete 6` elimina el evento programado. |
| Eliminar una entrada de memoria | `sail memory delete 3` elimina una entrada de forma permanente. Si está bloqueada, elimínala en **Memoria del proyecto** en la aplicación. |

Los comandos siguientes requieren una sesión activa del **Líder** o una tarea. En tu terminal devuelven `local_team_context_missing` incluso en el directorio del proyecto. Pide al **Líder** en el chat del proyecto lo que necesites. Para trabajar tú mismo con un elemento existente, abre **Lista de tareas**, **Eventos programados** o **Memoria del proyecto** en la aplicación. Los trabajadores tienen acceso de solo lectura a las tareas y los eventos.

| Quién lo ejecuta | Tarea y comandos |
| --- | --- |
| **Líder** | `sail job create <flow> "<task>"` pone en cola un flujo en segundo plano. `sail job edit 12 "<revised task>"` cambia una tarea abierta. `sail job retry 12` continúa el trabajo que lo permita con el mismo número. |
| **Líder** | `sail event create "Resume las tareas pendientes." --weekdays 09:00` programa un mensaje del chat del proyecto en la zona horaria de la máquina. Otros horarios usan `--once`, `--daily` o `--every`. Usa `--tz` para especificar una zona horaria. `sail event edit 6 --disable` pausa el evento. |
| **Líder** o trabajador | `sail memory list` enumera las entradas. `sail memory titles` enumera los títulos. `sail memory search "README"` devuelve hasta 10 coincidencias. `sail memory get 3` lee la entrada. |
| **Líder** o trabajador | `sail memory create "<title>" "<body>"` guarda un dato o propone una corrección con el mismo título. `sail memory edit 3 "<body>"` cambia una entrada. `sail memory conflicts` enumera los conflictos sin resolver. |
| **Líder** | `sail memory resolve <id> --value "<correct text>"` resuelve un conflicto. Usa el ID del conflicto. Una entrada bloqueada requiere tu decisión en **Memoria del proyecto**. |
| **Líder** o trabajador | `sail memory list --tidy` enumera candidatos y versiones. `sail memory review 3 --rev <version>` marca una entrada que merece conservarse. `sail memory merge` admite argumentos `--entry <id>:<version>` repetidos, además de `--title` y `--body`. |

Si un comando indica que hay una decisión pendiente, comprueba el valor actual en la respuesta antes de dar el cambio por aplicado.

## Ejecutar un comando localmente o en otra máquina del proyecto

Para un comando local, `sail run git status` envía la salida a tu terminal. Para un comando largo que no sea interactivo, añade `--fold` antes del comando. Recibes el resultado, las últimas líneas de la salida y la ruta al registro completo. Para una ventana local de tmux, `sail tmux read <window>` muestra su texto. `sail tmux send <window> "<text>"` rellena la entrada. Envía `sail tmux send <window> --key Enter` para confirmar la entrada.

Para ejecutar un comando en otra máquina tuya del mismo proyecto, empieza en el directorio del proyecto y sustituye `build-machine` por el nombre de la máquina de destino. Por ejemplo, `sail exec build-machine git status --short` se ejecuta en el directorio de ese proyecto en la máquina de destino. El código de salida y las últimas 40 líneas de la salida combinada, hasta 16 KiB, vuelven al terminal. Usa `--json` antes del nombre de la máquina para obtener un único resultado JSON.

El límite de tiempo predeterminado es de 5 minutos. Para cambiarlo, pon `--timeout` y un número positivo de segundos antes del nombre de la máquina. Una máquina emisora puede esperar el resultado de hasta 8 comandos. Ctrl-C termina la espera en el terminal. El comando remoto puede seguir ejecutándose.

## Si algo falla

- Si no se encuentra un atajo numerado, abre **Lista de tareas**, **Eventos programados** o **Memoria del proyecto** de este proyecto. Comprueba el número e incluye `#` en el chat.
- Si `sail exec` no puede identificar el proyecto, cambia a uno de los directorios de proyecto que aparecen. Si el destino está sin conexión o ha dejado de aceptar trabajo, vuelve a intentarlo cuando esté en línea y acepte trabajo. Un destino en línea tiene hasta 10 minutos para recoger un comando en cola. Si se desconecta antes, el comando espera 60 segundos a que vuelva a conectarse. Si el destino desaparece después de empezar, comprueba qué hizo el comando antes de repetirlo.
