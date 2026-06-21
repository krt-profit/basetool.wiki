# Einsätze

Einsätze sind das Herz der App: gemeinsame Operationen planen, briefen, durchführen und abrechnen. Im UI heißt die Liste **Einsatzverwaltung** (`/missions`). Jeder Einsatz gehört zu einer **Org-Einheit** — einer Staffel (SQUADRON) oder einem Spezialkommando/SK (SPECIAL_COMMAND). Alle Zeiten werden in UTC gespeichert und in deiner Lokalzeit (Europe/Berlin) angezeigt.

## Liste

`/missions` zeigt alle Einsätze, die du sehen darfst:

- **Eigene Org-Einheit** — alle Einsätze deiner Staffel / deines SK.
- **Öffentliche Einsätze** (nicht intern) — staffelübergreifend sichtbar, auch von anderen Org-Einheiten.
- **Interne Einsätze** — nur für die eigene Org-Einheit (für Mitglieder-oder-höher).

Die Liste ist auch für **Outsider** offen — sowohl für anonyme Besucher als auch für angemeldete Nutzer ganz ohne Rolle (Gast). Sie sehen nur geplante/aktive, nicht-interne Einsätze; sensible Felder sind serverseitig entfernt (siehe [Outsider-Sicht](#outsider-sicht-zwei-redaktionsstufen)).

### Filtern

- **Suche** — Freitext über den Einsatznamen.
- **Von / Bis** — Datumsbereich über den geplanten Start.
- **Vergangene anzeigen** (nur angemeldet) — per Default werden nur geplante/aktive Einsätze gelistet; Haken setzen für abgeschlossene/abgebrochene.

Die Liste aktualisiert sich beim Filtern per AJAX ohne vollen Reload. Im Admin-Modus „Alle Bereiche" gibt es zusätzlich die Spalte **Staffel** mit dem Kürzel der Owner-Org-Einheit. Den aktiven Bereich/Kontext schaltest du über den Sidebar-Switcher **„Aktiver Bereich"** um; er steht im Anwendungstitel (Kopfzeile + Browser-Tab).

## Einsatz anlegen

Auf der Liste oben rechts → **Neuer Einsatz** (`/missions/new`, sichtbar für eingeloggte Nutzer). Pflichtfeld ist der Name; dazu kommen geplanter Start/Ende, Treffpunkt-Zeit, Beschreibung (Markdown), Kalender-Link, der **Intern**-Schalter und optional die Zuordnung zu einer [Operation](Operationen). Das Anlege-Formular wird ohne Tabs gerendert.

### Einsatz ohne Org-Einheit (Bereichsleitung/OL)

Ein angemeldeter Nutzer **ohne** Staffel-/SK-Mitgliedschaft (z. B. die Bereichsleitung oder Organisationsleitung) kann trotzdem einen Einsatz anlegen. Statt einer Ablehnung entsteht ein **ownerless** Einsatz, der weiterhin über den Ersteller zurechenbar bleibt:

- **nicht intern → für alle sichtbar** (auch anonym/Gast),
- **intern → nur für Mitglieder-oder-höher** sichtbar.

Das Bearbeiten folgt dem üblichen Management-Gate (Owner, Co-Manager, Einsatz-Manager/Offizier, Admin) — ohne Staffel-Scope-Einengung.

## Einsatz-Status

`Geplant` → `Aktiv` → `Abgeschlossen` (oder `Abgebrochen`). Den Status setzt du in der Verwaltung. Sobald ein Einsatz **tatsächliche** Start-/Endzeiten hat, werden die Teilnahme-Anteile (für Auszahlungen) endgültig.

## Einsatz-Detail

Klick auf einen Einsatz → Detailansicht (`/missions/{id}`). Sie ist als **Mehrspalten-HUD** mit **Tabs** aufgebaut. Der aktive Tab steht in der URL (`?tab=ueb|crew|fin|verw`) — Deeplinks und der Browser-Zurück-Button funktionieren also direkt. Oben sitzt eine Kopfzeile (Titel, Org-Einheit-Badge, Status, „Anmelden") und eine Faktenleiste (geplanter Start, Treffpunkt, Teilnehmerzahl, eingecheckt, Finanzsumme für Mitglieder).

### Übersicht (`?tab=ueb`)
Read-only-Landing-Tab: Briefing/Beschreibung (Markdown, nur Mitglieder), Zeitplan / Funk / Leitung als Liste, dein persönlicher Teilnahme-Status und eine Sprungkarte zur Wirtschaft.

### Teilnehmer & Einheiten (`?tab=crew`)
Das **Crew-Board**: Mitglieder **und Gäste** melden sich hier an und werden Einheiten zugeordnet.

- **Anmeldung:** Gäste ohne Login tragen einen freien Namen ein und wählen ihre Org-Einheit(en). Für angemeldete Nutzer werden die Org-Einheiten automatisch aus den Mitgliedschaften abgeleitet.
- Je Teilnehmer: **Aufgabenwunsch** und vom Manager **zugewiesener Job**, **zugeordnete Einheit** (Schiff), **Check-In/Check-Out** (nur während der Einsatz läuft), errechneter **Teilnahme-Anteil (%)** und die **Auszahlungsart** (`Auszahlen` oder `Spenden`).
- **Auszahlungsart-Vorbelegung:** Beim Anmelden ist die Auszahlungsart aus deiner Profil-Einstellung **„Standard-Auszahlungsart"** (auf [Erste-Schritte](Erste-Schritte) bzw. im Profil gesetzt) vorbelegt — pro Einsatz aber weiter frei änderbar. Wer nie etwas einstellt, wird wie bisher als `Auszahlen` angemeldet; eine spätere Änderung der Profil-Vorgabe wirkt nur **vorwärts** und ändert bestehende Teilnahmen nicht. Gäste haben kein Profil und werden immer als `Auszahlen` angemeldet.
- **Zuordnung** zu einer Einheit läuft per Drag & Drop, per Klick (Person wählen → Ziel klicken) oder per Tastatur; Ablegen im Pool „Ohne Einheit" hebt die Zuordnung auf.
- Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung.
- **Einheiten** = Schiffe im Einsatz: Name, Schiffstyp/Schiff, Verantwortlicher, **High Value Unit**-Marker, **Frequenz** und Notiz. Das Schiff-Dropdown bietet nur Schiffe an, deren Besitzer als **Teilnehmer eingetragen** ist (auch aus anderen Org-Einheiten); ein zugewiesenes Schiff bleibt erhalten, selbst wenn sein Besitzer den Einsatz verlässt.

### Finanzen & Auszahlung (`?tab=fin`)
Einnahmen/Ausgaben je Nutzer mit Notiz und Gesamtsumme (in aUEC), die Auszahlungstabelle und die Wirtschafts-Abschnitte. Das **Finanz-Ledger ist Mitglieder-only** — anonyme und rollenlose Gäste haben hier keinen Zugriff. Bearbeiten/löschen darf nur der eigene Eintrag bzw. Offizier/Admin. Verknüpfte [Raffinerieaufträge](Raffinerie) erscheinen automatisch als Ausgabe.

### Verwaltung (`?tab=verw`)
Nur sichtbar, wenn du den Einsatz verwalten darfst. Enthält das Stammdaten-Formular, die **Organisation** (Partyleiter, Frequenzen), **Owner & Co-Manager** und die Löschaktion (nur Admin).

- **Co-Manager** — weitere Nutzer, die den Einsatz mitverwalten dürfen.
- **Besitzer** — Owner des Einsatzes (Standard: der Ersteller); übertragbar.
- **Partyleiter** — ein bestehender Nutzer **oder** ein freier (auch anonymer) Name. Eindeutige Eingaben werden auf das Mitglied aufgelöst, unbekannte bleiben Freitext.

> Mehrere Einsätze klammert man über eine [Operation](Operationen) — dort läuft auch die gemeinsame **Auszahlung**.

## Outsider-Sicht (zwei Redaktionsstufen)

„Outsider" sind **anonyme Besucher und angemeldete Gäste ohne Rolle** — beide werden auf der Einsatz-Fläche identisch behandelt. Sie sehen nur **nicht-interne** Einsätze, und die Detailantwort wird serverseitig bereinigt:

- **Entfernt:** die Beschreibung und alle Teilnehmer-PII (E-Mail, Realname); sichtbar bleibt nur das öffentliche Callsign.
- **Sichtbar bleiben:** Organisation, Teilnehmerliste (PII-bereinigt), Einheiten, Frequenzen, **Auszahlungsart**, dazu Name, Zeitplan, Status, Kalenderlink, Teilnehmerzähler und Partyleiter.
- **Nur für Mitglieder:** das Finanz-Ledger.
- **Für Outsider unsichtbar:** interne sowie vergangene (`Abgeschlossen`/`Abgebrochen`) Einsätze.

## Nächster Einsatz (Startseite)

Auf der [Startseite](Home) zeigt das Banner **„Nächster Einsatz"** den nächsten geplanten/aktiven Einsatz **deiner eigenen Org-Einheit(en)** — nicht den organisationsweit nächsten:

- Einfaches Mitglied → der nächste Einsatz der eigenen Staffel/SK (intern **und** öffentlich).
- Bereichsleitung → der nächste über ihre untergeordneten Staffeln/SKs; Organisationsleitung → über alle Org-Einheiten.
- Nutzer **ohne** Org-Einheit (anonym, brandneues Konto, Admin im „Alle Staffeln"-Modus) → der organisationsweit nächste Einsatz (für Gäste nur öffentlich).

Abgeschlossene/abgebrochene Einsätze tauchen im Banner nie auf, auch nicht mit Zukunfts-Startzeit.

## Wer darf was?

| Aktion | Outsider (Anonym/Gast) | Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Nicht-interne Einsätze ansehen (redigiert) | x | x | x | x | x |
| Als (Gast-)Teilnehmer beitreten / ein-/auschecken / Auszahlungsart wählen | x | x | x | x | x |
| Finanz-Ledger sehen / Finanz-Eintrag anlegen | | x | x | x | x |
| Eigenen Einsatz anlegen & verwalten | | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | | x | x | x |
| Einsatz löschen | | | | | x |

Einsatz-Manager/Offiziere verwalten Einsätze **im eigenen Org-Einheit-Scope**; Owner/Co-Manager verwalten ihren eigenen Einsatz unabhängig davon. Die vollständige, autoritative Rechte-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

Mehr zu Rollen und Berechtigungen: [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen).
