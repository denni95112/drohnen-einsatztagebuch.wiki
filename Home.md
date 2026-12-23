# Drohnen-Einsatztagebuch

Willkommen im Wiki zum **Drohnen-Einsatztagebuch**! Diese Anwendung unterstützt Drohnengruppen und BOS-Einheiten (Behörden und Organisationen mit Sicherheitsaufgaben) bei der Dokumentation von Drohneneinsätzen – von der Erfassung über die Live-Dokumentation bis zum PDF-Bericht.

---

## Was ist das Drohnen-Einsatztagebuch?

Das Drohnen-Einsatztagebuch ist eine Webanwendung, mit der Sie:

- **Einsätze erfassen** – Art des Einsatzes, Einsatzort, Gruppenführung, Dokumentation und anwesendes Personal festhalten
- **Live dokumentieren** – Während des Einsatzes Starts, Landungen, gefundene Personen, Störungen und eigene Einträge protokollieren
- **Personal und Drohnen verwalten** – Stammdaten für Einsätze und Dokumentation pflegen
- **PDF-Berichte erstellen** – Einsatzberichte als PDF exportieren
- **Teilen** – Einen Einsatz per QR-Code oder Link ohne Anmeldung mitlesen lassen
- **Optional mit dem Flug- und Dienstbuch verbinden** – Personal, Drohnen und Flugstandorte von dort nutzen, Flüge dorthin übertragen
- **Optional mit UAV-BOS verbinden** – Mission zuordnen, Flughöhen protokollieren und Flugdaten ins PDF übernehmen

Die Anwendung ist webbasiert: Sie öffnen sie im Browser am Computer, Tablet oder Handy.

> [!WARNING]
> **Update von Version 1.1.5 oder älter?** Der alte Updater kann Ihre Datenbank oder Programmdateien löschen. Lesen Sie vorher die Seite [Updates](Updates).

---

## So sieht die App aus

**Startseite** mit laufendem Einsatz, QR-Code zum Mitlesen und früheren Einsätzen:

![Startseite mit laufendem Einsatz](images/startseite.png)

**Laufender Einsatz** mit Drohnen und Protokoll:

![Dokumentation eines laufenden Einsatzes](images/dokumentation.png)

**Am Handy** in heller und dunkler Ansicht (Einsatz und Lese-Modus):

<img src="images/handy-dokumentation.png" alt="Laufender Einsatz am Handy, helle Ansicht" width="300"> <img src="images/handy-lese-modus-dunkel.png" alt="Lese-Modus am Handy, dunkle Ansicht" width="300">

---

## Erste Schritte

### App neu installiert

1. **[Einrichtung](Einrichtung)** – Einheit, Passwörter und Speicherort der Datenbank festlegen.
2. **[Als Admin anmelden](Admin-Login)** – mit dem Admin-Passwort.
3. **[Personal](Personal-verwalten)** und **[Drohnen](Drohnen-verwalten)** anlegen oder die [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration) einrichten.

### Einsatz dokumentieren

1. **[Anmelden](Anmeldung-Login)** – mit dem gemeinsamen Passwort Ihrer Einheit.
2. **[Neuen Einsatz starten](Neuer-Einsatz)** – auf der [Startseite](Startseite) oder im Menü unter „Neu“.
3. **[Dokumentieren](Dokumentation)** – Starts, Landungen und Einträge erfassen, am Ende den Einsatz abschließen.
4. **[PDF erstellen](PDF-Export)**.

---

## Übersicht der Seiten

| Seite | Kurzbeschreibung |
|-------|------------------|
| [Einrichtung](Einrichtung) | App beim ersten Start einrichten |
| [Anmeldung (Login)](Anmeldung-Login) | Anmelden, Sperre nach Fehlversuchen, Passwort vergessen |
| [Als Admin anmelden](Admin-Login) | Admin-Passwort und Rechte im Vergleich |
| [Startseite](Startseite) | Laufender oder letzter Einsatz, QR-Code, frühere Einsätze |
| [Neuer Einsatz](Neuer-Einsatz) | Neuen Einsatz anlegen und starten |
| [Dokumentation](Dokumentation) | Laufenden Einsatz protokollieren und abschließen |
| [Einsatzliste](Einsatzliste) | Alle Einsätze anzeigen und PDF herunterladen (Admin) |
| [PDF-Export](PDF-Export) | Einsatzbericht als PDF erstellen |
| [Lese-Modus und QR-Code](Lese-Modus-QR-Code) | Einsatz ohne Anmeldung mitlesen lassen |
| [Personal verwalten](Personal-verwalten) | Personal anlegen und bearbeiten (Admin) |
| [Drohnen verwalten](Drohnen-verwalten) | Drohnen anlegen und bearbeiten (Admin) |
| [Verwaltung](Verwaltung) | Datenbank sichern, Einstellungen, Verbindungen, Logo (Admin) |
| [Verbindung zum Flug- und Dienstbuch](Dashboard-Integration) | Personal, Drohnen und Flüge mit der anderen App austauschen |
| [UAV-BOS](UAV-BOS) | Missionen, Flughöhen und Flugdaten aus UAV-BOS nutzen |
| [Updates](Updates) | Neue Version sicher installieren (Admin) |
| [Hinweise im Menü](Kopfzeilen-Benachrichtigungen) | Menü, Hinweise auf neue Versionen, helle und dunkle Ansicht |
| [Über](Über) | Version, Kontakt und Lizenz |
| [Changelog](Changelog) | Änderungen aller Versionen |

---

## Tipps für die Nutzung

- **Vor dem ersten Einsatz**: Legen Sie Personal und Drohnen an. Ohne Personal lässt sich kein Einsatz starten, denn Gruppenführung und Dokumentation sind Pflicht.
- **Einsatzort**: Beim neuen Einsatz übernimmt „Mein Standort“ die Position des Geräts. Mit „Auf Karte wählen“ suchen Sie den Ort auf der Karte.
- **Mitlesen**: Der QR-Code auf der Startseite öffnet nur den angezeigten Einsatz und erlaubt keine Änderungen.
- **Sicherung**: Laden Sie als Admin regelmäßig die Datenbank unter [Verwaltung](Verwaltung) herunter.

---

## Hilfe und Kontakt

Bei Fragen zum Projekt:

- **Website**: [https://open-drone-tools.de/](https://open-drone-tools.de/)
- **E-Mail**: info@open-drone-tools.de

---
