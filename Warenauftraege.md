# Warenaufträge (Aufträge)

Menü → *Logistik* → **Aufträge** (Reiter **Aufträge**, **Materialbedarf**, **Blueprint-Verfügbarkeit**) — Aufträge decken die Beschaffung von Materialien, Items und aUEC ab. Es gibt drei Auftragsarten:

- **Material-Auftrag** — konkrete Materialien mit Menge und Mindestqualität.
- **Item-Auftrag** — fertige Items (Waffen, Fahrzeug-Items, Rüstung u. a.); das System leitet aus deren Bauplänen automatisch die benötigten Materialien ab.
- **aUEC-Auftrag** — ein Zielbetrag in aUEC.

## Wer am Auftrags-Workflow teilnimmt (Profit-Berechtigung)

Der Auftrags-Workflow ist auf **profit-berechtigte** Org-Einheiten beschränkt. Nur wer Mitglied einer profit-berechtigten Staffel oder eines profit-berechtigten SK ist, darf Aufträge **sehen**, **bearbeiten** und sich für Material-Teilmengen **eintragen**.

Wer ausschließlich in nicht-profit-berechtigten Einheiten ist, sieht die allgemeine Auftrags-Warteschlange **nicht** — darf aber die **eigenen** (von der eigenen Einheit gestellten) Aufträge einsehen und eingeschränkt bearbeiten (siehe [Eigene Aufträge des Auftraggebers](#eigene-aufträge-des-auftraggebers)). Für Aufträge **fremder** Einheiten und die bearbeitende Seite gilt weiterhin:

- Im Menü steht statt der vollen Auftragsliste der Reiter **„Meine Aufträge"** (bzw. **„Neuen Auftrag anlegen"**, wenn du weder die Warteschlange noch eigene Aufträge sehen darfst). Den Reiter „Materialbedarf" gibt es für sie nicht.
- **Ausnahme Bearbeiter:** Bist du bei mindestens einem Auftrag als **Bearbeiter** eingetragen, hast du auch ohne Auftragsrechte den Eintrag **Aufträge** mit dem einen Reiter **„Zugewiesene Aufträge"**, der dir genau diese Aufträge zeigt (siehe unten).
- Die Auftragsliste zeigt dann nur die **eigenen** gestellten Aufträge; das Detail eines **fremden** Auftrags wird abgewiesen.
- Bearbeiten, Eintragen und die übrigen Aktionen der bearbeitenden Seite stehen ihnen nicht offen.

## Sichtbarkeit: bearbeitende Einheit vs. Auftraggeber

Jeder Auftrag trägt **zwei** Org-Einheiten — und nur die erste steuert die Sichtbarkeit:

| Feld | Bedeutung | Wirkung |
|---|---|---|
| **Bearbeitende Einheit** (verantwortlich) | wer den Auftrag abarbeitet — der **Profit-Bereich** oder eine aktive Staffel bzw. ein aktives Spezialkommando unterhalb des Bereichs | **steuert die Sichtbarkeit** |
| **Auftraggeber** | für wen der Auftrag ist (beliebige Org-Einheit) | gewährt **keine** Sichtbarkeit; frei editierbar |

Daraus folgt die Sichtbarkeitsregel:

- **Bearbeitende Einheit = Staffel** → Auftrag ist **privat** (nur diese Staffel).
- **Bearbeitende Einheit = Spezialkommando** → Auftrag ist für **alle profit-berechtigten Mitglieder sichtbar** und bildet eine gemeinsame Warteschlange (siehe [Material-Eintragungen](#material-eintragungen-material-claims)).

> Die bearbeitende Einheit wird beim Anlegen gewählt und ist danach **nicht** über das normale Bearbeiten-Formular änderbar, sondern nur über das gezielte **Umschreiben**: ein Staffel-Logistiker nur als **Eskalation** des eigenen Staffel-Auftrags an ein SK (Staffel → SK).

> **Aufträge anlegen setzt ein Konto voraus.** Ein öffentliches Auftragsformular ohne Anmeldung gibt es seit dem 28.08.2026 nicht mehr.

### Eigene Aufträge des Auftraggebers

Auch wenn der Auftraggeber grundsätzlich **keine** Sichtbarkeit auf die allgemeine Warteschlange gewährt, darf ein **Mitglied der auftraggebenden Einheit** die von seiner Einheit **gestellten** Aufträge einsehen und — solange **noch nichts geliefert** wurde — eingeschränkt bearbeiten (auch dann, wenn die Einheit **nicht** profit-berechtigt ist). Das gilt für **jedes** Mitglied der anfordernden Einheit (auf Einheiten-Ebene, nicht pro Person).

- **Ansehen** — unter **„Meine Aufträge"** und auf der Detailseite, in einer **reduzierten** Ansicht: **ohne** den Bearbeiter-Bereich, **ohne** die interne Materialübersicht/den Sammelfortschritt und ohne die Blaupausen-Abdeckung. Sichtbar bleiben die eigenen bestellten Positionen, der Kommentar und der Status.
- **Bearbeiten** (nur solange **keine** Übergabe protokolliert ist) — Mengen ändern, **noch nicht gelieferte** Materialien/Items hinzufügen oder entfernen, die **Mindestqualität** anpassen (eine der [Qualitätsstufen](#qualitätsstufen)) und den **Kommentar** bearbeiten. Wird ein Material/Item entfernt, werden die zugeordneten **Lagerbestände** automatisch gelöst. Ab der **ersten Übergabe** ist der Auftrag für den Auftraggeber komplett **eingefroren**.
- Der Auftraggeber kann **nicht** die bearbeitende oder auftraggebende Einheit, den Status, die Priorität oder das Handle ändern — das bleibt der bearbeitenden Seite vorbehalten.
- Ändert der Auftraggeber einen Auftrag, werden die **Offiziere und Leads der bearbeitenden Einheit** benachrichtigt (siehe [Benachrichtigungen](Benachrichtigungen)).

> Hinweis: Derzeit kann der Auftraggeber in der Oberfläche nur **Material**-Aufträge bearbeiten; **Item-Aufträge** kann er ansehen, aber nicht ändern.

## Lifecycle

| Status | Bedeutung |
|---|---|
| **Offen** | Frisch angelegt, noch nicht in Bearbeitung. |
| **In Bearbeitung** | Material/Items werden beschafft und übergeben. |
| **Abgelehnt** | Wurde abgelehnt (z. B. nicht beschaffbar). |
| **Abgeschlossen** | Erledigt — alles übergeben. |

Ein Statuswechsel auf *Abgeschlossen* oder *Abgelehnt* trennt alle verknüpften Lagereinträge vom Auftrag und friert die Eintragungen ein (Bestätigungsdialog).

## Liste

Die Liste zeigt eine verdichtete Tabelle:

| Spalte | Inhalt |
|---|---|
| **ID** | Anzeige-ID + Art-Badge (Material / Item) und darunter die **bearbeitende Einheit** (Kürzel der zuständigen Staffel/SK, voller Name als Tooltip) |
| **Prio / Status** | Priorität und Status untereinander |
| **Auftraggeber** | Org-Einheit-Kürzel über dem Handle |
| **Materialien** | je Material Name, benötigte Menge und ein **Sammelfortschritt** (in %) — bei **beiden** Auftragsarten. Bei Item-Aufträgen werden dafür die aus den Bauplänen abgeleiteten Materialien aggregiert und gezeigt (nicht die bestellten Items oder ein Liefer-Zähler). |
| **Aktionen** | Detail öffnen |

Alte Aufträge werden nach Alter eingefärbt (gelb/rot ab bestimmten Altersschwellen).

Der Sammelfortschritt einer Materialzeile ist `angerechneter Lagerbestand / benötigte Menge` (auf 100 % begrenzt); angerechnet wird der dem Auftrag **zugeordnete** Lagerbestand des Materials, und zwar jeder Eintrag **nur einer** Qualitätsstufe — siehe [Wie Bestand angerechnet wird](#wie-bestand-angerechnet-wird).

### Filter

- **Meine · Zu bearbeiten · Alle** — wer die Warteschlange sehen darf, wählt mit diesem Schalter, welche Aufträge die Liste zeigt. Die Wahl merkt sich der Browser.
  - **Meine** — die von der eigenen Einheit **gestellten** Aufträge (reduzierte Ansicht wie unter „Meine Aufträge", ohne Staffel-Filter).
  - **Zu bearbeiten** — die Aufträge, für die **deine eigene Einheit** die **bearbeitende Einheit** ist: deine Staffel bzw. dein Spezialkommando, sofern es unter „Auftragsbearbeitung" freigeschaltet ist. Hast du im Einheiten-Umschalter eine Einheit gewählt, sind es nur deren Aufträge. Der Status-Filter gilt weiter (Standard: Offen + In Bearbeitung), der Staffel-Filter entfällt. Hier steht nie mehr als unter „Alle".
  - **Alle** — die ganze Warteschlange, die du sehen darfst.
- Status und Staffel liegen hinter dem Knopf **„Filter"**; die Zahl daran zeigt, wie viele gesetzt sind, aktive Filter stehen zusätzlich als Chips unter der Werkzeugleiste. Einen „Filtern"-Knopf gibt es nicht mehr — die Liste aktualisiert sich sofort.
- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgelehnt / Abgeschlossen); Default Offen + In Bearbeitung. Der Filterzustand wird **lokal im Browser** (pro Browser) gespeichert und bleibt über Neuladen erhalten.
- **Staffel** — ein Auswahl-Dropdown, in dem du die anzuzeigenden Staffeln **ankreuzst** (alle aktiven Staffeln, standardmäßig sind **alle ausgewählt**). Angezeigt werden dann nur Aufträge, deren **bearbeitende oder auftraggebende** Einheit eine der angehakten Staffeln ist. Das ist ein reiner **Anzeige-Filter** — die tatsächliche Sichtbarkeit regelt weiterhin die bearbeitende Einheit (s. o.). Der Filterzustand wird **lokal im Browser** (pro Browser) gespeichert und bleibt über Neuladen erhalten.

Die **Materialliste je Auftragszeile** ist **ein- und ausklappbar** (Umschalter je Zeile, **standardmäßig eingeklappt**); ob eine Zeile auf- oder zugeklappt ist, wird ebenfalls **lokal im Browser** (pro Browser) gemerkt und bleibt über Filterwechsel und Neuladen erhalten.

### Seiten-Navigation

Die Liste lädt **seitenweise** — nicht alle Aufträge auf einmal. Unter der Tabelle steht eine Seiten-Navigation samt Größenauswahl **50 / 100 / 200** (Default **100**). Die Seite ist bewusst groß gewählt, damit die Priorisierung der aktiven Warteschlange auf eine Seite passt. Die aktiven **Status**- und **Staffel**-Filter bleiben beim Blättern und beim Wechsel der Seitengröße erhalten.

### Drag-Reorder für Logistiker

Logistiker (und höher) können Zeilen neu sortieren — das schreibt die Priorität. Dafür hat jede Zeile in der Spalte **Prio** zwei Pfeil-Schaltflächen (**nach oben** / **nach unten**), die den Auftrag um einen Platz verschieben; mit der Tastatur geht es mit **Alt + Pfeil hoch/runter** auf der fokussierten Zeile. Der Fokus bleibt auf dem verschobenen Auftrag, und ein Screenreader sagt die neue Position an. Am Desktop kannst du Zeilen zusätzlich per Drag & Drop ziehen; am Handy und Tablet nimmst du die Pfeile. Sortieren zwei Logistiker gleichzeitig um, kommen sie sich dabei nicht ins Gehege.

## Auftrag anlegen

Die Seite **„Neuer Auftrag"** erreichst du über den Knopf **„Neuer Auftrag"** in der Auftragsliste (bzw. über **„Neuen Auftrag anlegen"** im Menü, falls du die Liste nicht sehen darfst). Oben wählst du die **Auftragsart**.

**Gemeinsam:** bearbeitende Einheit (nur profit-fähige), Auftraggeber, **Handle** (ingame-Kontakt) und ein optionaler **Kommentar** (max. 1000 Zeichen).

- **Auftraggeber:** Der Auftraggeber kann eine Staffel, ein SK, ein **Bereich** oder die **Organisationsleitung (OL)** sein.
- **Material-Auftrag:** Materialzeilen mit Material, Menge und **Mindestqualität** — eine der [Qualitätsstufen](#qualitätsstufen), z. B. „Gut (650+)" oder „Keine", wenn keine bestimmte Qualität gefordert ist (Voreinstellung „Gut (650+)"). Dasselbe Material zweimal mit derselben Stufe wird beim Speichern zu einer Zeile zusammengefasst. Über **„Aus scmdb importieren"** im Kopf des Abschnitts Materialien lassen sich Materialien aus einem externen Export einlesen (öffnet ein Fenster). Jede Materialzeile hat rechts einen Papierkorb zum Entfernen; unten zeigt die Leiste laufend, was du gerade anlegst (z. B. „2 Materialien · 96 SCU · für ALPHA"), daneben **„Auftrag anlegen"**.
- **Item-Auftrag:** Item-Zeilen mit Item, **Bauplan** (wird je Item geladen), Anzahl und Qualität je abgeleitetem Material. Die Item-Suche findet nach dem Namen; eine Schiffskomponente zeigt in der Liste zusätzlich Größe, Grad und Klasse, z. B. „FR-66 · S1 · A · Militär" — ebenso beim Bearbeiten eines Item-Auftrags und bei den vorgeschlagenen Unterbaugruppen. Das System leitet aus den Bauplänen die Materialien ab, aggregiert sie über den ganzen Auftrag — getrennt nach Qualitätsstufe und Mengentyp (SCU / Stück) — und zeigt sie in der Vorschau.
- **aUEC-Auftrag:** Gib den Zielbetrag ein. Als bearbeitende Einheit ist der Profit-Bereich
  vorausgewählt, wenn er zur Auswahl steht. Du kannst eine andere berechtigte Profit-Einheit wählen.

> Bestand ab Qualität **650** erfüllt **„Gut (650+)"**; Bestand jeder Qualität erfüllt **„Keine"**.

### Qualitätsstufen

Welche Qualität ein Material haben muss, gibst du als **Qualitätsstufe** an. Jede Stufe hat eine
**Mindestqualität** (0 bis 1000): „Keine" (ab 0) nimmt jeden Bestand, „Gut (650+)" nur Bestand ab
Qualität 650. Neue Stufen erscheinen ohne Update in allen Auswahlfeldern. Eine Stufe, die nicht mehr angeboten
wird, bleibt an bestehenden Aufträgen erhalten.

### Wie Bestand angerechnet wird

Lagerbestand wird einem Auftrag und einem Material zugeordnet, nicht einer Qualitätsstufe. Braucht ein
Auftrag dasselbe Material in **mehreren** Stufen (z. B. 0,1 SCU „Gut" und 2,64 SCU „Keine"), verteilt
das Tool den zugeordneten Bestand so, dass **jeder Eintrag nur einmal** zählt:

1. Zuerst wird die Stufe mit der **höchsten** Mindestqualität bedient, dann die nächste.
2. Jede Stufe nimmt dabei zuerst den Bestand mit der **niedrigsten** Qualität, die gerade noch reicht.
3. Was übrig bleibt, zählt bei der **höchsten** Stufe, die der Bestand erfüllt.
4. Bestand unter jeder geforderten Mindestqualität zählt nirgends und ist in der Liste als
   **„Unter Mindestqualität"** markiert.

Beispiel: 2,64 SCU Stileron mit Qualität 681 sind zugeordnet, gebraucht werden 0,1 SCU „Gut" und
2,64 SCU „Keine". Dann zählen 0,1 SCU für „Gut" und 2,54 SCU für „Keine" — es fehlen also noch
0,1 SCU. Klappst du eine Materialzeile auf, siehst du unter jeder Stufe nur die Einträge, die ihr
angerechnet werden, und bei geteilten Einträgen den Anteil („0,100 SCU von 2,640 SCU angerechnet").

## Auftrag bearbeiten / Detail

Die Detailseite hat oben einen **Seitenkopf**, darunter eine Übersichtskarte und **Kennzahlen**, und die einzelnen Abschnitte liegen jeweils auf einem eigenen **Reiter**.

- **Seitenkopf** — **„← Aufträge"** führt zurück zur Liste. Daneben steht **„Auftrag #…"** mit der **Art** (Material / Item) und dem **Status**. Rechts die Aktionen **„Bearbeiten"** bzw. **„Items bearbeiten"** (siehe unten).
- **Übersichtskarte** — eine kompakte **Fakten-Leiste** mit Erstellt am, vergangenen Tagen, Priorität, **Auftraggeber**, **bearbeitender Einheit** (nur via Umschreiben änderbar) und Handle. Der Kommentar steht als abgesetzter Hinweis darunter.
- **Kennzahlen** — vorneweg **„Geliefert / benötigt"** mit Fortschrittsbalken und „… % geliefert": bei Item-Aufträgen gelieferte gegen bestellte Stück, bei Material-Aufträgen die über Übergaben gelieferte Menge gegen den Gesamtbedarf (SCU und Stück jeweils in einer eigenen Zeile). Danach bei **Material-Aufträgen** **Materialien erfüllt** und **Offene Menge**, bei **Item-Aufträgen** **Offene Materialmenge**, dazu **Eingetragen (Claims)** (nur bei SK-Aufträgen) und **Übergaben**.
- **Reiter** — bei **Material-Aufträgen**: *Bedarf · Übergaben · Bearbeiter · Verknüpft*; bei **Item-Aufträgen**: *Items · Materialien · Hersteller · Übergaben · Bearbeiter · Verknüpft*. Ein Reiter erscheint nur, wenn er etwas zeigt: *Materialien* fehlt, solange kein Materialbedarf abgeleitet ist, *Übergaben*, solange es keine gibt und du keine erfassen darfst, *Verknüpft*, solange nichts falsch zugeordnet ist. Der Reiter **Herstellung** zeigt, wer die Items craften kann (Blaupausen-Abdeckung); **gebucht** wird die Herstellung im Reiter **Items** (siehe unten). Der Reiter-Zähler zeigt die Zeilenzahl des Abschnitts. Der aktive Reiter steht in der Adresse und lässt sich mit den **Pfeiltasten** wechseln.

- **Status** — Logistiker+ setzen ihn über ein Dropdown in der Übersichtskarte (mit Bestätigung).
- **Bearbeiten** (Logistiker+) — bei Material-Aufträgen öffnet **„Bearbeiten"** ein Fenster (Auftraggeber, Handle, Kommentar, Materialzeilen). Bei **Item-Aufträgen** führt **„Items bearbeiten"** zum vorausgefüllten Anlegen-Formular; die Materialien werden aus den (ggf. geänderten) Bauplänen neu abgeleitet. Sobald eine Item-Übergabe protokolliert wurde, sind die Item-Zeilen **eingefroren**.
  - **Bereits erfasste Herstellungen bleiben erhalten.** Eine bestehende Item-Zeile wird beim Speichern aktualisiert und nicht neu angelegt — die Spalte **Hergestellt** behält ihren Wert. Ist auf einer Zeile schon etwas hergestellt, gilt für sie: das **Item** lässt sich nicht mehr wechseln, die **Anzahl** nicht unter die bereits hergestellte Menge senken, und die Zeile lässt sich nicht mehr **entfernen** (der Entfernen-Knopf entfällt; stattdessen steht die hergestellte Menge unter der Zeile). Der **Bauplan** bleibt änderbar — genau darüber wird eine Zeile mit veraltetem Rezept repariert (siehe [Items](#items-nur-item-auftrag)).
  - **Nicht mehr im Spiel.** Ein Item oder Bauplan, der nicht mehr in den Spieldateien steht, lässt sich nicht speichern — weder neu noch auf einer bestehenden Zeile. Wähle vor dem Speichern einen anderen Bauplan; ist schon etwas hergestellt, lässt sich das Item nicht mehr wechseln, und der Auftrag bleibt dann so, wie er ist.
- **Auftraggeber-Bearbeitung** (Mitglied der auftraggebenden Einheit, auch ohne Logistiker-Flag) — dasselbe Material-Modal in reduzierter Form (nur Materialzeilen, Mindestqualität und Kommentar), solange der Auftrag **noch keine Übergabe** hat; siehe [Eigene Aufträge des Auftraggebers](#eigene-aufträge-des-auftraggebers).
### Items (nur Item-Auftrag)

Bei einem **Item-Auftrag** zeigt der Reiter **Items** die Tabelle mit den fertigen Items, der bestellten Anzahl sowie **Hergestellt** und **Geliefert** (jeweils mit **Fortschrittsbalken**) und **Ausstehend** (zählt mit jeder Item-Übergabe hoch). Für Logistiker+ enthält dieselbe Tabelle auch das Buchen der Herstellung (siehe [Herstellung erfassen](#herstellung-erfassen-nur-item-auftrag)): je Zeile ein **Pfeil**, der den **Bedarf je Stück** ausklappt, und als letzte Spalte die Aktion **„Herstellung erfassen"**.

- **Typ, Größe, Grad und Klasse** — Neben dem Namen zeigt eine Schiffskomponente dieselben Chips wie das Lager: ihren Typ, Größe und Grad sowie ihre Klasse, z. B. `FR-66 [SCHILD] [S1 · A] [MILITÄR]`. So siehst du sofort, welche Variante bestellt ist. Andere Items zeigen ihre Kategorie, z. B. „Handwaffe". Dieselben Chips stehen bei der Item-Übergabe, in deren Verlauf und in der Itemsammelübersicht.
- **Unterbaugruppen-Markierung** — Items, die nicht direkt bestellt wurden, sondern als Teil eines übergeordneten Items aus dessen Bauplan stammen (z. B. eine verbaute Komponente), tragen die Markierung **„Unterbaugruppe"** hinter dem Namen. So ist auf einen Blick erkennbar, was eigenständig bestellt und was als Zwischenstufe abgeleitet wurde.
- **Items ohne ableitbare Materialien** — Konnte für ein bestelltes Item aus seinem Bauplan **kein** Material abgeleitet werden (z. B. weil die Zutaten unbekannt sind oder selbst nur aus Items bestehen), erscheint über den Materiallisten ein **Warnhinweis** „Items ohne ableitbare Materialien" mit der Liste der betroffenen Items. Hinweis aus dem System: dann den Bauplan prüfen oder fehlende Zutaten manuell ergänzen — sonst taucht das Item in keiner Material- oder Sammelliste auf.
- **Markierung „Rezept veraltet"** — Der beim Anlegen gewählte Bauplan wird gegen das Item geprüft. Der Bauplan-Abgleich mit dem SC-Wiki kann später aber ändern, **welches Item ein Bauplan überhaupt herstellt**; die Auftragszeile bleibt dann an ihrem alten Bauplan hängen und zeigt die Materialien eines **fremden Rezepts** an. Solche Zeilen tragen hinter dem Item-Namen die Markierung **„Rezept veraltet"**. Der angezeigte **Bedarf je Stück** und die aggregierten Materialien dieser Zeile sind dann **nicht** verlässlich. Reparatur: den Auftrag einmal über **„Items bearbeiten"** öffnen und speichern — die Zeile wird dabei aus einem Bauplan neu abgeleitet, der das Item tatsächlich herstellt. Bereits erfasste Herstellungen bleiben dabei erhalten.

### Bearbeiter (mit Notiz)

Der Reiter **Bearbeiter** listet die Nutzer, die den Auftrag abarbeiten. Jeder, der den Auftrag sieht, kann sich über **„Mich eintragen"** selbst ein- und wieder austragen; ein Logistiker+ kann beliebige Nutzer zuweisen und entfernen.

Zu jedem Bearbeiter-Eintrag gehört eine optionale **Notiz** (Freitext, max. **500 Zeichen**) — z. B. „mache ich am Wochenende" oder welchen Teil jemand übernimmt. Die Notiz ist für **alle sichtbar, die den Auftrag sehen**.

- Die **eigene** Notiz darf jeder pflegen, der sich selbst einträgt — auch ohne Logistiker-Flag.
- **Fremde** Bearbeiter-Einträge und Notizen darf nur ein **Logistiker+** ändern (gleiche Selbst-oder-Logistiker-Regel wie beim Ein-/Austragen).
- Ein leerer Text löscht die Notiz. Das Bearbeiten einer Notiz kollidiert nie mit einer Auftrags-Änderung (eigene Version) — eine veraltete Notiz-Änderung wird als Konflikt abgewiesen.

Der ganze Bearbeiter-Bereich aktualisiert sich beim Ein-/Austragen und Notiz-Ändern **ohne Seiten-Reload**.

> Der **Auftraggeber** in seiner reduzierten Ansicht (siehe [Eigene Aufträge des Auftraggebers](#eigene-aufträge-des-auftraggebers)) sieht den Bearbeiter-Bereich **nicht**.

### „Ich bearbeite" und Bearbeiter von außerhalb der Einheit

Über der Auftragsliste wählst du mit dem Umschalter **„Meine · Ich bearbeite · Zu bearbeiten · Alle"**, welche Aufträge du siehst. **„Ich bearbeite"** zeigt genau die Aufträge, bei denen du als Bearbeiter eingetragen bist (mit Fortschritt). Welche Auswahlpunkte du bekommst, hängt von deinen Rechten ab: Wer die Warteschlange sehen darf, hat alle vier (ohne „Meine", wenn er keine eigenen Aufträge stellen kann). Wer sie nicht sehen darf, aber irgendwo Bearbeiter ist, bekommt **nur „Ich bearbeite"** (und „Meine", falls er eigene Aufträge hat). Einen Auftrag, dem du als Bearbeiter zugewiesen bist, siehst du auch unter „Alle", selbst ohne Zugang zur normalen Auftragsliste. Dieselbe Liste zeigt auch die Dashboard-Kachel [Ich bearbeite](Startseite-und-Dashboard).

Ein Logistiker darf **jedes aktive Konto** als Bearbeiter eintragen, auch aus einer Einheit, die den Auftrag nicht bearbeitet. Die Auswahl nennt zuerst die Mitglieder der bearbeitenden Einheit, bei allen anderen steht ihre Einheit dabei.

Wer so als **externer Bearbeiter** eingetragen ist:

- sieht **diesen einen Auftrag vollständig** (Material, Fortschritt, Bearbeiter, Notizen), aber ohne die Auftraggeber-Felder, und findet ihn unter „Alle" und „Ich bearbeite",
- darf **seine eigene Notiz** pflegen und **sich selbst austragen** — sonst nichts; Status, Positionen, Eintragungen und Übergaben bleiben bei der bearbeitenden Einheit,
- behält den Zugriff, **solange der Eintrag besteht** — auch wenn der Auftrag abgeschlossen ist oder er die Einheit verlässt. Der Zugriff endet, wenn der Eintrag entfernt wird.

Kollegen derselben Einheit, die nicht eingetragen sind, sehen den Auftrag dadurch nicht. Das Eintragen und Entfernen externer Bearbeiter wird im Protokoll gesondert festgehalten.

### Reiter „Hersteller": Blaupausen-Abdeckung (nur Item-Auftrag)

Bei einem **Item-Auftrag** zeigt der Reiter **Hersteller** die **Blaupausen-Abdeckung**: welche Mitglieder der **bearbeitenden** Einheit die Baupläne der bestellten Items besitzen — und welchen konkreten Bauplan jeweils.

- Die Ansicht ist **personenzentriert** (eine Zeile je besitzendem Mitglied mit den tatsächlich gehaltenen Bauplänen) und ergänzt eine **Pro-Item-Übersicht** (je bestelltem Item die Anzahl der Mitglieder mit passendem Bauplan; Items, die **niemand** besitzt, sind als Lücke markiert).
- Gezählt wird über die **Varianten-Familie**: Ein Basis-Item und seine kosmetischen Varianten zählen in **beide** Richtungen (z. B. `Fresnel Energy LMG` ↔ `Fresnel "Molten" Energy LMG`). **Magazine** zählen nie zur Waffe.
- Zusätzlich erscheinen Nutzer, die ihre Baupläne organisationsweit **freigegeben** haben, auch dann als Besitzer, wenn sie **nicht** Mitglied der bearbeitenden Einheit sind — mit einem dezenten „kein Einheits-Mitglied"-Hinweis.
- Besitzer werden nur über ihren **Anzeigenamen** genannt.
- Das Panel ist einklappbar (Überschrift = Umschalter, startet aufgeklappt).
- Über den Schalter **„Varianten mitzählen"** legen Bearbeiter (Logistiker+) fest, ob die Abdeckung kosmetische Varianten der bestellten Items mitzählt (Standard) oder **nur exakt die bestellte Variante** — hilfreich, wenn genau eine Variante gefordert ist und Mitglieder mit anderen Varianten die Zahl sonst verfälschen. Die Wahl wird **am Auftrag gespeichert**, gilt für **alle Betrachter** und das Panel aktualisiert sich ohne Neuladen. Nur Bearbeiter sehen den Schalter.

> **Sichtbarkeit der Abdeckung ist strenger als der Auftrag selbst.** Die namentliche Abdeckung sehen **nur Mitglieder der bearbeitenden Einheit**. Ein SK-Auftrag ist zwar für alle profit-berechtigten Mitglieder lesbar — wer ihn aber nur über die gemeinsame SK-Warteschlange sieht, bekommt den Abschnitt gar nicht angezeigt. Die organisationsweite Bauplan-Freigabe ändert nur, *wessen* Baupläne gezählt werden, nicht, *wer* die Ansicht öffnen darf.

Die Bauplan-Besitzstände werden im [Persönlichen Inventar](Persoenliches-Inventar) gepflegt; diese Ansicht ist nur lesend.

### Herstellung erfassen (nur Item-Auftrag)

Bei einem **Item-Auftrag** erfassen Bearbeiter (Logistiker+) direkt im Reiter **Items**, wie viele Einheiten eines bestellten Items bereits **hergestellt** wurden — unabhängig von der Auslieferung. Je Item lässt sich über den **Pfeil** der **Bedarf je Stück** (aus dem Bauplan abgeleitet) ausklappen, und die letzte Spalte trägt die Aktion **„Herstellung erfassen"**. Vollständig hergestellte Items sind mit **„vollständig"** markiert.

Beim Buchen (Dialog **„Herstellung erfassen"**):

- **Anzahl herstellen** wählen (höchstens die noch offene Menge).
- Pro benötigtem Material wird der **Bedarf** angezeigt (Rezeptmenge je Stück × Anzahl). Du weist die Menge aus den dem Auftrag **zugeordneten Lagereinträgen** zu — je Eintrag mit Besitzer, Ort, Qualität und verfügbarer Menge. Ein Abgleich-Chip zeigt live **benötigt · zugewiesen · Rest**; **„Herstellung buchen"** ist erst möglich, wenn jeder Materialblock den Bedarf **exakt** deckt. Jede eingetragene Menge zählt dabei so, wie das Material sie führt: SCU auf drei Nachkommastellen, Stückware als ganze Zahl — eine vierte Nachkommastelle wird gerundet, bevor abgeglichen und gebucht wird.
- **Qualität:** Fordert die Item-Zeile ein Material in einer [Qualitätsstufe](#qualitätsstufen) (z. B. „Gut (650+)"), stehen Einträge unter dieser Mindestqualität ausgegraut mit **„Unter Mindestqualität"** in der Liste und lassen sich nicht verbrauchen. Die Einträge sind nach Qualität sortiert, die **niedrigste passende** zuerst, und die Mengen sind damit **vorausgefüllt** — du kannst jede Zahl ändern. Wird ein Eintrag gerade einer **höheren** Stufe eines anderen Bedarfs angerechnet, zeigt ein Hinweis **„Wird für … angerechnet"**; verbrauchen darfst du ihn trotzdem.
- Pro Material gibt es die Option **„Nicht ausbuchen"**: Ist sie angehakt, wird dieses Material von der Lagerentnahme ausgenommen — sein Bedarf entfällt im Abgleich und sein verknüpfter Lagerbestand bleibt unverändert. So lässt sich die Herstellung buchen, ohne einzelne Materialien aus dem Lager abzuziehen (z. B. wenn du sie außerhalb des Tools beschafft hast).
- **Einbuchen der produzierten Items**: Der Dialog fragt außerdem, **wo** und **bei wem** die hergestellten Items eingelagert werden — Lager-**Ort**, **Eigentümer** (Standard: du) und dessen **Org-Einheit**. Als Org-Einheit ist die gewählte Org-Einheit vorausgewählt, wenn der Eigentümer dort Mitglied ist, sonst seine einzige Einheit; passt nichts davon, steht dort „-- Bitte wählen --“, und die Herstellung lässt sich erst nach einer Auswahl buchen. Standardmäßig wird der neue Bestand **dem Auftrag zugeordnet**; als **persönlich** markierter Bestand wird nie zugeordnet (der Haken „dem Auftrag zuordnen" ist dann gesperrt und abgewählt). Ohne gewählten Ort lässt sich die Herstellung nicht buchen.
  Als **Eigentümer** kannst du nur Mitglieder wählen, deren Lager du auch sonst verwalten darfst (dieselbe Regel wie beim [Einbuchen im Lager](Lager)). **„Als persönlichen Eintrag einlagern"** ist nur möglich, wenn du selbst als Eigentümer eingetragen bist — für jemand anderen lehnt das Basetool eine persönliche Einlagerung ab.
- Beim Buchen werden die zugewiesenen **Lagerbestände entsprechend reduziert** (ein vollständig aufgebrauchter Eintrag wird entfernt; als **„Nicht ausbuchen"** markierte Materialien bleiben unangetastet), der Hergestellt-Zähler des Items erhöht und die produzierten Items als **Item-Bestand ins Lager eingebucht** — sichtbar in der [Items-Ansicht des Lagers](Lager#materialien--items-zwei-ansichten), auch für andere gerade geöffnete Lager-Ansichten ohne Neuladen. Der verknüpfte Bestand und die Materialübersicht aktualisieren sich ebenfalls ohne Neuladen.
- Der **aggregierte Materialbedarf** (Reiter *Materialien*) und die Kennzahl **„Offene Materialmenge"** zeigen nur noch den Bedarf für die **noch nicht hergestellten** Einheiten. Jede Herstellung verringert den aggregierten Bedarf anteilig — egal ob das Material ausgebucht oder als „Nicht ausbuchen" markiert wurde; eine vollständig hergestellte Position trägt 0 bei. Die Eintragungen-Zielmenge (bei öffentlichen SK-Aufträgen) bleibt hingegen auf dem vollen Auftragsbedarf.

**Item-Bestand am Auftrag:** Unter der Items-Tabelle zeigt das Panel **„Item-Bestand"** den dem Auftrag zugeordneten Lagerbestand je bestelltem Item — mit Besitzer, Ort, zugeordneter Stückzahl sowie Bestellt/Hergestellt als Kontext. Je Eintrag lässt sich dort der **Geliefert**-Haken setzen (wie bei der Materialsammlung). Das Panel aktualisiert sich live: Herstellungs-Buchungen und Lager-Änderungen anderer Nutzer erscheinen ohne Neuladen.

> **Auslieferung setzt Herstellung voraus.** Ein Item kann höchstens so oft **übergeben** werden, wie es bereits **hergestellt** wurde. Die Item-Übergabe selbst verbraucht **kein** Material mehr — der Materialabzug passiert ausschließlich bei der Herstellung. Für Altbestand gilt bereits Ausgeliefertes automatisch als hergestellt.

### Material-Übergabe (mit PDF-Protokoll)

Logistiker+ dokumentieren die Übergabe an den Auftraggeber im Reiter **Übergaben** über **„Übergabe erfassen"**: Es öffnet sich der gleichnamige Dialog (Zeitpunkt, Empfänger, Staffel, übergebene Lagereinträge mit Menge), gespeichert wird mit **„Übergabe speichern"**. Bei Item-Aufträgen heißen Knopf und Dialog genauso.

Braucht der Auftrag ein Material in **mehreren** [Qualitätsstufen](#qualitätsstufen), wählst du je Position unter **„Anrechnen auf"**, für welche Stufe die übergebene Menge zählt. Angeboten werden nur Stufen, deren Mindestqualität der Eintrag erfüllt; vorausgewählt ist die Stufe, der der Eintrag gerade angerechnet wird. Willst du einen Eintrag auf zwei Stufen aufteilen, füge ihn ein zweites Mal hinzu und wähle dort die andere Stufe. Was eine Stufe nicht mehr braucht, wird auf die nächste passende Stufe angerechnet. Ein Eintrag unter jeder geforderten Mindestqualität lässt sich nicht übergeben. Die übrigen Zuordnungen eines Materials werden erst gelöst, wenn **alle** seine Stufen erfüllt sind. Mehrere Teil-Übergaben sind möglich; zu jeder gibt es ein **PDF-Übergabeprotokoll** zum Download (vor dem Speichern auch als Vorschau). Bei Item-Aufträgen werden Items stückweise übergeben (**Item-Übergabe**, höchstens die bereits **hergestellte** Menge), und der Auftrag schließt automatisch ab, sobald alle Items geliefert sind.

> **Item-Bestand bei der Lieferung.** Bei der Item-Übergabe bucht das Tool automatisch so viele Stück aus dem dem Auftrag zugeordneten [Item-Lagerbestand](Lager#materialien--items-zwei-ansichten) aus, wie geliefert wurden — höchstens den zugeordneten Bestand, älteste Einträge zuerst. Der bei der Herstellung eingelagerte und dem Auftrag zugeordnete Bestand verschwindet damit nach vollständiger Lieferung wieder aus dem Lager. Fehlt zugeordneter Bestand (etwa bei Positionen, die vor Einführung der Item-Bestandsführung hergestellt wurden), wird die Lieferung trotzdem gebucht — die Übergabe wird nie blockiert. Die Abbuchung ist im „Item-Bestand"-Panel des Auftrags und im Lager sofort (auch bei anderen Betrachtern) sichtbar.

### Materialsammelübersicht

Im Reiter **Übergaben** eines Material-Auftrags verlinkt (Knopf **„Materialsammelübersicht"**). Hier verwaltest du alle dem Auftrag zugeordneten Lagereinträge gebündelt — **Besitzer** und **Standort** je Eintrag umstellen und Einträge als **geliefert** markieren (alles inline ohne Reload).

Das Gegenstück für die Items eines Item-Auftrags ist die **„Itemsammelübersicht"** (Knopf im Reiter **Übergaben** eines Item-Auftrags, für Logistiker+): alle dem Auftrag zugeordneten Item-Bestände mit **Item** (bei einer Schiffskomponente mit Typ, Größe, Grad und Klasse wie im Lager), **Besitzer**, **Standort**, **Menge** (samt „von … im Bestand") und dem Haken **Geliefert**. Besitzer, Standort und Lieferstatus änderst du direkt in der Zeile, ohne Neuladen; **„Zurück zum Auftrag"** führt zurück.

Im Lagerbestand eines Auftrags erscheinen Einsätze, die du nicht sehen darfst, ohne Namen.

### Lagerbestand zuordnen — nur an passende Aufträge

Lagerbestand lässt sich nur einem Auftrag zuordnen, der das Material **wirklich benötigt**. Das **„Auftrag"-Dropdown** im [Lager](Lager) (und der Einlager-Dialog der [Raffinerie](Raffinerie)) bietet daher nur Aufträge an, die das jeweilige Material brauchen — über **beide** Auftragsarten hinweg, also auch bei Item-Aufträgen (deren Bedarf aus den Bauplänen abgeleitet ist). Bereits bestehende **Fehlzuordnungen** (Bestand an einem Auftrag, der das Material gar nicht enthält) werden auf der Auftrags-Detailseite als **Warnhinweis** aufgelistet, damit man sie auflösen kann.

## Materialbedarf (auftragsübergreifend)

Die Auftrags-Detailseite beantwortet „was braucht **dieser** Auftrag". Die Seite **Materialbedarf**
(Menü → *Logistik* → *Aufträge* → Reiter **Materialbedarf**, nur für Mitglieder, die auch die Auftragsverwaltung sehen) beantwortet die Frage davor:
**was muss meine Einheit über alle laufenden Aufträge hinweg insgesamt noch beschaffen?**

Berücksichtigt werden alle Aufträge, die du sehen darfst und die **offen** oder **in Bearbeitung**
sind. Abgeschlossene und abgelehnte Aufträge zählen nie mit. Beide Auftragsarten fließen ein:
Material-Aufträge über ihre Materialzeilen, Item-Aufträge über den aus den Bauplänen abgeleiteten
Materialbedarf.

Die Seite ist nach **bearbeitender Einheit** gegliedert — also nach der Staffel bzw. dem
Spezialkommando, das den Auftrag abarbeitet und das Material folglich beschaffen muss. Innerhalb
einer Einheit steht eine Zeile je Material und Qualitätsstufe mit vier Werten:

| Spalte | Bedeutung |
|---|---|
| **Bedarf** | Was über alle Aufträge dieser Einheit zusammen noch gebraucht wird. Bereits übergebene bzw. hergestellte Anteile sind schon abgezogen. |
| **Bestand** | Wie viel zugeordneter Lagerbestand dieser Qualitätsstufe **angerechnet** wird (siehe [Wie Bestand angerechnet wird](#wie-bestand-angerechnet-wird)) — dieselbe Zahl wie im jeweiligen Auftrag. |
| **Eintragungen** | Wie viel Staffeln auf Spezialkommando-Aufträgen **zugesagt** haben. |
| **Offen** | `Bedarf − Bestand` — was tatsächlich noch zu sammeln ist. |

> **Eintragungen zählen nicht als Bestand.** Eine Eintragung ist eine Zusage, kein eingelagertes
> Material — sie verringert die Spalte **Offen** deshalb bewusst nicht. Sonst würde eine Sammelfahrt
> mit Mengen planen, die noch niemand gebucht hat.

Jede Materialzeile lässt sich **aufklappen** und zeigt dann, aus welchen Aufträgen sich der Bedarf
zusammensetzt — mit Auftragsnummer (verlinkt), Status und dem jeweiligen Anteil an Bedarf, Bestand
und Eintragungen. Die Zeilen starten **eingeklappt**; welche du geöffnet hast, merkt sich der Browser
lokal und bleibt über Neuladen und Live-Aktualisierungen erhalten.

### Filtern und sortieren

Oben sitzt ein **Filter**-Knopf. Er öffnet die Filter als kleines Fenster (auf dem Smartphone als
Blatt von unten), das beim Laden der Seite immer geschlossen ist, und zeigt, wie viele Filter gerade
aktiv sind, damit eine verkürzte Tabelle nie unerklärt bleibt. Die Spalte **Deckung** zeigt als
Balken, wie viel des Bedarfs schon durch Bestand (grün) und Eintragungen (gelb) gedeckt ist.
Gefiltert werden kann nach:

- **Material** — Mehrfachauswahl aller Materialien, die auf der Seite vorkommen, mit Suchfeld für
  lange Listen. Die Suche blendet nur Einträge im Auswahlfeld aus, sie ändert die Tabelle nicht.
- **Qualität** — je Qualitätsstufe ein Haken, z. B. „Gut (650+)" und/oder „Keine".
- **Gedeckte ausblenden** — versteckt alle Materialien, deren Spalte **Offen** auf 0 steht, deren
  Bedarf also bereits durch zugeordneten Bestand gedeckt ist.

> **Nur Bestand zählt als gedeckt.** Ein Material, für das es lediglich **Eintragungen** gibt, bleibt
> sichtbar — zugesagt ist nicht eingelagert.

Die Spaltenüberschriften **Material**, **Bedarf**, **Bestand**, **Eintragungen** und **Offen** sind
anklickbar: erster Klick sortiert aufsteigend, der zweite absteigend, der dritte stellt die
ursprüngliche Reihenfolge wieder her. Die Sortierung gilt für **alle** Einheiten-Tabellen gleich,
damit sie vergleichbar bleiben.

Filter- und Sortierauswahl merkt sich der Browser lokal und stellt sie nach dem Neuladen sowie nach
einer Live-Aktualisierung wieder her.

Die Seite ist reine Anzeige — gebucht und zugeordnet wird weiterhin im [Lager](Lager) und in der
Materialsammelübersicht des einzelnen Auftrags.

## Material-Eintragungen (Material-Claims)

Nur bei einem Auftrag, der von einem **Spezialkommando** bearbeitet wird, erscheinen in der Materialtabelle zusätzliche Spalten:

- **Eingetragen** — welche Staffel welche Teilmenge übernommen hat. Gibt es bei beiden Auftragsarten.
- **Offen** — benötigt minus Summe der Eintragungen. Gibt es **nur bei Material-Aufträgen**.

Im Reiter *Materialien* eines **Item-Auftrags** fehlt die Spalte „Offen" bewusst: Eintragungen zielen dort auf den **vollen** Auftragsbedarf, während „Gesamtmenge" daneben nur den Bedarf der **noch nicht hergestellten** Einheiten zeigt. Sobald etwas hergestellt war, stand in derselben Zeile also mehr „offen" als überhaupt „gebraucht" — kein Fehler in den Zahlen, sondern zwei verschiedene Bezugsgrößen nebeneinander. Wie viel du höchstens eintragen kannst, nennt weiterhin der Eintragen-Dialog.

So melden sich Staffeln für Teilmengen der gemeinsamen SK-Warteschlange:

- Pro Material-/Qualitäts-Eimer hat eine Staffel **genau eine** Eintragung (erneutes Eintragen aktualisiert sie); die Summe darf die benötigte Menge **nicht** überschreiten (kein Overclaim — schon im Browser geprüft).
- Eintragungen sind reine **Signale** — sie verschieben kein Lager und sind für alle sichtbar.
- Über **„Eintragen"** (je Materialzeile — bei Item-Aufträgen in der Spalte *Eingetragen*, bei Material-Aufträgen in der Spalte *Offen*) öffnet sich ein Modal (Staffel + Menge); ein Stift-Symbol an einer bestehenden Eintragung öffnet sie zum **Bearbeiten** oder **Zurückziehen**.
- **Eintragen/Ändern/Zurückziehen** darf der Logistiker/Offizier der eigenen Staffel sowie der Logistiker bzw. Lead/Offizier des bearbeitenden SK.

## aUEC-Aufträge nach einem Währungs-Wipe

Löscht ein Star-Citizen-Patch das Geld im Spiel, folgen auch die aUEC-Aufträge dem Spiel, sobald der [Patchwechsel](Patchwechsel) im Basetool erfasst ist — egal, in welchem Status ein Auftrag ist. Maßgeblich ist die Live-Zeit des Patches:

- **Gemeldete Bestände:** Was ein Geldhalter zur Live-Zeit für den Auftrag hielt und heute noch hält, wird als **Fehlbetrag** ausgebucht. In der Geldhistorie des Auftrags steht dafür ein eigener Eintrag „… aUEC als Fehlbetrag erfasst“ mit dem Hinweis „Patchwechsel 4.4“ (die Bezeichnung des Patches). Geld, das nach der Live-Zeit gemeldet wurde, bleibt.
- **Bereitstellung und Anrechnung von Zusagen bleiben bestehen:** Was bereitgestellt wurde, zählt weiter als bereitgestellt. Ziel, Übergabe an den Auftraggeber und Status des Auftrags ändern sich nicht. Bei einem abgeschlossenen oder stornierten Auftrag fällt damit das Restgeld von vor dem Patch weg.
- **Bankvorgänge:** Wartet ein Bankvorgang des Auftrags seit vor der Live-Zeit auf die Bank, wird er zusammen mit seinem Bankantrag storniert; unter den Bankvorgängen steht dann „Durch Patchwechsel 4.4 storniert“. Wurde dafür im Spiel schon gezahlt, bleibt das Geld wie nach jeder Stornierung gebunden, bis es korrigiert oder neu eingereicht ist.
- **Zusagen:** Offene Zusagen von Einheiten, die vor der Live-Zeit gegeben wurden, enden mit dem Vermerk „Zusage durch den Währungs-Wipe eines Patchwechsels beendet“. Bereits angerechnete Teile bleiben in der Historie. Wer weiter beitragen will, gibt eine neue Zusage.
- Eine Benachrichtigung gibt es dafür nicht; offene Seiten aktualisieren sich von selbst.

Was derselbe Wipe in der Bank auslöst, steht unter [Kartellbank](Kartellbank#nach-einem-währungs-wipe).

## Benachrichtigungen zum Auftrag

Neben der Meldung über einen neuen Auftrag (siehe [Benachrichtigungen](Benachrichtigungen)) meldet das Tool: wenn ein Auftrag an eine andere Einheit übergeben wird (an die neue Einheit), wenn ein Auftrag abgeschlossen, abgelehnt oder gelöscht wird (an die anfragende Einheit), wenn du einem Auftrag zugewiesen wirst und wenn eine Material-Zusage von dir automatisch zurückgezogen wird. Jede Art kannst du unter Profil → Benachrichtigungen abbestellen.

## Live-Aktualisierung

Betrachten mehrere Nutzer dieselbe Auftrags-Fläche, erscheinen Änderungen **live, ohne die Seite neu zu laden**.

- **Warteschlange (Liste):** Legt jemand einen Auftrag an oder ändert die Priorität, ziehen alle anderen Betrachter der Warteschlange automatisch nach, **jeder in seiner eigenen Filter- und Seitenansicht**. Wer gerade selbst eine Zeile zieht, wird dabei nicht gestört.
- **Materialbedarf:** Legt jemand einen Auftrag an, schließt ihn ab oder ändert den einem Auftrag zugeordneten Lagerbestand, rechnet die Übersicht bei allen Betrachtern neu — ohne Neuladen und ohne die aufgeklappten Zeilen zu schließen.
- **Detailseite:** Ändert jemand Status, Bearbeiter, Materialien, **Herstellung**, Übergaben oder eine Eintragung eines Auftrags, aktualisiert sich die Ansicht bei anderen Betrachtern desselben Auftrags; Status-, Bearbeitungs- und Löschaktionen ziehen zusätzlich die Warteschlange aller Betrachter nach.

Bearbeitest du selbst gerade etwas (Dialog offen), wird die Aktualisierung über einen **„Aktualisierungen verfügbar"**-Hinweis aufgeschoben statt aufgedrängt.

## Wer darf was?

| Aktion | Mitglied | Logistiker | Offizier |
|---|:-:|:-:|:-:|
| Auftrag anlegen (Material & Item) | x | x | x |
| Liste / Detail ansehen (allgemeine Warteschlange) | x¹ | x¹ | x¹ |
| Materialbedarf ansehen (auftragsübergreifend) | x¹ | x¹ | x¹ |
| Eigene (von der eigenen Einheit gestellte) Aufträge ansehen — reduziert | x⁵ | x⁵ | x⁵ |
| Eigene gestellte Aufträge eingeschränkt bearbeiten (nur solange keine Übergabe) | x⁵ | x⁵ | x⁵ |
| Sich selbst als Bearbeiter ein-/austragen, eigene Notiz pflegen | x¹ | x¹ | x¹ |
| Fremde Bearbeiter/Notizen ändern | | x¹ | x¹ |
| Blaupausen-Abdeckung eines Item-Auftrags ansehen | x² | x² | x² |
| Bearbeiten (Status, Material/Items, Priorität, Übergabe) | | x¹ | x¹ |
| Herstellung erfassen (Item-Auftrag) | | x¹ | x¹ |
| Material-Eintragung (SK-Auftrag) | | x¹ | x¹ |
| Bearbeitende Einheit umschreiben | | x³ | x³ |

¹ Nur für Mitglieder einer **profit-berechtigten** Org-Einheit (s. o.); wer nur in nicht-profit-berechtigten Einheiten ist, kann anlegen **und** die eigenen gestellten Aufträge eingeschränkt einsehen/bearbeiten (Fußnote ⁵), aber die allgemeine Warteschlange nicht durchsuchen.
² Nur für Mitglieder der **bearbeitenden** Einheit (strenger als die normale Auftrags-Sichtbarkeit).
³ Nur als **Eskalation** des eigenen Staffel-Auftrags an ein SK.
⁵ **Auftraggeber-Recht:** Mitglieder der **anfordernden** Einheit (auch nicht-profit-berechtigt) — reduzierte Ansicht **ohne** Bearbeiter und Materialübersicht; Bearbeitung nur solange der Auftrag **noch nicht geliefert** ist. Siehe [Eigene Aufträge des Auftraggebers](#eigene-aufträge-des-auftraggebers).

Die maßgebliche, vollständige Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Optimistic Locking

Jede Auftrags-Änderung trägt eine Version. Bearbeitet jemand denselben Auftrag parallel, scheitert das Speichern mit dem Hinweis „Konflikt: Jemand war schneller" — dann über „Aktuelle Werte laden" den aktuellen Stand holen und erneut versuchen. Notiz-Änderungen am Bearbeiter haben ihre eigene Version und kollidieren nicht mit Auftrags-Änderungen.

## Verwandte Seiten

- [Organisation](Organisation) — Staffeln, Spezialkommandos und Profit-Berechtigung.
- [Lager](Lager) — die Lagereinträge, die einem Auftrag zugeordnet und übergeben werden.
- [Handel](Materialien) — der Material-Katalog hinter den Auftragszeilen.
- [Persönliches Inventar](Persoenliches-Inventar) — Bauplan-Besitzstände hinter der Blaupausen-Abdeckung.
- [Patchwechsel](Patchwechsel) — was ein Star-Citizen-Patch im Basetool ändert.