# Warenaufträge (Job Orders)

`/orders` — Warenaufträge sind der **staffelübergreifende Workspace** für Material-Beschaffung und -Auslieferung. Anders als z.B. Hangar oder Lager sind Warenaufträge **nicht** staffel-gefiltert: jeder mit der entsprechenden Rolle kann jeden Auftrag sehen — egal welche Staffel ihn angelegt hat.

## Lifecycle

| Status | Bedeutung |
|---|---|
| **OPEN** | Frisch angelegt, noch nicht in Bearbeitung. |
| **IN_PROGRESS** | Wird gerade bearbeitet (Material wird beschafft / übergeben). |
| **REJECTED** | Wurde abgelehnt (z.B. nicht beschaffbar). |
| **COMPLETED** | Erledigt, Materialien übergeben. |

## Liste

`/orders` zeigt eine Tabelle mit `ID`, `Prio`, `Status`, `Staffel`, `Handle` (Auftraggeber), `Materialien`, `Aktionen`.

### Filter

- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgelehnt / Abgeschlossen).
- **Staffel-Scope** — `Eigene Staffel` (Default) oder `Alle Staffeln`. **Wichtig:** das ist ein Anzeige-Filter, kein Berechtigungs-Filter — Warenaufträge sind per Design cross-staffel sichtbar.

### Drag-Reorder für Logistiker

Wenn du Logistiker (oder höher) bist, kannst du Zeilen per Drag & Drop neu sortieren — das schreibt die `priority`-Spalte. Die App nutzt Pessimistic Locking für den Bulk-Update, damit gleichzeitige Reorder-Aktionen sich nicht ins Gehege kommen.

## Auftrag anlegen

`/orders/create` — auch für **Gäste ohne Login** zugänglich (z.B. Aufträge von befreundeten Staffeln/Spielern). Beim Anlegen wählst du Materialien, Mengen, Lieferort und Priorität aus.

- **Material-Picker** — Suche nach Namen, Vorschläge aus dem Stammdatenkatalog.
- **SCMDB-Import** — Materialien aus einem externen Auftrag importieren (Klappspalte „SCMDB-Import").

## Auftrag bearbeiten / Lifecycle

Auf der Detailseite (`/orders/{id}`):

- **Bearbeiten** — Logistiker+: ändert Materialien, Mengen, Prio, Status.
- **Löschen** — nur Admin.
- **Material-Übergabe** — Logistiker dokumentiert die Übergabe an den Auftraggeber. Mehrere Übergaben sind möglich (Teil-Lieferungen). Beim Abschluss aller Materialien wird der Auftrag automatisch auf **COMPLETED** gesetzt.

## Auftraggeber-Staffel vs. erstellende Staffel

Warenaufträge tragen zwei Staffel-Referenzen:

- **`creating_squadron_id`** — wer den Auftrag angelegt hat (unveränderlich).
- **`requesting_squadron_id`** — für wen er ausgeführt wird (im Detail editierbar).

So bleibt nachvollziehbar, ob z.B. Staffel A einen Auftrag für Staffel B angelegt hat.

## Material-Lager-Verschmelzung

Materialien, die einem Warenauftrag zugeordnet sind, tauchen in der **Lager-Sicht des Auftrags** auf, auch wenn sie eigentlich zum Bestand einer anderen Staffel gehören — aber sie **leaken nicht** in die reguläre Lager-View einer fremden Staffel. Das ist der bewusste Cross-Staffel-Workspace-Charakter von Warenaufträgen.

## Wer darf was?

| Aktion | Gast | Staffel-Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Auftrag anlegen | x | x | x | x | x |
| Lesen | x | x | x | x | x |
| Bearbeiten | | | x | x | x |
| Löschen | | | | | x |
