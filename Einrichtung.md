# Einrichtung

Die Seite **„Einsatztagebuch einrichten“** erscheint beim ersten Aufruf der App automatisch. Sie füllen sie **einmal** aus. Sobald `config/config.php` existiert, ist die Seite gesperrt.

> [!IMPORTANT]
> Solange die Einrichtung nicht abgeschlossen ist, kann jeder sie ausfüllen, der die Adresse kennt. Führen Sie sie direkt nach der Installation durch.

---

## Voraussetzungen

- **PHP 7.4** oder neuer mit PDO, PDO_SQLITE, cURL, ZipArchive, DOM/XML und GD
- Die App liegt direkt im Hauptverzeichnis der Domain oder Subdomain, nicht in einem Unterordner.
- Der Webserver darf in den Programmordner schreiben. Dort entstehen `config/config.php` und die Ordner `lib/`, `uploads/`, `cache/`, `logs/` und `backups/`.

Die Installation Schritt für Schritt steht in der [README](https://github.com/denni95112/drohnen-einsatztagebuch#-schnellstart).

---

## 1. Bibliotheken herunterladen

Die App braucht **dompdf** für PDF-Protokolle und **phpqrcode** für QR-Codes. Fehlt eine davon, steht oben auf der Seite „Zuerst: Bibliotheken herunterladen“. Klicken Sie auf **„Bibliotheken herunterladen“**. Das kann einige Minuten dauern, danach lädt die Seite neu. Erst dann ist die Schaltfläche „App einrichten“ aktiv.

---

## 2. Angaben eintragen

| Bereich | Feld | Erklärung |
|---------|------|-----------|
| **Eure Einheit** | **Einheit**, **Ort** | Beides zusammen steht in der Navigation und bei der Anmeldung, z. B. „Drohnengruppe Musterstadt“. |
| | **Logo (optional)** | JPEG, PNG, GIF, SVG oder WebP. Die erlaubte Größe legt der Server fest, sie steht unter dem Feld. |
| **Passwörter** | **Anmelde-Passwort** | Gemeinsames Passwort für alle, die Einsätze dokumentieren. |
| | **Admin-Passwort** | Wer sich damit anmeldet, sieht auch Einsatzliste, Personal, Drohnen und Verwaltung. Wählen Sie ein anderes als das Anmelde-Passwort. |
| **Datenbank** | **Speicherort** | Vorschlag auswählen oder „Eigener Pfad“. |
| **Verbindung zum Flug- und Dienstbuch (optional)** | **Adresse**, **API-Token** | Siehe [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration). Das geht auch später in der [Verwaltung](Verwaltung). |

Klicken Sie danach auf **„App einrichten“**. Die App speichert die Angaben, legt die Datenbank an und öffnet die [Anmeldung](Anmeldung-Login).

---

## Speicherort der Datenbank

- **Außerhalb des Webverzeichnisses** liegt die Datenbank am sichersten, z. B. `/var/data/einsatzbuch.db` (Linux) oder `C:/data/einsatzbuch.db` (Windows). Legen Sie den Ordner **vor** der Einrichtung an und geben Sie dem Webserver Schreibrechte.
- `einsatzbuch.db` ohne weiteren Pfad liegt im Programmordner. Unter Apache schützt die mitgelieferte `.htaccess` die Datei, wenn `AllowOverride All` gesetzt ist. Für Nginx und IIS stehen die nötigen Regeln in der [README](https://github.com/denni95112/drohnen-einsatztagebuch#-sicherheit).
- **Prüfen Sie es**: Der Aufruf von `https://ihre-domain/einsatzbuch.db` darf keinen Download starten.
- **Meldung „Datenbankfehler: Konnte keine Verbindung zur Datenbank herstellen“** nach „App einrichten“: Der Webserver darf am gewählten Ort nicht schreiben. Korrigieren Sie die Schreibrechte und laden Sie die App neu. Für einen anderen Speicherort ändern Sie `database_path` in `config/config.php` oder löschen diese Datei und richten die App neu ein.

---

## Nächste Schritte

1. Mit dem Admin-Passwort [anmelden](Admin-Login).
2. [Personal](Personal-verwalten) und [Drohnen](Drohnen-verwalten) anlegen, sofern sie nicht aus dem Flug- und Dienstbuch kommen.
3. Optional [UAV-BOS](UAV-BOS) verbinden.
4. Den ersten [Einsatz starten](Neuer-Einsatz).

---

## Datenschutz

Nach der Einrichtung und nach jedem Update mit dem Update-Tool meldet die App den Projektnamen und die Versionsnummer an open-drone-tools.de. Einsatzdaten werden dabei nicht übertragen.

---
