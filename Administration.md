# Administration

Die Administration (im Menü der Eintrag **„Administration"** über deiner Nutzerzeile) ist **nur für Admins** — Offiziere haben hier keinen Zugriff. Einzige Ausnahme ist das staffelbezogene [Beförderungssystem](Befoerderungssystem), das Offiziere für die eigene Staffel pflegen; es liegt in der eigenen Sidebar-Gruppe „Beförderung".

Visueller Hinweis: Auf den meisten Admin-Seiten trägt die Kopfzeile ein kleines **ADMIN**-Abzeichen. Das ist nur ein Hinweis — die Berechtigung prüft der Server.

Die Administration ist ein eigener **Modus des Menüs**: **„Administration"** unten im Menü ersetzt die normalen Gruppen durch die Admin-Gruppen (erkennbar am Chip **„ADMIN"**), **„← Hauptmenü"** führt zurück, und auf einer Admin-Seite öffnet das Menü direkt in diesem Modus. Der Menüfilter und der Schnellzugriff (Strg + K) finden die Admin-Seiten auch aus dem Hauptmenü. Der Modus ist in vier Gruppen unterteilt: **Benutzer & Inhalte** (Mitgliederverwaltung, Spezialkommandos, Organisationsstruktur, Information, Nutzungsbedingungen), **Stammdaten** (Einsatzdaten, Orte, Schiffsdaten, Materialien, Material-Aliase, Blueprints, Standard-Blueprints, UEX-Daten, P4K-Import), **Kartellbank** (Bank-Reset) und **System & Daten** (Audit-Logs, Systemeinstellungen, Verbundene Anwendungen, Benachrichtigungsregeln, Sync-Berichte, Discord-Registrierungen, Löschanträge, Personensuche, Persönliche Inventare, Pers. Blueprints (Admin)). Die wichtigsten Rechte findest du knapp unten; die maßgebliche Rechte-Matrix steht im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Benutzer & Inhalte

### Mitgliederverwaltung
Die durchsuchbare Liste **„Mitgliederverwaltung"**; über das Bearbeiten-Symbol öffnet sich **„Mitglied bearbeiten"**. Pflegt je Mitglied:

- **Rang** (1–12 für Offiziere, 13–20 für KRT-Mitglieder),
- **Anzeigename** und **Beschreibung**, Beitrittsdatum,
- das **RSI-Handle** des Mitglieds — hier nur lesbar, pflegen kann es nur das Mitglied selbst in seinem Profil; hilfreich, wenn eine verbundene Anwendung ein fremdes Konto meldet,
- die **Staffel-Zuordnung**: ein Mitglied kann **bis zu zwei Staffeln** zugewiesen bekommen, jede mit eigenen Rollen **Logistiker** und **Einsatz-Manager**.

Die Rollen Logistiker und Einsatz-Manager werden **je Staffel** in „Mitglied bearbeiten" gesetzt (Abschnitt „Staffeln"); die **Staffel-Spalte** der Liste zeigt **beide** Staffeln. Speichern gleicht die Staffelmitgliedschaften in einem Schritt ab (Hinzufügen, Entfernen, Rollen). Die Rollen für ein **Spezialkommando** werden nicht hier, sondern auf der jeweiligen SK-Detailseite gesetzt; die Edit-Form verlinkt die SK-Mitgliedschaften eines Nutzers. Mehr zum Org-Modell: [Organisation](Organisation).

Eine **Discord-Spalte** zeigt nur, **ob** ein Konto mit Discord verknüpft ist (das Discord-Symbol bei verknüpften Konten, sonst ein gedämpfter Strich) — nie die Discord-ID. Sie leuchtet auch bei Konten auf, die ihren bestehenden Account erst nachträglich mit Discord verknüpft haben.

Die Spalte **Status** zeigt, ob das Konto noch in Keycloak existiert: **„In Keycloak"** (grün) für aktive Login-Konten, **„Nicht in Keycloak"** (rot) für Mitglieder, deren Login bereits entfernt wurde (z. B. nach dem Ausscheiden aus der Organisation).

#### Mitgliederdaten synchronisieren

Die Mitgliederliste ist ein lokaler Spiegel der Login-Konten aus Keycloak. Das Basetool gleicht diesen Spiegel **automatisch einmal täglich (nachts um 05:00)** ab: neue Konten tauchen auf, entzogene Logins wechseln auf Status „Nicht in Keycloak", und geänderte Rollen/Ränge werden übernommen. Der Abgleich ist ein Sicherheitsnetz gegen Abweichungen — beim Anmelden werden die Rollen eines Nutzers ohnehin sofort übernommen.

Wer nicht bis zum nächsten nächtlichen Lauf warten möchte, stößt den Abgleich mit dem Knopf **„Jetzt synchronisieren"** (oben rechts über der Liste) von Hand an. Nach Abschluss erscheint eine kurze Bestätigung und die Liste lädt direkt mit dem aktuellen Stand neu — ohne Seitenwechsel. Ist Keycloak gerade nicht erreichbar, meldet der Knopf das als Fehler, statt still nichts zu tun. Der Knopf ist Admins vorbehalten.

#### Live-Aktualisierung der Mitgliederliste

Arbeiten mehrere Admins gleichzeitig, aktualisiert sich die Mitgliederliste **ohne Neuladen**: bearbeitet jemand ein Mitglied (Rang, Anzeigename, Staffel-Zuordnung samt Logistiker-/Einsatz-Manager-Schaltern), löscht eines oder stößt den Keycloak-Abgleich an, zieht deine offene Liste den frischen Stand nach — mit deiner eigenen Suche und deiner eigenen Seite.

#### Mitglied endgültig löschen

Ausgeschiedene Mitglieder lassen sich aus der Liste **endgültig löschen** (Papierkorb-Symbol **„Löschen"** in der Aktion-Spalte). Diese Aktion erscheint **nur** für Konten, deren Login bereits aus Keycloak entfernt wurde (Status „Nicht in Keycloak“) — ein aktives Login lässt sich hier nicht löschen. Vor dem Löschen fragt das Tool zusätzlich **direkt bei Keycloak nach**, ob das Konto dort wirklich weg ist: Ein Anzeigestand, der wegen eines fehlgeschlagenen Abgleichs veraltet ist, genügt also nicht mehr, um ein noch aktives Mitglied zu löschen. Ist Keycloak in dem Moment nicht erreichbar, wird das Löschen abgelehnt statt auf Verdacht ausgeführt. Das Löschen ist endgültig und entfernt den Datensatz vollständig; es ist etwas anderes als das reine **Deaktivieren** einer Org-Einheit (Soft-Delete), bei dem die Daten erhalten bleiben.

Beim Löschen wird zwischen **persönlichen Daten** und **gemeinsamen Aufzeichnungen** unterschieden:

- **Gelöscht** werden die Datenbestände des Kontos: sein Bestand im [Lager](Lager) — samt der Verknüpfungen zu Aufträgen und Einsätzen und samt offener [Materialbörse](Materialboerse)-Angebote —, seine Schiffe im [Hangar](Hangar), sein [persönliches Inventar](Persoenliches-Inventar) samt Notizen, seine Baupläne, seine [Benachrichtigungen](Benachrichtigungen) und seine [Bewertungsstufen](Befoerderungssystem). Auch ein Benachrichtigungs-Regelziel, das direkt auf ihn zeigte, verschwindet.
- **Erhalten** bleiben die Aufzeichnungen, die die Organisation weiter braucht: seine Raffinerie-Aufträge und die von ihm angelegten [Einsätze](Einsätze) wechseln auf einen verbleibenden Admin. Die [Kartellbank](Kartellbank) und die Audit-Protokolle bleiben unverändert — dort steht weiterhin der Spielername, der zum Zeitpunkt der Buchung bzw. der Aktivität gültig war.
- **Als Platzhalter** erscheint er dort, wo seine Teilnahme zur Nachvollziehbarkeit gebraucht wird: In [Einsätzen](Einsätze) und [Operationen](Operationen) bleibt seine Teilnehmerzeile bestehen und wird als **„Gelöschter Nutzer“** ausgewiesen. Damit bleibt eine bereits abgerechnete Operation unverändert — die Anteile der übrigen Teilnehmer verschieben sich durch das Löschen nicht.

Der Bestätigungsdialog benennt diese Aufteilung vor dem Löschen ausdrücklich. Das Löschen selbst wird im Aktivitätsprotokoll festgehalten.

#### Doppelte Konten zusammenführen

Manchmal hat ein Mitglied zwei Konten — typischerweise, weil es sich zusätzlich über [Discord](Discord-Anmeldung) angemeldet hat und der Discord-Name nicht dem Namen im Tool entspricht. Die automatische Prüfung erkennt das nicht immer, und dann landet die Anmeldung als scheinbar neue Registrierung in der Freigabe-Warteschlange.

> **Am billigsten ist es vor der Freigabe.** Steht die Registrierung noch in der Warteschlange, erledigt dort die Aktion **„Verknüpfen“** alles mit einem Klick: die Discord-Anmeldung wandert auf das bestehende Konto, das neue wird verworfen. Schau also in die Warteschlange, bevor du „Freigeben“ drückst.

Ist die Freigabe bereits erfolgt, verschwindet die Zeile aus der Warteschlange und damit auch diese Aktion. Dafür gibt es in der Mitgliederverwaltung **„Konten zusammenführen"** (Symbol mit zwei Personen in der Aktion-Spalte). Es steht bei **jeder** Zeile zur Verfügung — anders als der Papierkorb, der nur bei bereits entfernten Logins erscheint.

Du öffnest es auf der Zeile des **doppelten** Kontos und wählst im Dialog das Konto aus, das **bleiben** soll. Dann passiert Folgendes:

- **Es wandert mit**, was dem doppelten Konto *gehört*: Bestand im [Lager](Lager), Schiffe im [Hangar](Hangar), [persönliches Inventar](Persoenliches-Inventar) und Baupläne, Einheiten-Mitgliedschaften und Positionen im [Organigramm](Organigramm), Anmeldungen zu [Einsätzen](Einsätze), Zuweisungen in [Warenaufträgen](Warenauftraege), Angebote und Interessen der [Materialbörse](Materialboerse), Bank-Berechtigungen, [Benachrichtigungen](Benachrichtigungen) und Bewertungsstufen.
- **Es bleibt stehen**, was festhält, *wer etwas getan hat*: das Aktivitätsprotokoll, wer gewährt, beantragt, entschieden oder ausgezahlt hat, und die Zustimmung zu den Nutzungsbedingungen. Diese Einträge umzuhängen würde keine Identität reparieren, sondern die Geschichte fälschen.
- **Das RSI-Handle** wandert mit, wenn das bleibende Konto keins hat. Haben beide eins, gilt das des bleibenden Kontos, das andere entfällt.
- **Die Discord-Anmeldung wechselt** auf das bleibende Konto — auch in Keycloak. Danach landet das Mitglied mit seinem Discord-Login wieder auf seinem ursprünglichen Konto.
- **Das doppelte Konto wird entfernt**, in der Mitgliederliste und in Keycloak.

Das Tool weigert sich, statt zu raten: ein Konto lässt sich nicht mit sich selbst zusammenführen, du kannst dein eigenes Konto nicht auflösen, das bleibende Konto muss aktiv sein, und es darf nicht bereits mit einer **anderen** Discord-Identität verknüpft sein. Halten beide Konten ein Bankkonto als Halter, bricht die Aktion ebenfalls ab — das sind zwei Kassenbücher, und welche Buchung zu wem gehört, ist eine Entscheidung mit Geld darin und keine, die ein Datenumzug treffen darf.

Das Zusammenführen wird im Aktivitätsprotokoll festgehalten.

### Spezialkommandos
Spezialkommandos (cross-Staffel-Arbeitsgruppen) anlegen, umbenennen, (de)aktivieren und als profit-fähig (auftragsbearbeitend) markieren. Ein Klick auf die Zeile eines SK öffnet seine Mitgliederseite: Mitglieder hinzufügen und entfernen, Logistiker/Einsatz-Manager setzen und — nur als Admin — den SK-Leiter umschalten. Diese Seite liegt **nicht** im Admin-Bereich, denn auch der SK-Leiter selbst verwaltet dort die Mitglieder seines SK (er pflegt sie direkt auf [Leitung](Leitung) im Tab „Mitglieder" seines SK). Ausführlich: [Organisation](Organisation).

### Organisationsstruktur
Die Hierarchie pflegen: **Bereiche** und die **Organisationsleitung (OL)** anlegen und Einheiten einordnen. Hier ordnest du Staffeln/Spezialkommandos einem Bereich zu und Bereiche der OL (Spalte „Übergeordnete Einheit"). Die **Besetzung der Leitungsrollen** (Bereichsleitung, Staffelleiter usw.) erfolgt nicht hier, sondern auf der In-App-Seite **[Leitung](Leitung)** (Organisation → Leitung); das [Organigramm](Organigramm) spiegelt diese kontogebundenen Sitze nur lesend.

### Information
Eine Ankündigung pflegen (anlegen/ändern/löschen). Sie erscheint allen Mitgliedern als Karte **„Information"** auf der [Startseite](Erste-Schritte#die-startseite-nach-dem-login); jedes Mitglied kann sie dort als gelesen markieren.

### Nutzungsbedingungen
Die Übersicht **„Zustimmung zu den Nutzungsbedingungen"**: wer der aktuell geltenden Fassung zugestimmt hat (**„Zugestimmt am"**) und wer noch nicht. Über **„Anzeigen"** filterst du nach **Alle**, **Zugestimmt** oder **Noch offen** — die Liste wechselt sofort, ein Knopf zum Anwenden ist nicht nötig; über der Liste steht, wie viele Zustimmungen noch fehlen. Konten ohne Keycloak-Login werden nicht gelistet, da sie sich nicht anmelden und damit auch nicht zustimmen können. Wie die Zustimmung für Mitglieder abläuft: [Erste Schritte](Erste-Schritte#nutzungsbedingungen-bestätigen).

## Datenschutz

Zwei Seiten unter *System & Daten*, beide **nur für Admins**. Was
Mitglieder davon sehen, steht in [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz).

### Löschanträge

Die Warteschlange der Anträge von Mitgliedern auf Löschung ihres Kontos, **ältester zuerst**.

> [!IMPORTANT]
> Ein Antrag ist **innerhalb eines Monats** zu beantworten. Die Überwachung meldet einen Antrag, der
> länger als 14 Tage offen ist.

- **„Ablehnen"** verlangt eine **Begründung**. Sie wird gespeichert und dem Mitglied mitgeteilt — das
  ist bei einer Ablehnung vorgeschrieben. Ohne Begründung lässt sich der Antrag nicht ablehnen.
- **„Konto löschen"** entfernt das Konto **und** den Keycloak-Zugang in einem Schritt („Endgültig
  löschen"). Das lässt sich nicht zurücknehmen. Der Dialog nennt das betroffene Mitglied und zählt
  auf, was entfernt wird.
- Die Spalte **Protokolle** zeigt, ob das Mitglied zusätzlich beantragt hat, seinen Spielernamen in
  den Protokollen und der Buchungshistorie zu anonymisieren. **Der Haken im Ausführen-Dialog ist
  nicht vorausgewählt**, auch wenn das Mitglied ihn gesetzt hat: das ist eine eigene Abwägung gegen
  das Interesse an nachvollziehbaren Organisations- und Finanzdaten, keine Formsache. Gewährt man
  ihn, bleiben die Einträge bestehen und nur der Name wird ersetzt.

### Personensuche

Findet jede Stelle, an der ein Name vorkommt — auch dort, wo kein Konto verknüpft ist: externe
Einsatzteilnehmer, Übergabe-Empfänger in [Warenaufträgen](Warenauftraege), Organigramm-Platzhalter,
Notizen, Buchungsgründe, Ablehnungsbegründungen. Bei Mitgliedern durchsucht sie Benutzername,
Anzeigename, Discord-Serverspitzname und RSI-Handle.

**Vor jeder Auskunfts-, Berichtigungs- oder Löschanfrage ausführen**, auch bei Anfragen von
Mitgliedern: eine Korrektur, die eines von vier Vorkommen ändert, ist keine Korrektur.

- Groß-/Kleinschreibung ist egal, mindestens 3 Zeichen.
- Die Liste ist bei 25 Treffern pro Feld und 300 insgesamt **gekürzt** — und sagt das dann auch.
  Dann den Suchbegriff eingrenzen, sonst bleibt eine Löschung unvollständig.
- Die Suche selbst wird protokolliert, **der Suchbegriff nicht**.

### Datenauskunft für ein Mitglied

Auf der Seite „Mitglied bearbeiten" (Abschnitt **„Datenauskunft"**, „Als PDF" / „Als JSON"), für
eine Anfrage von jemandem, der sich nicht selbst anmelden kann. Inhalt und Anonymisierung sind identisch mit dem Selbstexport — Namen anderer Mitglieder sind
entfernt. **Freitexte vor der Herausgabe lesen**: automatisch entfernt werden nur Namen von
Mitgliedern mit Konto.

---

## Stammdaten

### Einsatzdaten
Die Seite **„Einsatzdaten verwalten"** pflegt die Stammdaten für Einsätze in drei Datenarten: **Staffeln**, **Aufgaben (Job-Typen)** und **Frequenztypen**. Links stehen die drei Datenarten mit der Zahl ihrer Einträge, rechts die Liste der ausgewählten Datenart — ein Klick (oder die Pfeiltasten) wechselt sie; die Auswahl steht in der Adresse, ein Link führt also direkt zur gewünschten Liste. Pflege hier wirkt sich direkt auf die Dropdowns in der [Einsatz-Erstellung](Einsätze) aus. Jede Liste hat einen eigenen **„Neuer …"**-Knopf sowie ein Bearbeiten- und ein Löschen-Symbol je Zeile.

Je Eintrag erfasst du:

- **Staffel** — Name, Kürzel und Beschreibung.
- **Aufgabe (Job-Typ)** — Name, **Archetyp** (`MISSION` oder `CREW`), ob es eine **Führungsposition** ist, und eine Beschreibung.
- **Frequenztyp** — Name und Beschreibung. Die Reihenfolge legst du per **Ziehen & Ablegen** (Drag & Drop) der Zeilen fest; sie bestimmt die Reihenfolge im Einsatz-Dropdown.

**Aktiv/Inaktiv statt echtem Löschen:** Das Löschen eines Eintrags **deaktiviert** ihn (Soft-Delete) — er verschwindet aus den Dropdowns, bleibt aber als Stammdatum bestehen und behält seine Verknüpfungen zu alten Einsätzen. Über die Option **„Inaktive anzeigen"** je Abschnitt werden deaktivierte Einträge (abgeblendet, mit Badge **„Inaktiv"**) wieder eingeblendet und lassen sich per **„Aktivieren"** reaktivieren; die Auswahl wird pro Browser gemerkt (ebenso der entsprechende Schalter auf der Spezialkommando-Seite).

### Orte (Locations)
Stammdaten der Orte: Städte, Stationen, Refineries, Trading Posts (inkl. ausgeblendeter). Wird vom [Persönlichen Inventar](Persoenliches-Inventar), den [Raffinerie-Aufträgen](Raffinerie) und der [Preis-Übersicht](Materialien) genutzt.

### Schiffsdaten
Stammdaten Schiffe: **Hersteller** und **Schiffstypen** (inkl. ausgeblendeter). Hier liegt auch die Aktion **„Alle unfitted"** (im Menü **„⋯"** oben rechts), die mit Bestätigung alle Schiffe auf „nicht einsatzbereit" zurücksetzt. Wird vom [Hangar](Hangar) genutzt.

### Materialien
Stammdaten Materialien: Name, Kategorie, Standard-Preise, Sichtbarkeit. Über „versteckte anzeigen" sieht man auch nur aus dem SC-Wiki stammende, noch nicht freigegebene Einträge und kann sie sichtbar schalten. Speist die [Material-Übersicht](Materialien), das [Lager](Lager) und die Profitberechnung.

### Material-Aliase

Zuordnungstabelle, die externe Namen/Codes auf interne Materialien abbildet. Sorgt dafür, dass der Sync und die Anzeige dieselbe Ware erkennen, auch wenn sie unterschiedlich heißt. Die Materialauswahl ist ein Suchfeld: Beim Tippen werden die ersten 25 Treffer angezeigt; weitertippen grenzt ein.

Je Alias pflegst du:

- **Quelle** — aus welchem System der Alias stammt: **SC Wiki**, **UEX** oder **Raffinerie-Bildschirm** (also ein im Spiel auf dem Refinery-Bildschirm abgelesener Name).
- **Externer Name** — wie die Ware in der Quelle heißt.
- **Material** — das interne Material, dem der Alias zugeordnet wird.
- **Externer Key**, **Externe UUID** und **Externer Code** — optionale technische Kennungen, mit denen die Quelle die Ware identifiziert.
- **Notiz** — freie Anmerkung.

Die Liste der bestehenden Aliase zeigt zusätzlich, **wer** den Eintrag angelegt hat (Spalte „Erstellt von"; automatisch angelegte Aliase erscheinen als `system`).

### Qualitätsstufen

Die Stufen, in denen ein Auftrag die Qualität eines Materials fordert (siehe
[Warenaufträge](Warenauftraege#qualitätsstufen)). Je Stufe pflegst du:

- **Code** — kurze Kennung in Großbuchstaben (z. B. `GOOD`), eindeutig.
- **Mindestqualität** — 0 bis 1000, eindeutig. Bestand ab diesem Wert erfüllt die Stufe.
- **Bezeichnung (DE)** und **Bezeichnung (EN)** — so erscheint die Stufe in Auswahlfeldern und Listen.
- **Sortierung** und **aktiv**.

Die Stufe mit Mindestqualität 0 („Keine") gibt es immer; sie lässt sich weder deaktivieren noch
löschen. Sobald ein Auftrag oder eine Eintragung eine Stufe nutzt, lässt sich ihre **Mindestqualität
nicht mehr ändern** und sie lässt sich nicht mehr löschen — stattdessen **deaktivierst** du sie: Sie
verschwindet aus den Auswahlfeldern, bestehende Aufträge behalten sie. Alte Aufträge mit früher
freien Mindestqualitäten (z. B. 800) tragen eine solche deaktivierte Stufe „Mindestens 800".
Jede Änderung steht im Audit-Log der Aufträge.

### Blueprints
Die gesyncten Crafting-Baupläne als Tabelle je Bau-Slot: welche Zutat über ihre Qualität welchen Stat-Beitrag liefert. Je Stat gibt es einen Schieberegler von min. bis max. Zutat-Qualität, der den finalen Stat-Wert live berechnet. Filterbar nach Output-Item oder Wiki-Schlüssel. (Reine Datenbank — getrennt von den persönlichen Bauplänen der Mitglieder, siehe [Persönliches Inventar](Persoenliches-Inventar).)

### Standard-Blueprints
Baupläne, die **jedem Account automatisch gutgeschrieben** werden. Per Produktsuche aufnehmen und wieder entfernen; bestehende Zuweisungen bleiben beim Entfernen erhalten. Die Liste aktualisiert sich dabei ohne Neuladen der Seite. Lässt sich beim Aufnehmen ein Teil der Auswahl nicht übernehmen, bleiben genau diese Einträge in der Auswahl stehen und können erneut abgeschickt werden.

### UEX-Daten
Konsolidierte Sicht der UEX-Integration: Städte, Raumstationen, Outposts und POIs nach Sternensystem gruppiert, mit den Terminals unter dem jeweiligen Ort. Eingang für die Preis-Übersicht und die Profitberechnung (siehe [Handel](Materialien)). Über das Suchfeld lässt sich nach System-, Orts- oder Terminalnamen filtern.

Oben auf der Seite stehen der **letzte UEX-Sync** (Zeitpunkt des jüngsten automatischen Abgleichs, in deiner lokalen Zeit; „noch nicht gesynct", solange kein Lauf erfolgt ist) und eine Reihe **Zusammenfassungs-Zähler** — Anzahl der Sternsysteme, Städte, Raumstationen, Außenposten, POIs und Terminals. Jeder Ort führt zusätzlich seine eigene Anzahl Orte und Terminals mit.

#### Überschreibungen je Ort und Terminal

Pro Ort und Terminal kannst du die von UEX gelieferten Werte mit einem Dreifach-Schalter überschreiben:

- **Loading Dock** (je Ort und je Terminal) — gibt an, ob es eine Ladebucht gibt. Drei Optionen: **UEX** (den von UEX gemeldeten Wert übernehmen), **Yes** oder **No** (manuell erzwingen).
- **Autoload** (je Terminal) — analog mit **UEX / Yes / No**: legt fest, ob das Terminal automatisch belädt.

Der aktive Schalter ist hervorgehoben. Unter dem Terminal-Schalter steht ein kleiner Hinweis **„UEX: …"** mit dem zuletzt gesyncten UEX-Wert; weicht deine manuelle Überschreibung davon ab, färbt sich dieser Hinweis warnend ein (Amber), damit eine Abweichung vom letzten Sync sofort auffällt.

#### Terminal-Sichtbarkeit

Je Terminal gibt es außerdem einen **Anzeigen/Ausblenden**-Schalter. Ausgeblendete Terminals tauchen in den nutzerseitigen Auswahlen (z. B. Preis-Übersicht, Profitberechnung) nicht mehr auf, bleiben hier aber für eine spätere Wiederanzeige erreichbar. Änderungen an Schaltern und Sichtbarkeit werden direkt gespeichert, ohne die Seite neu zu laden.

### P4K-Import
Einen aus dem Spiel extrahierten JSON-Katalog (Hersteller, Items, Schiffe, Commodities, Blueprints) hochladen. Der Import läuft im Hintergrund: jeder Upload erzeugt zunächst eine **Vorschau (Trockenlauf)**, die du prüfst und dann **anwendest** — erst das Anwenden schreibt in die Datenbank. Neue, bisher unbekannte Spiel-Datensätze werden nur angelegt, wenn du das Seeding aktivierst.

## Kartellbank

### Bank-Reset
Menü-Eintrag **„Bank-Reset"** (Administration → *Kartellbank*), Seite **„Bank-Administration"** — gefährliche Wartungsaktionen der [Kartellbank](Kartellbank). Hier liegt der **Wipe-Reset** („Wipe-Reset ausführen"): setzt nach einem Star-Citizen-Wipe alle Kontosalden und Halter-Bestände der gesamten Bank auf 0. Die Aktion ist nicht umkehrbar und durch einen Bestätigungsdialog abgesichert, in den du `WIPE` eintippen musst; das Hauptbuch behält die historischen Buchungen und ergänzt je Bestand eine Wipe-Reset-Gegenbuchung.

Die Bank-Änderungen stehen zusammen mit allen anderen Bereichen im einheitlichen **Audit-Log** unter *System & Daten* (Bereich „Bank", siehe unten).

## System & Daten

### Systemeinstellungen
Globale Konfiguration (alles in einem Formular):

- **Auftragsverwaltung** — **„Tage bis gelbe Markierung"** und **„Tage bis rote Markierung"**: ab wie vielen Tagen ein Warenauftrag gelb bzw. rot gefärbt wird.
- **Raffinerie** — **„Rundungsmodus (Units -> SCU)"**: Aufrunden (Ceil) oder Abrunden (Floor).
- **Operationen** — **„Überweisungsgebühr (%)"**: die In-Game-Überweisungsgebühr; sie wird vom Auszahlungsbetrag jedes Teilnehmers einer [Operation](Operationen) abgezogen und gilt ebenso für die Buchungen der [Kartellbank](Kartellbank).
- **Beförderungssystem pro Staffel** — schaltet das gesamte [Beförderungssystem](Befoerderungssystem) je Staffel an/aus (Daten bleiben beim Deaktivieren erhalten).
- **Auftragsbearbeitung pro Staffel** — legt fest, welche Staffeln als **verantwortliche (bearbeitende) Einheit** eines [Warenauftrags](Warenauftraege) wählbar sind.
- **Auftragsbearbeitung pro Spezialkommando** — legt fest, welche SKs Aufträge abarbeiten dürfen (SKs anderer Bereiche können Aufträge aufgeben, aber nicht bearbeiten).

### Verbundene Anwendungen
Hier legst du fest, welche Anwendungen außerhalb des Basetools — etwa VerseKit oder der SC Extractor — Daten mit dem Basetool austauschen dürfen. Mitglieder verbinden eine solche Anwendung selbst und bestätigen dabei jede Berechtigung einzeln; ohne Eintrag hier lehnt das Basetool jede Anfrage der Anwendung ab.

- **Datenaustausch ein/aus** — der globale Schalter oben auf der Seite. Ausgeschaltet lehnt das Basetool jede Anfrage jeder Anwendung ab, für alle Mitglieder. Beide Richtungen fragen vorher nach.
- **Anwendung registrieren** — Client-ID (so, wie die Anwendung in Keycloak heißt; danach nicht mehr änderbar), Name, Berechtigungen, optional eine **Mindestversion** (ältere Versionen werden abgelehnt), ein Link zu **Datenschutz und Sicherheitskontakt** und eigene **Limits** (Anfragen pro Minute, Schreibzugriffe pro Tag, jeweils je Mitglied). Leer bleiben die Standardwerte: 120 Anfragen pro Minute, 500 Schreibzugriffe pro Tag; höchstens gehen 1200 pro Minute und 5000 pro Tag. Namen, die „Basetool" enthalten, sind nicht erlaubt. Registriere nur Anwendungen, die öffentlich zugelassen sind – sie stehen in der [Liste der zugelassenen Anwendungen](https://github.com/krt-profit/basetool/blob/main/docs/legal/approved-clients.md), und zwar mit den Berechtigungen, die dort für sie eingetragen sind.
- **Bearbeiten** — zusätzliche Berechtigungen fragen vorher nach. Eine Anwendung kann neue Berechtigungen erst nutzen, wenn ein Mitglied sie beim nächsten Verbinden bestätigt.
- **Sperren / Freigeben** — Sperren fragt vorher nach und wirkt sofort für alle Mitglieder; Freigeben stellt den Zugang wieder her. Löschen lässt sich eine Anwendung nicht.
- **Verbundene Mitglieder / Zuletzt aktiv** — wie viele Mitglieder die Anwendung gerade verbunden haben und wann sie zuletzt genutzt wurde. Getrennte Installationen zählen nicht mit.
- **Fehlerrate** — wie oft eine Anwendung abgelehnt wird oder scheitert, zeigt das Grafana-Dashboard „Basetool operations"; der Link steht unter der Tabelle.
- **Zurücknehmen** — nimmt die Änderungen einer Anwendung **bei allen Mitgliedern** zurück, etwa nach einer fehlerhaften oder bösartigen Version. Im Dialog wählst du, **seit wann** (in deiner Ortszeit, höchstens so weit zurück, wie das Journal reicht – üblicherweise 90 Tage), und kannst auf einen **Bereich** (Blueprints, Lager, Schiffe) oder eine einzelne **Installation** eingrenzen. **„Prüfen"** zeigt, wie viele Mitglieder und Einträge betroffen sind; erst danach lässt sich das Zurücknehmen starten, und es fragt noch einmal nach. Die Anwendung wird dabei **zuerst gesperrt**, damit sie währenddessen nichts mehr schreibt – freigeben musst du sie danach selbst. Es gelten dieselben Regeln wie beim [Zurücknehmen eines Mitglieds](Verbundene-Anwendungen#änderungen-zurücknehmen): Was danach jemand anderes geändert hat, bleibt, und Materialbörse-Angebote kommen nicht zurück. Jedes betroffene Mitglied bekommt eine Benachrichtigung.
- **Zurückgenommene Änderungen** — die Liste unter der Tabelle zeigt die letzten Läufe mit Umfang, Status und Fortschritt und aktualisiert sich, solange einer läuft. **„Details"** listet, was nicht zurückgesetzt wurde: Einträge, die danach geändert wurden oder nicht mehr vorhanden sind, und Mitglieder, bei denen es fehlgeschlagen ist. Ein fehlgeschlagener Lauf lässt sich einfach neu starten; er nimmt nur noch zurück, was noch nicht zurückgenommen ist.

Jede Änderung landet im [Audit-Log](#audit-logs) unter „Verbundene Anwendungen".

### Benachrichtigungsregeln
Der Regel-Editor für die [Benachrichtigungen](Benachrichtigungen). Pro Regel legst du fest, welches Ereignis sie auslöst und über Selektoren (z. B. eine Rolle, eine auf die Einheit bezogene Rolle oder ein konkreter Nutzer), wer benachrichtigt wird. Regeln lassen sich im laufenden Betrieb anlegen, bearbeiten, an-/abschalten und löschen — auch die vorkonfigurierten. Alle Auswahllisten zeigen Klartext statt technischer Namen. Ausführlich: [Benachrichtigungen → Regeln verwalten](Benachrichtigungen#regeln-verwalten-admins).

### Bedarf & Spenden
Unter *Administration* → **Bedarf & Spenden** schaltest du den Bereich [Bedarf & Spenden](Bedarf-und-Spenden) ein oder aus (standardmäßig **aus**), legst die **Bereichsleitung** fest, deren Mitglieder alle Spender sehen, und markierst je Einheit, ob sie **Bedarf melden** und / oder **Spenden annehmen** darf. Jede Änderung steht im [Audit-Log](#audit-logs) unter „Bedarf & Spenden".

### Ankauf
Unter *Administration* → **Ankauf** schaltest du den [Ankauf](Ankauf) ein oder aus (standardmäßig **aus**) und legst fest: die **Bereiche**, deren Bereichsleiter und Bereichskoordinatoren Handelsbeauftragte bestellen (standardmäßig Profit), das **Finanzierungskonto** (ein aktives KRT- oder Sonderkonto), das **Monatslimit** je Handelsbeauftragtem, den **Budgetdeckel** samt Zeitraum, die **Abrechnungsfrist**, die **erlaubten Qualitätsstufen** (ohne Auswahl wird nichts gekauft) und die **Risikoklassen** mit Höchstsumme, Vorkasse-Anteil und der Forderung nach einem bewährten Partner. Jede Änderung steht im [Audit-Log](#audit-logs) unter „Ankauf".

### Audit-Logs
Das einheitliche Aktivitätsprotokoll **aller** mutierenden Aktionen, gebündelt auf einer Seite mit einem Reiter-Umschalter je Bereich. Es deckt **fünfzehn** Bereiche ab: **Bank**, **Lager**, **Aufträge**, **Raffinerie**, **Mein Inventar**, **Missionen**, **Operationen**, **Rollen & Mitglieder**, **Beförderung**, **[Materialbörse](Materialboerse)**, **[Hangar](Hangar)**, **[Blueprints](Persoenliches-Inventar#blueprints)**, **[Verbundene Anwendungen](#verbundene-anwendungen)** (die zugelassenen Anwendungen und der Schalter für den Datenaustausch, das Trennen durch Mitglieder, beendete Zugänge ausgeschiedener Mitglieder, Zurücknehmen und bestätigte große Änderungen) **Bedarf & Spenden** (Bedarfe, Spenden und die Einstellungen der Einheiten) und **Ankauf** (Geschäfte, Zahlungen, Lieferungen, Partner, Bestellungen und Einstellungen). Jeder Eintrag ist lückenlos und unveränderlich; gefiltert wird nach **Zeitraum**, **Akteur**, **Ereignistyp** (je Bereich eigene Ereignistypen) und **Client**; der gewählte Ereignistyp wird je Bereich pro Browser gemerkt, Zeitraum, Akteur und Client starten bewusst frisch. Die Spalte **Client** sagt, über welches Programm eine Änderung kam — Web-Oberfläche, Android-App oder eine zugelassene Fremd-Anwendung, die dann mit ihrem Produktnamen aus dem Verzeichnis der Verbundenen Anwendungen erscheint (auch im Client-Filter); „Ohne Client (System)“ steht bei automatischen Läufen, „Unbekannter Client“ bei einem Programm, das die Installation nicht kennt. Einträge aus der Zeit vor dieser Erweiterung zeigen hier einen Strich — der Wert wurde damals nicht gespeichert und wird nicht nachgetragen. Beim **Bank**-Reiter ist dieser Strich besonders wörtlich zu nehmen: Er bedeutet „nicht erfasst“ und **nicht** „aus der Web-Oberfläche“, denn die Bank-Rollen liegen seit jeher auch beim App-Client. Für einen gewählten Zeitraum lässt sich jedes Log als **PDF** im KRT-Design oder als **JSON** exportieren. Über die **Aufbewahrungs-Bereinigung** löschen Admins je Log alle Einträge, die älter als ein gewähltes Datum sind (vorher empfiehlt sich ein PDF-/JSON-Export; das Löschen ist unwiderruflich und wird selbst protokolliert). Die Seite ist **bewusst nur für Admins** — selbst die Bankleitung sieht das Bank-Log nicht. Audit- und Bank-Protokolle werden außerdem nach **24 Monaten** automatisch gelöscht (siehe [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz)).

### Sync-Berichte
Protokoll der automatischen Synchronisationen (UEX und SC-Wiki), mit Tabs für alle Quellen, nur SC-Wiki oder nur UEX. Berichte lassen sich nach **Alter aufräumen** (alle älter als X Tage löschen, je nach Tab gescopt).

### Discord-Registrierungen
Offene Neuanmeldungen — über [Discord](Discord-Anmeldung) wie per Benutzername/Passwort — **„Freigeben"** oder **„Ablehnen"**. Eine neue Registrierung wartet ohne Freigabe und hat bis dahin keinen Zugriff; nach der Freigabe ist der Account aktiv, Rollen und Einheiten werden danach manuell vergeben. Die Liste zeigt zusätzlich den **Server-Nickname** (den „Nick" im Kartell-Server), damit sich eine neue Anmeldung der Person leichter zuordnen lässt; ist keiner gesetzt, erscheint ein gedämpfter Strich.

Gehört die Anmeldung zu einem **bestehenden** Konto (typisch: Discord-Name weicht vom Basetool-Namen ab), verbindest du sie über **„Verknüpfen"** mit diesem Konto (Dialog „Mit bestehendem Account verbinden", Suche nach Name oder Anzeigename); die neue Registrierung wird dabei verworfen.

Beim **Ablehnen** öffnet sich der Dialog „Registrierung ablehnen", in dem du eine **Begründung (optional)** angeben kannst. Die freigegebene oder abgelehnte Anmeldung verschwindet danach direkt aus der Liste.

Steht neben einem Namen die Markierung **„Callsign doppelt“**, trägt bereits ein anderes Konto denselben Benutzernamen. Die neue Registrierung erbt davon **nichts**. Gibst du sie einfach frei, hat dieses Mitglied danach **zwei** Konten. Kläre also zuerst, ob es sich wirklich um dieselbe Person handelt — dann gehören die beiden Konten zusammengeführt und nicht nebeneinander freigegeben.

Für genau diesen Fall gibt es **„Zusammenführen"**. Du wählst unter „Älteres Konto" das ältere Konto aus, und alles, was ihm *gehört*, wandert auf die Registrierung: Lager, Hangar, persönliches Inventar und Blueprints, Mitgliedschaften und Positionen, Einsatz-Anmeldungen und Auftragszuweisungen, Bankrechte, Benachrichtigungen und Bewertungen. **Nicht** mitwandert, was festhält, *wer etwas getan hat* — Buchungen, Freigaben, Übergaben, das Prüfprotokoll. Das ist Historie und keine Habe: sie umzuschreiben würde kein Konto reparieren, sondern die Vergangenheit fälschen.

Zwei Dinge dazu: Das Zusammenführen **gibt nicht frei** — das bleibt ein eigener Schritt, damit du die Daten reparieren kannst, ohne dich damit schon für die Aufnahme zu entscheiden. Und halten *beide* Konten ein Bank-Konto, bricht die Aktion ab. Zwei Kassenbücher zusammenzulegen ist eine Entscheidung über Geld, keine doppelte Zeile, die man wegwerfen kann; kläre das erst mit der Bankleitung.

Darunter steht eine zweite Tabelle **„Abgelehnte Registrierungen"** — samt Zeitpunkt der Ablehnung. Hast du jemanden versehentlich abgelehnt, holst du ihn dort mit **„Wiederöffnen"** zurück: Ein Bestätigungsdialog erlaubt eine optionale Notiz, danach wandert die Registrierung wieder nach oben in die Warteschlange und du gibst sie wie jede andere frei. Das Wiederöffnen allein schaltet also **noch nichts** frei — es macht nur die Ablehnung rückgängig.

Beide Schritte landen im Freigabe-Protokoll, die Ablehnung und die Wiederöffnung getrennt voneinander. Bereits **freigegebene** Accounts lassen sich nicht wiederöffnen — sie würden dabei ihren Zugang verlieren.

### Persönliche Inventare
Seite „Persönliche Inventare (Admin)" — Verwaltung **fremder** Inventare. Mitglied wählen, dessen Items ansehen/pflegen — z. B. wenn jemand offline ist und Items umgebucht werden müssen. Das zuletzt gewählte Mitglied wird pro Browser gemerkt und beim nächsten Öffnen vorausgewählt (gilt ebenso für die Blueprint-Adminseite). Siehe [Persönliches Inventar](Persoenliches-Inventar).

### Pers. Blueprints (Admin)
Seite „Admin: Blueprints" — dasselbe für die freigeschalteten Baupläne eines Mitglieds (Mehrfach-Hinzufügen und JSON-Import wie auf der Nutzerseite).

---

## Aktive Org-Einheit umschalten

Die aktive Org-Einheit steht im **Anwendungstitel** — im Markentext des Headers und im Browser-Titel. Umgeschaltet wird sie über das Auswahlfeld **„Aktive Org-Einheit"** oben im Menü, über dem Menüfilter — oder im Schnellzugriff (Strg + K) mit der Aktion **„Org-Einheit wechseln"**. Admins können:

- eine konkrete Staffel / ein SK auswählen (pinnen) — alle Listen werden darauf gefiltert,
- **„Alle Org-Einheiten"** wählen — übergreifende Sicht mit zusätzlichen Spalten (Org-Einheit-Kürzel); der Titel zeigt dann „Alle Staffeln".

Die Auswahl bleibt für die Sitzung gespeichert. Nicht-Admins schalten nur zwischen ihren eigenen Mitgliedschaften. Details: [Organisation](Organisation).

> Wie überall im Tool gilt: Bearbeitungen tragen eine Version mit. Ändert jemand denselben Datensatz parallel, erscheint der Hinweis „Konflikt: Jemand war schneller" — über „Aktuelle Werte laden" holst du den aktuellen Stand.
