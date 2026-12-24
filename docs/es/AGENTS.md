# Recibe la primera respuesta en el móvil

Antes de salir, comprueba que los mensajes del móvil llegan al proyecto correcto. Basta con un equipo. Puedes chatear sin configurar roles ni flujos.

[SailorBridge](README.md) · [Instalar en el móvil](install-the-app.md) · [Si algo falla](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Conectar una máquina

1. Usa un Mac o equipo Linux que controles y que tenga Git. Al [registrarte](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide), elige un ID de capitán numérico gratuito y disponible. Antes de salir, inicia sesión también en el móvil con ese ID.
2. Abre la [página de vinculación](https://app.sailorbridge.com/hosts/pairing) en el ordenador. Copia el comando de instalación y ejecútalo en su terminal. Introduce en la página los ocho caracteres que aparecen y pulsa **Vincular**.
3. Comprueba el nombre y el sistema. Lee el aviso. Los asistentes pueden modificar archivos con los permisos del usuario que ejecuta `sail`. Si todo coincide y estás de acuerdo, pulsa **Aprobar máquina**. Espera a que se conecte el cliente y comprueba el estado **En línea** en **Máquinas**.

Mantén el equipo conectado, sin suspenderlo y con `sail` en ejecución.

## Iniciar un proyecto

Pulsa **Iniciar un proyecto** y elige una de estas opciones para ese equipo.

- Elige una ventana tmux con Codex, Claude Code, Antigravity CLI, OpenCode o GitHub Copilot CLI en el panel activo. SailorBridge conserva la sesión sin elegir modelo ni consultar la cuota. Para una sesión nueva, ejecuta `tmux new -s shop` en la carpeta del proyecto, inicia dentro una herramienta como OpenCode y actualiza la lista.
  Comprueba el panel activo y su carpeta. Deja tmux y el asistente en ejecución.
- Para conectarte directamente, elige **Empezar con una carpeta** con una cuenta de Claude Code, Codex o Antigravity CLI (AGY) que ya tenga la sesión iniciada en ese equipo. Elige una carpeta reciente o introduce la ruta completa que muestra `pwd` en esa carpeta.

## Primera respuesta

Comprueba el nombre del proyecto y pulsa **Empezar a chatear**. En el móvil, abre el proyecto en **Chats** y envía un mensaje normal.

> ¿En qué equipo y carpeta estás? Por favor, no cambies nada.

Compara el nombre de la respuesta con el de **Máquinas** y la ruta con la salida de `pwd` en la carpeta deseada. Si algo no coincide, revisa el destinatario y la carpeta antes de encargar trabajo.

Si elegiste una ventana de tmux, la primera respuesta confirma la conexión. Si tarda, mira en **En vivo** si falta algún permiso. Aprueba solo acciones que entiendas.

## Si algo falla

¿Caducó el código? Ejecuta `sail login`. Si el equipo está desconectado, compruébalo allí con `sail host status`.

[Máquinas](machines.md) · [Chats · tmux](chat.md) · [Solución de problemas](troubleshooting.md)
