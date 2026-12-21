[← SailorBridge](README.md)

# Befehle

Warum wartet ein Auftrag noch? Frag im Projektchat mit `/job` und seiner Nummer nach. `/` zeigt aktivierte Kurzbefehle wie `/agent` und `/write-review`. Wähle **Alle Befehle** oder tippe den Namen weiter.

| Eingabe | Was passiert |
| --- | --- |
| `/job #12 Worauf wartet der Auftrag?` | Der **Leiter** erhält Auftrag 12 und deine Frage. |
| `/event #6 Auf Werktage verschieben.` | Der **Leiter** erhält das geplante Ereignis 6 und deine gewünschte Änderung. |
| `/memory #3 Wann gilt das?` | Der **Leiter** erhält den Gedächtniseintrag 3 und deine Frage. |
| `/do Welcher Branch ist aktiv?` | Der **Leiter** erledigt die Arbeit in diesem Chatturn und meldet das Ergebnis samt allem, was nicht möglich war. |
| `/account` | Engine-Konten auf einer Maschine hinzufügen, ansehen, entfernen oder wiederherstellen |
| `/clear` | Leert bei direkter Verbindung den Chat. Bei einem Leiter in tmux geht `/clear` an das Programm. |

Wähle mit `@` ein Fenster, um dem Programm darin zu schreiben. Wählst du einen Rechner, bittest du den Leiter, dort einen Befehl auszuführen. Prüfe den Empfänger. Terminaltasten wirken direkt im sichtbaren Fenster.

## Einen Ablauf per Namen ausführen

| Befehl | Ergebnis |
| --- | --- |
| `/ask` | Jeweils eine Frage, danach eine Zusammenfassung der Anforderungen im Chat. |
| `/plan` | Ein Planungsauftrag. Lies den Plan und entscheide, ob du die vorgeschlagenen Aufgaben einreihst. |
| `/agent` | Ein Worker erledigt die Aufgabe und meldet das Ergebnis. |
| `/write-review` | Ein Schreiber erledigt die Arbeit, führt Prüfungen aus und überarbeitet sie gemäß den Prüfeinstellungen des Ablaufs. |
| `/write-flow` | Beschreibe eine wiederholbare Aufgabe. Nach erfolgreichem Abschluss wird der neue Ablauf in diesem Projekt gespeichert. |
| `/edit-flow` | Nenne den Ablauf und die Änderung. Eine erfolgreiche Änderung ersetzt einen eigenen Ablauf. Beim Bearbeiten eines integrierten Ablaufs entsteht ein eigener unter neuem Namen. |

[Abläufe und geplante Ereignisse](flows-and-scheduled-events.md)

## Signierte Anweisungen für geschützte Aktionen

SailorBridge signiert Nachrichten an dein Projekt automatisch. Dazu gehören Ablaufbefehle wie `/agent` und private Anweisungen an dein Projekt in einer Agentensitzung. Auch Antworten und Freigaben auf Karten, etwa für Aufträge und Befehle, sowie Anweisungen in gespeicherten geplanten Ereignissen werden signiert. Auch Auftragsaktionen wie **Erneut ausführen** und **Fortsetzen** werden signiert, wenn sie verfügbar sind.

Bei `sail exec` signiert der gekoppelte Rechner die Anfrage an den anderen Projektrechner. Gespräche mit Freunden sind gewöhnliche Chats. Weitergeleitete Nachrichten und Antworten von Agenten können als Kontext für die Arbeit dienen.

Bevor der empfangende Rechner eine geschützte Anweisung verwendet, prüft er, ob sie von einem für das Konto autorisierten Gerät stammt und zum vorgesehenen Projekt und zur Aktion passt. Bei einer Befehlsfreigabe prüft er auch die konkrete Karte, den Befehl und das Ziel. Fehlt eine erforderliche Signatur, ist sie abgelaufen, widerspricht sie einer neueren Freigabe oder passt sie nicht zur Aktion, lehnt der Rechner die Aktion ab. Eine Projektnachricht, deren Absender er nicht als dich bestätigen kann, kann keine Arbeit autorisieren.

Unter **Sicherheit** findest du in **Letzte Sicherheitsereignisse** den Hinweis **Eine Maschine konnte Inhalte nicht überprüfen** und die betroffene Arbeit. Prüfe eine abgelehnte Anweisung und sende sie erneut oder starte den Auftrag noch einmal. Wurde eine Antwort nicht verwendet, aktualisiere die Karte und antworte erneut. Wurde eine Befehlsfreigabe abgelehnt, prüfe den Befehl und genehmige ihn erneut auf einer aktuellen Karte. Wurde ein geplantes Ereignis übersprungen, prüfe es und speichere es erneut. Meldet `sail exec` eine fehlgeschlagene Prüfung, wurde der Befehl auf dem anderen Rechner nicht ausgeführt.

## Einen Rechner koppeln, prüfen oder entfernen

| Terminalbefehl | Wann du ihn nutzt |
| --- | --- |
| `sail login` | Der Installationsbefehl führt ihn für dich aus. Führe ihn für einen neuen Kopplungscode oder zur Wiederherstellung des Dienstes an derselben Adresse mit vorhandenen Zugangsdaten erneut aus. |
| `sail host status` | Prüfe Kopplung, Verbindung, Dienst, Version und Speicherort des Logs. Ergänze `--trust`, um den gespeicherten Fingerabdruck des Serverschlüssels zu sehen. |
| `sail --version` | Zeigt die installierte Version. |
| `sail upgrade` | Sucht jetzt nach einem Update. Das Ergebnis zeigt, ob eine neue Version installiert wurde, die Version schon aktuell war oder das Update scheiterte. |
| `sail host service status` | Prüfe den Hintergrunddienst. Verwende `sail host service install`, `sail host service restart` oder `sail host service stop` zum Installieren, Neustarten oder Stoppen. |
| `sail host run` | Führe den Rechnerdienst im Vordergrund aus, wenn keine weitere Instanz läuft. |
| `sail confirm` | Hole für **Bestätige, dass du es bist** im Terminal eines gekoppelten Rechners einen einmaligen Anmeldecode. |
| `sail recover` | Hole für **Passwort vergessen?** deine Kapitän-ID und einen einmaligen Wiederherstellungscode im Terminal eines gekoppelten Rechners. |
| `sail uninstall` | Entferne SailorBridge und seine lokalen Daten einschließlich Arbeitskopien und Logs. Deine Projektverzeichnisse und Motoranmeldungen bleiben erhalten. |

Für Motoranmeldungen zeigt `sail account list`, was dieser Rechner erkennt. Nutze `sail account add <name> <directory>`, um ein Anmeldeverzeichnis zu registrieren, `sail account remove <name>`, um eine Registrierung zu entfernen oder eine Standardanmeldung zu ignorieren, und `sail account restore <provider>`, um eine ignorierte Standardanmeldung wieder zu erkennen. Für einen kompatiblen Endpunkt schreibt `sail account create <provider>` eine Einstellungsvorlage unter `~/.sailorbridge/`, die `sail uninstall` entfernt. [Ein Konto für GLM, DeepSeek oder Kimi aus einer Vorlage einrichten](engine-accounts-and-pacing.md#ein-konto-für-glm-deepseek-oder-kimi-aus-einer-vorlage-einrichten)

## Mit nummerierten Einträgen eines Projekts arbeiten

Führe die folgenden Befehle im Terminal auf einem gekoppelten Rechner im konfigurierten Projektverzeichnis aus. Verwende die Eintragsnummern deines Projekts. Der Auftrag `#12` im Chat wird im Terminalbefehl zum Beispiel als `12` angegeben.

| Aufgabe | Befehle für dein Terminal |
| --- | --- |
| Einen Auftrag finden | `sail job list` listet offene Aufträge. Ergänze `--all`, um beendete Aufträge einzubeziehen. `sail job get 12` zeigt Auftrag 12. Ergänze `--json` für alle Details. |
| Einen Auftrag stoppen oder löschen | `sail job stop 12` stoppt den Auftrag. `sail job delete 12` löscht den Eintrag eines beendeten Auftrags. |
| Ein Ereignis finden | `sail event list` listet aktivierte Ereignisse, die noch ausgeführt werden sollen. Ergänze `--all`, um deaktivierte oder abgeschlossene einzubeziehen. `sail event get 6` zeigt Nachricht und Zeitplan. |
| Ein Ereignis löschen | `sail event delete 6` entfernt das geplante Ereignis. |
| Einen Gedächtniseintrag löschen | `sail memory delete 3` löscht einen Eintrag dauerhaft. Einen gesperrten Eintrag löschst du in der App unter **Projektgedächtnis**. |

Die folgenden Befehle brauchen eine aktive Sitzung des **Leiter** oder einen Auftrag. Im Terminal geben sie selbst im Projektverzeichnis `local_team_context_missing` zurück. Bitte den **Leiter** im Projektchat um das Gewünschte. Um selbst mit einem vorhandenen Eintrag zu arbeiten, öffne in der App **Auftragsliste**, **Geplante Ereignisse** oder **Projektgedächtnis**. Worker haben nur Lesezugriff auf Aufträge und Ereignisse.

| Wer führt es aus? | Aufgabe und Befehle |
| --- | --- |
| **Leiter** | `sail job create <flow> "<task>"` reiht einen Hintergrundablauf ein. `sail job edit 12 "<revised task>"` ändert einen offenen Auftrag. `sail job retry 12` setzt geeignete Arbeit unter derselben Nummer fort. |
| **Leiter** | `sail event create "Fasse offene Aufgaben zusammen." --weekdays 09:00` plant eine Projektchat-Nachricht in der Zeitzone des Rechners. Andere Zeitpläne verwenden `--once`, `--daily` oder `--every`. Mit `--tz` legst du eine Zeitzone fest. `sail event edit 6 --disable` pausiert das Ereignis. |
| **Leiter** oder Worker | `sail memory list` listet Einträge. `sail memory titles` listet Titel. `sail memory search "README"` gibt bis zu 10 Treffer zurück. `sail memory get 3` liest den Eintrag. |
| **Leiter** oder Worker | `sail memory create "<title>" "<body>"` speichert einen Fakt oder reicht eine Korrektur unter demselben Titel ein. `sail memory edit 3 "<body>"` ändert einen Eintrag. `sail memory conflicts` listet ungelöste Konflikte. |
| **Leiter** | `sail memory resolve <id> --value "<correct text>"` löst einen Konflikt anhand seiner Konflikt-ID. Bei einem gesperrten Eintrag entscheidest du unter **Projektgedächtnis**. |
| **Leiter** oder Worker | `sail memory list --tidy` listet Kandidaten und Versionen. `sail memory review 3 --rev <version>` markiert einen Eintrag als erhaltenswert. `sail memory merge` nimmt wiederholte Argumente `--entry <id>:<version>` sowie `--title` und `--body` entgegen. |

Meldet ein Befehl eine ausstehende Entscheidung, prüfe den aktuellen Wert in der Antwort, bevor du davon ausgehst, dass die Änderung wirksam wurde.

## Einen Befehl lokal oder auf einem anderen Projektrechner ausführen

Bei einem lokalen Befehl gibt `sail run git status` die Ausgabe im Terminal aus. Setze bei einem langen, nicht interaktiven Befehl `--fold` vor den Befehl. Du erhältst das Ergebnis, die letzten Ausgabezeilen und den Pfad zum vollständigen Log. Für ein lokales tmux-Fenster zeigt `sail tmux read <window>` seinen Text. `sail tmux send <window> "<text>"` füllt das Eingabefeld. Sende `sail tmux send <window> --key Enter`, wenn du die Eingabe abschicken willst.

Um einen Befehl auf einem anderen eigenen Rechner im selben Projekt auszuführen, beginne im Projektverzeichnis und ersetze `build-machine` durch den Namen des Zielrechners. Beispielsweise läuft `sail exec build-machine git status --short` auf dem Zielrechner im Verzeichnis dieses Projekts. Der Exitcode und die letzten 40 Zeilen der kombinierten Ausgabe, bis zu 16 KiB, erscheinen im Terminal. Setze `--json` vor den Rechnernamen, um ein einzelnes JSON-Ergebnis zu erhalten.

Das Standardzeitlimit beträgt 5 Minuten. Setze zum Ändern `--timeout` und eine positive Sekundenzahl vor den Rechnernamen. Ein sendender Rechner kann bei bis zu 8 Befehlen auf Ergebnisse warten. Ctrl-C beendet die Wartezeit im Terminal. Der entfernte Befehl kann weiterlaufen.

## Wenn es nicht funktioniert

- Wird ein nummerierter Kurzbefehl nicht gefunden, öffne **Auftragsliste**, **Geplante Ereignisse** oder **Projektgedächtnis** für dieses Projekt. Prüfe die Nummer und gib im Chat auch `#` ein.
- Kann `sail exec` das Projekt nicht erkennen, wechsle in eines der angezeigten Projektverzeichnisse. Ist der Zielrechner offline oder nimmt er keine Arbeit mehr an, versuche es erneut, sobald er online ist und Arbeit annimmt. Ein Zielrechner hat online bis zu 10 Minuten zur Übernahme eines wartenden Befehls. Geht er vorher offline, wartet der Befehl 60 Sekunden auf die Wiederverbindung. Verschwindet der Zielrechner nach dem Start, prüfe, was der Befehl getan hat, bevor du ihn erneut ausführst.
