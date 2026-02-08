# Lese-Modus und QR-Code

Der **Lese-Modus** erlaubt es, die Einsatzdokumentation **ohne Login** anzusehen – z.B. für Einsatzkräfte vor Ort. Der Zugriff erfolgt über einen speziellen Link mit **Token**. Ein **QR-Code** stellt diesen Link bereit, sodass er schnell mit dem Smartphone gescannt werden kann.

---

## Was ist der Lese-Modus?

- **Schreibgeschützt** – Es können keine Einträge geändert oder hinzugefügt werden.
- **Token-basiert** – Nur wer den Link inkl. Token kennt, kann die Dokumentation sehen. Das Token wird bei der [Einrichtung](Einrichtung) bzw. in der Konfiguration festgelegt.
- **Pro Einsatz** – Jeder Einsatz hat seinen eigenen Lese-Link (mit Einsatz-ID und Token).

---

## Wo finde ich den QR-Code?

Auf der [Startseite](Startseite) wird – sobald mindestens ein Einsatz existiert – ein Bereich **„QR-Code für den Lese-Modus“** angezeigt. Darunter erscheint:

- Ein **Bild des QR-Codes** (gescannt öffnet den Lese-Link),
- optional ein Button **„Letzten Einsatz öffnen (Lese-Modus)“**, der denselben Inhalt im Browser öffnet.

Der QR-Code bezieht sich auf den **zuletzt angelegten Einsatz**. Für ältere Einsätze muss der Lese-Link manuell gebaut oder aus der Administration bereitgestellt werden.

---

## Lese-Link manuell bauen

Der Link hat die Form:

`https://Ihre-Domain/pfad/public/index.php?page=read_only&einsatz_id=ID&token=TOKEN`

- **ID** = Einsatz-ID (z.B. aus der [Einsatzliste](Einsatzliste) oder aus der URL der Dokumentation).
- **TOKEN** = Der in der Konfiguration hinterlegte Lese-Token (wird nicht in der Oberfläche angezeigt; nur Admins können ihn in der Konfiguration sehen/ändern).

---

## Sicherheitshinweise

- **Token geheim halten** – Wer den Token kennt, kann alle Lese-Links für Ihre Einsätze nutzen. Geben Sie den Link bzw. QR-Code nur an berechtigte Personen weiter.
- **HTTPS** – In Produktion die Anwendung über HTTPS betreiben, damit der Token nicht unverschlüsselt übertragen wird.

---

## Zusammenfassung

| Thema | Kurzbeschreibung |
|------|------------------|
| **Zweck** | Dokumentation ohne Login einsehen (z.B. vor Ort per Smartphone). |
| **QR-Code** | Auf der [Startseite](Startseite) für den letzten Einsatz. |
| **Link** | `?page=read_only&einsatz_id=...&token=...` |
| **Token** | In Konfiguration/Setup festgelegt; geheim halten. |

---
