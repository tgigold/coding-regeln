# Changelog

Alle nennenswerten Änderungen an den Coding-Regeln stehen hier. Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionen folgen [Semantic Versioning](https://semver.org/lang/de/): Eine neue oder verschärfte Regel ist eine Minor-Version, eine gestrichene oder gelockerte eine Major-Version.

## [Unreleased]

## [2.1.0] – 2026-12-22

### Hinzugefügt

- `H-18`: Umstieg bestehender Projekte auf eine neue Regelversion: Claude weist darauf hin, arbeitet die Schritte aus dem CHANGELOG ab und erinnert vor dem Merge an `.deploy-target`. Dazu eine Zeile in der Tabelle „Laufender Betrieb“ und ein Punkt in der README. Die Regel gilt auch für Projekte auf älteren Regelversionen (`P-6`).

### Geändert

- Tabelle „Laufender Betrieb“: Fehlen Claude die Rechte für ein Release, liefert Claude Link und Text, und ich veröffentliche es.

## [2.0.0] – 2026-12-22

Major-Version, weil die globale Login-Sperre und die WAL-Pflicht entfallen.

**Umstieg bestehender Projekte:** Vor dem ersten Deploy mit der neuen Vorlage `.deploy-target` auf dem Server anlegen und `DEPLOY_DIRS` ans Projekt anpassen (`H-13`). Läuft der Server noch nicht mit PHP 8.5, steht das bis zum Umstieg als Abweichung im Steckbrief.

### Hinzugefügt

- `betrieb.md` mit `B-1` bis `B-14`: Hosting-Check, Dateirechte, Sessions, Ressourcengrenzen, Cronjobs, Backup und Wiederherstellung, Überwachung, Notfall
- `zusammenarbeit.md` mit `Z-1` bis `Z-11`: was Claude beim Arbeiten darf und was nicht
- `P-5`, `P-6`: Schutzbedarf und feste Regelversion im Steckbrief
- `G-19`: Mindestversion PHP 8.5; `G-20`: Absicherung gegen gleichzeitige Anfragen; `G-21`: Indizes
- `T-10`: Update-Regel für lokal abgelegte Frontend-Dateien, mit Vorlage `package.json`, Dependabot-Eintrag und CI-Abgleich
- `D-11`: Datenschutzprüfung umfasst die Speicherungen des Hosters
- `S-53`: keine Tokens im Browser-Speicher
- `E-15`: Formelschutz in CSV-Exporten
- `API-10` bis `API-12`: Webhooks und Schutz vor doppelter Ausführung
- `O-8`: Kostengrenzen für bezahlte Dienste
- `Q-8`: Sicherheits-Scanner in der CI, Pflicht bei hohem Schutzbedarf

### Geändert

- `H-13`, Vorlagen `deploy.yml` und `rsync-exclude.txt`: `--delete` läuft nur noch in reinen Programmordnern. Die alte Vorlage löschte auf dem Server alles, was weder im Repo noch in der Ausschlussliste stand. Neu sind die Prüfung des Zielpfads und der Schutz von `.user.ini` und `.well-known/`; die sperrende `.htaccess` der Datenordner wird jetzt mit übertragen.
- `H-14`, `deploy.yml`: Der Health-Check verlangt genau `200`; bisher ging eine Weiterleitung als Erfolg durch
- `S-31`: keine globale Login-Sperre mehr, dafür Wartezeit pro Konto und Meldung an den Betreiber; Regeln für bekannte Geräte
- `S-27`, `S-28`: Grenze von 72 Byte bei bcrypt, Abgleich mit häufigen Passwörtern
- `G-15`: Standard-Journal statt WAL; WAL nur bei lokalem Dateisystem und korrigierter SQLite-Version
- `G-12`: Migrationen ohne Transaktion (MySQL), Sperre, Verhalten nach Fehlern
- `G-13`: keine stillen Defaults für sicherheitskritische Konfiguration
- `E-11`, `E-14`: Die Zeitfalle verwirft keine Einsendungen mehr
- `D-3`: keine pauschale Aussage mehr, dass kein Banner nötig ist; `D-6`: HMAC statt voller IP-Adressen, gilt für alle Rate-Limits
- `D-2`: Verlinken vor Einbetten, CSP-Ausnahme nur für den nötigen Host
- `S-20`: JSON in Attributen läuft zusätzlich durch `e()`; `S-29`: Reset-Links; `S-38`: 2FA-Pflicht bei hohem Schutzbedarf; `S-46`: getrennte Schlüssel für Entwicklung und Produktion; `O-4`: Weiterleitungen
- `Q-2`: Angriffstests für jeden neuen Endpunkt
- `P-4`: Abweichungen gebe nur ich frei
- Widersprüche beseitigt oder klargestellt: `A-3`, `A-4`, `G-11`, `H-2`, `H-8`, `H-11`, `O-6`, `S-4`, `S-16`, `S-33`, Kurzform in der README (`LICENSE`)
- Vorlagen `ci.yml` und `deploy.yml`: PHP 8.5

## [1.3.0] – 2026-11-15

### Geändert

- `G-1`: Die sperrende `.htaccess` steht in jedem Verzeichnis neben `/public`, ausdrücklich nicht im Projektverzeichnis. Apache liest die `.htaccess` der Elternverzeichnisse des Document Root mit; die bisherige Vorlage sperrte deshalb die ganze Seite, sobald das Document Root auf `/public` zeigt (aufgefallen beim ersten Deploy von mash-disclaimer). `vendor/` wird beim Deployment gesperrt.
- Vorlage `htaccess-deny`: Hinweis entsprechend korrigiert.
- Vorlage `deploy.yml`: sperrt `vendor/` nach dem Composer-Build per `.htaccess`.

## [1.2.0] – 2026-11-14

### Hinzugefügt

- `G-18`: Öffentliche Repos enthalten keine Anweisungsdateien für KI-Assistenten (`CLAUDE.md`, `AGENTS.md`, `.claude/` …); der Verweis auf die Regeln steht in der README. Dazu ein Punkt in der Checkliste vor dem Merge.

## [1.1.0] – 2026-11-14

### Hinzugefügt

- `Q-7`: Baseline für PHPStan beim Einführen in bestehenden Code, die nur kleiner werden darf
- Vorlage `rsync-exclude.txt`: Baseline sowie Caches von PHPStan und PHPUnit werden nicht hochgeladen

### Geändert

- `Q-1`: „hohes Level“ für PHPStan als Level 8 festgelegt; ein niedrigeres Level ist eine Abweichung im Steckbrief
- Vorlage `ci.yml`: PHPStan läuft mit `--memory-limit=1G`, weil das Standardlimit bei größeren Projekten nicht reicht

## [1.0.0] – 2026-11-11

### Hinzugefügt

- Regeln auf Themen-Dateien verteilt, jede Regel mit fester Nummer
- Projektstart: Fragen, die vor der ersten Codezeile geklärt werden, und Projekt-Steckbrief
- Erlaubter Stack: Composer nach Entscheidung pro Projekt; Bootstrap, Bootstrap Icons und Google Fonts ausschließlich lokal eingebunden
- Datenschutz: keine Anfragen an Dritte, Cookies, Logs, Aufbewahrung, Export und Löschung
- Sicherheit: Header, Sessions, CSRF, Injection, Passwörter, Rechte, Nutzerverwaltung, API-Tokens, Uploads, Secrets, Logs
- Eingaben, öffentliche Formulare, eigene APIs, ausgehende Anfragen
- GitHub und Deployment: geschütztes `main`, Pull Requests, CI, Deploy per rsync über SSH, Aufgabenteilung
- Tests und Checkliste vor dem Merge
- Vorlagen: Steckbrief, CI- und Deploy-Workflow, Dependabot, `.htaccess`, `SECURITY.md`
