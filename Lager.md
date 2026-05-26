# Lager

`/inventory` — die Lagerverwaltung deiner Staffel.

## Drei Sichten

| Sicht | URL | Was sie zeigt |
|---|---|---|
| **Aggregiertes Staffellager** | `/inventory` | Pro Material eine Zeile mit Gesamtmenge und durchschnittlicher Qualität, gebündelt über alle Lager-Standorte deiner Staffel. |
| **Mein Lager** | `/inventory/my` | Nur Materialien, die *du* besitzt. |
| **Globales Lager** | `/inventory/all` | Detail-Sicht aller Bestände — wer hat was, an welchem Ort, in welcher Menge/Qualität. |

Im Admin-Modus „Alle Staffeln" wird die Aggregation über **alle Staffeln** gerechnet — die App weist im Kopf der Seite explizit darauf hin.

## Material-Detail

Klicke eine Material-Zeile → du landest auf `/inventory/all` mit gesetztem Material-Filter und siehst alle Einträge für dieses Material.

## Eintrag anlegen / bearbeiten

Logistiker+ können über die Aktionen-Spalte Einträge bearbeiten oder löschen. Neue Einträge entstehen typischerweise:

- automatisch durch [Raffinerie-Aufträge](Raffinerie) bei Abschluss,
- manuell über „Lager-Eingabe" (`/inventory/input`),
- per [Warenauftrag-Übergabe](Warenauftraege).

## Material-Lager (`/inventory/material/{id}`)

Tiefe Material-Ansicht: alle Bestände eines Materials gruppiert nach Ort und Besitzer. Praktisch für „wer hat 200 SCU Quantum?".

## Cross-Staffel-Schutz

Staffel-Mitglieder sehen **nie** Bestände fremder Staffeln. Einzige Ausnahme: Materialien, die explizit einem [Warenauftrag](Warenauftraege) zugeordnet sind, tauchen im Warenauftrags-Workspace cross-staffel auf — aber nicht in der regulären Lager-View einer fremden Staffel.

## Wer darf was?

| Aktion | Staffel-Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Lager ansehen | x | x | x | x |
| Lager bearbeiten | | x | x | x |
