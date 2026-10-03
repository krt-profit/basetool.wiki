# Hangar

Sidebar → *Flotte & Logistik* → **Hangar** — Verwaltung deiner Schiffe (Versicherung, Ort, Fitted-Status). Daneben gibt es eine Org-Einheitsübersicht über alle für dich sichtbaren Org-Einheiten. Schiffe gehören immer dir persönlich und sind auf eine Org-Einheit (Staffel oder SK) gebucht.

## Sichten

- **Hangar** mit der Tabelle **„Meine Schiffe"** — deine eigenen Schiffe.
- **Org-Einheitsübersicht** — die Schiffe aller sichtbaren Org-Einheiten, nach Schiffstyp aggregiert.

Du erreichst die Org-Einheitsübersicht über den Button **„Org-Einheitsübersicht"** oben im Hangar.

## Schiff anlegen / bearbeiten

Über **„Schiff hinzufügen"** öffnet sich ein Modal-Dialog mit diesen Feldern:

- **Hersteller** — filtert die Schiffstyp-Auswahl.
- **Schiffstyp** (Pflichtfeld) — aus den Stammdaten in [Admin → Schiffsdaten](Administration). Die Stammdaten kommen aus der UEX-Synchronisation; fehlt ein Schiffstyp, muss ein Admin ihn pflegen bzw. eine UEX-Sync anstoßen.
- **Name** (optional) — z. B. ein selbst vergebener Schiffsname.
- **Versicherung** (Pflichtfeld) — Schalter **Keine · Monate · LTI**; bei „Monate" trägst du die Zahl der Monate ein (1 bis 120).
- **Ort** (optional) — eine Location aus den Stammdaten.
- **Fitted (Einsatzbereit)** — Haken für „einsatzbereit".
- **Zuordnen zu** (besitzende Org-Einheit) — erscheint nur, wenn du in mehreren Org-Einheiten bist; die aktive Org-Einheit aus der Sidebar ist dann schon ausgewählt, sonst steht dort „Bitte wählen". Bei genau einer Mitgliedschaft wird automatisch diese gestempelt; ohne jede Mitgliedschaft bleibt das Schiff ohne Org-Einheit (nur für dich und Admins sichtbar).

Anlegen, Bearbeiten und Löschen passieren ohne Seiten-Reload (in-place). Beim Bearbeiten gibt es zusätzlich einen **Löschen**-Button mit Sicherheitsabfrage.

## Suchen, Sortieren und Blättern

„Meine Schiffe" lädt deine Schiffe **seitenweise** statt alle auf einmal:

- **Suchfeld** („Nach Schiffstyp suchen...") über der Tabelle: filtert serverseitig über die **gesamte Flotte** (nicht nur die gerade angezeigte Seite) nach Hersteller oder Schiffstyp. Passt nichts, erscheint „Keine Treffer für diese Suche." statt einer leeren Tabelle; **„Filter zurücksetzen"** hebt die Suche auf.
- **Seitengröße** 10 / 50 / 100 (Standard 50) mit Blättern.
- Feste **Sortierung** nach Hersteller, Typ, Versicherung, Ort und Name.

Suche und Seite bleiben beim Hinzufügen, Bearbeiten, Löschen und Import erhalten, ohne dass die Seite neu lädt.

## Home-Location für alle Schiffe setzen

Mit **„Home-Location setzen"** buchst du den Ort **aller** deiner Schiffe in einem Schritt auf eine vom Admin kuratierte Home-Location um; der Dialog nennt vorher, wie viele Schiffe betroffen sind. Sind keine Home-Locations konfiguriert, weist der Dialog darauf hin („Keine Home-Locations konfiguriert. Bitte an einen Admin wenden.").

## Schiffs-Import

Sektion **„Schiffs-Import"** auf der Hangar-Seite: Du wählst eine JSON-Exportdatei und klickst **„Importieren"**; das Format wird **automatisch erkannt** (keine Auswahl nötig). Unterstützt werden:

- **CCU Game Fleetview**
- **HangarXPLOR** (Shiplist)
- **Fleetyards**
- **StarJump FleetViewer** („Hangar Link")

Die Exportdatei darf **höchstens 8 MB** groß sein. Größere Dateien lehnt der Hangar sofort mit
einem Hinweis ab, noch bevor sie hochgeladen werden.

Schiffe werden über ihren Namen zugeordnet (mehrere tolerante Stufen, von exakt bis abgekürzt); für StarJump FleetViewer und Fleetyards dient zusätzlich ein Slug als Fallback. Mehrdeutige Treffer werden bewusst nicht geraten, sondern bleiben unzugeordnet. Bestehende Schiffe gehen nie verloren: pro Schiffstyp werden nur die **fehlenden** Schiffe angelegt — Versicherung kommt aus dem Export (HangarXPLOR `LTI`), sonst neutral „Keine".

Nach dem Import zeigt das Fenster **„Import-Ergebnis"** die Zahlen **Importiert**, **Nicht erkannt** und **Duplikate übersprungen** mit aufklappbaren Listen („Nicht erkannte Schiffe", „Übersprungene Duplikate").

### Verbundene Anwendungen

Hast du eine [verbundene Anwendung](Verbundene-Anwendungen) mit der Berechtigung „Schiffe im Hangar ändern", gleicht sie deine Schiffe ab. Beim ersten Abgleich ordnet sie ihre Schiffe zuerst deinen vorhandenen zu – auch denen aus einem Fleetview-Import – und legt erst danach an, was fehlt. So entstehen keine doppelten Schiffe. Kaufdaten (Preis, Paket, Warbond) übermittelt sie nie.

## Hangar leeren

Sektion **„Hangar leeren"** — der Knopf **„Alle Schiffe löschen"** entfernt alle deine eigenen Schiffe (nicht die fremder Mitglieder). Erfordert eine Bestätigung im Dialog („Ja, alle löschen") und lässt sich nicht rückgängig machen.

## Org-Einheitsübersicht

Aggregiert die Schiffe nach **Schiffstyp** (eine Zeile je Schiffstyp mit **Anzahl** und **davon gefittet**). **Offiziere und Admins** können je Schiffstyp über **„Details"** die Eigentümer-Liste aufklappen (**Besitzer**, **Ort**, **Fitted**); Mitglieder sehen nur die Stückzahlen. **„Zurück zum Hangar"** führt zurück.

Ohne aktiv gepinnte Org-Einheit spannt die Übersicht **alle für dich sichtbaren** Org-Einheiten:

- Als **Mitglied** siehst du die Schiffe aller deiner eigenen Staffeln und Spezialkommandos.
- Als **Bereichsleitung** zusätzlich die der untergeordneten Org-Einheiten deines Bereichs.
- Als **Organisationsleitung** jedes Schiff im System — auch die Schiffe von Mitgliedern, die keiner Org-Einheit angehören.

Wählst du in der Sidebar unter **„Aktive Org-Einheit"** eine einzelne Org-Einheit, schränkt sich die Übersicht wieder auf genau diese ein.

- **Suchfeld** über der Tabelle: filtert serverseitig über alle sichtbaren Org-Einheiten nach Schiffstyp oder Hersteller (kein stilles Abschneiden).
- **Seitengröße** 10 / 50 / 100 mit Blättern; Filter bleibt beim Blättern und Umstellen erhalten.
- Ein Admin **ohne** gewählte Org-Einheit („Alle Org-Einheiten") sieht alle Org-Einheiten zusammen; ein Hinweis über der Tabelle weist darauf hin. In „Meine Schiffe" zeigt der Admin dann zusätzlich eine **Staffel**-Spalte.

## Schiffsdaten-Seite (Admin)

Die Stammdaten hinter dem Hangar pflegst du im Admin-Bereich auf der Seite **[Schiffsdaten](Administration)** (Administration → *Stammdaten* → *Schiffsdaten*). Die Seite ist **Admins** vorbehalten. Sie zeigt zwei Tabellen nebeneinander — **Schiffstypen** und **Hersteller** —, jeweils mit einem Suchfeld („Nach Namen filtern..."). Aus diesen Stammdaten speist sich die Schiffstyp- und Hersteller-Auswahl im Hangar.

### Sichtbarkeit von Schiffstypen und Herstellern

Je Zeile gibt es einen **Sichtbarkeits-Schalter** (**„Ausblenden" / „Einblenden"**), mit dem du einen Schiffstyp bzw. Hersteller aus der Auswahl nimmst oder wieder freigibst:

- **Ausblenden** entfernt den Eintrag aus den Auswahllisten im Hangar (z. B. ein Schiffstyp, den es nicht mehr gibt), ohne ihn zu löschen. Ausgeblendete Einträge bleiben in der Tabelle stehen, werden aber **abgeblendet** dargestellt.
- **Einblenden** macht den Eintrag wieder verfügbar.

Der Schalter wirkt sofort und ohne Seiten-Reload. Die Stammdaten selbst kommen aus der UEX-Synchronisation; das Ausblenden steuert nur, was im Hangar zur Auswahl steht.

## Alle Fitted-Status zurücksetzen

Diese Aktion liegt **nicht** im Hangar, sondern oben auf der Admin-Seite **[Schiffsdaten](Administration)**: Im Abschnitt **„Alle unfitted"** setzt der Knopf **„Zurücksetzen"** mit Bestätigung **alle** Schiffe aller Spieler auf „nicht einsatzbereit" (z. B. nach einem Patch). Das Recht auf diese Aktion haben laut Rollenmatrix **Offiziere und Admins**; weil die Schiffsdaten-Seite selbst aber nur Admins offensteht, erreichst du den Button in der Oberfläche derzeit als **Admin**.

## Fremde Hangars verwalten (Admin)

Als normales Mitglied siehst und bearbeitest du **nur deine eigenen** Schiffe. **Admins** dürfen darüber hinaus die Schiffe **anderer Mitglieder** verwalten — also auch fremde Hangars einsehen und Schiffe daran pflegen. Über das Auswahlfeld **„Aktive Org-Einheit"** in der Sidebar wechselt ein Admin dazu in den Kontext einer anderen Org-Einheit (siehe [Organisation](Organisation)). Die seitenweite „Alle unfitted"-Aktion auf der Schiffsdaten-Seite greift ebenfalls über alle Spieler hinweg.

## Cross-Org-Einheit

Du siehst **nie** den Hangar einer fremden Org-Einheit. Als Eigentümer siehst und bearbeitest du deine eigenen Schiffe aber immer — auch nach einem Wechsel der Org-Einheit oder ganz ohne Mitgliedschaft.

## Protokoll

Jede Änderung am Hangar wird im **[Audit-Log](Administration)** festgehalten, das nur Admins sehen: Schiff anlegen, bearbeiten, löschen, Hangar leeren, Import, Home-Location und „Alle unfitted" — egal ob über die Web-Oberfläche, die App, eine verbundene Anwendung oder durch einen Admin. Festgehalten werden der Schiffstyp, Anzahlen und *welche* Felder sich geändert haben, **nie** der Schiffsname oder andere Freitexte. Löschst du ein Schiff, das einer Einsatz-Einheit zugeordnet war, vermerkt auch der Einsatz, dass die Einheit ihr Schiff verloren hat.

## Konflikte beim Speichern

Bearbeitet jemand dasselbe Schiff parallel, meldet das Speichern einen Konflikt („Konflikt: Jemand war schneller"). Lade über „Aktuelle Werte laden" den aktuellen Stand und speichere erneut.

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

Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.
