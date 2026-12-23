# UAV-BOS

Die Anbindung an **UAV-BOS** ist optional. Damit können Sie:

- einem laufenden Einsatz eine Mission aus UAV-BOS zuordnen,
- Flughöhen automatisch ins Protokoll eintragen lassen,
- den [PDF-Bericht](PDF-Export) um Missionsdaten, Drohnen, Flugroute und Flugbücher ergänzen.

Die App liest nur Daten aus UAV-BOS und ändert dort nichts.

> [!NOTE]
> Verwenden Sie mindestens **Version 1.1.7**. Rückmeldungen sind als [GitHub-Issue](https://github.com/denni95112/drohnen-einsatztagebuch/issues) willkommen. Schreiben Sie keine API-Keys oder Einsatzdaten hinein.

---

## Einrichtung

Dafür brauchen Sie einen [Admin-Login](Admin-Login) und einen API-Key von UAV-BOS.

<img src="images/verwaltung-uavbos.png" alt="Verbindung zu UAV-BOS in der Verwaltung" width="400">

1. **[„Verwaltung“](Verwaltung)** öffnen und zu **„Verbindung zu UAV-BOS“** gehen.
2. **Adresse** der UAV-BOS-API eintragen, z. B. `https://customer-api.beta.uav-bos.de` (ohne `/v1`).
3. **API-Key** eintragen.
4. Optional: **LocationIQ-Key für die Karte im PDF** eintragen, siehe [Karte und Datenweitergabe](#karte-und-datenweitergabe).
5. Auf **„Verbindung testen“** klicken. Der Test prüft alle nötigen Rechte des API-Keys und nennt fehlende.
6. **„Verbindung verwenden“** ankreuzen und auf **„Verbindung speichern“** klicken. Danach zeigen Punkte im Feld, dass ein Key gespeichert ist.

### Rechte des API-Keys

| Recht | Wofür |
|-------|-------|
| `missions:read` | Missionen und ihre Drohnen |
| `missions:export` | Flugroute im PDF |
| `devices:read` | Drohnen zuordnen |
| `telemetry:read` | Flughöhen im Protokoll, maximale Höhe im PDF |
| `flightbooks:read` | Flugbücher im PDF |

### Drohnen zuordnen

Nach dem Speichern erscheint darunter **„Drohnen zuordnen“**, wenn unter [Drohnen](Drohnen-verwalten) mindestens eine angelegt ist. Wählen Sie zu jeder Drohne das passende Gerät in UAV-BOS und klicken Sie auf **„Zuordnung speichern“**. Zugeordnete Drohnen zeigen im Einsatz ihre Flughöhe auf der Karte. Für die Einträge im Protokoll ist die Zuordnung nicht nötig.

Mit aktiver [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration) gibt es diese Zuordnung nicht. Die Flughöhen stehen dann nur im Protokoll.

---

## Mission zuordnen

Das können alle angemeldeten Nutzer, solange der Einsatz läuft.

![Auswahl der UAV-BOS-Mission im Einsatz](images/uavbos-mission.png)

1. In der [Dokumentation](Dokumentation) den Bereich **„UAV-BOS-Mission“** aufklappen.
2. Mission auswählen. Laufende Missionen stehen oben und sind mit „läuft“ gekennzeichnet.
3. Auf **„Mission speichern“** klicken.

Mit „Keine Mission“ heben Sie die Zuordnung wieder auf. Ordnen Sie die Mission **vor dem Abschließen** des Einsatzes zu, danach geht es nicht mehr.

---

## Flughöhen

Solange die Seite „Dokumentation“ geöffnet ist, fragt die App **jede Minute** die Höhen aller Drohnen der Mission ab:

- Ins Protokoll kommen der erste Wert und danach jede Änderung **ab 1 m**, z. B. „Matrice 30T: Flughöhe 42,4 m“.
- Messwerte, die älter als 2 Minuten sind, werden nicht verwendet.
- Neben „UAV-BOS-Mission“ steht, wann zuletzt abgefragt wurde.
- Ist die Seite auf mehreren Geräten offen, wird jede Änderung nur einmal eingetragen.

Ist die Seite auf keinem Gerät geöffnet, werden keine Höhen aufgezeichnet. Das kann auch passieren, wenn das Handy den Bildschirm sperrt.

---

## Zusätzliche Daten im PDF

| Abschnitt | Inhalt |
|-----------|--------|
| **Stammdaten** | Stichwort, Status, Priorität, Beginn, Ende, Adresse, Koordinaten und Bemerkung der Mission |
| **Eingesetzte Drohnen** | Gerät, Seriennummer, Zuordnung, Anzahl der Flüge, Flugzeit, maximale Höhe. Auch Drohnen anderer Einheiten und Gast-Drohnen |
| **Flugroute** | Karte mit den Flugwegen der Drohnen (nur mit LocationIQ-Key) |
| **Flugbücher** | Gerät, Pilot, Start, Ende, Dauer, Notizen und Mängel sowie die gesamte Flugzeit |

Die App ruft die Daten bei jedem Erstellen des PDFs neu ab. Läuft die Mission in UAV-BOS noch, sind sie im Bericht als vorläufig gekennzeichnet.

---

## Karte und Datenweitergabe

Den Kartenhintergrund liefert der externe Dienst **LocationIQ**, die Flugwege zeichnet die App selbst ein. Dafür brauchen Sie dort einen eigenen API-Key.

> [!IMPORTANT]
> Mit LocationIQ-Key ruft die App bei jedem PDF eines Einsatzes mit Mission den **Kartenausschnitt bei LocationIQ** ab. LocationIQ erfährt dadurch die ungefähre Lage des Einsatzorts, aber nicht die Flugwege. Klären Sie vorher, ob das für Ihre Einsatzdaten zulässig ist.

- **Ohne Key** wird nichts an LocationIQ übertragen. Im PDF steht dann statt der Karte ein Hinweis.
- **Key wieder entfernen**: Ein leeres Feld behält den gespeicherten Key. Löschen Sie ihn in der Datei `config/config.php` auf dem Server unter `locationiq`.
- **Darstellung**: Ein grüner Punkt markiert den Beginn, ein roter das Ende der Aufzeichnung jeder Drohne. Sprünge von mehr als 100 m werden nicht verbunden, am Anfang oder Ende gelten sie als GPS-Fehler und werden abgeschnitten. Wege von Helfern, Fahrzeugen und Fernsteuerungen sind nicht enthalten. Die Karte ist kein genauer Nachweis des Flugwegs.

---

## Wenn UAV-BOS oder LocationIQ ausfällt

Das Einsatztagebuch funktioniert weiter. Starts, Landungen und eigene Einträge hängen nicht von UAV-BOS ab.

| Situation | Verhalten |
|-----------|-----------|
| **Höhen nicht abrufbar** | Neben „UAV-BOS-Mission“ steht „Höhen werden zurzeit nicht abgefragt“, die Ursache steht im aufgeklappten Bereich. Die App versucht es jede Minute erneut. Höhen aus der Zwischenzeit werden nicht nachgetragen. |
| **Missionen laden nicht** | Bereich „UAV-BOS-Mission“ zu- und wieder aufklappen. |
| **UAV-BOS beim PDF nicht erreichbar** | Der Bericht wird trotzdem erstellt und nennt den Fehler. Erstellen Sie ihn später noch einmal. |
| **Karte nicht abrufbar** | Der Bericht enthält alle anderen Daten und nennt den Grund. |
| **Es kommen keine Höhen, aber auch keine Meldung** | Prüfen, ob der API-Key das Recht `telemetry:read` hat, ob die Drohne in UAV-BOS der Mission zugeordnet ist und ob sie aktuelle Daten sendet. |

---
