# Einsätze

Einsätze sind das Herz der App: gemeinsame Operationen planen, briefen, durchführen und abrechnen. Im UI heißt die Liste **Einsatzverwaltung** (`/missions`).

## Liste

`/missions` zeigt alle Einsätze, die du sehen darfst:

- **Eigene Org-Einheit** — alle Einsätze deiner Staffel / deines SK.
- **Öffentliche Einsätze** (`is_internal = false`) — staffelübergreifend sichtbar, auch von anderen Org-Einheiten.
- **Interne Einsätze** (`is_internal = true`) — nur für die eigene Org-Einheit.

Die Liste ist auch für **anonyme Besucher** offen (sie sehen nur geplante/aktive, nicht-interne Einsätze; sensible Felder sind serverseitig entfernt).

### Filtern

- **Suche** — Freitext über den Einsatznamen.
- **Von / Bis** — Datumsbereich über den geplanten Start.
- **Vergangene anzeigen** (nur angemeldet) — per Default werden nur geplante/aktive Einsätze gelistet; Haken setzen für abgeschlossene/abgebrochene.

Die Liste aktualisiert sich beim Filtern per AJAX ohne vollen Reload. Im Admin-Modus „Alle Bereiche" gibt es zusätzlich die Spalte **Staffel** mit dem Kürzel der Owner-Org-Einheit.

## Einsatz anlegen

Auf der Liste oben rechts → **Neuer Einsatz** (`/missions/new`, sichtbar für eingeloggte Nutzer).

Pflichtfeld ist der Name; dazu kommen geplanter Start/Ende, Treffpunkt-Zeit, Beschreibung, Kalender-Link, der **Intern**-Schalter und optional die Zuordnung zu einer [Operation](Operationen). Alle Zeiten werden in UTC gespeichert und in deiner Lokalzeit angezeigt.

## Einsatz-Status

`Geplant` → `Aktiv` → `Abgeschlossen` (oder `Abgebrochen`). Den Status setzt du in den Stammdaten. Sobald ein Einsatz **tatsächliche** Start-/Endzeiten hat, werden die Teilnahme-Anteile (für Auszahlungen) endgültig.

## Einsatz-Detail

Klick auf einen Einsatz → Detailansicht. Sie ist als **Mehrspalten-HUD** aufgebaut (auf breiten Bildschirmen zwei Spalten, auf Mobile/Tablet eine) mit aufklappbaren Panels:

### Details (Stammdaten)
Name, Beschreibung, Status, Treffpunkt/geplante & tatsächliche Zeiten, Kalender-Link, Intern-Flag, Operations-Verknüpfung.

### Organisation
- **Co-Manager** — weitere Nutzer, die den Einsatz mitverwalten dürfen.
- **Besitzer** — Owner des Einsatzes (Standard: der Ersteller); übertragbar.
- **Partyleiter** — ein bestehender Nutzer **oder** ein freier (auch anonymer) Name. Eindeutige Eingaben werden auf das Mitglied aufgelöst, unbekannte bleiben Freitext. Wird mit der gleichen Such-Mechanik wie beim Teilnehmer-Hinzufügen gesetzt.

### Teilnehmer
Mitglieder **und Gäste** melden sich hier an:

- **Gäste ohne Login** tragen einen freien Namen ein und wählen ihre Org-Einheit(en). Für angemeldete Nutzer werden die Org-Einheiten automatisch aus den Mitgliedschaften abgeleitet.
- Je Teilnehmer: **Aufgabenwunsch** und vom Manager **zugewiesener Job**, **zugeordnete Einheit** (Schiff), **Check-In/Check-Out**, errechneter **Teilnahme-Anteil (%)** und die **Auszahlungsart** (`Auszahlen` oder `Spenden`).
- Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung (kein „Daten veraltet"-Reload mehr).

### Einheiten & Crew
- **Einheiten** = Schiffe im Einsatz: Name, Schiffstyp/Schiff, **High Value Unit**-Marker, **Frequenz**.
- Das Schiff-Dropdown bietet nur Schiffe an, deren Besitzer als **Teilnehmer eingetragen** ist (auch Teilnehmer aus anderen Org-Einheiten). Ein bereits zugewiesenes Schiff bleibt erhalten, selbst wenn sein Besitzer den Einsatz verlässt.
- **Crew** — Teilnehmer einer Einheit zuordnen und ihre Job-Typen festlegen.

### Finanzen
Einnahmen/Ausgaben je Nutzer mit Notiz und Gesamtsumme (in aUEC). **Finanz-Einträge anlegen** darf auch ein Gast (zu einem sichtbaren Einsatz); bearbeiten/löschen nur angemeldete Nutzer (eigener Eintrag bzw. Offizier/Admin). Verknüpfte [Raffinerieaufträge](Raffinerie) erscheinen automatisch als Ausgabe.

### Wirtschaft
Verknüpfte Raffinerieaufträge und Lagereinträge des Einsatzes (eingeklappt).

> Welche Panels du bearbeiten darfst, hängt von deiner Rolle und davon ab, ob du Owner/Co-Manager bist. Mehrere Einsätze klammert man über eine [Operation](Operationen) — dort läuft auch die gemeinsame **Auszahlung**.

## Wer darf was?

| Aktion | Anonym/Gast | Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Öffentliche Einsätze ansehen | x | x | x | x | x |
| Als (Gast-)Teilnehmer beitreten / ein-/auschecken / Auszahlungsart wählen | x | x | x | x | x |
| Finanz-Eintrag anlegen | x | x | x | x | x |
| Eigenen Einsatz anlegen & verwalten | | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | | x | x | x |
| Einsatz löschen | | | | | x |

Einsatz-Manager/Offiziere verwalten zusätzlich Einsätze **im eigenen Org-Einheit-Scope**; Owner/Co-Manager verwalten ihren eigenen Einsatz unabhängig davon.
