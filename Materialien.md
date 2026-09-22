# Handel

Die Sidebar-Gruppe **Handel** bündelt drei Werkzeuge rund um Materialien und Preise: **Material-Übersicht**, **Preis-Übersicht** und **Profitberechnung**. Das eigentliche [Lager](Lager) verwaltet die Bestände; hier geht es um Materialien, Preise und Profit.

## Material-Übersicht

Katalogliste aller bekannten Materialien (Erze, Komponenten, Trade Goods, …) als Karten. Je Material: Name und die Eckpreise **„Min. Einkaufspreis"** / **„Max. Verkaufspreis"**; ein Warnsymbol markiert illegale bzw. flüchtige Materialien (Tooltip beim Überfahren). Das Suchfeld **„Material suchen..."** filtert die Karten sofort. Klick auf ein Material öffnet die **Material-Detailseite** mit allen Preisen je Terminal.

Standardmäßig sind die Einträge nach den admin-gepflegten **Material-Kategorien** gruppiert (unsortierte Einträge unter "Unsortiert"). Über den Schalter **„Nach Kategorie gruppieren"** kannst du die Gruppierung abschalten und stattdessen eine flache, alphabetisch nach Materialname sortierte Liste sehen. Die Wahl wird pro Browser gemerkt und nur lokal angewendet — sie ändert keine Daten.

Die Pflege der Stammdaten erfolgt im [Admin-Bereich](Administration#materialien).

### Material-Detailseite

Die Detailansicht eines einzelnen Materials, erreichbar per Klick auf einen Eintrag der Material-Übersicht (oder über den verlinkten Materialnamen in der Profitberechnung). Sie zeigt den Materialnamen, eine optionale Beschreibung und die Tabelle **„Preise und Terminals"**: je Handelsterminal den **Einkaufspreis** und **Verkaufspreis** (in aUEC; fehlt ein Preis, steht dort „-").

Über das Suchfeld **„Terminal suchen..."** (mit Vorschlägen) lässt sich die Liste auf bestimmte Terminals filtern; jede Spalte ist per Klick auf den Kopf sortierbar. Die Detailseite ist tagesaktuell — anders als die zwischengespeicherte Preis-Übersicht.

## Preis-Übersicht

Die große **Material-×-Terminals-Matrix** mit den UEX-Preisen (Buy/Sell) je Material und Handelsterminal. Damit der Browser bei zehntausenden Zellen nicht einfriert, lädt die Seite die Matrix als kompaktes JSON und zeichnet per virtuellem Scrollen nur die sichtbaren Zeilen.

Die Terminal-Spalten sind nach **Standort gruppiert** (Planet bzw. Location), sodass die Terminals eines Ortes zusammenstehen statt quer über die Matrix verstreut. Wie bei der Material-Übersicht lässt sich die **Kategorie-Gruppierung der Zeilen** über den Schalter **„Nach Kategorie gruppieren"** an- und abschalten; die Einstellung wird pro Browser und pro Seite getrennt gemerkt.

Die Filter (**„Material filtern"**, **„System filtern"**, **„Hat Loading Dock"**, **„Hat Auto Load"**) werden serverseitig angewendet — die Seite lädt bei jeder Filteränderung nur den passenden Ausschnitt der Matrix nach. Die gesetzte Filterauswahl wird pro Browser gemerkt und beim nächsten Öffnen der Seite automatisch wiederhergestellt; ein Reload setzt sie nicht mehr zurück. Die ungefilterte Matrix wird bis zu 10 Minuten zwischengespeichert — Übersichtspreise können einem UEX-Abgleich daher um bis zu 10 Minuten nacheilen; gefilterte Ansichten und die Detailseite zeigen immer den aktuellen Stand.

## Profitberechnung

Tabelle mit erwartetem Profit je Material, basierend auf einem gewählten **Schiff** (dessen Frachtkapazität in SCU) und optionalem System-Filter. Anwendung: schnell vergleichen, welcher Handels-Loop sich gerade lohnt.

**Bedienung:**

1. Oben unter **„Schiff wählen"** ein Schiff aus der Liste wählen (jeder Eintrag zeigt seine Kapazität in SCU). Erst danach füllt sich die Tabelle — ohne Schiff bleibt sie leer.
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

Die Übersicht, wer welchen Crafting-Bauplan besitzt, gehört nicht zur Gruppe *Handel*: Sie liegt unter *Flotte & Logistik* und ist Leitungsrollen vorbehalten. Beschreibung auf der eigenen Seite **[Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit)**.

## Materialsammelübersicht eines Auftrags

Nicht hier, sondern beim einzelnen Warenauftrag findest du die **Materialsammelübersicht**: eine gebündelte Liste aller dem Auftrag zugeordneten Lagereinträge, in der du je Eintrag Besitzer und Standort umstellen und Einträge als geliefert markieren kannst. Erreichbar über die Übergaben bzw. den Button **„Materialsammelübersicht"** an der aggregierten Materialliste eines Auftrags. Details siehe [Warenaufträge](Warenauftraege).

---

Die UEX-Preise werden automatisch einmal täglich abgeglichen; ein Admin sieht den Stand und kann unter [Administration → UEX-Daten](Administration#uex-daten) nachsteuern. Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.

Verwandte Seiten: [Persönliches Inventar](Persoenliches-Inventar) · [Warenaufträge](Warenauftraege) · [Administration](Administration). Die vollständige Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
