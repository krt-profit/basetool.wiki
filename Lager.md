# Lager

`/inventory` — die Lagerverwaltung deiner Org-Einheit. **Org-scoped**: du siehst die Bestände deiner Staffel / deines SK. Wer keiner Org-Einheit angehört, führt rein **persönliche** Einträge, die nur er selbst sieht.

## Drei Sichten

| Sicht | URL | Was sie zeigt |
|---|---|---|
| **Aggregiertes Staffellager** | `/inventory` | Pro Material eine Zeile mit Gesamtmenge und Qualität, gebündelt über alle Lager-Standorte der Org-Einheit. |
| **Mein Lager** | `/inventory/my` | Nur Materialien, die *du* besitzt — filterbar nach Material, Qualität, verknüpftem Auftrag/Einsatz. |
| **Globales Lager** | `/inventory/all` | Detail-Sicht aller Bestände — wer hat was, an welchem Ort, in welcher Menge/Qualität. |

Im Admin-Modus „Alle Bereiche" wird die Aggregation über **alle** Org-Einheiten gerechnet — die App weist im Seitenkopf darauf hin.

### Stapel & Einzeleinträge

Das Lager fasst gleiche Materialeinträge **nicht** automatisch zu einem Eintrag zusammen — jede Einbuchung, Umlagerung und Raffinerie-Einlagerung bleibt ein eigener Eintrag. „Mein Lager" und „Globales Lager" zeigen Einträge mit gleichem Material, Ort, Qualität, Auftrags-/Einsatzbezug und Besitzer als **eine aufklappbare Zeile** (Stapel) in einer zusammenhängenden Baum-Tabelle: Material → Nutzer/Stack → Eintrag, mit einem mitlaufenden Spaltenkopf, Qualitäts-Balken (0–1000) und Auftrag/Einsatz als beschrifteten Feldern. Die Einzeleinträge eines Stapels werden erst beim Aufklappen nachgeladen (bei vielen Einträgen seitenweise) und lassen sich einzeln bearbeiten oder ausbuchen.

## Material-Detail (`/inventory/material/{id}`)

Tiefe Material-Ansicht: alle Bestände eines Materials gruppiert nach Ort und Besitzer. Praktisch für „wer hat 200 SCU Quantum?". Hier lassen sich Einträge auch einem [Warenauftrag](Warenauftraege) zuordnen.

## Einträge anlegen / ein- & ausbuchen

- **Einbuchen** — über „Lagereintrag einbuchen" (`/inventory/input`): Material, Qualität, Menge, Ort, optionale Verknüpfung zu Auftrag/Einsatz und Notiz. Neue Einträge entstehen außerdem automatisch beim Abschluss von [Raffinerie-Aufträgen](Raffinerie) und über [Warenauftrag-Übergaben](Warenauftraege).
- **Mengen**: SCU-Materialien akzeptieren bis zu drei Nachkommastellen (Punkt oder Komma); das „?"-Symbol am Feld erklärt cSCU/µSCU. Stück-Materialien akzeptieren nur Ganzzahlen.
- **Ausbuchen** — pro Eintrag in der Aktionen-Spalte (Verbrauch / Transfer / Verkauf).
- **Bearbeiten** — Besitzer/Standort transferieren, Notiz und Verknüpfungen pflegen, „geliefert"-Status setzen.

Schreibende Aktionen sind für **Logistiker+** bzw. den Besitzer im Owner-Scope freigegeben; reine Ansicht steht allen Mitgliedern offen.

## Cross-Org-Einheit-Schutz

Mitglieder sehen **nie** Bestände fremder Org-Einheiten. Einzige Ausnahme: Materialien, die explizit einem [Warenauftrag](Warenauftraege) zugeordnet sind, tauchen im Auftrags-Workspace org-übergreifend auf — aber **nicht** in der regulären Lager-View einer fremden Org-Einheit.

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Lager ansehen | x | x | x | x |
| Eigene / persönliche Einträge ein- & ausbuchen | x | x | x | x |
| Bestände der Org-Einheit verwalten | | x | x | x |
