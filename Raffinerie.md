# Raffinerie

`/refinery-orders` — Raffinerie-Aufträge bilden Refining-Jobs (Erz → SCU) inkl. Stammdaten, Laufzeit und Material-Ergebnissen ab. Sie sind **staffel-scoped**: jede Staffel sieht nur ihre eigenen Aufträge.

## Lifecycle

| Status | Bedeutung |
|---|---|
| **OPEN** | Geplant, noch nicht gestartet. |
| **IN_PROGRESS** | Läuft (von „Gestartet" bis „Ende"). |
| **COMPLETED** | Fertig — Materialien können ins Lager gebucht werden. |
| **CANCELED** | Abgebrochen / verworfen. |

## Liste

`/refinery-orders` zeigt: `ID`, `Besitzer`, `Status`, `Gestartet`, `Ende`, `Ort`, `Einsatz`, `Materialien`, `Aktionen`. Im Admin-Modus „Alle Staffeln" gibt es zusätzlich die Spalte **Staffel**.

### Filter

- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgeschlossen / Abgebrochen).
- **Meine Aufträge** — Haken setzen, um nur deine eigenen Aufträge zu sehen.

## Auftrag anlegen

`/refinery-orders/create`:

- Ort (Refinery / Station)
- Eingabe-Material(ien) mit Menge
- Erwartete Ausgabe-Material(ien) mit Menge
- Laufzeit (`Gestartet` / `Ende`)
- Verknüpfter Einsatz (optional)

## Abschluss

Wenn der Auftrag läuft und endet, setzt du den Status auf **COMPLETED**. Beim Abschluss kannst du die Ergebnis-Materialien direkt ins [Lager](Lager) buchen.

## Rundungsverhalten (Units → SCU)

Die Raffinerie rechnet in *Units*, das Lager in *SCU*. Die Konvertierung rundet je nach Systemeinstellung:

- **Aufrunden** (Ceil)
- **Abrunden** (Floor)

Konfiguration durch Admins unter [Administration → Systemeinstellungen](Administration#systemeinstellungen).

## Wer darf was?

| Aktion | Staffel-Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Auftrag ansehen | x | x | x | x |
| Eigene Aufträge anlegen/bearbeiten/abschließen | x | x | x | x |
| Alle Aufträge verwalten | | x | x | x |
