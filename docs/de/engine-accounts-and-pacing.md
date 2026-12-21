[← SailorBridge](README.md)

# Kontingent und Konten

Du willst heute Abend noch selbst mit deinem Abo arbeiten? Vergleiche unter **Chats** → **Limits** die Konten.

Prüfe Konto, Rechner, kurzfristiges und wöchentliches Kontingent sowie Messzeit und nächste Zurücksetzung. Auch ein aktiviertes Konto kann sein Limit erreicht haben.

Nur bei unterstützten Headless-Konten siehst du Restkontingent, nächste Rücksetzung und **Reserveschwelle**. Lege für dein Konto eine Reserve fest. Kontingente lassen sich weder zusammenlegen noch übertragen.

Ein registriertes tmux-Fenster nutzt das Programm und die Anmeldung im aktiven Bereich. SailorBridge wählt dort kein Modell und prüft kein Kontingent. Sieh den Verbrauch im Programm selbst nach.

## Ein Konto finden oder hinzufügen

Assistent fehlt? Melde dich auf dem Rechner an und prüfe `sail account list`. Starte OpenCode in tmux und aktualisiere die Fensterliste.

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

Für eine weitere Anmeldung melde dich beim Motor in einem separaten Kontoverzeichnis an. Führe `sail account add <name> <directory>` mit diesem Verzeichnis und einem auf diesem Rechner eindeutigen Namen mit 1–64 Zeichen ohne Leerzeichen oder Schrägstriche aus. Liegt deine zweite Anmeldung zum Beispiel am folgenden Ort, führe `sail account add work "$HOME/codex-work"` aus. Die nächste Kontingentabfrage erkennt das Konto ohne Neustart.

## Einen Claude-kompatiblen Endpunkt verwenden

Richte für einen Anbieter wie DeepSeek oder GLM ein separates Claude-Code-Kontoverzeichnis auf deinem Rechner ein. Setze in seiner Datei `settings.json` die Basis-URL des Anbieters unter `env.ANTHROPIC_BASE_URL` und seine Zugangsdaten unter `env.ANTHROPIC_API_KEY` oder `env.ANTHROPIC_AUTH_TOKEN`. Setze `ANTHROPIC_MODEL` im selben Objekt `env` auf den Modellnamen des Anbieters. Die Familien Opus, Sonnet und Haiku kannst du mit `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` und `ANTHROPIC_DEFAULT_HAIKU_MODEL` getrennt zuordnen.

Führe dort `sail account add <name> <directory>` mit dem gewählten Namen und Pfad aus. Das Konto läuft über Claude Code. Öffne **Verfügbare Modelle**, um die aus dem Verzeichnis gelesenen Modellnamen zu sehen. Endpunktmodelle verwenden diese Zuordnungen und bieten keine Einstellung für den Aufwand. Die Auftragsdetails zeigen das tatsächlich verwendete Modell.

## Ein Konto für GLM, DeepSeek oder Kimi aus einer Vorlage einrichten

`sail account create` schreibt eine lokale Claude-Code-Einstellungsdatei mit dem Endpunkt des Anbieters, vorgeschlagenen Modellen für die hohe, mittlere und niedrige Stufe und einem Platzhalter für den Schlüssel. Der Befehl fragt deinen Schlüssel weder ab noch liest oder sendet er ihn. Er registriert das Konto auch nicht.

Führe zum Einrichten von GLM den folgenden Befehl auf dem Rechner aus, auf dem du das Konto nutzen willst.

```sh
sail account create glm
```

Öffne die Datei in einem Texteditor wie `nano`.

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

Ersetze `REPLACE_WITH_YOUR_API_KEY` durch deinen eigenen GLM-Schlüssel, behalte die Anführungszeichen und speichere die Datei. Registriere das Verzeichnis unter einem Namen deiner Wahl. In diesem Beispiel heißt es `glm`. Der Name muss auf diesem Rechner eindeutig und 1–64 Zeichen lang sein und darf keine Leerraumzeichen oder `/` enthalten.

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

Beginne für DeepSeek oder Kimi mit dem Befehl für deinen Anbieter. Öffne die Datei `settings.json` am ausgegebenen Pfad und ersetze den Platzhalter durch den Schlüssel deines Anbieters. Verwende den ausgegebenen Befehl `sail account add` mit deinem gewählten Namen und prüfe dann `sail account list`.

| Vorlagenbefehl | Endpunkt in der Datei | Ausgegebene Modellvorschläge |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | Die hohe Stufe verwendet `deepseek-v4-pro`. Die mittlere und die niedrige Stufe verwenden beide `deepseek-flash`. |
| `sail account create kimi` | `https://api.kimi.com/coding/` | Verwende einen Schlüssel für den Kimi Coding Plan. Alle drei Stufen verwenden `k3.1-pro[1m]`. |

MiniMax verlangt `--region international` oder `--region china`. GLM, DeepSeek und Kimi lehnen `--region` ab.

## Kontingent ablesen und etwas für dich reservieren

Öffne das Konto unter **Konten**. Prüfe **Kontingent**, **Reset** und **Gemessen** gemeinsam. Eine Abfrage eines Abonnements kann ein Fünf-Stunden-Fenster, ein Wochenfenster oder ein Wochenkontingent für ein bestimmtes Modell anzeigen. Codex meldet seinen regulären Wochenpool. Die Kontingentabfrage verbraucht keine Modell-Tokens. Schlägt eine neue Abfrage fehl, kann ein bis zu einer Stunde alter erfolgreicher Wert angezeigt und als alt gekennzeichnet werden. Fehlt ein Wert, wird der Grund angegeben. Das Konto kann trotzdem für Aufträge infrage kommen.

- **Nutzbar** steuert neue Zuweisungen an dieses Konto in all deinen Projekten. Beim Ausschalten kann laufende Arbeit zu Ende gehen.
- **Reserveschwelle** reserviert einen Prozentsatz für dich. Stelle ihn von 0% bis 100% in Schritten von 5 ein. Bleibt in einem Fenster von mehr als einem Tag höchstens dieser Prozentsatz übrig, verwenden weder Worker noch der **Leiter** das Konto weiter. Kurze Fenster nutzen ihr volles Kontingent.
- Wird ein Konto nach Ausgaben gemessen, setze **Monatslimit** auf den Höchstbetrag, den dieser Rechner in einem Kalendermonat verbrauchen darf. Das gilt zum Beispiel für DeepSeek. GLM liefert einen eigenen Kontingentwert. Ist das Limit erreicht, wartet neue Arbeit bis Mitternacht UTC am ersten Tag des Folgemonats, sofern du das Limit nicht erhöhst. Ein laufender Schritt kann oberhalb des Limits enden. Registrierst du dasselbe Konto auf mehreren Rechnern, misst jeder seine eigenen Ausgaben. Bei **Kosten nicht verfügbar** siehst du die Tokenzahl und das Limit greift nicht.
- Unter **Reset-Guthaben** erscheinen die Guthaben, die Claude oder Codex meldet. Öffne ein Guthaben, prüfe, was es zurücksetzt und wann es verfällt, wähle dann **Einlösen** und bestätige. **Reset einlösen** in der Kontoliste verwendet das passende Guthaben, das zuerst verfällt. Der Rechner mit dem Konto führt das Zurücksetzen aus. Prüfe das Ergebnis, bevor du ein weiteres Guthaben einlöst.

## Projektrollen

**Details** → **Projekt anpassen** → **Projektrollen**

Normale Nachrichten gehen an den **Leiter**. Über diese Taste neben dem Eingabefeld wechselst du zu einem verfügbaren Konto oder registrierten Fenster. Zum Chatten musst du keine Rollen verteilen.

[Schreiben & Prüfen](roles-and-rules.md)

## Das Tempo neuer Arbeit einstellen

**Ich** → **Tempomodus**

**Nach Kontingent** — Wartet, wenn ein Konto seine Tempogrenze erreicht.

Wähle **Unbegrenzt**, damit alle deine Projekte neue Aufträge ohne Warten auf diese Tempogrenze annehmen können. Reserven und ausgeschöpfte Kontingentfenster gelten weiterhin. Ist ein Konto in einem deiner Projekte für den **Leiter** ausgewählt und sind weniger als 10% eines kontoweiten Fensters übrig, lassen die Worker es für den Chat frei. Du kannst auf derselben Seite zu **Nach Kontingent** zurückwechseln.

## Wenn es nicht funktioniert

- Existiert die Vorlagendatei bereits, überschreibt der Befehl sie nicht und gibt ihren Pfad aus. Bearbeite diese Datei und registriere ihr Verzeichnis.
- Lehnt der Befehl ein Verzeichnis ab, prüfe den ausgegebenen Pfad. Das Verzeichnis muss deinem Benutzer gehören und Modus `0700` haben, damit nur du darauf zugreifen kannst. Führe den Vorlagenbefehl erneut aus, nachdem Besitzer und Berechtigungen stimmen.
- `sail uninstall` entfernt `~/.sailorbridge/` einschließlich dieser Einstellungsdateien. Bewahre deshalb eine Kopie deines Schlüssels an einem anderen Ort auf.
- Schlägt die Registrierung fehl, folge dem Anmeldebefehl, den das Terminal für dein Verzeichnis ausgibt. Das Verzeichnis muss genau einem Motor zugeordnet sein. Prüfe den Namen mit `sail account list`. Um eine Registrierung zu entfernen oder eine Standardanmeldung zu ignorieren, führe `sail account remove <name>` aus. Die lokalen Zugangsdaten bleiben erhalten. Um eine Standardanmeldung wieder zu erkennen, führe `sail account restore claude` oder `sail account restore codex` aus oder öffne **Ignorierte Anmeldungen** des Rechners und wähle **Wiederherstellen**.
- Melde dich bei **Anmeldung abgelaufen** erneut auf dem genannten Rechner an. Bei **Anmeldung erneuern** versucht der Rechner, die Anmeldung zu erneuern. Prüfe bei **Netzwerk nicht verfügbar** die Verbindung dieses Rechners. Ist der Anbieter nicht verfügbar oder begrenzt er die Anfragen, folgt nach einer Pause ein neuer Versuch. Zeigt das Konto in der Modellauswahl **Modelle Noch Nicht Gelesen**, warte auf eine Abfrage oder wähle ein Konto mit einem erkannten Modell.
- Öffne **Auftragsliste** und lies **Warum er nicht läuft**. Bei einer Wartezeit wegen des Tempos erscheint eine Zeitschätzung. Du kannst warten oder **Auf unbegrenzt wechseln** für alle Projekte bestätigen. Ein Auftrag, der die nutzbaren Konten ausgeschöpft hat, wartet auf demselben Rechner und prüft zur angezeigten Zeit erneut. Eine Anmeldung oder neues Kontingent lässt ihn automatisch weiterlaufen.
