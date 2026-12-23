# PDF-Export

Das Drohnen-Einsatztagebuch erstellt zu jedem Einsatz einen **Einsatzbericht als PDF**, während des Einsatzes und nach dem Abschluss.

---

## PDF herunterladen

1. **In der Dokumentation**  
   Unten auf der Seite [Dokumentation](Dokumentation) auf **„PDF erstellen“** klicken. Das können alle angemeldeten Nutzer.

2. **Aus der Einsatzliste**  
   In der [Einsatzliste](Einsatzliste) beim gewünschten Einsatz auf **„PDF“** klicken (nur für Admins).

3. **API**  
   `GET /api/v1/einsatz/{id}/pdf` (nur mit gültiger Anmeldung).

Beim Abschließen eines Einsatzes entsteht kein PDF. Laden Sie es danach mit „PDF erstellen“ herunter, damit Einsatzende und alle Einträge enthalten sind.

---

## Inhalt des PDF-Berichts

<img src="images/pdf-bericht.png" alt="Erste Seite eines Einsatzberichts" width="500">

- Name der Einheit
- Einsatznummer, Adresse, GPS-Koordinaten und Art des Einsatzes
- Gruppenführer und dokumentierende Person
- Beginn und Ende (bei laufenden Einsätzen ist das Ende leer)
- Anwesendes Personal
- Dokumentation: alle Protokolleinträge mit Nummer und Zeitpunkt, der älteste zuerst

Ist dem Einsatz eine UAV-BOS-Mission zugeordnet, folgen Missionsdaten, eingesetzte Drohnen, Flugroute und Flugbücher, siehe [UAV-BOS](UAV-BOS).

---

## Voraussetzungen

- Die Bibliothek **dompdf** muss installiert sein. Das geht bei der [Einrichtung](Einrichtung) oder später unter [„Verwaltung“](Verwaltung) → „Bibliotheken“.
- Auf dem Server müssen die PHP-Erweiterungen **mbstring** und **dom** aktiv sein.

Fehlt etwas davon, erscheint auf der Seite [Dokumentation](Dokumentation) eine Meldung mit dem Grund.

---

## Hinweise

- **Nicht gespeichert**: Die App erstellt das PDF bei jedem Klick neu und legt es nicht ab. Bewahren Sie den Bericht selbst auf.
- **Lese-Modus**: Zum Mitlesen ohne Anmeldung gibt es den [Lese-Modus](Lese-Modus-QR-Code).

---
