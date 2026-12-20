# Verbundene Anwendungen

Manche Programme außerhalb des Basetools können mit deinem Konto Daten austauschen – etwa **VerseKit** oder der **SC Extractor**. Sie lesen dann zum Beispiel deine Blueprints oder Lagerbestände oder tragen sie für dich ein, statt dass du alles von Hand abtippst. Das geht nur mit Anwendungen, die öffentlich zugelassen und freigeschaltet sind, und nur mit den Berechtigungen, denen du selbst zugestimmt hast. Welche Anwendungen zugelassen sind, steht in der [Liste der zugelassenen Anwendungen](https://github.com/krt-profit/basetool/blob/main/docs/legal/approved-clients.md).

Du findest die Seite im Menü über deine Nutzerzeile unten: **Persönlich → Verbundene Anwendungen**. Sie ist nur im Browser verfügbar.

Eine verbundene Anwendung arbeitet nur, solange du das Basetool auch selbst nutzen kannst: Hast du den aktuellen [Nutzungsbedingungen](Erste-Schritte#nutzungsbedingungen-bestätigen) noch nicht zugestimmt, wartet dein Konto noch auf die Freigabe oder hast du keine Rolle, lehnt das Basetool jede Anfrage der Anwendung ab.

## Eine Anwendung verbinden

Das Verbinden startest du in der Anwendung selbst:

1. Die Anwendung zeigt dir einen kurzen Code und die Adresse der Code-Seite im Basetool.
2. Du öffnest die Seite, meldest dich wie gewohnt an und **tippst den Code selbst ein**.
3. Du siehst, was die Anwendung darf – jede Berechtigung einzeln, z. B. „Blueprints lesen" oder „Lagerbestände ein- und ausbuchen" – und stimmst zu. Über der Liste steht noch einmal eine Warnung mit dem **Code dieser Anmeldung**: Er muss genau der Code sein, den die Anwendung auf deinem PC gerade zeigt. Stimmt er nicht oder hast du die Anmeldung gar nicht selbst gestartet, klicke auf **„Ablehnen"**.

> **Achtung:** Gib nur einen Code ein, den du gerade selbst in der Anwendung auf deinem PC gestartet hast. Schickt dir jemand einen Link, in dem der Code schon steckt, oder bittet dich, einen Code einzugeben, verbindest du damit **seine** Anwendung mit **deinem** Konto – öffne so einen Link nicht und stimme nicht zu.

Jeder Rechner und jedes Gerät, auf dem die Anwendung läuft, ist eine eigene **Installation**. Die Anwendung darf ihr einen Namen geben (etwa „Gaming-PC").

> **Achtung:** Das Basetool nennt immer **zuerst den Namen der Anwendung** und erst danach, in Anführungszeichen, den Namen, den sie ihrer Installation gegeben hat – zum Beispiel *VerseKit – „Gaming-PC"*. Steht dort etwas wie *„Basetool-Support – Code eingeben"*, hat sich eine Anwendung diesen Namen selbst gegeben. Niemand vom Basetool fragt dich je nach einem Code.

## Was du auf der Seite siehst

Direkt unter der Überschrift führt ein Link zur [Liste der zugelassenen Anwendungen](https://github.com/krt-profit/basetool/blob/main/docs/legal/approved-clients.md) auf GitHub; sie öffnet sich in einem neuen Tab.

Jede verbundene Anwendung hat eine eigene Karte; oben rechts darin stehen **„Änderungen zurücknehmen"** und **„Anwendung trennen"**. Darunter:

- **Die Anwendung darf** – die Berechtigungen, die sie hat, als Markierungen.
- **Installationen** – jede Installation mit ihrem Namen, wann sie **zuerst** und wann **zuletzt gesehen** wurde (Zeiten in UTC). Eine neu verbundene Installation ist mit **„Neu"** hervorgehoben, und darüber steht ein Warnhinweis. Die Markierung bleibt, bis du in der Zeile der Installation auf **„Gesehen"** klickst (oder die zugehörige Benachrichtigung liest) – das Öffnen der Seite allein reicht nicht. Klicke nur dann auf „Gesehen", wenn du die Verbindung gerade selbst in der Anwendung gestartet hast; sonst **trenne** die Installation sofort.
- **Letzte Änderungen** – die zehn letzten Änderungen der Anwendung an deinen Blueprints, deinem Lager und deinem Hangar, mit Zeit und Eintrag; zurückgenommene sind markiert.

## Was eine Anwendung an deinen Daten ändern darf

Eine Anwendung mit der Berechtigung „Blueprints hinzufügen und entfernen" kann Blueprints zu deiner Liste hinzufügen und daraus entfernen. Dabei gelten feste Regeln:

- **Standard-Blueprints** kann keine Anwendung entfernen.
- **Was du im Web oder auf einem anderen Gerät entfernt hast**, trägt eine Anwendung nicht einfach wieder ein. Sie muss dich vorher fragen; erst mit deiner Zustimmung darf sie den Eintrag zurückholen.
- **Entfernt eine Anwendung auf einmal viele Einträge**, wird nichts gelöscht: Die Änderung wartet auf deine Bestätigung im Browser (siehe [Große Änderungen bestätigen](#große-änderungen-bestätigen)).
- **Jede Änderung** steht im Audit-Protokoll mit dem Namen der Anwendung und wird 90 Tage mit dem Stand davor aufbewahrt, damit sie sich später rückgängig machen lässt.

Eine Anwendung mit der Berechtigung „Lagerbestände lesen" sieht **alles, was du im Lager hältst** – deine persönlichen Posten und die, die du für deine Staffel oder dein Sonderkommando eingelagert hast, also genau das, was dir „Mein Lager" zeigt. Bestand anderer Mitglieder sieht sie nie. Je Material, Ort, Qualität und „gestohlen" fasst sie alles zu einem Posten zusammen und zeigt dazu, wie viel davon persönlich ist und wie viel du selbst in welchem Einheiten-Lager hältst – auch in einer Einheit, die du verlassen hast, solange dort noch etwas von dir liegt. Buchst du im Lager zwischen persönlich und geteilt um, bleibt der Posten derselbe; die Anwendung bekommt nur die neue Aufteilung.

Eine Anwendung mit der Berechtigung „Lagerbestände ein- und ausbuchen" kann die Menge dieser Posten setzen:

- Sie nennt dabei die Menge, die sie **zuletzt gesehen** hat. Hat sich der Posten inzwischen im Web oder auf einem anderen Gerät geändert, wird nichts gebucht und die Anwendung muss neu abgleichen.
- **Jedes Material behält seine Qualität.** Schickt die Anwendung drei Posten Feynmaline mit 561, 682 und 371, liegen danach drei Posten im Lager. Kennt die Anwendung die Qualität nicht, bucht sie mit Qualität 0.
- **Mehr Bestand** wird als neuer persönlicher Posten eingebucht, noch ohne Staffel – die Staffel kannst du danach im Lager zuordnen. Stückware landet dabei wie im Lager auf dem schon vorhandenen Posten.
- **Weniger Bestand** wird so ausgebucht wie im Lager, zuerst von deinen persönlichen Posten, dann von den geteilten. Liegt auf dem Posten ein Angebot in der Materialbörse, wird es gekürzt oder entfernt; das steht im Audit-Protokoll der Materialbörse.
- **Reservierte Mengen** für einen Auftrag oder eine Mission nimmt keine Anwendung weg.
- **An eine Einheit geben:** Die Anwendung kann einen Teil deines persönlichen Bestands eines Postens in das Lager einer Einheit geben, in der du **direkt Mitglied** bist – wie die Umbuchung von persönlich zu geteilt im Lager. Du bleibst Inhaber, der Posten bleibt derselbe, nur seine Aufteilung ändert sich. Die Einheit nennt die Anwendung immer ausdrücklich, auch wenn du nur einer angehörst; Einheiten, die du nur leitest, gehen nicht. Zuerst werden deine persönlichen Posten genommen, die schon dieser Einheit zugeordnet sind, dann die ohne Einheit. Reservierte Mengen bleiben, wo sie sind, und ein Angebot in der Materialbörse wird dabei nie unterschritten. Die Umbuchung steht mit dem Namen der Anwendung im Lager-Protokoll und zählt nie als Leeren.
- **Aus einer Einheit zurücknehmen:** Umgekehrt kann die Anwendung einen Teil deines eigenen geteilten Bestands eines Postens aus dem Lager einer Einheit zurück in deinen persönlichen Bestand holen – auch aus einer Einheit, die du inzwischen verlassen hast. Was andere Mitglieder in dieselbe Einheit gegeben haben, bleibt immer unberührt. Bestand, der für einen Auftrag oder eine Mission reserviert ist, bleibt wie im Lager in der Einheit. Auch diese Umbuchung steht mit dem Namen der Anwendung im Lager-Protokoll und zählt nie als Leeren.
- **Von „gestohlen" zu „nicht gestohlen"** (oder umgekehrt) bucht eine Anwendung nichts aus und wieder ein: der Bestand wird wie im Lager umgekennzeichnet, eine Teilmenge als eigener Posten abgespalten. Posten mit einem Angebot in der Materialbörse bleiben dabei unberührt.
- **Leert eine Anwendung auf einmal viele Posten**, wartet die Änderung auf deine Bestätigung. Wandert Material nur von einem Ort zum anderen, zählt das nicht als Leeren – aber nur, soweit die Menge am neuen Ort den Abgang vollständig deckt.

Eine Anwendung mit der Berechtigung „Schiffe und Loaner im Hangar lesen" sieht deine **eigenen** Schiffe mit den Angaben aus dem Hangar, auch die Einheit, der ein Schiff zugeordnet ist (Name, Kürzel und Art). Ordnest du ein Schiff einer anderen Einheit zu oder wird seine Einheit umbenannt, bekommt die Anwendung das beim nächsten Abgleich mit. Sie sieht auch die [Herkunft](Hangar#herkunft) jedes Schiffs (gepledged, ingame gekauft oder unbekannt); Pledge-ID, Kaufdatum und Preis sieht sie nie.

Mit derselben Berechtigung sieht sie deine [Loaner](Hangar#loaner), getrennt von deinen Schiffen: je Loaner den Typ, die Typen deiner Schiffe, die ihn gewähren (nie ein einzelnes Schiff oder seinen Namen), Ort, Fitted-Status und Einheit. Auch ausgeblendete Loaner sieht sie, als ausgeblendet markiert. Name, Versicherung, Herkunft und Kaufdaten hat ein Loaner nicht. Kommt ein Loaner hinzu, fällt er weg oder ändert er sich, bekommt die Anwendung das beim nächsten Abgleich mit. Hast du der Anwendung das Lesen deiner Schiffe schon erlaubt, gilt das auch für die Loaner; sie erfährt daraus nichts, was sie nicht schon an deinen Konzeptschiffen sieht. Mit derselben Berechtigung liest sie auch die Loaner-Matrix, die das Basetool anwendet: welche Konzeptschiffe welche Loaner gewähren, für alle Mitglieder gleich und ohne Daten von dir.

Eine Anwendung mit der Berechtigung „Schiffe und Loaner im Hangar ändern" gleicht deine **eigenen** Schiffe ab:

- Beim ersten Abgleich **ordnet sie ihre Schiffe deinen vorhandenen zu**, bevor sie neue anlegt. Jede Installation macht das für sich, damit sich zwei Geräte nicht in die Quere kommen.
- Ändern oder löschen darf sie ein Schiff nur mit dem Stand, den sie **zuletzt gesehen** hat. Hast du es inzwischen im Web geändert, muss sie neu abgleichen.
- **Was du im Web gelöscht hast**, legt sie nur nach Rückfrage bei dir wieder an.
- Sie kann ein Schiff **einer deiner Einheiten zuordnen** oder es aus seiner Einheit nehmen – aber nur einer Einheit, in der du direkt Mitglied bist. Hast du die Einheit des Schiffs inzwischen im Web geändert, muss sie erst neu abgleichen. Wählt sie keine Einheit, bleibt die Einheit des Schiffs, wie sie ist; ein neues Schiff bekommt dann deine Einheit, wenn du genau einer angehörst, sonst keine.
- Sie kann die [Herkunft](Hangar#herkunft) eines Schiffs setzen. Ein Schiff, das durch einen Import oder eine Pledge-ID fest als gepledged gilt, bleibt gepledged.
- Sie kann [Konzeptschiffe](Hangar#konzeptschiffe) anlegen oder den Typ eines Schiffs auf ein Konzeptschiff ändern; ein solches Schiff steht immer auf „Gepledged". Einen Typ, den du auch im Hangar nicht wählen könntest, etwa ein im Katalog ausgeblendetes Konzeptschiff, lehnt das Basetool für dieses Schiff ab.
- Löscht sie ein Schiff, das einer Einsatz-Einheit zugeordnet war, wird es dort ausgetragen; ändert sie den Typ eines Schiffs auf ein Konzeptschiff, fällt es aus den Einheiten geplanter und laufender Einsätze. Die Anwendung sagt dir, wie viele Einheiten betroffen waren.
- **Löscht sie auf einmal viele Schiffe** – oder ändert bei vielen Namen und Typ zugleich –, wartet die Änderung auf deine Bestätigung.

Mit derselben Berechtigung ändert sie auch deine [Loaner](Hangar#loaner), so wie du es in „Meine Schiffe" kannst:

- Sie setzt **Ort**, **Fitted** und **Einheit** eines Loaners, nur mit dem Stand, den sie **zuletzt gesehen** hat, und die Einheit nur auf eine, in der du direkt Mitglied bist.
- Sie **blendet einen Loaner aus** oder **ein**. War ein ausgeblendeter Loaner einer Einsatz-Einheit zugeteilt, fällt er dort heraus; die Anwendung sagt dir, wie viele Einheiten betroffen waren.
- Einen Loaner anlegen, seinen Typ ändern oder ihn löschen kann sie nicht; deine Loaner vergibt das Basetool selbst.
- **Blendet sie auf einmal viele Loaner aus**, wartet die Änderung auf deine Bestätigung, wie bei vielen Schiffen. Die Seite [„Große Änderung bestätigen"](#große-änderungen-bestätigen) nennt dann die Loaner-Typen, die ausgeblendet würden, jeweils mit ihrer Anzahl.

Eine Anwendung mit der Berechtigung „Anonymisierten Materialbedarf der Organisation lesen" sieht, was die **Einheiten, in denen du Mitglied bist**, noch an Material und Items brauchen – damit sie dir etwa zu einem gescannten Gestein zeigen kann, ob es gebraucht wird:

- Sie bekommt je Material die offene Menge, getrennt nach Mindestqualität, samt den Roherzen, aus denen es entsteht, und je Item die offene Stückzahl und ob du es selbst herstellen kannst.
- Sie bekommt **keine Namen**: keine Auftraggeber, keine Zuständigen, keine Auftragstitel, keine Freitexte und keine Aufschlüsselung nach einzelnen Aufträgen – außer mit der Zusatzberechtigung für Logistiker (siehe unten).
- Einheiten, die du nur leitest, ohne Mitglied zu sein, gehören nicht dazu.
- Den Bedarf gibt es nur, wenn du im Basetool auch **Aufträge sehen darfst** – du also Mitglied des Profit-Bereichs oder einer seiner aktiven Staffeln bzw. SKs bist. Sonst bekommt die Anwendung leere Listen mit dem Hinweis, dass du dafür nicht berechtigt bist. Verlässt du Profit oder wird deine Einheit deaktiviert, verschwindet der Bedarf sofort, auch wenn ihre Aufträge noch offen sind.
- Die Anwendung darf diese Übersicht bis zu sieben Tage zwischenspeichern.

Bist du in einer Einheit **Logistiker** oder hast du dort einen Leitungsrang, kann eine Anwendung mit der zusätzlichen Berechtigung „Offene Aufträge mit Nummer, Auftraggeber und Kommentar der Einheiten lesen, in denen du Logistiker bist" dir die offenen und laufenden Aufträge, für die **diese Einheit** zuständig ist, einzeln zeigen:

- je Auftrag die **Auftragsnummer**, Art, Status, Priorität, die zuständige und die auftraggebende Einheit, den **Auftraggeber** und den **Kommentar**, so wie sie beim Auftrag eingetragen sind, und was dem Auftrag noch an Material und Items fehlt;
- **nie, wer an einem Auftrag arbeitet**;
- nur für Einheiten, in denen genau diese Mitgliedschaft dich zum Logistiker macht: Leitest du einen Bereich, siehst du die Aufträge der Staffeln darunter so nicht;
- Aufträge deiner anderen Einheiten bleiben in der Übersicht oben zusammengefasst und anonym.

Eine Anwendung mit der Berechtigung „Eigene Einheiten lesen" sieht, **welchen Einheiten du direkt angehörst** – Staffel, Sonderkommando, Bereich oder Organisationsleitung, jeweils mit Name, Kürzel und Art. So kann sie dir die Einheiten zur Auswahl anbieten, etwa wenn du ein Schiff einer Einheit zuordnen willst:

- Sie sieht nur Einheiten, in denen du selbst Mitglied bist; Einheiten unterhalb einer Einheit, die du leitest, gehören nicht dazu.
- Sie sieht keine anderen Mitglieder und nicht, welche Rolle du in einer Einheit hast.
- Gehörst du keiner Einheit an, bekommt sie eine leere Liste.

Eine Anwendung mit der Berechtigung „Gemeinsamen Lagerbestand der eigenen Einheiten lesen" sieht den **gemeinsamen Lagerbestand jeder Einheit, der du direkt angehörst** – also das, was die Mitglieder dort für die Einheit eingelagert haben:

- Je Einheit, Material, Ort, Qualität und „gestohlen" fasst sie alles zu einem Posten zusammen, über alle Mitglieder hinweg. Dasselbe Material am selben Ort in zwei deiner Einheiten sind zwei Posten.
- Zu jedem Posten sieht sie, wie viel davon für Aufträge und wie viel für Missionen reserviert ist.
- Sie bekommt **keine Namen**: Wer welchen Teil eines Postens hält, sieht sie nicht – außer mit der Zusatzberechtigung für Logistiker (siehe unten).
- Persönliche Posten – deine wie die anderer Mitglieder – gehören nicht dazu, ebenso wenig Einheiten, die du nur leitest, ohne Mitglied zu sein.
- Nach dem ersten vollständigen Abruf holt die Anwendung nur noch die Änderungen ab: Ein- und Auslagerungen, Umbuchungen zwischen persönlich und gemeinsam, ein Wechsel der Einheit oder des Orts und neue oder geänderte Reservierungen.
- Verlässt du eine Einheit, verschwindet ihr Bestand bei der nächsten Abfrage der Anwendung; trittst du einer bei, kommt ihr Bestand mit der nächsten Abfrage hinzu.
- Die Anwendung darf diesen Bestand bis zu sieben Tage zwischenspeichern.

Bist du in einer Einheit **Logistiker** oder hast du dort einen Leitungsrang, kann eine Anwendung mit der zusätzlichen Berechtigung „Einzelne Einträge mit Namen im gemeinsamen Lagerbestand der Einheiten lesen, in denen du Logistiker bist" dir für **diese Einheit** die einzelnen Einträge eines Postens zeigen – so wie das Einheitslager im Web:

- je Eintrag den **Namen** des Mitglieds, auf das er gebucht ist, die Menge, die **Notiz** und die Reservierungen für Aufträge (mit Auftragsnummer und ob geliefert) und Missionen (mit Missionsname);
- statt der Nutzer-ID eine **Kennung**, die bei dieser Anwendung immer gleich ist und bei jeder anderen Anwendung anders, damit Anwendungen Mitglieder nicht untereinander abgleichen können;
- nur für Einheiten, in denen genau diese Mitgliedschaft dich zum Logistiker macht: Leitest du einen Bereich, siehst du die Einträge der Staffeln darunter so nicht;
- Mitglieder, die ihren Namen zurückhalten, erscheinen **ohne Namen, Kennung und Notiz**.

Ändert jemand seinen Namen, schaltet das Zurückhalten um oder wird eine Mission umbenannt, holt die Anwendung die betroffenen Posten mit der nächsten Abfrage neu ab.

Mit der Berechtigung „Gemeinsamen Lagerbestand der Einheiten, in denen du Logistiker bist, ein- und ausbuchen, verkaufen, umbuchen und bearbeiten" kannst du als Logistiker einer Einheit den gemeinsamen Bestand **dieser Einheit** auch aus der Anwendung heraus pflegen – mit denselben Regeln wie im Einheitslager:

- **Einbuchen** für dich oder ein anderes Mitglied der Einheit, mit Ort, Qualität, „gestohlen", Menge und auf Wunsch Notiz und Reservierungen für Aufträge und Missionen. Das Mitglied wählst du aus der Mitgliederliste der Einheit; wer seinen Namen zurückhält, steht dort nicht.
- **Ausbuchen** aus einem Eintrag eines beliebigen Mitglieds der Einheit. Reservierte Mengen bleiben geschützt, solange du nicht ausdrücklich angibst, aus welcher Reservierung die Menge kommt; Angebote in der Materialbörse werden wie im Web verringert, und das Mitglied bekommt eine Benachrichtigung.
- **Verkaufen** aus einem Eintrag, mit Terminal und Erlös. Nimmst du die Menge aus einer Missionsreservierung, bekommt die Mission ihren Anteil am Erlös – wie im Web nur, wenn du an der Mission teilnimmst. Das Mitglied wird benachrichtigt.
- **Umbuchen** eines Eintrags an einen anderen Ort oder an ein Mitglied einer Einheit, in der du ebenfalls Logistiker bist – dann landet der Bestand im gemeinsamen Lager dieser Einheit. Das neue Mitglied wählst du aus deren Mitgliederliste; wer seinen Namen zurückhält, steht dort nicht. Bisheriger und neuer Inhaber werden benachrichtigt.
- **Pool wechseln**: einen Eintrag in das Lager einer anderen Einheit verschieben, der der Inhaber angehört und in der du ebenfalls Logistiker bist – wie [im Einheitslager](Lager#eintrag-in-ein-anderes-lager-verschieben).
- **Notiz** eines Eintrags setzen oder löschen und **„gestohlen"** für den ganzen Eintrag oder einen Teil davon setzen oder entfernen.
- **Reservierungen** eines Eintrags für Aufträge und Missionen anlegen, ändern und entfernen – wie mit „+ Zuordnen" im Einheitslager. Die Anwendung bekommt dafür dieselben Aufträge und Missionen zur Auswahl, die dir das Web für die Einheit anbietet. Je Art lässt sich höchstens so viel reservieren, wie der Eintrag hält.
- Nur in Einheiten, denen du direkt angehörst und in denen genau diese Mitgliedschaft dich zum Logistiker macht: Bist du Logistiker oder Leitung eines Bereichs, pflegst du die Staffeln darunter so nicht. Persönliche Posten und andere Einheiten bleiben unberührt.
- Jede Buchung steht im Lager-Protokoll mit deinem Namen und der Anwendung und zählt einzeln zum Tageskontingent der Anwendung.
- Nimmt die Anwendung auf einmal viel aus dem Lager einer Einheit heraus – ausbuchen, verkaufen, an ein Mitglied einer anderen Einheit umbuchen oder in ein anderes Lager verschieben –, wartet die Änderung auf deine Bestätigung im Browser (siehe [Große Änderungen bestätigen](#große-änderungen-bestätigen)). Gezählt wird je Einheit; Umbuchungen innerhalb der Einheit, Notizen, „gestohlen" und Reservierungen zählen nicht.
- Diese Buchungen kannst du unter [Änderungen zurücknehmen](#änderungen-zurücknehmen) wieder zurücksetzen, solange du der Einheit noch direkt angehörst und dort Logistiker bist. Das Mitglied, dem ein Eintrag gehört, kann deine Buchungen nicht zurücknehmen.

Eine Anwendung mit der Berechtigung „Den letzten Patchwechsel mit seinen Optionen und deine Home-Location-Abfrage lesen" sieht, welcher [Patchwechsel](Patchwechsel) zuletzt eingetragen wurde, wann er live ging, welche Gruppen (z. B. Verbrauchsgüter) gelöscht wurden und welche einzelnen Items oder Materialien ausgenommen sind. Dazu sieht sie deinen eigenen Stand: ob du noch eine neue Home Location wählen musst, welche Orte zur Wahl stehen und was von welchem Ort umziehen würde. Daten anderer Mitglieder sieht sie nicht.

Mit der zusätzlichen Berechtigung „Deine neue Home Location nach einem Patchwechsel wählen und den Umzug auslösen" (nur zusammen mit dem Lesen) trägt die Anwendung deine Wahl ein, genau wie die Seite [„Neue Home Location"](Patchwechsel#neue-home-location) im Basetool. Es gelten dieselben Regeln: nur die angebotenen Orte, nur einmal, endgültig. Die Wahl gilt der Abfrage, die die Anwendung gelesen hat; läuft inzwischen eine neue, lehnt das Basetool sie ab. Dein Bestand und deine Schiffe von vor dem Live-Gang ziehen sofort um.

Eine Anwendung mit der Berechtigung „Aufträge der eigenen Einheiten und eigene Bearbeitungen lesen" sieht die [Aufträge](Warenauftraege) aller drei Arten (Material, Item und aUEC), zu denen du selbst einen Bezug hast:

- eine Einheit, der du **direkt** angehörst, ist der Auftraggeber, ist zuständig oder unterstützt den Auftrag gerade;
- oder du stehst selbst als **Bearbeiter** auf dem Auftrag.

Was du im Web darüber hinaus siehst, sieht die Anwendung nicht: weder alle Aufträge des Profit-Bereichs noch die Aufträge der Einheiten unter einem Bereich, den du leitest, noch Aufträge, bei denen du nur als Geldhalter oder Zahlungsempfänger eingetragen bist, noch Aufträge früherer Einheiten oder beendeter Unterstützung. Sie bekommt die offenen und laufenden Aufträge, abgeschlossene, abgelehnte und stornierte bis sieben Tage danach und aUEC-Aufträge, solange ihre Abrechnung noch offen ist.

Je Auftrag sieht sie:

- Nummer, Art, Status, Priorität, den Auftraggeber, die zuständige und die unterstützenden Einheiten und deinen Bezug zum Auftrag;
- den Kommentar und bei Material- und Item-Aufträgen den Kontakt; bei aUEC-Aufträgen nie den Kontakt;
- den Fortschritt: bei Material je Material und Qualität, wie viel gefordert, übergeben und noch offen ist; bei Items je Position, wie viel bestellt, hergestellt und geliefert ist; bei aUEC Zielbetrag, Übergeben, Rest, Überzahlung und ob die Abrechnung noch offen ist;
- die **Bearbeiter** mit Namen und einer Kennung, die bei dieser Anwendung immer gleich und bei jeder anderen Anwendung anders ist; dein eigener Eintrag ist als deiner gekennzeichnet und trägt auch **deine** Notiz, nie die Notizen anderer;
- einen Link auf die Auftragsseite im Basetool.

Geldhalter und ihre Beträge, Zahlungsempfänger, Bereitstellungen, Geldbewegungen, Gebühren, Bankdaten, Zusagen der Einheiten, Material-Eintragungen und die Verläufe sieht sie nie. Annehmen, abarbeiten, übergeben, bereitstellen und abrechnen geht nur im Basetool, ebenso das Ändern der Bearbeiter und der Unterstützung. Die Anwendung darf diese Daten höchstens sieben Tage aufbewahren, nicht in einem Ordner, den eine Cloud synchronisiert, und nie in einer Sicherung; weitergeben darf sie sie nicht. Das gilt auch für deine eigenen Aufträge.

Mit der Berechtigung „Als Logistiker aUEC-Aufträge anlegen, stornieren und ändern" legt die Anwendung auf deinen Klick einen [aUEC-Auftrag](Warenauftraege) an. Auftraggeber ist dabei immer eine Einheit, der du **direkt** angehörst und deren **Logistiker** du bist – über das Logistiker-Häkchen, einen Leitungsrang oder eine Leitungsposition im Bereich oder in der Organisationsleitung darüber. Zuständig ist eine Profit-Einheit; beide Einheiten wählst du in der Anwendung aus den Einheiten, die das Basetool ihr dafür anbietet. Einen Auftrag im Namen einer anderen Einheit legst du – auch als Logistiker der zuständigen Profit-Einheit – nur im Basetool an. Der Auftrag läuft genau wie einer, den du im Basetool anlegst: dieselben Prüfungen, und Logistiker und Leitung beider Einheiten werden benachrichtigt.

Wie viele Aufträge Anwendungen für dich anlegen, ist begrenzt: Hast du über Anwendungen schon zu viele offene oder laufende Aufträge, oder seit Mitternacht (UTC) schon zu viele neue angelegt, lehnt das Basetool weitere ab. Ein abgeschlossener, abgelehnter oder stornierter Auftrag gibt seinen Platz bei den offenen wieder frei; für den Tag zählt er weiter. Aufträge, die du im Basetool anlegst, zählen nicht mit und werden nie abgelehnt.

Mit derselben Berechtigung ändert die Anwendung auf deinen Klick einen aUEC-Auftrag, dessen Auftraggeber eine solche Einheit von dir ist:

- **Stornieren** – einen offenen oder laufenden Auftrag, aber nur, solange für den Auftrag noch kein Geld angenommen wurde. Danach stornierst du ihn nur im Basetool. Die Stornierung läuft wie im Basetool, und die Benachrichtigung an die Einheiten nennt die Anwendung. Wieder öffnen lässt sich ein stornierter Auftrag nur im Basetool; rückgängig machen lässt sich die Stornierung über „Verbundene Anwendungen" nicht.
- **Kommentar ändern** – solange der Auftrag nicht storniert ist; den Kontakt ändert sie nie. Der Kommentar trägt dann den Hinweis „über \<Anwendung>", bis jemand ihn im Basetool ändert, und die bearbeitende Einheit wird benachrichtigt, mit dem Namen der Anwendung.
- **Zielbetrag ändern** – bei einem offenen oder laufenden Auftrag, nach oben wie nach unten, aber nur auf einen Betrag über dem, was bereits netto übergeben wurde. Abschließen oder wieder öffnen lässt sich ein Auftrag so nicht, das geht nur im Basetool. Der Verlauf des Zielbetrags und die Benachrichtigung an die bearbeitende Einheit nennen die Anwendung.

Geld bewegt sich nur im Basetool.

Eine Anwendung mit der Berechtigung „Den Spielkatalog des Basetools lesen" bekommt den **Spielkatalog**, so wie das Basetool ihn aus den Spieldaten, UEX und dem Star Citizen Wiki zusammenführt und korrigiert – zuerst die Hersteller, weitere Bereiche wie Items, Schiffe und Baupläne folgen. Der Katalog ist für alle Mitglieder gleich und enthält **keine personenbezogenen Daten**: Wer einen Eintrag korrigiert hat, erfährt die Anwendung nicht. Sie lädt den Katalog als Paket und fragt danach nur noch nach, ob sich etwas geändert hat; das Basetool baut ihn alle 15 Minuten neu.

Mit den Berechtigungen „Blueprint-Importe zur Bestätigung vorbereiten" und „Raffinerieaufträge zur Bestätigung vorbereiten" kann eine Anwendung dir Blueprints und Raffinerieaufträge auch **zur Prüfung vorlegen**, statt sie direkt einzutragen – so arbeitet der SC Extractor mit Version 2.10.0 (siehe [Desktop-Extractor](Desktop-Extractor#der-extractor-als-verbundene-anwendung)). Sie öffnet dann die Import-Vorschau deiner Blueprints bzw. das Formular für einen neuen Raffinerieauftrag, schon ausgefüllt; eingetragen wird erst, wenn du dort bestätigst.

## Deinen Namen zurückhalten

Eine verbundene Anwendung sieht grundsätzlich nur deine eigenen Daten; den gemeinsamen Lagerbestand deiner Einheiten sieht sie nur zusammengefasst und ohne Namen. Die Ausnahme sind Logistiker und Leitungen einer Einheit, der du direkt angehörst: In einer dafür zugelassenen Anwendung sehen sie bei den geteilten Posten dieser Einheit, die auf dich gebucht sind, **deinen Namen**, wie das Basetool ihn anzeigt, eine pseudonyme Kennung und **deine Notiz** zum Posten (siehe oben). Außerdem können sie den Bestand dort pflegen; dafür stehst du in der Mitgliederliste, aus der sie einen Inhaber für eine Einbuchung wählen. Bist du **Bearbeiter** eines Auftrags, sehen außerdem alle, die selbst einen Bezug zu diesem Auftrag haben, in ihrer Anwendung deinen Namen und eine pseudonyme Kennung bei den Bearbeitern – deine Notiz nie. Andere Mitglieder bekommen deinen Namen über eine Anwendung nicht.

Willst du das nicht, setzt du im [Profil](Erste-Schritte#dein-profil) den Schalter **„Meinen Namen nicht an verbundene Anwendungen weitergeben"** und speicherst. Ab der nächsten Anfrage einer Anwendung gilt dann:

- Deine geteilten Posten erscheinen dort **ohne Namen, Kennung und Notiz**; sie zählen aber weiter zum Bestand der Einheit und lassen sich weiter buchen.
- Du stehst **nicht in der Mitgliederliste** der Anwendung, und niemand kann dich dort als Inhaber auswählen.
- Bei den **Bearbeitern von Aufträgen** fehlst du ganz – auch in deiner eigenen Anwendung, dort also auch mit deiner Notiz; der Auftrag selbst bleibt sichtbar.

Der Schalter ist zu Beginn aus und gehört zu deinem [Datenexport](Meine-Daten-und-Datenschutz). Im Web siehst du und sehen die Logistiker deiner Einheit alles wie bisher.

## Große Änderungen bestätigen

Will eine Anwendung auf einmal viele Einträge entfernen, zeigt sie dir einen Link. Er öffnet die Seite **„Große Änderung bestätigen"**:

- Du siehst, welche Anwendung was ändern will und wie viele Einträge betroffen wären. Bis dahin ist nichts geändert.
- **„Bestätigen"** wendet die Änderung an; sie steht danach wie jede andere unter „Letzte Änderungen" und lässt sich zurücknehmen.
- **„Verwerfen"** lässt alles, wie es ist.
- Der Link gilt 30 Minuten und nur einmal. Hast du die Anwendung inzwischen getrennt, lässt sich die Änderung nicht mehr bestätigen.

## Änderungen zurücknehmen

Mit **„Änderungen zurücknehmen"** setzt du alles zurück, was eine Anwendung in einem gewählten Zeitraum geändert hat – von der letzten Stunde bis zu 90 Tagen:

- Blueprints, Lagerposten, Schiffe und Loaner bekommen wieder den Stand von vor der ersten Änderung der Anwendung in diesem Zeitraum; bei einem Loaner sind das Ort, Fitted, Einheit und ob er ausgeblendet ist.
- **Was danach jemand anderes geändert hat** – du selbst im Web, die App oder eine andere Anwendung –, bleibt, wie es ist. Das Ergebnis listet diese Einträge als „danach geändert" auf, inzwischen verschwundene als „nicht mehr vorhanden".
- **Materialbörse-Angebote**, die durch eine Ausbuchung gekürzt oder entfernt wurden, kommen nicht zurück.
- Bestand, den die Anwendung an eine Einheit gegeben hat, kommt in deinen persönlichen Bestand zurück. Liegt er dort nicht mehr – etwa weil er inzwischen ausgebucht wurde –, bleibt der Posten, wie er ist, und steht als „nicht mehr vorhanden" im Ergebnis.
- Bestand, den die Anwendung aus einer Einheit zurückgenommen hat, geht wieder an diese Einheit. Bist du dort kein Mitglied mehr, geht das nicht: Der Posten bleibt, wie er ist, und steht als „nicht mehr vorhanden" im Ergebnis.
- Ein gelöschtes Schiff wird neu angelegt; Einsatz-Einheiten, denen es zugeordnet war, bekommen es nicht automatisch zurück.
- Einen Loaner, den du inzwischen nicht mehr hältst, setzt das Zurücknehmen nicht zurück; er steht als „nicht mehr vorhanden" im Ergebnis. Ein wieder eingeblendeter Loaner bekommt auch seine Einsatz-Einheiten nicht zurück.
- Als Logistiker setzt du damit auch zurück, was die Anwendung für dich im gemeinsamen Lager deiner Einheiten gebucht hat: Eingebuchte Einträge verschwinden, ausgebuchte, verkaufte und umgebuchte kommen an ihren alten Platz zurück, Reservierungen bekommen ihren alten Stand. Eine geänderte Notiz und der Anteil einer Mission an einem Verkaufserlös kommen nicht zurück. Das Mitglied, dem ein Eintrag gehört, bekommt dafür keine Benachrichtigung; die Rücknahme steht im Lager-Protokoll.
- **Aufträge** nimmt das Zurücknehmen nicht zurück, auch nicht die, die eine Anwendung für dich angelegt, storniert oder geändert hat: Einen stornierten Auftrag öffnest du im Basetool wieder, und Zielbetrag und Kommentar setzt du dort zurück.
- Das Zurücknehmen steht im Audit-Protokoll.

Nach einer fehlerhaften oder bösartigen Version einer Anwendung können deren Änderungen auch bei allen Mitgliedern auf einmal zurückgenommen werden, nach denselben Regeln. Betrifft das deine Daten, bekommst du eine Benachrichtigung, und die zurückgesetzten Einträge stehen unter „Letzte Änderungen" als „(zurückgenommen)".

## Nach einem Patchwechsel

Nach einem [Patchwechsel](Patchwechsel) ist das Basetool die einzige Stelle, die deinen Bestand an die neue Home Location verschiebt. Eine verbundene Anwendung zieht nichts selbst um und muss auch sonst nichts selbst umbuchen oder stornieren: Was ein Patchwechsel ändert, kommt bei ihr als Änderung der Quelle „Patch" an, zusammen mit der Patch-Bezeichnung (zum Beispiel `4.4`).

- **Home Location:** Entweder wählst du sie im Basetool, oder die Anwendung wählt sie mit deiner Erlaubnis für dich (siehe oben). Danach übernimmt die Anwendung den Umzug aus dem Basetool.
- **Bis du gewählt hast,** lehnt das Basetool Änderungen der Anwendung an deinen Lagerposten, Schiffen und Loanern von vor dem Live-Gang ab. Die Anwendung hält ihre Änderungen zurück und bittet dich, zuerst im Basetool deine neue Home Location zu wählen. Lesen und neuen Bestand einbuchen funktioniert weiter.
- **Veralteter Stand:** Hat ein Patchwechsel einen Posten verschoben oder gelöscht, den die Anwendung noch ändern wollte, verwirft sie diese Änderung und holt sich den neuen Stand – du musst nichts bestätigen. Hat er einen Lagerposten nur zum Teil umgezogen oder ein Schiff verschoben, bekommt eine Anwendung, die noch den alten Stand kennt, einen Versionskonflikt mit dem Namen des Patchwechsels; sie lädt dann den neuen Stand, statt dich zu fragen.
- **Raffinerie:** Einen Raffinerieauftrag, den ein Patchwechsel beendet hat, bekommt die Anwendung als abgebrochen, mit dem Hinweis auf den Patchwechsel.
- Wurde ein Item oder Material, das ein Patchwechsel als Ausnahme behandelt hat, später aus dem Katalog entfernt, bekommt die Anwendung die Ausnahme weiter, nur ohne Namen.

## Trennen

Beides fragt vorher nach und wirkt sofort:

- **Trennen** bei einer Installation – nur dieses Gerät verliert den Zugriff. Andere Installationen derselben Anwendung bleiben verbunden. Willst du das Gerät später wieder nutzen, verbindest du es in der Anwendung neu.
- **Anwendung trennen** – alle Installationen dieser Anwendung verlieren den Zugriff, und deine Zustimmung wird entfernt. Du kannst die Anwendung jederzeit neu verbinden.

Kennst du eine Anwendung nicht, trennst du sie am besten gleich und sagst der Administration Bescheid.

## Wenn du das Kartell verlässt

Verlässt du die Organisation oder wird dein Konto deaktiviert, beendet das Basetool den Zugang aller verbundenen Anwendungen automatisch.

## Benachrichtigungen

Wird eine Anwendung, die du verbunden hast, gesperrt, ihre Mindestversion angehoben, ihr eine Fähigkeit entzogen oder der ganze Austausch abgeschaltet, bekommst du eine Meldung — und eine weitere, wenn sie wieder aktiv ist. Die Meldungen nennen den Namen, unter dem die Anwendung in der Registry steht. Jede Art kannst du unter Profil → Benachrichtigungen abbestellen (siehe [Benachrichtigungen](Benachrichtigungen)).
