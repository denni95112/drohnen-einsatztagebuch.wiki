# Lese-Modus und QR-Code

Im **Lese-Modus** verfolgen Einsatzkräfte das Protokoll eines Einsatzes **ohne Anmeldung**, z. B. am eigenen Smartphone. Sie öffnen ihn über einen QR-Code oder einen Link.

---

## QR-Code und Link weitergeben

Auf der [Startseite](Startseite) steht der Bereich **„Mitlesen ohne Anmeldung“**, sobald es einen Einsatz gibt.

![QR-Code und Link zum Lese-Modus](images/lese-modus-qr.png)

- **QR-Code** mit dem Smartphone scannen lassen.
- **Link kopieren**: kopiert den Link, z. B. für eine Nachricht.
- **Lese-Modus öffnen**: zeigt die Ansicht auf Ihrem Gerät.

QR-Code und Link gehören zum **zuletzt gestarteten Einsatz**. Für ältere Einsätze zeigt die App keinen Link mehr an; ein früher weitergegebener funktioniert weiter.

---

## Was sehen Mitlesende?

![Lese-Modus eines laufenden Einsatzes](images/lese-modus.png)

- Art des Einsatzes, Einsatznummer und Status („Einsatz läuft“ mit Einsatzdauer oder „Abgeschlossen“)
- Alle Protokolleinträge mit Uhrzeit und Nummer, wahlweise „Neueste zuerst“ oder „Älteste zuerst“

Die Ansicht aktualisiert sich **alle 10 Sekunden**. Reißt die Verbindung ab, erscheint ein Hinweis, von wann der angezeigte Stand ist. Für die Nacht gibt es die **„Dunkle Ansicht“**.

<img src="images/handy-lese-modus-dunkel.png" alt="Lese-Modus am Handy in dunkler Ansicht" width="300">

Mitlesende können nichts ändern oder eintragen und haben keinen Zugriff auf PDF, Stammdaten oder andere Einsätze. Die Einträge enthalten aber Namen, z. B. von Piloten.

---

## Sicherheit

- **Ein Link, ein Einsatz**: Jeder Link enthält ein eigenes Token und öffnet nur seinen Einsatz. Mit einer anderen Einsatz-ID funktioniert er nicht.
- **Kein Ablaufdatum**: Der Link gilt auch nach Einsatzende. Wer ihn hat, kann das Protokoll lesen. Geben Sie ihn nur an berechtigte Personen weiter.
- **Alle Links sperren**: Ändern Sie in der Datei `config/config.php` auf dem Server den Wert `read_token` in eine neue, lange Zufallszeichenfolge. Damit werden alle bisherigen Links ungültig. Ein einzelner Link lässt sich nicht sperren.
- **HTTPS**: Betreiben Sie die Anwendung über HTTPS, damit der Link nicht unverschlüsselt übertragen wird.

> [!IMPORTANT]
> Lese-Links und QR-Codes aus Version 1.1.4 und älter sind seit Version 1.1.5 ungültig. Geben Sie den neuen QR-Code von der Startseite weiter. Links lassen sich nicht mehr von Hand zusammensetzen.

---

## Wenn etwas nicht klappt

| Meldung oder Problem | Lösung |
|----------------------|--------|
| **Mitlesen nicht möglich** (Link ungültig) | Den aktuellen QR-Code auf der Startseite scannen. |
| **Der QR-Code wird nicht angezeigt** | Als Admin unter [„Verwaltung“](Verwaltung) → „Bibliotheken“ phpqrcode neu installieren. Auf dem Server muss die PHP-Erweiterung **GD** aktiv sein. Der Link funktioniert auch ohne QR-Code. |
| **Das Handy erreicht die Seite nicht** | Der Link enthält die Adresse, mit der Sie die App gerade geöffnet haben. Öffnen Sie die App über eine Adresse, die auch das Handy erreicht, also nicht über `localhost`. |

---
