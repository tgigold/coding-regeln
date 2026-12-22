# Projektstart

Diese Fragen werden geklärt, bevor Code entsteht. Sie entscheiden, welche Regeln in welcher Form greifen – und sie nachträglich zu ändern ist teuer.

- **P-1** Vor der ersten Codezeile geht Claude die Fragen unten mit mir durch. Wo die Antwort aus der Aufgabe schon hervorgeht, schlägt Claude sie vor, statt zu fragen.
- **P-2** Die Antworten stehen als **Projekt-Steckbrief** oben in der Projekt-README ([Vorlage](vorlagen/steckbrief.md)).
- **P-3** Ändert sich später eine Antwort, wird zuerst der Steckbrief geändert, dann der Code. Der Steckbrief beschreibt immer den Ist-Stand.
- **P-4** Abweichungen von den Regeln stehen im Steckbrief mit Regelnummer und Begründung. Was dort nicht steht, gilt. Claude schlägt Abweichungen vor, freigeben kann sie nur ich.
- **P-5** Der Steckbrief nennt den **Schutzbedarf**: „normal“ oder „hoch“. Hoch ist er, wenn ein Einbruch Menschen ernsthaft schaden würde, zum Beispiel bei Gesundheits- oder Finanzdaten, privaten Nachrichten, Zugangsdaten zu fremden Diensten oder vielen Nutzerkonten. Dann gelten zusätzlich die Pflichten aus `S-38` und `B-1`, und es wird geprüft, ob Shared Hosting dafür überhaupt vertretbar ist.
- **P-6** Der Steckbrief nennt die Version dieser Regeln, nach der das Projekt gebaut ist, und verlinkt sie als Tag. Neue Regelversionen gelten für ein Projekt erst, wenn sie dort bewusst übernommen werden. Einzige Ausnahme ist der Hinweis auf den Umstieg selbst (`H-18`).

## Die Fragen

### 1. Abhängigkeiten

Mit Composer oder abhängigkeitsfrei?

- **Mit Composer**, wenn das Projekt etwas braucht, das man nicht sicher selbst baut: Mailversand, IMAP, OAuth, 2FA, PDF, HTML-Sanitizer, Feed-Parser. Es gelten `T-1` bis `T-3`.
- **Abhängigkeitsfrei**, wenn das Projekt klein ist, lange ohne Pflege laufen soll oder per Kopieren installierbar sein muss. Dann bringt es einen eigenen PSR-4-Autoloader mit.
- Entwicklungswerkzeuge (PHPUnit, PHPStan) per Composer sind in beiden Fällen erlaubt, sie landen nie auf dem Server.

Im Steckbrief steht die Entscheidung und, bei Composer, die absehbaren Pakete.

### 2. Frontend

Bootstrap mit Bootstrap Icons, eigenes CSS oder beides? Welche Schrift? Braucht die Seite JavaScript, und wenn ja wofür?

### 3. Datenbank

SQLite, MySQL/MariaDB oder keine. SQLite ist der Default für Einzelnutzer-Werkzeuge; MySQL/MariaDB bei mehreren gleichzeitig schreibenden Nutzern, Volltextsuche oder großen Datenmengen.

### 4. Zugang

- Öffentlich lesbar, hinter Login oder gemischt?
- Ein Nutzer oder mehrere? Gibt es Rollen, Selbstregistrierung, Einladungen?
- Gibt es eine API? Für wen: eigene Clients, Kurzbefehle, Dritte?

Davon hängt ab, welche Teile von [sicherheit.md](sicherheit.md) und [eingaben-und-apis.md](eingaben-und-apis.md) gebraucht werden.

### 5. Daten

- Werden personenbezogene Daten verarbeitet? Welche, wozu, wie lange?
- Gibt es Datei-Uploads? Welche Typen, wie groß?
- Welche fremden Dienste werden angefragt? Kosten sie Geld (`O-8`)?
- Schutzbedarf normal oder hoch (`P-5`)?
- Wohin geht das Backup, das getrennt vom Hosting-Account liegt (`B-8`)? Wie viel Datenverlust ist verkraftbar?

### 6. Repo und Lizenz

- Öffentlich oder privat? Default ist privat, bis das Projekt bewusst veröffentlicht wird.
- Lizenz: Default ist die Unlicense. Ein privates Projekt ohne Veröffentlichungsabsicht bekommt keine Lizenz.
- Hinweis: Geschützte Branches, Environments und Secret Scanning stehen bei privaten Repos nur in bezahlten GitHub-Tarifen zur Verfügung. Was dann ersatzweise gilt, steht in `H-5`.

### 7. Deployment

- Zielserver, Zielpfad, Domain, PHP-Version auf dem Server (mindestens `G-19`)
- Besteht der Webspace den Hosting-Check (`B-4`)?
- Standard ist rsync über SSH und „`main` ist live“. Abweichungen (Staging, Deploy nur per Tag, FTPS) stehen im Steckbrief.
- Laufen Cronjobs? Wer richtet sie ein?

### 8. Ausnahmen

Welche Regeln gelten in diesem Projekt bewusst nicht, und warum? Typische Fälle: ein reines Skript ohne Web-Oberfläche braucht kein Setup (`G-11`), eine statische Seite keine Migrationen (`G-12`) und keine Backups (`B-7`).

## Danach

Steht der Steckbrief, geht es mit dem Repo weiter: [github-und-deployment.md](github-und-deployment.md#einrichtung-wer-macht-was).
