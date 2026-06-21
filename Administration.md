# Administration

Die Administration (`/admin/*`, plus `/members` und `/ship-data`) ist **nur für Admins** — Offiziere haben hier seit dem Phase-4-Lockdown keinen Zugriff mehr. Einzige Ausnahme ist das staffel-gescopte [Beförderungssystem](Befoerderungssystem), das Offiziere für die eigene Staffel pflegen.

Visueller Hinweis: Sobald du eine `/admin/*`-Seite betrittst, bekommt der Header ein **ADMIN-Chip** und der Body die CSS-Klasse `.admin-mode`. Das ist ein reiner UX-Hinweis — die Berechtigung erzwingt das Backend (`hasRole('ADMIN')`).

Das Admin-Menü in der Sidebar ist in vier Gruppen unterteilt: **Benutzer & Inhalte**, **Stammdaten**, **Bank** und **System & Daten**. Die wichtigsten Rechte findest du knapp unten; die maßgebliche Rechte-Matrix steht im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Benutzer & Inhalte

### Mitgliederverwaltung
`/members` (Liste, durchsuchbar) bzw. `/members/{id}/edit` (Edit-Form). Pflegt je Mitglied:

- **Rang** (1–12 für Offiziere, 13–20 für Staffel-Mitglieder),
- **Anzeigename** und **Beschreibung**, Beitrittsdatum,
- die **Staffel-Zuordnung** sowie die Staffel-Flags **Logistiker** (LOGISTICIAN) / **Einsatz-Manager** (MISSION_MANAGER).

Die Flags wirken **pro Mitgliedschaft**. Die Flags für ein **Spezialkommando** werden nicht hier, sondern auf der jeweiligen SK-Detailseite gesetzt; die Edit-Form verlinkt die SK-Mitgliedschaften eines Nutzers. Mehr zum Org-Modell: [Organisation](Organisation).

### Spezialkommandos
`/admin/special-commands` — Spezialkommandos (cross-Staffel-Arbeitsgruppen) anlegen, umbenennen, (de)aktivieren und als profit-fähig (auftragsbearbeitend) markieren; auf der Detailseite die Mitglieder verwalten. Ausführlich: [Organisation](Organisation).

### Organisationsstruktur
`/admin/org-structure` — die Hierarchie pflegen: **Bereiche** und die **Organisationsleitung (OL)** anlegen und Einheiten einordnen. Hier ordnest du Staffeln/Spezialkommandos einem Bereich zu und Bereiche der OL (Spalte „Übergeordnete Einheit"). Die **Besetzung der Leitungsrollen** (Bereichsleitung usw.) erfolgt nicht hier, sondern im [Organigramm](Organigramm) — die Seite verlinkt dorthin.

### Informationen
`/admin/announcement` — eine Ankündigung pflegen (anlegen/ändern/löschen). Eine aktive Ankündigung wird angemeldeten Nutzern eingeblendet.

## Stammdaten

### Missionsdaten
`/admin/mission-data` — Stammdaten für Einsätze in drei Spalten: **Aufgaben (Job-Typen)**, **Staffeln** und **Frequenztypen**. Pflege hier wirkt sich direkt auf die Dropdowns in der [Einsatz-Erstellung](Einsätze) aus.

### Orte (Locations)
`/admin/locations` — Stammdaten der Orte: Städte, Stationen, Refineries, Trading Posts (inkl. ausgeblendeter). Wird vom [Persönlichen Inventar](Persoenliches-Inventar), den [Raffinerie-Aufträgen](Raffinerie) und der [Preis-Übersicht](Materialien) genutzt.

### Schiffsdaten
`/ship-data` — Stammdaten Schiffe: **Hersteller** und **Schiffstypen** (inkl. ausgeblendeter). Hier liegt auch die Aktion **„Alle unfitted"**, die mit Bestätigung alle Schiffe auf „nicht einsatzbereit" zurücksetzt. Wird vom [Hangar](Hangar) genutzt.

### Materialien
`/admin/materials` — Stammdaten Materialien: Name, Kategorie, Standard-Preise, Sichtbarkeit. Über „versteckte anzeigen" sieht man auch nur aus dem SC-Wiki stammende, noch nicht freigegebene Einträge und kann sie sichtbar schalten. Speist die [Material-Übersicht](Materialien), das [Lager](Lager) und die Profitberechnung.

### Material-Aliase
`/admin/material-aliases` — Zuordnungstabelle, die externe Namen/Codes (SC-Wiki, UEX) auf interne Materialien abbildet. Sorgt dafür, dass der Sync und die Anzeige dieselbe Ware erkennen, auch wenn sie unterschiedlich heißt.

### Blueprints
`/admin/blueprints` — die gesyncten Crafting-Baupläne als Tabelle je Bau-Slot: welche Zutat über ihre Qualität welchen Stat-Beitrag liefert. Je Stat gibt es einen Schieberegler von min. bis max. Zutat-Qualität, der den finalen Stat-Wert live berechnet. Filterbar nach Output-Item oder Wiki-Schlüssel. (Reine Datenbank — getrennt von den persönlichen Bauplänen der Mitglieder, siehe [Persönliches Inventar](Persoenliches-Inventar).)

### Standard-Blueprints
`/admin/default-blueprints` — Baupläne, die **jedem Account automatisch gutgeschrieben** werden. Per Produktsuche aufnehmen und wieder entfernen; bestehende Zuweisungen bleiben beim Entfernen erhalten.

### UEX-Daten
`/admin/uex-data` — konsolidierte Sicht der UEX-Integration: Städte, Raumstationen, Outposts und POIs nach Sternensystem gruppiert, mit den Terminals unter dem jeweiligen Ort. Eingang für die Preis-Übersicht und die Profitberechnung (siehe [Materialien](Materialien)).

### P4K-Import
`/admin/p4k-import` — einen aus dem Spiel extrahierten JSON-Katalog (Hersteller, Items, Schiffe, Commodities, Blueprints) hochladen. Der Import läuft im Hintergrund: jeder Upload erzeugt zunächst eine **Vorschau (Trockenlauf)**, die du prüfst und dann **anwendest** — erst das Anwenden schreibt in die Datenbank. Neue, bisher unbekannte Spiel-Datensätze werden nur angelegt, wenn du das Seeding aktivierst.

## Bank

### Bank-Administration
`/admin/bank` — gefährliche Wartungsaktionen der [Kartellbank](Kartellbank). Hier liegt der **Wipe-Reset**: setzt nach einem Star-Citizen-Wipe alle Kontosalden und Halter-Bestände der gesamten Bank auf 0. Die Aktion ist nicht umkehrbar und durch ein Tippen-zum-Bestätigen-Modal (`WIPE` eingeben) abgesichert; das Hauptbuch behält die historischen Buchungen und ergänzt je Bestand eine WIPE_RESET-Gegenbuchung.

### Bank-Audit-Log
`/admin/bank-audit` — lückenloses, unveränderliches Protokoll **jeder** Bank-Mutation (Buchungen, Stornos, Konto-Lebenszyklus, Halter- und Berechtigungsänderungen, PDF-Exporte, Wipe-Reset, Buchungsanträge). Filterbar nach Zeitraum, Konto und Ereignistyp. Das Audit-Log ist **bewusst Admin-only** — selbst die Bankleitung sieht es nicht. Mehr zur Bank: [Kartellbank](Kartellbank).

## System & Daten

### Systemeinstellungen
`/admin/settings` — globale Konfiguration (alles in einem Formular):

- **Auftrags-Alter-Markierung** — ab wie vielen Tagen ein Warenauftrag gelb bzw. rot gefärbt wird.
- **Raffinerie-Rundung** — wie Units → SCU gerundet werden (Aufrunden / Abrunden).
- **Überweisungsgebühr** (%) — wird vom Auszahlungsbetrag jedes Teilnehmers abgezogen; nutzt die [Operations-Auszahlung](Operationen).
- **Beförderungssystem pro Staffel** — schaltet das gesamte [Beförderungssystem](Befoerderungssystem) je Staffel an/aus (Daten bleiben beim Deaktivieren erhalten).
- **Auftragsbearbeitung pro Staffel** — legt fest, welche Staffeln als **verantwortliche (bearbeitende) Einheit** eines [Warenauftrags](Warenauftraege) wählbar sind.
- **Auftragsbearbeitung pro Spezialkommando** — legt fest, welche SKs Aufträge abarbeiten dürfen (SKs anderer Bereiche können Aufträge aufgeben, aber nicht bearbeiten).
- **Eingangs-Spezialkommando** — welchem SK anonym (ohne Login) erstellte Aufträge zugewiesen werden; eingeloggte Nutzer wählen die verantwortliche Einheit selbst.

### Benachrichtigungsregeln
`/admin/notification-rules` — der datengetriebene Regel-Editor für die [Benachrichtigungen](Benachrichtigungen). Pro Regel legst du fest, welches Ereignis sie auslöst und über Selektoren (z. B. eine Rolle, eine OrgUnit-relative Rolle oder ein konkreter Nutzer), wer benachrichtigt wird. Regeln lassen sich zur Laufzeit anlegen, bearbeiten, an-/abschalten und löschen — ein neuer Auslöser braucht keine Schemaänderung.

### Sync-Berichte
`/admin/sync-reports` — Audit-Protokoll der automatischen Synchronisationen (UEX und SC-Wiki), mit Tabs für alle Quellen, nur SC-Wiki oder nur UEX. Berichte lassen sich nach **Alter aufräumen** (alle älter als X Tage löschen, je nach Tab gescopt).

### Discord-Registrierungen
`/admin/discord-registrations` — offene [Discord-Anmeldungen](Discord-Anmeldung) **freigeben oder ablehnen**. Eine neue Discord-Registrierung landet ohne Freigabe in `PENDING` und hat bis dahin keinen Zugriff; nach der Freigabe wird der Account `ACTIVE`, Rollen und Einheiten werden danach manuell vergeben.

### Pers. Inventar (Admin)
`/admin/personal-inventory` — Verwaltung **fremder** Inventare. Mitglied wählen, dessen Items ansehen/pflegen — z. B. wenn jemand offline ist und Items umgebucht werden müssen. Siehe [Persönliches Inventar](Persoenliches-Inventar).

### Pers. Blueprints (Admin)
`/admin/personal-blueprints` — dasselbe für die freigeschalteten Baupläne eines Mitglieds (Mehrfach-Hinzufügen und SCMDB-Import wie auf der Nutzerseite).

---

## Aktiven Bereich umschalten

Der aktive Bereich (die aktive Org-Einheit) steht im **Anwendungstitel** — im Markentext des Headers und im Browser-Titel. Umgeschaltet wird er über den Switcher **„Aktiver Bereich"** in der Sidebar, unterhalb der Navi-Links. Admins können:

- eine konkrete Staffel / ein SK auswählen (pinnen) — alle Listen werden darauf gefiltert,
- „Alle Bereiche" wählen — übergreifende Sicht mit zusätzlichen Spalten (Org-Einheit-Kürzel).

Die Auswahl wird in der Session (Redis) persistiert und überlebt Reloads/Neustarts. Nicht-Admins schalten nur zwischen ihren eigenen Mitgliedschaften. Details: [Organisation](Organisation).

> Wie überall im Tool gilt: Bearbeitungen tragen eine Version mit. Ändert jemand denselben Datensatz parallel, bekommst du einen Konflikt (409) als Toast — dann bitte neu laden.
