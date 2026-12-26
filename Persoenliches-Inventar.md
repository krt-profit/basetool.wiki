# Persönliches Inventar

Menü → deine Nutzerzeile → *Persönlich* → **Mein Inventar** — deine **private** Ablage. Anders als das [Lager](Lager) (das den Bestand einer Org-Einheit verwaltet) ist das persönliche Inventar nur für dich sichtbar. Die Seite heißt **„Mein Inventar"** (oben klein „Persönlich") und hat zwei Tabs: **Items** und **Blueprints**, beide mit der Anzahl deiner Einträge. Der Menüpunkt **„Meine Blueprints"** öffnet dieselbe Seite direkt auf dem Tab Blueprints.

## Items

Deine private Item-Liste, z. B. Komponenten, Waffen, Rüstungen.

- **Spalten:** Bezeichnung, Standort (bei einer Stadt oder Raumstation mit Stadt-/Stations-Marker), Menge, Notiz, rechts die Symbole zum Bearbeiten und Löschen.
- **Anlegen / Bearbeiten** — über **„Eintrag anlegen"** oben rechts im Seitenkopf bzw. das Stift-Symbol **„Bearbeiten"** einer Zeile öffnet sich ein Fenster mit **Bezeichnung**, **Standort** (Tippsuche „Stadt oder Raumstation suchen..."; Pflichtfeld beim Anlegen), **Menge** und optionaler **Notiz**. Als Standort wählst du einen der **Lagerorte** des Basetools oder einen Ort, an dem du schon Einträge hast.
- **Halb ausgefüllten Eintrag wiederherstellen** — was du beim **Anlegen** einträgst, samt gewähltem Standort, merkt sich das Basetool in diesem Browser-Tab, bis du speicherst — auch nach dem Schließen des Fensters. Lädt die Seite neu, steht oben auf der Seite, dass zum Fenster noch Eingaben vorliegen: **„Wiederherstellen“** öffnet es wieder und füllt es aus; **„Verwerfen“** löscht die Eingaben. Beim Bearbeiten merkt sich das Basetool nichts.
- **Löschen** — über das Papierkorb-Symbol der Zeile; eine Sicherheitsabfrage nennt den Eintrag.
- **Suchen** — das Suchfeld über der Liste („In meinem Inventar suchen …", über Name und Notiz) filtert schon beim Tippen; einen „Filtern"-Knopf gibt es nicht mehr. Ist nichts (mehr) da, zeigt die Seite einen Leerzustand statt einer leeren Tabelle.
- **Nach Ort filtern** — die Auswahl **„Alle Orte"** neben der Suche zeigt nur Einträge an einem Standort, auch zusammen mit der Suche. Dein Browser merkt sich den Ort. Kommst du über einen Link von der [Sternenkarte](Sternenkarte), ist er schon gewählt. Passt nichts, hebt **„Filter zurücksetzen"** Suche und Ort auf.

## Blueprints

Hier führst du deine **ingame freigeschalteten Crafting-Baupläne**: Tab **Blueprints** bzw. Menü → deine Nutzerzeile → *Persönlich* → **Meine Blueprints**.

Oben im Seitenkopf stehen **„Importieren"** (JSON-Import), der Hauptknopf **„Blueprints hinzufügen"** und das Drei-Punkte-Menü (⋯ „Weitere Aktionen") mit **„VerseKit laden"** und **„Alle löschen …"**.

Darunter liegt die Werkzeugleiste:

- **Suchfeld** („In meinen Blueprints suchen …") — die einzige Suche auf der Seite; sie filtert deine Liste sofort beim Tippen.
- **Schalter „Alle n · Craftbar n"** — „Craftbar" zeigt nur Baupläne, die du gerade aus deinem Lager craften kannst; die Zahlen nennen, wie viele es jeweils sind.
- rechts der Schalter **„Raffinerie einrechnen"** (Erklärung über das „?" daneben) — siehe [Craftbarkeit](#craftbarkeit-aus-dem-eigenen-lager).

Die Seite ist eine **Master-Detail-Ansicht**: links die Liste deiner Baupläne, rechts ein Detailbereich. Jede Listenzeile zeigt einen farbigen **Status-Punkt**, den Namen, ein Stift-Symbol, wenn du eine Notiz hinterlegt hast, und rechts, **wie oft** du den Bauplan craften kannst (z. B. **„3×"**). Die Liste ist **nicht** begrenzt — es werden alle deine Baupläne geladen, sodass die Anzahl stimmt und die Suche den vollständigen Bestand durchsucht. Passen Suche und Schalter auf keinen Bauplan, steht „Keine Treffer" in der Liste. Der ausgewählte Bauplan steht in der Adresse, du kannst den Link also teilen oder als Lesezeichen ablegen; ohne Link ist der erste Bauplan ausgewählt. Mit ↑/↓/Pos1/Ende wechselst du die Auswahl. Auf Tablets und Smartphones klappt die Ansicht auf Liste → Detail mit dem Knopf **„Zurück zur Liste"** um.

Ein Bauplan hängt am **hergestellten Gegenstand** (seiner Kennung aus den Spieldateien), nicht an seinem Namen; du führst jedes Produkt also genau einmal. Lag ein Produkt bei dir doppelt vor, bleibt ein Eintrag mit dem frühesten Erhalten-Datum und deiner Notiz. Benennt das Spiel einen Bauplan um, bleiben deine Einträge unter dem alten Namen ihm zugeordnet, etwa bei den Neutrino-Racing-Helmen und -Anzügen; zum Hinzufügen findest du ihn unter seinem neuen Namen.

### Baupläne hinzufügen

- **„Blueprints hinzufügen"** öffnet ein Fenster mit einer **Tippsuche mit Mehrfachauswahl** — rund 1600 Produkte, daher kein einfaches Dropdown. Über **„Im Katalog suchen"** gefundene Baupläne sammelst du als Chips unter **„Auswahl"** und fügst sie gebündelt über **„Hinzufügen"** hinzu (der Button bleibt deaktiviert, bis etwas vorgemerkt ist); danach schließt sich das Fenster. Bereits vorhandene Baupläne sind in der Suche als **„Bereits vorhanden"** markiert.
- **„Importieren"** — du kannst einen JSON-Export importieren. Es werden fünf Quellen akzeptiert:
  - der **SCMDB-Log-Watcher**,
  - der **Basetool SC Extractor** (Desktop-Tool, nicht mehr weiterentwickelt; siehe [Desktop-Extractor](Desktop-Extractor)),
  - der **Profil-/Tracking-Export von scmdb.net** (nur freigeschaltete Baupläne werden übernommen; über den mitgelieferten Bauplan-Schlüssel/Tag werden Produkte auch dann zuverlässig erkannt, wenn der angezeigte Name abweicht),
  - ein blankes JSON-Array von Einträgen,
  - das **Austauschformat verbundener Anwendungen** (`basetool.blueprints`), in dem VerseKit und der SC Extractor mit Version 2.10.0 ihre Dateien speichern. Gelesen wird die Formatversion 1.x; eine Datei einer neueren Hauptversion (etwa 2.0) lehnt der Import mit einer Fehlermeldung ab.

  Der SCMDB-Log-Watcher und der Basetool SC Extractor lesen die ingame-Meldung „Received Blueprint: <Name>“ aus und schreiben sie in den Export; der Import gleicht die Namen gegen die Bauplan-Datenbank ab.

  Lehnt der Import eine Datei ab, nennt die Fehlermeldung den Grund: die Datei ist leer, größer als 8 MB, kein JSON, enthält keine Blueprint-Liste oder mehr als 20 000 verschiedene Blueprints, ist keine gültige `basetool.blueprints`-Datei (höchstens 2000 Einträge, jeder mit Bezug) oder hat eine andere Formatversion als 1.x.

  **Deutscher Spielclient:** Der Name wird genau so übernommen, wie das Spiel ihn schreibt — ein deutscher Client benennt Munition abweichend, etwa „S71 Rifle Magazine (30 Schuss)“ statt „(30 cap)“. Diese Schreibweisen sind hinterlegt und werden direkt erkannt. Taucht doch einmal eine unbekannte Variante auf (z. B. bei brandneuer Munition), landet sie nicht als Fehler, sondern als **Vorschlag mit dem richtigen Produkt an erster Stelle** — einmal bestätigen genügt, danach erkennt dein nächster Import die Schreibweise.
  **Sprachpakete mit Klassen-Kürzeln:** Pakete wie StarStrings oder das deutsche Sprachpaket schreiben Klasse, Größe und Grad in den Namen, etwa „Sth/2/C Cirrus“, „[STH-S2-C] Cirrus“ oder „Cirrus (S2 C Stealth)“, wo das Spiel selbst nur „Cirrus“ sagt. Der Import erkennt diese Kürzel und ordnet solche Zeilen dem Produkt ohne Kürzel direkt zu.

- **„VerseKit laden“** — im Drei-Punkte-Menü (⋯) direkt neben „Importieren“ führt dich dieser Eintrag zu [VerseKit](https://versekit.xharig.com/). VerseKit bietet die Funktionen des eingestellten Basetool SC Extractor an und gleicht deine Blueprints mit dem Basetool ab. Der Link öffnet sich in einem neuen Tab — deine Bauplan-Liste bleibt stehen.

### Import-Vorschau

Die **„Import-Vorschau"** ordnet jeden Namen einer von vier Gruppen zu:

- **Automatisch zugeordnet** (exakter Treffer oder eine früher gelernte Zuordnung),
- **Vorschläge (bestätigen)** (unscharfe Treffer zum Bestätigen),
- **Nicht zugeordnet** (manuell auflösen),
- **Bereits vorhanden**.

Bei sehr vielen unbekannten Namen sucht die Vorschau nur für die ersten 500 nach Vorschlägen; die übrigen stehen unter **Nicht zugeordnet** und lassen sich dort von Hand zuordnen. Eine Datei mit einem Blueprint-Namen über 255 Zeichen lehnt der Import mit einer Meldung ab.

**Häkchen = tatsächlicher Import.** Jede importierbare Zeile trägt ein Häkchen, und ein angehaktes Häkchen ist immer schon dem **besten Treffer** zugeordnet — genau dem Produkt, das in der Zeile angezeigt wird. Automatisch zugeordnete und über Alias erkannte Zeilen sind von vornherein angehakt; bei einem Vorschlag wird der oberste (beste) Treffer vorausgewählt und die Zeile angehakt. So entspricht das Häkchen immer dem, was beim Anwenden wirklich übernommen wird: ist es gesetzt, gibt es einen aufgelösten Treffer. Willst du einen anderen Treffer übernehmen, wähle ihn über die Vorschläge oder die Tippsuche der Zeile aus (das Häkchen bleibt gesetzt und zeigt nun auf das neue Produkt); willst du die Zeile überspringen, entferne einfach das Häkchen. Nicht zugeordnete Zeilen bleiben so lange unangehakt, bis du selbst ein Produkt zuweist.

Passt ein Name auf mehrere Produkte, schlägt die Vorschau alle vor, und du wählst das richtige. Deine Auswahl gilt sofort für deine eigenen Importe. Andere Mitglieder übernehmen die Zuordnung erst nach ihrer Freigabe. Eindeutige Namen aus dem Spielkatalog erkennt der Import für alle. In der Vorschau kannst du je Zeile suchen/Notizen setzen und mit **„Alle auswählen"**, **„Auswahl aufheben"** und **„Anwenden"** steuern, was übernommen wird („Alle auswählen" hakt nur Zeilen an, die wirklich einen aufgelösten Treffer haben). Nach dem Import meldet ein Hinweis, wie viele Einträge hinzugefügt, aktualisiert oder übersprungen und wie viele Aliase gelernt wurden.

### Detailbereich

Der Detailbereich zeigt oben den Produktnamen mit zwei Chips:

- **„Erhalten <Datum>"** — wann du den Bauplan bekommen hast (in deiner Lokalzeit; die Uhrzeit steht im Tooltip),
- die **Herkunft** — „Von Hand hinzugefügt", „Datei-Import", „Standard-Blueprint", „Spiel-Log" oder „Andere Quelle" (wenn eine Anwendung keinen oder einen unbekannten Weg nennt). Kam der Bauplan über eine [verbundene Anwendung](Verbundene-Anwendungen), steht deren Name dahinter, etwa **„Spiel-Log · VerseKit"**; der Tooltip nennt den ganzen Satz („Herkunft: Spiel-Log über VerseKit"). Ist die Anwendung dort nicht mehr eingetragen, steht stattdessen ihre technische Kennung, etwa „Spiel-Log · versekit". Einträge von vor September 2026 haben keine Herkunft.

Rechts daneben die Symbole **„Notiz bearbeiten"** (Stift) und **„Entfernen"** (Papierkorb; fehlt bei Standard-Bauplänen). Darunter folgen der Craftbarkeits-Block (siehe unten), unter **„Stat-Beitrag nach Zutat-Qualität"** die Zutaten mit einem Qualitäts-Regler je Zutatengruppe (nur Anzeige, wird nicht gespeichert; er steht anfangs auf der Qualität deines eigenen Materials) und — falls vorhanden — deine **Notiz**.

**Stat-Werte.** Neben dem Regler stehen die Werte, die die Zutatengruppe beeinflusst. Ist der Grundwert des gecrafteten Gegenstands bekannt, siehst du ihn zusammen mit dem Wert bei der eingestellten Qualität, etwa **„Integrity 550 → 605"**, und grau dahinter, um wie viel die Qualität den Wert ändert („+10 %"); der Wert folgt dem Regler. Einheiten stehen am Ende, z. B. „Min Temp -61 → -67,1 °C" oder „Damage Mitigation 30 → 36 %". Bei einer niedrigsten Temperatur heißt ein größerer Faktor also: Die Rüstung hält noch tiefere Temperaturen aus. Manche Werte ändern sich nicht um einen Prozentsatz, sondern um einen festen Betrag; dann steht etwa „3 → 4" mit **„+1"** dahinter. Die Grundwerte stammen aus den Spieldateien (P4K-Katalog), fehlt dort einer, aus dem SC Wiki; der Tooltip nennt die Quelle („Quelle: P4K" bzw. „Quelle: SC Wiki"). Fehlt ein Grundwert ganz — etwa bei den drei Rückstoß-Werten einer Handwaffe, die keine Quelle liefert —, steht nur diese Änderung da.

**Waffen je Feuermodus.** Kennt der P4K-Katalog die Werte einer Waffe je Feuermodus, zeigen Schaden und Feuerrate am Regler nur die Änderung („+10 %"). Darunter steht je Feuermodus und Munition eine eigene Zeile, etwa **„Modus 1 · Bedingt · Primärmunition · 8 Projektile"** mit „Schaden je Projektil 5,75 → 6,9", „Schaden je Schuss 46 → 55,2" und „Feuerrate 385 → 462 Schuss/min"; die Werte folgen dem Regler. Die Munition steht nur dabei, wenn die Waffe mehr als eine verschießt, die Projektile nur, wenn ein Schuss mehrere abfeuert. Ein Modus „Salve" zeigt die Feuerrate innerhalb einer Salve. Ein Modus „Aufgeladen" zeigt den Schaden bei voller Ladung und keine Feuerrate, weil die von der Ladezeit abhängt. Ein Modus „Strahl" zeigt seinen Schaden je Sekunde, etwa „Schaden je Sekunde 3150 → 3465", und keine Feuerrate, weil ein Strahl ununterbrochen trifft. Daneben steht seine Reichweite, etwa „Voller Schaden bis 60 m" und „Kein Schaden ab 180 m", oder nur „Reichweite 10 m", wenn der Strahl bis zu seinem Ende vollen Schaden macht; die Reichweite hängt nicht von der Qualität ab. Werkzeugstrahlen haben eigene Modus-Arten mit ihren eigenen Werten, die ebenfalls nicht von der Qualität abhängen: „Bergen/Reparieren" zeigt „Reparaturrate", „Schadensbild-Reparatur" und „Materialeffizienz", „Heilen" die „Dosis" in mSCU/s, „Sammeln" die „Sammelrate"; ein „Traktorstrahl" steht ohne eigene Werte in der Liste. Ein Bergbaulaser hat nach seinen Modi eine Zeile **„Laser"** mit seinen eigenen Werten, die ebenfalls nicht von der Qualität abhängen: „Mindestleistung" sagt, auf welchen Anteil seiner vollen Leistung du ihn herunterregeln kannst (etwa „10 %"), danach folgen seine Modifikatoren als Änderung, etwa „Instabilität +10 %", „Optimales Ladefenster +60 %", „Optimale Laderate +20 %", „Widerstand -30 %" und „Inertes Material -40 %"; ein Wert, den die Spieldateien nicht nennen, fehlt. Ein Modus, für den der Katalog keine Werte nennt, steht mit „kein Wert im Katalog" da. Kennt der Katalog keine Werte je Modus, bleibt es beim einen Grundwert. Ein Modus, der Projektile verschießt, zeigt dahinter seine Grundwerte aus dem P4K-Katalog: **„Alpha“** (der Schaden eines Schusses), **„DPS“** (der rechnerische Schaden je Sekunde bei Dauerfeuer) und **„Flugweite“** in Metern. Ein Tooltip sagt, dass es Grundwerte ohne Zutat-Qualität sind.

**Werte bei den gewählten Qualitäten.** Über den Zutatengruppen steht ein Block, der alle Zutaten zusammenrechnet: Er zeigt je Wert den Grundwert und den Wert bei den Qualitäten, die du an den Reglern eingestellt hast, bei Waffen dazu Alpha und DPS je Feuermodus. Eine Zutat, deren Regler du nicht bewegt hast, zählt mit Qualität 500. Gerechnet wird nach derselben Formel wie in VerseKit, beide zeigen also dieselben Zahlen. Verlangt ein Rezept nur einige von mehreren Zutatengruppen, steht dort etwa „Wähle 1 von 3 Optionen.“, und jede dieser Gruppen hat einen Schalter **„Diese Option verwenden“**; bis du gewählt hast, steht bei den betroffenen Werten „erst Optionen wählen“. Eine optionale Zutat zählt erst, wenn du **„Optionale Zutat verwenden“** einschaltest. Lässt sich ein Wert nicht berechnen, steht dort der Grund, etwa „kein Grundwert bekannt“. Die Werte werden nach jeder Änderung neu gerechnet, ohne dass die Seite neu lädt.

### Alle Baupläne entfernen

Über **„Alle löschen …"** im Drei-Punkte-Menü (⋯) entfernst du nach einer Sicherheitsabfrage („Alle Blueprints entfernen") **alle** deine Baupläne auf einmal — etwa, um nach einem Spiel-Wipe neu zu importieren. Standard-Baupläne bleiben erhalten. Das lässt sich nicht rückgängig machen.

### Craftbarkeit aus dem eigenen Lager

Zu jedem Bauplan zeigt die Seite, ob und **wie oft** du ihn gerade aus deinem eigenen „Mein Lager“-Bestand craften kannst, welche **Output-Stats** die Qualität deiner gelagerten Materialien dabei liefern würde und welches **Material knapp ist**. Der Schalter **„Raffinerie einrechnen“** in der Werkzeugleiste (standardmäßig **aus**) zählt zusätzlich den Ertrag deiner offenen und laufenden Raffinerie-Aufträge mit; er behält seinen Zustand, wenn die Liste nach Hinzufügen, Import oder Entfernen aktualisiert wird. Beide Einstellungen — „Raffinerie einrechnen“ und der Schalter **„Alle · Craftbar“** — werden zudem **pro Browser gemerkt** und sind beim nächsten Öffnen wieder so gesetzt.

**Status-Punkt und Anzahl je Listenzeile.** In der Bauplan-Liste (links) zeigt jede Zeile vorne einen Punkt und rechts eine Anzahl; beides folgt dem Raffinerie-Schalter, und der Tooltip nennt den Zustand:

- **grüner Punkt, „3×“** — **Craftbar**, und zwar bis zu 3-mal aus deinem aktuellen Bestand.
- **heller Punkt in der Akzentfarbe, „3×“** — **Craftbar mit Einschränkung**: craftbar nur dank (oder öfter dank) der eingerechneten Raffinerie, oder das Rezept enthält Item-Zutaten, die nicht bewertet werden.
- **grauer Punkt, „–“** — **Nicht craftbar** (mindestens ein Material reicht nicht) oder **Nicht bewertbar** (kein Rezept oder keine bewertbaren Material-Zutaten, z. B. ein Bauplan aus craftbaren Unterbaugruppen).

**Im Detailbereich** steht oben eine **Kennzahl**: die Anzahl („3×“) mit „Craftbar“ bzw. „Nicht craftbar“, darunter **„limitiert durch <Material>“** — alle Materialien, die deine craftbare Stückzahl gerade nach oben begrenzen, durch Komma getrennt — und, wenn zutreffend, „Raffinerie eingerechnet“, „nur dank Raffinerie“ oder „Enthält ITEM-Zutaten (nicht bewertet).“. Die Kennzahl hat einen grünen Rand, wenn du craften kannst, einen Rand in der Akzentfarbe bei einer Einschränkung und einen grauen sonst. Darunter folgt die Tabelle **„Zutaten“** mit **Material · Bedarf · Vorrat · Qualität**: der Bedarf für **ein** Craften, dein passender Vorrat (knappe und limitierende Materialien sind hervorgehoben; ist ein Material zu knapp, steht darunter, wie viel fehlt — „fehlt 2 SCU“) und die Qualität deines Vorrats als Balken von 0 bis 1000 mit Zahl. Mengen stehen in SCU oder, bei Stück-Materialien, in Stück.

Musst du nur einen Teil der Zutatengruppen füllen (etwa zwei von drei), zählen die Gruppen, die dein Lager am besten abdeckt; Kennzahl, Tabelle und Fehlmengen nennen dann nur deren Materialien. Optionale Zutaten zählen nie mit.

Bewertet werden Material-Zutaten sowie handabgebaute **Stück-Zutaten** (z. B. Hadanite oder Beradom): Sie werden an das passende Material gekoppelt und in ganzen Stück mitgezählt, gegebenenfalls als limitierendes Material. Craftbare Unterbaugruppen bleiben **„nicht bewertet“**. Die Berechnung läuft im Hintergrund, sodass auch große Sammlungen flüssig laden, und sie greift ausschließlich auf **deine eigenen** Daten zu.

### Standard-Baupläne

Ein kleiner Satz Crafting-Baupläne ist auf jedem Star-Citizen-Account von Anfang an freigeschaltet (Starter-Pistole, -Gewehr, deren Magazine und die Field-Recon-Suit-Teile). Diese tauchen in keinem Import auf, also vergibt das Basetool sie automatisch an **jeden** Nutzer. Solche Standard-Baupläne kannst du **nicht entfernen** (das Papierkorb-Symbol im Detailbereich fehlt).

### Protokoll

Jede Änderung an Bauplänen wird protokolliert: hinzufügen (auch mehrere auf einmal), Erwerbsdatum oder Notiz ändern, entfernen, alle entfernen, Import, die globale Freigabe und die Vergabe der Standard-Baupläne — egal ob über die Web-Oberfläche oder die App. Der Text einer Notiz wird dabei nie mitgeschrieben, nur dass sie sich geändert hat.

## Meine Blaupausen allen zur Verfügung stellen

Standardmäßig zählen deine Baupläne in den Verfügbarkeitsansichten ([Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit) und Abdeckung bei [Item-Aufträgen](Warenauftraege)) **nur für die Org-Einheiten, in denen du Mitglied bist**.

Auf deinem [Profil](Erste-Schritte#dein-profil) kannst du in der Karte **„Blaupausen-Verfügbarkeit"** den Schalter **„Meine Blaupausen allen zur Verfügung stellen"** aktivieren (standardmäßig **aus**). Dann zählst du in beiden Ansichten für **jede** Org-Einheit — so kann z. B. ein Staffel-Bauplan die Abdeckung eines SK-Auftrags über Org-Einheits-Grenzen hinweg erfüllen.

- Es ist eine reine **Opt-in**-Freigabe; ändert nichts, solange du sie nicht einschaltest.
- Sie weitet nur aus, **wessen** Baupläne gezählt werden — **nicht**, wer die Ansichten öffnen darf. Niemand bekommt dadurch Bearbeitungsrechte an deinen Bauplänen.
- Sichtbar bist du dort nur mit deinem **Anzeigenamen**. Wer ausschließlich über diese Freigabe (also nicht als Mitglied der Einheit) erscheint, wird mit einem dezenten Hinweis „kein Einheitsmitglied“ markiert.

## Wer hat Zugriff auf meine Einträge?

| Wer | Zugriff |
|:----|:--------|
| Du selbst | volle Verwaltung deiner Items und Baupläne |
| Andere Mitglieder / Offiziere / Leitung | **kein** Zugriff auf deine privaten Einträge |

Als **Besitzer** siehst und bearbeitest du deine eigenen Einträge immer, unabhängig von der Org-Einheit, auf die sie gebucht sind — auch nach einem Wechsel der aktiven Org-Einheit.

Die maßgebliche Rechte-Übersicht steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in <https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md>. Bei Abweichungen zählt immer der Code.

## Stammdaten

Die verfügbaren Orte für Items sind die aktiven **Lagerorte** des Basetools, dazu jeder Ort, an dem du schon einen Eintrag hast. Ein bestehender Eintrag bleibt daher bearbeitbar, auch wenn sein Ort sonst nicht mehr angeboten wird.

## Hinweis zu parallelen Änderungen

Jeder Schreibvorgang trägt eine Version mit. Bearbeitet jemand denselben Eintrag gleichzeitig, erscheint der Hinweis **„Konflikt: Jemand war schneller"** — lade über **„Aktuelle Werte laden"** den aktuellen Stand und versuche es erneut.

## Wiki-Angaben zu Bauplänen

Die Rezeptansicht zeigt verfügbare Angaben zur Freischaltung durch Missionen,
zu alternativen Zutaten und Qualitätsstufen mit Quelle und Spielstand.
Fehlende oder nicht geladene Angaben werden von bestätigten leeren Abschnitten unterschieden.
Nach einem Katalogabgleich wird ein geöffnetes Rezept aktualisiert; deine gespeicherten
Baupläne und Notizen bleiben erhalten.

Manche Baupläne haben Werte, die für das **ganze Rezept** gelten statt für einen einzelnen Slot.
Die Rezeptansicht zeigt sie im Block **„Ganzes Rezept"**; sie ändern nicht, welche Qualität ein
einzelner Slot braucht.
