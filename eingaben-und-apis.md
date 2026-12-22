# Eingaben, APIs und ausgehende Anfragen

## Eingaben validieren

Als Eingabe zählt alles, was von außen kommt: Formularfelder, Query-Parameter, Header, Cookies, JSON-Bodys, hochgeladene Dateien, Antworten fremder Dienste.

- **E-1** Validiert wird immer auf dem Server. Prüfungen im Browser sind Komfort, kein Schutz.
- **E-2** Typen werden explizit geprüft. Ein Feld, das Text erwartet, lehnt Arrays und andere Typen mit einer klaren Fehlermeldung ab, statt „Array“ zu speichern.
- **E-3** Jedes Feld hat eine Höchstlänge, jede Liste eine Höchstzahl an Einträgen, jede Anfrage eine Höchstgröße.
- **E-4** Erlaubt ist, was auf der Liste steht (Whitelist). Auswahlfelder, Status, Sortierung und Ähnliches werden gegen die festen erlaubten Werte geprüft, nicht gegen eine Liste verbotener.
- **E-5** Texteingaben werden auf gültiges UTF-8 geprüft, bevor sie in die Datenbank gehen. Sonst scheitern später JSON-Ausgaben und Exporte dauerhaft an einem einzigen kaputten Datensatz. Steuerzeichen außer Zeilenumbruch und Tabulator werden abgelehnt.
- **E-6** Es werden nur die Felder übernommen, die das Formular vorsieht. Request-Daten werden nie als Ganzes in ein Objekt oder einen Datensatz geschrieben – sonst setzt ein zusätzliches Feld wie `role=admin` Rechte.
- **E-7** Zahlen und Zeitpunkte haben Plausibilitätsgrenzen (z. B. Zeitpunkte zwischen 2000 und morgen). Formate, die doppeldeutig sind (achtstellige Zahl: Datum oder Unix-Zeit?), werden eindeutig aufgelöst.
- **E-8** E-Mail-Adressen werden mit `filter_var(…, FILTER_VALIDATE_EMAIL)` geprüft, URLs zusätzlich auf Schema `http`/`https` (`S-21`).
- **E-9** Validierungsfehler (`422`) sagen, welche Felder in welcher Form angekommen sind – Feldnamen und Typen, nie Inhalte. Das macht falsch verdrahtete Clients (z. B. Kurzbefehle) sofort auffindbar.
- **E-10** Eingaben werden so gespeichert, wie sie kamen, und bei der Ausgabe escaped (`S-19`). Es wird nicht beim Speichern „bereinigt“.
- **E-15** Exporte werden für ihr Zielformat gesichert. In CSV-Dateien bekommen Texte, die mit `=`, `+`, `-`, `@`, Tabulator oder Wagenrücklauf beginnen, ein vorangestelltes `'`, sonst führt eine Tabellenkalkulation sie als Formel aus. Echte Zahlen sind ausgenommen.

## Öffentliche Formulare

Für Formulare, die ohne Login erreichbar sind: Kontakt, Registrierung, Kommentare, Passwort-Reset.

- **E-11** Schutz vor ungewollten Einsendungen ohne fremde Dienste, kein Captcha von Dritten (`D-1`):
  - **Honeypot:** ein verstecktes Feld, das Menschen und Autofill nicht ausfüllen: neutraler Name (nicht `email`, `phone` oder `website`), `autocomplete="off"`, `tabindex="-1"`, für Screenreader ausgeblendet.
  - **Zeitfalle:** Der Zeitpunkt des Formularaufrufs steht signiert im Formular. Wer schneller als 3 Sekunden absendet, sieht das ausgefüllte Formular mit der Bitte, es noch einmal abzusenden. Die Zeitfalle verwirft nie etwas, denn mit Autofill sind auch Menschen so schnell.
  - **Rate-Limit** pro IP (`D-6`) mit sichtbarer Meldung.
- **E-12** Was in E-Mail-Header wandert (Absendername, Betreff, Reply-To), darf keine Zeilenumbrüche enthalten. Der Absender einer vom Server verschickten Mail ist immer eine eigene Adresse; die Adresse des Besuchers steht höchstens im `Reply-To`.
- **E-13** Öffentliche Formulare verschicken keine Mails an frei eingebbare Adressen mit frei eingebbarem Inhalt – sonst wird das Formular zur Spam-Schleuder.
- **E-14** Nur ein ausgefülltes Honeypot-Feld führt zu derselben Erfolgsmeldung wie eine echte Einsendung, ohne dass etwas verschickt wird. Speichert das Projekt Einsendungen, landen diese als Spam markiert für 30 Tage in einer eigenen Liste, sonst werden sie gezählt und verworfen. Bei jedem anderen Verdacht erfährt der Absender, dass seine Nachricht nicht angekommen ist.

## Eigene APIs

- **API-1** Jeder Endpunkt verlangt Authentifizierung, außer er ist in der Routenliste ausdrücklich als öffentlich markiert (`A-3`). Für Tokens gelten `S-40` und `S-41`.
- **API-2** Tokens stehen im `Authorization`-Header, nie in der URL. Wo ein Projekt mehrere Tokens kennt, haben sie Rechte-Bereiche (z. B. nur lesen), und jeder Token gehört zu einem Nutzer, dessen Rechte er nie übersteigt (`S-32`).
- **API-3** Der Pfad trägt die Version (`/api/v1/…`). Bestehende Versionen ändern ihr Verhalten nicht inkompatibel.
- **API-4** Endpunkte, die JSON erwarten, lehnen andere `Content-Type`-Werte mit `415` ab. Antworten sind immer JSON mit `Content-Type: application/json; charset=utf-8`.
- **API-5** Fehler haben ein einheitliches Format (Statuscode, maschinenlesbarer Code, Meldung, bei `422` die Felder nach `E-9`). Statuscodes werden sauber genutzt: `401` nicht angemeldet, `403` keine Berechtigung, `404` nicht vorhanden oder nicht sichtbar (`S-33`), `422` ungültige Eingabe, `429` Rate-Limit.
- **API-6** CORS ist standardmäßig geschlossen. Wird es gebraucht, steht dort eine feste Liste erlaubter Origins – nie `*` zusammen mit Credentials.
- **API-7** Listen sind paginiert, die Seitengröße hat eine Obergrenze. Jeder Endpunkt hat ein Rate-Limit; `429`-Antworten nennen im `Retry-After`-Header, wann es weitergeht.
- **API-8** Antworten enthalten nur die Felder, die der Client braucht – nie ganze Datensätze mit Passwort-Hashes, Tokens oder internen Feldern.
- **API-9** Die API ist in der README dokumentiert: Endpunkte, Parameter, Beispiel-Anfrage und -Antwort, Fehlercodes.

### Eingehende Webhooks

- **API-10** Webhooks werden nach dem dokumentierten Verfahren des Anbieters geprüft, bevor irgendetwas verarbeitet wird: Signatur über den unveränderten Request-Body, Vergleich mit `hash_equals`, Zeitstempel, falls vorhanden. Sie sind in der Routenliste als Webhook markiert und brauchen deshalb kein CSRF-Token; ohne gültige Signatur endet die Anfrage mit `401`.
- **API-11** Jedes Ereignis wirkt genau einmal: Die Ereignis-ID wird mit `UNIQUE`-Constraint gespeichert, eine zweite Zustellung wird bestätigt und nicht noch einmal ausgeführt. Der Code verlässt sich nicht auf die Reihenfolge. Preise, Rollen und Zahlungsstatus kommen aus eigenen Daten oder einer Rückfrage beim Anbieter.
- **API-12** Anfragen, deren Wiederholung schadet (Zahlung, Buchung, Mailversand, Import), erkennen Wiederholungen, zum Beispiel über einen Idempotenz-Schlüssel (`G-20`).

## Ausgehende Anfragen

- **O-1** Ausgehende Anfragen laufen nur über HTTPS, mit geprüftem Zertifikat. Weiterleitungen werden nur per HTTPS und nur begrenzt oft gefolgt.
- **O-2** Jede Anfrage hat ein Timeout für Verbindung und Antwort sowie eine Höchstgröße für die Antwort.
- **O-3** API-Keys gehen im Header mit, nie in der URL (sonst landen sie in Logs und Fehlermeldungen), und werden nie an einen anderen Host geschickt, auch nicht bei Redirects.
- **O-4** Vom Nutzer konfigurierbare Endpunkte dürfen nicht auf interne Adressen zeigen (SSRF): Der Hostname wird aufgelöst, private, Loopback- und Link-Local-Adressen werden abgelehnt, und die Verbindung geht an genau die geprüfte Adresse. Das gilt für IPv4 und IPv6. Automatische Weiterleitungen sind bei solchen Zielen abgeschaltet; folgt die App ihnen doch, wird jeder Schritt wie eine neue Anfrage geprüft.
- **O-5** Antworten fremder Dienste sind Eingaben und werden wie solche geprüft (`E-2` bis `E-5`).
- **O-6** Fair Use gegenüber fremden Diensten: Alle Anfragen laufen über den Server, tragen einen User-Agent mit Version und Kontaktadresse, werden mit TTL gecacht, wo die Antwort sich dafür eignet, und wo nötig gedrosselt. Antworten mit persönlichen Daten landen nie in einem gemeinsamen Cache.
- **O-7** Fallback-Ketten haben ein Gesamt-Zeitbudget pro Request. Ein ausgefallener Dienst wird eine Zeit lang übersprungen, aber erst nach mehreren Komplettausfällen – ein einzelner Timeout sperrt nichts.
- **O-8** Kostenpflichtige Dienste (KI, SMS, Karten) haben beim Anbieter ein Ausgabenlimit oder, wo es das nicht gibt, eine Budgetwarnung. Endpunkte, die sie auslösen, haben ein eigenes Rate-Limit pro Nutzer und eine Obergrenze pro Tag für die ganze App.
