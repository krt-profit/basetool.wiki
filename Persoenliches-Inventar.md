# Persönliches Inventar

`/personal-inventory` — deine **private** Ablage. Anders als das [Lager](Lager) (das den Org-Einheit-Bestand verwaltet) ist das persönliche Inventar nur für dich sichtbar. Es hat zwei Tabs: **Items** und **Blueprints**.

## Items

`/personal-inventory` — deine private Item-Liste, z. B. Komponenten, Waffen, Rüstungen. Die Tab-Leiste oben (mit Anzahl-Badge) wechselt zwischen Items und Blueprints.

- **Spalten:** Bezeichnung, Standort (mit Stadt-/Stations-Marker), Menge, Notiz, Aktionen.
- **Anlegen / Bearbeiten** — Modal mit Name (Pflicht), **Ort** (Tippsuche über die UEX-Orte, Stadt oder Station), Menge und optionaler Notiz.
- **Löschen** — pro Zeile in der Aktionen-Spalte.
- **Suchen** — Freitext-Filter oben (über Name und Notiz).

## Blueprints

`/personal-inventory/blueprints` — hier führst du deine **ingame freigeschalteten Crafting-Baupläne**. Tab **Blueprints** bzw. Sidebar → Persönliches Inventar → Blueprints.

Die Seite ist eine **Master-Detail-Ansicht**: links deine Sammlung (mit Sofort-Filter und Pfeiltasten-Navigation, jeder Bauplan per `?bp=`-Parameter direkt verlinkbar), rechts permanent die **Zutaten und Stat-Beiträge** des gewählten Bauplans — mit Qualitäts-Slidern je Zutat, die den finalen Stat-Wert live berechnen.

- **Hinzufügen** — über die kompakte Leiste im Kopf: eine **Tippsuche mit Mehrfachauswahl** (rund 1600 Produkte, daher kein einfaches Dropdown): gefundene Baupläne sammelst du als Chips und fügst die Auswahl gebündelt hinzu.
- **SCMDB-Import** — du kannst einen JSON-Export des SCMDB-Log-Watchers importieren. Eine **Vorschau** ordnet jeden Namen automatisch zu:
  - *Automatisch zugeordnet* (exakter Treffer),
  - *über Alias zugeordnet* (gelernte Zuordnung),
  - *Vorschläge* (Fuzzy-Treffer zum Bestätigen),
  - *nicht zugeordnet* (manuell auflösen),
  - *bereits vorhanden*.
  Bestätigte Zuordnungen werden als **Alias gelernt**, sodass künftige Importe besser treffen.
- **Notiz / Entfernen** — je Bauplan eine Notiz bearbeiten oder den Eintrag entfernen.

> Die zentrale, gesyncte Bauplan-Datenbank (welche Zutat welchen Stat liefert) pflegt der Admin unter [Admin → Blueprints](Administration#blueprints) — das ist getrennt von deiner persönlichen Liste „freigeschalteter" Baupläne hier.

> **Für Führung:** Offiziere, Admins und SK-Leads sehen unter [Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit), welche Baupläne in ihrer Org-Einheit insgesamt verfügbar sind und wer sie hat.

## Wer hat Zugriff auf meine Einträge?

Niemand außer dir — und Admins. Admins können unter [Admin → Pers. Inventar](Administration#persönliches-inventar-admin) bzw. [Admin → Pers. Blueprints](Administration#persönliche-blueprints-admin) das Inventar und die Baupläne jedes Mitglieds ansehen/pflegen (z. B. wenn ein Mitglied offline ist).

## Stammdaten

Die verfügbaren Orte (Städte / Stationen) für Items kommen aus den UEX-Stammdaten — siehe [Admin → Orte](Administration#orte-locations) und [Admin → UEX-Daten](Administration#uex-daten).
