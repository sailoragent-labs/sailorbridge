[English](../troubleshooting.md) · [简体中文](../zh-CN/troubleshooting.md) · [日本語](../ja/troubleshooting.md) · [한국어](../ko/troubleshooting.md) · [Deutsch](troubleshooting.md) · [Français](../fr/troubleshooting.md) · [Español](../es/troubleshooting.md) · [Português (BR)](../pt-BR/troubleshooting.md) · [Bahasa Indonesia](../id/troubleshooting.md) · [हिन्दी](../hi/troubleshooting.md)

[← SailorBridge](README.md)

# Fehlerbehebung

Code abgelaufen? Nutze `sail login`. Prüfe bei Verbindungsproblemen am Rechner `sail host status`.

Prüfe Rechner und Ordner in der Antwort im selben Chat. Die erste Antwort bestätigt die Verbindung zum tmux-Fenster. Sieh bei einer Verzögerung unter **Live-Terminal** nach, ob eine Freigabe fehlt. Erlaube nur Aktionen, die du verstehst.

Fenster geschlossen? Öffne im Projektordner wieder eine gleichnamige tmux-Sitzung und starte das Programm. Versuche **Live-Terminal** → **Neu verbinden**. Prüfe bei mehreren Teilfenstern den Pfad. Der Name allein stellt den Verlauf im Programm nicht wieder her.

Assistent fehlt? Melde dich auf dem Rechner an und prüfe `sail account list`. Starte OpenCode in tmux und aktualisiere die Fensterliste.

**Chats** → **Limits**

Prüfe Konto, Rechner, kurzfristiges und wöchentliches Kontingent sowie Messzeit und nächste Zurücksetzung. Auch ein aktiviertes Konto kann sein Limit erreicht haben.

[Zur ersten Antwort](AGENTS.md) · [Rechner](machines.md) · [Kontingent und Konten](engine-accounts-and-pacing.md)

## Wieder Zugang zu deinem Konto bekommen

| Anzeige | Vorgehen |
| --- | --- |
| Deine Kapitän-ID ist vergeben oder die Registrierung ist für heute voll | Versuche es mit einer anderen verfügbaren ID. Ist das Tageslimit für kostenlose Registrierungen erreicht, versuche es morgen. Verwende für eine bezahlte ID den ursprünglichen **Einlöse-Link**, um die Registrierung abzuschließen. |
| **Bestätige, dass du es bist** nach der Passworteingabe | Nutze deine Authenticator-App, führe `sail confirm` auf einem gekoppelten Rechner aus und gib den Code ein oder bestätige die angezeigte Zahl in einem bekannten Browser, falls angeboten. Verwende die neueste Anmeldeanfrage. Läuft sie ab, melde dich erneut an. |
| Zu viele Anmeldefehler oder erneut verwendeter Authenticator-Code | Nach 5 Fehlern in 15 Minuten dauert die Standardsperre 15 Minuten. Warte die angezeigte Zeit ab. Wurde der Authenticator-Code bereits verwendet, warte auf den nächsten. |
| Du hast dein Passwort vergessen oder der Wiederherstellungscode ist abgelaufen | Führe `sail recover` im Terminal eines gekoppelten Rechners aus. Wähle **Passwort vergessen?** und gib die Kapitän-ID und den 8-stelligen Code aus der Ausgabe ein. Der Code gilt 10 Minuten und funktioniert einmal. Ein neuer Code vom selben Rechner ersetzt den alten. Wenn die Zugangsdaten des Rechners abgelehnt werden, versuche es mit einem anderen gekoppelten Rechner. Ohne einen verwendbaren gekoppelten Rechner musst du eine neue ID registrieren. |
| **Kontowiederherstellung wartet auf Wirksamkeit** | Bei einem vor weniger als 72 Stunden gekoppelten Rechner musst du 72 Stunden warten. Das gilt auch nach einer Reparatur, die seine Zugangsdaten ersetzt hat. Bei einer älteren Kopplung und seit mindestens 72 Stunden aktiver Bestätigung in zwei Schritten brauchst du den Authenticator-Code zur sofortigen Wiederherstellung. Ohne diesen Code stelle den Antrag mit 72 Stunden Wartezeit. Warte bis zum angezeigten Zeitpunkt. Wenn der Antrag nicht von dir stammt, wähle **Diese Wiederherstellung abbrechen** auf einem angemeldeten Gerät. |

## Rechner

- Läuft der Pairing-Code ab, hole mit `sail login` einen neuen. Gib ihn unter **Neuen Rechner koppeln** ein, wähle **Koppeln** und prüfe den angezeigten Rechnernamen und die Details. Lies und bestätige beim ersten Koppeln den Hinweis, wähle dann **Rechner genehmigen** und warte, bis der Rechner verbunden ist.
- Hat sich der Rechner nach 10 Minuten noch nicht verbunden, führe `sail host status` aus. Der Befehl zeigt Dienststatus und Logpfad. Führe an derselben Adresse `sail login` aus, um den Dienst wiederherzustellen. Wenn `origin_mismatch` erscheint und du die Adresse wechseln willst, entfernt `sail uninstall` die lokalen SailorBridge-Daten einschließlich Arbeitskopien der Aufträge. Führe dann den Installationsbefehl von **Rechner** in der gewünschten App aus und kopple neu.
- Scheitert ein Update, öffne den Rechner unter **Rechner** und folge dem angezeigten Grund und Reparaturbefehl. Bei einem Downloadfehler versuche es später mit `sail upgrade` erneut. Bei einem Schreibfehler prüfe den Speicherplatz und verwende das Konto, das `sail` installiert hat.

## Eine Antwort im Chat bekommen

- Ist der Rechner des **Leiter** offline, speichert der Projektchat deine Nachricht und liefert sie bei Wiederverbindung aus. Hat das Projekt keinen verwendbaren Rechner, füge einen hinzu und sende die Nachricht erneut.
- Braucht der Motor eine Anmeldung, melde dich auf dem genannten Rechner an. Ist das Kontingent aller für den **Leiter** verwendbaren Konten erschöpft, sende die Nachricht nach dem angezeigten Rücksetzzeitpunkt erneut. Wird ein Modell abgelehnt, befolge die Update-Anweisung des Motors und versuche es erneut oder wähle ein verfügbares Konto und Modell. [Motorkonten und Tempo](engine-accounts-and-pacing.md)
- Wenn deine Nachricht statt an den **Leiter** an eine Frage ging, beantworte die offene Frage oder wähle **Stoppen** auf ihrer Karte. Sende dann die Nachricht. Wurde eine Bestätigungskarte ersetzt oder bereits beantwortet, prüfe vor dem Handeln die neueste Karte oder den Auftrag.
- Wird eine Datei abgelehnt, sende im Projektchat höchstens 4 Anhänge pro Nachricht mit jeweils bis zu 5 MiB. Unterstützt werden PNG, JPEG, WebP, PDF, Klartext und Markdown. Wähle einen nicht verfügbaren Anhang erneut aus. Ein nicht gesendeter Upload verfällt nach 24 Stunden. Warte beim Kontolimit von 1 GiB, bis gesendete Dateien nach 30 Tagen verfallen und Platz frei wird. Teile zu große Nachrichten in Nachrichten mit höchstens 64 KiB auf.
- Behebe in einer Agent-Sitzung zuerst ein Anmelde- oder Kontingentproblem des Kontos und wähle dann **Fortsetzen**. Erreicht eine Sitzung zwischen Projekten das Rundenlimit, kann der Empfänger um 10 oder 20 Runden verlängern oder **Unbegrenzte Runden** wählen. Wer die Sitzung gestartet hat, wartet auf den Empfänger. [Chat](chat.md)

## Herausfinden, warum ein Auftrag wartet

Öffne den Auftrag in der **Auftragsliste**. Lies **Warum er nicht läuft**, bevor du entscheidest, ob du etwas neu startest.

| Was den Auftrag aufhält | Vorgehen |
| --- | --- |
| Die Auftragsverteilung oder dieser Auftrag ist pausiert | Verwende **Verteilung fortsetzen** für das Projekt oder **Fortsetzen** für den einzelnen Auftrag. |
| Die Rechner sind beschäftigt, das Projekt hat sein Auftragslimit erreicht oder dein Tarif sein Agent-Limit | Die Arbeit startet, sobald ein Platz frei wird. Prüfe **Gleichzeitige Aufträge** für das Projekt oder **Parallel-Limit** unter **Abonnement** für dein Konto. |
| Schreiben & Prüfen | Für eine unabhängige Prüfung öffne **Schreiben & Prüfen** im Chat. Wähle getrennt aus, wer schreibt und wer prüfen darf, etwa ein anderes Fenster oder eine andere Modellfamilie. Speichere auf Nachfrage. Die Rollen gelten projektweit, auch auf anderen Rechnern. |
| Der Rechner hat die Tempogrenze erreicht oder das Kontingent ausgeschöpft | Warte die geschätzte Zeit ab. Bei Wartezeit wegen des Tempos ändert **Auf unbegrenzt wechseln** das Tempo für alle deine Projekte nach Bestätigung. Bei ausgeschöpftem Kontingent prüft der Auftrag erneut und läuft auf demselben Rechner weiter, sobald wieder Kontingent verfügbar ist. |
| Der Auftrag braucht eine Antwort oder einen vorausgesetzten Auftrag | Wähle **Antworten**, wenn die Frage für dich bestimmt ist. Nach 5 Minuten Wartezeit gibt der Auftrag seinen Platz frei. Nach deiner Antwort läuft er weiter, sobald sein ursprünglicher Rechner frei ist. Bei einer Voraussetzung öffne die angezeigte Auftragsnummer und prüfe das Ergebnis. |
| Ein Rechner hat den Auftrag abgelehnt oder meldet sich nicht mehr | Lies den Grund unter dem Auftrag. Ein anderer geeigneter Rechner kann einen abgelehnten Auftrag übernehmen. Haben alle Kandidaten abgelehnt, öffne **Notiz der Maschine**, um ihre Gründe zu sehen. Hat der ausführende Rechner die Verbindung verloren, kann er fortfahren, wenn er zuerst zurückkehrt. Nach 30 Minuten ohne Verlängerung kann ein anderer Rechner von vorn beginnen. |
| **Unvollständig** oder **Fehler** | Öffne **Lieferbericht** für den letzten Schritt, den Grund und die erhaltene Arbeit. Behebe das gemeldete Problem. Nutze **Fortsetzen**, falls angeboten, um denselben Auftrag mit der erhaltenen Arbeit fortzusetzen, oder **Erneut ausführen**, um neu zu beginnen. Ist ein Push gescheitert, nennt der Bericht Branch, Commit und Push-Befehl für die lokal erhaltene Arbeit. |

## Einen Befehl, Zeitplan oder Gedächtniseintrag korrigieren

`/` zeigt aktivierte Kurzbefehle wie `/agent` und `/write-review`. Wähle **Alle Befehle** oder tippe den Namen weiter.

[Befehle](commands.md) · [Projektgedächtnis](team-memory.md) · [Abläufe und geplante Ereignisse](flows-and-scheduled-events.md)

- Wird ein geplantes Ereignis abgelehnt, wähle eine künftige Zeit für ein einmaliges Ereignis oder ein Intervall von 5–720 Minuten für eine Wiederholung. Ein Projekt kann bis zu 20 Ereignisse haben. Lösche ein nicht benötigtes Ereignis, um Platz zu schaffen. Ein beendetes einmaliges Ereignis musst du für eine Wiederholung neu erstellen. Verweist ein Ereignis auf einen deaktivierten Ablauf oder eine fehlende Nummer, korrigiere die Nachricht für die nächste Ausführung. [Abläufe und geplante Ereignisse](flows-and-scheduled-events.md)
- Wird eine Änderung am Gedächtnis abgelehnt, öffne **Projektgedächtnis**. Dort kannst du einen gesperrten Eintrag ändern. Hat ihn zuvor jemand anderes geändert, lies vor dem Speichern den aktuellen Inhalt. Ist der Platz für angeheftete Einträge voll, löse oder kürze einen Eintrag, bevor du einen weiteren anheftest. [Projekt-Gedächtnis](team-memory.md)

## Eine noch nicht abgeschlossene Zahlung prüfen

Wenn die Zahlung aussteht, kehre zum ursprünglichen Kauf zurück und prüfe seinen Status, bevor du erneut zahlst. Bei **Zahlung fehlgeschlagen** für ein Abonnement öffnet **Zahlungsmethode Ändern und Rückstand Zahlen** den Bezahlvorgang für den offenen Betrag. [Tarife und Abrechnung](plans-and-billing.md)

## Hilfe

Meldungen sind öffentlich. Lass Zugangsdaten, Kopplungscodes, Zahlungsdaten und privaten Code weg. Nutze bei Fragen zu Konto oder Zahlungen den privaten Kontakt.

[Fehlerbericht auf Englisch](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report.yml) · [Fehlerbericht auf vereinfachtem Chinesisch](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report_zh.yml) · [Vorschlag in einer beliebigen Sprache](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=suggestion.yml)

[Sicherheitsproblem vertraulich melden](../../SECURITY.md) · [Vertrauliche Hilfe bei Konto- und Zahlungsfragen](https://www.sailorbridge.com/contact)
