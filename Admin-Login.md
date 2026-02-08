# Admin-Login

Mit dem **Admin-Login** wechseln Sie von einem normalen Nutzer zu einem Administrator. Als Admin haben Sie erweiterte Rechte: Sie können die [Einsatzliste](Einsatzliste) einsehen, [Personal](Personal-verwalten) und [Drohnen](Drohnen-verwalten) verwalten, die [Administration](Startseite) (Dashboard-Integration, Konfiguration, Bibliotheken) nutzen und [Updates](Updates) durchführen.

---

## Wie melde ich mich als Admin an?

1. Melden Sie sich zuerst **normal** mit dem gemeinsamen Passwort an ([Anmeldung (Login)](Anmeldung-Login)).
2. Öffnen Sie die **Administration** – z.B. über den Button „Administration“ auf der [Startseite](Startseite). Der Button erscheint nur, wenn Sie bereits eingeloggt sind und dann als Admin angemeldet sind – in einigen Setups wird die Admin-Anmeldung direkt auf der Admin-Seite angeboten.
3. Geben Sie Ihr **Admin-Passwort** ein. Dieses wurde bei der [Einrichtung](Einrichtung) festgelegt und ist vom normalen Login-Passwort getrennt.
4. Bestätigen Sie die Anmeldung.

Nach erfolgreicher Admin-Anmeldung haben Sie Zugriff auf Einsatzliste, Personalverwaltung, Drohnenverwaltung und die Administration (inkl. Dashboard-Integration, Updates).

---

## Admin wieder verlassen

- **Abmelden (Logout)** – Ein Klick auf **„Logout“** (z.B. auf der Startseite) meldet Sie vollständig ab – sowohl vom Admin als auch vom normalen Benutzer.
- In manchen Setups können Sie nur noch als normaler Nutzer weiterarbeiten, indem Sie sich erneut mit dem normalen Passwort einloggen (ohne Admin-Funktionen).

---

## Hinweise

- **Falsches Passwort**: Bei einem falschen Admin-Passwort erscheint eine Fehlermeldung. Bei mehreren Fehlversuchen kann die Admin-Anmeldung vorübergehend blockiert werden (Rate Limiting).
- **Passwort vergessen**: Das Admin-Passwort wird bei der [Einrichtung](Einrichtung) gesetzt. Bei Verlust muss die Konfigurationsdatei `config/config.php` angepasst werden.

---
