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

- Name der Einheit und Ihr Logo (aus der [Verwaltung](Verwaltung))
- Art des Einsatzes, Adresse, Einsatznummer, Koordinaten
- Beginn, Ende und Dauer
- Gruppenführer und dokumentierende Person
- Anwesendes Personal
- Protokoll: alle Einträge mit Nummer und Uhrzeit, der älteste zuerst. Geht der Einsatz über Mitternacht, steht das Datum dazwischen
- Unten auf jeder Seite: Einsatznummer, Erstellungszeit und Seitenzahl

Läuft der Einsatz noch, ist der Bericht als **vorläufig** gekennzeichnet. Leere Angaben fehlen im Bericht.

Ist dem Einsatz eine UAV-BOS-Mission zugeordnet, folgen Missionsdaten, eingesetzte Drohnen, Flugroute und Flugbücher, siehe [UAV-BOS](UAV-BOS).

<img src="images/pdf-uavbos.png" alt="Flugroute und Flugbücher im Einsatzbericht" width="500">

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
