# Verbindung zum Flug- und Dienstbuch

Das Einsatztagebuch lässt sich mit dem **[Drohnen-Flug-und-Dienstbuch](https://github.com/denni95112/drohnen-flug-und-dienstbuch)** verbinden. Personal, Drohnen und Flugstandorte kommen dann von dort, und Flüge werden nach der Landung dorthin übertragen. Die Verbindung ist optional.

---

## Was bringt die Verbindung?

| Daten | Wirkung |
|-------|---------|
| **Personal** | Die aktiven Piloten des Flug- und Dienstbuchs stehen als Gruppenführung, Dokumentation, anwesendes Personal, Pilot und Co-Pilot zur Auswahl. Wer dort wegen seiner Lizenz gesperrt ist, kann nur als Co-Pilot gewählt werden. |
| **Drohnen** | Im laufenden Einsatz erscheinen die Drohnen des Flug- und Dienstbuchs. Der Eintrag „Simulator“ wird ausgelassen. |
| **Flugstandorte** | Im laufenden Einsatz können Sie je Drohne einen Flugstandort der letzten 7 Tage wählen. |
| **Neuer Standort** | Bei einem [neuen Einsatz](Neuer-Einsatz) legt „Auch als Standort im Flug- und Dienstbuch anlegen“ den Einsatzort dort an. Dafür sind Koordinaten nötig. |
| **Flüge** | Nach einem Klick auf „Gelandet“ wird der Flug mit Pilot, Drohne, Akku-Nummer, Start- und Landezeit und gewähltem Standort automatisch eingetragen. |

---

## Voraussetzungen

- Ein **Drohnen-Flug-und-Dienstbuch**, das der Server des Einsatztagebuchs per HTTP(S) erreicht.
- Ein **API-Token** aus dem Flug- und Dienstbuch: Als Admin **„Verwaltung“** öffnen, im Bereich **„API-Tokens“** einen Namen eintragen und auf **„Token erstellen“** klicken. Kopieren Sie den Token sofort, er wird nur einmal angezeigt.

---

## Verbindung einrichten

<img src="images/verbindung-flugbuch.png" alt="Verbindung zum Flug- und Dienstbuch mit erfolgreichem Test" width="300">

1. Als [Admin anmelden](Admin-Login) und **[„Verwaltung“](Verwaltung)** öffnen.
2. Im Bereich **„Verbindung zum Flug- und Dienstbuch“** die **Adresse** eintragen, z. B. `https://mein-server.de/flug-dienstbuch`.
3. Den **API-Token** einfügen. „Anzeigen“ macht die Eingabe sichtbar.
4. Auf **„Verbindung testen“** klicken. Der Test prüft die eingetragenen Werte, ohne sie zu speichern.
5. Bei „Verbindung erfolgreich.“ auf **„Verbindung speichern“** klicken.

Adresse und Token können Sie auch schon bei der [Einrichtung](Einrichtung) eintragen.

---

## Was ändert sich dadurch?

- **[Personal](Personal-verwalten)** und **[Drohnen](Drohnen-verwalten)** zeigen die Daten aus dem Flug- und Dienstbuch. Ändern können Sie sie nur dort.
- **Akku**: Vor dem Start ist eine Akku-Nummer von **1 bis 999** Pflicht.
- **Menü**: Der Eintrag **„Flug- und Dienstbuch“** führt direkt zur anderen App. Er verwendet `dashboard_url` aus `config/config.php`, sonst die Adresse der Verbindung. Die Einrichtung setzt `dashboard_url`; ändert sich die Adresse später, passen Sie den Wert dort ebenfalls an.

---

## Wenn das Flug- und Dienstbuch nicht erreichbar ist

- Einen neuen Einsatz können Sie trotzdem starten. Zur Auswahl steht das Personal, das bereits im Einsatztagebuch gespeichert ist.
- Drohnen fehlen beim Öffnen des Einsatzes. Einträge ins Protokoll sind weiterhin möglich.
- Kann ein Flug nicht übertragen werden, steht er trotzdem im Protokoll. Bei der Drohne erscheint eine Meldung mit Pilot, Uhrzeit und Akku, damit Sie ihn im Flug- und Dienstbuch prüfen und nachtragen können.

---

## Der Test schlägt fehl

- Stimmt die **Adresse**, einschließlich `https://` oder `http://`?
- Ist der **Token** vollständig kopiert, noch gültig und nicht gelöscht?
- Erreicht der **Server** des Einsatztagebuchs das Flug- und Dienstbuch? Firewall und Zertifikat prüfen.

---

## Verbindung beenden

Leeren Sie das Feld **„Adresse“** und klicken Sie auf **„Verbindung speichern“**. Danach pflegen Sie Personal und Drohnen wieder im Einsatztagebuch.

---
