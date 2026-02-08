# Dashboard-Integration

Die **Dashboard-Integration** verbindet das Drohnen-Einsatztagebuch mit dem **[Drohnen-Flug-und-Dienstbuch](https://github.com/denni95112/drohnen-flug-und-dienstbuch)**. Wenn aktiviert, werden Piloten, Drohnen und Flugstandorte vom Flug-Dienstbuch geladen, und Flüge können dorthin übertragen werden.

---

## Was bringt die Integration?

| Funktion | Beschreibung |
|---------|--------------|
| **Personal/Piloten** | Die Piloten aus dem Flug-Dienstbuch erscheinen im Einsatztagebuch als Personal (Gruppenführer, dokumentierende Person, anwesendes Personal). Keine doppelte Pflege. |
| **Drohnen** | Die Drohnen aus dem Flug-Dienstbuch stehen in der Einsatzdokumentation (Quick Actions) zur Auswahl. |
| **Flugstandorte** | Flugstandorte können vom Flug-Dienstbuch genutzt werden (z.B. für Flug-Übernahme in die Dokumentation). |
| **Flugdaten** | Flüge können vom Einsatztagebuch an das Flug-Dienstbuch über die API übermittelt werden. |

---

## Voraussetzungen

- Eine lauffähige Installation des **Drohnen-Flug-und-Dienstbuchs** mit erreichbarer URL.
- Im Flug-Dienstbuch: **API-Token** erzeugen (Administration → API-Tokens). Ohne Token ist die API-Authentifizierung nicht möglich.

---

## Einrichtung im Einsatztagebuch

### Bei der Ersteinrichtung

Unter [Einrichtung](Einrichtung) können Sie optional angeben:

- **API-Basis-URL (Flug-Dienstbuch)** – z.B. `https://mein-server.de/flug-dienstbuch`
- **API-Token** – Der Token aus dem Flug-Dienstbuch (Admin → API-Tokens). Kann auch später in der Administration gesetzt werden.

### Nachträglich in der Administration

1. Als [Admin](Admin-Login) anmelden.
2. **Administration** öffnen.
3. Im Bereich **Dashboard-Integration** die **API-Basis-URL** und den **API-Token** eintragen und speichern.
4. Optional: Verbindung mit **„Verbindung testen“** prüfen.

---

## Wo wird die Integration sichtbar?

- **[Personal verwalten](Personal-verwalten)** – Zeigt Hinweis „Daten werden vom Flug-Dienstbuch per API bereitgestellt“. Bearbeitung nur im Flug-Dienstbuch.
- **[Drohnen verwalten](Drohnen-verwalten)** – Gleicher Hinweis; Drohnen kommen aus dem Flug-Dienstbuch.
- **[Neuer Einsatz](Neuer-Einsatz)** und **[Dokumentation](Dokumentation)** – Personal- und Drohnenauswahl nutzt die API-Daten. Flüge können an das Dashboard übertragen werden (je nach Implementierung).

---

## Verbindung testen

In der Administration gibt es in der Regel eine Schaltfläche **„Verbindung testen“**. Sie prüft, ob die API-URL und der Token gültig sind und das Flug-Dienstbuch erreichbar ist. Bei Fehlern prüfen Sie:

- URL ohne abschließenden Schrägstrich, mit korrektem Protokoll (https/http).
- Token im Flug-Dienstbuch unter Admin → API-Tokens erzeugt und kopiert.
- Netzwerk/Firewall: Server des Einsatztagebuchs muss das Flug-Dienstbuch per HTTP(S) erreichen können.

---

## Zusammenfassung

| Schritt | Ort |
|--------|-----|
| API-Token erzeugen | Flug-Dienstbuch: Admin → API-Tokens |
| URL + Token eintragen | Einsatztagebuch: [Einrichtung](Einrichtung) oder Administration |
| Verbindung testen | Administration → „Verbindung testen“ |

---
