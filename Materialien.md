# Handel

Die Sidebar-Gruppe **Handel** bündelt die Material- und Preis-Werkzeuge. Das eigentliche [Lager](Lager) verwaltet die Bestände; hier geht es um Stammdaten, Preise und Profit.

## Material-Übersicht

`/materials` — Katalogliste aller bekannten Materialien (Erze, Komponenten, Trade Goods, …), nach Kategorie gruppiert. Je Material: Name und die Eckpreise (niedrigster Kauf / höchster Verkauf). Klick auf ein Material öffnet die **Material-Detailseite** (`/materials/{id}`) mit allen Preisen je Terminal.

Über den Schalter **„Nach Kategorie gruppieren"** (auf „Materialien" und der Material-Übersicht) lässt sich die Kategorie-Gruppierung abschalten — dann erscheinen alle Materialien alphabetisch sortiert. Die Auswahl wird pro Browser gespeichert.

Die Pflege der Stammdaten erfolgt im [Admin-Bereich](Administration#materialien).

## Preis-Übersicht

`/materials/overview` — die große **Material-×-Terminals-Matrix** mit den UEX-Preisen (Buy/Sell) je Material und Handelsterminal. Damit der Browser bei zehntausenden Zellen nicht einfriert, lädt die Seite die Matrix als kompaktes JSON und zeichnet per virtuellem Scrollen nur die sichtbaren Zeilen.

Filter (Material / System / Loading-Dock / Auto-Load) laufen komplett clientseitig. Die Matrix wird im Browser ~10 Minuten gecacht — Übersichtspreise können einem UEX-Sync daher um bis zu 10 Minuten nacheilen; die Detailseite ist tagesaktuell.

## Profitberechnung

`/materials/profit-calculation` — Tabelle mit erwartetem Profit je Material/System-Kombination, basierend auf einem gewählten **Schiffstyp** (Frachtkapazität) und optionalem System-Filter. Berücksichtigt UEX-Daten und eine konfigurierbare Transfer-Fee (siehe [Administration → Systemeinstellungen](Administration#systemeinstellungen)).

Anwendung: schnell vergleichen, welcher Handels-Loop sich gerade lohnt.

---

UEX-Daten werden vom Backend automatisch (täglich) synchronisiert; ein Admin sieht den Stand und manuelle Korrekturen unter [Admin → UEX-Daten](Administration#uex-daten).
