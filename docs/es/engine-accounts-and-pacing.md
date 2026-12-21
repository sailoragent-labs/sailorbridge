[← SailorBridge](README.md)

# Cuota y cuentas

¿Quieres guardar parte de tu cuota para trabajar esta noche? Abre **Chats** → **Cuota** y compara las cuentas de tus suscripciones.

Comprueba la cuenta y el equipo, los límites a corto plazo y semanales, la hora de la lectura y el próximo reinicio. Una cuenta habilitada puede haber agotado su cuota.

Solo las cuentas compatibles sin interfaz gráfica pueden mostrar la cuota disponible, el próximo reinicio y el **Umbral de reserva**. Fija una reserva en la cuenta que vas a usar. No puedes sumar ni transferir cuotas.

Una ventana tmux registrada usa la herramienta y la sesión del panel activo. SailorBridge no elige modelo ni consulta la cuota de esa ventana. Comprueba el consumo en la propia herramienta.

## Buscar o añadir una cuenta

¿Falta el asistente? Inicia sesión en ese ordenador y comprueba las cuentas con `sail account list`. Para OpenCode, ábrelo en tmux y actualiza la lista de ventanas.

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

Para añadir otro inicio de sesión, inicia sesión en el motor en un directorio de cuenta independiente. Ejecuta `sail account add <name> <directory>` con ese directorio y un nombre de 1 a 64 caracteres, único en la máquina, sin espacios ni barras. Por ejemplo, si tu segundo inicio de sesión está en esa ubicación, ejecuta `sail account add work "$HOME/codex-work"`. La siguiente consulta de cuota lo detecta sin reiniciar.

## Usar un endpoint compatible con Claude

Para un proveedor como DeepSeek o GLM, configura un directorio de cuenta de Claude Code independiente en tu máquina. En su archivo `settings.json`, establece la URL base del proveedor en `env.ANTHROPIC_BASE_URL` y su credencial en `env.ANTHROPIC_API_KEY` o `env.ANTHROPIC_AUTH_TOKEN`. Asigna a `ANTHROPIC_MODEL`, en el mismo objeto `env`, el nombre del modelo del proveedor. Puedes asignar por separado las familias Opus, Sonnet y Haiku usando `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` y `ANTHROPIC_DEFAULT_HAIKU_MODEL`.

Ejecuta allí `sail account add <name> <directory>` con el nombre y la ruta que elegiste. La cuenta funciona a través de Claude Code. Abre **Modelos disponibles** para ver los nombres de modelos leídos del directorio. Los modelos del endpoint usan esas asignaciones y no tienen ajuste de esfuerzo. Los detalles de la tarea muestran el modelo que realmente se ejecutó.

## Configurar una cuenta de GLM, DeepSeek o Kimi desde una plantilla

`sail account create` escribe un archivo local de configuración de Claude Code con el endpoint del proveedor, los modelos propuestos para los niveles alto, medio y bajo y un marcador para la clave, sin pedir, leer ni enviar tu clave ni registrar la cuenta.

Para configurar GLM, ejecuta lo siguiente en la máquina donde quieras usar la cuenta.

```sh
sail account create glm
```

Abre el archivo en un editor de texto como `nano`.

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

Sustituye `REPLACE_WITH_YOUR_API_KEY` por tu propia clave de GLM, conserva las comillas y guarda el archivo. Registra el directorio con el nombre que elijas. En este ejemplo se usa `glm`. El nombre debe ser único en esa máquina, tener de 1 a 64 caracteres y no contener espacios en blanco ni `/`.

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

Para DeepSeek o Kimi, empieza con el comando de tu proveedor. Abre el archivo `settings.json` en la ruta que muestra el comando y sustituye el marcador por la clave de tu proveedor. Usa el comando `sail account add` que aparece con el nombre elegido y comprueba después `sail account list`.

| Comando de plantilla | Endpoint en el archivo | Modelos propuestos que se muestran |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | El nivel alto usa `deepseek-v4-pro`. Los niveles medio y bajo comparten `deepseek-flash`. |
| `sail account create kimi` | `https://api.kimi.com/coding/` | Usa una clave del Kimi Coding Plan. Los tres niveles usan `k3.1-pro[1m]`. |

MiniMax requiere `--region international` o `--region china`. GLM, DeepSeek y Kimi rechazan `--region`.

## Consultar la cuota y reservar una parte para ti

Abre la cuenta en **Cuentas**. Consulta **Cuota**, **Reinicio** y **Lectura** juntos. Una lectura de una suscripción puede mostrar una ventana de cinco horas, una ventana semanal o una asignación semanal para un modelo concreto. Codex informa de su cuota semanal estándar. Consultar la cuota no consume tokens del modelo. Si falla una nueva lectura, puede aparecer una lectura correcta de hasta una hora de antigüedad, marcada como antigua. Si falta la lectura, se indica el motivo y la cuenta puede seguir siendo apta para trabajar.

- **Habilitada** controla las nuevas asignaciones a esta cuenta en todos tus proyectos. Si se desactiva, el trabajo que ya está en curso puede terminar.
- **Umbral de reserva** reserva un porcentaje para tu propio uso. Fíjalo entre 0 % y 100 % en pasos de 5. Si en una ventana de más de un día queda ese porcentaje o menos, los trabajadores y el **Líder** dejan de usar la cuenta. Las ventanas cortas usan toda su asignación.
- Para una cuenta medida por gasto, fija **Límite mensual** en el máximo que quieras que esa máquina use durante un mes natural. Esto se aplica, por ejemplo, a DeepSeek. GLM proporciona su propia lectura de cuota. Cuando se alcanza el límite, el trabajo nuevo espera hasta la medianoche UTC del primer día del mes siguiente, salvo que aumentes el límite. Un paso en curso puede terminar por encima del límite. Si registras la misma cuenta en varias máquinas, cada una mide su propio gasto. Si aparece **Coste no disponible**, ves el recuento de tokens y el límite no se puede aplicar.
- **Créditos de reinicio** aparecen cuando Claude o Codex informa de ellos. Abre un crédito, comprueba qué restablece y cuándo caduca, elige **Canjear** y confirma. **Canjear reinicio** en la lista de cuentas usa el crédito apto que caduca primero. La máquina que tiene la cuenta realiza el restablecimiento. Comprueba el resultado antes de usar otro crédito.

## Roles del proyecto

**Detalles** → **Personalizar proyecto** → **Roles del proyecto**

Los mensajes normales llegan al **Líder**. Pulsa ese botón junto al campo de texto para elegir otra cuenta o ventana registrada. Puedes conversar sin asignar responsabilidades.

[Escribir y revisar](roles-and-rules.md)

## Ajustar el ritmo del trabajo nuevo

**Yo** → **Modo de Ritmo**

**Según Cuota** — Espera cuando una cuenta alcanza su línea de ritmo.

Elige **Sin Límite** para que todos tus proyectos tomen tareas nuevas sin esperar por ese límite de ritmo. Las reservas de las cuentas y las ventanas agotadas se siguen aplicando. Si una cuenta está seleccionada para el **Líder** de alguno de tus proyectos y queda menos del 10 % en una ventana aplicable a toda la cuenta, los trabajadores la dejan para el chat. Puedes volver a **Según Cuota** en la misma página.

## Si algo falla

- Si el archivo de plantilla ya existe, el comando se niega a sobrescribirlo y muestra su ruta. Edita ese archivo y registra su directorio.
- Si el comando rechaza un directorio, comprueba la ruta que muestra. El directorio debe pertenecer a tu usuario y tener el modo `0700` para que solo tú puedas acceder a él. Cuando el propietario y los permisos sean correctos, ejecuta de nuevo el comando de plantilla.
- `sail uninstall` elimina `~/.sailorbridge/`, incluidos estos archivos de configuración, así que guarda también una copia de tu clave en otro lugar.
- Si falla el registro, sigue el comando de inicio de sesión que muestra el terminal para el directorio que indicaste. El directorio debe identificar un único motor. Usa `sail account list` para comprobar el nombre. Para quitar un registro o ignorar un inicio de sesión predeterminado, ejecuta `sail account remove <name>`. Las credenciales locales se conservan. Para volver a reconocer un inicio de sesión predeterminado, ejecuta `sail account restore claude` o `sail account restore codex`, o abre **Inicios de sesión ignorados** en la máquina y elige **Restaurar**.
- Si aparece **Sesión caducada**, vuelve a iniciar sesión en la máquina indicada. Si aparece **Renovar sesión**, la máquina intenta renovar la sesión. Si aparece **Red no disponible**, comprueba la conexión de esa máquina. Si el proveedor limita las solicitudes o no está disponible, se reintenta tras una pausa. Si la cuenta muestra **Modelos Aún No Leídos** en el selector de modelos, espera una lectura o elige una cuenta con un modelo detectado.
- Abre **Lista de tareas** y lee **Por qué no está en curso**. Una espera por ritmo indica un tiempo estimado. Puedes esperar o confirmar **Cambiar a Sin Límite** para todos tus proyectos. Una tarea que ha agotado la cuota de sus cuentas utilizables espera en la misma máquina y vuelve a comprobarla a la hora indicada. Iniciar sesión o recuperar cuota hace que se reanude automáticamente.
