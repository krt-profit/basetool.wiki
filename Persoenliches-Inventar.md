# Persönliches Inventar

Menü → deine Nutzerzeile → *Persönlich* → **Mein Inventar** — deine **private** Ablage. Anders als das [Lager](Lager) (das den Bestand einer Org-Einheit verwaltet) ist das persönliche Inventar nur für dich sichtbar. Die Seite **„Persönliches Inventar"** hat zwei Tabs: **Items** und **Blueprints**.

## Items

Deine private Item-Liste, z. B. Komponenten, Waffen, Rüstungen.

- **Spalten:** Bezeichnung, Standort (mit Stadt-/Stations-Marker), Menge, Notiz, Aktionen.
- **Anlegen / Bearbeiten** — über **„Eintrag anlegen"** bzw. **„Bearbeiten"** öffnet sich ein Fenster mit **Bezeichnung**, **Standort** (Tippsuche „Stadt oder Raumstation suchen..."; Pflichtfeld), **Menge** und optionaler **Notiz**.
- **Löschen** — pro Zeile in der Aktionen-Spalte; eine Sicherheitsabfrage nennt den Eintrag.
- **Suchen** — Freitext-Filter oben (über Name und Notiz). Ist nichts (mehr) da, zeigt die Seite einen Leerzustand statt einer leeren Tabelle.

## Blueprints

Hier führst du deine **ingame freigeschalteten Crafting-Baupläne**: Tab **Blueprints** bzw. Menü → deine Nutzerzeile → *Persönlich* → **Meine Blueprints**.

Die Seite ist eine **Master-Detail-Ansicht**: links eine filterbare Liste deiner Baupläne (das Suchfeld filtert sofort), rechts ein Detailbereich. Die Liste ist **nicht** begrenzt — es werden alle deine Baupläne geladen, sodass die Anzahl stimmt und die Suche den vollständigen Bestand durchsucht. Der ausgewählte Bauplan steht in der Adresse, du kannst den Link also teilen oder als Lesezeichen ablegen; mit ↑/↓/Pos1/Ende wechselst du die Auswahl. Auf schmalen Geräten klappt die Ansicht auf Liste → Detail mit Zurück-Button um.

### Baupläne hinzufügen

- **Tippsuche mit Mehrfachauswahl** — rund 1600 Produkte, daher kein einfaches Dropdown. Über **„Blueprints suchen"** gefundene Baupläne sammelst du als Chips unter **„Auswahl"** und fügst sie gebündelt über **„Hinzufügen"** hinzu (der Button bleibt deaktiviert, bis etwas vorgemerkt ist). Bereits vorhandene Baupläne sind in der Suche als **„Bereits vorhanden"** markiert.
- **„JSON importieren"** — du kannst einen JSON-Export importieren. Es werden fünf Quellen akzeptiert:
  - der **SCMDB-Log-Watcher**,
  - der **Basetool SC Extractor** (Desktop-Tool, siehe [Desktop-Extractor](Desktop-Extractor) und das Repo <https://github.com/krt-profit/basetool-sc-extractor>),
  - der **Profil-/Tracking-Export von scmdb.net** (nur freigeschaltete Baupläne werden übernommen; über den mitgelieferten Bauplan-Schlüssel/Tag werden Produkte auch dann zuverlässig erkannt, wenn der angezeigte Name abweicht),
  - ein blankes JSON-Array von Einträgen,
  - das **Austauschformat verbundener Anwendungen** (`basetool.blueprints`), in dem VerseKit und der SC Extractor mit Version 2.10.0 ihre Dateien speichern. Gelesen wird die Formatversion 1.x; eine Datei einer neueren Hauptversion (etwa 2.0) lehnt der Import mit einer Fehlermeldung ab.

  Der SCMDB-Log-Watcher und der Basetool SC Extractor lesen die ingame-Meldung „Received Blueprint: <Name>“ aus und schreiben sie in den Export; der Import gleicht die Namen gegen die Bauplan-Datenbank ab.

  Lehnt der Import eine Datei ab, nennt die Fehlermeldung den Grund: die Datei ist leer, größer als 8 MB, kein JSON, enthält keine Blueprint-Liste oder mehr als 20 000 verschiedene Blueprints, ist keine gültige `basetool.blueprints`-Datei (höchstens 2000 Einträge, jeder mit Bezug) oder hat eine andere Formatversion als 1.x.

  **Deutscher Spielclient:** Der Name wird genau so übernommen, wie das Spiel ihn schreibt — ein deutscher Client benennt Munition abweichend, etwa „S71 Rifle Magazine (30 Schuss)“ statt „(30 cap)“. Diese Schreibweisen sind hinterlegt und werden direkt erkannt. Taucht doch einmal eine unbekannte Variante auf (z. B. bei brandneuer Munition), landet sie nicht als Fehler, sondern als **Vorschlag mit dem richtigen Produkt an erster Stelle** — einmal bestätigen genügt, danach ist die Zuordnung dauerhaft gelernt.
  **Sprachpakete mit Klassen-Kürzeln:** Pakete wie StarStrings oder das deutsche Sprachpaket schreiben Klasse, Größe und Grad in den Namen, etwa „Sth/2/C Cirrus“, „[STH-S2-C] Cirrus“ oder „Cirrus (S2 C Stealth)“, wo das Spiel selbst nur „Cirrus“ sagt. Der Import erkennt diese Kürzel und ordnet solche Zeilen dem Produkt ohne Kürzel direkt zu.

- **„SC Extractor laden“** — direkt neben „JSON importieren“ führt dich ein Knopf zum **neuesten Release** des Basetool SC Extractor auf GitHub. Wenn du das Desktop-Tool noch nicht hast, musst du also nicht danach suchen. Der Link öffnet sich in einem neuen Tab — deine Bauplan-Liste und eine offene Auswahl bleiben stehen.

### Import-Vorschau

Die **„Import-Vorschau"** ordnet jeden Namen einer von vier Gruppen zu:

- **Automatisch zugeordnet** (exakter Treffer oder eine früher gelernte Zuordnung),
- **Vorschläge (bestätigen)** (unscharfe Treffer zum Bestätigen),
- **Nicht zugeordnet** (manuell auflösen),
- **Bereits vorhanden**.

**Häkchen = tatsächlicher Import.** Jede importierbare Zeile trägt ein Häkchen, und ein angehaktes Häkchen ist immer schon dem **besten Treffer** zugeordnet — genau dem Produkt, das in der Zeile angezeigt wird. Automatisch zugeordnete und über Alias erkannte Zeilen sind von vornherein angehakt; bei einem Vorschlag wird der oberste (beste) Treffer vorausgewählt und die Zeile angehakt. So entspricht das Häkchen immer dem, was beim Anwenden wirklich übernommen wird: ist es gesetzt, gibt es einen aufgelösten Treffer. Willst du einen anderen Treffer übernehmen, wähle ihn über die Vorschläge oder die Tippsuche der Zeile aus (das Häkchen bleibt gesetzt und zeigt nun auf das neue Produkt); willst du die Zeile überspringen, entferne einfach das Häkchen. Nicht zugeordnete Zeilen bleiben so lange unangehakt, bis du selbst ein Produkt zuweist.

Bestätigte Zuordnungen werden als **Alias gelernt**, sodass künftige Importe besser treffen. In der Vorschau kannst du je Zeile suchen/Notizen setzen und mit **„Alle auswählen"**, **„Auswahl aufheben"** und **„Anwenden"** steuern, was übernommen wird („Alle auswählen" hakt nur Zeilen an, die wirklich einen aufgelösten Treffer haben). Nach dem Import meldet ein Hinweis, wie viele Einträge hinzugefügt, aktualisiert oder übersprungen und wie viele Aliase gelernt wurden.

### Detailbereich

Der Detailbereich zeigt Produktname, **„Erhalten am"** (in deiner Lokalzeit), die **Herkunft** (von Hand hinzugefügt, Datei-Import, Standard-Blueprint, aus dem Spiel-Log einer verbundenen Anwendung oder „Andere Quelle", wenn eine Anwendung keinen oder einen unbekannten Weg nennt — bei einer Anwendung mit deren Namen aus dem Verzeichnis der [Verbundenen Anwendungen](Verbundene-Anwendungen), etwa „Herkunft: Spiel-Log über VerseKit"; ist die Anwendung dort nicht mehr eingetragen, steht stattdessen ihre technische Kennung, etwa „über versekit"; Einträge von vor September 2026 haben keine), eine Notiz (**„Notiz bearbeiten"**) und **„Entfernen"** sowie unter **„Zutaten & Stat-Beitrag nach Zutat-Qualität"** die Zutaten mit einem Qualitäts-Regler je Zutatengruppe (nur Anzeige, wird nicht gespeichert).

### Alle Baupläne entfernen

Über **„Alle löschen"** entfernst du nach einer Sicherheitsabfrage **alle** deine Baupläne auf einmal — etwa, um nach einem Spiel-Wipe neu zu importieren. Standard-Baupläne bleiben erhalten. Das lässt sich nicht rückgängig machen.

### Craftbarkeit aus dem eigenen Lager

Zu jedem Bauplan zeigt die Seite, ob und **wie oft** du ihn gerade aus deinem eigenen „Mein Lager“-Bestand craften kannst, welche **Output-Stats** die Qualität deiner gelagerten Materialien dabei liefern würde und welches **Material fehlt** (mit Bedarf, Bestand und Fehlmenge). Ein Schalter **„Raffinerie-Ertrag einrechnen“** (standardmäßig **aus**) zählt zusätzlich den Ertrag deiner offenen und laufenden Raffinerie-Aufträge mit; der Schalter behält seinen Zustand, wenn die Liste nach Hinzufügen, Import oder Entfernen aktualisiert wird. Beide Schalter — Raffinerie-Ertrag und der Filter **„Nur craftbare anzeigen"** — werden zudem **pro Browser gemerkt** und sind beim nächsten Öffnen wieder so gesetzt.

**Craftbarkeits-Badge je Listenzeile.** Direkt in der Bauplan-Liste (links) trägt jede Zeile am rechten Rand ein kleines Status-Badge, das den Schalter-Zustand widerspiegelt:

- **×N** — der Bauplan ist craftbar, und zwar bis zu N-mal aus deinem aktuellen Bestand.
- **„fehlt“** — du hast die Zutaten gerade nicht (mindestens ein Material fehlt).
- **„–“** — keine Bewertung möglich, etwa wenn das Rezept keine bewertbaren Material-Zutaten hat (z. B. ein Bauplan aus craftbaren Unterbaugruppen).

Steht der Raffinerie-Schalter auf **ein** und wird der Bauplan **erst dadurch** (oder häufiger) craftbar, bekommt das Badge einen **„nur dank Raffinerie“-Marker** — ein Hinweis darauf, dass die Craftbarkeit ohne den eingerechneten Raffinerie-Ertrag nicht (oder nicht so oft) gegeben wäre. Im Detailbereich nennt die Craftbarkeit zusätzlich das **limitierende Material**, also dasjenige, das deine craftbare Stückzahl gerade nach oben begrenzt.

Bewertet werden Material-Zutaten sowie handabgebaute **Stück-Zutaten** (z. B. Hadanite oder Beradom): Sie werden an das passende Material gekoppelt und in ganzen Stück mitgezählt, gegebenenfalls als limitierendes Material. Craftbare Unterbaugruppen bleiben **„nicht bewertet“**. Die Berechnung läuft im Hintergrund, sodass auch große Sammlungen flüssig laden, und sie greift ausschließlich auf **deine eigenen** Daten zu.

### Standard-Baupläne

Ein kleiner Satz Crafting-Baupläne ist auf jedem Star-Citizen-Account von Anfang an freigeschaltet (Starter-Pistole, -Gewehr, deren Magazine und die Field-Recon-Suit-Teile). Diese tauchen in keinem Import auf, also vergibt das Basetool sie automatisch an **jeden** Nutzer. Solche Standard-Baupläne kannst du **nicht entfernen** (das Lösch-Symbol fehlt). Welche Produkte dazugehören, pflegt der Admin unter [Administration](Administration) → *Standard-Blueprints*.

> Die zentrale, gesyncte Bauplan-Datenbank (welche Zutat welchen Stat liefert) pflegt der Admin unter [Administration](Administration) — das ist getrennt von deiner persönlichen Liste „freigeschalteter“ Baupläne hier.

### Protokoll

Jede Änderung an Bauplänen wird im **[Audit-Log](Administration)** festgehalten, das nur Admins sehen: hinzufügen (auch mehrere auf einmal), Erwerbsdatum oder Notiz ändern, entfernen, alle entfernen, Import, die globale Freigabe und die Standard-Baupläne samt ihrer Vergabe — egal ob über die Web-Oberfläche, die App oder durch einen Admin. Der Text einer Notiz wird dabei nie mitgeschrieben, nur dass sie sich geändert hat.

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
| Admin | kann unter Administration → *Persönliche Inventare* bzw. *Pers. Blueprints (Admin)* das Inventar und die Baupläne jedes Mitglieds ansehen/pflegen (z. B. wenn ein Mitglied offline ist) — siehe [Administration](Administration) |

Als **Besitzer** siehst und bearbeitest du deine eigenen Einträge immer, unabhängig von der Org-Einheit, auf die sie gebucht sind — auch nach einem Wechsel der aktiven Org-Einheit.

### Admin: fremde Blueprints verwalten

Über [Administration](Administration) → *Pers. Blueprints (Admin)* erreicht der Admin die Ansicht **„Admin: Blueprints"** („Verwaltung fremder Blueprints"). Dort wählt er zunächst ein **Mitglied** aus einer Liste; danach sieht er dessen Bauplan-Liste (Produkt, „Erhalten am“, Notiz) und kann sie an dessen Stelle pflegen — etwa wenn das Mitglied offline ist:

- **Baupläne hinzufügen** über dieselbe Tippsuche mit Mehrfachauswahl wie in deiner eigenen Liste,
- **JSON importieren** (gleiche Import-Vorschau wie oben),
- eine **Notiz bearbeiten** und einen **Bauplan entfernen** (Standard-Baupläne bleiben auch hier unentfernbar).

Das ist die Admin-Variante deiner eigenen Blueprint-Verwaltung; reguläre Mitglieder, Offiziere oder die Leitung haben **keinen** Zugriff auf fremde persönliche Baupläne.

Die maßgebliche Rechte-Übersicht steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in <https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md>. Bei Abweichungen zählt immer der Code.

## Stammdaten

Die verfügbaren Orte (Städte / Stationen) für Items kommen aus den UEX-Stammdaten — siehe [Administration](Administration).

## Hinweis zu parallelen Änderungen

Jeder Schreibvorgang trägt eine Version mit. Bearbeitet jemand denselben Eintrag gleichzeitig, erscheint der Hinweis **„Konflikt: Jemand war schneller"** — lade über **„Aktuelle Werte laden"** den aktuellen Stand und versuche es erneut.
