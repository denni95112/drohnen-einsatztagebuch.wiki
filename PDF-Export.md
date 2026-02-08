# PDF-Export

Das Drohnen-Einsatztagebuch kann **Einsatzberichte als PDF** erzeugen und zum Download anbieten.

---

## Wann wird ein PDF erzeugt?

1. **Beim Abschließen eines Einsatzes**  
   Auf der [Dokumentation](Dokumentation)-Seite: Wenn Sie auf **„Einsatz abschließen“** klicken, wird automatisch ein PDF-Bericht generiert und zum Download angeboten. Der Einsatz wird mit Endzeit abgeschlossen.

2. **Aus der Einsatzliste**  
   In der [Einsatzliste](Einsatzliste) (nur für Admins) steht pro Einsatz ein Link **„PDF herunterladen“**. Ein Klick darauf lädt den Bericht für diesen Einsatz als PDF.

3. **API**  
   Über die API kann ein PDF abgerufen werden: `GET /api/v1/einsatz/{id}/pdf` (mit gültiger Authentifizierung).

---

## Inhalt des PDF-Berichts

Der Bericht enthält in der Regel:

- Einsatznummer, Adresse, Einsatzart
- Zeitraum (Startzeit, Endzeit)
- Gruppenführer, dokumentierende Person
- Anwesendes Personal
- Chronologische Dokumentation (Einträge und Quick Actions mit Zeitstempel)

Das genaue Layout hängt von der jeweiligen Version der Anwendung ab.

---

## Voraussetzungen

- Die **dompdf**-Bibliothek muss installiert sein. Sie wird bei der [Einrichtung](Einrichtung) angeboten (Download im Setup). Ohne dompdf kann kein PDF erzeugt werden.
- Für die Einsatzliste bzw. API ist ein gültiger Login bzw. Admin-Login nötig.

---

## Hinweise

- **Speichern**: Nach dem Download können Sie die PDF-Datei lokal speichern oder archivieren.
- **Lese-Modus**: Zum Teilen der Dokumentation ohne Login eignet sich der [Lese-Modus und QR-Code](Lese-Modus-QR-Code); für offizielle Berichte ist der PDF-Export gedacht.

---
