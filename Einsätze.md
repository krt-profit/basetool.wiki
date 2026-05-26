# Einsätze

Einsätze sind das Herz der App: gemeinsame Operationen planen, briefen, durchführen und abrechnen.

## Liste

`/missions` — Liste aller Einsätze, die du sehen darfst:

- **Eigene Staffel** — alle Einsätze deiner Staffel.
- **Öffentliche Einsätze** (`is_internal = false`) — staffelübergreifend sichtbar, auch von anderen Staffeln einsehbar.
- **Interne Einsätze** (`is_internal = true`) — nur für die eigene Staffel.

### Filtern

- **Suche** — Freitext-Suche über Name/Beschreibung.
- **Zeitraum** — Datumsbereich (`Von` / `Bis`).
- **Vergangene anzeigen** — per Default werden nur kommende Einsätze gelistet; aktiviere den Haken für alte Einträge.

Im Admin-Modus „Alle Staffeln" siehst du zusätzlich eine Spalte **Staffel** mit dem Kürzel der Owner-Staffel.

## Einsatz anlegen

Auf der Liste oben rechts → **Neu erstellen** (sichtbar für eingeloggte Nutzer).

Pflichtfelder: Name, geplanter Start (UTC im Backend, Anzeige in deiner Lokalzeit), Beschreibung. Optional: Einsatz-Typ, öffentlich/intern, Discord-Link, Ziel-Location, etc.

## Einsatz durchführen

Klick auf einen Einsatz → Detailansicht. Die Detailseite ist als **Mehrspalten-HUD** aufgebaut (auf breiten Bildschirmen zwei Spalten, auf Mobile/Tablet eine), mit aufklappbaren Panels:

- **Stammdaten** — Name, Typ, Zeit, Status, Beschreibung.
- **Teilnehmer** — Mitglieder, die sich angemeldet haben. Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung (kein „Daten veraltet"-Reload-Popup mehr).
- **Schiffe / Loadout** — was wer fliegt.
- **Materialien / Ausrüstung** — was mitgenommen wird.
- **Briefing / Notizen** — freie Felder.
- **Finanzen** — Ein-/Auszahlungen, am Ende Verteilung an Teilnehmer.

Welche Panels du sehen/bearbeiten darfst, hängt von deiner Rolle und davon ab, ob du Einsatz-Owner bist.

## Wer darf was?

| Aktion | Staffel-Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Eigenen Einsatz anlegen | x | x | x | x |
| Eigenen Einsatz bearbeiten | x | x | x | x |
| Fremde Einsätze bearbeiten | | x | x | x |
| Einsatz löschen | | x | x | x |
| Teilnehmer eintragen | x | x | x | x |
| Finanzen verteilen | | | x | x |

## Stale-Data-Reload

Wenn jemand parallel etwas am Einsatz geändert hat, kann es passieren, dass die App dich bittet, die Seite neu zu laden. Das passiert seltener seit dem Fix in PR #247 — siehe [FAQ](FAQ-und-Troubleshooting#warum-werde-ich-zum-neuladen-aufgefordert).
