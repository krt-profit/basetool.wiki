# Benachrichtigungen

Das Basetool hat einen eingebauten Benachrichtigungs-Posteingang. Wenn etwas passiert, das dich betrifft — ein neuer Auftrag in deiner Einheit, ein Bankantrag, Interesse an einem deiner Materialbörse-Angebote — bekommst du eine In-App-Benachrichtigung. Der Benachrichtigungs-Posteingang spielt sich komplett **im Tool** ab: Es gibt **keine** Discord- und **keine** Browser-/Push-Benachrichtigungen, und zu Aufträgen, Einsätzen, Bank oder Materialbörse verschickt das Tool auch keine E-Mails. Eine kontobezogene E-Mail verschickt das Tool: Über die **Freigabe** bzw. **Ablehnung** deiner Registrierung bekommst du eine E-Mail an die Adresse in deinem Konto, bei einer Ablehnung mit Begründung, sofern eine angegeben wurde. Davon unabhängig kann dir die Anmeldung selbst (Keycloak) weiterhin E-Mails zur **E-Mail-Bestätigung** oder zum **Passwort-Zurücksetzen** schicken.

Jede Benachrichtigung gehört genau **dir**. Dein Posteingang ist privat — niemand sonst sieht deine Benachrichtigungen, und du siehst keine fremden. Er zeigt deine Benachrichtigungen unabhängig von der unter „Aktive Org-Einheit" gewählten Einheit. Meldungen mit Einheitsbezug zeigen ihre Einheit in der Glocke, im Posteingang und im Dashboard. Wer eine Benachrichtigung erhält, entscheidet ein regelbasiertes System (siehe [Wann wirst du benachrichtigt?](#wann-wirst-du-benachrichtigt)).

## Die Glocke oben rechts

Auf **jeder** Seite sitzt oben rechts ein Glocken-Symbol. Solange du ungelesene Benachrichtigungen hast, zeigt die Glocke einen Zähler (ab 100 als „99+").

- **Zähler bleibt aktuell:** Trifft eine neue Benachrichtigung ein, aktualisiert sich die Glocke sofort, ohne dass du die Seite neu lädst. Bricht die Live-Verbindung einmal ab, holt die Glocke den Stand regelmäßig selbst nach (spätestens nach einer Minute) — der Zähler kann also nicht dauerhaft veralten. Du musst dafür nichts tun.
- **Abgelaufene Anmeldung:** Ist deine Anmeldung abgelaufen, versucht ein offener Tab nicht mehr fortlaufend, die Live-Verbindung neu aufzubauen. Er prüft einmal, ob du noch angemeldet bist, und führt dich dann zur Anmeldung.
- **Aufklappliste:** Ein Klick auf die Glocke öffnet eine Liste mit deinen jüngsten Benachrichtigungen. Ein Klick auf eine Benachrichtigung bringt dich direkt zur betroffenen Stelle (siehe [Benachrichtigung öffnen](#benachrichtigung-öffnen)); einzelne kannst du dort auch nur als gelesen markieren oder löschen.
- **Alle als gelesen markieren:** Im Kopf der Liste markierst du alle ungelesenen Benachrichtigungen auf einen Schlag als gelesen — der Zähler verschwindet.
- **Alle anzeigen:** führt zur Übersichtsseite.

## Die Übersichtsseite „Benachrichtigungen"

Über **„Alle anzeigen"** in der Glocke oder die Glocke selbst (am Handy der Tab **„Meldungen"**) erreichst du die vollständige Liste **deiner** Benachrichtigungen.

- **Ungelesen · Alle** — der Schalter über der Liste. Standard ist **„Ungelesen"**: gelesene Benachrichtigungen sind ausgeblendet. Deine Wahl merkt sich der Browser. Sind alle bisher geladenen gelesen, steht das dort — mit „Weitere laden" kannst du ältere nachholen.
- **Direkt zur Sache:** Auch hier öffnet ein Klick auf eine Benachrichtigung die betroffene Stelle und markiert sie als gelesen (siehe [Benachrichtigung öffnen](#benachrichtigung-öffnen)).

Außerdem kannst du:

| Aktion | Wirkung |
|:--|:--|
| **Als gelesen markieren** | Setzt genau diese Benachrichtigung auf gelesen. |
| **Alle als gelesen markieren** | Markiert alle ungelesenen auf einmal. |
| **Löschen** | Entfernt eine Benachrichtigung sofort und dauerhaft — egal ob gelesen oder ungelesen. Ohne Rückfrage. |
| **Gelesene löschen** | Löscht alle bereits gelesenen Benachrichtigungen in einem Schritt (mit Sicherheitsabfrage). Steht im Menü **„⋯"** oben rechts. |

Löschen ist jederzeit möglich und unabhängig vom automatischen Aufräumen (siehe unten). Da der Posteingang an dein Konto gebunden ist, kannst du nur deine eigenen Benachrichtigungen lesen, markieren oder löschen. Das Löschen einer **einzelnen** Benachrichtigung erfolgt ohne Bestätigungsabfrage; nur das Sammel-Aufräumen der gelesenen Benachrichtigungen fragt vorher nach.

### Benachrichtigung öffnen

Ein Klick auf eine Benachrichtigung – in der Glocke oder auf der Übersichtsseite – bringt dich direkt dorthin, worum es geht, und markiert die Benachrichtigung dabei als **gelesen**. Der Zähler an der Glocke sinkt sofort.

- **Die genaue Stelle:** Meldet die Benachrichtigung einen fertigen Raffinerieauftrag, öffnet sich genau dieser Auftrag. Einsätze und Aufträge öffnen sich auf dem passenden Reiter, etwa „Teilnehmer & Einheiten" bei einer Einsatz-Erinnerung oder „Bearbeiter", wenn du einem Auftrag zugewiesen wurdest. Bei Operationen landest du auf „Auszahlung".
- **Einträge in Listen:** Gehört der Eintrag zu einer Liste – eine Spende, ein Bedarf, ein Bankantrag, eine verbundene Anwendung –, öffnet sich die Liste, springt zu diesem Eintrag und hebt ihn farbig hervor. Steht der Eintrag dort nicht (mehr), etwa auf einer späteren Seite oder weil er schon erledigt ist, siehst du einfach die Liste.
- **Materialbörse:** Interesse an deinem Angebot oder eine Lieferzusage zu deinem Gesuch öffnet die Materialbörse mit genau diesem Eintrag.
- **Neuer Tab:** Mit Strg-/Cmd-Klick oder mittlerer Maustaste öffnest du die Stelle in einem neuen Tab; die Benachrichtigung wird trotzdem als gelesen markiert. Nur „In neuem Tab öffnen" über das Rechtsklick-Menü lässt sie ungelesen.
- **Andere Einheit:** Zeigt eine Meldung auf einen Eintrag einer anderen Einheit, weist sie darauf hin, dass du bei Bedarf diese Einheit im Einheitenwechsler auswählen kannst.
- **Ohne Link:** Manche Benachrichtigungen haben kein Ziel, etwa wenn ein Einsatz gelöscht wurde oder du die Seite dazu nicht öffnen darfst. Sie lassen sich von Hand als gelesen markieren.

### Automatisches Aufräumen

Damit der Posteingang nicht zuläuft, löscht das Tool regelmäßig alte Benachrichtigungen: **gelesene** 90 Tage nach dem Lesen, **ungelesene** 180 Tage nach dem Eingang (jeweils Standardwerte). Dein manuelles Löschen ist davon getrennt — du kannst eigene Benachrichtigungen jederzeit selbst entfernen.

## Wann wirst du benachrichtigt?

Wer welche Benachrichtigung bekommt, legt ein **regelbasiertes System** fest. Eine Aktion im Tool löst ein Ereignis aus; Regeln entscheiden, welche Nutzer es erreicht.

Empfänger werden über **Selektoren** bestimmt — z. B. „eine bestimmte Person", „alle mit einer bestimmten Rolle", „die Offiziere/Leads/Logistiker der zuständigen Einheit", „die für ein Bankkonto berechtigten Bankmitarbeiter" oder „der konkrete Adressat des Ereignisses". Die Person, die die Aktion **selbst auslöst**, wird üblicherweise ausgenommen — du benachrichtigst dich nicht selbst.

Diese Auslöser sind aktuell eingebaut:

| Auslöser | Wer wird benachrichtigt? |
|:--|:--|
| **Neuer Auftrag für deine Einheit** | **Logistiker und Leitung** der auftraggebenden und der bearbeitenden Einheit — ohne die Person, die den Auftrag erstellt hat. Siehe [Warenaufträge](Warenauftraege#benachrichtigungen-zum-auftrag). |
| **Auftrag vom Auftraggeber geändert** / **von der zuständigen Einheit geändert** | **Logistiker und Leitung** beider Seiten — ohne die Person, die geändert hat. Je Auftrag liegt davon höchstens eine ungelesene Meldung jeder Art in deinem Posteingang: Eine neue ersetzt die ältere ungelesene, gelesene bleiben stehen. Das gilt auch für Änderungen über eine [verbundene Anwendung](Verbundene-Anwendungen). |
| **Bank-Buchungsantrag** angelegt | Die Bankleitung, die für das betroffene Konto berechtigten Bankmitarbeiter (über den Konto-Bezug, nicht über eine Einheit) **und** die/der **Kontoverantwortliche** des Kontos. Siehe [Kartellbank](Kartellbank). |
| **Bankantrag bestätigt oder abgelehnt** | Der **Antragsteller** **und** die/der **Kontoverantwortliche** des Kontos. Bei einer Ablehnung wird der Grund in der Benachrichtigung angezeigt. Wer den Antrag selbst gestellt oder entschieden hat, wird nicht über die eigene Aktion benachrichtigt. |
| **Spende zugesagt** ([Bedarf & Spenden](Bedarf-und-Spenden)) | Die Leitung und die Logistiker der empfangenden Einheit — ohne den Spender. Verschwindet, sobald die Zusage erhalten, abgelehnt oder zurückgezogen ist |
| **Spende erhalten** | Der **Spender** |
| **Spende abgelehnt** | Der **Spender**, mit dem Ablehnungsgrund |
| **Auftrag eines offenen Bedarfs gedeckt** | Die Leitung und die Logistiker der Einheit, deren offener Bedarf mit einem Auftrag verknüpft ist, sobald der Auftrag das Material im Bestand hat. Einmal pro Verknüpfung; verschwindet, sobald der Bedarf erfüllt oder zurückgezogen ist |
| **Zukauf freigegeben** ([Ankauf](Ankauf)) | Die aktiven Handelsbeauftragten, wenn eine Einheit einen Bedarf zum Zukauf freigibt. Verschwindet, sobald der Bedarf erfüllt oder zurückgezogen ist. Als einziger Ankauf-Hinweis stummschaltbar |
| **Lieferung erfasst** | Die Leitung und die Logistiker der empfangenden Einheit; verschwindet mit der Entscheidung |
| **Lieferung entschieden** | Der **Handelsbeauftragte** des Geschäfts: angenommen, teilweise angenommen oder abgelehnt |
| **Abrechnung überfällig** | Der Handelsbeauftragte, die Bereichsleitung und die Bankleitung — einmal je Geschäft |
| **Ankauf pausiert / fortgesetzt** | Die Handelsbeauftragten und bei einer Einheit deren Leitung; die Fortsetzung ersetzt die Pause |
| **Als Handelsbeauftragter bestellt / Bestellung widerrufen** | Das betroffene Mitglied |
| **Interesse an einem Materialbörse-Angebot** angemeldet | Der **Anbieter** des Angebots — sobald ein Mitglied Interesse an einem seiner Angebote anmeldet, samt Name des Interessenten und Material. Da sich niemand in ein eigenes Angebot eintragen kann, betrifft es nie das eigene. Ein erneutes Anmelden nach einem Zurückziehen löst eine frische Benachrichtigung aus; ein doppeltes Anmelden nicht. Siehe [Materialbörse](Materialboerse). |
| **„Ich kann liefern"** bei einem Materialbörse-Gesuch | Der **Suchende** — samt Name des Lieferanten und gesuchtem Material bzw. Item. Siehe [Materialbörse](Materialboerse). |
| **Löschantrag abgelehnt** | Das **Mitglied**, das ihn gestellt hat — mit dem Hinweis, wo es die Begründung findet. |
| **Neue Anwendung verbunden** | Das **Mitglied**, mit dessen Konto sich eine neue Installation einer Anwendung (z. B. VerseKit) verbunden hat — mit dem Namen der Anwendung, damit dir eine Verbindung auffällt, die du nicht selbst hergestellt hast. Unter [Verbundene Anwendungen](Verbundene-Anwendungen) ist die neue Installation mit „Neu" markiert, bis du dort auf „Gesehen" klickst oder diese Benachrichtigung liest – das Öffnen der Seite allein reicht nicht. |
| **Änderungen einer Anwendung zurückgenommen** | Jedes **Mitglied**, bei dem die Änderungen einer Anwendung zurückgenommen wurden — einmal je Lauf, mit dem Namen der Anwendung und der Zahl der zurückgesetzten Einträge. Siehe [Verbundene Anwendungen](Verbundene-Anwendungen#änderungen-zurücknehmen). |
| **Lager-Umbuchung auf dich** | Das **Mitglied**, auf das jemand anderes Bestand umgebucht hat — mit dem Namen der umbuchenden Person und je Posten Menge, Material, Qualität und Ziel-Ort (z. B. „12 SCU Quantanium (Q800) in Area18"). Eine Sammel-Umbuchung ergibt **eine** Benachrichtigung mit allen Posten. Siehe [Lager](Lager#benachrichtigung-bei-umbuchungen). |
| **Lager-Umbuchung aus deinem Lager** | Das **Mitglied**, dessen Bestand **jemand anderes** (z. B. ein Logistiker) auf ein anderes Mitglied umgebucht hat — mit dem Namen der umbuchenden Person, dem neuen Besitzer und je Posten Menge, Material, Qualität und dem Ort, von dem umgebucht wurde. Buchst du selbst um, bekommst du keine Benachrichtigung. |
| **Bank-Buchungsantrag vom Antragsteller geändert** | Dieselben Empfänger wie beim Anlegen — Bankleitung, berechtigte Bankmitarbeiter und Kontoverantwortliche — ohne den Antragsteller. Die alte Benachrichtigung zu diesem Antrag wird dabei durch die neue mit dem geänderten Betrag ersetzt. Siehe [Kartellbank](Kartellbank). |
| **Neu für ein Bankkonto verantwortlich** | Die Person, die neu **Kontoverantwortliche/r** geworden ist (z. B. durch eine neue Staffelleitung) — mit der Kontonummer und der Zahl der Anträge, die auf ihre Freigabe warten. Die Hinweise zu offenen Anträgen des Kontos wandern dabei zu ihr. Siehe [Kartellbank](Kartellbank). |
| **Einsatz verschoben, abgesagt oder gelöscht** | Alle **Teilnehmer** des Einsatzes — ohne die Person, die es getan hat. Bei einer Verschiebung steht die alte und die neue Zeit dabei; es bleibt nur die jeweils letzte Änderung stehen. Siehe [Einsätze](Einsätze). |
| **Erinnerung vor dem Einsatz** | Jeder **Teilnehmer**, 24 Stunden und eine Stunde vor dem Treffen — mit Zeit, Treffpunkt und der eigenen Funktion. Wird der Einsatz verschoben, beginnt die Erinnerung von vorn. |
| **Einsatz gestartet, Check-in offen** | Alle **Teilnehmer, die noch nicht eingecheckt sind**; der eigene Check-in räumt die Meldung nur bei dir weg. Ein später Check-in verringert den Auszahlungsanteil. |
| **Zu einem Einsatz hinzugefügt / daraus entfernt** | Das **Mitglied**, das **jemand anderes** hinzugefügt oder entfernt hat — mit Einsatz, Start und der vorbelegten Auszahlungswahl. |
| **Teilnehmer abgesprungen** | Die **Einsatzleitung** (Besitzer und Co-Manager), wenn jemand mit Platz im Schiff oder geplanter Funktion — oder kurz vor dem Start — den Einsatz selbst verlässt. |
| **Einsatz nie beendet** | Die **Einsatzleitung**, wenn ein Einsatz als abgeschlossen markiert wurde, aber keine Endzeit hat, oder lange nach dem geplanten Ende noch läuft (Voreinstellung: sechs Stunden). Eintragen der Endzeit räumt die Meldung weg. |
| **Verantwortung übertragen** | Das **Mitglied**, das Besitzer, Co-Manager, Partyleiter oder Verantwortlicher einer Einheit eines Einsatzes geworden ist. Siehe [Einsätze](Einsätze). |
| **Auszahlung ausgezahlt** | Das **Mitglied**, dessen Operation-Auszahlung jemand als ausgezahlt markiert hat — mit Betrag, Spende und Gebühr. Nimmt die Person die Markierung zurück, verschwindet die Meldung. Siehe [Operationen](Operationen). |
| **Operation abgeschlossen, Auszahlung fällig** | Die **Einsatzmanager und Offiziere** der Einheit, der die Operation gehört (ohne Einheit: alle Offiziere) — mit Gesamt- und offenem Betrag. Die Meldung verschwindet, sobald die letzte Auszahlung ausgezahlt ist. |
| **Auftragszuständigkeit übertragen** | Die auftraggebende, die bisherige und die neue bearbeitende Einheit — mit Auftragsnummer, Kontakt und alter und neuer Einheit, ohne die Person, die umgeschrieben hat. |
| **Auftrag abgeschlossen, abgelehnt, storniert oder gelöscht** / **wieder geöffnet** / **Zuständigkeit muss geklärt werden** | **Logistiker und Leitung** beider Seiten und die **Bearbeiter** des Auftrags — mit dem neuen Zustand. |
| **Einem Auftrag zugewiesen** | Das **Mitglied**, das jemand als Bearbeiter eines Auftrags eingetragen hat — oder das automatisch Bearbeiter wurde, weil die Kartellbank seine Einzahlung zum Auftrag gebucht hat. Wird die Zuweisung entfernt, verschwindet die Meldung. |
| **Staffel-Unterstützung geändert** / **Materialzusagen und Beiträge geändert** / **Unterstützung oder Zusagen automatisch beendet** | Die betroffene **Staffel** und **Logistiker und Leitung** der bearbeitenden Einheit; zu Zusagen und Beiträgen eine Meldung je Änderung am Auftrag. Siehe [Staffelunterstützung](Warenauftraege#staffelunterstützung). |
| **Geldzusage geändert** | Die zusagende **Einheit** und **Logistiker und Leitung** der bearbeitenden Einheit. |
| **Gemeldete aUEC für deinen Auftragsbestand** / **Eine aUEC-Bewegung betrifft dich** | Nur die **Person**, die in einem [aUEC-Auftrag](Warenauftraege#auec-aufträge) als Geldhalter oder Zahlungsempfänger beteiligt ist. |
| **Mindestbestand unterschritten** | Die **Logistiker und die Leitung** der Einheit, deren Mindestbestand im [Lager](Lager#mindestbestände) unterschritten wurde (nur diese Einheit, nicht die Ebenen darüber) — einmal, bis der Bestand sein Ziel wieder erreicht hat. Die Meldung führt zum Reiter „Mindestbestände". |
| **Raffinerieauftrag abholbereit** | Der **Besitzer** des Auftrags, sobald die Laufzeit abgelaufen ist — mit Raffinerie und Ausbeute. Wird die Laufzeit geändert, der Auftrag eingelagert oder storniert, verschwindet die Meldung. |
| **Raffinerieauftrag von jemand anderem geändert** | Der **Besitzer**, wenn jemand anderes seinen Auftrag ändert, storniert oder einlagert, und das **Mitglied**, auf dessen Lager die Ausbeute gebucht wurde. |
| **Angebot nicht mehr verfügbar** | Jedes **Mitglied, das Interesse angemeldet hat** — wenn der Anbieter das Angebot zurückzieht oder der Bestand dahinter aufgebraucht ist. Beim Anbieter verschwinden die Interesse-Meldungen. |
| **Gesuch zurückgezogen** | Jedes **Mitglied, das „Ich kann liefern“ gemeldet hat**. |
| **Bestand von jemand anderem ausgebucht oder verkauft** | Der **Besitzer** des Bestands — mit Material, Menge, Qualität und Lagerort, eine Meldung pro Aktion. |
| **Bestand von jemand anderem in ein anderes Lager verschoben** | Der **Inhaber** eines gemeinsamen Eintrags, den jemand anderes in das Lager einer anderen Einheit verschoben hat — mit beiden Einheiten, Material, Menge, Qualität und Lagerort. Siehe [Lager](Lager#eintrag-in-ein-anderes-lager-verschieben). |
| **Buchungsantrag freigegeben, bereit zur Bestätigung** | Die **Bankleitung**, die auf dem Konto **berechtigten Bankmitarbeiter** und der **Antragsteller** — ohne die Person, die freigegeben hat. Widerruf, Bestätigung, Ablehnung und Abbruch räumen die Meldung weg. |
| **Bankberechtigung erteilt, geändert oder entzogen** | Der **Bankmitarbeiter**, dessen Berechtigung auf ein Konto sich ändert — mit den neuen Rechten. Eine neue Meldung ersetzt die alte zum selben Konto. |
| **Auszahlung erhalten** | Das **Mitglied**, an das das Bankpersonal direkt ausgezahlt hat — mit Betrag, Gebühr und Konto. |
| **aUEC zum Übernehmen** | Das **Mitglied**, auf dessen Halter das Bankpersonal aUEC übertragen hat. |
| **Konto direkt belastet** | Die **Kontoverantwortlichen**, wenn das Bankpersonal ein Konto direkt belastet (Auszahlung, Überweisung) oder eine Buchung storniert. Einzahlungen melden nichts. |
| **Halter deaktiviert, hält aber noch Geld** | Die **Bankleitung** — mit Halter und Betrag. Reaktivierung oder ein Guthaben von null räumen die Meldung weg. |
| **Mitglied ausgeschieden** | Die **Leitung jeder Einheit**, zu der das Mitglied gehörte — bei einem Leitungsposten auch die Leitung des übergeordneten Bereichs. Mit Ausscheidungsgrund und dem Hinweis, ob ein Posten frei wird. |
| **Dein Schiff wurde einem Einsatz zugeteilt** | Der **Besitzer** des Schiffs, wenn jemand anderes es einer Einheit zuteilt — mit Einsatz, Einheit und Start; bei einem [Loaner](Hangar#loaner) heißt es „Dein Loaner … wurde … zugeteilt". Wird das Schiff wieder abgezogen, verschwindet die Meldung. |
| **Ein zugeteiltes Schiff fällt aus einem geplanten Einsatz** | Die **Einsatzleitung** und der **Verantwortliche der Einheit**, wenn ein zugeteiltes Schiff die Einheit eines geplanten oder laufenden Einsatzes verlässt — mit Schiffstyp (nie dem Namen des Schiffs) und dem Grund: Das Schiff wurde gelöscht (auch mit dem Konto des Besitzers), sein Typ ist jetzt ein [Konzeptschiff](Hangar#konzeptschiffe) und nicht flugbereit, oder ein Loaner wird nicht mehr gewährt oder wurde ausgeblendet. |
| **Ausgerüstet-Markierungen zurückgesetzt** | Jeder **Besitzer**, dessen Schiffe zurückgesetzt wurden — mit der Anzahl. |
| **Hangar oder Blueprints ohne dein Zutun geändert** | Das **Mitglied**, dessen Hangar oder Blueprints ohne sein Zutun geändert, importiert oder geleert wurden — bei „alle Blueprints geleert“ mit dem Hinweis, sie neu zu importieren oder zu synchronisieren. Dazu zählt auch, wenn die Einheit eines Schiffs geändert oder ein Loaner bearbeitet, aus- oder eingeblendet wird. |
| **Einheit mehrerer Schiffe geändert** | Das **Mitglied**, bei dem die Einheit mehrerer Schiffe in einem Schritt geändert wurde — eine einzige Meldung mit der Anzahl. |
| **Mehrere Loaner aus- oder eingeblendet** | Das **Mitglied**, bei dem mehrere Loaner in einem Schritt aus- oder eingeblendet wurden — eine einzige Meldung mit der Anzahl. |
| **Schiffstypen in deinem Hangar vom Schiffskatalog geändert** | Das **Mitglied**, wenn der Schiffskatalog Typen seiner Schiffe zu [Konzeptschiffen](Hangar#konzeptschiffe) oder wieder flugbereit macht oder ihm Loaner gibt oder nimmt — eine Meldung je Änderung, mit allen betroffenen Typen und Loanern. Konzeptschiffe stehen danach auf Herkunft „Gepledged" und sind nicht mehr ausgerüstet. Siehe [Hangar](Hangar#wenn-der-schiffskatalog-einen-typ-ändert). |
| **Vermutlich frühere Loaner in deinem Hangar** | Das **Mitglied**, wenn es neue Loaner eines Typs bekommt, von dem ein früherer Import Schiffe ohne Pledge-Nummer angelegt hat — mit den Loaner-Typen und der Bitte, diese Schiffe in „Meine Schiffe" zu prüfen. Nach einem eigenen Import listet stattdessen das Import-Ergebnis diese Schiffe. Siehe [Hangar](Hangar#vermutlich-frühere-loaner). |
| **Verbundene Anwendung gesperrt / wieder aktiv** | Alle, die die Anwendung verbunden haben — mit dem Namen aus der Registry. „Wieder aktiv“ ersetzt „gesperrt“. |
| **Verbundene Anwendung muss aktualisiert werden** | Alle, die die Anwendung verbunden haben, wenn die Mindestversion angehoben wird — mit der Version. |
| **Verbundener Anwendung wurde eine Fähigkeit entzogen** | Alle, die die Anwendung verbunden haben — mit den entzogenen Fähigkeiten. |
| **Austausch abgeschaltet** | Alle, die irgendeine Anwendung verbunden haben, wenn der ganze Austausch abgeschaltet wird. Beim Einschalten verschwindet die Meldung. |

Welche Auslöser konkret aktiv sind, hängt von den konfigurierten Regeln ab.

### Erledigte Hinweise verschwinden von selbst

Manche Benachrichtigungen fordern zum Handeln auf. Ist die Sache erledigt, entfernt das Tool sie aus **allen** Posteingängen, in denen sie noch liegen:

- **Neuer Auftrag für deine Einheit** und **Auftrag vom Auftraggeber geändert** — sobald der Auftrag abgeschlossen, abgelehnt oder gelöscht ist.
- **Bank-Buchungsantrag angelegt/geändert** — sobald der Antrag bestätigt, abgelehnt oder zurückgezogen ist.
- **Einsatz-Erinnerung, Check-in offen, Einsatz nie beendet** — sobald der Einsatz abgesagt, gelöscht oder (beim Check-in bzw. bei „nie beendet“) die Endzeit eingetragen ist; Hinweise zu einem Mitglied verschwinden, wenn es entfernt wird.
- **Operation abgeschlossen** — sobald die letzte Auszahlung ausgezahlt ist.

> **Hinweis zu Einheits-Meldungen:** Meldungen an die Leitung, die Leads, Logistiker und Einsatzleiter einer Einheit, an alle Inhaber eines Leitungspostens sowie an Kontoverantwortliche erhältst du über diese Funktion mit der Rolle „KRT Member“. Meldungen über eine Berechtigung auf ein Bankkonto setzen die Rolle „Bank Employee“ oder eine darüberliegende Bankberechtigung voraus. Verlierst du deine letzte Berechtigung für eine solche Meldung, verschwindet sie aus deinem Posteingang.

Einsatzmeldungen für Teilnehmende erhältst du nur, solange du den Einsatz und alle übergeordneten Einsätze öffnen darfst. Wenn ein Einsatz intern wird oder die Einheit wechselt, gelten deine aktuellen Berechtigungen auch für Erinnerungen.

## Benachrichtigungen abbestellen

Nicht jede Benachrichtigung ist für jeden Pflicht. Unter **Profil → Benachrichtigungen** steht jede Art von Benachrichtigung, nach Bereichen geordnet, mit einem Häkchen. Nimmst du das Häkchen heraus, bekommst du diese Art **weder im Posteingang noch in der App** mehr; die Änderung gilt sofort und wird ohne Neuladen gespeichert. Was du schon erhalten hast, bleibt stehen. Setzt du das Häkchen wieder, kommen neue Benachrichtigungen dieser Art wieder an.

Drei Arten lassen sich **nicht** abbestellen und sind ausgegraut: die beiden Benachrichtigungen zum Löschantrag (dafür gelten gesetzliche Fristen) und der Hinweis auf eine **neue Verbindung einer Anwendung** — er warnt dich, falls sich jemand fremdes mit deinem Konto verbindet.

## Gut zu wissen

- **Sprache:** Benachrichtigungen werden nicht in einer festen Sprache gespeichert, sondern erst beim Anzeigen in deine Sprache übersetzt.
- **Zeiten:** Zeitpunkte werden intern in UTC gespeichert und in deiner lokalen Zeit angezeigt.
- **Beträge:** aUEC-Beträge, Gebühren und Kontostände stehen mit den Trennzeichen deiner Sprache da — auf Deutsch `3.000.000 aUEC`, auf Englisch `3,000,000 aUEC`.
- **Quelle gelöscht?** Eine Benachrichtigung bleibt lesbar, auch wenn das ursprüngliche Objekt (z. B. der Auftrag) später entfernt wurde.

## Verwandte Seiten

- [Warenauftraege](Warenauftraege) — löst die Standard-Auftragsbenachrichtigung aus
- [Kartellbank](Kartellbank) — Antrags- und Kontobenachrichtigungen
- [Materialboerse](Materialboerse) — benachrichtigt den Anbieter bei neuem Interesse
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — wer welche Rolle hat
