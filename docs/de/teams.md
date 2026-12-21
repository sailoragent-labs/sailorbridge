[← SailorBridge](README.md)

# Projekte

Funktioniert der Anmeldelink nur unter Linux nicht? Frag Codex auf dem Mac, was sich geändert hat. Bitte im selben Projektchat Claude Code auf dem Server, den Fall zu prüfen. Die Rechner brauchen keine SSH-Verbindung zueinander.

Öffne bestehende Projekte direkt in **Chats**. Für ein neues Projekt tippe oben in der Chatliste auf **+**.

[Zur ersten Antwort](AGENTS.md)

Wähle **Projekt starten**. Läuft OpenCode oder ein anderes Kommandozeilenprogramm in tmux, wähle das Fenster. So verwendest du das gleiche Werkzeug im selben Ordner.

Für den direkten Zugriff wähle **Mit einem Ordner starten** beim angemeldeten Konto für Claude Code, Codex oder Antigravity CLI (AGY) auf diesem Rechner. Wähle einen zuletzt verwendeten Ordner oder gib den vollständigen Pfad ein, den `pwd` dort ausgibt.

## Zweiter Rechner

Wähle auf jedem neuen Rechner den lokalen Projektordner. Die Git-Adresse desselben Repositorys kann je nach Rechner abweichen. Zugangsdaten bleiben auf dem jeweiligen Rechner.

Öffne im selben Chat **Details** → **Computer zu diesem Projekt hinzufügen**. Wähle oder kopple den zweiten Rechner. Wähle das laufende Fenster, prüfe den Ordner und bestätige. Bei **Nur Computer hinzufügen** prüfst du den lokalen Pfad.

Das neue Fenster nutzt du zunächst manuell mit `@`. Richte Dateien und Git-Zugriff auf jedem Rechner selbst ein. Ein gemeinsamer Chat klont kein Repository und gleicht weder Dateien noch Versionsstände ab.

Frag beide Assistenten nach Rechner, Ordner, Branch und Commit. Prüfe vor dem Vergleich, ob beide Kopien die Änderung enthalten. Halte beide Rechner wach und online und lass `sail` auf beiden laufen.

[Rechner](machines.md)

## Ziel

**Details** → **Projekt anpassen** → **Ziel**

Bei neuen Projekten ist **Branch** vorausgewählt. Prüfe den eigenen Branch des Auftrags und führe ihn zusammen. **Auto-Merge** versucht, den Hauptbranch im Remote-Repository zu aktualisieren. Im Bericht steht der tatsächliche Branch oder lokale Commit.

Die Änderung gilt ab dem nächsten übernommenen Auftrag. Scheitert der Push, bleibt die Arbeit auf diesem Rechner. Lies vor einem neuen Versuch den Bericht.

**Aufgaben** → **Lieferbericht**

[Aufträge](jobs.md) · [Schreiben & Prüfen](roles-and-rules.md) · [Chats · tmux](chat.md)

## Verteilung

**Details** → **Projekt anpassen** → **Projektrollen**

- Unter **Projektrollen** steuert **Verteilung** die Übernahme neuer Arbeit. Wähle **Pausiert**, um wartende Aufträge zurückzuhalten, während laufende weiterarbeiten. Wähle **Normal**, damit Rechner wieder wartende Aufträge übernehmen.

**Aufgabeneinstellungen anpassen**

- **Gleichzeitige Aufträge** steht standardmäßig auf **Unbegrenzt**, sodass das Limit deines Kontos gilt. Wähle **Anzahl festlegen**, um die Zahl laufender Aufträge für dieses Projekt zu begrenzen. Eine Senkung wird wirksam, sobald laufende Aufträge enden.
