[← SailorBridge](README.md)

# Abläufe und geplante Ereignisse

Jeden Freitag dieselbe Prüfung? Sieh zuerst nach, ob es im Projekt einen passenden Ablauf gibt. Dann kannst du die Nachricht zum Starten einplanen.

**Details** → **Projekt anpassen** → **Projektabläufe**

Ein Ablauf gibt deinem Projekt eine wiederholbare Methode für eine Aufgabe. Er hat einen Namen, den du im Chat eingeben kannst, sowie Schritte und Optionen, die für das Projekt gespeichert sind. Ein geplantes Ereignis sendet zu einem gewählten Zeitpunkt eine Nachricht in den Projektchat. Die Nachricht kann dem Leiter eine Frage stellen oder einen Ablauf starten.

## Einen Ablauf finden und ausführen

`/` zeigt aktivierte Kurzbefehle wie `/agent` und `/write-review`. Wähle **Alle Befehle** oder tippe den Namen weiter.

Wenn du einen Hintergrundablauf per Befehl startest, erstellt der **Leiter** normalerweise aus dem Gespräch eine Aufgabenbeschreibung und stellt den Auftrag in die Warteschlange. Ist **Direkt starten** für den Ablauf aktiv, wird dein Text direkt zur Aufgabenbeschreibung und der Auftrag wird sofort eingereiht. Bei integrierten Hintergrundabläufen ist diese Option standardmäßig aus. Schlägt der Leiter selbst einen Auftrag vor, wähle **Ja, Machen**, um ihn zu starten.

| Integrierter Ablauf | Verwendung und Ergebnis |
| --- | --- |
| `/ask` | Kläre eine Entscheidung. Beantworte jeweils eine Frage, um eine Zusammenfassung der Anforderungen zu erhalten. |
| `/plan` | Plane Arbeit mit mehreren Aufgaben. Lies den Plan und das vorgeschlagene Paket und wähle **Alle Aufgaben einreihen**, **Plan überarbeiten** oder **Vorerst nicht**. Der Plan ist selbst ein Auftrag, den du verfolgen kannst. |
| `/agent` | Gib einem Worker eine Routineaufgabe oder eine zeitaufwendige Aufgabe. Ein Worker erledigt sie und meldet das Ergebnis ohne Prüfrunde. |
| `/write-review` | Gib dem Projekt eine Umsetzungsaufgabe und sage, wie sie geprüft werden soll. Ein Schreiber erledigt die Arbeit, Prüfungen laufen und Schreiber und Prüfer sehen sich das Ergebnis an. |
| `/write-flow` und `/edit-flow` | Beschreibe eine wiederholbare Aufgabe, um einen Ablauf zu erstellen, oder gib an, wie sich ein vorhandener Ablauf ändern soll. Das Ergebnis wird für dein Projekt gespeichert. |

## Schreiben & Prüfen

Für eine unabhängige Prüfung öffne **Schreiben & Prüfen** im Chat. Wähle getrennt aus, wer schreibt und wer prüfen darf, etwa ein anderes Fenster oder eine andere Modellfamilie. Speichere auf Nachfrage. Die Rollen gelten projektweit, auch auf anderen Rechnern.

Prüfe das Ziel und wähle **Auftrag vorbereiten**. Lies den Auftrag vor dem Senden, denn damit kannst du die Ausführung direkt freigeben.

[Schreiben & Prüfen](roles-and-rules.md)

## Einen Projekt-Ablauf schreiben oder bearbeiten

1. `/write-flow Liste nur die geänderten Markdown-Dateien auf.`
2. Braucht der Schreiber eine Entscheidung, beantworte die Frage im Chat. Sobald der Ablauf geschrieben und geprüft wurde, zeigt der Chat den gespeicherten Namen. Wähle **Ablauf ansehen**, um Beschreibung, Schritte und Optionen zu lesen. Der Name steht nun im Menü **Alle Befehle** zur Verfügung.
3. Wähle zum Überarbeiten **Im Chat bearbeiten** oder sende `/edit-flow <name> <change>`. Sage, was sich ändern und was bleiben soll. Beim Bearbeiten eines eigenen Ablaufs wird die Projektversion ersetzt. Beim Bearbeiten eines integrierten Ablaufs entsteht ein eigener Ablauf mit anderem Namen. In der Lieferung stehen die wirksamen Einstellungen und alle Schrittregeln, die bei der Änderung entfallen sind.

Du kannst die Optionen eines Ablaufs auch auf seiner Detailseite bearbeiten. Folgt der Ablauf gespeicherten Anweisungen, kannst du sie dort für die nächste Ausführung ändern. Schalte **Aktiviert** aus, um den Ablauf für neue Ausführungen aus dem Projektmenü zu entfernen. Wartende und laufende Aufträge können abgeschlossen werden. Die beiden Befehle zum Schreiben von Abläufen bleiben verfügbar.

## Eine Nachricht planen

1. **Details** → **Projekt anpassen** → **Geplante Ereignisse** → **+**

   > Fasse offene Aufgaben zusammen.

2. Wähle **Häufigkeit**. Wähle **Einmalig** für ein künftiges lokales Datum mit Uhrzeit, **Täglich** für eine tägliche Uhrzeit oder **Werktags** für Montag bis Freitag. Lege bei **Alle paar Minuten** das **Intervall (Minuten)** auf 5 bis 720 fest. Begrenze es mit **Von** und **Bis** auf einen Teil des Tages.
3. Prüfe **Zeitzone**, die zunächst der Zeitzone deines Browsers entspricht, und speichere. Die Liste zeigt die erste Nachrichtenzeile und den nächsten Ausführungszeitpunkt. Mit dem Anlegen des Ereignisses genehmigst du die Nachricht. Zur gewählten Zeit erscheint sie im Chat unter deinem Namen mit der Kennzeichnung **Geplant**. Jede Auslösung zählt als vollständiger Chatturn des Leiters.

Die Zeiten richten sich nach der gewählten Zeitzone. Überspringt eine Zeitumstellung eine geplante Uhrzeit, nutzt das Ereignis die nächste gültige Zeit. Tritt dieselbe Uhrzeit zweimal auf, zählt das erste Vorkommen. Bei einem Intervall mit Zeitfenster entfallen Ausführungen außerhalb des Fensters.

Öffne das Ereignis, um Nachricht oder Zeitplan zu ändern. Beim Speichern wird die nächste Ausführung neu berechnet. Deaktiviere das Ereignis, um künftige Nachrichten zu stoppen, und aktiviere es wieder, wenn es weitergehen soll. Die erneute Aktivierung gilt ab diesem Zeitpunkt. Nach einem Ausfall des Planungsdienstes wird nur die letzte verpasste Nachricht gesendet. Suche ein Ereignis per Text oder genauer Nummer, etwa `#6`. Nutze **Abgeschlossen**, um ein beendetes einmaliges Ereignis zu finden.

## Wenn es nicht funktioniert

- Ein Projekt kann 30 eigene Abläufe haben. Lösche am Limit einen nicht mehr benötigten eigenen Ablauf, bevor du einen neuen erstellst. Ist ein Name bereits vergeben, bearbeite den zugehörigen Ablauf oder wähle einen neuen Namen. Meldet eine Änderung, dass eine entfallene Schrittregel zu lang für die Lieferung ist, kürze oder verschiebe die Regel auf der Ablaufseite und versuche die Änderung erneut.
- Ein Projekt kann bis zu 20 geplante Ereignisse haben. Lösche am Limit ein Ereignis, bevor du eines hinzufügst. Ist ein einmaliges Ereignis bereits gelaufen, lege für eine Wiederholung ein neues an. Verwende einen künftigen Zeitpunkt und ein Intervall im angegebenen Bereich.
- Nennt eine geplante Nachricht einen fehlenden oder deaktivierten Ablauf oder einen fehlenden nummerierten Eintrag, ist diese Ausführung verbraucht. Korrigiere die Nachricht oder aktiviere den Ablauf vor dem nächsten Termin. Meldet ein geplanter interaktiver Ablauf, dass bereits ein anderer läuft, wartet er auf eine spätere Auslösung.
