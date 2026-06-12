# Erste Schritte

## Anmeldung (SSO via Keycloak)

Die App hat kein eigenes Passwort-Login. Klick in der Sidebar auf **Login** — du landest auf der Keycloak-Anmeldeseite im KRT Look und meldest dich dort mit deinem persönlichen Account an. Danach wirst du zurück auf die App geleitet.

- **Erste Anmeldung?** Falls dein Account noch nicht in Keycloak liegt, wende dich an einen Admin.
- **Angemeldet bleiben:** Die Option ist standardmäßig aktiv — eine Anmeldung bleibt bei regelmäßiger Nutzung gleitend bis zu **30 Tage** bestehen und übersteht auch das Schließen des Browsers.
- **Session abgelaufen?** Die App versucht einen stillen Re-Login (`prompt=none`). Wenn das fehlschlägt, siehst du wieder den Login-Screen — einfach erneut anmelden.
- **Verdächtige URLs (z. B. `/wp-admin/`)** beantwortet die App direkt mit 404 — das ist Bot-Schutz und kein Defekt.

## Auch ohne Login nutzbar

Ein Teil der App ist bewusst öffentlich, damit Auftraggeber und Gäste ohne Account mitarbeiten können. Ohne Anmeldung kannst du:

- **öffentliche [Einsätze](Einsätze)** ansehen (Detailansicht ohne Beschreibung; Teilnehmer nur mit Callsign) und dich als Gast (mit frei wählbarem Namen) anmelden, ein-/auschecken und deine Auszahlungsart wählen,
- **[Warenaufträge](Warenauftraege) anlegen** (Sidebar → „Neuen Auftrag anlegen"),
- die Rechtsseiten ([Impressum](https://profit-base.online/impressum), Datenschutz, Nutzungsbedingungen) lesen.

Alles andere (Lager, Hangar, Raffinerie, persönliches Inventar, Operationen-Details, Einsatz-Finanzen, Admin) erfordert eine Anmeldung.

## Sprache wechseln

Unten in der Sidebar siehst du einen **DE/EN-Umschalter**. Klicke die gewünschte Flagge — die aktuelle Seite lädt mit dem neuen `?lang=` neu. Die Auswahl bleibt über ein Cookie bestehen.

## Navigation (Sidebar)

Die Sidebar ist in **einklappbare, thematische Gruppen** gegliedert (Einsatzplanung, Flotte & Logistik, Handel, Persönlich, Beförderung, Organisation, Administration, Rechtliches). Die Gruppen merken sich pro Browser ihren Auf-/Zu-Zustand und öffnen automatisch den Bereich der aktuellen Seite; der aktive Menüpunkt wird hervorgehoben.

## Bereich / aktiver Kontext

Daten im Basetool gehören jeweils einer **Org-Einheit** — das ist entweder eine **Staffel** oder ein **Spezialkommando (SK)**. Mehr dazu: [Spezialkommandos & Bereiche](Spezialkommandos).

Oben rechts (bei eingeloggten Nutzern) klebt ein kleines **Chip** namens *Bereichskontext*. Es zeigt deinen aktiven Bereich mit Kürzel (z. B. `IRI`) und einer Markierung, ob es eine **Staffel** oder ein **SK** ist.

| Wer | Was kann man umschalten? |
|---|---|
| **Staffel-Mitglieder / Offiziere / Logistiker** | Du siehst die Daten deiner eigenen Org-Einheit(en). Bist du Mitglied in mehreren (Staffel + Spezialkommandos), erscheint in der Sidebar ein **Switcher** („Aktiver Bereich"), mit dem du zwischen ihnen wechselst. Die Auswahl wird gegen deine echten Mitgliedschaften geprüft — ein manipulierter Wechsel kann deine Sicht nicht erweitern. |
| **Admin** | Du siehst standardmäßig **alle Org-Einheiten** und kannst per Switcher gezielt eine Staffel/ein SK „pinnen" oder „Alle Bereiche" (= übergreifende Sicht) wählen. Ohne Pin zeigt das Chip den All-Modus an. Mit Pin siehst du dieselbe (eingeschränkte) Sicht wie ein Mitglied dieses Bereichs. |

**Über die eigene Org-Einheit hinaus sichtbar** sind außerdem:

- **öffentliche [Einsätze](Einsätze)** (`is_internal = false`) — staffelübergreifend einsehbar,
- **[Warenaufträge](Warenauftraege) eines Spezialkommandos** — die zentrale SK-Warteschlange ist ein gemeinsamer Arbeitsraum aller Profit-Staffeln (Aufträge einer *Staffel* bleiben dagegen privat).

Der Switcher-Stand wird in deiner Session (Redis) gespeichert und überlebt Reloads/Neustarts.

## Dein Profil

Sidebar → **Profil** (`/profile`). Dort siehst du deine Stammdaten aus Keycloak (Benutzername, Vor-/Nachname, E-Mail), deinen Rang, deinen Anzeigenamen, deine Beschreibung und wie lange du in der Staffel bist. **Anzeigename** und **Beschreibung** kannst du selbst bearbeiten und speichern; Name/E-Mail änderst du über den verlinkten Keycloak-Account-Manager.

Außerdem legst du hier deine persönliche **Standard-Auszahlungsart** fest (`Auszahlen` oder `Spenden`) — sie wird bei jeder [Einsatz-Anmeldung](Einsätze#teilnehmer--einheiten) vorausgewählt und bleibt pro Einsatz änderbar.

## Was du als Nächstes lesen solltest

- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — wer darf was?
- [Spezialkommandos & Bereiche](Spezialkommandos) — wie Sichtbarkeit und Mitgliedschaften funktionieren.
- [Einsätze](Einsätze) — der häufigste Einstieg für Staffel-Mitglieder.
- [Warenaufträge](Warenauftraege) — auch für Gäste ohne Login zugänglich.
