# Betrieb: Hosting, Backup, Notfall

Auf Shared Hosting teilen sich Projekte oft einen Systemnutzer, temporäre Verzeichnisse und Ressourcen. Diese Regeln gehen mit den Grenzen um, die das setzt.

- [Hosting](#hosting)
- [Backup und Wiederherstellung](#backup-und-wiederherstellung)
- [Überwachung und Notfall](#überwachung-und-notfall)

## Hosting

- **B-1** Projekte werden so weit voneinander getrennt, wie der Hoster es erlaubt: eigener Systemnutzer oder eigener Hosting-Account. Läuft alles unter demselben Nutzer, kann eine gehackte Seite die Config aller anderen lesen. Bei hohem Schutzbedarf (`P-5`) ist die Trennung Pflicht; alte oder ungepflegte Software liegt nie unter demselben Nutzer wie ein solches Projekt.
- **B-2** Dateirechte sind so knapp wie möglich, Schreibrechte für alle (`0777`, `0666`) gibt es nie. Ausgangswerte: öffentliche Dateien `0644`, öffentliche Verzeichnisse `0755`, Config und Daten `0600`, private Verzeichnisse `0700`. Läuft PHP beim Hoster unter einem anderen Nutzer als SSH, werden die Werte angepasst. Die App schreibt nie in ihren eigenen Programmcode; technisch verhindern lässt sich das auf Shared Hosting meist nicht.
- **B-3** Sessions, temporäre Dateien und Caches liegen in einem eigenen, privaten Verzeichnis des Projekts außerhalb des Web-Roots, nie im gemeinsamen `/tmp` des Servers. Wer `session.save_path` ändert, sorgt auch für das Aufräumen alter Sessions. Jede App hat einen eigenen Namen für ihr Session-Cookie, temporäre Dateien haben zufällige Namen.
- **B-4** Vor der Inbetriebnahme und nach einem Umzug wird der Webspace geprüft, am laufenden System und nicht anhand der Dateien. Ein nicht erfüllter Punkt verhindert den Livegang oder steht als Abweichung im Steckbrief:
  - [ ] Das Document Root zeigt auf `/public`.
  - [ ] Die PHP-Version erfüllt `G-19`, die nötigen Erweiterungen sind da.
  - [ ] HTTPS funktioniert, HTTP leitet um, das Zertifikat erneuert sich automatisch.
  - [ ] Die `.htaccess` greift: Rewrites funktionieren, die Header aus `S-2` bis `S-5` kommen beim Aufruf an.
  - [ ] Config, Daten und `.git` sind über das Web nicht erreichbar, Verzeichnisse werden nicht aufgelistet.
  - [ ] Eine provozierte Fehlermeldung zeigt keine Details (`S-50`).
  - [ ] Sessions und temporäre Dateien liegen im eigenen Verzeichnis (`B-3`).
  - [ ] Bei SQLite: Dateisperren funktionieren, die Version ist bekannt (`G-15`).
  - [ ] Speicherplatz, Speicherlimit und Laufzeitlimit sind bekannt und stehen in der README.
  - [ ] Backup und Wiederherstellung sind getestet (`B-11`).
- **B-5** Alles, was Ressourcen verbraucht, hat eine Obergrenze: Zahl der Dateien pro Upload, Gesamtpixel von Bildern (vor dem Dekodieren geprüft, denn ein kleines JPEG kann im Speicher riesig werden), entpackte Größe und Dateizahl von Archiven, Größe von Exporten, Mails pro Stunde, Größe von Caches.
- **B-6** Cronjobs laufen per CLI. Eine Sperre verhindert parallele Läufe, eine Höchstlaufzeit hängende. Fehler werden gemeldet. Ein zweiter Lauf erzeugt keine doppelten Mails, Buchungen oder Daten. Bietet der Hoster nur Cronjobs per URL an, braucht der Aufruf ein eigenes geheimes Token (im Header, wo es geht) und ein Rate-Limit; das steht als Abweichung im Steckbrief.

## Backup und Wiederherstellung

Diese Regeln gelten für jedes Projekt, das auf dem Server Daten speichert, die nicht im Repo liegen.

- **B-7** Backups laufen automatisch und regelmäßig, unabhängig von Deployments und Migrationen (`G-12`). Sie enthalten alles, was im Repo fehlt: Datenbank, Uploads und Config. Wie oft sie laufen, richtet sich danach, wie viel Datenverlust verkraftbar ist; das steht im Steckbrief.
- **B-8** Mindestens eine Kopie liegt getrennt vom Hosting-Account, mit anderen Zugangsdaten. Wohin sie geht, legt der Steckbrief fest. Außerhalb des Servers sind Backups mit personenbezogenen Daten oder Zugangsdaten verschlüsselt. Der Schlüssel liegt nicht nur auf dem Server und nicht neben dem Backup.
- **B-9** Backups sind in sich stimmig. Eine laufende SQLite-Datenbank wird nie einfach kopiert, sondern mit `VACUUM INTO` oder der Backup-Funktion von SQLite gesichert, MySQL in einer Transaktion mit konsistentem Stand.
- **B-10** Backups haben eine Aufbewahrungsfrist und werden danach automatisch gelöscht. Gelöschte Nutzerdaten verschwinden damit spätestens nach dieser Frist auch aus den Backups (`D-7`, `D-8`). Nach einer Wiederherstellung werden inzwischen verlangte Löschungen erneut ausgeführt.
- **B-11** Ein Backup gilt erst als eingerichtet, wenn eine Wiederherstellung getestet ist. Der Test läuft in einer getrennten Umgebung, wird einmal im Jahr und nach größeren Umbauten wiederholt, und sein Datum steht im Steckbrief. Die Schritte stehen in der README.
- **B-12** Ein fehlgeschlagenes oder ausgebliebenes Backup löst eine Benachrichtigung aus.

## Überwachung und Notfall

- **B-13** Live-Projekte werden laufend von außen auf Erreichbarkeit geprüft, über dieselbe Health-URL wie beim Deployment (`H-14`). Die URL antwortet mit `200`, wenn App und Datenbank funktionieren, und verrät keine Versionen, Pfade oder Fehlerdetails.
- **B-14** Bei einem Sicherheitsvorfall gilt diese Reihenfolge:
  1. Eindämmen: betroffene Funktion oder Seite abschalten, Schlüssel sperren (`S-47`), alle Sitzungen beenden (`S-10`).
  2. Spuren sichern: Logs und den aktuellen Stand kopieren, bevor etwas überschrieben wird.
  3. Klären, ob personenbezogene Daten betroffen sind. Falls ja, beginnt mit dem Bekanntwerden die Frist von 72 Stunden für die Meldung an die Aufsichtsbehörde ([Art. 33 DSGVO](https://dsgvo-gesetz.de/art-33-dsgvo/)). Das entscheide und erledige ich.
  4. Lücke schließen, sauberen Stand aus Repo und geprüftem Backup einspielen, neue Zugangsdaten setzen.
  5. Ursache und Folgen festhalten, mit Test gegen die Wiederholung (`Q-5`).
