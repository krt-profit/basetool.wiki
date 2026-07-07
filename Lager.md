# Lager

`/inventory` — die Lagerverwaltung deiner Org-Einheit. **Org-scoped**: du siehst die Bestände deiner Staffel oder deines Spezialkommandos (SK). Wer keiner Org-Einheit angehört, führt rein **persönliche** Einträge, die nur er selbst sieht.

Welche Org-Einheit gerade gilt, steht im **aktiven Bereich** — er erscheint im App-Titel (Kopfzeile und Browser-Tab) und wird über den Switcher **„Aktiver Bereich"** in der Seitenleiste umgeschaltet.

## Drei Sichten

| Sicht | URL | Was sie zeigt |
|---|---|---|
| **Aggregiertes Staffellager** | `/inventory` | Pro Material eine Zeile mit Gesamtmenge und Qualität, gebündelt über alle Lager-Standorte der Org-Einheit. |
| **Mein Lager** | `/inventory/my` | Nur Materialien, die *du* besitzt — filterbar nach Material, Mindest-Qualität, verknüpftem Auftrag/Einsatz und „nur persönliche Einträge" (siehe unten). |
| **Globales Lager** | `/inventory/all` | Detail-Sicht aller Bestände der Org-Einheit — wer hat was, an welchem Ort, in welcher Menge und Qualität. |

Im Admin-Modus „Alle Bereiche" wird die Aggregation über **alle** Org-Einheiten gerechnet — die App weist im Seitenkopf darauf hin.

### Stapel & Einträge (Gruppierung)

Jede Einlagerung ist ein **eigener Eintrag** — das Lager fasst nichts beim Speichern zusammen, sondern bewahrt jeden Beitrag (wer, wann, mit welcher Notiz). In den Sichten „Mein Lager" und „Globales Lager" werden Einträge, die in Material, Ort, Qualität, Besitzer und Verknüpfung übereinstimmen, nur für die **Anzeige** zu einem **Stapel** zusammengeklappt: Der Stapel zeigt Gesamtmenge, mittlere und maximale Qualität sowie die Anzahl der Einträge. Klappst du einen Stapel auf, werden seine Einzeleinträge nachgeladen (älteste zuerst, seitenweise). Alle Aktionen wirken immer auf einen **einzelnen Eintrag**, nie auf den ganzen Stapel.

## „Mein Lager": Filter „Nur persönliche Einträge"

Neben den Filtern Material / Mindest-Qualität / Auftrag / Einsatz hat „Mein Lager" einen Filter **„Nur persönliche Einträge"**. Ist er aktiv, werden nur deine privaten Bestände gezeigt — deine geteilten Beiträge ans Staffellager werden ausgeblendet. Ohne den Filter siehst du wie bisher beides (geteilt + persönlich). Der Filter ist über die URL steuerbar und damit teilbar, lässt sich mit den anderen Filtern kombinieren, und die Material-Summen passen sich immer an genau die sichtbaren Stapel an. Es ist ein reiner **Einschränkungs**-Filter (er weitet die Sichtbarkeit nie) und existiert nur in „Mein Lager", nicht in der staffelweiten Sicht.

## Material-Detail (`/inventory/material/{id}`)

Tiefe Material-Ansicht: alle Bestände eines Materials gruppiert nach Ort und Besitzer. Praktisch für „wer hat 200 SCU Quantum?". Hier lassen sich Einträge auch einem [Warenauftrag](Warenauftraege) zuordnen.

> **Auftrags-Zuordnung nur für passende Aufträge:** Ein Lagereintrag lässt sich nur noch Aufträgen zuordnen, die das jeweilige Material wirklich benötigen — das „Auftrag"-Dropdown bietet daher ausschließlich passende Aufträge an. Ältere Fehlzuordnungen zu Aufträgen, die das Material gar nicht auf der Materialliste haben, werden in der [Warenauftrag](Warenauftraege)-Ansicht als Warnhinweis aufgelistet, damit man sie auflösen kann.

## Einträge anlegen / ein- & ausbuchen

- **Einbuchen** — über „Lagereintrag einbuchen" (`/inventory/input`): Material, Qualität, Menge, Ort, optionale Verknüpfung zu Auftrag/Einsatz und Notiz. Neue Einträge entstehen außerdem automatisch beim Abschluss von [Raffinerie-Aufträgen](Raffinerie) und über [Warenauftrag](Warenauftraege)-Übergaben.
- **Ausbuchen** — pro Eintrag in der Aktionen-Spalte (Verbrauch / Verkauf, siehe [Der Ausbuchen-Dialog](#der-ausbuchen-dialog)). „Ausbuchen" nimmt Bestand aus dem Lager.
- **Umbuchen** — pro Eintrag in der Aktionen-Spalte (Doppelpfeil-Symbol, siehe [Der Umbuchen-Dialog](#der-umbuchen-dialog)): verschiebt Bestand, *ohne* ihn aus dem Lager zu nehmen — an einen anderen Ort/Nutzer oder zwischen deinem **persönlichen** Bestand und dem **gemeinsamen Lager**. Ein Teil-Transfer verringert die Quelle und legt einen neuen Eintrag an.
- **Bearbeiten** — Besitzer/Standort transferieren, Notiz und Verknüpfungen pflegen, „geliefert"-Status setzen (siehe [Bearbeiten je Eintrag](#bearbeiten-je-eintrag)).

Schreibende Aktionen sind für **Logistiker+** bzw. den Besitzer im Owner-Scope freigegeben; reine Ansicht steht allen Mitgliedern offen.

### Beim Einbuchen: Nutzer zuordnen & persönlich markieren

Je nach Weg ins Einbuchen-Formular hast du eine von zwei Zusatzoptionen:

- **Nutzer zuordnen** — buchst du in das **globale Lager** ein, kannst du den Eintrag über das Feld „Nutzer zuordnen" gleich einem anderen Mitglied als Besitzer geben. Lässt du es auf **„Eigener Eintrag"**, gehört der Eintrag dir. Praktisch, wenn du für jemand anderen einlagerst.
- **Als persönlicher Eintrag markieren** — buchst du über **„Mein Lager"** ein, kannst du den Eintrag als persönlich kennzeichnen. Ein persönlicher Eintrag ist nur für dich sichtbar und taucht **nicht** im globalen Lager der Org-Einheit auf. Ohne den Haken wird der Eintrag als geteilter Beitrag ins Staffellager geführt.

Die beiden Optionen schließen sich gegenseitig aus — pro Einbuchung erscheint genau die, die zum gewählten Weg passt.

### Der Ausbuchen-Dialog

Beim Ausbuchen eines Eintrags öffnet sich ein Dialog mit folgenden Feldern:

- **Zielbestand** und **Menge** — du gibst entweder an, **wie viel übrig bleiben** soll (Zielbestand), oder **wie viel du entnimmst** (Menge); die beiden Felder rechnen sich gegenseitig aus. Der Zielbestand darf 0 sein („alles entnehmen").
- **Ausbuchungsart** — zwei Möglichkeiten:
  - **Einfache Ausbuchung** (Verbrauch): Die Menge verschwindet aus dem Lager.
  - **Verkauf**: Du wählst das **Terminal**, an dem verkauft wurde, und trägst den **Verkaufsbetrag** ein. Ist für den Eintrag kein Verkauf möglich, wird die Option mit einem Hinweis gesperrt.

> Das frühere **„Umbuchung"** (Verschieben an einen anderen Ort/Nutzer) ist aus dem Ausbuchen-Dialog in den eigenen [Umbuchen-Dialog](#der-umbuchen-dialog) gewandert. „Ausbuchen" nimmt Bestand also nur noch aus dem Lager (Verbrauch oder Verkauf).

### Der Umbuchen-Dialog

Beim Umbuchen eines Eintrags öffnet sich ein Dialog, der Bestand **innerhalb** des Lagers verschiebt (nichts wird verbraucht). Über **Zielbestand**/**Menge** legst du wie beim Ausbuchen fest, wie viel umgebucht wird; die **Umbuchungsart** bestimmt die Richtung:

- **Ort / Nutzer** — die Menge wandert an einen anderen **Ort** und/oder zu einem anderen **Nutzer** (die frühere „Umbuchung"). Gehört der Ziel-Nutzer mehreren Org-Einheiten an, kannst du zusätzlich die **Ziel-Org-Einheit** wählen, in die gebucht wird — sonst bleibt die Heim-Staffel des Ziels erhalten.
- **Persönlich ↔ Lager** — schaltet die Markierung „persönlich" um (nur in „Mein Lager"). Die Richtung ergibt sich aus dem Eintrag:
  - Ein **persönlicher** Eintrag wird **ins gemeinsame Lager** umgebucht — die persönliche Markierung entfällt, die umgebuchte Menge gehört fortan zum Staffel-/SK-Bestand. Gehörst du mehreren Org-Einheiten an, wählst du die Ziel-Org-Einheit; bei genau einer wird diese automatisch verwendet.
  - Ein **geteilter** Eintrag wird **als persönlich** umgebucht — die Menge ist danach nur für dich sichtbar. Einträge, die einem [Warenauftrag](Warenauftraege) oder [Einsatz](Einsätze) zugeordnet sind, lassen sich nicht als persönlich umbuchen.

Bei einer Teilmenge bleibt der ursprüngliche Eintrag mit dem Rest erhalten, sonst wird er vollständig verschoben; die umgebuchte Menge entsteht immer als **neuer** Eintrag. Im **globalen Lager** (`/inventory/all`) bietet „Umbuchen" nur die Richtung **Ort / Nutzer** — die Persönlich↔Lager-Umbuchung gibt es nur in „Mein Lager".

### Markierte ausbuchen (Sammel-Ausbuchung)

In „Mein Lager" kannst du mehrere Einträge auf einmal vollständig ausbuchen, statt jeden einzeln abzuarbeiten:

1. Setze die **Auswahlhaken** an den gewünschten Einträgen. Über den Haken in einer Material-Zeile markierst du alle Einträge dieses Materials auf einmal.
2. Über der Liste zählt die Schaltfläche **„Markierte ausbuchen"** die markierten Einträge mit; sie ist nur aktiv, wenn mindestens einer markiert ist.
3. Nach einem Klick erscheint eine Rückfrage („Sollen die N markierten Einträge vollständig ausgebucht werden?"). Bestätigst du, werden alle markierten Einträge **komplett** ausgebucht (kein Teil-Transfer, kein Verkauf — reine Vollausbuchung).

### Bearbeiten je Eintrag

Klappst du einen Stapel auf, kannst du jeden Einzeleintrag direkt in seiner Zeile bearbeiten — ohne Umweg über ein eigenes Formular:

- **Auftrag** — ein Dropdown ordnet den Eintrag einem [Warenauftrag](Warenauftraege) zu (oder löst die Zuordnung). Es bietet nur Aufträge an, die das Material des Eintrags wirklich benötigen.
- **Einsatz** — ein Dropdown verknüpft den Eintrag mit einem [Einsatz](Einsätze) (oder hebt die Verknüpfung auf).
- **Notiz** — über das Stift-Symbol legst du eine Notiz an oder bearbeitest sie; eine vorhandene Notiz wird unter dem Eintrag angezeigt.
- **Ausbuchen** — das Ausbuchen-Symbol öffnet den oben beschriebenen [Ausbuchen-Dialog](#der-ausbuchen-dialog) für genau diesen Eintrag.
- **Umbuchen** — das Doppelpfeil-Symbol öffnet den [Umbuchen-Dialog](#der-umbuchen-dialog) für genau diesen Eintrag (Ort/Nutzer oder Persönlich ↔ Lager).
- **Für Börse freigeben** — der Haken „Für Börse" stellt den Eintrag auf die [Materialbörse](Materialboerse) (öffnet den Bemerkung-Dialog); der Status daneben zeigt „Auf Börse" oder „privat". Der **Standort** wird dabei nie an die Börse übertragen.

Im **globalen Lager** sind Auftrags- und Einsatz-Zuordnung sowie Notiz und Ausbuchen für Mitglieder ohne Schreibrechte schreibgeschützt — sie sehen die Zuordnung nur als Text. Änderungen wirken sofort und werden live in der Liste übernommen.

## Mengen: SCU oder Stück

Jedes Material wird in einer von zwei Mengenarten geführt — die Eingabefelder passen sich dem gewählten Material an:

- **SCU** (Standard Cargo Units): Dezimalwert größer als 0 mit **höchstens drei Nachkommastellen** (0,001er-Schritte). Du kannst Punkt oder Komma als Trennzeichen tippen; mehr als drei Stellen werden kaufmännisch auf drei gerundet. Einzige Ausnahme: Beim Ausbuchen darf der **Ziel-Bestand 0** sein (= „alles entnehmen").
- **Stück (PIECE)**: nur ganze Zahlen ≥ 1 — Trennzeichen werden beim Tippen verworfen, Brüche und Werte unter 1 abgelehnt.

Diese Regeln gelten überall, wo eine Material-Menge eingegeben wird (Einbuchen, Ausbuchen, [Materialien](Materialien), [Warenauftraege](Warenauftraege), [Raffinerie](Raffinerie)), und werden auch serverseitig erzwungen — ein nicht-Browser-Client kann sie nicht umgehen.

> Hinweis: Mengen des **[persönlichen Inventars](Persoenliches-Inventar)** sind eine andere Größe (immer ganze Stück ≥ 1), keine Material-SCU/Stück-Menge.

## Cross-Org-Einheit-Schutz

Mitglieder sehen **nie** Bestände fremder Org-Einheiten. Einzige Ausnahme: Materialien, die explizit einem [Warenauftrag](Warenauftraege) zugeordnet sind, tauchen im Auftrags-Workspace org-übergreifend auf — aber **nicht** in der regulären Lager-View einer fremden Org-Einheit.

## Eigentümer-Schutz (Owner-Escape)

Der **Besitzer** eines Lagereintrags darf seinen Eintrag **immer** sehen und bearbeiten — unabhängig davon, auf welche Org-Einheit der Eintrag gebucht ist, auch nach einem Wechsel des aktiven Bereichs oder ganz ohne Mitgliedschaft. Ein **Nicht**-Besitzer bleibt strikt an den Org-Scope gebunden.

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Lager ansehen | x | x | x | x |
| Eigene / persönliche Einträge ein-, aus- & umbuchen (inkl. Persönlich ↔ Lager) | x | x | x | x |
| Bestände der Org-Einheit verwalten | | x | x | x |

Logistiker und Einsatz-Manager sind Flags pro Mitgliedschaft; Offiziere erfüllen sie für die eigene Staffel automatisch, Admins org-übergreifend. Bereichsleitung und Organisationsleitung haben offiziersgleiche Zuständigkeit über die Lager ihrer untergeordneten Einheiten. Die maßgebliche, vollständige Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) sowie in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Gut zu wissen

- Zeiten werden in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
- Jede Änderung trägt eine Version. Bearbeitet jemand parallel denselben Eintrag, erscheint ein Konflikt-Hinweis (409) mit der Bitte, die Seite **neu zu laden**.
