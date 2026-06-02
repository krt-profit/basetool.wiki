# Raffinerie

`/refinery-orders` — Raffinerie-Aufträge bilden Refining-Jobs (Erz → SCU) inkl. Stammdaten, Laufzeit und Material-Ergebnissen ab. Im UI heißt der Bereich **Raffinerieverwaltung**. Sie sind **org-scoped**: jede Org-Einheit sieht nur ihre eigenen Aufträge. Wer keiner Org-Einheit angehört, legt rein **persönliche** Aufträge an, die nur er selbst sieht.

## Lifecycle

| Status | Bedeutung |
|---|---|
| **Offen** | Geplant, noch nicht gestartet. |
| **In Bearbeitung** | Läuft (von „Gestartet" bis „Ende"). |
| **Abgeschlossen** | Fertig — Materialien können ins Lager gebucht werden. |
| **Abgebrochen** | Abgebrochen / verworfen. |

## Liste

`/refinery-orders` zeigt `ID`, `Besitzer`, `Status`, `Ende`, `Ort`, `Einsatz`, `Materialien` und `Aktionen`. Das Startdatum steht (zur Platzersparnis) nur noch in den Auftragsdetails. Im Admin-Modus „Alle Bereiche" gibt es zusätzlich die Spalte **Staffel**.

### Filter

- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgeschlossen / Abgebrochen).
- **Meine Aufträge** — Haken setzen, um nur die eigenen Aufträge zu sehen.

## Auftrag anlegen

`/refinery-orders/create`:

- Ort (Refinery / Station)
- Eingabe-Material(ien) mit Menge
- Erwartete Ausgabe-Material(ien) mit Menge
- Laufzeit (`Gestartet` / `Ende`)
- Verknüpfter Einsatz (optional)

Logistiker können Aufträge auch **für andere Nutzer** anlegen.

## Abschluss

Wenn der Auftrag läuft und endet, setzt du den Status auf **Abgeschlossen**. Beim Abschluss kannst du die Ergebnis-Materialien direkt ins [Lager](Lager) buchen.

## Rundungsverhalten (Units → SCU)

Die Raffinerie rechnet in *Units*, das Lager in *SCU*. Die Konvertierung rundet je nach Systemeinstellung **Auf** (`UP`), **Ab** (`DOWN`) oder **kaufmännisch** (`HALF_UP`). Konfiguration durch Admins unter [Administration → Systemeinstellungen](Administration#systemeinstellungen).

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Auftrag ansehen | x | x | x | x |
| Eigene Aufträge anlegen / bearbeiten / abschließen | x | x | x | x |
| Aufträge der Org-Einheit verwalten / für andere anlegen | | x | x | x |
