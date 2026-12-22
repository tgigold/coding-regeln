# Grundlagen und Architektur

## Projektaufbau

- **G-1** `/public` ist das Web-Root. Alle anderen Dateien (Code, Config, Daten, Templates, `vendor/`) liegen außerhalb und sind zusätzlich per `.htaccess` gegen direkten Zugriff gesperrt ([Vorlage](vorlagen/htaccess-deny)) – für den Fall, dass das Document Root doch aufs Projektverzeichnis zeigt. Die Sperre steht in jedem Verzeichnis neben `/public`, nie im Projektverzeichnis selbst oder einem anderen Elternverzeichnis von `/public`: Apache wertet die `.htaccess` aller Elternverzeichnisse des Document Root mit aus, die Sperre würde also die ganze Seite sperren. `vendor/` bekommt seine Sperre beim Deployment, weil es nicht im Repo liegt.
- **G-2** Jedes Projekt hat eine ausführliche `README.md`, sauber und menschenlesbar. Sie beginnt mit dem Projekt-Steckbrief und beschreibt Installation, Konfiguration, Betrieb (Backup, Updates), Deployment und lokale Entwicklung. Sie wird mit jedem Feature mitgepflegt.
- **G-3** Jedes Projekt hat eine `CHANGELOG.md` nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/). Jede Änderung landet im selben Pull Request unter „Unreleased“, nicht erst beim Release.
- **G-4** Weitere Pflichtdateien: `LICENSE` (bei öffentlichen Projekten), `SECURITY.md` ([Vorlage](vorlagen/SECURITY.md)), `.gitignore`, `.editorconfig` und – sobald fremder Code oder fremde Schriften mit ausgeliefert werden – `THIRD-PARTY-LICENSES.md`.
- **G-5** Versionierung nach [Semantic Versioning](https://semver.org/lang/de/). Die Version steht an genau einer Stelle im Code.
- **G-6** Öffentliche Projekte stehen unter der [Unlicense](https://unlicense.org/), sofern der Steckbrief nichts anderes sagt. Lizenzen mitgelieferter Bibliotheken und Schriften (MIT, OFL …) bleiben davon unberührt und werden in `THIRD-PARTY-LICENSES.md` genannt.
- **G-18** Öffentliche Repos enthalten keine Anweisungsdateien für KI-Assistenten (`CLAUDE.md`, `AGENTS.md`, `.claude/` und Ähnliches). Was Menschen wie Assistenten über das Projekt wissen müssen, steht in der README, auch der Verweis auf diese Regeln. Lokale Anweisungen für Assistenten werden nicht eingecheckt; sie können zum Beispiel in `~/.claude/CLAUDE.md` stehen.
- **G-19** Mindestversion ist PHP 8.5. Der Server läuft immer mit einer Version, die noch Sicherheitsupdates bekommt ([Übersicht](https://www.php.net/supported-versions.php)); `composer.json` und CI nennen dieselbe Version wie der Server.

## Code-Stil

- **G-7** PHP wird objektorientiert geschrieben, jede Datei beginnt mit `declare(strict_types=1);`. Parameter, Rückgaben und Eigenschaften sind typisiert.
- **G-8** Es gelten [PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-4](https://www.php-fig.org/psr/psr-4/) und der [PER Coding Style](https://www.php-fig.org/per/coding-style/) (Nachfolger von PSR-12). Wo ein Projekt Logger, HTTP-Nachrichten oder Container braucht, richtet es sich nach PSR-3, PSR-7 und PSR-11.
- **G-9** Namen sind englisch. Klassen `StudlyCaps`, Methoden und Variablen `camelCase`, Konstanten `UPPER_SNAKE_CASE`, Datenbanktabellen und -spalten `snake_case`. Der Namespace folgt dem Muster `Vendor\Projekt\…`.
- **G-10** Kommentare erklären das Warum, nicht das Was. Jede Klasse hat einen Satz dazu, wofür sie da ist; jede nicht offensichtliche Entscheidung einen Kommentar an der Stelle, an der sie getroffen wird.

## Installation, Updates, Konfiguration

- **G-11** Jede Web-Anwendung, die bei der Installation Konfiguration oder ein erstes Konto braucht, hat ein geführtes Setup, das eine Installation auf einem Webhoster ohne CLI erlaubt. Beim ersten Aufruf erzeugt es einen Setup-Code, der nur per SFTP lesbar ist und eingegeben werden muss – sonst kann zwischen Deploy und Setup jeder die Instanz übernehmen. Nach erfolgreichem Setup sperrt sich die Setup-Route selbst.
- **G-12** Datenbankänderungen laufen über nummerierte Migrationen, ausführbar im Browser und per CLI. Im Browser nur für Admins, per POST mit CSRF-Token. Bereits ausgerollte Migrationen werden nie geändert, es gibt immer eine neue.
  - Vor jedem Lauf entsteht automatisch ein Backup. Schlägt es fehl, startet die Migration nicht.
  - Es läuft immer nur eine Migration gleichzeitig (Sperre).
  - Jede Migration läuft in einer eigenen Transaktion, wo die Datenbank das kann. MySQL und MariaDB können es bei Schemaänderungen nicht: `ALTER TABLE` und `CREATE TABLE` schreiben sofort fest. Solche Migrationen enthalten nur eine Schemaänderung und beschreiben, wie es nach einem Abbruch weitergeht.
  - Nach einem Fehler läuft keine weitere Migration und kein automatischer zweiter Versuch, bis der Zustand geklärt ist.
  - Spalten und Tabellen werden erst gelöscht, wenn kein ausgerollter Code sie mehr benutzt (`H-15`).
- **G-13** Konfiguration mit Defaults im Code: Fehlende Schlüssel fallen auf Defaults zurück, damit Updates keine Config-Anpassung erzwingen. Alltagseinstellungen liegen in der App, nicht in der Config-Datei. Für sicherheitskritische Werte (Schlüssel, Datenbankzugang, Domain, vertrauenswürdige Proxys, API-Zugangsdaten) gibt es keinen stillen Default: Sie werden beim Start auf Vorhandensein, Typ und Plausibilität geprüft. Fehlt einer oder ist er ungültig, bricht die App kontrolliert ab oder schaltet die betroffene Funktion ab und schreibt den Grund ins Log. Schalter wie der Debug-Modus haben immer den sicheren Wert als Default.
- **G-14** Die Config-Datei mit Zugangsdaten liegt außerhalb des Web-Roots und nie im Repo. Im Repo liegt eine `config.example.php` ohne echte Werte.

## Datenbank

- **G-15** SQLite: Die Datenbankdatei liegt außerhalb des Web-Roots, `PRAGMA foreign_keys = ON` und ein `busy_timeout` von mindestens 5 Sekunden sind gesetzt, Schreibtransaktionen sind kurz. Der Journal-Modus ist der Standard von SQLite (`DELETE`). WAL ist nur erlaubt, wenn beides nachgewiesen ist und im Steckbrief steht: Das Dateisystem ist lokal (auf Netzlaufwerken funktioniert WAL nicht), und die SQLite-Version enthält die Korrektur des [WAL-Reset-Fehlers](https://www.sqlite.org/wal.html), der Datenbanken beschädigen kann (ab 3.51.3, außerdem 3.50.7 und 3.44.6). Die Version zeigt `SELECT sqlite_version()`.
- **G-16** MySQL/MariaDB: Zeichensatz `utf8mb4`, Strict Mode, ein eigener Datenbanknutzer pro Projekt mit nur den nötigen Rechten.
- **G-17** PDO läuft mit `ERRMODE_EXCEPTION` und ohne emulierte Prepared Statements (`ATTR_EMULATE_PREPARES = false`).
- **G-20** Regeln, die auch bei gleichzeitigen Anfragen gelten müssen (ein Gutschein gilt einmal, ein Termin wird einmal vergeben, der letzte Admin bleibt), sichert die Datenbank ab: mit `UNIQUE`- und Fremdschlüssel-Constraints, Transaktionen und bedingten Updates (`UPDATE … WHERE used_at IS NULL`, danach die Zahl der geänderten Zeilen prüfen). „Erst lesen, dann schreiben“ ohne Absicherung reicht nicht.
- **G-21** Spalten, nach denen regelmäßig gesucht, sortiert oder verknüpft wird, haben einen Index. Er kommt mit der Migration, die die Abfrage nötig macht. Abfragen in Schleifen (N+1) werden vermieden.

## Architektur

- **A-1** SQL gibt es nur in Repositories, Logik ohne HTTP-Bezug in Services, Controller lesen den Request und geben eine Response zurück.
- **A-2** Ziel ist, dass neue Features ohne Umbau bestehenden Codes auskommen. Wo ein Feature einen Umbau erzwingt, kommt der Umbau als eigener Pull Request zuerst.
- **A-3** Alle Routen stehen an einem Ort. Jede Route liegt standardmäßig hinter dem Login und jede Zustandsänderung braucht ein CSRF-Token; Ausnahmen (öffentlich, Gast, API nach `S-15`, Webhook nach `API-10`) werden pro Route explizit markiert. Eine Route ohne Angabe ist damit geschützt, auch wenn sie jemand vergisst.
- **A-4** GET-Anfragen ändern nie fachlichen Zustand. In HTML-Oberflächen läuft Löschen, Abmelden, Umschalten und alles andere mit Wirkung per POST; APIs nutzen `POST`, `PUT`, `PATCH` und `DELETE` nach ihrer Bedeutung. Technische Nebenwirkungen eines GET sind erlaubt: Session anlegen, Log schreiben, Cache füllen, Setup-Code erzeugen (`G-11`).
- **A-5** In URLs ist die ID maßgeblich, der Slug nur Kosmetik. Fehlende, veraltete oder falsche Slugs leiten per 301 auf die korrekte URL um, damit Links dauerhaft gültig bleiben.
- **A-6** Asset-URLs tragen die App-Version, damit Browser nach einem Update keine alten Dateien aus dem Cache verwenden.
