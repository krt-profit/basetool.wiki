# Handel

Die Sidebar-Gruppe **Handel** bündelt die Material-, Preis- und Blueprint-Werkzeuge. Das eigentliche [Lager](Lager) verwaltet die Bestände; hier geht es um Stammdaten, Preise, Profit und um die Frage, wer welche Blueprint besitzt.

## Material-Übersicht

`/materials` — Katalogliste aller bekannten Materialien (Erze, Komponenten, Trade Goods, …). Je Material: Name und die Eckpreise (niedrigster Kauf / höchster Verkauf). Klick auf ein Material öffnet die **Material-Detailseite** (`/materials/{id}`) mit allen Preisen je Terminal.

Standardmäßig sind die Einträge nach den admin-gepflegten **Material-Kategorien** gruppiert (unsortierte Einträge unter "Unsortiert"). Über den Schalter **„Nach Kategorie gruppieren"** kannst du die Gruppierung abschalten und stattdessen eine flache, alphabetisch nach Materialname sortierte Liste sehen. Die Wahl wird pro Browser gemerkt und nur lokal angewendet — sie ändert keine Daten.

Die Pflege der Stammdaten erfolgt im [Admin-Bereich](Administration#materialien).

### Material-Detailseite

`/materials/{id}` — die Detailansicht eines einzelnen Materials, erreichbar per Klick auf einen Eintrag der Material-Übersicht (oder über den verlinkten Materialnamen in der Profitberechnung). Sie zeigt den Materialnamen, eine optionale Beschreibung und die Tabelle **„Preise und Terminals"**: je Handelsterminal den **Einkaufspreis** und **Verkaufspreis** (in aUEC; fehlt ein Preis, steht dort „-").

Über das Suchfeld **„Terminal suchen"** (mit Vorschlägen) lässt sich die Liste auf bestimmte Terminals filtern; jede Spalte ist per Klick auf den Kopf sortierbar. Die Detailseite ist tagesaktuell — anders als die zwischengespeicherte Preis-Übersicht.

## Preis-Übersicht

`/materials/overview` — die große **Material-×-Terminals-Matrix** mit den UEX-Preisen (Buy/Sell) je Material und Handelsterminal. Damit der Browser bei zehntausenden Zellen nicht einfriert, lädt die Seite die Matrix als kompaktes JSON und zeichnet per virtuellem Scrollen nur die sichtbaren Zeilen.

Die Terminal-Spalten sind nach **Standort gruppiert** (Planet bzw. Location), sodass die Terminals eines Ortes zusammenstehen statt quer über die Matrix verstreut. Wie bei der Material-Übersicht lässt sich die **Kategorie-Gruppierung der Zeilen** über den Schalter **„Nach Kategorie gruppieren"** an- und abschalten; die Einstellung wird pro Browser und pro Seite getrennt gemerkt.

Die Filter (Material / System / Loading-Dock / Auto-Load) werden serverseitig angewendet — die Seite lädt bei jeder Filteränderung nur den passenden Ausschnitt der Matrix nach. Die gesetzte Filterauswahl wird pro Browser gemerkt und beim nächsten Öffnen der Seite automatisch wiederhergestellt; ein Reload setzt sie nicht mehr zurück. Die ungefilterte Matrix wird ~10 Minuten gecacht — Übersichtspreise können einem UEX-Sync daher um bis zu 10 Minuten nacheilen; die Detailseite ist tagesaktuell.

## Profitberechnung

`/materials/profit-calculation` — Tabelle mit erwartetem Profit je Material, basierend auf einem gewählten **Schiff** (dessen Frachtkapazität in SCU) und optionalem System-Filter. Anwendung: schnell vergleichen, welcher Handels-Loop sich gerade lohnt.

**Bedienung:**

1. Oben ein **Schiff** aus der Liste wählen (jeder Eintrag zeigt seine Kapazität in SCU). Erst danach füllt sich die Tabelle — ohne Schiff bleibt sie leer.
2. Optional über **„Systeme einschränken"** die berücksichtigten Sternsysteme eingrenzen (Mehrfachauswahl; Standard ist „Alle Systeme").

Die Tabelle aktualisiert sich bei jeder Änderung automatisch. Schiffs- und Systemauswahl werden **pro Browser gemerkt** und beim nächsten Öffnen der Seite wiederhergestellt. Pro Material zeigt sie:

- **Einkauf (min)** — der niedrigste Kaufpreis je SCU
- **Verkauf (max)** — der höchste Verkaufspreis je SCU
- **Gewinn / SCU** — die Differenz aus Verkauf und Einkauf
- **Marge (%)** — der prozentuale Aufschlag
- **Ladungskosten** — der Einkaufspreis für eine volle Schiffsladung
- **Max Profit** — der Gewinn bei voller Ladung des gewählten Schiffs

Jede Spalte lässt sich per Klick auf den Kopf auf- bzw. absteigend sortieren; der Materialname verlinkt auf die **Material-Detailseite**. Berücksichtigt werden nur **Auto-Load-Terminals**; für die **Hull C** gilt eine Sonderregel beim Loading Dock (beide Hinweise stehen über der Tabelle).

## Blueprint-Verfügbarkeit

`/blueprint-overview` — Sidebar-Eintrag **„Blueprint Availability"** unter Handel. Eine Leitungs-Übersicht: pro Produkt zeigt sie, **wie viele Mitglieder** deiner beaufsichtigten Org-Einheiten die zugehörige Crafting-Blueprint besitzen (mit Drill-down auf die besitzenden Mitglieder, nur per Anzeigename). Sichtbar für Offiziere, SK-Leads, Bereichs-/Organisationsleitung und Admins — einfache Mitglieder sehen den Punkt nicht.

Die ausführliche Beschreibung (wer was sieht, der Profil-Schalter „Blueprints für alle freigeben") steht auf der eigenen Seite **[Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit)**.

## Materialsammelübersicht eines Auftrags

Nicht hier, sondern beim einzelnen Warenauftrag findest du die **Materialsammelübersicht**: eine gebündelte Liste aller dem Auftrag zugeordneten Lagereinträge, in der du je Eintrag Besitzer und Standort umstellen und Einträge als geliefert markieren kannst. Erreichbar über die Übergaben bzw. den Button **„Materialsammelübersicht"** an der aggregierten Materialliste eines Auftrags. Details siehe [Warenaufträge](Warenauftraege).

---

UEX-Daten werden vom Backend automatisch (täglich) synchronisiert; ein Admin sieht den Stand und manuelle Korrekturen unter [Admin → UEX-Daten](Administration#uex-daten). Preise/Zeiten werden in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.

Verwandte Seiten: [Persönliches Inventar](Persoenliches-Inventar) · [Warenaufträge](Warenauftraege) · [Administration](Administration). Die vollständige Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
