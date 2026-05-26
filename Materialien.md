# Materialien

Sammelseite für alle Material-Werkzeuge — das eigentliche Lager liegt unter [Lager](Lager).

Drei Werkzeuge in der Sidebar unter **Materialien**:

## Material-Liste

`/materials` — Stammdatenliste aller bekannten Materialien (Erze, Komponenten, Trade Goods, etc.) mit:

- Name, Kategorie, ggf. Manufacturer
- Standard-Preis und Standard-Refinery-Output
- Sortier- und Filterfunktionen

Pflege der Stammdaten erfolgt im [Admin-Bereich](Administration#materialien).

## Material-Übersicht

`/materials/overview` — Planeten-Matrix: pro Material × System/Planet die durchschnittlichen UEX-Preise (Buy/Sell) und Verfügbarkeit. Hilft beim Beantworten von „wo verkaufe ich Erz am besten?".

Filter:

- **Material** — Mehrfachauswahl.
- **System** — Mehrfachauswahl (Stanton, Pyro, …).

## Profitberechnung

`/materials/profit-calculation` — Tabelle mit erwartetem Profit je Material/System-Kombination. Berücksichtigt UEX-Daten und (auf Wunsch) eine Transfer-Fee (konfigurierbar in [Administration → Systemeinstellungen](Administration#systemeinstellungen)).

Anwendung: schnell vergleichen, welcher Loop sich gerade lohnt.

---

UEX-Daten werden vom Backend synchron gepflegt; ein Admin kann den Stand und manuelle Werte unter [Admin → UEX-Daten](Administration#uex-daten) einsehen.
