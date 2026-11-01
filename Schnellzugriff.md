# Schnellzugriff

Der Schnellzugriff ist die Suche des Basetools: Er findet **Seiten, Reiter, Aktionen und Dinge** wie Einsätze, Materialien oder Mitglieder. Du öffnest ihn mit **Strg + K** (Mac: **⌘ + K**) auf jeder Seite, auch mitten in einem Eingabefeld, über das Suchfeld **„Seite oder Aktion suchen …"** im Kopf oder am Handy über die Lupe oben rechts (dort als Vollbild mit „Abbrechen").

Er zeigt dir immer nur das, was du ohnehin sehen darfst. Die Suche nach Dingen liest dieselben Daten wie die Seite, die der Treffer öffnet — ein Treffer verrät nie mehr als diese Seite.

## Ohne Eingabe

Der leere Schnellzugriff zeigt der Reihe nach, ohne Doppelungen:

1. deine **Favoriten** (siehe [Navigation](Navigation#favoriten)),
2. **Häufig** — bis zu fünf Seiten, die du oft besucht hast,
3. **Zuletzt** — bis zu vier zuletzt besuchte Seiten,

und darunter die **Aktionen**. „Häufig" und „Zuletzt" merkt sich dein **Browser** auf diesem Gerät (nicht dein Konto); die Besuche zählen etwa 30 Tage, ältere verblassen. Einzelne Dinge wie ein Einsatz, ein Auftrag oder ein Mitgliedsname landen dort **nie**.

## Mit Eingabe

Du tippst, und eine gemeinsame Liste **„Treffer"** füllt sich:

- **Seiten und Reiter** — Treffer, deren Name mit deinem Text beginnt, stehen vor solchen, die ihn enthalten, und diese vor Treffern im Pfad oder in Suchbegriffen. Oft besuchte Seiten rutschen etwas nach oben. Die Suche ist großzügig: Groß- und Kleinschreibung zählen nicht, „ue" findet „ü" und umgekehrt, „ss" findet „ß", und viele Seiten hören auf naheliegende Begriffe („Schiffe" findet den Hangar, „Konto" die Bank). Ausgeblendete Seiten und Reiter fehlen (siehe [Navigation](Navigation#anpassen-ausblenden-mehr-und-reihenfolge)); Seiten, die in der aktiven Org-Einheit nicht verfügbar sind, ebenfalls.
- **Dinge** — ab **zwei Zeichen** (bei einer Auftragsnummer reicht **eine Ziffer**) fragt der Schnellzugriff pro Art bis zu **fünf Treffer** ab:

| Art | Gefunden über | Öffnet |
|---|---|---|
| Einsatz (Mission) | Name | den Einsatz |
| Operation | Name | die Operation |
| Material | Name | das Material |
| Blueprint | Name | den Blueprint |
| Schiff | Schiffstyp | den Hangar, auf diesen Typ gefiltert |
| Org-Einheit | Name | das [Organigramm](Organigramm) mit der Einheit hervorgehoben |
| Auftrag | Nummer (genau oder Anfang) | den Auftrag |
| Mitglied | Name | das Organigramm mit der Person hervorgehoben |

  Du findest nur Mitglieder, die auch das Organigramm dir zeigt, und zwar unter dem Namen, den es zeigt (Anzeigename; der Benutzername nur, wenn keiner gesetzt ist), mit dem Rang, den du dort siehst. Ein Auftrag erscheint nur mit Nummer (`#12`), Status und Datum. Ein Einsatz einer anderen Einheit, der **intern** ist, taucht nicht auf.
- **Aktionen** — folgen in eigener Gruppe: **„Neuen Auftrag anlegen"**, **„Neue Mission anlegen"**, **„Neuen Raffinerieauftrag anlegen"**, **„In mein Lager einbuchen"**, als Logistiker **„Ins globale Lager einbuchen"**, **„Org-Einheit wechseln"** (mit mehreren Einheiten), **„Handbuch öffnen"**, der Sprachwechsel, **„Tastenkürzel anzeigen"** und **„Abmelden"**. Je nach Seite kommen Aktionen dieser Seite dazu, etwa ein Knopf, den sie ohnehin hat. Dazu gibt es Aktionen zur Navigation: die aktuelle Seite zum Favoriten machen oder entfernen, sie ausblenden und **„Anpassen"** öffnen — jeweils nur dort, wo das Menü den passenden Knopf hat. Aktionen **ändern nie selbst etwas**: Sie öffnen nur die Seite, den Dialog oder das Formular, in dem du bestätigst.

Dinge kommen etwas später als Seiten; die Liste sortiert sich neu, aber der markierte Treffer bleibt markiert, und **Enter** öffnet genau ihn. Kommt nichts, steht dort „Keine Treffer. Signal verloren."

## Präfixe: gezielt suchen

Mit einem Präfix am Anfang suchst du nur eine Art. Symbol und Wort sind gleichwertig, Groß-/Kleinschreibung und ein Leerzeichen nach dem Doppelpunkt sind egal, und die deutschen und englischen Wörter gehen in beiden Sprachen:

| Suche nach | Symbol | Wörter (DE / EN) |
|---|---|---|
| Aktionen | `>` | `aktion:` / `action:` |
| Seiten und Reiter | `/` | `seite:` / `page:` |
| Aufträge | `#` | `auftrag:` / `order:` |
| Mitglieder | `@` | `mitglied:` / `member:` |
| Einsätze | — | `mission:` |
| Operationen | — | `operation:` |
| Materialien | — | `material:` |
| Blueprints | — | `blueprint:` |
| Schiffe | — | `schiff:` / `ship:` |
| Org-Einheiten | — | `einheit:` / `unit:` |

Beispiele: `#12` findet Auftrag 12, `@meier` ein Mitglied, `mission:wing` Einsätze mit „wing" im Namen. Ein einzelnes **`?`** zeigt alle Präfixe als Liste; ein Klick auf eine Zeile setzt das Präfix ins Feld.

## Tasten im Schnellzugriff

| Taste | Wirkung |
|---|---|
| **↑ / ↓** | Treffer wählen |
| **Enter** | den gewählten Treffer öffnen |
| **Strg + Enter** (Mac: **⌘ + Enter**) | den Treffer in einem **neuen Tab** öffnen |
| **Tab** | das vorgeschlagene Präfix übernehmen |
| **Strg + D** | die gewählte Seite oder den Reiter zum Favoriten machen bzw. entfernen; der Schnellzugriff bleibt offen, ein Stern markiert die Zeile und eine Ansage sagt das Ergebnis |
| **Escape** | schließen (oder ein Klick daneben) |

Bei zwölf Favoriten ist das Hinzufügen nicht mehr möglich.

## Siehe auch

- [Navigation](Navigation) — Menü, Favoriten, Tastenkürzel Alt + 1 … 9 / Alt + 0
- [Startseite & Dashboard](Startseite-und-Dashboard)
- [Erste Schritte](Erste-Schritte#orientierung-im-fenster)
