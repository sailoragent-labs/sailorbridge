# Recibe la primera respuesta en el móvil

[SailorBridge](README.md) · [Instalar en el móvil](install-the-app.md) · [Si algo falla](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Conectar una máquina

1. Usa un Mac o equipo Linux que controles y que tenga Git. Al [registrarte](https://app.sailorbridge.com/register), elige un ID de capitán numérico gratuito y disponible. Antes de salir, inicia sesión también en el móvil con ese ID.
2. Abre la [página de vinculación](https://app.sailorbridge.com/hosts/pairing) en el ordenador. Copia el comando de instalación y ejecútalo en su terminal. Introduce en la página los ocho caracteres que aparecen y pulsa **Vincular**.
3. Comprueba el nombre y el sistema. Lee el aviso. Los asistentes pueden modificar archivos con los permisos del usuario que ejecuta `sail`. Si todo coincide y estás de acuerdo, pulsa **Aprobar máquina**. Espera a que se conecte el cliente y comprueba el estado **En línea** en **Máquinas**.

Mantén el equipo conectado, sin suspenderlo y con `sail` en ejecución.

## Iniciar un proyecto

Pulsa **Iniciar un proyecto** y elige una de estas opciones para ese equipo.

- ¿Ya usas tmux? Elige la ventana donde se ejecuta tu asistente y verifica la carpeta. Para una sesión nueva, ejecuta `tmux new -s shop` en la carpeta del proyecto, inicia dentro una herramienta como OpenCode y actualiza la lista.
- Para conectarte directamente, elige **Empezar con una carpeta** con una cuenta de Claude Code, Codex o Antigravity CLI (AGY) que ya tenga la sesión iniciada en ese equipo. Elige una carpeta reciente o introduce la ruta completa que muestra `pwd` en esa carpeta.

## Primera respuesta

Comprueba el nombre del proyecto y pulsa **Empezar a chatear**. En el móvil, abre el proyecto en **Chats** y envía un mensaje normal.

> ¿En qué equipo y carpeta del proyecto estás trabajando? No cambies archivos.

Comprueba el equipo y la carpeta en la respuesta del mismo chat. La primera respuesta confirma la conexión con tmux. Si tarda, mira en **En vivo** si falta algún permiso. Aprueba solo acciones que entiendas.

## Si algo falla

¿Caducó el código? Ejecuta `sail login`. Si el equipo está desconectado, compruébalo allí con `sail host status`.

[Máquinas](machines.md) · [Chats · tmux](chat.md) · [Solución de problemas](troubleshooting.md)
