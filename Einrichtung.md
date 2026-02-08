# Einrichtung

Die **Einrichtung** erscheint automatisch, wenn die Anwendung zum ersten Mal gestartet wird und noch keine Konfiguration vorhanden ist. Sie müssen sie nur **einmal** durchführen.

---

## Wann wird die Einrichtung angezeigt?

- Beim ersten Start der Anwendung (z.B. Aufruf von `public/index.php` oder der konfigurierten Start-URL)
- Wenn die Konfigurationsdatei `config/config.php` noch nicht existiert

Falls benötigte Bibliotheken (dompdf, phpqrcode) fehlen, werden diese zuerst im Setup angeboten – Sie können sie direkt herunterladen und installieren, bevor Sie die Konfiguration abschließen.

---

## Welche Angaben sind nötig?

| Feld | Erklärung |
|------|-----------|
| **Einheit** | Bezeichnung Ihrer Einheit (z.B. Feuerwehr, Drohnengruppe). Wird für Berichte und Anzeige genutzt. |
| **Ort** | Ort Ihrer Einheit. |
| **Passwort für Login** | Das gemeinsame Passwort für alle Nutzer zum Einloggen. |
| **Passwort für Admin Login** | Separates Passwort für erweiterte Funktionen (Einsatzliste, Administration, Updates). |
| **Datenbank-Pfad** | Wo die SQLite-Datenbank gespeichert werden soll. Es werden empfohlene Pfade angeboten; ein eigener Pfad ist möglich (Option „Eigener Pfad…“). |
| **Dashboard-Integration (optional)** | **API-Basis-URL**: URL Ihres Drohnen-Flug-und-Dienstbuchs (z.B. `https://mein-server.de/flug-dienstbuch`). Wenn leer, wird keine Integration genutzt. **API-Token**: Optional; kann später in der Administration gesetzt werden. Token erzeugen Sie im Flug-Dienstbuch unter Admin → API-Tokens. |
| **Logo (optional)** | Bild, das links neben dem Titel in der Navigation angezeigt wird. Erlaubt: JPEG, PNG, GIF, SVG, WebP (max. 5 MB). |

---

## Tipps zur Einrichtung

- **Datenbank-Pfad**: Speichern Sie die Datenbank idealerweise **außerhalb** des öffentlich zugänglichen Web-Verzeichnisses (z.B. unter `/var/data/einsatzbuch.db` unter Linux). Der Standardpfad im Projektordner ist weniger sicher.
- **Admin-Passwort**: Merken Sie sich das Admin-Passwort – Sie brauchen es für Einsatzliste, Administration und Updates.
- **Dashboard-Integration**: Wenn Sie das Drohnen-Flug-und-Dienstbuch parallel nutzen, können Sie hier die API-URL und optional den Token eintragen. Dann werden Piloten, Drohnen und Flugstandorte vom Dashboard geladen und Flüge dorthin übertragen.
- **Bibliotheken**: Wenn dompdf oder phpqrcode fehlen, müssen Sie diese zuerst über den im Setup angebotenen Download installieren, bevor der Button „Konfiguration abschließen“ aktiv wird.

Nach dem Absenden des Formulars wird die Konfiguration gespeichert und die Datenbank eingerichtet. Danach können Sie sich mit dem Login-Passwort anmelden.

---
