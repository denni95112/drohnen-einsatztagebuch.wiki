# UAV-BOS

Die Anbindung an **UAV-BOS** ist optional. Damit können Sie:

- einem laufenden Einsatz eine Mission aus UAV-BOS zuordnen,
- Flughöhen automatisch ins Protokoll eintragen lassen,
- den [PDF-Bericht](PDF-Export) um Missionsdaten, Drohnen, Flugroute und Flugbücher ergänzen.

Die App liest nur Daten aus UAV-BOS und ändert dort nichts.

> [!NOTE]
> Die Anbindung ist neu in Version 1.1.5 und wurde bisher **nur gegen eine nachgebildete Schnittstelle getestet**, nicht gegen das echte UAV-BOS. Probieren Sie sie vor dem ersten Einsatz aus. Rückmeldungen sind als [GitHub-Issue](https://github.com/denni95112/drohnen-einsatztagebuch/issues) willkommen, auch wenn alles klappt. Schreiben Sie keine API-Keys oder Einsatzdaten hinein.

---

## Einrichtung

Dafür brauchen Sie einen [Admin-Login](Admin-Login) und einen API-Key von UAV-BOS.

<img src="images/verwaltung-uavbos.png" alt="Verbindung zu UAV-BOS in der Verwaltung" width="400">

1. **[„Verwaltung“](Verwaltung)** öffnen und zu **„Verbindung zu UAV-BOS“** gehen.
2. **Adresse** der UAV-BOS-API eintragen, z. B. `https://customer-api.beta.uav-bos.de`.
3. **API-Key** eintragen.
4. Optional: **LocationIQ-Key für die Karte im PDF** eintragen, siehe [Karte und Datenweitergabe](#karte-und-datenweitergabe).
5. Auf **„Verbindung testen“** klicken. Der Test prüft nur, ob der API-Key Missionen lesen darf.
6. **„Verbindung verwenden“** ankreuzen und auf **„Verbindung speichern“** klicken.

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
| **Eingesetzte Drohnen** | Gerät, Seriennummer, Zuordnung, Anzahl der Flüge, Flugzeit, maximale Höhe |
| **Flugroute** | Karte mit den Flugwegen (nur mit LocationIQ-Key) |
| **Flugbücher** | Gerät, Pilot, Start, Ende, Dauer, Notizen und Mängel sowie die gesamte Flugzeit |

Die App ruft die Daten bei jedem Erstellen des PDFs neu ab. Läuft die Mission in UAV-BOS noch, sind sie im Bericht als vorläufig gekennzeichnet.

---

## Karte und Datenweitergabe

Die Karte erzeugt der externe Dienst **LocationIQ**. Dafür brauchen Sie dort einen eigenen API-Key.

> [!IMPORTANT]
> Mit LocationIQ-Key überträgt die App bei jedem PDF eines Einsatzes mit Mission die **Flugroute samt Start- und Endpunkt an LocationIQ**. Klären Sie vorher, ob das für Ihre Einsatzdaten zulässig ist.

- **Ohne Key** wird nichts an LocationIQ übertragen. Im PDF steht dann statt der Karte ein Hinweis.
- **Key wieder entfernen**: Ein leeres Feld behält den gespeicherten Key. Löschen Sie ihn in der Datei `config/config.php` auf dem Server unter `locationiq`.
- **Vereinfachte Route**: Lange Flugwege werden auf höchstens 120 Punkte je Linie verkürzt. Sprünge von mehr als 100 m am Anfang oder Ende gelten als GPS-Fehler und werden abgeschnitten. Die Karte ist kein genauer Nachweis des Flugwegs.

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
