# Administration

Die Administration (`/admin/*`) ist **nur für Admins** — Offiziere haben hier seit dem Multi-Squadron-Phase-4-Lockdown keinen Zugriff mehr. Eine Ausnahme ist das squadron-scoped [Beförderungssystem](Befoerderungssystem), wo Offiziere die eigene Staffel pflegen können.

Visueller Hinweis: Sobald du eine `/admin/*`-Seite betrittst, bekommt der Header ein **ADMIN-Chip** und der Body die CSS-Klasse `.admin-mode`.

## Module

### Informationen

`/admin/announcement` — Staffel-weite Ankündigungen pflegen. Aktive Ankündigungen werden auf der Startseite eingeblendet.

### Mitgliederverwaltung

`/members` (Liste) bzw. `/members/{id}/edit` (Edit-Form) — pflegt:

- **Roll-Flags** (`is_logistician`, `is_mission_manager`)
- **Rang** (1–12 für Offiziere, 13–20 für Staffel-Mitglieder)
- **Attribute** (Handle, Discord-ID, etc.)
- **Aktiv/Inaktiv-Status**

### Einsatzdaten

`/admin/mission-data` — Stammdaten für Einsätze: Einsatz-Typen, Einsatz-Status-Liste, sonstige Auswahlfelder. Pflege hier wirkt sich direkt auf die Dropdowns in der [Einsatz-Erstellung](Einsätze#einsatz-anlegen) aus.

### Spezialkommandos

`/admin/special-commands` — Cross-Staffel-Arbeitsgruppen (Spezialkommandos / SKs). Mitglieder können in mehreren SKs sein und im [Sidebar-Switcher](Erste-Schritte#staffel-kontext) zwischen Staffel und SK wechseln.

### Orte (Locations)

`/admin/locations` — Stammdaten der Orte: Städte, Stationen, Refineries, Trading Posts. Wird vom [Persönlichen Inventar](Persoenliches-Inventar), den [Raffinerie-Aufträgen](Raffinerie) und der [Material-Übersicht](Materialien) genutzt.

### UEX-Daten

`/admin/uex-data` — Status der UEX-Datenintegration (externe API). Zeigt letzten Sync-Zeitpunkt, manuelle Korrektur-Einträge für Terminals (Loading Dock, Auto-Load) und ist Eingang für die [Profitberechnung](Materialien#profitberechnung).

### Schiffsdaten

`/ship-data` — Stammdaten Schiffe: Schiffs-Typen, Hersteller. Wird vom [Hangar](Hangar) genutzt.

### Materialien

`/admin/materials` — Stammdaten Materialien: Name, Kategorie, Standard-Preise, Refinery-Output. Speist die [Material-Liste](Materialien#material-liste), das [Lager](Lager) und die [Profitberechnung](Materialien#profitberechnung).

### Systemeinstellungen

`/admin/settings` — globale Konfiguration:

- **Auftrags-Alter-Markierung** — ab wann ein Warenauftrag gelb/rot gefärbt wird (Tage).
- **Raffinerie-Rundung** — wie Units → SCU gerundet werden (Auf/Ab).
- **Transfer-Fee** — für die Profitberechnung.
- **Beförderungssystem** — pro Staffel an/aus (siehe [Beförderungssystem](Befoerderungssystem)).

### Persönliches Inventar (Admin)

`/admin/personal-inventory` — Verwaltung **fremder** Inventare. Sucht/filtert Mitglieder, öffnet deren Einträge, kann sie editieren — z.B. wenn ein Mitglied offline ist und Items umgebucht werden müssen.

---

## Aktive Staffel umschalten

Sidebar → **Switcher** unter den Navi-Links. Admins können:

- eine konkrete Staffel auswählen — alle Listen werden gefiltert
- „Alle Staffeln" wählen — Cross-Staffel-Sicht mit zusätzlichen Spalten (Staffel-Kürzel-Badge)
- Spezialkommandos auswählen, sofern Mitglied

Die Auswahl wird in Spring Session (Redis) persistiert und überlebt Reloads/Restarts.
