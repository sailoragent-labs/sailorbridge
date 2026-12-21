[← SailorBridge](README.md)

# Proyectos

¿El enlace de inicio de sesión falla solo en Linux? Pregunta a Codex en el Mac qué cambió y pide a Claude Code en el servidor que compruebe ese caso en el mismo chat del proyecto. Los equipos no necesitan conectarse entre sí por SSH.

Abre un proyecto existente desde **Chats**. Para crear otro, pulsa **+** en la parte superior de la lista.

[Primera respuesta](AGENTS.md)

Pulsa **Iniciar un proyecto**. Si ya usas OpenCode u otra herramienta de línea de comandos en tmux, elige su ventana para conservar la herramienta y la carpeta.

Para conectarte directamente, elige **Empezar con una carpeta** con una cuenta de Claude Code, Codex o Antigravity CLI (AGY) que ya tenga la sesión iniciada en ese equipo. Elige una carpeta reciente o introduce la ruta completa que muestra `pwd` en esa carpeta.

## Otro equipo

En cada equipo que añadas, selecciona la carpeta local del proyecto. Un mismo repositorio puede tener direcciones Git distintas en cada equipo. Las credenciales se quedan en cada máquina.

En el mismo chat abre **Detalles** → **Añadir un equipo a este proyecto**. Selecciona o vincula el segundo equipo, elige su ventana activa, comprueba la carpeta y confirma. Si usas **Añadir solo el equipo**, revisa la ruta local.

La nueva ventana empieza en modo manual. Usa `@` para elegirla. Prepara los archivos y el acceso a Git en cada equipo. Compartir el chat no clona repositorios ni sincroniza archivos o versiones.

Pide a cada asistente que indique el equipo, la carpeta, la rama y el commit. Comprueba que ambas copias incluyen el cambio antes de comparar resultados. Mantén ambos equipos conectados, sin suspenderlos y con `sail` en ejecución.

[Máquinas](machines.md)

## Destino

**Detalles** → **Personalizar proyecto** → **Destino**

En proyectos nuevos se preselecciona **Rama**. Revisa y fusiona la rama de cada tarea. **Autofusión** intenta actualizar la rama principal remota. Consulta la rama real o el commit local en el informe.

El cambio se aplica a la siguiente tarea que acepte el equipo. Si falla el envío a Git, el trabajo queda en ese equipo. Lee el informe antes de reintentarlo.

**Tareas** → **Informe de entrega**

[Tareas](jobs.md) · [Escribir y revisar](roles-and-rules.md) · [Chats · tmux](chat.md)

## Reparto

**Detalles** → **Personalizar proyecto** → **Roles del proyecto**

- En **Roles del proyecto**, **Reparto** controla el trabajo nuevo. Elige **En pausa** para retener las tareas en cola mientras las que están en curso continúan. Elige **Normal** para que las máquinas vuelvan a tomar tareas de la cola.

**Personalizar ajustes de tareas**

- **Trabajos simultáneos** tiene como valor predeterminado **Sin límite**, por lo que se aplica el límite de concurrencia de tu cuenta. Elige **Fijar un número** para limitar las tareas en curso de este proyecto. Una reducción se aplica a medida que terminan las tareas en curso.
