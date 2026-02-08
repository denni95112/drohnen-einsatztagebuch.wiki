# Personal verwalten

Auf der Seite **Personal verwalten** legen Sie die Personen an, die als Gruppenführer, dokumentierende Person oder anwesendes Personal bei Einsätzen auswählbar sind. Der Zugriff ist nur für **Administratoren** möglich.

---

## Neuen Eintrag anlegen (ohne Dashboard-Integration)

1. Geben Sie **Vorname** und **Nachname** ein.
2. Optional: **Dashboard-ID** – nur relevant, wenn Sie später eine [Dashboard-Integration](Dashboard-Integration) nutzen und Personen aus dem Flug-Dienstbuch abgleichen wollen.
3. Klicken Sie auf **„Hinzufügen“**.

Das Personal erscheint danach bei [Neuer Einsatz](Neuer-Einsatz) und in der [Dokumentation](Dokumentation) in den Auswahlfeldern (Gruppenführer, dokumentierende Person, anwesendes Personal).

---

## Personal bearbeiten oder löschen

- **Bearbeiten** – Vorname, Nachname und optional Dashboard-ID können geändert werden.
- **Löschen** – Ein Eintrag kann entfernt werden. Achtung: Wenn die Person bereits in Einsätzen referenziert ist, kann das Löschen die Anzeige historischer Daten beeinflussen.

---

## Wenn die Dashboard-Integration aktiv ist

Wenn die [Dashboard-Integration](Dashboard-Integration) (Flug-Dienstbuch per API) konfiguriert ist, werden die **Piloten aus dem Flug-Dienstbuch** als Personal verwendet. Die Seite zeigt dann eine Hinweismeldung:

- **Diese Daten werden vom Flug-Dienstbuch per API bereitgestellt. Bearbeitung nur im Flug-Dienstbuch möglich.**

In diesem Fall können Sie Personal nicht im Einsatztagebuch anlegen oder bearbeiten – nur im [Drohnen-Flug-und-Dienstbuch](https://github.com/denni95112/drohnen-flug-und-dienstbuch) unter „Piloten verwalten“.

---

## Hinweise

- Mindestens **zwei Personen** (oder bei API: Piloten) sollten vorhanden sein, damit Sie bei [Neuer Einsatz](Neuer-Einsatz) Gruppenführer und dokumentierende Person auswählen können.
- **Admin-Rechte**: Die Personalverwaltung ist nur nach [Admin-Login](Admin-Login) erreichbar.

---
