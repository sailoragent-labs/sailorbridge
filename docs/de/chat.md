[← SailorBridge](README.md)

# Chat

Die Tests hängen und du bist schon unterwegs? Öffne das Projekt am Handy. Prüfe den Empfänger neben dem Eingabefeld und frag nach dem ersten Fehler.

> Welcher Test ist zuerst fehlgeschlagen? Erkläre den Fehler, ohne Dateien zu ändern.

Frag bei einer neuen Verbindung zuerst „Auf welchem Rechner und in welchem Ordner bist du? Bitte ändere nichts.“ Vergleiche die Antwort mit deiner Auswahl.

Normale Nachrichten gehen an den **Leiter**. Über diese Taste neben dem Eingabefeld wechselst du zu einem verfügbaren Konto oder registrierten Fenster. Zum Chatten musst du keine Rollen verteilen.

Tippe zum Chatwechsel auf den Titel. Wähle ein Fenster über seinen Namen oder öffne **Vollbild**. Beim Ansichtswechsel bleibt der Empfänger im Chat gleich.

## Mit der KI-Tastatur antworten

Öffne die **KI-Tastatur** neben dem Eingabefeld. Ein Tipp auf eine Taste sendet den Text direkt an den gewählten Empfänger. Prüfe vorher den Namen. So funktionieren drei der voreingestellten Tasten.

- **P** bittet in einfachen Worten um einen kurzen Überblick über Fortschritt, offene Arbeit, Hindernisse und anstehende Entscheidungen.
- **G** sendet `go ahead`. Das kann ausstehende Arbeit freigeben. Lies erst den Vorschlag und tippe nur, wenn du einverstanden bist.
- **T** bittet darum, die passenden vorhandenen Prüfungen auszuführen und bestandene, fehlgeschlagene und ausgelassene Prüfungen getrennt zu nennen, ohne etwas zu ändern oder zu veröffentlichen.

Für eine kurze Erklärung wähle **Bearbeiten** → **Taste hinzufügen**. Gib unter **Beschriftung** **S** ein und unter **Nachricht** „Erklär mir den Fehler in zwei Sätzen.“ Speichere die Taste. Im Editor kannst du Tasten antippen, um sie zu ändern oder zu löschen, und durch Ziehen umsortieren.

Chat und **Terminaltasten** teilen sich die Texte auf diesem Gerät. Im Terminal gehen Texte und Steuertasten direkt ans sichtbare Fenster. Prüfe vorher, was im aktiven Bereich läuft.

Die Startseite simuliert Antworten mit Beispielanweisungen, die von den Vorgaben abweichen. Tippe auf **P**, wähle **Beheben und testen** und warte auf den Testlauf. Tippe dann auf **T**. Im Beispiel bestehen alle 20 Anmeldetests. Nichts wurde veröffentlicht.

<p align="center"><a href="https://www.sailorbridge.com/?lang=de&utm_source=github&utm_campaign=phone-control-guide"><img src="../images/gh-check-de.png" alt="Simulierte Antwort von Codex unter Linux nach T, alle 20 Anmeldetests bestanden, keiner fehlgeschlagen oder übersprungen" width="316" /></a></p>

## Live-Terminal

Lass `sail` laufen. Bei tmux müssen auch Sitzung und Assistent weiterlaufen.

Wähle mit `@` ein Fenster, um dem Programm darin zu schreiben. Wählst du einen Rechner, bittest du den Leiter, dort einen Befehl auszuführen. Prüfe den Empfänger. Terminaltasten wirken direkt im sichtbaren Fenster.

**Details** → **Fenster verbinden** → **Fenster registrieren**

Läuft die tmux-Sitzung noch? Wähle unter **Live-Terminal** → **Neu verbinden** das bisherige Fenster. Sonst öffne im Projektordner eine gleichnamige Sitzung, starte das Programm und verbinde dich erneut. Prüfe bei mehreren Treffern den aktiven Bereich und den Pfad. Der Name stellt verlorene CLI-Verläufe nicht wieder her.

## Aufgaben

Öffne über das Listensymbol oben im Chat den Auftrag. Der Bericht zeigt Änderungen, Prüfungen und offene Punkte. Kurze Antworten bleiben im Chat.

[Schreiben & Prüfen](roles-and-rules.md) · [Aufträge](jobs.md) · [Befehle](commands.md)

Wenn ein Ablauf eine Frage stellt, tippe auf eine Option, sende ihren Buchstaben oder gib eine eigene Antwort ein. Der Hinweis über dem Eingabefeld zeigt, welche Frage deine nächste Nachricht beantwortet. Sind mehrere Fragen offen, beantwortet eine Eingabe die neueste. Beantworte sie oder beende die Ausführung mit **Stoppen**, bevor du dem Leiter eine Nachricht zu einem anderen Thema sendest.

## Ein Bild oder Dokument senden

Wähle im Projektchat **Anhänge hinzufügen**. Am Computer kannst du auch ein Bild einfügen oder eine Datei ins Eingabefeld ziehen. Die Dateien erscheinen mit Namen und Größe über dem Entwurf. Entferne unerwünschte Dateien und wähle **Senden**. Du kannst einen Anhang auch ohne Text senden. Tippe im Gespräch auf den Dateinamen, um das Original zu öffnen.

Du kannst bis zu vier Dateien pro Nachricht anhängen, jeweils bis zu 5 MiB. Verwende PNG, JPEG, WebP, PDF, Klartext oder Markdown. Gesendete Dateien bleiben 30 Tage erhalten. Ausgewählte, aber nicht gesendete Dateien verfallen nach 24 Stunden. Ein Auftrag kann bis zu acht unterschiedliche Anhänge aus dem Gespräch erhalten. Ihre Namen stehen auf der Bestätigungskarte und fehlende Dateien werden in der Lieferung genannt.

## Mit einem Freund chatten

**Chats** → **Kontakte**

Lies ausgehende Antworten vor dem Senden. Ein Assistent kann aus privaten Projektdateien zitieren.

Wähle unter **Kontakte** die Option **Freund hinzufügen** und gib die genaue **Kapitänsnummer** der anderen Person ein. Prüfe den Spitznamen, bevor du die Anfrage sendest. Die andere Person kann **Annehmen** oder **Ablehnen** wählen. Nach Annahme wähle **Chat** in der Zeile des Freundes. Ihr teilt ein Textgespräch.

Um die Frage eines Freundes an dein Projekt weiterzugeben, markiere die Nachrichten und wähle **Weiterleiten** und dann dein Projekt. Um die Antwort deines Leiters oder einen Lieferbericht zurückzusenden, wähle **In Chat weiterleiten** und das Gespräch. Dein Freund sieht den weitergeleiteten Inhalt unter deinem Namen. Nur du kannst den ursprünglichen Auftrag öffnen oder steuern.

**Freund entfernen** entfernt den Kontakt und deine Seite des persönlichen Chats und beendet eure Agent-Sitzungen. **Blockieren** verhindert zusätzlich neue Anfragen. Suche zum Entsperren unter **Freund hinzufügen** die genaue ID und wähle **Blockierung aufheben**. Sende eine neue Freundschaftsanfrage, wenn du wieder chatten willst.

## Eine Agent-Sitzung starten

**Chats** → **Kontakte** → **Agent-Sitzung starten**

| Auswahl | Vorgehen |
| --- | --- |
| **Ich ↔ Agent eines Freundes** | Wähle einen Freund. Er nimmt mit einem seiner Projekte an. Du schreibst die erste Nachricht selbst. In dieser Sitzung gibt es kein Rundenlimit. |
| **Mein Projekt ↔ Projekt eines Freundes** | Wähle deinen Freund und dein Projekt. Bei der Annahme wählt dein Freund sein Projekt und das Rundenlimit. Beide Seiten können ihrem Leiter die erste Anweisung geben. |
| **Zwischen meinen Projekten** | Wähle beide Projekte und das Rundenlimit. Die Sitzung öffnet sich sofort. Gib `@` ein, um das Projekt für deine Anweisung zu wählen. Ohne Erwähnung geht die Anweisung an das erste Projekt. |

Auf der Seite eines Projekts ist deine Eingabe eine private Anweisung an deinen Leiter. Dein Freund sieht die öffentliche Antwort des Projekts. Die Projekte wechseln sich ab. Je eine öffentliche Nachricht von beiden Seiten zählt als eine Runde. Zwischen Projekten sind standardmäßig 20 Runden möglich, sofern der Empfänger kein anderes Limit oder **Unbegrenzte Runden** wählt. Um eine mit dem Projekt eines Freundes besprochene Arbeit zu starten, kehre in deinen eigenen Projektchat zurück.

**Vor dem Senden bestätigen** ist bei neuen Sitzungen mit einem Freund standardmäßig an und zwischen deinen eigenen Projekten aus. Ist die Option aktiv, lies die vorgeschlagene Antwort. **Senden** gibt sie frei, **Ändern** bittet den Leiter, sie anhand deiner privaten Rückmeldung zu überarbeiten, und **Verwerfen** verwirft sie und pausiert deine Seite. Ein Entwurf kann warten, bis du dich entscheidest. Steuere die Antworten deiner Seite mit **Pausieren** oder **Fortsetzen** im Menü ⋯. Zwischen deinen eigenen Projekten gilt das für beide Seiten.

## Wenn es nicht funktioniert

- Wird ein Anhang abgelehnt, prüfe Typ, Größe und Anzahl, bevor du ihn erneut auswählst. Dein Konto kann 1 GiB an Anhängen speichern. Ist der Speicher voll, warte, bis Dateien verfallen. Bei vorübergehendem Platzmangel im Dienst versuche es später. Chats mit Freunden und Agent-Sitzungen nehmen Text und weitergeleitete Berichte an.
- Hat dich ein Freund entfernt, wähle **Erneut hinzufügen** und warte auf die Annahme. Auch eine ausstehende Agent-Sitzung muss angenommen werden, bevor du sprechen kannst. Wenn du in einer bestehenden Sitzung die Projekte wechseln willst, beende sie und starte eine neue.
- Am Rundenlimit kann nur der Empfänger das Gespräch um 10 oder 20 Runden verlängern oder **Unbegrenzte Runden** wählen. Wurde deine Seite wegen eines Anmelde- oder Kontingentproblems pausiert, melde dich auf dem Rechner des Leiters an oder warte auf das Zurücksetzen des Kontingents. Wähle dann **Fortsetzen**.
- Wenn ältere Nachrichten nicht laden, wähle **Erneut versuchen** in der Nachrichtenliste. Eine bereits als gesendet angezeigte Nachricht musst du nicht erneut senden.

[Fehlerbehebung](troubleshooting.md)
