# Materialbörse

`/materialboerse` — ein zentraler, für **alle Mitglieder** sichtbarer Marktplatz für Materialien, die jemand zum Tausch freigibt. Die Börse zeigt nur, **wer welches Material in welcher Qualität und Menge** anbietet. Verhandlung und Übergabe laufen anschließend **direkt zwischen den Spielern** — die Börse bringt nur Angebot und Interesse zusammen.

Anders als das [Lager](Lager) ist die Börse **organisationsweit**: du siehst Angebote aus allen Staffeln und Spezialkommandos, nicht nur aus deiner eigenen Org-Einheit.

> **Zwei bewusste Grenzen:** Der **Standort** eines Postens (und ein Übergabeort) wird **nie** an die Börse übertragen — das besprecht ihr selbst. Und die **Namen der Interessenten** sieht ausschließlich der Anbieter des jeweiligen Angebots; alle anderen sehen nur die Anzahl.

## Wie ein Angebot entsteht — Freigabe im Lager

Ein Angebot entsteht aus einem deiner eigenen **Lager**-Posten:

1. Öffne **[Mein Lager](Lager)** (`/inventory/my`) und klappe den Stapel des Materials auf.
2. In der Zeile eines Eintrags setzt du den Haken **„Für Börse freigeben"**.
3. Es öffnet sich der **Bemerkung-Dialog**: eine kleine Fakten-Leiste (Material · Qualität · Menge) und ein Textfeld für deine **Bemerkung** — beschreibe hier in **Markdown**, was du im Gegenzug suchst (max. 20.000 Zeichen; ein Zähler zeigt die verbleibende Länge). Nach dem Freigeben erscheint der Posten **sofort** in der Börse.
4. Entfernst du den Haken wieder, wird der Posten von der Börse genommen (nach einer kurzen Rückfrage). Der Eintrag im Lager bleibt unverändert.

Alternativ öffnest du denselben Dialog direkt in der Börse über die Schaltfläche **„Material anbieten"**. Dort legst du zuerst mit dem Umschalter **Material / Item** fest, welche Art von Posten du anbieten willst (Standard: Material) — die Auswahlliste zeigt dann nur deine freigebbaren **Material**- bzw. **Item**-Lagerposten — und suchst darin den passenden Posten heraus. Die Auswahlliste klappt erst auf, wenn du in das Feld klickst oder tippst; ein Wechsel der Art setzt eine bereits getroffene Auswahl zurück.

Material, Qualität und Menge werden **live aus dem Lager-Posten** gelesen — das Angebot zeigt also immer den aktuellen Stand. Freigeben verschiebt **keinen** Bestand; es ist ein reines Signal „das biete ich an".

## Items anbieten

Neben Materialien lassen sich auch **Items** (herstellbare Gegenstände, für die ein Bauplan existiert) anbieten — in zwei Varianten:

- **Aus Item-Lagerbestand** (analog zu Material): Hast du das Item als [Item-Bestand im Lager](Lager#materialien--items-zwei-ansichten), gibst du eine Item-Lagerzeile genauso frei wie eine Materialzeile — über den Haken „Für Börse freigeben" im Lager oder im Dialog **„Material anbieten"** mit dem Umschalter auf **Item**. Die angebotene **Stückzahl** ist an den Lagerbestand gekoppelt: höchstens so viel, wie die Zeile führt, und sie **schrumpft automatisch mit**, wenn du den Bestand ausbuchst oder umbuchst. Pro Item-Lagerzeile kann höchstens **ein** aktives Angebot laufen. Keine Qualität, kein Standort.
- **Frei angeboten** (auf Zuruf herstellbar): Über **„Item anbieten"** wählst du ein herstellbares Item aus dem Katalog und gibst eine **Stückzahl** frei an — ohne Lagerbezug, für „das kann ich dir craften". Hier sind mehrere Angebote desselben Items möglich.

Beide Varianten tragen wie Material-Angebote eine Markdown-Bemerkung, sind org-weit sichtbar und verschieben keinen Bestand.

## Die Börse (`/materialboerse`)

Die Börse ist eine **Master-Detail**-Ansicht: links eine schlanke, scanbare Liste der Angebote, rechts das vollständige Angebot mit Bemerkung und Interessenten. Auf schmalen Bildschirmen zeigt sie erst die Liste; ein Tippen öffnet das Detail mit einem **„Liste"**-Zurück-Knopf.

### Tabs

- **Alle Angebote** — jedes aktive Angebot der Organisation.
- **Meine Angebote** — nur deine eigenen.

Die Zahl neben dem Tab-Namen ist die jeweilige Gesamtanzahl (unabhängig von den Filtern).

### Suche, Filter & Sortierung

- **Suche** — nach Material **oder** Spieler.
- **Mindestqualität** (0–1000) und **Mindestmenge** (SCU).
- **Sortierung** — Qualität ↓ · Menge ↓ · Material A–Z · Neueste zuerst.

### Die Angebotsliste

Jede Zeile zeigt Material, Anbieter (mit Staffel-Kürzel), „Q {Qualität} · {Menge} SCU · vor …" und einen kleinen Interessenten-Zähler. Deine eigenen Angebote sind markiert.

### Das Detail

- **Titel** = Material, darunter **„von {Spieler}"** mit Staffel-Badge; bei einem eigenen Angebot der Marker **„Dein Angebot"**.
- **Fakten** — Qualität (reine Zahl), Menge (SCU) und wann freigegeben wurde. (Kein Standort, keine Kategorie.)
- **Bemerkung** — die vollständige Bemerkung des Anbieters, als formatierter Markdown-Text.
- **Interessenten** — für den Anbieter die Namensliste, für alle anderen nur die Anzahl.

## Interesse anmelden

Bei einem **fremden** Angebot klickst du **„Interesse anmelden"**. Damit trägst du dich als Interessent ein, sodass der Anbieter dich sehen und die Verhandlung aufnehmen kann. Der Knopf wechselt zu **„Interesse zurückziehen"** — du kannst dich also jederzeit wieder austragen. Für dein eigenes Angebot gibt es diesen Knopf nicht.

Sobald du Interesse anmeldest, erhält der Anbieter automatisch eine **[Benachrichtigung](Benachrichtigungen)** (mit deinem Namen und dem Material) — er muss die Börse dafür nicht ständig im Blick behalten. Ein bloßes Zurückziehen benachrichtigt niemanden; meldest du dich nach einem Zurückziehen erneut an, wird eine frische Benachrichtigung ausgelöst.

## Eigene Angebote verwalten

Bei deinem eigenen Angebot hast du zwei Aktionen:

- **Bemerkung bearbeiten** — öffnet denselben Dialog und aktualisiert deinen Tausch-Text.
- **Angebot deaktivieren** — nimmt das Angebot von der Börse (der zugehörige Lager-Haken „Für Börse freigeben" wird ebenfalls entfernt). Das Angebot ist danach nicht mehr öffentlich sichtbar.

## Anonymität & Datenschutz

- **Standort/Übergabeort** erscheinen **nirgends** in der Börse und werden auch technisch nie dorthin übertragen — sie bleiben allein in deinem Lager sichtbar.
- **Interessenten-Namen** sieht nur der Anbieter des jeweiligen Angebots. Für alle anderen bleibt es bei „N Interessenten" bzw. „Keine Interessenten".

## Live-Aktualisierung

Alles aktualisiert sich **ohne Neuladen**: Tab-Wechsel, Filter, Auswahl eines Angebots, Interesse an-/abmelden, Freigeben und Deaktivieren. Betrachten mehrere Mitglieder die Börse gleichzeitig, wird die Liste bei einer Änderung eines anderen (neues Angebot, deaktiviert, neues Interesse) automatisch nachgezogen.

## Wer darf was?

| Aktion | Gast | Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Börse ansehen (`/materialboerse`) | | x | x | x | x |
| Eigenen Lager-Posten freigeben / Bemerkung bearbeiten / deaktivieren | | x¹ | x¹ | x¹ | x¹ |
| Interesse an fremdem Angebot an-/abmelden | | x | x | x | x |
| Interessenten-Namen sehen | | nur Anbieter | nur Anbieter | nur Anbieter | nur Anbieter |

¹ Nur für **eigene** Angebote bzw. eigene Lager-Posten. Gäste (angemeldet, aber ohne Mitgliedsrolle) sehen die Börse nicht. Die maßgebliche Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) sowie in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Gut zu wissen

- Freigeben, Deaktivieren, Bemerkung-Bearbeiten sowie An- und Abmelden von Interesse werden im **[Administration](Administration)**-Audit-Log protokolliert (eigener „Materialbörse"-Tab). Es werden nur sachliche Angaben gespeichert — nie der Bemerkungstext, kein Name und kein Standort.
- Zeiten werden in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
- Bearbeitest du dieselbe Bemerkung parallel zu jemand anderem, erscheint ein Konflikt-Hinweis mit der Bitte, neu zu laden.
