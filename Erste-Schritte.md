# Erste Schritte

## Anmeldung (SSO via Keycloak)

Die App hat kein eigenes Passwort-Login. Klick in der Sidebar auf **Login** — du landest auf der Keycloak-Anmeldeseite im KRT-Look und meldest dich dort mit deinem persönlichen Account an. Danach wirst du zurück auf die App geleitet.

- **Erste Anmeldung?** Falls dein Account noch nicht in Keycloak liegt, wende dich an einen Admin.
- **Freigabe nötig:** Neu angelegte Accounts ohne Admin-Rechte durchlaufen eine einmalige **Admin-Freigabe** und sehen bis dahin die Seite „Freigabe ausstehend". Das betrifft auch [Discord-Anmeldungen](Discord-Anmeldung); bestehende Accounts bleiben aktiv.
- **Session abgelaufen?** Die App versucht einen stillen Re-Login (`prompt=none`). Wenn das fehlschlägt, siehst du wieder den Login-Screen — einfach erneut anmelden.
- **Verdächtige URLs (z. B. `/wp-admin/`)** beantwortet die App direkt mit 404 — das ist Bot-Schutz und kein Defekt.

### Anmeldung mit Discord

Zusätzlich zum Passwort-Login kannst du dich **mit Discord** anmelden — aber nur, wer im **das-kartell**-Discord ist und dort die Rolle **„KRT-Mitglied"** trägt. In der Sidebar findest du dafür **„Mit Discord anmelden"** (auch auf der Keycloak-Anmeldeseite selbst gibt es einen Discord-Button). Hast du bereits einen Account und möchtest Discord nachträglich damit verbinden, läuft das über die Kontoverwaltung — alle Details stehen auf [Discord-Anmeldung](Discord-Anmeldung).

## Auch ohne Login nutzbar

Ein Teil der App ist bewusst öffentlich, damit Auftraggeber und Gäste ohne Account mitarbeiten können. Ohne Anmeldung kannst du:

- **öffentliche [Einsätze](Einsätze)** ansehen und dich als Gast (mit frei wählbarem Namen) anmelden, ein-/auschecken und deine Auszahlungsart wählen,
- **[Warenaufträge](Warenauftraege) anlegen** (Sidebar → „Auftrag anlegen"),
- die Rechtsseiten ([Impressum](https://profit-base.online/impressum), Datenschutz, Nutzungsbedingungen) lesen.

Alles andere (Lager, Hangar, Raffinerie, persönliches Inventar, Operationen-Details, Bank, Admin) erfordert eine Anmeldung.

## Sprache wechseln

Unten in der Sidebar siehst du einen **DE/EN-Umschalter**. Klicke die gewünschte Flagge — die aktuelle Seite lädt mit dem neuen `?lang=` neu. Die Auswahl bleibt über ein Cookie bestehen.

## Bereich / aktiver Kontext

Daten im Basetool gehören jeweils einer **Org-Einheit** — das ist entweder eine **Staffel** oder ein **Spezialkommando (SK)**. Über ihnen steht die Hierarchie **Organisationsleitung → Bereich → Staffeln/SKs**. Mehr dazu: [Organisation](Organisation).

Welcher Bereich gerade **aktiv** ist, zeigt dir der **App-Titel** (die Marke oben im Header sowie der Browser-Tab) — er trägt das Kürzel deiner aktiven Org-Einheit. Einen separaten Chip oben rechts gibt es nicht mehr.

| Wer | Was kann man umschalten? |
|---|---|
| **Staffel-Mitglieder / Offiziere / Logistiker** | Du siehst die Daten deiner eigenen Org-Einheit(en). Bist du Mitglied in mehreren (Staffel + Spezialkommandos), erscheint in der Sidebar der **Switcher „Aktiver Bereich"**, mit dem du zwischen ihnen wechselst. Lässt du ihn auf der leeren Option, gilt die **Vereinigung** aller eigenen Mitgliedschaften. Die Auswahl wird gegen deine echten Mitgliedschaften geprüft — ein manipulierter Wechsel kann deine Sicht nicht erweitern. |
| **Admin** | Du siehst standardmäßig **alle Org-Einheiten** und kannst per Switcher gezielt eine Staffel/ein SK „pinnen" oder „Alle Bereiche" wählen. Mit Pin siehst du dieselbe (eingeschränkte) Sicht wie ein Mitglied dieses Bereichs. |

**Über die eigene Org-Einheit hinaus sichtbar** sind außerdem:

- **öffentliche [Einsätze](Einsätze)** (`is_internal = false`) — staffelübergreifend einsehbar,
- **[Warenaufträge](Warenauftraege) eines Spezialkommandos** — die zentrale SK-Warteschlange ist ein gemeinsamer Arbeitsraum aller Profit-Staffeln (Aufträge einer *Staffel* bleiben dagegen privat).

Der Switcher-Stand wird in deiner Session (Redis) gespeichert und überlebt Reloads/Neustarts.

## Dein Profil

Sidebar → *Persönlich* → **Profil** (`/profile`). Dort siehst du deine Stammdaten aus Keycloak (Benutzername, Vor-/Nachname, E-Mail), deinen Rang, deinen Anzeigenamen, deine Beschreibung und wie lange du in der Staffel bist. Du kannst hier:

- **Anzeigename** und **Beschreibung** bearbeiten,
- deine **Standard-Auszahlungsart** wählen (`Auszahlen` oder `Spenden`) — sie ist bei jeder [Einsatz](Einsätze)-Anmeldung vorausgewählt, pro Einsatz aber änderbar,
- den Schalter **„Meine Blueprints für alle freigeben"** setzen — dann zählst du in der [Blueprint-Verfügbarkeit](Materialien) für jede Org-Einheit mit (Default aus).

Name/E-Mail änderst du über die Schaltfläche **„Daten in Keycloak bearbeiten"** (öffnet die Keycloak-Kontoverwaltung). Dort verbindest du auch nachträglich einen [Discord-Account](Discord-Anmeldung#bestehenden-account-nachträglich-mit-discord-verknüpfen) mit deinem Account.

## Was du als Nächstes lesen solltest

- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — wer darf was?
- [Organisation](Organisation) — wie Sichtbarkeit, Bereiche und Mitgliedschaften funktionieren.
- [Einsätze](Einsätze) — der häufigste Einstieg für Staffel-Mitglieder.
- [Warenaufträge](Warenauftraege) — auch für Gäste ohne Login zugänglich.
