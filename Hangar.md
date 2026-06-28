# Hangar

`/hangar` — Verwaltung deiner Schiffe (Versicherung, Ort, Fitted-Status). Daneben gibt es eine Org-Einheitsübersicht über alle für dich sichtbaren Org-Einheiten. Schiffe gehören immer dir persönlich und sind auf eine Org-Einheit (Staffel oder SK) gebucht.

## Sichten

- **Mein Hangar** (`/hangar`) — deine eigenen Schiffe.
- **Org-Einheitsübersicht** (`/hangar/squadron`) — die Schiffe aller sichtbaren Org-Einheiten, nach Schiffstyp aggregiert.

Du erreichst die Org-Einheitsübersicht über den Button **„Org-Einheitsübersicht"** oben im Hangar.

## Schiff anlegen / bearbeiten

Über **„Schiff hinzufügen"** öffnet sich ein Modal-Dialog mit diesen Feldern:

- **Hersteller** — filtert die Schiffstyp-Auswahl.
- **Schiffstyp** (Pflichtfeld) — aus den Stammdaten in [Admin → Schiffsdaten](Administration). Die Stammdaten kommen aus der UEX-Synchronisation; fehlt ein Schiffstyp, muss ein Admin ihn pflegen bzw. eine UEX-Sync anstoßen.
- **Name** (optional) — z. B. ein selbst vergebener Schiffsname.
- **Versicherung** (Pflichtfeld) — Keine / LTI / 1 Monat / bis 120 Monate.
- **Ort** (optional) — eine Location aus den Stammdaten.
- **Fitted** — Marker „einsatzbereit / nicht einsatzbereit".
- **Besitzende Org-Einheit** — erscheint nur, wenn du in mehreren Org-Einheiten bist. Bei genau einer Mitgliedschaft wird automatisch diese gestempelt; ohne jede Mitgliedschaft bleibt das Schiff ohne Org-Einheit (nur für dich und Admins sichtbar).

Anlegen, Bearbeiten und Löschen passieren ohne Seiten-Reload (in-place). Beim Bearbeiten gibt es zusätzlich einen **Löschen**-Button mit Sicherheitsabfrage.

## Suchen, Sortieren und Blättern

„Mein Hangar" lädt deine Schiffe **seitenweise** statt alle auf einmal:

- **Suchfeld** über der Tabelle: filtert serverseitig über die **gesamte Flotte** (nicht nur die gerade angezeigte Seite) nach Hersteller oder Schiffstyp. Passt nichts, erscheint ein Hinweis statt einer leeren Tabelle.
- **Seitengröße** 10 / 50 / 100 (Standard 50) mit Blättern.
- Feste **Sortierung** nach Hersteller, Typ, Versicherung, Ort und Name.

Suche und Seite bleiben beim Hinzufügen, Bearbeiten, Löschen und Import erhalten, ohne dass die Seite neu lädt.

## Home-Location für alle Schiffe setzen

Mit **„Home-Location setzen"** buchst du den Ort **aller** deiner Schiffe in einem Schritt auf eine vom Admin kuratierte Home-Location um. Sind keine Home-Locations konfiguriert, weist das Modal darauf hin.

## Schiffs-Import

Sektion **„Fleetview-Import"** auf der Hangar-Seite: Du lädst eine JSON-Exportdatei hoch, das Format wird **automatisch erkannt** (keine Auswahl nötig). Unterstützt werden:

- **CCU Game Fleetview**
- **HangarXPLOR** (Shiplist)
- **Fleetyards**
- **StarJump FleetViewer** („Hangar Link")

Schiffe werden über ihren Namen zugeordnet (mehrere tolerante Stufen, von exakt bis abgekürzt); für StarJump FleetViewer und Fleetyards dient zusätzlich ein Slug als Fallback. Mehrdeutige Treffer werden bewusst nicht geraten, sondern bleiben unzugeordnet. Bestehende Schiffe gehen nie verloren: pro Schiffstyp werden nur die **fehlenden** Schiffe angelegt — Versicherung kommt aus dem Export (HangarXPLOR `LTI`), sonst neutral „Keine".

Nach dem Import zeigt ein Ergebnis-Modal die Zahlen **Importiert**, **Nicht erkannt** und **Übersprungene Duplikate** mit aufklappbaren Listen.

## Hangar leeren

Sektion **„Hangar leeren"** — Bulk-Löschung deiner eigenen Schiffe (nicht der fremden). Erfordert eine Bestätigung im Dialog.

## Org-Einheitsübersicht (`/hangar/squadron`)

Aggregiert die Schiffe nach **Schiffstyp** (eine Zeile je Schiffstyp: Stückzahl, davon einsatzbereit). **Offiziere und Admins** können je Schiffstyp die **Eigentümer-Detailliste** aufklappen (wer hat welches Schiff, wo, fitted?); Mitglieder sehen nur die Stückzahlen.

Ohne aktiv gepinnte Org-Einheit spannt die Übersicht **alle für dich sichtbaren** Org-Einheiten:

- Als **Mitglied** siehst du die Schiffe aller deiner eigenen Staffeln und Spezialkommandos.
- Als **Bereichsleitung** zusätzlich die der untergeordneten Org-Einheiten deines Bereichs.
- Als **Organisationsleitung** jedes Schiff im System — auch die Schiffe von Mitgliedern, die keiner Org-Einheit angehören.

Pinnst du über den Switcher **„Aktiver Bereich"** eine einzelne Org-Einheit, schränkt sich die Übersicht wieder auf genau diese ein.

- **Suchfeld** über der Tabelle: filtert serverseitig über alle sichtbaren Org-Einheiten nach Schiffstyp oder Hersteller (kein stilles Abschneiden).
- **Seitengröße** 10 / 50 / 100 mit Blättern; Filter bleibt beim Blättern und Umstellen erhalten.
- Ein Admin **ohne** aktive Bereichsauswahl („Alle Staffeln") sieht alle Org-Einheiten zusammen; ein Hinweis im Seitenkopf weist darauf hin. In „Mein Hangar" zeigt der Admin dann zusätzlich eine **Staffel**-Spalte.

## Schiffsdaten-Seite (`/ship-data`, Admin)

Die Stammdaten hinter dem Hangar pflegst du im Admin-Bereich auf der Seite **[Schiffsdaten](Administration)** (`/ship-data`). Die Seite liegt in der Administrations-Navigation und ist **Admins** vorbehalten. Sie zeigt zwei Tabellen nebeneinander — **Schiffstypen** und **Hersteller** —, jeweils mit einem Suchfeld zum schnellen Filtern nach Namen. Aus diesen Stammdaten speist sich die Schiffstyp- und Hersteller-Auswahl im Hangar.

### Sichtbarkeit von Schiffstypen und Herstellern

Je Zeile gibt es einen **Sichtbarkeits-Schalter** (**„Ausblenden" / „Einblenden"**), mit dem du einen Schiffstyp bzw. Hersteller aus der Auswahl nimmst oder wieder freigibst:

- **Ausblenden** entfernt den Eintrag aus den Auswahllisten im Hangar (z. B. ein Schiffstyp, den es nicht mehr gibt), ohne ihn zu löschen. Ausgeblendete Einträge bleiben in der Tabelle stehen, werden aber **abgeblendet** dargestellt.
- **Einblenden** macht den Eintrag wieder verfügbar.

Der Schalter wirkt sofort und ohne Seiten-Reload. Die Stammdaten selbst kommen aus der UEX-Synchronisation; das Ausblenden steuert nur, was im Hangar zur Auswahl steht.

## Alle Fitted-Status zurücksetzen

Diese Aktion liegt **nicht** im Hangar, sondern oben auf der Admin-Seite **[Schiffsdaten](Administration)** (`/ship-data`): „Alle unfitted" setzt mit Bestätigung **alle** Schiffe aller Spieler auf „nicht einsatzbereit" (z. B. nach einem Patch). Das Recht auf diese Aktion haben laut Rollenmatrix **Offiziere und Admins**; weil die Schiffsdaten-Seite selbst aber nur Admins offensteht, erreichst du den Button in der Oberfläche derzeit als **Admin**.

## Fremde Hangars verwalten (Admin)

Als normales Mitglied siehst und bearbeitest du **nur deine eigenen** Schiffe. **Admins** dürfen darüber hinaus die Schiffe **anderer Mitglieder** verwalten — also auch fremde Hangars einsehen und Schiffe daran pflegen. Über den Switcher **„Aktiver Bereich"** in der Seitenleiste wechselt ein Admin dazu in den Kontext einer anderen Org-Einheit (siehe [Organisation](Organisation)). Die seitenweite „Alle unfitted"-Aktion auf der Schiffsdaten-Seite greift ebenfalls über alle Spieler hinweg.

## Cross-Org-Einheit

Du siehst **nie** den Hangar einer fremden Org-Einheit. Als Eigentümer siehst und bearbeitest du deine eigenen Schiffe aber immer — auch nach einem Wechsel der Org-Einheit oder ganz ohne Mitgliedschaft.

## Konflikte beim Speichern

Bearbeitet jemand dasselbe Schiff parallel, meldet das Speichern einen Konflikt („bitte neu laden"). Lade die aktuellen Werte und speichere erneut.

## Wer darf was?

| Aktion | Mitglied | Offizier | Admin |
|---|:-:|:-:|:-:|
| Eigenen Hangar ansehen & pflegen | x | x | x |
| Schiffs-Import / Home-Location setzen / eigene Schiffe löschen | x | x | x |
| Org-Einheitsübersicht (Stückzahlen) ansehen | x | x | x |
| Eigentümer-Detail je Schiffstyp aufklappen | | x | x |
| Schiffe anderer Mitglieder verwalten | | | x |
| Schiffsdaten-Seite öffnen / Schiffstypen & Hersteller aus-/einblenden | | | x |
| Alle Fitted-Status zurücksetzen | | x¹ | x |

¹ Das Recht auf „Alle unfitted" haben Offiziere und Admins. Der Button liegt jedoch nur auf der Schiffsdaten-Seite, und die ist Admins vorbehalten — in der Oberfläche löst die Aktion deshalb derzeit nur ein Admin aus.

Logistiker und Einsatz-Manager sind Mitglieder mit Zusatzrechten in anderen Bereichen; im Hangar haben sie keine über das Mitglied hinausgehenden Rechte. Maßgeblich ist immer der Code — die vollständige Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

Zeiten werden in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
