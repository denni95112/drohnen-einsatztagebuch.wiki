# Updates

Das Drohnen-Einsatztagebuch bietet ein **integriertes Update-System**: Sie werden in der Kopfzeile über neue Versionen informiert und können als Administrator Updates direkt über die Weboberfläche einspielen.

---

## Benachrichtigung über neue Versionen

Wenn eine **neuere Version** der Anwendung auf GitHub verfügbar ist, erscheint in der **Kopfzeile** ein Hinweis (Glocke 🔔 und „Neu“). Details: [Kopfzeilen-Benachrichtigungen](Kopfzeilen-Benachrichtigungen).

- **Als Admin**: Ein Klick führt Sie zum **Update-Tool** innerhalb der Anwendung. Dort können Sie das Update durchführen.
- **Als normaler Nutzer**: Ein Klick öffnet die GitHub-Release-Seite in einem neuen Tab. Die eigentliche Installation muss ein Administrator vornehmen.

---

## Update durchführen (als Admin)

1. **Als [Admin anmelden](Admin-Login).**
2. Auf den **Update-Hinweis** in der Kopfzeile klicken **oder** direkt die Update-Seite aufrufen: `.../updater/updater_page.php`
3. Im Update-Tool auf **„Auf Updates prüfen“** klicken.
4. Wenn ein Update verfügbar ist: **„Jetzt aktualisieren“** wählen und den Anweisungen folgen.

Das System lädt die neue Version von GitHub herunter, entpackt sie und wendet sie auf die Installation an. Wichtige Dateien (z.B. Konfiguration, Datenbank, Uploads) werden in der Regel **nicht** überschrieben (Backup/Rollback-Optionen je nach Version).

---

## Wichtige Hinweise

- **Backup**: Vor größeren Updates wird empfohlen, die Datenbank (`config.php` und Datenbankpfad) und ggf. das gesamte Installationsverzeichnis zu sichern.
- **Berechtigungen**: Das Webserver-Benutzerkonto muss Schreibrechte auf das Projektverzeichnis haben, damit Dateien aktualisiert werden können.
- **Internet**: Für den Abruf der Releases wird eine Verbindung zur GitHub-API (bzw. zu den Release-Dateien) benötigt (cURL).
- **Nur Admins**: Das Update-Tool ist nur für Administratoren zugänglich.

---

## Manuelles Update

Falls das integrierte Update fehlschlägt oder Sie ohne Update-Tool arbeiten:

1. Aktuelle Version von GitHub herunterladen (Releases).
2. Datenbank und `config/config.php` sowie ggf. `uploads/` und `lib/` sichern.
3. Neue Dateien entpacken und in das Installationsverzeichnis kopieren – **ohne** config, Datenbank und Uploads zu überschreiben.
4. Prüfen, ob die Anwendung wieder korrekt läuft.

---
