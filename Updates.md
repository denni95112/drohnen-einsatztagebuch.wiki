# Updates

Admins installieren neue Versionen mit dem **Update-Tool** direkt in der App.

> [!WARNING]
> **Vor dem Update von Version 1.1.5 oder älter unbedingt lesen:** Der Updater bis 1.1.4 löscht Dateien, die nicht zum Release gehören. Liegt die Datenbank im Programmordner (z. B. `einsatzbuch.db`), **wird sie beim Update gelöscht**. Auch die `.htaccess` wird gelöscht, danach ist die App unter Apache nicht mehr erreichbar. Der Updater von 1.1.5 löscht Programmdateien, wenn das Release auf dem Server nicht vollständig entpackt wurde.
>
> So geht es sicher:
> 1. Als Admin auf der Startseite „Administration“ (ab 1.1.5 „Verwaltung“) öffnen, die Datenbank herunterladen und aufbewahren.
> 2. Die Datei `updater/updater.php` auf dem Server durch die Datei aus dem [neuen Release](https://github.com/denni95112/drohnen-einsatztagebuch/releases/latest) ersetzen. Sie liegt dort in „Source code (zip)“.
> 3. Erst danach das Update starten.
>
> Der Updater ab Version 1.1.6 hat diese Fehler nicht mehr. Der Updater bis 1.1.4 ersetzt sich aber **nicht selbst**: Haben Sie damit ohne Schritt 2 aktualisiert, ersetzen Sie `updater/updater.php` nachträglich, bevor Sie das nächste Update starten.

---

## Was ändert sich mit Version 1.1.5?

- **Neu anmelden**: Nach dem Update müssen sich alle einmal neu [anmelden](Anmeldung-Login). Die Passwörter bleiben gleich.
- **Lese-Links neu teilen**: Früher geteilte Lese-Links und QR-Codes sind ungültig. Jeder neue Link öffnet nur noch seinen Einsatz. Siehe [Lese-Modus und QR-Code](Lese-Modus-QR-Code).
- **Abgeschlossene Einsätze** lassen sich nicht mehr ändern, außer der Einsatznummer.

---

## Neue Version erkennen

Gibt es eine neuere Version, steht im Menü **„Version … verfügbar“**. Als Admin öffnen Sie damit das Update-Tool, als Nutzer das Release auf GitHub. Siehe [Hinweise im Menü](Kopfzeilen-Benachrichtigungen).

---

## Update durchführen

1. Als [Admin anmelden](Admin-Login) und unter **[„Verwaltung“](Verwaltung)** die **Datenbank herunterladen**.
2. Im Bereich „Updates“ auf **„Update-Tool öffnen“** klicken. Es sucht sofort nach einer neuen Version. **„Auf Updates prüfen“** wiederholt die Suche, höchstens einmal pro Minute.
3. Gibt es eine neue Version, stehen dort die Änderungen. Klicken Sie auf **„Jetzt aktualisieren“** und bestätigen Sie die Rückfrage.
4. Lassen Sie die Seite offen, bis **„Update abgeschlossen“** erscheint. Das kann einige Minuten dauern.
5. Klicken Sie auf **„Seite neu laden“**.

Starten Sie kein Update während eines laufenden Einsatzes.

---

## Was passiert mit meinen Daten?

- **Datenbank, Konfiguration, Logo und Bibliotheken** bleiben erhalten.
- **Programmdateien** werden ersetzt, auch die `.htaccess`. Eigene Änderungen daran müssen Sie danach neu eintragen.
- **Backup**: Vor jedem Update sichert die App die Programmdateien, Konfiguration, hochgeladene Dateien und Bibliotheken im Ordner `backups/`. Die **Datenbank** ist nur enthalten, wenn sie im Unterordner `db/` liegt. Laden Sie sie deshalb vorher herunter.
- **Fehlschlag**: Die App stellt den alten Stand wieder her. Ein neuer Versuch ist nach 5 Minuten möglich.

---

## Voraussetzungen

- Die PHP-Erweiterung **zip**. Fehlt sie, zeigt das Update-Tool eine Anleitung zur Installation.
- Der Webserver darf in den Programmordner schreiben.
- Der Server erreicht `api.github.com` und `github.com`.
- Meldet das Update-Tool einen Zertifikatsfehler (z. B. PHP unter Windows), legen Sie die Datei [cacert.pem](https://curl.se/ca/cacert.pem) in den Programmordner.

Der Ablauf wird in `logs/updater.log` protokolliert.

---

## Wenn es nicht klappt

| Problem | Lösung |
|---------|--------|
| **App nach dem Update nicht erreichbar**, z. B. „View file not found“ | Es fehlen Programmdateien. Spielen Sie die Version [von Hand](#manuelles-update) noch einmal ein. Ihre Daten bleiben erhalten |
| **„Das Release konnte nicht vollständig entpackt werden“** | Auf dem Server fehlt Speicherplatz, auch im temporären Ordner von PHP. An der App wurde nichts geändert |

---

## Manuelles Update

Falls das Update-Tool nicht funktioniert:

1. Datenbank, `config/`, `uploads/` und `lib/` sichern.
2. Die neue Version bei den [Releases auf GitHub](https://github.com/denni95112/drohnen-einsatztagebuch/releases) als „Source code (zip)“ herunterladen und entpacken.
3. Den Inhalt des entpackten Ordners in den Programmordner kopieren und vorhandene Dateien ersetzen, auch die `.htaccess`. Nichts vorher löschen: Datenbank, `config/config.php`, `uploads/` und `lib/` sind im ZIP nicht enthalten.
4. App öffnen und unten auf der Seite die Versionsnummer prüfen.

---
