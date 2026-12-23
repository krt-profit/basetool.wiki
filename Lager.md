# Lager

Menü → *Logistik* → **Lager** — die Lagerverwaltung deiner Org-Einheit: du siehst die Bestände deiner Staffel oder deines Spezialkommandos (SK). Wer keiner Org-Einheit angehört, führt rein **persönliche** Einträge, die nur er selbst sieht.

> **Durchsuchbare Auswahlfelder:** Material- und Ortsauswahlen sind Suchfelder — beim Tippen wird der Katalog direkt auf dem Server durchsucht (wie bei der Nutzer- und Item-Suche). Angezeigt werden die ersten 50 Treffer (bei Orten 200); einfach weitertippen, um die Liste einzugrenzen. So bleibt jeder Eintrag auffindbar, egal wie groß der Katalog ist.

Welche Org-Einheit gerade gilt, steht im App-Titel (Kopfzeile und Browser-Tab); umgeschaltet wird sie im Menü unter **„Aktive Org-Einheit"**. Mit **„Alle meine Org-Einheiten"** fasst die Übersicht die Bestände der Org-Einheiten zusammen, auf deren Lager du Zugriff hast. Dazu können Staffeln, Spezialkommandos, Bereiche und die Organisationsleitung gehören. Wählst du eine einzelne Org-Einheit aus, siehst du deren Bestände.

## Zwei Reiter und eine Umschaltung

Die Seite **Lager** hat zwei Reiter: **„Lager"** und [**„Mindestbestände"**](#mindestbestände). Im Reiter „Lager" schaltest du oben mit einem Umschalter zwischen drei Sichten um. „Mein Lager" und „Einheitslager" sind keine eigenen Seiten mehr; alte Lesezeichen (`/inventory/my`, `/inventory/all`) führen auf den Reiter mit der passenden Auswahl, und ein Filter in der Adresse bleibt erhalten. Auch der [Schnellzugriff](Schnellzugriff) öffnet sie so.

| Sicht | Auswahl im Umschalter | Was sie zeigt |
|---|---|---|
| **Aggregiertes Staffellager** | Übersicht (Standard) | Pro Material eine Zeile mit durchschnittlicher und maximaler Qualität sowie Gesamtmenge, gebündelt über alle Lager-Standorte der Org-Einheit. Die Spalte **„Max. Qualität"** zeigt die höchste für das Material vorhandene Qualität. |
| **Mein Lager** | „Mein Lager" | Nur Materialien, die *du* besitzt — filterbar nach Material, Standort, Mindest-Qualität, verknüpftem Auftrag/Einsatz sowie nach **Alle · Persönlich · Gemeinsam** (siehe unten). |
| **Einheitslager** | „Einheitslager" | Der gemeinsame (nicht persönliche) Bestand der Einheiten, in denen du Mitglied bist — bist du Logistiker einer übergeordneten Einheit, auch der Einheiten darunter: wer hat was, an welchem Ort, in welcher Menge und Qualität. Persönliche Einträge anderer Mitglieder und den Bestand fremder Einheiten siehst du hier nicht. Dieselben Filter wie „Mein Lager", ohne „Alle · Persönlich · Gemeinsam". |

**So sind „Mein Lager" und „Einheitslager" aufgebaut:** Oben führt **„← Lagerverwaltung"** zur Übersicht zurück, rechts steht die Hauptaktion **„Einbuchen"** (im Einheitslager nur für Logistiker). Mit dem Umschalter **Material · Items** in der Werkzeugleiste wählst du die Ansicht. Dort stehen auch die [Filter](#filter) und in „Mein Lager" die Schaltfläche **„Alle markieren"**. Der Baum mit Stapeln und Einträgen bleibt wie gewohnt.

## Materialien & Items: zwei Ansichten

Das Lager führt zwei Bestandsarten: **Materialien** (mit Qualität, Mengen in SCU oder Stück) und **Items** — Gegenstände wie Waffen, Rüstung, Schiffskomponenten oder Loot, egal ob hergestellt, gekauft oder gefunden (welche genau, steht unter [Welche Items das Lager kennt](#welche-items-das-lager-kennt)). In allen drei Sichten findest du den Umschalter **„Material / Items"** in der Werkzeugleiste. Die Items-Ansicht zeigt den Bestand als Baum *Item → Stapel → Einträge*, analog zur Material-Ansicht (auf- und zugeklappte Gruppen merkt sich jede Ansicht getrennt). Eine Gruppe oder einen Stapel klappst du per Klick auf die Zeile oder auf den Pfeil vor dem Namen auf und zu; mit der Tastatur erreichst du den Pfeil per Tab und klappst mit Enter oder der Leertaste.

Für Items gilt:

- **Keine Qualität** — Items haben keine Qualitätsdimension; gezählt wird immer in **ganzen Stück**.
- **Typ, Größe und Grad auf einen Blick** — Eine Schiffskomponente zeigt neben ihrem Namen ihren **Typ** (z. B. „Schild", „Kühler", „Quantenantrieb") statt der allgemeinen Kategorie „Schiffskomponente" und daneben **Größe und Grad**, z. B. `FR-66 [SCHILD] [S1 · A]`. So unterscheidest du ein S1-Schild Grad A von einem S2-Schild Grad C, ohne etwas aufzuklappen. Das gilt in „Mein Lager", im Einheitslager und in der Item-Übersicht der Lagerverwaltung. Lackierungen, Flair und andere Gegenstände, die keine Komponente sind, zeigen weiter nur ihre Kategorie. Fehlt die Größe oder der Grad, steht nur der bekannte Wert da. Auf dem Smartphone rutschen die Kennzeichen unter den Namen.
- **Klasse als farbiger Chip** — Hinter Größe und Grad steht die **Klasse** der Komponente: **Militär**, **Zivil**, **Industrie**, **Stealth** oder **Wettkampf**, z. B. `FR-66 [SCHILD] [S1 · A] [MILITÄR]`. Jede Klasse hat ihre eigene Farbe, der Name steht aber immer dabei — du musst die Farben nicht auswendig kennen. Die Klasse stammt aus den Spieldateien (P4K-Katalog), fehlt sie dort, aus dem Star-Citizen-Wiki; kennt keine der beiden Quellen die Klasse einer Komponente oder nennt eine neue, die das Basetool noch nicht kennt, fehlt der Chip einfach.
- **Einbuchen** über dieselbe Seite („Lagereintrag einbuchen"): oben zwischen **Material** und **Item** umschalten. Die Item-Auswahl ist ein Suchfeld über alle Items, die das Lager kennt; du suchst nach dem Namen, eine Schiffskomponente zeigt in der Liste zusätzlich Größe, Grad und Klasse, z. B. „FR-66 · S1 · A · Militär", damit du gleichnamige Varianten auseinanderhältst. Gleichartige Item-Bestände (gleiches Item, Ort, Besitzer) werden beim Buchen automatisch zusammengeführt — wie Stück-Materialien, ohne Merge-Option.
- **Zuordnungen nur zu Item-Aufträgen**: Ein Item-Eintrag lässt sich ausschließlich [Warenaufträgen](Warenauftraege) vom Typ *Item* zuordnen, die genau dieses Item bestellen — nie Einsätzen. Der Auftrags-Picker zeigt entsprechend nur passende Aufträge. **Auch hier steht an jedem Auftrag, wie viele Stück er noch braucht** — gezählt wird, was noch nicht übergeben wurde und wofür dem Auftrag auch noch nichts zugeordnet ist. Übergibst du bereits zugeordnete Stücke, ändert sich die Zahl deshalb nicht: Die Stücke wechseln nur von „zugeordnet“ zu „übergeben“. Eine Qualitätsangabe gibt es hier nicht, weil Item-Bestände keine Qualität tragen.
- **Ausbuchen & Umbuchen** funktionieren wie bei Material (Verbrauch/Verkauf bzw. Ort/Nutzer/persönlich, inklusive „Herkunft der Menge" für Auftrags-Marken) — immer in ganzen Stück.
- **Für Börse freigeben**: Wie Materialzeilen tragen Item-Bestandszeilen in „Mein Lager" den Haken **„Für Börse freigeben"** — er stellt den Eintrag als **bestandsgedecktes Item-Angebot** auf die [Materialbörse](Materialboerse) (Stückzahl an den Bestand gekoppelt, ohne Qualität, ohne Standort). Details unter [Items anbieten](Materialboerse#items-anbieten).
- **Aus der Herstellung**: Beim Buchen einer [Herstellung](Warenauftraege#herstellung-erfassen-nur-item-auftrag) landen die produzierten Items direkt als Bestand im Lager (mit wählbarem Ort und Eigentümer) und sind standardmäßig dem Auftrag zugeordnet.
- **Item-Detail**: Detailansicht pro Item — wer hat wie viele, an welchem Ort. Wie die Material-Detailseite blättert sie serverseitig durch alle Bestandszeilen (Seitengröße 50 / 100 / 200), sodass auch ein Item mit sehr vielen Einträgen vollständig erreichbar bleibt.

Der Item-Filter der Items-Ansicht listet nur Items, die aktuell Bestand in deinem Sichtbereich haben — nicht den ganzen Katalog.

### Welche Items das Lager kennt

Einbuchen kannst du jedes Item, für das es einen **Bauplan** gibt — also alles, was ein [Warenauftrag](Warenauftraege) herstellen kann. Dazu kommen diese Items, auch ohne Bauplan, egal ob gekauft, gelootet oder geschenkt:

- **FPS-Waffen** inklusive schwerer Waffen wie Railguns und Raketenwerfer, Messer und Multi-Tools
- **Waffenaufsätze** wie Visiere, Schalldämpfer, Lampen und Laser
- **Rüstung** — Helme, Torso, Arme, Beine, Rucksäcke und Undersuits — sowie **Jetpacks**
- **Schiffskomponenten und Schiffswaffen**: Schilde, Kühler, Power Plants, Quantum- und Sprungantriebe, Radar, Kanonen, Raketenkapseln, Raketen- und Bombenschächte, Raketen, Torpedos, Bomben, Mining-Laser, Traktorstrahlen und Salvage-Köpfe
- **Geschütztürme, die ein Shop verkauft oder ein Schiff abnehmbar trägt**, etwa die Gimbal-Halterungen VariPuck S1 bis S6 — sobald ein Shop im Spiel den Turm anbietet oder ein im Basetool angebotener Schiffstyp ihn ab Werk auf einem editierbaren Port trägt, kannst du ihn einbuchen
- **Mining- und Salvage-Module** sowie **Mining-Gadgets**
- **Lagerbehälter** wie die Stor\*All-Boxen
- **Comp-Boards und Zugangskarten** wie die Comp-Boards DCHS-01 bis DCHS-07, Server Blades, Passcode Disks, Keycards und Datenlaufwerke
- **Loot und Sammelobjekte** wie Artefakte, Orden, Barren oder Kreaturenteile

Nicht dabei sind **Kleinkram** wie Magazine und Munition, Medizin-Pens, Hacking-Werkzeuge, Granaten und Leuchtfackeln, Essen und Trinken, außerdem **Kleidung**, **Lackierungen**, **Deko** und fest verbaute Schiffsteile, darunter alle **Geschütztürme**, die weder ein Shop verkauft noch ein Schiff auf einem editierbaren Port trägt (etwa die PPB-116 „Pepperbox" oder die fest verbauten Kamera-Türme der Idris). Stellt ein Bauplan so ein Item her, lässt es sich trotzdem einbuchen — etwa ein hergestelltes Magazin. Für [Warenaufträge](Warenauftraege) gilt weiterhin: bestellt werden können nur Items mit Bauplan.

> **Abgrenzung zum [Persönlichen Inventar](Persoenliches-Inventar):** Lager-Items sind katalog-gebundener Bestand deiner Org-Einheit (mit Zuordnungen und Buchungsflüssen); das Persönliche Inventar bleibt deine private Freitext-Liste. Ein als „persönlich" markierter Lager-Item-Eintrag ist trotzdem ein Lager-Eintrag.

### Stapel, Einträge & Zusammenführung

In den Sichten „Mein Lager" und „Einheitslager" werden Einträge, die in Material, Ort, Qualität und Besitzer übereinstimmen, für die **Anzeige** zu einem **Stapel** zusammengeklappt: Der Stapel zeigt Gesamtmenge, mittlere und maximale Qualität sowie die Anzahl der Einträge. Klappst du einen Stapel auf, werden seine Einzeleinträge nachgeladen (älteste zuerst, seitenweise). Alle Aktionen wirken immer auf einen **einzelnen Eintrag**, nie auf den ganzen Stapel.

**Zusammenführen (Merge):** Beim Einbuchen und Umbuchen führt das Lager Einträge zusammen, die in Material, Qualität, Ort, Besitzer, Org-Einheit, „persönlich" und „gestohlen" übereinstimmen — ihre Mengen werden summiert, ihre Notizen vereint, und ihre **Auftrags- und Einsatz-Zuordnungen** werden übernommen und je Auftrag bzw. Einsatz addiert. Die Zuordnungen müssen dafür also nicht gleich sein. Für **Stück (PIECE)** geschieht das automatisch; für **SCU** nur, wenn du im jeweiligen Dialog die Option **„Mit vorhandenem Bestand zusammenführen"** anhakst. Beim **Einbuchen** erscheint diese Option nur, wenn es so einen Eintrag schon gibt — sonst gäbe es nichts zusammenzuführen. Ein Eintrag, der auf der [Materialbörse](Materialboerse) angeboten wird, wird nie zusammengeführt — sein Angebot soll unverändert bleiben. Solange nach einem Patchwechsel der [Umzug](#umzug-ausstehend) eines Mitglieds aussteht, werden neue Buchungen nicht mit seinen Einträgen von vor der Live-Zeit zusammengeführt: Es entsteht ein eigener Eintrag, im selben Stapel.

### Markierung „gestohlen"

Gestohlene Ware lässt sich an normalen Terminals nicht verkaufen, deshalb kann jeder Lager-Eintrag die
Markierung **„gestohlen"** tragen. Sie gehört zur Identität des Bestands: Gestohlene und reguläre Ware
desselben Materials, Orts und derselben Qualität bilden **zwei getrennte Stapel** und werden nie
zusammengeführt. Jede Umbuchung, Aufteilung und Übergabe behält die Markierung.

- **Anzeige** — ein roter Chip „Gestohlen" steht an Stapeln und Einträgen in beiden Lager-Sichten, in
  den Zuordnungs-Auswahlen, an den zugeordneten Beständen von Aufträgen und Einsätzen und auf der
  [Materialbörse](Materialboerse). Zuordnen und Anbieten sind erlaubt — die Ware ist nur sichtbar
  gekennzeichnet.
- **Filter** — beide Lager-Sichten bieten unter **„Filter"** die Auswahl „Gestohlen:" mit „Alle · Ohne gestohlene · Nur gestohlene".
- **Summen** — Übersicht, Herstellbarkeit und Auftragsdeckung zählen gestohlene Ware wie jede andere.
- **Markieren** — beim Einbuchen über den Haken „Gestohlen", nachträglich über die Zeilen-Aktion für
  einen ganzen Eintrag oder einen Teil davon (der Teil wird als eigener Eintrag abgespalten), und in
  „Mein Lager" für mehrere markierte eigene Einträge auf einmal. Markieren und Aufheben darf, wer den
  Eintrag bearbeiten darf: als Mitglied die eigenen Einträge, als Logistiker auch die anderer
  Mitglieder der Einheit. Dasselbe gilt für die Auftrags- und Einsatz-Zuordnung.

### Geschätzter Verkaufswert

In „Mein Lager" zeigt die Material-Ansicht nebenbei, was deine Materialien ungefähr einbringen würden:

- **Pro Material** steht unter der Menge eine kleine, gedämpfte Zeile wie „≈ 324.675 aUEC": die Menge
  mal dem aktuellen Verkaufspreis an den Terminals. Welcher Preis das ist, wählst du im
  [Profil](Erste-Schritte#dein-profil) unter **„Verkaufswert im Lager"**:
  - **Durchschnittspreis** (Standard) — der Durchschnitt über alle Terminals, die das Material
    ankaufen, wie „Ø Verkauf" auf der [Material-Detailseite](#material-detail),
  - **Bestpreis** — der höchste Preis, wie „Bester Verkauf" in der Materialübersicht,
  - **Minimalpreis** — der niedrigste Preis.

  Es zählen dieselben Terminals wie in der Materialübersicht und auf der Material-Detailseite. Fährst
  du mit der Maus über den Wert, siehst du den Preis pro SCU, das Terminal oder die Zahl der Terminals
  und den Hinweis, dass du die Preisart im Profil umstellen kannst. Stapel und Einträge zeigen keinen
  Wert.
- **Unten im Baum** fasst die Zeile **„Geschätzter Verkaufswert"** alle angezeigten Materialien zusammen.
  Sie folgt deinen Filtern (dann steht „(gefiltert)" dabei) und rechnet nach jeder Buchung von selbst
  neu. Das „?" daneben erklärt die Rechnung mit deiner Preisart.
- **Nur einen Teil bewerten:** Markierst du Einträge – einzeln, ein ganzes Material über das Kästchen
  in seiner Zeile oder alles mit **„Alle markieren"** –, rechnet die Summenzeile nur mit dieser
  Auswahl und heißt dann **„Geschätzter Verkaufswert (Auswahl)"**. Hebst du die Auswahl auf, steht
  dort wieder der Wert aller angezeigten Materialien.
- **Nicht bewertet** werden gestohlene Bestände (normale Terminals kaufen sie nicht), Materialien in
  **Stück** (die Terminalpreise gelten pro SCU) und Materialien, die gerade kein Terminal ankauft. Die
  Summenzeile sagt dir, wenn etwas davon fehlt.
- Der Wert ist eine **Schätzung**: Die Preise stammen von UEX, die Qualität ändert den Terminalpreis
  nicht, und ein Terminal nimmt nicht beliebig viel auf einmal ab.

## Filter

Gefiltert wird in der Werkzeugleiste über dem Baum, ohne Neuladen und ohne „Filtern"-Knopf:

- Der Knopf **„Filter"** öffnet ein kleines Fenster mit **Material** (in der Items-Ansicht **Item**), **Standort**, **Qualität ≥**, **Auftrag**, **Einsatz** und **„Gestohlen:"**; die Items-Ansicht hat statt Qualität und Einsatz zusätzlich **Kategorie**, **Komponententyp**, **Größe**, **Grad** und **Klasse**. Es schließt mit Escape oder einem Klick daneben und ist beim Öffnen der Seite immer zu. Auf dem Smartphone öffnet es sich als Blatt vom unteren Rand.
- Solange Filter aktiv sind, zeigt der Knopf **„Filter"** ihre Anzahl, und jeder aktive Filter steht als **Chip** unter der Werkzeugleiste. Ein Klick auf das ✕ eines Chips entfernt diesen Filter, **„Alle zurücksetzen"** entfernt alle — eine gefilterte Liste ist also nie unerklärt kürzer als erwartet.

### „Mein Lager": Alle · Persönlich · Gemeinsam

In „Mein Lager" steht direkt in der Werkzeugleiste der Umschalter **„Alle · Persönlich · Gemeinsam"**: **„Persönlich"** zeigt nur deine privaten Bestände (deine geteilten Beiträge ans Staffellager werden ausgeblendet), **„Gemeinsam"** umgekehrt nur deine geteilten Bestände (deine privaten werden ausgeblendet), **„Alle"** zeigt wie bisher beides. Die Auswahl ist über die URL steuerbar und damit teilbar, lässt sich mit den anderen Filtern kombinieren, und die Material-Summen passen sich immer an genau die sichtbaren Stapel an. Sie schränkt nur ein (sie weitet die Sichtbarkeit nie), zählt nicht in die Zahl am „Filter"-Knopf, weil sie ja sichtbar ist, und existiert nur in „Mein Lager", nicht in der staffelweiten Sicht.

### Filter „Standort"

Beide Lager-Seiten — „Mein Lager" und das Einheitslager — lassen sich in **beiden** Ansichten (Material und Items) auf einzelne **Standorte** einschränken. Damit beantwortest du die Frage „was liegt eigentlich noch auf dieser Station, und lohnt der Weg?", ohne jede Material-Gruppe aufklappen zu müssen.

Zur Auswahl stehen **nur Standorte, an denen aktuell Bestand liegt** — in „Mein Lager" dein eigener, im Einheitslager der Bestand deiner Einheiten. Der vollständige Standort-Katalog des Universums taucht hier bewusst nicht auf. Auch bei aktivem Standort-Filter bleiben die übrigen Standorte in der Auswahlliste stehen, du kommst also jederzeit wieder heraus.

Der Filter lässt sich mit allen anderen kombinieren, ist über die URL teilbar — und **„Alle markieren" erfasst genau den gefilterten Bestand**, also nur Einträge an den gewählten Standorten.

### Filter „Kategorie", „Komponententyp", „Größe", „Grad" und „Klasse"

In der **Items-Ansicht** beider Lager-Seiten schränkst du den Bestand nach Art des Gegenstands ein, z. B. auf „nur S2-Quantenantriebe, Grad A oder B" oder „nur militärische S2-Quantenantriebe":

- **Kategorie** — die allgemeine Art, z. B. „Schiffskomponente", „Schiffswaffe", „Handwaffe" oder „Rüstung".
- **Komponententyp** — die Art der Schiffskomponente, z. B. „Schild", „Kühler" oder „Quantenantrieb".
- **Größe** — `S0` bis `S10`.
- **Grad** — `A` bis `D`.
- **Klasse** — **Militär**, **Zivil**, **Industrie**, **Stealth** oder **Wettkampf**, wie auf dem farbigen Chip.

Wie beim Standort stehen **nur Werte zur Auswahl, die in deinem sichtbaren Bestand vorkommen**, und eine aktive Auswahl nimmt die übrigen Werte nicht aus der Liste. Größe, Grad und Klasse gelten nur für Schiffskomponenten: Ein Gegenstand ohne Größe, Grad oder Klasse — etwa eine Lackierung oder eine Komponente, deren Klasse keine Quelle kennt — fällt bei einem solchen Filter heraus. Die Filter lassen sich mit allen anderen kombinieren, zählen am „Filter"-Knopf mit, stehen als Chips unter der Werkzeugleiste, und **„Alle markieren"** erfasst genau den gefilterten Bestand.

### Was gemerkt wird

Alle Lager-Filter (Material, Standort, Mindest-Qualität, Auftrag, Einsatz, Item, Kategorie, Komponententyp, Größe, Grad, Klasse, „Gestohlen" sowie „Alle · Persönlich · Gemeinsam") werden **pro Browser gemerkt** — getrennt je Ansicht (Material/Items) und je Seite („Mein Lager" / Einheitslager) — und beim nächsten Öffnen automatisch wiederhergestellt. Eine über die URL geteilte Filteransicht hat weiterhin Vorrang vor der gemerkten Auswahl.

Bei den **Mehrfachfiltern** steht im Feld **„Alle"**, wenn keine oder alle Einträge angehakt sind,
bei genau einem Eintrag dessen Name, sonst **„N ausgewählt"** — in „Mein Lager" und im globalen
Lager gleich.

## Material-Detail

Tiefe Material-Ansicht: alle einzelnen Bestandszeilen eines Materials in deinem Sichtbereich — je Besitzer, Ort und Qualität — auf einen Blick. Praktisch für „wer hat 200 SCU Quantum?". Die Seite trägt den Namen des Materials und die Zahl der Einträge als Überschrift; über **„Anderes Material"** springst du direkt zum nächsten Material. Die Tabelle zeigt **Nutzer · Standort · Qualität · Menge**, unten „1–50 von 120". Liegt von dem Material nichts im Lager, steht dort „Sobald jemand davon etwas einlagert, erscheint es hier." Die Item-Detailseite ist genauso aufgebaut (ohne Qualität und ohne Auswahl eines anderen Items).

Die Liste **blättert serverseitig**: Über die Seitensteuerung am unteren Rand wechselst du die Seite und stellst die Seitengröße ein (50 / 100 / 200 Zeilen). So bleibt auch ein Material mit sehr vielen Einträgen vollständig durchblätterbar — keine Zeile wird stillschweigend abgeschnitten. Ändert jemand parallel den Bestand, aktualisiert sich die angezeigte Seite automatisch.

> **Zuordnung von Beständen** zu [Warenaufträgen](Warenauftraege) und [Einsätzen](Einsätze) erfolgt nicht auf dieser Übersicht, sondern über die Mengen-Marken der Stapel-Einträge in **Mein Lager** bzw. **Einheitslager**.

## Einträge anlegen / ein- & ausbuchen

- **Einbuchen** — über den Knopf **„Einbuchen"** öffnet sich die Seite **„Lagereintrag einbuchen"**: Material, Qualität, Menge, Ort (auch [mehrere Einträge auf einmal](#beim-einbuchen-mehrere-einträge-auf-einmal)) und — wie bei der Bearbeitung — eine bereits beim Einbuchen **auf mehrere Aufträge und Einsätze aufteilbare Zuordnung** mit Mengen (Chips; die Summe je Dimension darf die eingebuchte Menge nicht überschreiten, ein unverteilter Rest bleibt frei). **Bei genau einer Zuordnung kannst du das Mengenfeld leer lassen** — dann wird die gesamte eingebuchte Menge diesem Auftrag bzw. Einsatz zugeordnet; Aufträge und Einsätze gelten dabei getrennt. Erst ab zwei Zuordnungen je Dimension musst du die Mengen selbst eintragen. **An jedem angebotenen Auftrag steht, wie viel er von dem gewählten Material noch braucht** (z. B. „#1042 · noch 250,000 SCU“) — du musst also nicht mehr in die Aufträge wechseln, um die Fuhre sinnvoll aufzuteilen. Gezählt wird die offene Restmenge abzüglich des Bestands, der dem Auftrag bereits zugeordnet ist; bloße **Zusagen** verringern sie nicht. Herstellungs-Aufträge sind dabei mitgezählt, auch wenn sie das Material nur über ihren Bauplan verbrauchen. Ist ein Auftrag vollständig gedeckt, steht dort „gedeckt“. Verlangt ein Auftrag eine Mindest-Qualität, die deine eingegebene Qualität nicht erreicht, steht zusätzlich „benötigt 650+“ dabei: Die Zuordnung ist erlaubt, dieser Bestand zählt für den Auftrag aber nicht mit. Neue Einträge entstehen außerdem automatisch beim Abschluss von [Raffinerie-Aufträgen](Raffinerie) und über [Warenauftrag](Warenauftraege)-Übergaben.
- **Ausbuchen** — pro Eintrag in der Aktionen-Spalte (Verbrauch / Verkauf, siehe [Der Ausbuchen-Dialog](#der-ausbuchen-dialog)). „Ausbuchen" nimmt Bestand aus dem Lager.
- **Umbuchen** — pro Eintrag in der Aktionen-Spalte (Doppelpfeil-Symbol, siehe [Der Umbuchen-Dialog](#der-umbuchen-dialog)): verschiebt Bestand, *ohne* ihn aus dem Lager zu nehmen — an einen anderen Ort/Nutzer oder zwischen deinem **persönlichen** Bestand und dem **gemeinsamen Lager**. Ein Teil-Transfer verringert die Quelle und legt einen neuen Eintrag an.
- **Bearbeiten** — Besitzer/Standort transferieren, Notiz und Verknüpfungen pflegen, „geliefert"-Status setzen (siehe [Bearbeiten je Eintrag](#bearbeiten-je-eintrag)).

Eigene Einträge bearbeitet ihr Besitzer selbst; fremde Einträge der Org-Einheit bearbeiten Logistiker (und darüber). Ansehen dürfen alle Mitglieder.

### Beim Einbuchen: mehrere Einträge auf einmal

Bringst du mehrere Materialien auf einmal heim, buchst du sie in **einer** Buchung ein, statt das Formular für jedes Material neu auszufüllen:

- **„Weiteren Eintrag hinzufügen"** unter der Liste (oder kurz **„Eintrag"** oben rechts im Abschnitt „Bestand") fügt eine neue Zeile mit **Material, Qualität, Menge und Lagerort** an. Sie übernimmt den Lagerort der Zeile darüber; Material, Qualität und Menge füllst du aus. Der Cursor springt gleich ins Material-Feld.
- **Alles andere gilt für jeden Eintrag** — Material oder Item (der Umschalter oben gilt für alle Zeilen), „Gestohlen", „Zuordnen zu", „Nutzer zuordnen" bzw. „persönlich" und „Mit vorhandenem Bestand zusammenführen".
- Über das **Papierkorb-Symbol** entfernst du eine Zeile wieder; die letzte bleibt immer stehen.
- Eine Buchung nimmt **bis zu 50 Einträge** auf; danach sind die Knöpfe gesperrt und ein Hinweis erscheint.
- **Aufträge und Einsätze** ordnest du nur bei einer Buchung mit **einem** Eintrag gleich mit zu. Sobald eine zweite Zeile dazukommt, verschwinden die Zuordnungsfelder, und ein Hinweis erinnert dich daran, die Einträge nach dem Einbuchen im Lager über die Mengen-Marken zuzuordnen.
- **Ganz oder gar nicht** — die Buchung gelingt nur vollständig. Lehnt das Tool einen Eintrag ab, etwa wegen eines nicht mehr geführten Materials, wird **nichts** eingebucht: Die Meldung nennt die Zeile („Eintrag 2: …"), die Zeile wird markiert, und alle deine Eingaben bleiben stehen, sodass du nur diese Zeile korrigieren musst.

### Beim Einbuchen: Nutzer zuordnen & persönlich markieren

Je nach Weg ins Einbuchen-Formular hast du eine von zwei Zusatzoptionen:

- **Nutzer zuordnen** — buchst du in das **Einheitslager** ein, kannst du den Eintrag über das Feld „Nutzer zuordnen" gleich einem anderen Mitglied als Besitzer geben. Lässt du es auf **„Eigener Eintrag"**, gehört der Eintrag dir. Praktisch, wenn du für jemand anderen einlagerst.
- **Persönlicher Eintrag** — buchst du über **„Mein Lager"** ein, kannst du den Eintrag über diesen Haken als persönlich kennzeichnen. Ein persönlicher Eintrag ist nur für dich sichtbar und taucht **nicht** im Einheitslager auf. Ohne den Haken wird der Eintrag als geteilter Beitrag ins Staffellager geführt.

Die beiden Optionen schließen sich gegenseitig aus — pro Einbuchung erscheint genau die, die zum gewählten Weg passt.

### Beim Einbuchen: was gilt, wenn du nichts auswählst

- **Nutzer zuordnen** leer („Eigener Eintrag") — der Eintrag gehört dir.
- **Zuordnen zu** (Org-Einheit) — erscheint nur, wenn du mehreren Org-Einheiten angehörst. Ist die **aktive Org-Einheit** aus dem Menü darunter, ist sie schon ausgewählt. Sonst steht dort „Bitte wählen": Lässt du es so, landet der Eintrag bei deiner einzigen Mitgliedschaft; gehörst du mehreren Einheiten an — auch wenn in der Sidebar „Alle meine Org-Einheiten" gewählt ist —, lehnt das Tool die Buchung ab und bittet dich, eine Einheit auszuwählen. Gehörst du keiner Einheit an, bleibt der Eintrag ohne Einheit. Buchst du im Einheitslager für ein **anderes Mitglied** ein, zeigt das Feld dessen Einheiten; hat es mehrere, musst du eine wählen.
- **Ort** — ist im ersten Eintrag mit deiner Home Location aus dem [Profil](Erste-Schritte#meine-home-location) vorbelegt, wenn du eine gewählt hast; jeder weitere Eintrag übernimmt den Ort der Zeile darüber. Du kannst ihn wie gewohnt ändern.
- **Aufträge / Einsätze** leer — der Bestand ist frei und keinem Auftrag oder Einsatz vorgemerkt. Bei **genau einer** Zeile ohne Menge geht die ganze Menge an diesen Auftrag bzw. Einsatz. Bei **mehreren** Zeilen braucht jede eine Menge: Fehlt eine, markiert das Formular das Feld rot, zeigt „Bei mehreren Zuordnungen braucht jede eine Menge." und bucht erst, wenn du sie einträgst. Eine Zeile auf „Kein Auftrag" bzw. „Kein Einsatz" wird nicht gespeichert. Was nicht verteilt ist, bleibt frei.
- **Zu viel verteilt** — übersteigt die Summe einer Spalte die Menge, zeigt das Formular „Zuordnung übersteigt die Menge", und das Tool lehnt die ganze Buchung ab. Derselbe Auftrag oder Einsatz darf je Buchung nur einmal vorkommen.
- **Persönlich** — blendet beide Zuordnungsblöcke aus und leert sie; ein persönlicher Eintrag ist nie vorgemerkt.
- **Zusammenführen** — siehe oben; ohne Haken entsteht bei SCU immer ein eigener Eintrag im selben Stapel.

Den Haken **„persönlich"** gibt es außerdem beim Einlagern aus einem [Raffinerieauftrag](Raffinerie) (dort pro Ergebnis-Zeile) und beim Buchen einer Herstellung auf einem Item-[Warenauftrag](Warenauftraege). Entscheidest du dich erst später, buchst du den Eintrag jederzeit über **Persönlich ↔ Lager** im [Umbuchen-Dialog](#der-umbuchen-dialog) um.

### Beim Einbuchen: ungespeicherte Eingaben wiederherstellen

Was du in **„Lagereintrag einbuchen"** eingibst, merkt sich das Basetool bis zum Buchen in diesem Browser-Tab — für „Mein Lager" und das Einheitslager getrennt. Lädt die Seite neu, etwa nach einem Update oder einer erneuten Anmeldung, fragt sie oben im Formular **„In diesem Tab liegen ungespeicherte Eingaben zu diesem Formular."**: **„Wiederherstellen"** füllt alles wieder aus — alle Einträge mit Material oder Item, Menge und Ort sowie die Zuordnungen zu Aufträgen und Einsätzen; **„Verwerfen"** löscht die gemerkten Eingaben. Mehr dazu unter [Ungespeicherte Eingaben wiederherstellen](Raffinerie#ungespeicherte-eingaben-wiederherstellen).

### Der Ausbuchen-Dialog

Beim Ausbuchen eines Eintrags öffnet sich ein Dialog mit folgenden Feldern:

- **Zielbestand** und **Menge** — du gibst entweder an, **wie viel übrig bleiben** soll (Zielbestand), oder **wie viel du entnimmst** (Menge); die beiden Felder rechnen sich gegenseitig aus. Der Zielbestand darf 0 sein („alles entnehmen").
- **Ausbuchungsart** — zwei Möglichkeiten (Dialog **„Eintrag ausbuchen"**, Knöpfe **„Ausbuchen"** bzw. **„Verkaufen"**):
  - **Einfache Ausbuchung** (Verbrauch): Die Menge verschwindet aus dem Lager.
  - **Verkauf**: Du wählst das **Terminal**, an dem verkauft wurde, und trägst den **Verkaufsbetrag** ein. Der Erlös ist an die **Herkunft** der verkauften Menge gekoppelt (siehe unten): Jeder Einsatz, von dessen Marke du etwas abziehst, erhält einen entsprechenden Anteil des Ertrags (`Verkaufsbetrag × verkaufte SCU des Einsatzes ÷ verkaufte Gesamtmenge`); der Rest — also die vom nicht zugewiesenen Rest verkaufte Menge sowie Einsätze, an denen du nicht teilnimmst — wird dir persönlich gutgeschrieben. Weist du keinem Einsatz etwas zu, geht der gesamte Ertrag persönlich an dich. Ist für den Eintrag kein Verkauf möglich, wird die Option mit einem Hinweis gesperrt.
- **Herkunft der Menge** — ist der Eintrag Aufträgen und/oder Einsätzen zugeordnet, erscheint je Marke ein Mengenfeld. Damit legst du fest, wie viel der ausgebuchten Menge aus welcher Auftrags- bzw. Einsatz-Marke stammt; alles, was du nicht zuweist, wird vom **noch nicht zugewiesenen Rest** abgezogen (Voreinstellung: alle Felder auf 0, also alles aus dem Rest). Übersteigt die ausgebuchte Menge den Rest einer Dimension, nennt der Dialog die Mindestmenge, die auf Marken verteilt werden muss, und sperrt das Absenden, bis die Aufteilung stimmt. Hat der Eintrag keine Zuordnungen, entfällt der Abschnitt.
  - **Gibt es nichts zu entscheiden, füllt der Dialog das Feld selbst aus.** Ist der Eintrag genau **einem** Einsatz bzw. genau **einem** Auftrag zugeordnet und bleibt dabei **kein Rest** übrig, kann die Menge nur von dieser einen Marke kommen. Das Feld ist dann mit der ausgebuchten Menge vorbefüllt, gesperrt und als automatisch gefüllt gekennzeichnet — du kannst sofort absenden, und änderst du die Menge noch einmal, zieht das Feld mit. Sobald es mehrere Marken oder einen freien Rest gibt, hast du wie gewohnt die Wahl.



### Der Umbuchen-Dialog

Beim Umbuchen eines Eintrags öffnet sich ein Dialog, der Bestand **innerhalb** des Lagers verschiebt (nichts wird verbraucht). Über **Zielbestand**/**Menge** legst du wie beim Ausbuchen fest, wie viel umgebucht wird; die **Umbuchungsart** bestimmt die Richtung:

- **Ort / Nutzer** — die Menge wandert an einen anderen **Ort** und/oder zu einem anderen **Nutzer**. Über das Feld **Ziel-Org-Einheit** wählst du, in welche Einheit des Ziel-Nutzers gebucht wird — zur Auswahl stehen die aktiven Einheiten, denen das Zielmitglied direkt angehört. Das gilt mit der Rolle `KRT Member` für alle vier Ebenen (Staffel, Spezialkommando, Bereich, Organisationsleitung). **Ort** und **Nutzer** sind auf die bisherigen Werte des Eintrags vorbelegt — mindestens eins von beiden musst du ändern. Lässt du beide stehen, bucht der Dialog nicht um, sondern meldet „Wähle einen anderen Nutzer oder Ort als den aktuellen." und bleibt offen.
- **Persönlich ↔ Lager** — schaltet die Markierung „persönlich" um (nur in „Mein Lager"). Die Richtung ergibt sich aus dem Eintrag:
  - Ein **persönlicher** Eintrag wird **ins gemeinsame Lager** umgebucht — die persönliche Markierung entfällt, die umgebuchte Menge gehört fortan zum gemeinsamen Bestand der gewählten Einheit. Über die **Ziel-Org-Einheit** wählst du diese aus deinen aktiven Einheiten.
  - Ein **geteilter** Eintrag wird **als persönlich** umgebucht — die Menge ist danach nur für dich sichtbar. Einträge, die einem [Warenauftrag](Warenauftraege) oder [Einsatz](Einsätze) zugeordnet sind, lassen sich nicht als persönlich umbuchen.
- **Als Spende für einen Bedarf** — bucht **nichts** um, sondern öffnet den Spendendialog für diesen Eintrag (nur in „Mein Lager", wenn [Bedarf & Spenden](Bedarf-und-Spenden) aktiv ist und der Eintrag nicht als gestohlen markiert ist). Unter **Für Bedarf** wählst du einen offenen Bedarf, zu dem Material und Qualität passen; die Einheit ergibt sich dann aus dem Bedarf. Die Menge wird für die Spende vorgemerkt. Umgebucht wird erst, wenn die Einheit die Spende annimmt, und erst dann zählt sie für den Bedarf.

Beim Umbuchen einer oder mehrerer Zeilen ist die **aktive Org-Einheit** vorausgewählt, wenn sie als Ziel infrage kommt. Gibt es nur ein zulässiges Ziel, ist dieses vorausgewählt. Bei mehreren Zielen ohne passende aktive Einheit wählst du über **„Bitte wählen"** selbst. Gibt es kein zulässiges Ziel, bleibt das Feld ausgeblendet.

Bei einer Teilmenge bleibt der ursprüngliche Eintrag mit dem Rest erhalten, sonst wird er vollständig verschoben; die umgebuchte Menge entsteht immer als **neuer** Eintrag. Im **Einheitslager** bietet „Umbuchen" nur die Richtung **Ort / Nutzer** — die Persönlich↔Lager-Umbuchung gibt es nur in „Mein Lager".

Auch beim Umbuchen an einen anderen **Ort / Nutzer** erscheint der **Herkunft**-Abschnitt (wie beim Ausbuchen): Du wählst, von welchen Auftrags- und Einsatz-Marken die verschobene Menge abgezogen wird — und die verschobene Menge **nimmt diese Marken mit**, d. h. der neue Eintrag bleibt für die abgezogene Menge denselben Aufträgen/Einsätzen zugeordnet. Weist du nichts zu, wird alles vom nicht zugewiesenen Rest verschoben (der neue Eintrag trägt dann keine Marken). Auch hier gilt die Vorbefüllung: Hängt der Eintrag an genau einem Einsatz bzw. genau einem Auftrag und bleibt kein Rest, steht die umzubuchende Menge bereits im Feld und du kannst direkt umbuchen.

### Die Auswahlleiste

In „Mein Lager" kannst du mehrere Einträge auf einmal bearbeiten, statt jeden einzeln abzuarbeiten. Sobald du mindestens einen Eintrag markierst, erscheint am unteren Bildschirmrand die **Auswahlleiste**; sie bleibt beim Scrollen stehen und verschwindet wieder, wenn nichts mehr markiert ist. Sie zeigt:

- **„N ausgewählt"** — wie viele Einträge markiert sind,
- **„Auswahl aufheben"** — hebt alle Markierungen auf,
- das **„⋯"**-Menü mit **„Einheit ändern"** (siehe [Einheit eines persönlichen Eintrags ändern](#einheit-eines-persönlichen-eintrags-ändern)) und **„Als gestohlen markieren"** / **„Markierung entfernen"**,
- **„Umbuchen"** (siehe [Sammel-Umbuchung](#sammel-umbuchung)) und **„Ausbuchen"** (siehe unten).

So markierst du:

1. Setze die **Auswahlhaken** an den gewünschten Einträgen. Über den Haken in einer Material- bzw. Item-Zeile markierst du **alle** Einträge dieser Gruppe in der aktuellen (gefilterten) Ansicht auf einmal — auch in Stapeln, die du noch nicht geöffnet hast. Die Gruppe bleibt dabei zugeklappt; öffnest du sie später, sind ihre Einträge schon angehakt.
2. Willst du die **gesamte Ansicht** erfassen, nutze **„Alle markieren"** in der Werkzeugleiste (in der Material- wie in der Items-Ansicht). Es markiert **jeden** Eintrag der aktuellen (gefilterten) Ansicht — auch in noch zugeklappten Stapeln und über die Seitenblätterung hinweg —, sodass du nicht erst jeden Stapel aufklappen und jeden Eintrag einzeln anhaken musst. Ein erneuter Klick (**„Auswahl aufheben"**) hebt die Auswahl wieder auf; änderst du danach einen Filter, wird die Auswahl zurückgesetzt.

### Sammel-Ausbuchung

1. Markiere die Einträge wie oben beschrieben.
2. Klicke in der Auswahlleiste auf **„Ausbuchen"**.
3. Es erscheint die Rückfrage **„Massenausbuchung bestätigen"** („Sollen die N markierten Einträge vollständig ausgebucht werden?"). Bestätigst du, werden alle markierten Einträge **komplett** ausgebucht (kein Teil-Transfer, kein Verkauf — reine Vollausbuchung).

### Sammel-Umbuchung

Dieselbe Markierung lässt sich statt auszubuchen auch **umbuchen** — der Bestand bleibt also im Lager und wechselt nur den Ort, den Nutzer oder die persönliche Markierung. Dafür klickst du in der Auswahlleiste auf **„Umbuchen"** (direkt neben „Ausbuchen").

Im Dialog wählst du **eine** von drei Richtungen:

- **Ort / Nutzer** — verschiebt alle markierten Einträge an den gewählten Ziel-Ort und/oder zum gewählten Ziel-Nutzer. Mindestens eines von beiden musst du angeben. Das Ort-Feld startet bewusst **leer**, weil die Auswahl Einträge von vielen verschiedenen Orten enthalten kann.
- **Als persönlich umbuchen** — markiert alle markierten Einträge als persönlichen Bestand.
- **Ins gemeinsame Lager umbuchen** — hebt die persönliche Markierung auf.

Anders als beim Umbuchen eines einzelnen Eintrags gibst du hier **keine Menge** an: Jeder markierte Eintrag wandert **vollständig**. Seine Auftrags- und Einsatz-Marken nimmt er dabei in voller Höhe mit, und eine Notiz am Eintrag bleibt erhalten.

**Einträge, die bereits am Ziel liegen, werden übersprungen.** Buchst du z. B. die ganze Ansicht nach Lorville um, bleiben die Einträge, die schon dort liegen, einfach unverändert — die Aktion schlägt deswegen nicht fehl. Die Rückmeldung nennt beide Zahlen („12 Einträge umgebucht, 3 übersprungen"); liegt am Ende alles schon am Ziel, sagt sie das ausdrücklich, statt einen Erfolg zu melden.

Abgebrochen wird dagegen **komplett** (es wird dann gar nichts umgebucht), wenn in der Auswahl etwas steckt, das grundsätzlich nicht geht: ein Eintrag, der dir nicht gehört, ein Eintrag, den es nicht mehr gibt — oder, beim Umbuchen auf *persönlich*, ein Eintrag, der einem Auftrag oder Einsatz zugeordnet ist (persönlicher Bestand darf keine solche Zuordnung tragen). Die Meldung nennt dann, wie viele Einträge betroffen sind, damit du sie gezielt abwählen kannst.

Die Option **„Mit vorhandenem Bestand zusammenführen"** gilt wie beim einzelnen Umbuchen für diese eine Buchung und wird auf jeden verschobenen Eintrag angewendet.

### Benachrichtigung bei Umbuchungen

Bucht jemand Bestand auf ein **anderes Mitglied** um, bekommt dieses Mitglied eine [Benachrichtigung](Benachrichtigungen) — mit dem Namen der umbuchenden Person und je Posten Menge, Material, Qualität und Ziel-Ort, z. B. „12 SCU Quantanium (Q800) in Area18" oder „3× Medpen (Q500) in Lorville". So weißt du, woher neuer Bestand in deinem Lager kommt. Eine **Sammel-Umbuchung** ergibt eine einzige Benachrichtigung mit allen Posten (bis zu 20 werden aufgezählt, dann „…").

Bucht **jemand anderes** deinen Bestand auf ein anderes Mitglied um — etwa ein Logistiker —, bekommst auch **du** eine Benachrichtigung: wer umgebucht hat, an wen, und je Posten Menge, Material, Qualität und der Ort, von dem umgebucht wurde.

Über eine Umbuchung, die du selbst vorgenommen hast, wirst du nicht benachrichtigt. Ebenfalls keine Benachrichtigung gibt es, wenn nur der Ort oder die Einheit wechselt, und beim Umbuchen zwischen persönlich und gemeinsamem Lager. Ein Klick auf die Benachrichtigung öffnet „Mein Lager".

### Einheit eines persönlichen Eintrags ändern

Einen **eigenen persönlichen** Eintrag kannst du nachträglich einer anderen Einheit zuordnen — oder
gar keiner. Das geht in „Mein Lager" über **„Einheit ändern"** in der Zeile des Eintrags oder für
mehrere auf einmal über **„Einheit ändern"** im **„⋯"**-Menü der [Auswahlleiste](#die-auswahlleiste). Zur Auswahl steht **„Keine Einheit"**. Mit der Rolle `KRT Member` kannst du außerdem jede aktive
Einheit wählen, der du direkt angehörst (Staffel, Spezialkommando, Bereich, Organisationsleitung).
Die aktuelle Einheit des Eintrags ist vorausgewählt, sofern sie zur Auswahl steht.

Die Einheit entscheidet, wer den Eintrag außer dir sieht: Mitglieder mit Bearbeitungsrecht in dieser
Einheit können ihn dann sehen und ändern, **ohne Einheit siehst nur du ihn**. Der Dialog weist vor dem
Bestätigen darauf hin.

- Geteilte Einträge wechseln ihre Einheit über [„Pool wechseln"](#eintrag-in-ein-anderes-lager-verschieben) oder durchs [Umbuchen](#der-umbuchen-dialog).
  Steckt in einer Auswahl ein geteilter oder fremder Eintrag, wird **gar nichts** geändert.
- Einträge, die schon die gewählte Einheit tragen, werden übersprungen; die Rückmeldung nennt beide
  Zahlen.
- Wie beim Umbuchen kann der Eintrag mit passendem Bestand der neuen Einheit zusammengeführt werden
  (bei Stück-Einträgen automatisch, bei SCU nur auf Wunsch). Einträge, die auf der
  [Materialbörse](Materialboerse) stehen, werden nie zusammengeführt.
- Jede Änderung steht im Audit-Log des Lagers.

### Eintrag in ein anderes Lager verschieben

Gehört ein Mitglied mehreren Einheiten an — etwa einer Staffel und einem Spezialkommando —, kann
es in beiden gemeinsamen Lagern Bestand halten. Bist du **in beiden Einheiten Logistiker**, kannst
du einen gemeinsamen Eintrag im Einheitslager über **„Pool wechseln"** in der Zeile des Eintrags
in das Lager der anderen Einheit verschieben. Inhaber und Ort bleiben gleich, nur die Einheit
wechselt.

- Zur Auswahl stehen nur Einheiten, denen der Inhaber direkt angehört und in denen du Logistiker
  bist. Gibt es keine, sagt der Dialog das.
- **Der ganze Eintrag** nimmt seine Reservierungen für Aufträge und Einsätze und sein Angebot in
  der [Materialbörse](Materialboerse) mit. Ist Bestand des Eintrags für eine Spende zugesagt,
  lässt er sich nicht als Ganzes verschieben.
- **Eine Teilmenge** kommt aus dem freien Bestand und wird ein eigener Eintrag im anderen Lager;
  die Reservierungen bleiben beim Rest. Der Rest darf nicht kleiner werden als das, was er
  reserviert hat oder in der Materialbörse anbietet.
- Wie beim Umbuchen kann der Eintrag mit passendem Bestand zusammengeführt werden (bei Stück-Einträgen
  automatisch, bei SCU nur auf Wunsch).
- Hat jemand anderes deinen Eintrag verschoben, bekommst du eine Benachrichtigung. Jede
  Verschiebung steht im Audit-Log des Lagers.

### Bearbeiten je Eintrag

Du kannst eine neue Einsatzreservierung nur für einen Einsatz anlegen, den du sehen darfst.
Eine bestehende Reservierung kannst du weiter ändern, entfernen oder wiederherstellen, auch wenn
ihr Einsatz inzwischen als „Unbekannter Einsatz“ erscheint.

Klappst du einen Stapel auf, kannst du jeden Einzeleintrag direkt in seiner Zeile bearbeiten — ohne Umweg über ein eigenes Formular:

- **Aufträge & Einsätze (Mengen-Aufteilung)** — statt je eines einzelnen Auftrags/Einsatzes lässt sich die Menge eines Eintrags **getrennt auf mehrere Aufträge und mehrere Einsätze aufteilen**. Über **„+ Zuordnen"** fügst du je einen Auftrag bzw. Einsatz als **Chip mit Menge** hinzu (Auftrag orange, Einsatz blau); ein Klick auf einen Chip ändert dessen Menge oder entfernt ihn. Wählst du dort einen Auftrag bzw. Einsatz, der dem Eintrag **schon zugeordnet ist**, öffnet sich dessen vorhandene Zuordnung zum Bearbeiten — du legst also keine zweite an, sondern änderst die bestehende Menge. Aufträge und Einsätze werden **unabhängig** voneinander aufgeteilt; je Dimension darf die Summe der zugeordneten Mengen die Eintragsmenge nicht überschreiten (Übermengen werden abgelehnt), ein **unverteilter Rest** ist erlaubt und wird angezeigt. Das Auftrags-Feld bietet nur Aufträge an, die das Material des Eintrags wirklich benötigen. **An jedem Auftrag steht dabei, wie viel er von genau diesem Material noch braucht** — dieselbe Angabe wie beim Einbuchen. Sie aktualisiert sich mit, wenn jemand anderes auf einen dieser Aufträge bucht oder dort eine Übergabe erfasst. Persönliche Einträge lassen sich nicht zuordnen.
- **Notiz** — über das Stift-Symbol legst du eine Notiz an oder bearbeitest sie; eine vorhandene Notiz wird unter dem Eintrag angezeigt.
- **Ausbuchen** — das Ausbuchen-Symbol öffnet den oben beschriebenen [Ausbuchen-Dialog](#der-ausbuchen-dialog) für genau diesen Eintrag.
- **Umbuchen** — das Doppelpfeil-Symbol öffnet den [Umbuchen-Dialog](#der-umbuchen-dialog) für genau diesen Eintrag (Ort/Nutzer oder Persönlich ↔ Lager).
- **Einheit ändern** — nur bei deinen eigenen persönlichen Einträgen in „Mein Lager"; siehe [Einheit eines persönlichen Eintrags ändern](#einheit-eines-persönlichen-eintrags-ändern).
- **Für Börse freigeben** — der Haken „Für Börse" stellt den Eintrag auf die [Materialbörse](Materialboerse) (öffnet den Bemerkung-Dialog); der Status daneben zeigt „Auf Börse" oder „privat". Der Haken sitzt an **Material- und Item-Einträgen**: bei einem Item entsteht ein bestandsgedecktes Item-Angebot (ohne Qualität), sonst ein Material-Angebot. Der **Standort** wird dabei nie an die Börse übertragen.

Im **Einheitslager** sind Auftrags- und Einsatz-Zuordnung sowie Notiz und Ausbuchen für Mitglieder ohne Schreibrechte schreibgeschützt — sie sehen die Zuordnung nur als Text. Änderungen wirken sofort und werden live in der Liste übernommen.

## Mengen: SCU oder Stück

Jedes Material wird in einer von zwei Mengenarten geführt — die Eingabefelder passen sich dem gewählten Material an:

- **SCU** (Standard Cargo Units): Dezimalwert größer als 0 mit **höchstens drei Nachkommastellen** (0,001er-Schritte). Die Trennzeichen richten sich nach deiner Sprache: auf Deutsch das Komma vor den Nachkommastellen und Punkte zwischen den Tausendern (`12.345,678`), auf Englisch umgekehrt (`12,345.678`); die Tausenderpunkte setzt das Feld beim Tippen selbst. Mehr als drei Nachkommastellen lassen sich nicht tippen, ein eingefügter Wert mit mehr Stellen wird kaufmännisch auf drei gerundet. Einzige Ausnahme: Beim Ausbuchen darf der **Ziel-Bestand 0** sein (= „alles entnehmen").
- **Stück (PIECE)**: nur ganze Zahlen ≥ 1 — ein getipptes Dezimaltrennzeichen wird verworfen, Werte unter 1 abgelehnt; Tausendertrennzeichen setzt das Feld selbst (`1.250`).

Auch die angezeigten Mengen im Lager, in Aufträgen und im Bedarf stehen mit den Trennzeichen deiner Sprache da, große Mengen mit Tausendertrennzeichen (`1.000,000 SCU` bzw. `1,000.000 SCU`).

Diese Regeln gelten überall, wo eine Material-Menge eingegeben wird (Einbuchen, Ausbuchen, [Materialien](Materialien), [Warenauftraege](Warenauftraege), [Raffinerie](Raffinerie)), und werden auch serverseitig erzwungen — ein nicht-Browser-Client kann sie nicht umgehen.

> Hinweis: Mengen des **[persönlichen Inventars](Persoenliches-Inventar)** sind eine andere Größe (immer ganze Stück ≥ 1), keine Material-SCU/Stück-Menge.

## Mindestbestände

Im Reiter **„Mindestbestände"** legen die **Logistiker einer Einheit** fest, wie viel von einem Material oder einem Gegenstand ihr Lager mindestens halten soll. Alle, die das Lager der Einheit sehen dürfen, sehen die Liste; ändern dürfen nur die Logistiker dieser Einheit (und die Leitung mit Reichweite).

- **Ein Mindestbestand gehört zu einer Einheit** und zu einem Material (optional mit Qualitätsstufe) oder einem Gegenstand. Du gibst ein **Minimum** an und optional ein **Ziel** (ohne Angabe gleich dem Minimum); das Ziel ist nie kleiner als das Minimum. Stück-Materialien und Gegenstände zählen in ganzen Stück.
- **Gezählt wird der freie Bestand** des geteilten Lagers der Einheit: ohne persönliche Einträge, ohne als „gestohlen" markierte und abzüglich dessen, was Aufträgen, Einsätzen oder Spenden zugeordnet ist, über alle Lagerorte.
- **Jede Menge zählt nur einmal.** Hat ein Material mehrere Stufen, wird der Bestand von der höchsten Stufe abwärts verteilt, jede Zeile bis zu ihrem Ziel. Eine Zeile ohne Stufe nimmt den Rest.
- **Niedrig** heißt: weniger als das Minimum. Jede Zeile zeigt Bestand, Fehlmenge (Ziel minus Bestand), Füllstand und **„angefordert: X"** — die offenen Mengen aus Bedarfen und Aufträgen der Einheit. Das Angeforderte wird nur angezeigt und hebt den Niedrig-Status nicht auf.
- **Bearbeitet wird in der Zeile**, ohne die Seite neu zu laden; die Änderung eines Kollegen erscheint bei dir von selbst. Hat jemand dieselbe Zeile gleichzeitig geändert, bekommst du den Konflikt-Hinweis.
- In der Übersicht trägt ein Material oder Gegenstand das Kennzeichen **„niedrig"**, solange eine seiner Zeilen unterschritten ist.
- Zwei Kurzwege in einer niedrigen Zeile für Logistiker der Einheit: **„Auftrag anlegen"** öffnet ein Auftragsformular mit Material bzw. Gegenstand, Stufe und Fehlmenge, die Einheit als Auftraggeber; **„Bedarf anlegen"** öffnet das Bedarfsformular von [Bedarf & Spenden](Bedarf-und-Spenden) — nur, solange dieser Bereich an ist und die Einheit Bedarfe stellen darf.
- **Benachrichtigung:** Fällt eine Zeile unter ihr Minimum, bekommen die **Logistiker und die Leitung genau dieser Einheit** einmal die Meldung „Mindestbestand unterschritten". Sie kommt erst wieder, wenn der Bestand das **Ziel** erreicht hat und danach erneut unter das Minimum fällt. Du kannst die Meldung im Profil unter „Benachrichtigungen" abschalten. Bereichs- und Organisationsleitung bekommen sie nicht automatisch.
- Wird eine Einheit stillgelegt oder ein Material bzw. Gegenstand aus dem Katalog genommen, verschwinden die Zeilen aus der Anzeige und lösen keine Meldung aus; sie kommen mit der Einheit bzw. dem Eintrag zurück. Wird ein Material gelöscht, werden seine Mindestbestände mit gelöscht. Eine abgeschaltete Qualitätsstufe markiert die Zeile als „Stufe inaktiv". Ist die Stufe eines Mindestbestands inzwischen inaktiv, bleibt sie beim Bearbeiten ausgewählt (als „Stufe inaktiv" markiert), bis du sie änderst.
- Auf dem [Dashboard](Startseite-und-Dashboard) zeigt die Kachel **„Bestand niedrig"** die unterschrittenen Zeilen, den leersten zuerst.

## Cross-Org-Einheit-Schutz

Mitglieder sehen **nie** Bestände fremder Org-Einheiten. Einzige Ausnahme: Materialien, die explizit einem [Warenauftrag](Warenauftraege) zugeordnet sind, tauchen im Auftrags-Workspace org-übergreifend auf — aber **nicht** in der regulären Lager-View einer fremden Org-Einheit.

Ist Bestand einem Einsatz zugeordnet, den du nicht sehen darfst — etwa einem internen Einsatz einer anderen Einheit —, zeigt das Lager an der Zuordnung nur **„Unbekannter Einsatz"** mit der Menge, ohne Name und Startzeit.

## Eigentümer-Schutz (Owner-Escape)

Der **Besitzer** eines Lagereintrags darf seinen Eintrag **immer** sehen und bearbeiten — unabhängig davon, auf welche Org-Einheit der Eintrag gebucht ist, auch nach einem Wechsel der aktiven Org-Einheit oder ganz ohne Mitgliedschaft. Ein **Nicht**-Besitzer bleibt strikt an den Org-Scope gebunden.

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier |
|---|:-:|:-:|:-:|
| Lager ansehen | x | x | x |
| Eigene / persönliche Einträge ein-, aus- & umbuchen (inkl. Persönlich ↔ Lager) | x | x | x |
| Einheit eigener persönlicher Einträge ändern | x | x | x |
| Geteilten Eintrag in das Lager einer anderen Einheit des Inhabers verschieben | | in beiden Einheiten | x |
| Einträge als „gestohlen" markieren oder die Markierung aufheben | eigene | x | x |
| Bestände der Org-Einheit verwalten | | x | x |

Logistiker ist man **je Einheit**: Wer in Einheit A Logistiker ist, darf dort Lager verwalten, in Einheit B nur, wenn er es dort auch ist. Wer eine Leitungsposition hat, erfüllt das für die Einheiten seiner Reichweite automatisch; Bereichsleitung und Organisationsleitung gelten für die Einheiten darunter (siehe [Rollen & Berechtigungen](Rollen-und-Berechtigungen#logistiker--einsatz-manager-je-einheit)). Hast du eine Einheit festgelegt, gelten deine Rechte nur dort; ohne Festlegung („Alle meine Einheiten") siehst und darfst du in jeder Einheit, in der du sie hast. Die maßgebliche, vollständige Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) sowie in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Benachrichtigungen

Bucht jemand anderes — etwa ein Logistiker — Bestand von dir aus, verkauft ihn oder verschiebt ihn in das Lager einer anderen Einheit, bekommst du eine Meldung mit Material, Menge, Qualität und Lagerort. Eigene Aktionen melden nichts. Umbuchungen auf ein anderes Mitglied haben ihre eigene Meldung (siehe [Benachrichtigungen](Benachrichtigungen)); jede Art kannst du unter Profil → Benachrichtigungen abbestellen.

## Verbundene Anwendungen

Hast du einer [verbundenen Anwendung](Verbundene-Anwendungen) wie VerseKit erlaubt, dein Lager zu lesen oder zu ändern, gleicht sie **alles ab, was du hältst** – deine persönlichen Einträge und die, die du für deine Staffel oder dein Sonderkommando eingelagert hast, so wie „Mein Lager" sie zeigt. Bestand anderer Mitglieder fasst sie nicht an.

- **Mehr Bestand** wird als neuer persönlicher Eintrag **ohne Einheit** eingebucht; die Einheit kannst du danach über „Einheit ändern" zuordnen. Stückware landet auf dem schon vorhandenen Eintrag.
- **Weniger Bestand** wird wie im Lager ausgebucht, zuerst aus deinen persönlichen Einträgen, dann aus Einträgen ohne Einheit, dann aus den ältesten. Was für einen Auftrag oder eine Mission reserviert ist, bleibt liegen. Ein Angebot in der [Materialbörse](Materialboerse) auf dem Eintrag wird dabei gekürzt oder entfernt.
- **Jedes Material behält die Qualität**, die die Anwendung schickt – auch Erze, Edelsteine und Metalle. Einträge, die eine Anwendung vor dem 2. Oktober 2026 gebucht hat, stehen noch mit Qualität 0 im Lager; buche sie bei Bedarf aus und mit der richtigen Qualität neu ein, oder lass die Anwendung sie neu abgleichen.
- Wechselt Bestand zwischen „gestohlen" und „nicht gestohlen", wird er wie oben beschrieben **markiert**, nicht aus- und wieder eingebucht.
- Jede dieser Änderungen steht im Audit-Protokoll des Lagers mit dem Namen der Anwendung und lässt sich unter „Verbundene Anwendungen" zurücknehmen.

## Nach einem Patchwechsel

Ein Star-Citizen-Patch kann Lagerbestand löschen oder an eine neue Home Location verlegen. Das Basetool folgt dem Spiel, sobald der Patchwechsel erfasst ist; was das allgemein heißt, steht unter [Patchwechsel](Patchwechsel).

### Wipe

Löscht ein Patch im Spiel Gegenstände oder Materialien, verschwinden die entsprechenden Lagerposten aller Mitglieder: deine eigenen, die Posten, die du für eine Einheit hältst, und deine persönlichen Posten, auch gestohlene.

- **Was gelöscht wird, hängt vom Patch ab.** Ein LTP-Rebuild trifft meist nur Verbrauchsgüter (Essen, Trinken, Medpens, Magazine, Munition), ein Full Wipe alles. Einzelne Items oder Materialien können ausgenommen sein oder zusätzlich gelöscht werden.
- **Nur Bestand von vor der Live-Zeit.** Gelöscht wird nur, was vor dem Live-Gang des Patches angelegt wurde. Was du danach eingebucht hast, bleibt.
- **Aufträge:** Vormerkungen für Aufträge auf einem gelöschten Posten entfallen mit ihm. Was dir für einen Auftrag schon gutgeschrieben wurde, bleibt dir angerechnet; der offene Bedarf des Auftrags steigt.
- **Einsätze:** Einsatz-Zuordnungen auf einem gelöschten Posten entfallen ebenfalls. Offene Einsatzseiten zeigen den zugeordneten Bestand danach von selbst ohne ihn.
- **Materialbörse:** Steht ein gelöschter Posten in der [Materialbörse](Materialboerse), endet das Angebot. Wer Interesse angemeldet hat, erfährt wie gewohnt, dass es nicht mehr verfügbar ist.
- **Spenden:** Eine Spendenzusage auf einem gelöschten Posten wird zurückgezogen, als hättest du sie selbst zurückgezogen. In „Meine Spenden“ steht der Patchwechsel als Grund darunter (siehe [Bedarf & Spenden](Bedarf-und-Spenden#nach-einem-patchwechsel)).
- **Nie betroffen** sind dein [persönliches Inventar](Persoenliches-Inventar) (die frei geschriebenen Einträge), deine Blaupausen und die [Kartellbank](Kartellbank). Für Geld gibt es den eigenen [Währungs-Wipe](Kartellbank#nach-einem-währungs-wipe).
- Es gibt keine Liste der gelöschten Posten und kein Rückgängig. Hat das Spiel doch etwas behalten, buchst du es einfach wieder ein.

### Umzug ausstehend

Fragt ein Patchwechsel nach der [neuen Home Location](Patchwechsel#neue-home-location), sind die Lagerposten und Schiffe eines Mitglieds, die vor dem Live-Gang angelegt wurden, **gesperrt, bis es seine neue Home Location gewählt hat**. In dieser Zeit kann sie nur die Administration ändern. Das gilt auch für ihre Zuordnungen zu Aufträgen und Einsätzen und für Spendenzusagen darauf.

- Im Lager trägt ein solcher Posten das Kennzeichen **„Umzug ausstehend“**. Seine Aktionen (Ausbuchen, Umbuchen, Notiz, Zuordnungen) sind ausgegraut, und der Hinweis daran erklärt, warum.
- Im [Hangar](Hangar#tab-org-einheit) sind die Schiffe des Mitglieds genauso gekennzeichnet.
- **Neuen** Bestand darfst du dem Mitglied weiterhin übergeben oder für es einlagern. Posten, die nach dem Live-Gang angelegt wurden, bleiben normal bearbeitbar.
- Neue Buchungen werden nicht mit den gesperrten Posten zusammengeführt (siehe [Stapel, Einträge & Zusammenführung](#stapel-einträge--zusammenführung)).

## Gut zu wissen

- Wird durch eine Aktivität in einem [Warenauftrag](Warenauftraege) — etwa eine **Herstellung** (Item-Auftrag) oder eine Materialübergabe — zugeordneter Bestand aus dem Lager entnommen, verschwindet **nur die dem Auftrag zugeordnete Menge**: Der Eintrag bleibt mit seiner restlichen Menge und seinen übrigen Zuordnungen erhalten, statt ganz gelöscht zu werden.
- Sinkt die Menge eines Eintrags (Ausbuchen, Umbuchen, Ändern) unter die Summe seiner zugeordneten Mengen, wird die Aktion abgelehnt — reduziere dann zuerst die betroffenen Zuordnungen.
- Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.
- Jede Änderung trägt eine Version. Bearbeitet jemand parallel denselben Eintrag, erscheint der Hinweis „Konflikt: Jemand war schneller" — über **„Aktuelle Werte laden"** holst du den aktuellen Stand.
- Ist [Bedarf & Spenden](Bedarf-und-Spenden) eingeschaltet, hat jede Zeile das Symbol **Spenden**. Eine zugesagte Menge zeigt der Chip **Zugesagt** und ist bis zum Empfang, zur Ablehnung oder zum Zurückziehen reserviert: Sie lässt sich nicht verkaufen, ausbuchen, umbuchen oder erneut zusagen.

## Katalogdetails und zusammengeführte Artikel

Name, Hersteller, Typ, Größe, Klasse und Masse eines Gegenstands kommen in erster Linie aus den
Spieldateien (P4K-Katalog); das SC Wiki füllt nur Lücken. Angezeigt und gesucht wird der
englische Name aus dem Spiel, auch auf deutschen Seiten.

Die Item-Detailansicht zeigt den **Hersteller** mit seinem Logo (ohne hinterlegtes Logo sein
Kürzel). Schreibt UEX einen Hersteller anders als die Spieldateien (etwa „Vanduul Clans" neben
„Vanduul"), führt der UEX-Abgleich beide zu einem Hersteller zusammen; die Gegenstände hängen dann
am Hersteller aus den Spieldateien.

Der Abschnitt **„Erhältlich bei"** nennt die Shops, deren Artikelliste in den Spieldateien den
Gegenstand führt, jeweils mit Ort. Ist ein Shop seinem UEX-Terminal zugeordnet, steht dort der
Terminalname, sonst der Shopname aus den Spieldateien. Die Zuordnung gelingt auch bei abweichender
Schreibweise, bei Spitznamen und bei Shops in einem Stadtviertel. Kennt keine Shop-Liste den
Gegenstand, steht dort „Unbekannt" — das heißt nicht, dass er nirgends zu kaufen ist. Preise und
Bestand kommen weiter von UEX.

Bei einem Treibstofftank nennt die Item-Detailansicht sein **Tankvolumen** in SCU, aus den
Spieldateien.

Der Abschnitt **„Ports ab Werk"** zeigt die Ports eines Teils aus den Spieldateien, etwa die
Aufsätze einer Waffe, die Geschütze eines Turms oder die Plätze eines Raketenwerfers: jeweils mit
Größe, aufnehmbaren Typen, dem Hinweis **„Fest verbaut"** bei nicht austauschbaren Plätzen und dem
Teil, das ab Werk eingebaut ist. Ein eingebautes Teil aus dem Katalog ist verlinkt; kennt der
Katalog es nicht, steht dort seine Kennung aus den Spieldateien, ein leerer Platz heißt „Ab Werk
leer". Viele Ports tragen vorerst ihren technischen Namen, bis die Spieldaten-Auswertung die
Port-Texte liefert. Gibt es solche Ports, ersetzen sie die Kompatibilitätsangaben aus dem SC Wiki.

Die Artikeldetails zeigen außerdem verfügbare Wiki-Angaben zu Abmessungen, Volumen, Varianten und
Kompatibilität mit Quelle und Spielstand. Physische Maße, Frachtbox und Anzeigegröße werden
getrennt ausgewiesen; eine nicht geladene Beziehung gilt nicht als bestätigte leere Liste.

Ist ein Gegenstand nicht mehr in den Spieldateien enthalten, verschwindet er aus allen
Auswahllisten; bestehende Lagereinträge bleiben und tragen den Hinweis **„Nicht mehr im Spiel"**.
Neu einbuchen, als Mindestbestand festlegen, als Bedarf anfordern, spenden oder einkaufen lässt er
sich nicht mehr. Ein bestehender Eintrag mit ihm lässt sich auch nicht mehr bearbeiten, nur noch
entfernen oder zurückziehen. Begleit-Apps können ihn ebenfalls nicht mehr einbuchen.

Gegenstände, die keine Quelle mehr führt — kein Treffer in den Spieldateien, nicht oder nicht mehr
im SC Wiki und bei UEX nicht mehr gelistet —, bieten die Auswahllisten ebenfalls nicht an. Meist
sind das alte Schiffseinträge, die das Wiki früher als Gegenstände lieferte, und alte UEX-Einträge,
deren Angebot UEX gelöscht hat. Bestehende Einträge zeigen sie
weiter; führt eine Quelle den Gegenstand wieder, ist er wieder wählbar. Früher angelegte Welt- und
NPC-Objekte (Konsolen, Türen, Bildschirme, Haarfarben …), die kein Mitglied verwendet, fehlen in den
Auswahllisten genauso. Für Rohstoffe gilt Ähnliches: UEX-Rohstoffe ohne Spielquelle, ohne Preis und
ohne Verwendung bietet die Material-Auswahl nicht an (siehe
[Handel](Materialien#zusätzliche-katalogangaben)).

Als Lagerort wählst du einen der angebotenen Lagerorte. Einen Ort, den die Administration
ausgeblendet hat, kannst du nicht neu wählen; ein bestehender Eintrag behält ihn, solange du den
Ort nicht änderst. Das gilt genauso für Raffinerie-Aufträge und Schiffe im Hangar. Bringt
ein Patch eine neue Stadt oder Station ins Spiel, steht sie erst zur Auswahl, wenn die Administration
ihren Lagerort bestätigt hat.

Listet UEX einen Gegenstand doppelt oder hängt sein UEX-Angebot noch an einem alten eigenen
Eintrag, führt der UEX-Abgleich diesen Eintrag selbst mit dem Gegenstand aus dem Spiel zusammen,
samt Verweisen und Preisen; du siehst ihn nur noch einmal. Das gilt auch, wenn UEX ihm einen
anderen Hersteller oder eine andere Art zuschreibt als die Spieldateien; der Gegenstand behält dann
den Hersteller aus den Spieldateien. Einen alten UEX-Eintrag, dessen Angebot UEX gelöscht hat, führt
er genauso mit dem gleichnamigen Gegenstand aus dem Spiel zusammen.
Werden zwei eindeutig gleiche Katalogartikel zusammengeführt, behalten deine Lagereinträge
Mengen, Besitzer, Standorte und Zuordnungen. Alte Artikelverweise bleiben gültig. Doppelte
Mindestbestandsregeln derselben Einheit behalten den jeweils höheren Mindest- und Zielwert.
Die betroffenen Ansichten aktualisieren sich ohne manuelles Neuladen.
