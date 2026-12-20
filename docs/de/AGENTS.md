# Die erste Antwort auf dem Handy

[SailorBridge](README.md) · [Auf dem Handy installieren](install-the-app.md) · [Wenn es hakt](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](AGENTS.md) · [Français](../fr/AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Maschine verbinden

1. Nimm einen eigenen Mac oder Linux-Rechner mit Git. Wähle bei der [Registrierung](https://app.sailorbridge.com/register) eine verfügbare kostenlose numerische Kapitän-ID. Melde dich vor dem Losgehen auch am Handy damit an.
2. Öffne am Rechner die [Kopplungsseite](https://app.sailorbridge.com/hosts/pairing). Kopiere den Installationsbefehl ins Terminal und führe ihn aus. Gib die acht Zeichen auf der Seite ein und wähle **Koppeln**.
3. Prüfe Name und Betriebssystem. Lies den Hinweis. Assistenten können mit den Rechten des Benutzers von `sail` Dateien ändern. Wenn alles stimmt und du einverstanden bist, wähle **Rechner genehmigen**. Warte, bis sich der Client meldet. Prüfe unter **Rechner** den Status **Online**.

Lass den Rechner wach und online und den Client `sail` laufen.

## Projekt starten

Wähle **Projekt starten** und auf diesem Rechner eine der beiden Möglichkeiten.

- Du nutzt schon tmux? Wähle das Fenster deines Assistenten und prüfe den Ordner. Für eine neue Sitzung führe im Projektordner `tmux new -s shop` aus, starte darin etwa OpenCode und aktualisiere die Liste.
- Für den direkten Zugriff wähle **Mit einem Ordner starten** beim angemeldeten Konto für Claude Code, Codex oder Antigravity CLI (AGY) auf diesem Rechner. Wähle einen zuletzt verwendeten Ordner oder gib den vollständigen Pfad ein, den `pwd` dort ausgibt.

## Zur ersten Antwort

Prüfe den Projektnamen und tippe auf **Chat starten**. Öffne am Handy unter **Chats** das Projekt und sende eine normale Nachricht.

> Auf welchem Rechner und in welchem Projektordner arbeitest du? Bitte ändere nichts.

Prüfe Rechner und Ordner in der Antwort im selben Chat. Die erste Antwort bestätigt die Verbindung zum tmux-Fenster. Sieh bei einer Verzögerung unter **Live-Terminal** nach, ob eine Freigabe fehlt. Erlaube nur Aktionen, die du verstehst.

## Wenn es hakt

Code abgelaufen? Nutze `sail login`. Prüfe bei Verbindungsproblemen am Rechner `sail host status`.

[Rechner](machines.md) · [Chats · tmux](chat.md) · [Fehlerbehebung](troubleshooting.md)
