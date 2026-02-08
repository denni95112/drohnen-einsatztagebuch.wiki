# Dokumentation

Die Seite **Dokumentation** ist die zentrale Ansicht für einen laufenden oder abgeschlossenen Einsatz. Hier erfassen Sie Einträge in Echtzeit, nutzen Quick Actions (Drohnenstart/-landung, Personensuche, Warnung) und können den Einsatz abschließen.

---

## Was können Sie auf der Dokumentationsseite tun?

### Einsatzdaten anpassen

- **Einsatznummer** kann nachträglich geändert werden (falls freigegeben).

### Freie Einträge

- Im **Textfeld** können Sie beliebige Einträge zur Einsatzdokumentation erfassen.
- Nach **„Eintrag speichern“** erscheint der Eintrag in der Chronik (mit Zeitstempel).

### Quick Actions

Über Buttons werden vordefinierte Einträge schnell eingetragen:

| Aktion | Bedeutung |
|--------|-----------|
| **Drohnenstart** | Vermerkt einen Drohnenstart (Drohne und ggf. Pilot auswählbar, je nach Konfiguration). |
| **Drohenlandung** | Vermerkt eine Drohnenlandung. |
| **Personensuche** | Meldung „Personensuche“ wird dokumentiert. |
| **Warnung / Technische Störung** | Meldung einer Warnung oder technischen Störung. |

Diese Aktionen erzeugen jeweils einen Eintrag in der Dokumentation mit Zeitstempel.

### Anwesendes Personal

- Die **anwesenden Personen** können während des Einsatzes angepasst werden (Checkboxen und Speichern).

### Einsatz abschließen

- Button **„Einsatz abschließen“**: Der Einsatz wird beendet, ein **PDF-Bericht** wird generiert und zum Download angeboten. Der Einsatz erscheint danach als abgeschlossen (Endzeit gesetzt).

---

## Ablauf im Einsatz

1. Einsatz über [Neuer Einsatz](Neuer-Einsatz) starten – Sie landen automatisch auf der Dokumentationsseite.
2. Während des Einsatzes: Einträge schreiben, Quick Actions nutzen, bei Bedarf anwesendes Personal aktualisieren.
3. Am Ende: **„Einsatz abschließen“** klicken, PDF herunterladen und ggf. auf der [Startseite](Startseite) den QR-Code für den Lese-Modus nutzen.

---

## Lese-Modus

- Über [Lese-Modus und QR-Code](Lese-Modus-QR-Code) kann dieselbe Dokumentation ohne Login (mit Token) eingesehen werden – z.B. für Einsatzkräfte vor Ort.

---

## Hinweise

- **Dashboard-Integration**: Wenn die [Dashboard-Integration](Dashboard-Integration) aktiv ist, können Drohnen und ggf. Flugstandorte aus dem Flug-Dienstbuch stammen; Flüge können dorthin übertragen werden.
- **PDF**: Das Erzeugen des PDFs beim Abschließen erfordert die installierte dompdf-Bibliothek.

---
