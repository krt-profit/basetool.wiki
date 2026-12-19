# Bedarf & Spenden

Menü → *Handel* → **Beschaffung** → Reiter **Bedarf** und **Meine Spenden** — hier melden Einheiten, was ihnen fehlt, und Mitglieder sagen Materialspenden zu. Solange der Bereich **ausgeschaltet** ist, erscheint der Eintrag *Beschaffung* nicht im Menü.

Es geht um **Material, nicht um Geld**. Eine Spende bucht Bestand ins Lager der empfangenden Einheit, mehr nicht.

## Wer was darf

| Du bist … | Du kannst … |
| --- | --- |
| **Mitglied** | offene Bedarfe sehen, eine Spende anmelden (auch aus deinem eigenen Lager), eine unbestätigte Zusage zurückziehen, deine eigenen Spenden und Summen sehen |
| **Leiter oder Logistiker einer Einheit** | Bedarfe der Einheit melden, ändern, pausieren und zurückziehen; Zusagen bestätigen oder ablehnen; erhaltene Spenden erfassen; die Statistik deiner Einheit sehen |
| **Bereichsleitung, Organisationsleitung** | alle Bedarfe, alle Spenden mit Spender und die Statistik aller Einheiten sehen |

Welche Einheiten Bedarf melden und welche Spenden annehmen dürfen, ist je Einheit festgelegt; keine Einheit ist fest eingetragen.

## Bedarf

Ein Bedarf nennt **ein Material oder ein Item**, die **Menge** (bei Stückware und Items ganze Zahlen), bei Material die **Qualitätsstufe** (ohne Angabe die Basisstufe), eine **Dringlichkeit** und optional einen Auftrag der Einheit, den der Bedarf speist. Material und Stufe lassen sich nachträglich nicht ändern — dafür meldest du einen neuen Bedarf.

Bei einem **Item** zeigen **Bedarf**, **Meine Spenden** und **Eingehende Spenden** neben dem Namen dieselben Chips wie das [Lager](Lager): eine Schiffskomponente ihren Typ, Größe und Grad sowie ihre Klasse, z. B. `FR-66 [SCHILD] [S1 · A] [MILITÄR]`, jedes andere Item seine Kategorie. So ist klar, welche Variante gebraucht oder gespendet wird.

Das **Item** wählst du beim Bedarf, beim Anmelden und beim Erfassen einer Spende über ein Suchfeld: Tippe den Namen, und die Liste zeigt die passenden Items — dieselben, die auch das [Lager](Lager#welche-items-das-lager-kennt) kennt. Mit dem Item-Feld leer wird nichts gespeichert; du bekommst den Hinweis „Wähle ein Item aus."

Den **Auftrag** wählst du beim Anlegen oder Bearbeiten aus einer Liste der offenen und laufenden Aufträge deiner Einheit. Ist ein verknüpfter Auftrag inzwischen abgeschlossen, bleibt die Verknüpfung beim Bearbeiten erhalten.

Ist ein Bedarf mit einem Auftrag verknüpft, sehen die Leitung und die Logistiker der Einheit unter dem Fortschritt, wie viel der Auftrag von diesem Material in dieser Qualität schon im Bestand hat, z. B. „Auftrag #42: 12,4 von 12,4 SCU im Bestand“. Reicht der Bestand für den Auftrag, erscheint **Auftrag gedeckt**. Das ist nur ein Hinweis: Bestand, der dem Auftrag per Umbuchung zugebucht wurde, zählt **nicht** als Spende und erhöht den Fortschritt des Bedarfs nicht. Ist das Material über den Auftrag schon da, senkst du die Menge des Bedarfs oder ziehst ihn zurück. Trage dafür keine Spende nach, sonst wird die Ware doppelt eingebucht.

Sobald der verknüpfte Auftrag das Material im Bestand hat und der Bedarf noch offen ist, bekommen die Leitung und die Logistiker der Einheit **einmal** eine [Benachrichtigung](Benachrichtigungen), die zur Bedarfsseite führt. Wird der Bedarf erfüllt oder zurückgezogen, verschwindet sie. Verknüpfst du den Bedarf mit einem anderen Auftrag, kommt die Benachrichtigung für den neuen Auftrag erneut.

Ein Bedarf ist **offen**, **pausiert**, **erfüllt** oder **zurückgezogen**. Er wird von selbst **erfüllt**, sobald die Spenden die Menge decken. Die Menge lässt sich nie unter das bereits Gedeckte senken.

Sieht die Einheit auch einen **Ankauf** vor, trägt der Bedarf zusätzlich einen Grund und einen **Höchstpreis pro Einheit**. Diese Felder sehen nur die Leitung und die Logistiker der meldenden Einheit sowie die Bereichs- und Organisationsleitung; allen anderen zeigt die Seite sie gar nicht.

Wird die Verantwortung für einen verknüpften Auftrag übertragen, bleibt der Auftrag am Bedarf
sichtbar. Die Bestandsmeldung nennt die Einheit, die zum Zeitpunkt der Meldung für den Auftrag
zuständig ist.

## Eine Spende anmelden

1. In **Bedarf** bei einem offenen Bedarf **Spende anmelden** wählen — oder in **Meine Spenden** ohne Bedarf eine Einheit, ein Material und eine Menge angeben.
2. Menge und Qualität eintragen. Die empfangende Einheit sieht deinen Namen — sie muss ja wissen, von wem sie das Material im Spiel bekommt.
3. Die Zusage steht jetzt als **zugesagt** in *Meine Spenden*. Die Leitung und die Logistiker der Einheit bekommen eine Benachrichtigung.

Passt die Qualität nicht zur Stufe des Bedarfs, lehnt die Seite die Zusage mit einer Meldung ab.

Im Fenster **Spende anmelden** kannst du unter **Aus meinem Lager** direkt einen deiner Bestände wählen: Die Liste zeigt deine nicht als gestohlen markierten Bestände des Materials (bei einem Bedarf nur die mit passender Qualität), jeweils mit Ort, Qualität und freier Menge. Die Qualität kommt dann aus dem Bestand. Wählst du **Nicht aus dem Lager**, bleibt es eine Zusage ohne Lagerzeile. Ein gewählter Bestand bleibt bei dir und wird erst umgebucht, wenn die Einheit die Spende annimmt.

Eine Zusage **aus einer Lagerzeile** startest du außerdem in **Mein Lager** mit dem Symbol **Spenden** der Zeile oder im Umbuchen-Dialog mit der Umbuchungsart **Als Spende für einen Bedarf**: unter **Für Bedarf** einen offenen Bedarf wählen, zu dem Material und Qualität passen (die Einheit ergibt sich dann daraus), oder **Ohne Bedarf** eine Einheit wählen; dann die Menge bis zum freien Rest eintragen. Die Menge wird dort reserviert und die Zeile zeigt den Chip **Zugesagt**; bis zum Empfang kannst du sie nicht verkaufen, ausbuchen, umbuchen oder ein zweites Mal zusagen. Zurückziehen, Ablehnen oder Empfang geben die Reservierung wieder frei.

## Eine Spende entgegennehmen

Unter **Eingehende Spenden** sieht die Einheit ihre Zusagen. Pro Zusage:

- **Empfangen** — die erhaltene Menge (bis zur zugesagten) und den Lagerort angeben. Die Menge wandert im selben Schritt ins Lager der Einheit und zählt auf den Bedarf. Weniger als zugesagt ergibt **teilweise erhalten**.
- **Ablehnen** — mit einem Grund (falsches Item, nicht mehr gebraucht, Qualität zu niedrig, Spender nicht erreichbar, sonstiges). Der Spender wird benachrichtigt.
- **Erfassen** — eine bereits übergebene Spende nachtragen, ohne dass vorher eine Zusage bestand; den Spender wählst du aus der Mitgliedersuche (oder lässt ihn leer).

Der Spender wird benachrichtigt, wenn seine Spende **erhalten** oder **abgelehnt** wurde.

## Halb ausgefüllte Dialoge wiederherstellen

Was du in **„Bedarf anlegen“**, **„Spende anmelden“**, in der Spende aus dem [Lager](Lager) oder beim Erfassen einer Spende einträgst, merkt sich das Basetool in diesem Browser-Tab, bis du speicherst — auch wenn du den Dialog schließt. Lädt die Seite neu, etwa nach einem Update, steht oben auf der Seite, zu welchem Dialog noch Eingaben vorliegen: **„Wiederherstellen“** öffnet den Dialog wieder und füllt ihn aus, **„Verwerfen“** löscht die Eingaben. Öffnest du den Dialog stattdessen selbst neu, beginnt er wie gewohnt leer, und die gemerkten Eingaben verfallen. Den Lagerposten, aus dem du spenden wolltest, wählst du nach dem Wiederherstellen neu. Beim Bearbeiten eines bestehenden Bedarfs merkt sich das Basetool nichts. Mehr dazu unter [Ungespeicherte Eingaben wiederherstellen](Raffinerie#ungespeicherte-eingaben-wiederherstellen).

## Statistik

Unter **Statistik** siehst du je Monat und Einheit, wie viele Spenden eingegangen sind, von wie vielen verschiedenen Spendern und wie viel von welchem Material. Mitglieder sehen ihre **eigenen** Summen unter *Meine Spenden*; die Aufstellung nach Spender sieht nur die Bereichs- und Organisationsleitung.

## Keine Freitexte

Spenden und Bedarfe haben **keine Notizfelder**: Gründe und Dringlichkeiten sind feste Auswahlen. So kann in einem Eintrag nie ein Name stehen, den die Datenschutz-Suche finden müsste.

## Nach einem Patchwechsel

Löscht ein [Patchwechsel](Patchwechsel) den Lagerposten, auf dem eine offene Spendenzusage reserviert ist, wird die Zusage automatisch zurückgezogen. Die empfangende Einheit sieht sie danach nicht mehr als offen. Zieht dein Lager dagegen an eine [neue Home Location](Patchwechsel#neue-home-location) um, bleibt die Zusage bestehen.

In „Meine Spenden“ und in „Eingehende Spenden“ steht unter dem Status „Zurückgezogen“ dann der Patchwechsel als Grund, zum Beispiel „Patchwechsel 4.4“. Eine Zusage, die du selbst zurückgezogen hast, zeigt nur den Status.

## Datenschutz

Deine Spenden stehen in deinem **Datenexport**. Löschst du dein Konto, bleibt die Spende für die Bücher der Einheit erhalten, ohne deinen Namen; eine noch nicht erhaltene Zusage wird vorher zurückgezogen.

## Verwandte Seiten

- [Lager](Lager) — Bestand, Reservierungen
- [Warenaufträge](Warenauftraege) — der optionale Auftrag eines Bedarfs
- [Benachrichtigungen](Benachrichtigungen)
- [Patchwechsel](Patchwechsel) — was ein Star-Citizen-Patch im Basetool ändert
- [Rollen und Berechtigungen](Rollen-und-Berechtigungen)
