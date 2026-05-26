# Erste Schritte

## Anmeldung (SSO via Keycloak)

Die App hat kein eigenes Passwort-Login. Klick in der Sidebar auf **Login** — du landest auf der Keycloak-Anmeldeseite im IRIDIUM-Look und meldest dich dort mit deinem Squadron-Account an. Danach wirst du zurück auf die App geleitet.

- **Erste Anmeldung?** Falls dein Account noch nicht in Keycloak liegt, wende dich an einen Admin.
- **Session abgelaufen?** Die App versucht einen stillen Re-Login (`prompt=none`). Wenn das fehlschlägt, siehst du wieder den Login-Screen — einfach erneut anmelden.
- **Verdächtige URLs (z.B. `/wp-admin/`)** beantwortet die App direkt mit 404 — das ist Bot-Schutz und kein Defekt.

## Sprache wechseln

Unten in der Sidebar siehst du einen **DE/EN-Umschalter**. Klicke die gewünschte Flagge — die aktuelle Seite lädt mit dem neuen `?lang=` neu. Die Auswahl bleibt für die Session bestehen.

## Staffel-Kontext

Oben rechts (bei eingeloggten Nutzern) klebt ein kleines **Chip** mit deinem aktiven Staffel-Kürzel (z.B. `IRI`). Es zeigt an, für welche Staffel du gerade Daten siehst.

| Wer | Was kann man umschalten? |
|---|---|
| **Mitglieder/Officer/Logistician** | Du siehst nur Daten deiner eigenen Staffel. Wenn du Mitglied in mehreren OrgUnits (Staffel + Spezialkommandos) bist, kannst du in der Sidebar zwischen ihnen wechseln — die Liste wird vom Backend gegen deine echten Mitgliedschaften geprüft. |
| **Admin** | Du siehst **alle Staffeln** und kannst per Switcher in der Sidebar gezielt eine Staffel wählen oder „Alle Staffeln" (= Cross-Staffel-Sicht). Im Admin-Modus bekommt der Chip den Wert `ALL`. |

Cross-staffel-sichtbar sind außerdem **öffentliche Missionen** (Missions mit `is_internal = false`) und **Warenaufträge** (Job Orders sind per Design ein staffelübergreifender Workspace).

## Dein Profil

Sidebar → **Profile**. Dort siehst du deine Stammdaten (Handle, Rang, Discord, etc.), deine Rollen und das Logo deiner Staffel. Die meisten Felder pflegt der Admin — du kannst dich aber selbst eintragen, wo es Felder zum Editieren gibt.

## Was du als nächstes lesen solltest

- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — wer darf was?
- [Missionen](Missionen) — der häufigste Einstieg für Mitglieder.
- [Warenaufträge](Warenauftraege) — auch für Gäste ohne Login zugänglich.
