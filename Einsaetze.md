# Missionen

Missionen sind das Herz der App: gemeinsame Einsätze planen, briefen, durchführen und abrechnen.

## Liste

`/missions` — Liste aller Missionen, die du sehen darfst:

- **Eigene Staffel** — alle Missionen deiner Staffel.
- **Öffentliche Missionen** (`is_internal = false`) — staffelübergreifend sichtbar, auch von anderen Staffeln einsehbar.
- **Interne Missionen** (`is_internal = true`) — nur für die eigene Staffel.

### Filtern

- **Suche** — Freitext-Suche über Name/Beschreibung.
- **Zeitraum** — Datumsbereich (`Von` / `Bis`).
- **Vergangene anzeigen** — per Default werden nur kommende Missionen gelistet; aktiviere den Haken für alte Einträge.

Im Admin-Modus „Alle Staffeln" siehst du zusätzlich eine Spalte **Staffel** mit dem Kürzel der Owner-Staffel.

## Mission anlegen

Auf der Liste oben rechts → **Create New** (sichtbar für eingeloggte Nutzer).

Pflichtfelder: Name, geplanter Start (UTC im Backend, Anzeige in deiner Lokalzeit), Beschreibung. Optional: Mission-Typ, öffentlich/intern, Discord-Link, Ziel-Location, etc.

## Mission durchführen

Klick auf eine Mission → Detailansicht. Die Detailseite ist als **Mehrspalten-HUD** aufgebaut (auf breiten Bildschirmen zwei Spalten, auf mobile/tablet eine), mit aufklappbaren Panels:

- **Stammdaten** — Name, Typ, Zeit, Status, Beschreibung.
- **Teilnehmer** — Mitglieder, die sich angemeldet haben. Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung (kein „Daten veraltet"-Reload-Popup mehr).
- **Schiffe / Loadout** — was wer fliegt.
- **Materialien / Ausrüstung** — was mitgenommen wird.
- **Briefing / Notizen** — freie Felder.
- **Mission-Finanzen** — Ein-/Auszahlungen, am Ende Verteilung an Teilnehmer.

Welche Panels du sehen/bearbeiten darfst, hängt von deiner Rolle und davon ab, ob du Mission-Owner bist.

## Wer darf was?

| Aktion | Member | Mission Manager | Officer | Admin |
|---|:-:|:-:|:-:|:-:|
| Eigene Mission anlegen | x | x | x | x |
| Eigene Mission bearbeiten | x | x | x | x |
| Fremde Missionen bearbeiten | | x | x | x |
| Mission löschen | | x | x | x |
| Teilnehmer eintragen | x | x | x | x |
| Finanzen verteilen | | | x | x |

## Stale-Data-Reload

Wenn jemand parallel etwas an der Mission geändert hat, kann es passieren, dass die App dich bittet, die Seite neu zu laden. Das passiert seltener seit dem Fix in PR #247 — siehe [FAQ](FAQ-und-Troubleshooting#warum-werde-ich-zum-neuladen-aufgefordert).
