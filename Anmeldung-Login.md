# Anmeldung (Login)

Ohne Anmeldung können Sie keine Einsätze erfassen oder öffnen. Ausnahme ist der [Lese-Modus](Lese-Modus-QR-Code): Ein Lese-Link zeigt genau einen Einsatz ohne Anmeldung.

---

## So melden Sie sich an

![Anmeldeseite mit Passwortfeld](images/anmeldung.png)

1. Öffnen Sie die Adresse des Einsatztagebuchs im Browser.
2. Geben Sie im Feld **„Passwort“** das gemeinsame Passwort Ihrer Einheit ein. Es gibt keine einzelnen Benutzerkonten.
3. Klicken Sie auf **„Anmelden“**.

Danach öffnet sich die [Startseite](Startseite). Sie bleiben auf dem Gerät **30 Tage angemeldet**. Mit **„Abmelden“** im Menü beenden Sie die Anmeldung vorher.

---

## Nutzer oder Admin

Das Formular ist für alle gleich. Mit dem **Anmelde-Passwort** melden Sie sich als Nutzer an, mit dem **Admin-Passwort** als Admin. Die Unterschiede stehen unter [Als Admin anmelden](Admin-Login).

---

## Hinweise

- **Falsches Passwort**: Nach **5 Fehlversuchen** ist die Anmeldung bis zu **15 Minuten** gesperrt. Die Sperre gilt für die IP-Adresse, also auch für andere Geräte, die über denselben Internetanschluss zugreifen.
- **Anmeldung endet vorzeitig**: Wird ein Passwort geändert, müssen sich alle neu anmelden, die dieses Passwort benutzt haben.
- **Nach dem Update auf Version 1.1.5** ist einmalig eine neue Anmeldung nötig.

---

## Passwort vergessen

Für das Anmelde-Passwort gibt es kein Feld in der Oberfläche. Wer Zugriff auf den Server hat, setzt ein neues Passwort so:

1. Hash des neuen Passworts erzeugen:
   ```bash
   php -r "echo password_hash('NeuesPasswort', PASSWORD_DEFAULT);"
   ```
   Verwenden Sie dabei kein Passwort mit `$`, `'`, `"`, `!`, `\` oder `` ` ``, denn die Kommandozeile verändert diese Zeichen.
2. Den ausgegebenen Text in `config/config.php` in einfachen Anführungszeichen eintragen: bei `password_hash` für das Anmelde-Passwort, bei `admin_password_hash` für das Admin-Passwort.

Ist das Admin-Passwort noch bekannt, ändern Sie es einfacher unter [Verwaltung](Verwaltung).

---
