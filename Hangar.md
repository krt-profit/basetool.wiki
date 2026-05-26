# Hangar

`/hangar` — Verwaltung deiner Schiffe.

## Sichten

- **Mein Hangar** (`/hangar`) — deine eigenen Schiffe.
- **Staffel-Hangar** (`/hangar-squadron`) — alle Schiffe der Staffel (sichtbar für alle Mitglieder, schreiben nur Admin).

## Schiff anlegen / bearbeiten

Modal-Dialog mit Feldern: Schiffsname, Schiffs-Typ (aus den Stammdaten in [Admin → Schiffsdaten](Administration#schiffsdaten)), Standort, Fitted-Status, ggf. Notizen.

- **Fitted-Status** — Marker „kampfbereit / nicht kampfbereit". Offiziere und Admin können über „Alle Fitted-Status zurücksetzen" alle Schiffe der Staffel auf „nicht kampfbereit" zurücksetzen (z.B. nach einem Patch).

## FleetView-Import

Klappsektion **„Fleet Import"** auf der Hangar-Seite: Schiffe aus einem externen FleetView-Export als Datei importieren. Nach dem Import siehst du ein Statistik-Modal (importiert / übersprungen / Fehler).

## Alle eigenen Schiffe löschen

Klappsektion **„Alle löschen"** — Bulk-Löschung deiner eigenen Schiffe (nicht der Staffel-Schiffe). Bestätigung erforderlich.

## Wer darf was?

| Aktion | Staffel-Mitglied | Offizier | Admin |
|---|:-:|:-:|:-:|
| Eigenen Hangar ansehen | x | x | x |
| Staffel-Hangar ansehen | x | x | x |
| Eigene Schiffe pflegen | x | x | x |
| Staffel-Hangar pflegen | | | x |
| `resetAllFittedStatus` | | x | x |
| FleetView-Import | x | x | x |

(Hangar-Schreiben wurde mit dem Multi-Squadron-Phase-4-Lockdown auf Admin verengt — Offiziere behalten nur die Bulk-Reset-Aktion.)

## Cross-Staffel

Du siehst **nie** Hangars fremder Staffeln (auch nicht im Staffel-Hangar). Admins können über den Switcher in den Kontext einer anderen Staffel wechseln.
