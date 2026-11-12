# Materialbörse

Menü → *Handel* → **Materialbörse** — ein zentraler, für **alle Mitglieder** sichtbarer Marktplatz für Materialien, die jemand zum Tausch freigibt. Die Börse zeigt nur, **wer welches Material in welcher Qualität und Menge** anbietet. Verhandlung und Übergabe laufen anschließend **direkt zwischen den Spielern** — die Börse bringt nur Angebot und Interesse zusammen.

Anders als das [Lager](Lager) ist die Börse **organisationsweit**: du siehst Angebote und Gesuche aus allen Staffeln und Spezialkommandos, nicht nur aus deiner eigenen Org-Einheit.

Die Börse hat **zwei Richtungen**:

- **Angebote** — du gibst eigenen Bestand zum Tausch frei („das biete ich an").
- **Gesuche** — du stellst ein, was du **suchst** („das brauche ich"), und andere melden sich, wenn sie liefern können.

Beide leben auf **derselben Seite**: über die Tabs **„Angebote"** und **„Gesuche"** wechselst du zwischen den beiden Richtungen. Oben rechts gibt es genau **eine** Schaltfläche zum Erstellen, die zum Tab passt: **„Angebot erstellen"** öffnet ein kleines Menü mit **„Material anbieten"** und **„Item anbieten"**, auf dem Tab Gesuche heißt sie **„Gesuch erstellen"** mit **„Material suchen"** und **„Item suchen"**.

> **Zwei bewusste Grenzen:** Der **Standort** eines Postens (und ein Übergabeort) wird **nie** an die Börse übertragen — das besprecht ihr selbst. Und die **Namen der Interessenten** (bei Angeboten) bzw. der **Lieferanten** (bei Gesuchen) sieht ausschließlich der jeweilige Ersteller; alle anderen sehen nur die Anzahl.

## Wie ein Angebot entsteht — Freigabe im Lager

Ein Angebot entsteht aus einem deiner eigenen **Lager**-Posten:

1. Öffne **[Mein Lager](Lager)** und klappe den Stapel des Materials auf.
2. In der Zeile eines Eintrags setzt du den Haken **„Für Börse freigeben"**.
3. Es öffnet sich der Dialog **„Material für die Börse freigeben"**: eine kleine Fakten-Leiste (Material · Qualität · Menge), das Feld **„Menge anbieten"** (vorbelegt mit dem ganzen Bestand, „max. … verfügbar"; über **„Alles"** springst du zurück auf den vollen Bestand) und ein Textfeld für deine **Bemerkung** — beschreibe hier in **Markdown**, was du im Gegenzug suchst (max. 20.000 Zeichen; ein Zähler zeigt die Länge). Nach **„Freigeben"** erscheint der Posten **sofort** in der Börse.
4. Entfernst du den Haken wieder, wird der Posten von der Börse genommen (nach einer kurzen Rückfrage). Der Eintrag im Lager bleibt unverändert.

Alternativ öffnest du denselben Dialog direkt in der Börse über **„Angebot erstellen" → „Material anbieten"**. Dort legst du zuerst mit dem Umschalter **Material / Item** fest, welche Art von Posten du anbieten willst (Standard: Material) — die Auswahlliste zeigt dann nur deine freigebbaren **Material**- bzw. **Item**-Lagerposten — und suchst darin den passenden Posten heraus. Die Auswahlliste klappt erst auf, wenn du in das Feld klickst oder tippst; ein Wechsel der Art setzt eine bereits getroffene Auswahl zurück.

Du kannst also auch nur einen **Teil** des Bestands anbieten. Die angebotene Menge darf den Lagerbestand nie übersteigen: Sinkt der Bestand (Ausbuchen, Umbuchen, Übergabe, Produktion), schrumpft das Angebot automatisch mit. Verschwindet der Lager-Posten ganz — weil du alles ausbuchst oder umbuchst, das Lager geleert oder ein Konto gelöscht wird —, verschwindet auch das Angebot. Steigt der Bestand später wieder, wächst das Angebot **nicht** von selbst mit. Material und Qualität kommen immer aus dem Lager-Posten. Freigeben verschiebt **keinen** Bestand; es ist ein reines Signal „das biete ich an".

## Items anbieten

Neben Materialien lassen sich auch **Items** anbieten — alles, was das [Lager](Lager) als Item bucht: Items mit Bauplan ebenso wie Waffen, Rüstung, Schiffskomponenten, Comp-Boards, Keycards oder Loot ohne Bauplan. Kleinkram wie Magazine, Munition, Pens, Essen und Trinken gibt es nur, wenn ein Bauplan ihn herstellt. Es gibt zwei Varianten:

- **Aus Item-Lagerbestand** (analog zu Material): Hast du das Item als [Item-Bestand im Lager](Lager#materialien--items-zwei-ansichten), gibst du eine Item-Lagerzeile genauso frei wie eine Materialzeile — über den Haken „Für Börse freigeben" im Lager oder über **„Angebot erstellen" → „Material anbieten"** mit dem Umschalter auf **Item**. Die angebotene **Stückzahl** ist an den Lagerbestand gekoppelt: höchstens so viel, wie die Zeile führt, und sie **schrumpft automatisch mit**, wenn du den Bestand ausbuchst oder umbuchst. Pro Item-Lagerzeile kann höchstens **ein** aktives Angebot laufen. Keine Qualität, kein Standort.
- **Frei angeboten** (ohne Lagerbezug): Über **„Angebot erstellen" → „Item anbieten"** (Dialog „Item für die Börse freigeben") wählst du ein Item aus dem Katalog und gibst eine **Menge (Stück)** frei an — etwa für „das kann ich dir craften" oder „das besorge ich dir". Die Auswahl zeigt alle Items, die das Lager bucht, alphabetisch. Hier sind mehrere Angebote desselben Items möglich.

Beide Varianten tragen wie Material-Angebote eine Markdown-Bemerkung, sind org-weit sichtbar und verschieben keinen Bestand.

## Die Börse

Die Börse ist eine **Master-Detail**-Ansicht: links eine schlanke, scanbare Liste der Angebote, rechts das vollständige Angebot mit Bemerkung und Interessenten. Auf schmalen Bildschirmen zeigt sie erst die Liste; ein Tippen öffnet das Detail mit einem **„Liste"**-Zurück-Knopf.

### Tabs und „Alle · Meine"

- **Angebote** — die Angebote der Organisation.
- **Gesuche** — die Gesuche der Organisation.

Die Zahl im Tab ist die jeweilige Gesamtanzahl (unabhängig von den Filtern). Darunter wählst du in der Werkzeugleiste mit dem Umschalter **„Alle · Meine"**, ob du alle Einträge oder nur deine eigenen siehst — ebenfalls mit Zahlen. „Meine" auf dem Tab Gesuche zeigt also deine eigenen Gesuche.

Die gewählte Ansicht steht auch in der Adresszeile (z. B. `?view=requests&scope=mine` für deine eigenen Gesuche) — du kannst sie als Lesezeichen speichern oder verlinken. Ältere Links auf die Börse funktionieren weiter.

### Suche, Filter & Sortierung

- **Suche** — immer sichtbar; nach Material **oder** Spieler (bei Gesuchen auch nach Item).
- **Filter** — öffnet ein kleines Fenster mit **Min. Qualität** (0–1000), **Min. Menge** und **Ohne gestohlene** (blendet Angebote aus, deren Bestand als [„gestohlen"](Lager#markierung-gestohlen) markiert ist; nur bei Angeboten). Die Zahl am Knopf sagt, wie viele Filter aktiv sind.
- Jeder aktive Filter erscheint als **Chip** unter der Werkzeugleiste; ein Klick auf das ✕ des Chips entfernt ihn, **„Alle zurücksetzen"** entfernt alle.
- **Sortieren** — das kleine Menü rechts: Qualität ↓ · Menge ↓ · Name A–Z · Neueste zuerst.

Die Liste filtert sofort, einen „Filtern"-Knopf gibt es nicht. Tab, „Alle · Meine" sowie Mindestqualität, Mindestmenge, „Ohne gestohlene" und Sortierung (für Angebote und Gesuche getrennt) werden **pro Browser gemerkt** und beim nächsten Öffnen der Börse automatisch wiederhergestellt; das Suchfeld startet bewusst leer.

### Die Angebotsliste

Jede Zeile zeigt Material, Anbieter (mit Staffel-Kürzel), rechts „Q {Qualität}" und die Menge. Deine eigenen Angebote sind markiert, gestohlene Ware trägt den roten Chip „Gestohlen" — auch im Detail und in der Freigabe-Auswahl.

Bei einem **Item** zeigt die Zeile neben dem Namen dieselben Chips wie das [Lager](Lager): eine Schiffskomponente ihren Typ, Größe und Grad sowie ihre Klasse, z. B. `FR-66 [SCHILD] [S1 · A] [MILITÄR]`, jedes andere Item seine Kategorie. So siehst du, welche Variante angeboten wird. Dieselben Chips stehen im Detail und bei den Gesuchen.

### Das Detail

- **Titel** = Material, darunter **„von {Spieler}"** mit Staffel-Badge, **„Freigegeben vor …"** und bei einem eigenen Angebot der Marker **„Dein Angebot"**.
- **Drei Kennzahlen** — Qualität (reine Zahl; bei einem Item steht dort „Art: Item"), Menge und **Interessenten** (Anzahl).
- **Bemerkung** — die vollständige Bemerkung des Anbieters, als formatierter Markdown-Text.
- **Interessenten** — für den Anbieter zusätzlich die Namensliste.
- Darunter die Aktion (**„Interesse anmelden"**) mit dem kleinen Hinweis, dass Standort und Übergabeort bewusst nicht angezeigt werden.

## Interesse anmelden

Bei einem **fremden** Angebot klickst du **„Interesse anmelden"**. Damit trägst du dich als Interessent ein, sodass der Anbieter dich sehen und die Verhandlung aufnehmen kann. Der Knopf wechselt zu **„Interesse zurückziehen"** — du kannst dich also jederzeit wieder austragen. Für dein eigenes Angebot gibt es diesen Knopf nicht.

Sobald du Interesse anmeldest, erhält der Anbieter automatisch eine **[Benachrichtigung](Benachrichtigungen)** (mit deinem Namen und dem Material) — er muss die Börse dafür nicht ständig im Blick behalten. Ein bloßes Zurückziehen benachrichtigt niemanden; meldest du dich nach einem Zurückziehen erneut an, wird eine frische Benachrichtigung ausgelöst.

## Eigene Angebote verwalten

Bei deinem eigenen Angebot hast du zwei Aktionen:

- **Angebot bearbeiten** — öffnet denselben Dialog; du änderst die angebotene Menge und deinen Tausch-Text.
- **Angebot deaktivieren** — nimmt das Angebot nach einer Rückfrage von der Börse (der zugehörige Lager-Haken „Für Börse freigeben" wird ebenfalls entfernt). Das Angebot ist danach nicht mehr öffentlich sichtbar.

## Gesuche — was du suchst

Ein **Gesuch** ist das Gegenstück zum Angebot: statt eigenen Bestand freizugeben, stellst du ein, **was du brauchst**. Ein Gesuch hat **keinen** Lagerbezug — du nennst Material oder Item, Menge und optional eine Wunschqualität direkt.

### Ein Gesuch einstellen

1. Öffne den Tab **„Gesuche"**. Die Schaltfläche oben heißt jetzt **„Gesuch erstellen"**.
2. Klick auf **„Gesuch erstellen"** und wähle **„Material suchen"** (für ein Material) oder **„Item suchen"** (für ein Item). Es öffnet sich der Gesuch-Dialog.
3. Wähle unter **„Was suchst du?"** mit dem Umschalter **Material / Item**, was du suchst, und such im Katalog den passenden Eintrag heraus (die Auswahlliste klappt erst auf, wenn du in das Feld klickst oder tippst). Anders als beim Anbieten aus dem Lager wählst du hier aus dem **Katalog** — nicht aus deinem Lager; bei Items stehen alle zur Wahl, die das Lager bucht.
4. Gib die gewünschte **Menge** an — in **SCU** bzw. **Stück**, je nach Material- bzw. Item-Typ.
5. Optional: eine **Mindestqualität** (0–1000). Diese kannst du sowohl bei Material- als auch bei Item-Gesuchen angeben — bei Items ist sie ein reiner Wunsch, da Items selbst keine Qualität tragen.
6. Schreibe eine **Beschreibung** in **Markdown** (max. 20.000 Zeichen) — z. B. was du im Gegenzug bietest.
7. **Veröffentlichen** — das Gesuch erscheint sofort in der Börse. Ein Gesuch verschiebt **keinen** Bestand; es ist ein reines Signal „das suche ich".

Du kannst dasselbe Material oder Item auch mehrfach als Gesuch einstellen.

### Die Gesuch-Liste & das Detail

Die Gesuche-Ansicht ist genauso aufgebaut wie die Angebote: links die Liste, rechts das Detail. Jede Zeile zeigt Material bzw. Item (ein Item mit denselben Chips wie bei den Angeboten), den **Suchenden** (mit Staffel-Kürzel), — falls gesetzt — die Mindestqualität („Q≥ …") und rechts die gewünschte Menge. Im Detail stehen **„gesucht von {Spieler}"** mit **„Gesucht vor …"**, drei Kennzahlen (Min. Qualität, Menge, Lieferanten), die formatierte Beschreibung und die **Lieferanten**.

### „Ich kann liefern"

Bei einem **fremden** Gesuch klickst du **„Ich kann liefern"**. Damit signalisierst du dem Suchenden, dass du das Gesuchte beschaffen kannst — er sieht dich und kann die Verhandlung aufnehmen. Der Knopf wechselt zu **„Eintrag zurückziehen"**. Für dein eigenes Gesuch gibt es diesen Knopf nicht.

Sobald du dich einträgst, erhält der Suchende automatisch eine **[Benachrichtigung](Benachrichtigungen)** (mit deinem Namen und dem gesuchten Material/Item). Wie bei den Angeboten sieht die **Namen der Lieferanten** nur der Suchende selbst; alle anderen sehen nur die Anzahl.

### Eigene Gesuche verwalten

Bei deinem eigenen Gesuch hast du zwei Aktionen:

- **Gesuch bearbeiten** — passt Menge, Mindestqualität und Beschreibung an (das gesuchte Material/Item selbst bleibt fest).
- **Gesuch zurückziehen** — nimmt das Gesuch nach einer Rückfrage von der Börse; es ist danach nicht mehr öffentlich sichtbar.

## Benachrichtigungen

Zieht der Anbieter ein Angebot zurück oder ist sein Bestand aufgebraucht, erfahren alle, die Interesse angemeldet haben, dass es nicht mehr verfügbar ist. Wird ein Gesuch zurückgezogen, erfahren es alle, die „Ich kann liefern“ gemeldet haben. Beide Arten kannst du unter Profil → Benachrichtigungen abbestellen (siehe [Benachrichtigungen](Benachrichtigungen)).

## Anonymität & Datenschutz

- **Standort/Übergabeort** erscheinen **nirgends** in der Börse und werden auch technisch nie dorthin übertragen — sie bleiben allein in deinem Lager sichtbar.
- **Interessenten-Namen** (Angebote) bzw. **Lieferanten-Namen** (Gesuche) sieht nur der Ersteller des jeweiligen Eintrags. Für alle anderen bleibt es bei „N Interessenten"/„N Lieferanten" bzw. „Keine".

## Live-Aktualisierung

Alles aktualisiert sich **ohne Neuladen**: Tab-Wechsel, „Alle · Meine", Filter, Sortierung, Auswahl eines Eintrags, Interesse/Lieferung an-/abmelden, Einstellen und Deaktivieren. Betrachten mehrere Mitglieder die Börse gleichzeitig, wird die jeweils sichtbare Liste bei einer Änderung eines anderen (neues Angebot oder Gesuch, deaktiviert, neues Interesse bzw. neuer Lieferant) automatisch nachgezogen.

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier |
|---|:-:|:-:|:-:|
| Börse ansehen | x | x | x |
| Eigenen Lager-Posten freigeben / Angebot bearbeiten / Angebot deaktivieren | x¹ | x¹ | x¹ |
| Interesse an fremdem Angebot an-/abmelden | x | x | x |
| Eigenes Gesuch einstellen / bearbeiten / zurückziehen | x¹ | x¹ | x¹ |
| „Ich kann liefern" bei fremdem Gesuch an-/abmelden | x | x | x |
| Interessenten- bzw. Lieferanten-Namen sehen | nur Ersteller | nur Ersteller | nur Ersteller |

¹ Nur für **eigene** Angebote/Gesuche bzw. eigene Lager-Posten. Die maßgebliche Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) sowie in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Gut zu wissen

- Alle Änderungen — Angebote (Freigeben, Deaktivieren, Bearbeiten, Interesse an-/abmelden) **und** Gesuche (Einstellen, Bearbeiten, Zurückziehen, „Ich kann liefern" an-/abmelden) — werden protokolliert. Das gilt auch, wenn eine Lagerbewegung ein Angebot kürzt („Angebot durch Bestandsänderung gekürzt") oder mitnimmt („Angebot durch Bestandsänderung entfernt"); der Eintrag nennt den Anlass, etwa Ausbuchung, Übergabe oder Produktion. Es werden nur sachliche Angaben gespeichert — nie der Bemerkungs-/Beschreibungstext, kein Name und kein Standort.
- Zeiten werden in UTC gespeichert und in deiner lokalen Zeit angezeigt.
- Bearbeitest du dasselbe Angebot parallel zu jemand anderem, erscheint der Hinweis „Konflikt: Jemand war schneller" — über „Aktuelle Werte laden" holst du den aktuellen Stand.
