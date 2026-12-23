# Neuer Einsatz

Über **„Neu“** im Menü oder **„Neuen Einsatz starten“** auf der [Startseite](Startseite) legen Sie einen Einsatz an. Die Einsatzzeit beginnt, sobald Sie auf „Einsatz starten“ klicken. Danach öffnet sich die [Dokumentation](Dokumentation) des Einsatzes.

![Formular für einen neuen Einsatz](images/neuer-einsatz.png)

---

## Welche Angaben sind nötig?

| Feld | Pflicht | Erklärung |
|------|---------|-----------|
| **Art des Einsatzes** | Ja | Personensuche, Brandeinsatz, Erkundung, Öl auf Gewässer, Ölspur, Sonst. TH oder Übung |
| **Einsatzort** | Ja | Adresse oder Beschreibung des Ortes. Mit „Mein Standort“ oder „Auf Karte wählen“ füllt die App das Feld aus. |
| **Auch als Standort im Flug- und Dienstbuch anlegen** | Nein | Nur mit [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration). Legt den Einsatzort dort als Flugstandort an. Dafür sind Koordinaten nötig. |
| **Gruppenführung** | Ja | Auswahl aus dem [Personal](Personal-verwalten) |
| **Dokumentation** | Ja | Person, die den Einsatz dokumentiert |
| **Anwesend** | Nein | Alle anwesenden Personen antippen. Nur sie stehen später als Pilot und Co-Pilot zur Auswahl. Im laufenden Einsatz lässt sich die Auswahl ändern. |
| **Einsatznummer (optional)** | Nein | Bleibt das Feld leer, wird das Datum eingesetzt, z. B. 20261223. Sie können die Nummer später ändern. |

---

## Einsatzort bestimmen

- **Mein Standort**: Übernimmt die Position Ihres Geräts und trägt die zugehörige Adresse ein.
- **Auf Karte wählen**: Suchen Sie nach Stadt, PLZ oder Adresse oder tippen Sie auf die Karte. Den Marker können Sie verschieben. Mit **„Übernehmen“** landen Koordinaten und Adresse im Formular.

![Einsatzort auf der Karte wählen](images/einsatzort-karte.png)

Unter den Schaltflächen stehen die übernommenen Koordinaten. Sie erscheinen später im [PDF-Bericht](PDF-Export).

> [!NOTE]
> Beim Öffnen der Seite übernimmt die App die Koordinaten Ihres Geräts, wenn der Browser den Zugriff auf den Standort erlaubt („Vom Gerät übernommen.“). Eine von Hand eingetippte Adresse ändert diese Koordinaten nicht. Legen Sie den Einsatz nicht vor Ort an, wählen Sie den Ort deshalb über die Karte.

---

## Ablauf

1. Art des Einsatzes und Einsatzort angeben.
2. Gruppenführung und Dokumentation auswählen.
3. Unter „Anwesend“ alle anwesenden Personen antippen, auch Gruppenführung und Dokumentation. Sie werden nicht automatisch übernommen.
4. Auf **„Einsatz starten“** klicken.

---

## Hinweise

- **Personal**: Ohne angelegtes [Personal](Personal-verwalten) lässt sich kein Einsatz starten. Mit [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration) kommen die Namen aus dem Flug- und Dienstbuch. Dort deaktivierte Piloten stehen nicht zur Auswahl.
- **Standortzugriff**: Browser geben den Standort nur über HTTPS oder localhost weiter und nur mit Ihrer Erlaubnis.
- **Karte und Adresssuche**: Beides braucht eine Internetverbindung. Kartenbilder und Adressen kommen von OpenStreetMap; Suchbegriffe und Koordinaten, auch die von „Mein Standort“, werden dafür dorthin übertragen. Ohne Internet tippen Sie die Adresse ein.
- **Laufender Einsatz**: Schließen Sie ihn ab, bevor Sie einen neuen starten. Das Menü führt danach nur noch zum neuen Einsatz; den älteren erreichen nur Admins über die [Einsatzliste](Einsatzliste).

---
