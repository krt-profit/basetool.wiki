# Hangar

`/hangar` — Verwaltung deiner Schiffe.

## Sichten

- **Mein Hangar** (`/hangar`) — deine eigenen Schiffe.
- **Staffelübersicht** (`/hangar/squadron`) — die Schiffe der ganzen Org-Einheit, nach Schiffstyp aggregiert.

Beide Seiten haben oben ein **Suchfeld für den Schiffstyp**: Es filtert die Tabelle sofort beim Tippen (rein clientseitig, kein Reload); passt nichts, erscheint ein Hinweis statt einer leeren Tabelle.

## Schiff anlegen / bearbeiten

Modal-Dialog mit Feldern: **Hersteller**, **Schiffstyp** (aus den Stammdaten in [Admin → Schiffsdaten](Administration#schiffsdaten)), **Name** (optional), **Versicherung** (LTI / Monate / keine), **Ort**, **Fitted**-Status und — falls du in mehreren Org-Einheiten bist — die besitzende Org-Einheit.

- **Fitted-Status** — Marker „einsatzbereit / nicht einsatzbereit".

## Schiffs-Import

Klappsektion **„Schiffs-Import"** auf der Hangar-Seite: Importiere deine Schiffe aus einem externen Export. Erkannt werden automatisch (keine Auswahl nötig):

- **CCU Game Fleetview** (JSON)
- **HangarXPLOR** (Shiplist-JSON)
- **StarJump FleetViewer** („Hangar Link"-JSON)
- **Fleetyards** (Hangar-Export-JSON; ein dort vergebener Schiffsname wird übernommen)

Schiffe werden primär über ihren Anzeigenamen zugeordnet; greift das nicht, dient ein Slug als Fallback. Nach dem Import zeigt ein Ergebnis-Modal die Zahlen **Importiert**, **Nicht erkannt** und **Übersprungene Duplikate** mit aufklappbaren Listen.

## Home-Location setzen

Der Button **„Home-Location setzen"** setzt alle deine eigenen Schiffe in einem Schritt auf einen gewählten Ort. Die Auswahl kommt aus einer kuratierten Liste der Spiel-Home-Locations (pflegen Admins unter [Orte verwalten](Administration#orte-locations) über den Schalter „Als Home-Location markieren"); ein Bestätigungsdialog zeigt vorab die Anzahl betroffener Schiffe.

## Alle eigenen Schiffe löschen

Klappsektion **„Hangar leeren"** — Bulk-Löschung deiner eigenen Schiffe (nicht der fremden). Erfordert eine Bestätigung im KRT-Modal.

## Staffelübersicht (`/hangar/squadron`)

Aggregiert die Schiffe der Org-Einheit nach **Schiffstyp** (Stückzahl, davon einsatzbereit). **Offiziere und Admins** können je Schiffstyp die **Eigentümer-Detailliste** aufklappen (wer hat welches Schiff, wo, fitted?). Die Aufschlüsselung ist auf die aktive Org-Einheit gescopt — ein auf eine Staffel gepinnter Admin sieht keine Schiffe fremder Org-Einheiten. Admins ohne aktive Bereichsauswahl sehen alle (Hinweis im Seitenkopf).

## Alle Fitted-Status zurücksetzen

Diese Aktion liegt im Admin-Bereich auf der Seite **[Schiffsdaten](Administration#schiffsdaten)** (`/ship-data`): „Alle unfitted" setzt mit Bestätigung **alle** Schiffe auf „nicht einsatzbereit" (z. B. nach einem Patch). Sie ist **Admins** vorbehalten.

## Cross-Org-Einheit

Du siehst **nie** den Hangar einer fremden Org-Einheit. Admins können über den [Switcher](Spezialkommandos#mitgliedschaften--switcher) in den Kontext einer anderen Org-Einheit wechseln.

## Wer darf was?

| Aktion | Mitglied | Offizier | Admin |
|---|:-:|:-:|:-:|
| Eigenen Hangar ansehen & pflegen | x | x | x |
| Staffelübersicht (Stückzahlen) ansehen | x | x | x |
| Eigentümer-Detail je Schiffstyp aufklappen | | x | x |
| Schiffs-Import / eigene Schiffe löschen | x | x | x |
| Schiffe anderer Mitglieder verwalten | | | x |
| Alle Fitted-Status zurücksetzen (Schiffsdaten) | | | x |
