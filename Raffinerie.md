# Raffinerie

Sidebar → *Flotte & Logistik* → **Raffinerieverwaltung** — Raffinerie-Aufträge bilden Refining-Jobs (Erz → SCU) inkl. Stammdaten, Laufzeit und Material-Ergebnissen ab. Sie gehören einer **Org-Einheit**: jede Org-Einheit sieht nur ihre eigenen Aufträge. Wer keiner Org-Einheit angehört, legt rein **persönliche** Aufträge an, die nur er selbst sieht.

> **Durchsuchbare Auswahlfelder:** Material- und Ortsauswahlen sind Suchfelder — beim Tippen wird der Katalog direkt auf dem Server durchsucht (wie bei der Nutzer- und Item-Suche). Angezeigt werden die ersten 25 Treffer; einfach weitertippen, um die Liste einzugrenzen. So bleibt jeder Eintrag auffindbar, egal wie groß der Katalog ist.

> Die aktive Org-Einheit (Staffel oder SK) steht im Anwendungstitel (Kopfzeile + Browser-Tab) und wird in der Sidebar unter **„Aktive Org-Einheit"** gewechselt. Sie bestimmt, welcher Org-Einheit ein neuer Auftrag zugeordnet wird und welche Aufträge du in der Liste siehst. Bist du in mehreren Einheiten und hast keine gewählt, fragt das Formular über **„Zuordnen zu"** nach.

## Lifecycle

| Status | Bedeutung |
|---|---|
| **Offen** | Geplant, noch nicht gestartet. |
| **In Bearbeitung** | Läuft (von „Gestartet" bis „Ende"). |
| **Abgeschlossen** | Fertig — Materialien können ins Lager gebucht werden. |
| **Abgebrochen** | Abgebrochen / verworfen. |

## Liste

Die Liste zeigt **ID**, **Besitzer**, **Status**, **Ende**, **Ort**, **Einsatz**, **Materialien** und **Aktionen**; über **„Neuer Auftrag"** legst du einen an. Das Startdatum steht (zur Platzersparnis) nur in den Auftragsdetails. Ist bei einem Admin „Alle Org-Einheiten" gewählt, gibt es zusätzlich die Spalte **Staffel**.

Die Liste wird **seitenweise** geladen statt alle Aufträge auf einmal: Über die Seiten-Navigation blätterst du, und die Seitengröße (10 / 50 / 100, Standard 50) wählst du selbst. Die aktiven Filter (Status / „Meine Aufträge") bleiben beim Blättern erhalten.

### Filter

- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgeschlossen / Abgebrochen).
- **Meine Aufträge** — Haken setzen, um nur die eigenen Aufträge zu sehen.

Beide Filter werden **pro Browser gemerkt** und beim nächsten Öffnen der Liste automatisch wiederhergestellt — wie bei der Warenauftrags-Warteschlange.

### Live-Aktualisierung

Legt jemand einen Raffinerie-Auftrag an, bearbeitet, lagert ein oder bricht ihn ab, aktualisiert sich deine offene Liste **ohne Neuladen** — mit deinen eigenen Filtern und deiner eigenen Seite. Der Haken „Meine Aufträge" eines anderen Nutzers wirkt sich dabei nie auf deine Ansicht aus. Beim **Einlagern** wird zusätzlich ein offenes [Lager](Lager) aktualisiert, weil die eingelagerte Ausbeute dort sofort auftaucht.

## Auftrag anlegen

Die Seite **„Neuer Raffinerieauftrag"** enthält:

- **Raffinerie** (Ort / Station)
- **Raffiniermethode** (siehe unten)
- **Materialien** — je Zeile **Eingangsmaterial**, **Eingangsmenge (Units)** und **Qualität**, dazu **Ausgangsmaterial (Optional)** mit **Ausgangsmenge (Units)**; die **Ausgangsmenge (SCU)** wird automatisch berechnet. Weitere Zeilen über **„Material hinzufügen"**.
- Laufzeit: **Startdatum** (mit **„Jetzt"**-Knopf) + **Dauer** in Stunden/Minuten; **„Fertig am"** wird daraus berechnet
- Auftragsfinanzen (siehe unten)
- **Einsatz (Optional)** — ein verknüpfter [Einsatz](Einsätze). Speichern lässt sich nur ein Einsatz, an dem der **Besitzer** des Auftrags teilnimmt (siehe unten).
- **Status** (Offen / In Bearbeitung / Abgeschlossen / Abgebrochen)

Logistiker können Aufträge über das Feld **„Besitzer"** auch **für andere Mitglieder** anlegen.

**Einsatz nur mit Teilnahme.** Ein verknüpfter Auftrag fließt in die Auszahlung der Operation ein: Sein Ergebnis landet im Topf, seine Kosten werden dem Besitzer gutgeschrieben. Deshalb lässt sich ein Auftrag nur mit einem Einsatz verknüpfen, an dem sein Besitzer als Teilnehmer eingetragen ist — das gilt auch, wenn ein Logistiker oder Einsatzleiter den Auftrag anlegt oder ändert. Andernfalls erscheint „Dieser Einsatz kann nicht verknüpft werden: Der Besitzer des Auftrags nimmt nicht an ihm teil." Trag den Besitzer zuerst beim Einsatz ein, oder lass das Feld leer. Eine bestehende Verknüpfung bleibt beim Bearbeiten erhalten, und das Feld zu leeren ist immer möglich.

Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt. Jeder Auftrag trägt eine Version: Speichert jemand parallel, bekommst du den Hinweis „Konflikt: Jemand war schneller".

### Raffiniermethode und Methoden-Bewertung

Pro Auftrag wählst du die **Raffiniermethode**. Sobald eine Methode gewählt ist, blendet das Basetool direkt daneben drei Bewertungen ein, damit du die Methoden vergleichen kannst:

- **Ertrag** — wie viel Ausbeute die Methode liefert (Niedrig / Mittel / Hoch).
- **Kosten** — wie teuer die Methode ist (Niedrig / Mittel / Hoch).
- **Dauer** — wie schnell sie arbeitet (Langsam / Mittel / Schnell).

Solange keine Methode gewählt ist, bleibt die Bewertung ausgeblendet.

### Ertrags-Bonus/Malus je Material

Hat die gewählte Raffinerie für ein Eingangsmaterial einen Ertrags-Modifikator (aus UEX-Daten), zeigt das Basetool neben **„Ausgangsmenge (Units)"** ein kleines **Abzeichen** mit dem Prozentwert:

- **Grün** mit `+`-Zeichen → Bonus (die Raffinerie liefert mehr).
- **Rot** mit `-`-Zeichen → Malus (die Raffinerie liefert weniger).

Das Abzeichen erscheint erst, wenn Raffinerie und Eingangsmaterial gesetzt sind und für diese Kombination UEX-Daten vorliegen; sonst bleibt es aus. Wechselst du die Raffinerie oder das Material, aktualisiert es sich ohne Neuladen.

### Auftragsfinanzen

Jeder Auftrag kann seine Wirtschaftlichkeit mitführen. Du trägst drei Beträge (in aUEC) ein:

- **Auftragskosten** — die regulären Kosten des Refining-Jobs.
- **Sonstige Kosten** — zusätzliche Kosten obendrauf.
- **Ore Sales** — Erlös aus dem Verkauf des Erzes/Ergebnisses.

Daraus berechnet das Basetool live ein schreibgeschütztes Feld **Gewinn/Verlust**:

> Gewinn/Verlust = Ore Sales − Auftragskosten − Sonstige Kosten

Der Wert aktualisiert sich sofort beim Tippen (ohne Speichern) und wird bei einem Verlust **rot** hervorgehoben. Leere Beträge zählen als 0. Maßgeblich gespeichert wird erst beim Klick auf **Speichern** — die Vorschau ist nur eine Anzeigehilfe.

## Auftrag aus Screenshot vorausfüllen (Extractor-Import)

Statt alle Zeilen von Hand abzutippen kannst du einen Raffinerie-Auftrag aus einem **Screenshot des In-Game-Raffinerie-Bildschirms** vorausfüllen lassen. Den Screenshot liest der **[Desktop-Extractor](Desktop-Extractor)** lokal auf deinem Rechner aus und erzeugt daraus eine JSON-Datei. Bilder verlassen deinen Rechner nie — nur das ausgelesene JSON geht an das Basetool.

So läuft es ab:

1. Du erstellst mit dem [Desktop-Extractor](Desktop-Extractor) die JSON-Datei (Setup-Panel des Raffinerie-Bildschirms, nach „GET QUOTE").
2. Du bringst das JSON ins Anlege-Formular — entweder per **Datei-Import** auf der Seite „Neuer Raffinerieauftrag" (Knopf **„Aus Screenshot-Extract importieren (JSON)"**) oder per **Ein-Klick-Versand** direkt aus dem Extractor (siehe [Desktop-Extractor](Desktop-Extractor)). Neben dem Import-Button führt dich **„SC Extractor laden“** zum neuesten Release des Desktop-Tools, falls du es noch nicht hast.
3. Das Basetool gleicht **Materialien, Ort und Methode** gegen die Stammdaten ab und füllt das Formular vor. Du bekommst einen **ungespeicherten Entwurf** zur Kontrolle — nichts wird automatisch gespeichert.
4. Du prüfst den Entwurf, korrigierst Hinweise und klickst erst dann auf **Speichern**.

Das Speichern läuft danach über denselben normalen Anlege-Weg wie ein von Hand erfasster Auftrag — mit voller Prüfung und Org-Einheits-Zuordnung. Der Import legt also nie selbst einen Auftrag an.

### Was der Entwurf dir zeigt

Über dem Formular fasst ein Banner zusammen, wie viele Zeilen erkannt und wie viele übersprungen wurden. Zusätzlich markiert das Basetool einzelne Felder mit Hinweisen, z. B.:

- **Nicht erkanntes Material** — der Name ließ sich nicht eindeutig zuordnen. Wenn es nahe Treffer gibt, kannst du sie per Klick-Chip ins Auswahlfeld übernehmen; sonst wählst du das Material selbst.
- **Unsicherer Treffer** — ein Material wurde übernommen, aber mit niedriger Trefferwahrscheinlichkeit (als Prozentwert angezeigt). Bitte kurz gegenprüfen.
- **Ort / Methode nicht erkannt** — bleibt leer und muss von dir gesetzt werden (normal, wenn der Screenshot die Kopfzeile nicht enthält).
- **Zeile übersprungen** — z. B. weil der REFINE-Schalter aus war oder die Menge 0 war.
- **Ohne Ertragswert** — die Aufnahme entstand vor „GET QUOTE"; im Spiel GET QUOTE drücken und neu aufnehmen.
- **Ungültige Qualität** — ein Qualitätswert außerhalb von 0–1000; im Formular korrigierbar, aber nicht speicherbar, bis er stimmt.

Solche Hinweise blockieren das Speichern nicht pauschal — leere Pflichtfelder (z. B. ein nicht erkanntes Material) musst du aber vor dem Speichern ausfüllen. Die Startzeit übernimmt das Basetool, wenn möglich, aus dem Aufnahmezeitpunkt der Screenshots.

> **Große Aufträge:** Lange Materiallisten, die über mehrere Screenshots aufgenommen wurden, werden unterstützt — der Extractor fügt die Bilder zu einer zusammenhängenden Auftragsliste zusammen.

> **Vollständig muss es sein:** Ein Extrakt wird abgelehnt, wenn es **keine einzige Material-Zeile** oder **kein Quellbild** enthält — beides kann bei einer echten Aufnahme nicht vorkommen und deutet auf eine unvollständige Erkennung hin. Nimm das Panel in dem Fall neu und vollständig auf (den Spaltenbereich mit QTY nicht abschneiden) und werte erneut aus. Das gilt gleichermaßen für den Datei-Upload und den Ein-Klick-Versand.

Den Extractor selbst, seine Installation und den Ein-Klick-Versand beschreibt die Seite **[Desktop-Extractor](Desktop-Extractor)**.

## Abschluss

Wenn der Auftrag läuft und endet, setzt du den Status auf **Abgeschlossen**. Beim Abschluss kannst du die Ergebnis-Materialien direkt ins [Lager](Lager) buchen.

### Einlagern-Dialog

Über **Einlagern** öffnet sich ein Dialog mit einem Block je Ergebnis-Material. Pro Block füllst du:

- **Menge** — die einzulagernde Menge. Die Einheit (Stück oder SCU) richtet sich nach dem Material; bei SCU bekommst du den passenden SCU-Hinweis eingeblendet.
- **Qualität** — Qualitätswert (0–1000).
- **Lagerort** — wohin das Material gebucht wird.
- **Mitglied** — auf wessen Inventar die Buchung läuft. Ein **anderes** Mitglied auswählen dürfen nur Logistiker (sowie Offiziere und Admins); allen anderen zeigt das Feld unveränderlich den eigenen Namen. Sonst ließen sich beliebige Mengen in fremde Bestände buchen.
- **Org-Einheit** — in welche Org-Einheit (Staffel oder SK) eingelagert wird; vorbelegt mit der Org-Einheit des Auftrags.
- **Auftrag (Optional)** — verknüpft die Buchung mit einem passenden [Warenauftrag](Warenauftraege) (siehe unten).
- **Als persönlichen Eintrag einlagern** — bucht diese Zeile direkt in den **privaten** Bestand des gewählten Mitglieds statt ins geteilte Staffellager (siehe unten).
- **Notiz (Optional)** — freier Hinweis, Zustand oder Kontext zum Lagereintrag.

Über das **„+"** neben einem Material teilst du dessen Menge auf mehrere Einlager-Zeilen auf (z. B. zwei Lagerorte — oder, als Logistiker, zwei Mitglieder). Materialien mit fester Menge lassen sich nicht aufteilen.

### Persönlich einlagern

Setzt du bei einer Zeile den Haken **„Als persönlichen Eintrag einlagern"**, landet diese Menge als **persönlicher** Lagereintrag beim gewählten Mitglied — genau wie beim Einbuchen über [Mein Lager](Lager). Der Eintrag ist nur für den Besitzer sichtbar und taucht **nicht** im globalen Lager der Org-Einheit auf. Ohne den Haken bleibt es wie bisher ein geteilter Beitrag ins Staffellager.

Weil die Markierung pro Zeile gilt, kannst du eine Ausbeute über das **„+"** aufteilen: ein Teil geht ins gemeinsame Lager, der andere in den privaten Bestand.

Persönliche Einträge tragen **keine Zuordnung**:

- Das Feld **„Auftrag"** wird gesperrt und geleert, solange der Haken gesetzt ist — die Kombination aus „persönlich" und Warenauftrag wird abgelehnt.
- Ist der Raffinerieauftrag mit einem [Einsatz](Einsätze) verknüpft, wird dieser Einsatz für die persönliche Zeile **nicht** vermerkt (geteilte Zeilen desselben Dialogs behalten ihn). Persönlich einlagern heißt gerade, die Menge aus dem Einsatz-Topf herauszunehmen.

Du musst also nicht mehr erst geteilt einlagern und den Eintrag danach im [Lager](Lager) auf „persönlich" umbuchen — das bleibt aber weiterhin möglich, wenn du dich erst später entscheidest.

Beim Einlagern bietet dir die Auswahl **„Auftrag"** alle aktiven [Warenaufträge](Warenauftraege) an, die das eingelagerte Material in der passenden Qualität benötigen — über beide Auftragsarten hinweg (Material- wie Item-Aufträge). So fallen Item-Aufträge nicht mehr aus der Liste, und die Auswahl bleibt befüllt, statt unter Umständen leer zu sein.

## Auftrag bearbeiten oder abbrechen

Solange du den Auftrag bearbeiten darfst (Besitzer oder Logistiker), öffnest du ihn aus der Liste über **„Details"** und änderst die Felder direkt auf der Seite **„Raffinerieauftrag Details"**. **Speichern** schreibt die Änderungen; bei einem parallelen Speichern eines anderen Nutzers bekommst du den Konflikt-Hinweis. Darfst du den Auftrag nicht bearbeiten, sind die Felder schreibgeschützt und du siehst ihn nur.

Bei Aufträgen, die noch **Offen** oder **In Bearbeitung** sind, steht zusätzlich **„Auftrag Abbrechen"** bereit. Nach einer Rückfrage setzt das den Status auf **Abgebrochen** — der Auftrag bleibt erhalten und in der Liste sichtbar (über den Status-Filter „Abgebrochen" findest du ihn wieder). Ein Löschen von Raffinerieaufträgen gibt es in der Oberfläche nicht.

## Rundungsverhalten (Units → SCU)

Die Raffinerie rechnet in *Units*, das Lager in *SCU*. Die Umrechnung rundet je nach Systemeinstellung **auf** („Aufrunden (Ceil)") oder **ab** („Abrunden (Floor)"). Konfiguration durch Admins unter [Administration → Systemeinstellungen](Administration#systemeinstellungen).

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Auftrag ansehen | x | x | x | x |
| Eigene Aufträge anlegen / bearbeiten / abschließen | x | x | x | x |
| Auftrag aus Screenshot vorausfüllen (Import-Entwurf) | x | x | x | x |
| Aufträge der Org-Einheit verwalten / für andere anlegen | | x | x | x |
| Ausbeute auf **ein anderes Mitglied** einlagern | | x | x | x |

Den Screenshot-Import darf jedes angemeldete Mitglied nutzen — er erzeugt nur einen Entwurf, keine gespeicherten Daten. Bearbeiten, abbrechen und ins Lager buchen darf neben dem Besitzer des Auftrags auch ein Logistiker. Die maßgebliche Rollen-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
