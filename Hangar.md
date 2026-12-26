# Hangar

Menü → *Einsatz & Flotte* → **Hangar** (Reiter **Hangar** und **Schiffskatalog**) — Verwaltung deiner Schiffe (Versicherung, Ort, Fitted-Status) und die Flotte aller für dich sichtbaren Org-Einheiten. Schiffe gehören immer dir persönlich und sind auf eine Org-Einheit (Staffel oder SK) gebucht.

## Zwei Tabs

Der Hangar ist **eine Seite mit zwei Tabs**:

- **„Meine Schiffe"** — deine eigenen Schiffe und deine [Loaner](#loaner). Die Zahl am Tab nennt, wie viele davon zur aktuellen Suche passen; ausgeblendete Loaner zählen nicht mit.
- **„Org-Einheit ALP"** (mit dem Kürzel deiner aktiven Org-Einheit; ohne aktive Org-Einheit nur **„Org-Einheit"**) — die Schiffe aller sichtbaren Org-Einheiten, nach Schiffstyp zusammengefasst. Die Zahl am Tab nennt die Anzahl der **Schiffstypen**, nicht der Schiffe; Konzeptschiffe zählen nicht mit.

Beide Tabs haben eine eigene Adresse (`/hangar` und `/hangar/squadron`), alte Links und Lesezeichen funktionieren weiter. Früher war die Org-Einheitsübersicht eine eigene Seite hinter dem Button „Org-Einheitsübersicht"; diesen Button und „Zurück zum Hangar" gibt es nicht mehr.

## Konzeptschiffe

Ein **Konzeptschiff** ist ein Schiff, das RSI verkauft, das aber noch nicht für Spieler flugbereit ist – es ist noch im Konzept oder in Produktion. Du kannst es in deinem Hangar führen, aber es fliegt nirgends mit:

- Es zählt in **keiner Einsatzbereitschaft**, weder bei dir noch im Tab „Org-Einheit", und hat keinen „Fitted"-Haken.
- Es lässt sich **keinem Einsatz zuteilen**, und Einsätze, Missionsvorlagen und die [Profitberechnung](Materialien#profitberechnung) bieten seinen Typ nicht an.
- Es ist **immer gepledged** (siehe [Herkunft](#herkunft)).
- Es bringt dir die **Loaner** seines Typs (siehe [Loaner](#loaner)).

Welche Schiffstypen Konzeptschiffe sind, legt der Schiffskatalog fest: nach einer gepflegten Liste der Schiffe, die RSI verkauft, die aber noch nicht flugbereit sind, und nach der [Loaner Ship Matrix](https://support.robertsspaceindustries.com/hc/en-us/articles/360003093114-Loaner-Ship-Matrix) von RSI: Ein Typ, für den RSI Loaner verleiht und der nicht in den Spieldateien steht, ist ein Konzeptschiff. Auch ein Typ, der schon in den Spieldateien steht, kann als Konzeptschiff gelten. Du erkennst ihn überall an seinem Chip: **„Im Konzept"** oder **„In Produktion"**, wenn bekannt ist, wie weit RSI mit dem Schiff ist, sonst **„Konzeptschiff"**. Ein Typ, der nicht in den Spieldateien steht und kein Konzeptschiff ist, trägt stattdessen **„Nicht im Spiel"**.

### Wenn der Schiffskatalog einen Typ ändert

Wird ein Schiffstyp zum Konzeptschiff, stellt das Basetool deine Schiffe dieses Typs auf „Gepledged" und nimmt ihnen den „Fitted"-Haken. Sind sie einer Einsatz-Einheit eines geplanten oder laufenden Einsatzes zugeteilt, fallen sie dort heraus; abgeschlossene und abgebrochene Einsätze behalten sie. Wird ein Typ wieder flugbereit, ändert sich an deinen Schiffen nichts, ihre Herkunft kannst du dann aber wieder selbst wählen.

Darüber bekommst du **eine** Benachrichtigung **„Schiffstypen in deinem Hangar vom Schiffskatalog geändert"**, auch wenn sich mehrere Typen auf einmal ändern. Sie nennt die Typen, die jetzt Konzeptschiffe oder wieder flugbereit sind, und die Loaner, die du dadurch neu bekommst oder verlierst. Deine geöffneten Hangar-Seiten, die Org-Einheit-Übersicht und die betroffenen Einsätze aktualisieren sich ohne Neuladen.

## Loaner

Ein **Loaner** ist ein Leihschiff, das RSI dir für ein Konzeptschiff stellt, bis es für Spieler flugbereit ist. Welcher Typ welche Loaner bringt, steht in der Loaner Ship Matrix von RSI; das Basetool liest sie als **Loaner-Matrix** und vergibt deine Loaner daraus selbst. Du legst sie nicht an und kannst sie nicht löschen:

- Hältst du ein Konzeptschiff, bekommst du jeden Loaner, den die Loaner-Matrix für seinen Typ nennt. Jeden Loaner-Typ hast du **nur einmal**, egal wie viele deiner Schiffe ihn gewähren.
- Ein eigenes Schiff desselben Typs ersetzt den Loaner nicht; beide stehen in deinem Hangar.
- Nur deine eigenen Schiffe gewähren Loaner; ein Loaner gewährt keinen weiteren.
- Ein Loaner ist immer ein für Spieler flugbereites Schiff aus den Spieldateien.
- Ein neuer Loaner steht an deiner Home Location aus dem [Profil](Erste-Schritte#meine-home-location) (ohne Home Location ohne Ort) und ist nicht fitted. Er kommt in die Einheit, in der alle seine gewährenden Schiffe stehen; stehen sie in verschiedenen Einheiten, in deine Einheit, wenn du genau einer angehörst, sonst in keine.
- Löschst du dein letztes Schiff, das einen Loaner gewährt, oder änderst seinen Typ, verschwindet der Loaner. Kommt er später zurück, ist er ein neuer Eintrag.
- Ändert der Schiffskatalog, was ein Typ gewährt, bekommst oder verlierst du Loaner und erfährst das mit der Benachrichtigung von [oben](#wenn-der-schiffskatalog-einen-typ-ändert). Was du selbst in deinem Hangar änderst, bringt diese Benachrichtigung nicht; die Liste zeigt die neuen Loaner sofort.

## Die Liste „Meine Schiffe"

Jede Zeile zeigt:

- **Schiff** — links ein Kästchen zum Markieren, daneben den Namen deines Schiffs, darunter Hersteller und Typ (ohne Namen steht oben „Hersteller Typ" und darunter „ohne Namen"); ein Konzeptschiff trägt hinter dem Namen seinen Chip (**„Im Konzept"**, **„In Produktion"** oder **„Konzeptschiff"**),
- **Standort**,
- **Versicherung** als Chip: **LTI**, **Keine** oder die Laufzeit, z. B. **„6 Mon."**,
- **Status** als Punkt mit **„Einsatzbereit"** oder **„Nicht bereit"**; ein Konzeptschiff zeigt „–" („Ein Konzeptschiff hat keinen Einsatzstatus."),
- **Einheit** — das Kürzel der Org-Einheit, auf die das Schiff gebucht ist, oder „—" ohne Einheit,
- rechts das Personen-Symbol **„Einheit ändern"** und das Stift-Symbol **„Bearbeiten"**.

Deine Loaner stehen als eigene Zeilen dazwischen (siehe [Loaner in „Meine Schiffe"](#loaner-in-meine-schiffe)). Auf dem Smartphone wird jede Zeile zu einem kompakten Listeneintrag.

## Schiff anlegen / bearbeiten

Über **„Schiff hinzufügen"** öffnet sich ein Modal-Dialog mit diesen Feldern:

- **Hersteller** — filtert die Schiffstyp-Auswahl. Zur Wahl stehen nur Hersteller, die mindestens einen auswählbaren Schiffstyp bauen; reine Waffen- oder Komponentenhersteller fehlen hier.
- **Schiffstyp** (Pflichtfeld) — aus den Stammdaten, in zwei Gruppen: **„Flugbereit"** mit den Schiffen aus den Spieldateien (P4K-Katalog) und **„Nicht flugbereit (immer gepledged)"** mit den [Konzeptschiffen](#konzeptschiffe), jedes mit seinem Status dahinter, z. B. „Kraken · Konzeptschiff". Wählst du ein Konzeptschiff, zeigt der Dialog den Hinweis **„Nicht flugbereit: zählt nirgends mit und kann keinem Einsatz zugeteilt werden."** und nennt die Loaner, die es dir bringt („Gewährt Loaner: …"). Fehlt ein Schiffstyp, wende dich an die Administration. Neben der Auswahl steht das Logo des Herstellers.
- **Name** (optional) — z. B. ein selbst vergebener Schiffsname.
- **Versicherung** (Pflichtfeld) — Schalter **Keine · Monate · LTI**; bei „Monate" trägst du die Zahl der Monate ein (1 bis 120).
- **Ort** (optional) — eine Location aus den Stammdaten. Beim Hinzufügen ist er mit deiner Home Location aus dem [Profil](Erste-Schritte#meine-home-location) vorbelegt.
- **Herkunft** — beim Hinzufügen Pflicht: **„Gepledged"** oder **„Ingame gekauft"** (siehe [Herkunft](#herkunft)). Bei einem Konzeptschiff steht sie fest auf „Gepledged" („Ein Konzeptschiff ist immer gepledged.").
- **Fitted (Einsatzbereit)** — Haken für „einsatzbereit"; bei einem Konzeptschiff fehlt er.
- **Zuordnen zu** (besitzende Org-Einheit) — nur beim **Anlegen** und nur, wenn du in mehreren Org-Einheiten bist; die aktive Org-Einheit aus dem Menü ist dann schon ausgewählt, sonst steht dort „Bitte wählen". Bei genau einer Mitgliedschaft wird automatisch diese gestempelt; ohne jede Mitgliedschaft bleibt das Schiff ohne Org-Einheit.

Den Dialog öffnest du über **„Schiff hinzufügen"** oben rechts im Seitenkopf bzw. über das Stift-Symbol einer Zeile. Anlegen, Bearbeiten und Löschen passieren ohne Seiten-Reload (in-place). Beim Bearbeiten gibt es zusätzlich einen **Löschen**-Button mit Sicherheitsabfrage; die Auswahl „Zuordnen zu" fehlt dort – die Einheit änderst du über die eigene Zeilenaktion.

Übernimmt der Schiffskatalog gerade einen Import der Spieldateien, kann eine Änderung an deinen Schiffen oder Loanern für einen Moment abgelehnt werden: **„Der Katalog wird gerade aktualisiert …"**. Gespeichert wird dann nichts; versuche es in ein paar Sekunden noch einmal.

**Typ auf ein Konzeptschiff ändern.** Änderst du beim Bearbeiten den Typ eines Schiffs auf ein Konzeptschiff, steht es danach auf „Gepledged" und ist nicht mehr fitted. Ist es einer Einsatz-Einheit eines geplanten oder laufenden Einsatzes zugeteilt, fällt es dort heraus; die Einheit behält Typ und Namen, und die Einsatzleitung bekommt eine Meldung. Abgeschlossene und abgebrochene Einsätze behalten das Schiff. Änderst du den Typ später wieder auf ein flugbereites Schiff, bleibt es gepledged, die Herkunft kannst du dann aber wieder wählen.

**Halb ausgefülltes Schiff wiederherstellen.** Was du beim **Hinzufügen** einträgst, merkt sich das Basetool in diesem Browser-Tab, bis du speicherst — auch wenn du den Dialog schließt. Lädt die Seite neu, steht oben auf der Seite, dass zum Dialog noch Eingaben vorliegen: **„Wiederherstellen“** öffnet ihn wieder und füllt ihn aus; **„Verwerfen“** löscht die Eingaben. Beim Bearbeiten eines Schiffs merkt sich das Basetool nichts.

## Einheit ändern

Über das Personen-Symbol **„Einheit ändern"** einer Zeile buchst du ein eigenes Schiff nachträglich auf eine andere Org-Einheit um. Zur Wahl steht **„Keine Einheit"**. Mit der Rolle `KRT Member` kannst du auch jede aktive Org-Einheit wählen, in der du direkt Mitglied bist (Staffel, Spezialkommando, Bereich, Organisationsleitung). Nach dem Speichern zeigt die Zeile sofort die neue Einheit, und das Schiff erscheint im Tab „Org-Einheit" dieser Einheit; mit „Keine Einheit" verschwindet es dort wieder. Das ist z. B. nötig, wenn eine [verbundene Anwendung](Verbundene-Anwendungen) ein Schiff ohne Einheit angelegt hat, weil du mehreren Einheiten angehörst und sie keine gewählt hat.

Die Einheit wird getrennt vom übrigen Schiff gespeichert: Ändert jemand parallel Name, Ort oder Fitted-Status desselben Schiffs, gibt es **keinen** Konflikt. Nur zwei gleichzeitige Einheiten-Änderungen am selben Schiff melden einen Konflikt. Deine anderen geöffneten Hangar-Seiten aktualisieren sich ohne Reload.

### Mehrere Schiffe auf einmal

Willst du viele Schiffe umbuchen – etwa nachdem eine verbundene Anwendung deine ganze Flotte ohne Einheit angelegt hat –, markierst du sie über die Kästchen links in den Zeilen. Das Kästchen im Tabellenkopf markiert alle Schiffe der angezeigten Seite. Sobald etwas markiert ist, erscheint unter der Liste eine Leiste mit der Anzahl, **„Auswahl aufheben"** und **„Einheit ändern"**; dort setzt du auch die [Herkunft](#herkunft) mehrerer Schiffe auf einmal.

„Einheit ändern" öffnet denselben Dialog wie die Zeilenaktion und nennt die Zahl der markierten Schiffe. Haben alle dieselbe Einheit, ist sie schon ausgewählt, sonst „Keine Einheit". Nach dem Speichern zeigen alle Zeilen sofort ihre neue Einheit, und eine Meldung sagt, wie viele Schiffe umgebucht wurden und wie viele schon in dieser Einheit waren (die werden übersprungen).

- Markiert bleiben nur Schiffe, die du gerade siehst: Suchen, Filtern oder Blättern hebt die Markierung der übrigen auf.
- Gehört ein markiertes Schiff nicht (mehr) dir, wird die ganze Aktion abgelehnt und nichts geändert.
- Hast du ein Schiff schon vorher im Einzel-Dialog geöffnet, meldet dieser nach einer Mehrfach-Änderung einen Konflikt – lade dann die aktuellen Werte.

## Herkunft

Jedes Schiff in „Meine Schiffe" hat eine **Herkunft**:

- **Gepledged** – mit echtem Geld auf der RSI-Website gekauft.
- **Ingame gekauft** – im Spiel mit aUEC gekauft.
- **Herkunft unbekannt** – noch nicht gewählt.

Das zählt bei einem Wipe: Nach einem [Patchwechsel](Patchwechsel) mit Full Wipe entfernt das Basetool nur Schiffe mit der Herkunft **„Ingame gekauft"**, und auch nur die, die **vor dem Live-Gang des Patches** angelegt wurden. Gepledgte Schiffe und Schiffe mit unbekannter Herkunft bleiben immer stehen. Ist ein gelöschtes Schiff einer Einsatz-Einheit zugeteilt, wird es dort entfernt, und die Einsatzleitung bekommt wie bei jedem gelöschten Schiff eine Nachricht. Prüfe deshalb vor einem großen Patch die Herkunft deiner Schiffe.

Die Herkunft steht als Chip unter dem Schiffsnamen. Sie ist nur für dich (und die Administration) sichtbar, nicht im Tab „Org-Einheit" und nicht in Einsätzen.

Ein [Konzeptschiff](#konzeptschiffe) ist immer **„Gepledged"**: beim Anlegen, beim Bearbeiten und auch, wenn du den Typ eines Schiffs auf ein Konzeptschiff änderst.

### Herkunft setzen

- **Neues Schiff:** Beim Hinzufügen wählst du „Gepledged" oder „Ingame gekauft".
- **Ein Schiff ändern:** im Bearbeiten-Dialog die Herkunft wählen und speichern.
- **Mehrere Schiffe auf einmal:** die Schiffe in der Liste anhaken und in der Leiste unten **„Als gepledged markieren"** oder **„Als ingame gekauft markieren"** klicken. Konzeptschiffe überspringt „Als ingame gekauft markieren"; die Meldung zählt sie als übersprungen.

### Importierte Schiffe

Schiffe aus einem [Datei-Import](#schiffs-import) (CCU Game Fleetview, HangarXPLOR, Fleetyards, StarJump, Hangar Extension) und Schiffe mit Pledge-ID sind **fest als gepledged**, denn diese Tools lesen nur gepledgte Schiffe. Ihre Herkunft lässt sich nicht ändern. Ein Import ordnet einer Zeile der Datei außerdem nie ein Schiff zu, das du als „Ingame gekauft" markiert hast.

### Unbekannte Herkunft finden

Über der Liste zeigt ein Hinweis, wie viele deiner Schiffe noch keine Herkunft haben. Mit dem Schalter **„Herkunft unbekannt"** in der Werkzeugleiste zeigt die Liste nur diese Schiffe. So kannst du sie anhaken und in einem Schritt markieren.

## Suchen, Filtern, Sortieren und Blättern

„Meine Schiffe" lädt deine Schiffe **seitenweise** statt alle auf einmal. Die Werkzeugleiste über der Liste hat:

- **Suchfeld** („Nach Schiffstyp suchen..."): filtert schon beim Tippen serverseitig über die **gesamte Flotte** (nicht nur die gerade angezeigte Seite) nach Hersteller oder Schiffstyp.
- **Schalter „Alle · Bereit · Nicht bereit"**: zeigt alle Schiffe, nur einsatzbereite oder nur nicht einsatzbereite. Konzeptschiffe stehen nur unter „Alle".
- **Auswahl „Alle Orte"**: zeigt nur die Schiffe und Loaner an einem Ort. Zur Wahl stehen die Orte, an denen welche stehen. Dein Browser merkt sich den Ort. Kommst du über einen Link von der [Sternenkarte](Sternenkarte), ist er schon gewählt. Die Zahl am Tab zählt weiter die Schiffe aller Orte.
- **Schalter „Herkunft unbekannt"**: zeigt nur Schiffe, deren [Herkunft](#herkunft) noch nicht gewählt ist.
- rechts die Zählung **„5 von 7 einsatzbereit"** — sie bezieht sich auf die aktuelle Suche und den gewählten Ort, nicht auf den Schalter. Konzeptschiffe zählen darin nicht mit.

Passt nichts, erscheint „Keine Treffer für diese Suche." statt einer leeren Tabelle; **„Filter zurücksetzen"** hebt Suche, Ort und Schalter auf. Darunter wählst du die **Seitengröße** 10 / 50 / 100 (Standard 50) und blätterst. Die **Sortierung** ist fest: Hersteller, Typ, Versicherung, Ort und Name.

Suche, Ort, Schalter und Seite bleiben beim Hinzufügen, Bearbeiten, Löschen und Import erhalten, ohne dass die Seite neu lädt.

## Weitere Aktionen (⋯)

Rechts neben **„Schiff hinzufügen"** öffnet das Drei-Punkte-Menü (**„Weitere Aktionen"**) zwei Einträge. Solange dein Hangar leer ist, sind beide ausgegraut („Keine Schiffe im Hangar.").

### Home-Location für alle setzen

Mit **„Home-Location für alle setzen"** buchst du den Ort **aller** deiner Schiffe in einem Schritt auf eine der festgelegten Home-Locations um; der Dialog nennt vorher, wie viele Schiffe betroffen sind. Sind keine Home-Locations konfiguriert, weist der Dialog darauf hin („Keine Home-Locations konfiguriert. Bitte an einen Admin wenden.").

### Hangar leeren …

**„Hangar leeren …"** entfernt alle deine eigenen Schiffe (nicht die fremder Mitglieder). Erfordert eine Bestätigung im Dialog („Ja, alle löschen") und lässt sich nicht rückgängig machen.

## Loaner in „Meine Schiffe"

Deine Loaner stehen in „Meine Schiffe" zwischen deinen Schiffen, jeder als eigene Zeile direkt hinter deinen eigenen Schiffen desselben Typs:

- Der Typ ist der Titel; statt der Herkunft trägt die Zeile den Chip **„Loaner"**. Darunter steht, wofür du ihn hast, etwa „Loaner für Hull D, Hull E"; ab drei Typen „Loaner für Hull D, Hull E +1", die ganze Liste steht dann im Tooltip.
- Versicherung „–"; Standort, Status und Einheit wie bei einem Schiff.
- Rechts **„Einheit ändern"**, **„Bearbeiten"** und **„Ausblenden"**. Löschen gibt es nicht.
- Ein Schiff, das Loaner gewährt, nennt sie in seiner Zeile, etwa „→ Loaner: Idris-P · MPUV Cargo".

**Loaner bearbeiten.** Der Stift öffnet den Dialog **„Loaner bearbeiten"**. Typ und „Loaner für" stehen fest; ändern kannst du **Ort** und **Fitted**. Einen Namen, eine Versicherung oder eine Herkunft hat ein Loaner nicht. Unten stehen **„Ausblenden"** (bei einem ausgeblendeten Loaner **„Einblenden"**) und **„Speichern"**.

**Einheit.** „Einheit ändern" funktioniert wie bei einem Schiff, einzeln und über die Auswahl; der Dialog nennt dabei, wie viele der markierten Einträge Loaner sind. Ein Loaner behält seine Einheit, auch wenn das gewährende Schiff die Einheit wechselt.

**Zählen und Filtern.** Ein Loaner zählt wie ein Schiff: in der Zahl am Tab, in „n von m einsatzbereit" (bereit, wenn er fitted ist) und in den Schaltern „Bereit" und „Nicht bereit". Der Schalter **„Alle · Schiffe · Loaner"** in der Werkzeugleiste zeigt alles, nur deine Schiffe oder nur deine Loaner, mit der Anzahl an „Schiffe" und „Loaner"; die Zahl am Tab und „n von m einsatzbereit" folgen ihm nicht. Die Suche findet einen Loaner über seinen Typ und Hersteller. Der Schalter „Herkunft unbekannt" und der Hinweis auf Schiffe ohne Herkunft lassen Loaner aus.

**Aktionen für viele Schiffe.** Auch Loaner lassen sich markieren. „Als gepledged markieren" und „Als ingame gekauft markieren" überspringen sie und zählen sie als übersprungen. „Home-Location für alle setzen" setzt auch ihren Ort; setzt ein Offizier die „Fitted"-Markierungen zurück, gilt das auch für Loaner. Nach einem [Patchwechsel](Patchwechsel) ziehen sie mit deinen Schiffen an die neue Home Location um. Ein Wipe löscht Loaner nicht selbst; entfernt er aber das ingame gekaufte Schiff, das einen Loaner gewährt, endet der Loaner mit ihm, außer ein anderes deiner Schiffe gewährt ihn weiter. „Hangar leeren …" löscht deine Schiffe, und die Loaner verschwinden mit ihnen.

### Loaner ausblenden

Brauchst du einen Loaner nicht, blendest du ihn aus: über **„Ausblenden"** in seiner Zeile, im Dialog oder für mehrere markierte Loaner über **„Ausblenden"** in der Leiste unter der Liste. Ein ausgeblendeter Loaner

- verschwindet aus der Liste und zählt **nirgends** mehr: nicht in der Zahl am Tab, nicht in „n von m einsatzbereit", nicht in der Kachel „Hangar-Bereitschaft" und nicht im Tab „Org-Einheit";
- wird **keinem Einsatz** mehr angeboten. War er einer Einsatz-Einheit zugeteilt, fällt er dort heraus; die Einheit behält Typ und Namen, und bei einem geplanten oder laufenden Einsatz bekommt die Einsatzleitung eine Meldung. Blendest du ihn wieder ein, wird er nicht von selbst wieder zugeteilt;
- bleibt dein Loaner: Ort, Fitted und Einheit bleiben, und die Ausblendung gilt für diesen Loaner-Typ, auch wenn der Loaner verschwindet und später zurückkommt oder du den Hangar leerst.

Der Schalter **„Ausgeblendete Loaner zeigen"** in der Werkzeugleiste trägt die Zahl deiner ausgeblendeten Loaner. Eingeschaltet listet er sie abgeblendet mit dem Chip **„Ausgeblendet"** und der Aktion **„Einblenden"**. In der Leiste unter der Liste stehen dazu „Ausblenden" und „Einblenden"; jeder Knopf ist nur aktiv, wenn die Auswahl einen Loaner enthält, für den er etwas tut.

## Schiffs-Import

Der Knopf **„Schiffsliste importieren"** oben im Seitenkopf öffnet einen Dialog. Mit **„Datei wählen"** wählst du eine JSON- oder CSV-Exportdatei, und der Import startet sofort; das Format wird **automatisch erkannt** (keine Auswahl nötig). Unterstützt werden:

- **CCU Game Fleetview**
- **HangarXPLOR** (Shiplist)
- **Fleetyards**
- **StarJump FleetViewer** („Hangar Link")
- **Star Citizen: Hangar Extension** – das Flotten-JSON (`my-fleet-….json`) und das Hangar-CSV (`my-hangar-….csv`)

Die Exportdatei darf **höchstens 8 MB** groß sein. Größere Dateien lehnt der Hangar sofort mit
einem Hinweis ab, noch bevor sie hochgeladen werden.

Der Kasten **„Exporteinstellungen"** im Dialog nennt, worauf du beim Export achten musst:

- **CCU Game:** „Apply: Saved CCU Chains" ausschalten, sonst stehen geplante Upgrades als Schiffe in der Datei.
- **Fleetyards:** im Hangar-Filter „Loaner: Ausblenden" lassen.
- CCU Game führt [Loaner](#loaner) wie eigene Schiffe auf. Das Basetool erkennt sie und fragt nach (siehe [Mögliche Loaner](#mögliche-loaner)); deine Loaner vergibt es selbst.

**Schon mit CCU Game importiert? Dann importiere einmal neu.** Ein früherer Import hat deine Loaner vielleicht als eigene Schiffe angelegt. Exportiere deine Fleetview-Datei in CCU Game neu, mit ausgeschaltetem „Apply: Saved CCU Chains", und importiere sie hier noch einmal. Das Ergebnis nennt dir solche Schiffe zum Löschen (siehe [Vermutlich frühere Loaner](#vermutlich-frühere-loaner)); was schon in deinem Hangar steht, legt der Import nicht doppelt an.

Schiffe werden über ihren Namen zugeordnet (mehrere tolerante Stufen, von exakt bis abgekürzt); für StarJump FleetViewer, Fleetyards und das Hangar-Extension-JSON dient zusätzlich ein Slug als Fallback. Beginnt ein Name im Katalog mit dem Hersteller („Esperia Talon", „RSI Zeus Mk II ES"), passt auch der Name ohne Hersteller („Talon"). Steht ein Schiff zweimal im Katalog, einmal mit und einmal ohne Hersteller, zählt es als ein Schiff; der Import nimmt den Eintrag, den dein Hangar schon nutzt. Mehrdeutige Treffer werden nicht geraten: Du wählst sie im Import-Ergebnis selbst (siehe unten). Bestehende Schiffe gehen nie verloren: jeder Eintrag der Datei wird zuerst einem vorhandenen Schiff desselben Typs zugeordnet (nie einem, das du als „Ingame gekauft" markiert hast), und nur was übrig bleibt, wird **neu angelegt**. Importierte Schiffe sind fest als gepledged (siehe [Herkunft](#herkunft)). Ein zweiter Import derselben Datei legt also nichts doppelt an. Einem Loaner ordnet der Import nie einen Eintrag zu. [Konzeptschiffe](#konzeptschiffe) legt jedes Format an wie andere Schiffe, gepledged und nicht fitted. Die Versicherung kommt aus dem Export (z. B. `LTI` oder „6 Monate"), sonst neutral „Keine".

### Star Citizen: Hangar Extension

Die Browser-Erweiterung exportiert deinen RSI-Hangar als JSON und als CSV. Importiere am besten **zuerst das JSON, dann das CSV** – beide Dateien ergänzen dieselben Schiffe:

- Übernommen werden **nur Schiffe** (im CSV die Zeilen „Ship" und „Included Ship"). Skins, Ausrüstung, Komponenten, Hangar-Deko, Credits und Gutscheine bleiben außen vor.
- Aus dem **JSON** kommt die Versicherung. Den Entwicklungsstand, den die Datei nennt, übernimmt das Basetool nicht: Ob ein Schiff für Spieler flugbereit ist, hängt allein an seinem Typ und steht als Chip „Konzeptschiff" oder „Nicht im Spiel" beim Schiff (siehe [Konzeptschiffe](#konzeptschiffe)).
- Aus dem **CSV** kommen die **Pledge-Daten**: Pledge-ID, Kaufdatum, Preis des Pledges, ob er **schmelzbar** und ob er **verschenkbar** ist. Sie stehen klein unter dem Schiffsnamen, z. B. „Pledge #113735507 · 14.10.2026 · 275,00 USD · schmelzbar · verschenkbar". Enthält ein Pledge mehrere Schiffe, tragen alle denselben Preis – es ist der Preis des ganzen Pakets.
- Die Pledge-Daten siehst **nur du**. Andere Mitglieder, auch Offiziere und die Einsatzplanung, sehen sie nicht.
- Beim CSV ordnet der Import ein Schiff zuerst über die **Pledge-ID** zu, sonst einem Schiff desselben Typs ohne Pledge-ID (bevorzugt mit derselben Versicherung). Name, Ort, Fitted-Status und Einheit deiner Schiffe bleiben dabei unverändert.
- Hast du einen Pledge geschmolzen oder verschenkt, bleibt sein Schiff im Hangar, bis du es selbst löschst.

Die neuen Schiffe kommen in deine Einheit, wenn du nur einer angehörst. Gehörst du mehreren an, landen sie in der Einheit, die im Menü gerade aktiv ist; ist dort „Alle Staffeln" gewählt, bekommen sie zunächst keine Einheit. Du ordnest sie danach mit **„Einheit ändern"** zu – auch mehrere auf einmal über die Auswahl.

Nach dem Import zeigt das Fenster **„Import-Ergebnis"** die Zahlen **Importiert**, **Aktualisiert** (vorhandene Schiffe mit neuen Pledge-Daten oder jetzt fest als gepledged), **Nicht erkannt oder nicht im Spiel**, **Nicht eindeutig** und **Bereits im Hangar**, dazu die Liste „Nicht erkannte oder nicht spielbare Schiffe". Hat der Import dir neue Loaner gebracht, etwa mit einem Konzeptschiff, nennt sie die Zeile **„Neue Loaner durch diesen Import: …"**.

Ein Schiff, dessen Typ du auch im Dialog „Schiff hinzufügen" nicht wählen könntest – etwa weil er nicht in den Spieldateien steht und kein Konzeptschiff ist oder weil er im Katalog ausgeblendet ist –, legt der Import nicht neu an; solche Schiffe stehen in dieser Liste. Hast du ein solches Schiff schon im Hangar, aktualisiert der Import es weiter.

Passt ein Name auf mehrere Schiffe (zum Beispiel „F7C-M Super Hornet" auf Mk I und Mk II), steht er unter **„Nicht eindeutige Schiffe"** mit der Zahl seiner Einträge und einer Auswahl. Wähle das richtige Schiff und klicke **„Auswahl importieren"**: Der Import läuft mit derselben Datei noch einmal, legt alle Einträge dieses Namens als das gewählte Schiff an und zeigt das neue Ergebnis. Was du auf „Nicht importieren" lässt, bleibt offen; schon importierte Schiffe werden dabei nicht doppelt angelegt.

### Mögliche Loaner

CCU Game schreibt deine Loaner wie eigene Schiffe in die Fleetview-Datei, ohne sie zu kennzeichnen. Nennt die Loaner-Matrix einen Typ als Loaner eines Schiffs aus der Datei, legt der Import **einen** Eintrag dieses Typs deshalb zunächst nicht an, bevorzugt einen ohne eigenen Namen; die übrigen Einträge des Typs importiert er wie gewohnt. Das Ergebnis zeigt dann die Zahl **„Mögliche Loaner (nicht importiert)"** und den Abschnitt **„Mögliche Loaner"**: je Typ mit „Laut Matrix Loaner für …" und der Wahl **„Als Loaner überspringen"** (vorgewählt) oder **„Als eigenes Schiff importieren"**.

Gehört dir ein solches Schiff wirklich, wählst du „Als eigenes Schiff importieren" und klickst **„Auswahl importieren"**; der Import läuft dann mit derselben Datei noch einmal und legt es an. Übersprungen entsteht nichts, denn deine Loaner vergibt das Basetool selbst. Deine Wahl merkt es sich nicht, es fragt bei jedem Import neu. Die übrigen Formate führen keine Loaner, Fleetyards nur, wenn du sie dort einblendest.

### Vermutlich frühere Loaner

Hat ein früherer Import einen Loaner als eigenes Schiff angelegt, steht dieses Schiff noch in deinem Hangar. Das Ergebnis listet solche Schiffe im Abschnitt **„Im Hangar, vermutlich frühere Loaner"**: Schiffe, die ein Import ohne Pledge-Nummer angelegt hat, die kein Eintrag dieser Datei getroffen hat und deren Typ laut Loaner-Matrix ein Loaner deiner Schiffe ist. Jede Kachel zeigt Name, Typ, Ort und Einheit und den Knopf **„Löschen"** mit der üblichen Sicherheitsabfrage. Gelöscht wird nur, was du löschst; deine Loaner bleiben. Hast du früher mit CCU Game importiert, findet das Ergebnis solche Schiffe nach einem neuen Import (siehe [Schiffs-Import](#schiffs-import)).

Bekommst du einen Loaner auf anderem Weg und hast du von seinem Typ solche Schiffe, sagt dir die Benachrichtigung **„Vermutlich frühere Loaner in deinem Hangar"** Bescheid. Das geschieht, wenn du oder die Administration ein Konzeptschiff anlegt oder den Typ eines Schiffs auf eines ändert, wenn eine verbundene Anwendung deine Schiffe ändert, wenn der Schiffskatalog ändert, was als Konzeptschiff gilt oder welche Loaner gewährt werden, und wenn Schiffstypen oder Konten zusammengeführt werden. Prüfe sie dann in „Meine Schiffe" und lösche sie, wenn sie dir nicht gehören.

### Verbundene Anwendungen

Hast du eine [verbundene Anwendung](Verbundene-Anwendungen) mit der Berechtigung „Schiffe und Loaner im Hangar ändern", gleicht sie deine Schiffe ab und kann Ort, Fitted und Einheit deiner Loaner setzen und sie aus- oder einblenden. Beim ersten Abgleich ordnet sie ihre Schiffe zuerst deinen vorhandenen zu – auch denen aus einem Fleetview-Import – und legt erst danach an, was fehlt. So entstehen keine doppelten Schiffe. Kaufdaten (Preis, Paket, Warbond) übermittelt sie nie. Die [Herkunft](#herkunft) deiner Schiffe kann sie lesen und setzen; Pledge-ID, Kaufdatum und Preis gibt das Basetool nicht heraus.

## Tab „Org-Einheit"

Fasst die Schiffe nach **Schiffstyp** zusammen: eine Zeile je Schiffstyp mit Typ und Hersteller, der **Anzahl** und einem Balken **„7 von 9"** (einsatzbereit von gesamt). Eine Legende in der Werkzeugleiste erklärt die Farben („Einsatzbereit · Nicht bereit"). **Offiziere** klappen über den Pfeil vor dem Schiffstyp die Besitzer auf — eingerückte Zeilen mit **Besitzer**, Status-Punkt und **Standort**; Mitglieder sehen nur Anzahl und Balken.

Ein [Loaner](#loaner) zählt als Schiff seines Typs: Ein eigener Arrow und ein Arrow-Loaner ergeben zwei Arrow, und unter dem Hersteller steht „davon 1 Loaner". Er zählt in der Einheit, in der der Loaner selbst steht, nicht in der seines gewährenden Schiffs. In den aufgeklappten Besitzerzeilen trägt er den Chip **„Loaner"**; welches Schiff ihn gewährt, steht dort nie. Ausgeblendete Loaner zählen hier nicht mit.

[Konzeptschiffe](#konzeptschiffe) stehen nicht in diesen Zeilen und zählen in keiner Anzahl und keinem Balken. Sie stehen unter der Tabelle im Kasten **„Nicht flugbereit"**: Die Zahl an der Überschrift nennt, wie viele Konzeptschiffe es sind, darunter steht „Konzeptschiffe: nicht flugbereit, nicht in den Summen, nicht zuteilbar." Jede Zeile zeigt einen Typ mit Chip, Hersteller, Anzahl und den Loanern, die er gewährt („gewährt …"), und statt des Balkens „zählt nicht zur Einsatzbereitschaft". Den Kasten sieht jeder, der den Tab sieht; **Offiziere** klappen auch hier die Besitzer auf, jeweils mit „kein Einsatzstatus". Gibt es keine Konzeptschiffe, fehlt der Kasten.

Hat ein Besitzer nach einem [Patchwechsel](Patchwechsel#neue-home-location) seine neue Home Location noch nicht gewählt, tragen seine Schiffe von vor dem Live-Gang das Kennzeichen **„Umzug ausstehend"**. Sie sind bis dahin gesperrt (siehe [Umzug ausstehend](Lager#umzug-ausstehend)), und das Zurücksetzen der Einsatzbereitschaft lässt sie aus.

Ohne aktiv gepinnte Org-Einheit spannt die Übersicht **alle für dich sichtbaren** Org-Einheiten:

- Als **Mitglied** siehst du die Schiffe aller deiner eigenen Staffeln und Spezialkommandos.
- Als **Bereichsleitung** zusätzlich die der untergeordneten Org-Einheiten deines Bereichs.
- Als **Organisationsleitung** jedes Schiff im System — auch die Schiffe von Mitgliedern, die keiner Org-Einheit angehören.

Wählst du im Menü unter **„Aktive Org-Einheit"** eine einzelne Org-Einheit, schränkt sich die Übersicht wieder auf genau diese ein.

Die Übersicht aktualisiert sich von selbst: Legt jemand ein Schiff in einer der angezeigten Org-Einheiten an, ändert oder löscht es oder verschiebt es in eine andere Einheit, erscheint das ohne Neuladen – auch wenn eine [verbundene Anwendung](Verbundene-Anwendungen) die Änderung geschrieben hat.

- **Suchfeld** über der Tabelle: filtert beim Tippen serverseitig über alle sichtbaren Org-Einheiten nach Schiffstyp oder Hersteller (kein stilles Abschneiden).
- **Seitengröße** 10 / 50 / 100 mit Blättern; Filter bleibt beim Blättern und Umstellen erhalten.

## Cross-Org-Einheit

Du siehst **nie** den Hangar einer fremden Org-Einheit. Als Eigentümer siehst und bearbeitest du deine eigenen Schiffe aber immer — auch nach einem Wechsel der Org-Einheit oder ganz ohne Mitgliedschaft.

## Protokoll

Jede Änderung am Hangar wird protokolliert: Schiff anlegen, bearbeiten, Einheit ändern, löschen, Hangar leeren, Import und Home-Location — egal ob über die Web-Oberfläche, die App oder eine verbundene Anwendung. Festgehalten werden der Schiffstyp, Anzahlen und *welche* Felder sich geändert haben – bei „Einheit ändern" die alte und die neue Einheit als Art und Kennung, nicht ihr Name –, **nie** der Schiffsname oder andere Freitexte. Löschst du ein Schiff, das einer Einsatz-Einheit zugeordnet war, vermerkt auch der Einsatz, dass die Einheit ihr Schiff verloren hat. Protokolliert werden auch das Bearbeiten, das Einheit-Ändern und das Aus- und Einblenden von Loanern und jedes Mal, wenn das Basetool deine Loaner anpasst – mit den Loaner-Typen, die hinzukamen oder wegfielen.

## Konflikte beim Speichern

Bearbeitet jemand dasselbe Schiff parallel, meldet das Speichern einen Konflikt („Konflikt: Jemand war schneller"). Lade über „Aktuelle Werte laden" den aktuellen Stand und speichere erneut.

## Benachrichtigungen

Wird eines deiner Schiffe oder einer deiner Loaner einem Einsatz zugeteilt, bekommst du eine Meldung; zieht jemand es wieder ab, verschwindet sie. Werden die „Ausgerüstet“-Markierungen deiner Schiffe zurückgesetzt oder ändert jemand anderes deinen Hangar, erfährst du das ebenfalls – auch wenn dabei die Einheit eines deiner Schiffe geändert oder ein Loaner bearbeitet, aus- oder eingeblendet wird; bei mehreren Schiffen oder Loanern auf einmal bekommst du eine einzige Sammelmeldung mit der Anzahl.

Ändert der Schiffskatalog Typen deiner Schiffe oder deine Loaner, bekommst du je Änderung eine Meldung (siehe [Wenn der Schiffskatalog einen Typ ändert](#wenn-der-schiffskatalog-einen-typ-ändert)). Bekommst du Loaner eines Typs, von dem ein früherer Import Schiffe ohne Pledge-Nummer angelegt hat, weist dich **„Vermutlich frühere Loaner in deinem Hangar"** darauf hin (siehe [Schiffs-Import](#schiffs-import)).

Alle Arten kannst du unter Profil → Benachrichtigungen abbestellen (siehe [Benachrichtigungen](Benachrichtigungen)).

## Wer darf was?

| Aktion | Mitglied | Offizier |
|---|:-:|:-:|
| Eigenen Hangar ansehen & pflegen | x | x |
| Schiffs-Import / Home-Location setzen / eigene Schiffe löschen | x | x |
| Einheit eines eigenen Schiffs ändern (auf eine eigene Einheit oder keine) | x | x |
| Einheit mehrerer eigener Schiffe auf einmal ändern (Auswahlleiste) | x | x |
| Eigene Loaner bearbeiten (Ort, Fitted, Einheit), aus- und einblenden | x | x |
| Tab „Org-Einheit" (Anzahl und Balken) ansehen | x | x |
| Besitzer je Schiffstyp aufklappen | | x |

Logistiker und Einsatz-Manager sind Mitglieder mit Zusatzrechten in anderen Bereichen; im Hangar haben sie keine über das Mitglied hinausgehenden Rechte. Maßgeblich ist immer der Code — die vollständige Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.

## Reiter „Schiffskatalog"

Der Reiter **„Schiffskatalog"** neben „Hangar" öffnet die Seite **„Schiffsdaten"** mit allen Schiffstypen und Herstellern. Neben dem Namen eines Schiffstyps steht sein Chip: **„Im Konzept"**, **„In Produktion"** oder **„Konzeptschiff"** für ein [Konzeptschiff](#konzeptschiffe), **„Nicht im Spiel"** für einen Typ, der nicht in den Spieldateien steht und kein Konzeptschiff ist; ein für Spieler flugbereiter Typ trägt keinen Chip.

Die Spalte **„Loaner"** zeigt, welche Loaner gerade gewährt werden, auch bei ausgeblendeten Schiffstypen:

- Ein Typ, der Loaner gewährt, zeigt **„Gewährt"** mit einem Chip je Loaner.
- Ein Typ, der Loaner eines anderen ist, zeigt **„Loaner für"** mit einem Chip je gewährendem Typ.
- Alle anderen zeigen „–".

Ändert sich, was welcher Typ gewährt, aktualisiert sich die Spalte ohne Neuladen. Konnten die Loaner gerade nicht geladen werden, bleibt die Spalte leer, und die Seite sagt das; „–" heißt also immer, dass der Typ wirklich nichts gewährt.

## Zusätzliche Schiffsdaten

Bei den Schiffstypen werden verfügbare Wiki-Werte für Inneninventar, Erzkapazität,
medizinische Stufe sowie Rumpf- und Schildstärke mit Quelle und Spielstand angezeigt.
Inneninventar und Frachtkapazität sind getrennte Angaben; Kapazitäten stehen in SCU.
Ein Katalogabgleich aktualisiert diese Angaben auch in einer geöffneten Hangaransicht.

Dazu zeigt der Hangar, wie viel **Wasserstoff** und **Quantum-Treibstoff** ein Schiff fasst. Die
Werte stammen aus den Spieldateien: Das Basetool zählt die Tanks zusammen, die das Schiff ab Werk
eingebaut hat, und gibt das Ergebnis in SCU an. Externe Tanks, etwa die Treibstoffbehälter der
Starfarer, zählen nicht mit, weil sie Treibstoff für andere Schiffe transportieren. Lässt sich ein
Tank eines Schiffs nicht eindeutig zuordnen, zeigt der Hangar für dieses Schiff keinen Wert statt
eines zu kleinen.

Daneben steht, welche **Frachtcontainer** die Cargo-Grids eines Schiffs aufnehmen, etwa
„Container: 1–32 SCU“ für Container von 1 bis 32 SCU oder „Container: 32 SCU“, wenn nur eine
Größe passt. Auch das kommt aus den Spieldateien: Das Basetool vergleicht die Maße jedes Containers
mit dem Innenraum und den erlaubten Größen der Grids, die das Schiff ab Werk hat; ein Container darf
dabei in jeder Lage liegen. Grids nur für Mining-Material zählen nicht. Hat ein Schiff keine
Frachtgrids oder lässt sich eines seiner Grids nicht auswerten, fehlt die Angabe.

Schiffstypen und Hersteller tragen auf jeder Seite ihren englischen Namen aus den Spieldateien,
auch auf deutschen Seiten. Die Schiffsbeschreibung steht ebenfalls auf Englisch. Fehlt die
englische Fassung, erscheint keine Beschreibung. In der Liste steht beim Schiff das Logo des
Herstellers (ohne hinterlegtes Logo sein Kürzel). Ist ein Schiffstyp nicht mehr im Spiel, bleibt
dein Schiff erhalten und trägt den Hinweis **„Nicht mehr im Spiel"**. Steht ein Schiffstyp gar nicht
in den Spieldateien und ist kein [Konzeptschiff](#konzeptschiffe), bleibt dein Schiff ebenfalls und
trägt den Hinweis **„Nicht im Spiel"**. Du kannst es weiter bearbeiten, solange du den Schiffstyp
nicht änderst; im Bearbeiten-Dialog steht der bisherige Typ dann als eigene Auswahl.

Doppelte Schiffstypen führt der Katalog zu einem zusammen: etwa einen UEX-Eintrag „Prowler" mit
„Esperia Prowler", einen zweiten Wiki-Eintrag „Idris-M" mit „Aegis Idris-M" oder einen alten
Eintrag „Aurora CL" mit „RSI Aurora Mk I CL", dessen deutscher Name „RSI Aurora CL" lautet. Deine
Hangar-Schiffe, Einsatz-Einheiten und Vorlagen zeigen danach auf den verbleibenden Schiffstyp, alte
Verweise funktionieren weiter, und eine geöffnete Hangaransicht aktualisiert sich ohne Neuladen.
Früher angelegte NPC-Schiffstypen, auf die nichts verweist (etwa „Drake Clipper" einer KI-Crew),
stehen nicht mehr in den Listen und geben ihren Namen für das echte Schiff frei.

Schreibt UEX einen Hersteller anders als die Spieldateien (etwa „Musashi Industrial and Starflight
Concern" neben MISC), führt der UEX-Abgleich beide zusammen; die Schiffstypen hängen dann am
Hersteller aus den Spieldateien. Nennt der Schiffsname eine andere Marke als die Spieldateien, gilt
der Name: Die Esperia Stinger gehört zu Esperia, die Vanduul Scythe zu Vanduul.
