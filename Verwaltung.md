# Verwaltung

Unter **„Verwaltung“** sichern Sie die Datenbank, ändern Einstellungen und richten Verbindungen zu anderen Diensten ein. Der Menüeintrag erscheint nur, wenn Sie als [Admin angemeldet](Admin-Login) sind.

![Verwaltung mit allen Bereichen](images/verwaltung.png)

---

## Datenbank

- **Datenbank herunterladen** – speichert eine Sicherung als `einsatztagebuch_backup.db`. Laden Sie regelmäßig eine herunter und bewahren Sie sie außerhalb des Servers auf.
- **Sicherung einspielen** – Datei auswählen (`.db` oder `.sqlite`) und auf **„Datenbank hochladen“** klicken.

> [!CAUTION]
> Beim Einspielen werden alle Einsätze, das Personal und die Drohnen durch den Stand der Datei ersetzt. Es gibt keine Rückfrage. Laden Sie vorher die aktuelle Datenbank herunter.

Die App prüft die Datei vor dem Ersetzen. Ist sie keine gültige Datenbank des Einsatztagebuchs, bleibt alles unverändert.

---

## Einstellungen

- **Name der Einheit** – steht in der Navigation und bei der Anmeldung. Mit **„Name speichern“** übernehmen.
- **Neues Admin-Passwort** – mit **„Passwort speichern“** übernehmen. Sie bleiben angemeldet, andere Admin-Geräte müssen sich neu anmelden.

Das Anmelde-Passwort lässt sich hier nicht ändern. Wie es geht, steht unter [Anmeldung (Login)](Anmeldung-Login).

---

## Verbindungen

- **Verbindung zum Flug- und Dienstbuch** – Personal, Drohnen und Flugstandorte kommen dann von dort, Flüge werden dorthin übertragen. Anleitung: [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration).
- **Verbindung zu UAV-BOS** – ordnet einem Einsatz eine Mission zu, trägt Flughöhen ins Protokoll ein und ergänzt das PDF um Drohnen, Flugbücher und Flugroute. Unter „Drohnen zuordnen“ verknüpfen Sie Ihre Drohnen mit den Geräten in UAV-BOS. Anleitung: [UAV-BOS](UAV-BOS).

**„Verbindung testen“** prüft jeweils die eingetragenen Werte, ohne sie zu speichern. Gespeicherte Schlüssel zeigt die App nicht mehr an. Bleibt das Feld leer, behält die App den gespeicherten Wert und verwendet ihn auch beim Test.

---

## Logo

Das Logo erscheint in der Navigation und bei der Anmeldung. Wählen Sie eine Datei (JPEG, PNG, GIF, SVG oder WebP) und klicken Sie auf **„Logo hochladen“**. Ein vorhandenes Logo wird ersetzt. Mit **„Logo löschen“** entfernen Sie es.

---

## Bibliotheken

**dompdf** erstellt die PDF-Protokolle, **phpqrcode** die QR-Codes. Daneben steht jeweils „Installiert“ oder „Fehlt“. Funktionieren PDF oder QR-Code nicht, klicken Sie auf **„Ausgewählte neu installieren“**. Der Server braucht dafür Zugriff auf GitHub.

---

## Updates

Zeigt die installierte Version. **„Update-Tool öffnen“** führt zum [Update](Updates), **„Changelog ansehen“** zum [Changelog](Changelog).

---

## Gefahrenbereich

**„Alle Einsätze löschen“** löscht nach einer Rückfrage alle Einsätze mit ihren Protokollen, auch einen laufenden. Personal und Drohnen bleiben erhalten. Das lässt sich nicht rückgängig machen: Laden Sie vorher die Datenbank herunter.

---

## Datei zu groß?

Wie groß hochgeladene Dateien sein dürfen, legt der Server mit `upload_max_filesize` und `post_max_size` in der PHP-Konfiguration fest. Ist eine Sicherung zu groß, erhöhen Sie beide Werte.

---
