[English](../machines.md) · [简体中文](../zh-CN/machines.md) · [日本語](../ja/machines.md) · [한국어](../ko/machines.md) · [Deutsch](machines.md) · [Français](../fr/machines.md) · [Español](../es/machines.md) · [Português (BR)](../pt-BR/machines.md) · [Bahasa Indonesia](../id/machines.md) · [हिन्दी](../hi/machines.md)

[← SailorBridge](README.md)

# Rechner

Du willst los? Öffne auf dem Handy **Rechner** und prüfe, ob beim Rechner mit deinem Assistenten **Online** steht.

[Zur ersten Antwort](AGENTS.md)

Lass den Rechner wach und online und den Client `sail` laufen.

## Einen Rechner installieren und koppeln

Git · `git --version`

1. Nimm einen eigenen Mac oder Linux-Rechner mit Git. Wähle bei der [Registrierung](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-machine-guide) eine verfügbare kostenlose numerische Kapitän-ID. Melde dich vor dem Losgehen auch am Handy damit an.
2. Öffne am Rechner die [Kopplungsseite](https://app.sailorbridge.com/hosts/pairing). Kopiere den Installationsbefehl ins Terminal und führe ihn aus. Gib die acht Zeichen auf der Seite ein und wähle **Koppeln**.
3. Prüfe Name und Betriebssystem. Lies den Hinweis. Assistenten können mit den Rechten des Benutzers von `sail` Dateien ändern. Wenn alles stimmt und du einverstanden bist, wähle **Rechner genehmigen**. Warte, bis sich der Client meldet. Prüfe unter **Rechner** den Status **Online**.

[Leitfaden zur Isolation](https://www.sailorbridge.com/isolation.html)

## Die Verbindung prüfen oder weitere Rechner koppeln

Öffne einen Rechner unter **Rechner**. Dort siehst du seinen Namen, seine Plattform, **Zuletzt online**, **Gekoppelt am** und **Client-Version**. Ändere bei Bedarf den Namen, um Rechner besser zu unterscheiden. Führe auf dem Rechner `sail host status` aus, um Kopplung, Verbindung und Dienststatus zu prüfen und das lokale Log zu finden.

[Zweiter Rechner](teams.md)

## Eine Installation aktualisieren oder reparieren

Automatische Updates sind standardmäßig aktiv. Nach der Prüfung eines Updates startet der Dienst neu und nimmt lokale Arbeit wieder auf. Abgeschlossene Schritte bleiben erhalten. Ein unterbrochener lokaler Schritt kann erneut laufen. Für ein manuelles Update führe `sail upgrade` auf dem Rechner aus. Die Ausgabe zeigt, ob ein Update installiert wurde, die Version bereits aktuell war oder ein Fehler aufgetreten ist. Prüfe die installierte Version mit `sail --version`.

Wenn der Dienst wiederhergestellt werden muss, führe `sail login` aus. An derselben Adresse installiert der Befehl den Dienst erneut und startet ihn mit den vorhandenen Zugangsdaten neu. Werden sie abgelehnt und ist der Rechner noch registriert, startet eine erneute Kopplung zur Reparatur. Im Browser erscheint **Vorhandenen Rechner erneut koppeln** mit dem Rechner, der ersetzt wird. Prüfe die Angaben und genehmige den neuen Code. Der Rechner behält seine Projekte. Für die Passwortwiederherstellung gilt der Erhalt der neuen Zugangsdaten als neues Kopplungsdatum.

## Einen Rechner ausmustern oder die Installation entfernen

Um einen Rechner für dein gesamtes Konto auszumustern, öffne sein Zeilenmenü unter **Rechner**, wähle **Löschen** und bestätige. Seine Zugangsdaten werden widerrufen. Er verlässt seine Projekte und stellt die Arbeit ein, sobald ihn die Mitteilung erreicht. Ist er verbunden, geschieht das sofort, sonst bei der nächsten Verbindung. Lokale Arbeitskopien bleiben erhalten. Um ihn wieder zu verwenden, führe dort `sail login` aus, genehmige die neue Kopplung und füge ihn den Projekten hinzu, die ihn brauchen.

Um SailorBridge vom Computer zu entfernen, sichere zuerst benötigte Arbeit aus seinen SailorBridge-Arbeitskopien. Führe dort `sail uninstall` aus. Der Befehl stoppt den Dienst und entfernt `sail`, die Dienstdefinition, den Shell-Pfadeintrag des Installers und das gesamte Verzeichnis `~/.sailorbridge/`. Dazu gehören Zugangsdaten, Kontoregistrierungen, Logs, lokale Chatverläufe, Arbeitskopien und die Sicherungskopie von `sail`. Deine Projektverzeichnisse und die Anmeldeverzeichnisse der Motoren bleiben erhalten. Zur Neuinstallation verwende den Befehl unter **Neuen Rechner koppeln**.

## Wenn es nicht funktioniert

- Läuft der Code ab, fordere mit `sail login` einen neuen an. Wird ein anderer Rechner angezeigt, prüfe den Pairing-Code im Terminal auf dem vorgesehenen Rechner und gib ihn erneut ein. Nach der Genehmigung kannst du **Kopplung abbrechen** wählen, solange der Rechner seine Zugangsdaten noch nicht abgeholt hat. War die Genehmigung erfolgreich, aber der Rechner hat sich nach 10 Minuten noch nicht verbunden, führe `sail host status` und dann `sail login` aus, um die Verbindung wiederherzustellen.
- Geht ein Rechner unerwartet offline, prüfe sein Netzwerk und den Dienst mit `sail host status`. Standardmäßig gilt ein Rechner nach 90 Sekunden als offline. Die Benachrichtigung erscheint erst nach 10 Minuten ohne Verbindung und verschwindet, sobald er wieder online ist.
- Scheitert ein Update, öffne den Rechner, lies den Grund und führe den angezeigten Reparaturbefehl als der Benutzer aus, der `sail` installiert hat. Lässt sich die lokale Sicherung nicht verwenden, nutze den Installationsbefehl von der Kopplungsseite.
- Meldet der Rechner eine geänderte Serveridentität, lehnt er die Verbindung ab. Prüfe den gespeicherten Fingerabdruck auf dem Rechner mit `sail host status --trust`. Wenn du die Änderung erwartet hast, führe `sail login` aus, prüfe den neuen Fingerabdruck im Terminal und genehmige eine neue Kopplung.
- Meldet `sail login` den Fehler `origin_mismatch`, nutze vor dem Adresswechsel das oben beschriebene Verfahren zur Deinstallation. Kopiere dann den Installationsbefehl von der Seite **Rechner** der gewünschten App. Auch bei unlesbaren lokalen Kopplungsdaten musst du deinstallieren und neu koppeln.
- Meldet `sail uninstall`, dass der Dienst die Ausmusterung nicht bestätigen konnte, sind die lokalen Dateien bereits entfernt. Öffne **Rechner** und mustere den Eintrag dort aus.
