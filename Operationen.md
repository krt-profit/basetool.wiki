# Operationen

Sidebar → *Einsatzplanung* → **Operationen** — Operationen sind die **Klammer über mehrere [Einsätze](Einsätze)** (z. B. eine Kampagne, ein Verteidigungseinsatz, eine Industrie-Initiative) **und der Ort für die gemeinsame Abrechnung**: Profit-Verteilung und Auszahlungen laufen auf Operations-Ebene.

Eine Operation gehört einer Org-Einheit (Staffel oder Spezialkommando) — wer welche Operation sieht, klärt der Abschnitt [Sichtbarkeit](#sichtbarkeit-wer-sieht-eine-operation). Die aktive Org-Einheit schaltest du in der Sidebar unter „Aktive Org-Einheit" um; sie steht im Anwendungstitel (Kopfzeile + Browser-Tab).

## Liste

Die Liste zeigt eine Tabelle mit **Name**, **Status**, **Beschreibung** (auf Smartphones ausgeblendet) und **Aktionen**.

### Filtern

- **Suche** — Freitext über den Operationsnamen, immer sichtbar.
- **Von / Bis** — Datumsbereich; gerechnet wird über die **verknüpften Einsätze** (Operationen selbst haben keine eigene Startzeit): „Von" begrenzt den geplanten Start des frühesten, „Bis" das geplante Ende des spätesten verknüpften Einsatzes.
- **Kommend · Vergangen · Alle** — „Kommend" (Standard) zeigt geplante und aktive, „Vergangen" abgeschlossene und abgebrochene Operationen. Die Auswahl wird **pro Browser gemerkt**; Suche und Datumsbereich (hinter dem Knopf **„Filter"**) starten bewusst frisch.

Die Liste aktualisiert sich ohne Neuladen der Seite.

## Operation anlegen / bearbeiten

**„Operation anlegen"** und bearbeiten dürfen Einsatz-Manager, Offiziere und Admins. KRT-Mitglieder können Operationen ansehen, aber nicht selbst anlegen oder ändern. Beim Anlegen/Bearbeiten setzt du Name, Status und Beschreibung.

> **Operation ohne Org-Einheit (Bereichsleitung).** Eine Leitung ohne Staffel-/SK-Mitgliedschaft kann eine Operation **ohne Org-Einheit** anlegen. Sie ist für alle Mitglieder sichtbar. Bearbeiten darf sie jeder Einsatz-Manager, löschen jeder Admin.

## Operation-Detail

Die Detailseite nutzt dasselbe **Tab-Layout** wie die [Einsatz](Einsätze)-Seite: **Übersicht**, **Einsatzverwaltung** (die verknüpften Einsätze), **Auszahlung**, **Finanzen** und **Verwaltung**.

### Übersicht
**„Operation auf einen Blick"** — Name und Status (**GEPLANT** / **AKTIV** / **ABGESCHLOSSEN** / **ABGEBROCHEN**), das **Ergebnis je Einsatz**, die verknüpften Einsätze und die ausklappbare Beschreibung.

**Ergebnis je Einsatz** zeigt für jeden verknüpften Einsatz seinen Namen, einen **proportionalen Balken** und sein Ergebnis als Zahl. Die Balkenlänge stellt den **Anteil des Einsatzes am Gesamtergebnis** dar (gemessen am größten Einsatz-Ergebnis), sodass du auf einen Blick siehst, welcher Einsatz wie viel beigetragen hat; negative Ergebnisse werden rot ausgewiesen. Darunter steht das **Gesamtergebnis** als Summe.

Die **Beschreibung** ist auf dem Übersicht-Tab **nur lesend** und liegt hinter dem Aufklapper „Detaillierte Beschreibung anzeigen" (formatiert dargestellt). Bearbeitet wird sie im [Verwaltung](#verwaltung)-Tab.

### Einsatzverwaltung (verknüpfte Einsätze)
Seitenweise Liste der zur Operation gehörenden [Einsätze](Einsätze) mit Direktlink in die jeweilige Einsatz-Detailseite. Ein Einsatz gehört höchstens zu einer Operation; eine Operation kann beliebig viele Einsätze klammern. Über **„Einsatz hinzufügen"** öffnet sich die Einsatz-Erstellseite mit dieser Operation bereits vorausgewählt.

### Finanzen
Das **Gesamtergebnis** der Operation, aggregiert über die Finanz-Einträge **aller** verknüpften Einsätze, dazu **„Davon gespendet"**. Je Einsatz gibt es eine aufklappbare Karte mit dessen Einnahmen/Ausgaben; auch verknüpfte [Raffinerieaufträge](Raffinerie) zählen als Ausgabe hinein. Den Finanzen-Tab sieht nur, wer die Operation über die eigene Org-Einheit (oder als Leitungs-Operation ohne Org-Einheit) sieht — nicht, wer sie nur über eine Teilnahme sieht (siehe [Sichtbarkeit](#sichtbarkeit-wer-sieht-eine-operation)).

### Verwaltung
Operation bearbeiten (Name, Status, Beschreibung) — für Einsatz-Manager+; löschen nur durch Admin.

Die **Beschreibung** bearbeitest du hier mit einem **Markdown-Editor**: ein Eingabefeld mit einer Formatierungs-Leiste (**Fett**, *Kursiv*, Überschrift, Liste, Link) und zwei Umschaltern **Bearbeiten** / **Vorschau**. Die **Vorschau** entspricht exakt der Darstellung, wie sie später auf dem Übersicht-Tab erscheint.

### Auszahlung
Die zentrale Abrechnungstabelle. Pro Teilnehmer:

- **Anteil (%)** — aus der (tatsächlichen) Teilnahmezeit über alle Einsätze der Operation.
- **Auszahlungsart** — `Auszahlen` oder `Spenden` (vom Teilnehmer gewählt).
- **Auszahlungsbetrag** — errechnet aus Anteil × Operations-Profit; mit Unterzeilen für **„davon Auslagen"** (erstattete persönliche Ausgaben) und die **„bereits abgezogene Überweisungsgebühr"** (konfigurierbar, siehe [Systemeinstellungen](Administration#systemeinstellungen)).
- **Bezahlt** — Häkchen, das die erfolgte Auszahlung protokolliert (mit „bezahlt von" und Zeitstempel).
- **Gelöschte Konten:** Ein zwischenzeitlich [endgültig gelöschtes](Administration#mitglied-endgültig-löschen) Mitglied bleibt mit seinem Anteil in der Tabelle und erscheint als **„Gelöschter Nutzer“**. Eine bereits abgerechnete Operation verändert sich dadurch **nicht** — weder die Prozente noch die Beträge der übrigen Teilnehmer verschieben sich, und seine Auslagen bleiben ihm zugerechnet.

> **Vorläufige Werte:** Solange nicht alle verknüpften Einsätze eine *tatsächliche* Start- und Endzeit haben, sind die Anteile vorläufig — die Seite weist oben darauf hin. Unter der Tabelle steht die Summe **„Spenden gesamt"**.

> **Asymmetrie beim „Bezahlt"-Status:** Jeder **Einsatz-Manager** darf eine Auszahlung als **bezahlt markieren** — aber ein bestätigtes „bezahlt" wieder **zurückzunehmen** dürfen nur **Offiziere/Admins**. Das verhindert versehentliches Zurücksetzen.

### Live-Aktualisierung
Änderungen anderer Nutzer an einer Operation erscheinen **live, ohne die Seite neu zu laden** — genau wie auf der [Einsatz](Einsätze)-Seite. Speichert jemand die Kern-Daten (Name, Status, Beschreibung) oder markiert er eine Auszahlung als **bezahlt** (bzw. nimmt das zurück), aktualisiert sich die Ansicht auf allen anderen geöffneten Operations-Seiten automatisch. Bearbeitest du selbst gerade etwas (Dialog offen), wird die Aktualisierung über einen **„Aktualisierungen verfügbar"**-Hinweis aufgeschoben statt aufgedrängt.

## Sichtbarkeit (wer sieht eine Operation?)

Für Mitglieder gibt es **drei Sichtbarkeitspfade** — es genügt **einer**:

1. **Eigene Org-Einheit** — die normale Sicht: du siehst die Operationen deiner eigenen Org-Einheit(en). Admins ohne gewählte Org-Einheit sehen alles, mit gewählter nur diese.
2. **Leitungs-Operation ohne Org-Einheit** — eine Operation ohne Org-Einheit (von der Bereichsleitung angelegt) ist für **alle Mitglieder** sichtbar.
3. **Teilnahme** — wer an **einem der verknüpften Einsätze** teilgenommen hat, sieht die Operation und **nur seine eigene Zeile** der Auszahlung — auch staffelübergreifend. Diese Sicht ist reine Lese-Sicht: kein Bearbeiten, keine Finanzen, keine Auszahlungszeilen anderer.

## Operation vs. Einsatz

- **Operation** = strategische Klammer **plus** gemeinsame Finanzen/Auszahlung über mehrere Einsätze.
- **Einsatz** = ein konkreter, planbarer Einsatz mit Teilnehmern, Schiffen und Zeitfenster (eigene Finanz-Einträge, die in die Operation einfließen).

## Wer darf was?

| Aktion | Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Operationen ansehen (Liste/Detail/Finanzen/Auszahlung)¹ | x | x | x | x |
| Operation anlegen / bearbeiten | | x | x | x |
| Auszahlung als „bezahlt" markieren | | x | x | x |
| „bezahlt" zurücknehmen | | | x | x |
| Operation löschen | | | | x |

¹ Ansehen setzt zusätzlich einen der drei [Sichtbarkeitspfade](#sichtbarkeit-wer-sieht-eine-operation) voraus; über den Teilnahme-Pfad gibt es keine Finanzen und nur die eigene Auszahlungszeile. Den vollständigen, verbindlichen Stand findest du in der [Rollen- und Rechte-Matrix](Rollen-und-Berechtigungen) bzw. in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Hinweise

- **Parallele Bearbeitung:** Jede Schreiboperation trägt eine Version mit. Hat jemand zwischenzeitlich dieselbe Operation geändert, erhältst du den Hinweis „Konflikt: Jemand war schneller" — lade über „Aktuelle Werte laden" den aktuellen Stand und wiederhole deine Änderung.
- **Zeiten** werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.

## Verwandte Seiten

- [Einsätze](Einsätze) — die einzelnen Einsätze, die eine Operation klammert.
- [Administration](Administration#systemeinstellungen) — die konfigurierbare Überweisungsgebühr.
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — wer was darf.
