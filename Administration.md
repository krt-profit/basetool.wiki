# Administration

Die Administration (`/admin/*`, plus `/members` und `/ship-data`) ist **nur für Admins** — Offiziere haben hier seit dem Phase-4-Lockdown keinen Zugriff mehr. Einzige Ausnahme ist das squadron-scoped [Beförderungssystem](Befoerderungssystem), das Offiziere für die eigene Staffel pflegen.

Visueller Hinweis: Sobald du eine `/admin/*`-Seite betrittst, bekommt der Header ein **ADMIN-Chip** und der Body die CSS-Klasse `.admin-mode`. Das ist ein reiner UX-Hinweis — die Berechtigung erzwingt das Backend.

## Module

### Informationen
`/admin/announcement` — eine staffelweite Ankündigung pflegen (anlegen/ändern/löschen). Eine aktive Ankündigung wird auf der Startseite eingeblendet.

### Mitgliederverwaltung
`/members` (Liste, durchsuchbar) bzw. `/members/{id}/edit` (Edit-Form). Pflegt je Mitglied:

- **Rang** (1–12 für Offiziere, 13–20 für Staffel-Mitglieder),
- **Anzeigename** und **Beschreibung**, Beitrittsdatum,
- die **Staffel-Zuordnung** sowie die Staffel-Flags **Logistiker** / **Einsatz-Manager**.

Die Flags wirken **pro Mitgliedschaft**. Die Flags für ein **Spezialkommando** werden nicht hier, sondern auf der jeweiligen [SK-Detailseite](Spezialkommandos#mitglieder-verwalten) gesetzt; die Edit-Form verlinkt die SK-Mitgliedschaften eines Nutzers.

### Einsatzdaten
`/admin/mission-data` — Stammdaten für Einsätze in drei Spalten: **Aufgaben (Job-Typen)**, **Staffeln** und **Frequenztypen**. Pflege hier wirkt sich direkt auf die Dropdowns in der [Einsatz-Erstellung](Einsätze#einsatz-anlegen) aus.

### Spezialkommandos
`/admin/special-commands` — Cross-Staffel-Arbeitsgruppen anlegen, umbenennen, (de)aktivieren und als profit-fähig markieren; auf der Detailseite die Mitglieder verwalten. Ausführlich: [Spezialkommandos & Bereiche](Spezialkommandos).

### Orte (Locations)
`/admin/locations` — Stammdaten der Orte: Städte, Stationen, Refineries, Trading Posts (inkl. ausgeblendeter). Wird vom [Persönlichen Inventar](Persoenliches-Inventar), den [Raffinerie-Aufträgen](Raffinerie) und der [Preis-Übersicht](Materialien#preis-übersicht) genutzt.

### UEX-Daten
`/admin/uex-data` — konsolidierte Sicht der UEX-Integration: Städte, Raumstationen, Outposts und POIs nach Sternensystem gruppiert, mit den Terminals unter dem jeweiligen Ort. Eingang für die [Preis-Übersicht](Materialien#preis-übersicht) und die [Profitberechnung](Materialien#profitberechnung).

### Schiffsdaten
`/ship-data` — Stammdaten Schiffe: **Hersteller** und **Schiffstypen** (inkl. ausgeblendeter). Hier liegt auch die Aktion **„Alle unfitted"**, die mit Bestätigung alle Schiffe auf „nicht einsatzbereit" zurücksetzt. Wird vom [Hangar](Hangar) genutzt.

### Materialien
`/admin/materials` — Stammdaten Materialien: Name, Kategorie, Standard-Preise, Sichtbarkeit. Über „versteckte anzeigen" sieht man auch nur aus dem SC-Wiki stammende, noch nicht freigegebene Einträge und kann sie sichtbar schalten. Speist die [Material-Übersicht](Materialien#material-übersicht), das [Lager](Lager) und die [Profitberechnung](Materialien#profitberechnung).

### Material-Aliase
`/admin/material-aliases` — Zuordnungstabelle, die externe Namen/Codes (SC-Wiki, UEX) auf interne Materialien abbildet. Sorgt dafür, dass der Sync und die Anzeige dieselbe Ware erkennen, auch wenn sie unterschiedlich heißt.

### Sync-Berichte
`/admin/sync-reports` — Audit-Protokoll der automatischen Synchronisationen (UEX und SC-Wiki), mit Tabs für alle Quellen, nur SC-Wiki oder nur UEX. Berichte lassen sich nach **Alter aufräumen** (alle älter als X Tage löschen, je nach Tab gescopt).

### Blueprints
`/admin/blueprints` — die gesyncten Crafting-Baupläne als Tabelle je Bau-Slot: welche Zutat über ihre Qualität welchen Stat-Beitrag liefert. Je Stat gibt es einen Schieberegler von min. bis max. Zutat-Qualität, der den finalen Stat-Wert live berechnet. Filterbar nach Output-Item oder Wiki-Schlüssel. (Reine Datenbank — getrennt von den [persönlichen Bauplänen](Persoenliches-Inventar#blueprints) der Mitglieder.)

### Systemeinstellungen
`/admin/settings` — globale Konfiguration (alle in einem Formular):

- **Auftrags-Alter-Markierung** — ab wie vielen Tagen ein Warenauftrag gelb bzw. rot gefärbt wird.
- **Raffinerie-Rundung** — wie Units → SCU gerundet werden (`Auf` / `Ab` / `kaufmännisch`).
- **Überweisungsgebühr** — Satz für die [Operations-Auszahlung](Operationen#auszahlung) und die [Profitberechnung](Materialien#profitberechnung).
- **Beförderungssystem** — pro Staffel an/aus (siehe [Beförderungssystem](Befoerderungssystem)).
- **Profit-Fähigkeit** — pro Staffel **und** pro SK: ob die Einheit als **bearbeitende Einheit** eines [Warenauftrags](Warenauftraege) wählbar ist.
- **Eingangs-Spezialkommando** — welchem SK anonym (ohne Login) erstellte Aufträge zugewiesen werden.

### Persönliches Inventar (Admin)
`/admin/personal-inventory` — Verwaltung **fremder** Inventare. Mitglied wählen, dessen [Items](Persoenliches-Inventar#items) ansehen/pflegen — z. B. wenn jemand offline ist und Items umgebucht werden müssen.

### Persönliche Blueprints (Admin)
`/admin/personal-blueprints` — dasselbe für die [freigeschalteten Baupläne](Persoenliches-Inventar#blueprints) eines Mitglieds (Mehrfach-Hinzufügen und SCMDB-Import wie auf der Nutzerseite).

---

## Aktiven Bereich umschalten

Sidebar → **Switcher** unter den Navi-Links. Admins können:

- eine konkrete Staffel / ein SK auswählen (pinnen) — alle Listen werden darauf gefiltert,
- „Alle Bereiche" wählen — übergreifende Sicht mit zusätzlichen Spalten (Org-Einheit-Kürzel).

Die Auswahl wird in der Session (Redis) persistiert und überlebt Reloads/Neustarts. Details und das Verhalten für Nicht-Admins: [Spezialkommandos & Bereiche](Spezialkommandos#mitgliedschaften--switcher).
