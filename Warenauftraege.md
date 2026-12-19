# Warenaufträge (Aufträge)

Menü → *Logistik* → **Aufträge** (Reiter **Aufträge**, **Materialbedarf**, **Blueprint-Verfügbarkeit**) — Aufträge decken die Beschaffung von Materialien, Items und aUEC ab. Es gibt drei Auftragsarten:

- **Material-Auftrag** — konkrete Materialien mit Menge und Mindestqualität.
- **Item-Auftrag** — fertige Items (Waffen, Fahrzeug-Items, Rüstung u. a.); das System leitet aus deren Bauplänen automatisch die benötigten Materialien ab.
- **aUEC-Auftrag** — ein Zielbetrag in aUEC.

## Wer Aufträge sieht und bearbeitet

Aufträge arbeitet der **Profit-Bereich** ab: der Bereich selbst und seine aktiven Staffeln und Spezialkommandos (SK). Maßgeblich ist die tatsächliche Mitgliedschaft — direkt im Bereich, in einer seiner Staffeln oder SKs oder über eine Leitungsposition darüber. Mitgliedschaften in deaktivierten Einheiten oder ohne die Rolle KRT-Mitglied zählen nicht.

- **Profit-Mitglieder sehen alle Aufträge** aller drei Arten — Liste, Detail und [Materialbedarf](#materialbedarf-auftragsübergreifend) —, egal ob eine Staffel, ein SK oder der Bereich sie bearbeitet und egal, welche Org-Einheit gerade gewählt ist.
- **Wer nicht zu Profit gehört**, sieht die Aufträge, bei denen eine seiner Einheiten (bzw. die gewählte) Auftraggeber oder bearbeitende Einheit ist oder war oder als Staffel beteiligt ist, dazu die Aufträge, bei denen er als [Bearbeiter](#bearbeiter-mit-notiz) eingetragen ist, und aUEC-Aufträge, bei denen er selbst Geldhalter oder Zahlungsempfänger ist.
- **Wer einen Auftrag sehen darf, sieht ihn ganz**: Fortschritt, Bearbeiter und Notizen, Beiträge, Übergaben sowie Besitzer und Ort des zugeordneten Lagerbestands. Eigene Grenzen haben nur der Reiter [Hersteller](#reiter-hersteller-blaupausen-abdeckung-nur-item-auftrag), Einsätze, die du nicht sehen darfst (sie erscheinen ohne Namen), und Bankdaten.

Ändern darf, wer in einer beteiligten Einheit **Schreibrechte** hat: wer dort Logistiker ist oder eine Leitungsposition hat, auch über die Bereichs- oder Organisationsleitung. Ist im Menü eine Org-Einheit gewählt, gelten die Schreibrechte nur in ihr. Reine Mitglieder lesen. Was jede Seite darf, steht unter [Wer darf was?](#wer-darf-was).

Gehört die bearbeitende Einheit nicht mehr zur gültigen Profit-Hierarchie (etwa weil sie deaktiviert wurde), zeigt der Auftrag einen Hinweis darauf. Er lässt sich dann nur noch lesen und [umschreiben](#verantwortung-umschreiben).

## Bearbeitende Einheit und Auftraggeber

Jeder Auftrag trägt **zwei** Org-Einheiten:

| Feld | Bedeutung |
|---|---|
| **Bearbeitende Einheit** (verantwortlich) | wer den Auftrag abarbeitet — der **Profit-Bereich** oder eine seiner aktiven Staffeln bzw. SKs |
| **Auftraggeber** | für wen der Auftrag ist — jede aktive Org-Einheit, auch ein Bereich oder die Organisationsleitung |

Die bearbeitende Einheit wählst du beim Anlegen; danach änderst du sie nur über **„Verantwortung umschreiben"**.

> **Aufträge anlegen setzt ein Konto voraus.** Ein öffentliches Auftragsformular ohne Anmeldung gibt es seit dem 28.08.2026 nicht mehr.

### Verantwortung umschreiben

Schreibberechtigte der bearbeitenden Einheit geben einen Auftrag über das **„…"-Menü** im Seitenkopf → **„Verantwortung umschreiben"** an eine andere Einheit ab. Das Fenster zeigt die **aktuell verantwortliche** Einheit und bietet als **neue verantwortliche Einheit** den Profit-Bereich und seine aktiven Staffeln und SKs an. Das geht bei jeder Auftragsart und in jedem Status, auch nach Übergaben. Auftragsnummer, Auftraggeber und Verlauf bleiben; Lagerbestand und Geld bewegen sich nicht.

- Wird eine unterstützende Staffel selbst verantwortlich, endet ihre Unterstützung; ihre Beiträge bleiben.
- Bei einem aUEC-Auftrag endet die offene [Geldzusage](#geldzusagen) der bisherigen Einheit, wenn sie den Auftrag danach nicht weiter unterstützt („Zusage nach Abgabe der Verantwortung beendet").
- Die Auftraggeber-Seite kann nicht umschreiben.

### Staffelunterstützung

Aktive Staffeln des Profit-Bereichs können einen Auftrag unterstützen, den eine andere Einheit bearbeitet — bei Material-, Item- und aUEC-Aufträgen. Der einklappbare Bereich **„Staffelunterstützung"** steht in einer eigenen Box unter den Reitern, bei aUEC-Aufträgen also direkt unter den Bearbeitern. Er zeigt zugeklappt die Kürzel der aktiv unterstützenden Staffeln; aufgeklappt listet er alle Beteiligungen mit **„Unterstützung beenden"** und darunter **„Staffel hinzufügen"**. Er startet zugeklappt, und ob er offen oder zu ist, merkt sich dein Browser. Du siehst ihn, sobald eine Staffel beteiligt ist oder du eine hinzufügen darfst.

- Eine Staffel ist je Auftrag höchstens einmal beteiligt. SKs, der Bereich und die bearbeitende Staffel selbst unterstützen nicht.
- **Hinzufügen und beenden** dürfen Schreibberechtigte einer Staffel für die eigene Staffel und Schreibberechtigte der bearbeitenden Einheit für jede passende Staffel, solange der Auftrag offen oder in Bearbeitung ist.
- Die erste [Material-Eintragung](#material-eintragungen-material-claims) oder [Geldzusage](#geldzusagen) einer Staffel meldet sie automatisch als Unterstützer an.
- Wird jemand neu als [Bearbeiter](#bearbeiter-mit-notiz) eingetragen und gehört er **genau einer** Staffel an, die den Auftrag unterstützen darf, wird diese Staffel ebenfalls automatisch Unterstützer — solange der Auftrag offen oder in Bearbeitung ist. Gehört er mehreren solchen Staffeln an, passiert nichts; dann meldet ihr eure Staffel wie gewohnt selbst an. Eine Staffel, die schon unterstützt, wird nicht noch einmal angemeldet.
- Endet die Unterstützung, enden die offenen Zusagen der Staffel; erfasste Beiträge bleiben erhalten.

### Eigene Aufträge des Auftraggebers

Schreibberechtigte der **auftraggebenden** Einheit — auch einer Einheit außerhalb von Profit — dürfen ihren Auftrag ändern:

- bei Material-Aufträgen über **„Bearbeiten"** die Materialzeilen, ihre [Mindestqualität](#qualitätsstufen) und den Kommentar, bei Item-Aufträgen über **„Items bearbeiten"** die Item-Zeilen und den Kommentar — **auch nach einer Teillieferung**, aber nie unter die bereits hergestellte, gelieferte oder übergebene Menge (siehe [Bearbeiten](#auftrag-bearbeiten--detail)). Erfasste Herstellungen und Übergaben bleiben. Wird ein Material oder Item entfernt, werden die zugeordneten **Lagerbestände** gelöst.
- bei aUEC-Aufträgen den Zielbetrag und den [Zahlungsempfänger](#zahlungsempfänger) und eigene Übergaben und Rückgaben erfassen,
- den Auftrag [abbrechen und wieder öffnen](#lifecycle).

Handle, Auftraggeber, Priorität, die übrigen Status und die Verantwortung bleiben der bearbeitenden Seite. Reine Mitglieder der auftraggebenden Einheit sehen den Auftrag, ändern ihn aber nicht. Ändert eine Seite den Auftrag, werden die Schreibberechtigten beider Seiten [benachrichtigt](#benachrichtigungen-zum-auftrag).

## Lifecycle

| Status | Bedeutung |
|---|---|
| **Offen** | Frisch angelegt oder wieder geöffnet, noch nicht in Bearbeitung. |
| **In Bearbeitung** | Material, Items oder aUEC werden beschafft und übergeben. |
| **Abgelehnt** | Wurde abgelehnt (z. B. nicht beschaffbar). |
| **Abgeschlossen** | Erledigt — alles übergeben. |
| **Storniert** | Über **„Auftrag abbrechen"** beendet. |

- Den Status setzen Schreibberechtigte der bearbeitenden Einheit über das Auswahlfeld in der Übersichtskarte; einen abgelehnten oder abgeschlossenen Auftrag können sie dort auch zurücksetzen. Material- und Item-Aufträge schließen mit der letzten vollständigen Übergabe von selbst ab.
- **aUEC-Aufträge** schließt niemand von Hand ab: Sie werden **Abgeschlossen**, sobald der netto übergebene Betrag den Zielbetrag erreicht (siehe [aUEC-Aufträge](#auec-aufträge)). Das Auswahlfeld gibt es bei ihnen nur, solange sie offen sind.
- **„Auftrag abbrechen"** (bei offenen und laufenden Aufträgen) und **„Auftrag wieder öffnen"** (bei stornierten) stehen Schreibberechtigten beider Seiten zur Verfügung. Ein wieder geöffneter Auftrag ist offen und steht am Ende der Warteschlange.
- Jeder Wechsel auf **Abgelehnt**, **Abgeschlossen** oder **Storniert** fragt nach einer Bestätigung („Statuswechsel bestätigen"): Der Auftrag verlässt die Prioritätsreihenfolge, reservierte Lagerbestände werden freigegeben und offene Zusagen beendet. Der Bestand bleibt im Lager, erfasste Übergaben und Herstellungen bleiben erhalten. Wird der Auftrag wieder geöffnet, kommen Reservierungen und Zusagen nicht zurück.
- Solange ein Auftrag storniert ist, lassen sich keine Übergaben erfassen und kein Bestand zuordnen.

## Liste

Die Liste zeigt eine verdichtete Tabelle:

| Spalte | Inhalt |
|---|---|
| **ID** | Anzeige-ID + Art-Badge (Material / Item / aUEC) und darunter die **bearbeitende Einheit** (Kürzel der zuständigen Staffel/SK, voller Name als Tooltip). Hat eine [verbundene Anwendung](Verbundene-Anwendungen) den Auftrag angelegt, steht neben der Anzeige-ID der Hinweis **„über \<Anwendung>"** |
| **Prio / Status** | Priorität und Status untereinander |
| **Auftraggeber** | Org-Einheit-Kürzel über dem Handle |
| **Materialien** | je Material Name, benötigte Menge und ein **Sammelfortschritt** (in %) — bei Material- und Item-Aufträgen. Bei Item-Aufträgen werden dafür die aus den Bauplänen abgeleiteten Materialien aggregiert und gezeigt (nicht die bestellten Items oder ein Liefer-Zähler); die benötigte Menge ist der Bedarf **aller** bestellten Items und sinkt durch Herstellung und Übergabe nicht. Bei Material-Aufträgen ist es die **geforderte** Menge jeder Zeile, die durch Übergaben ebenfalls nicht sinkt. Der Fortschritt zählt den zugeordneten Lagerbestand und das bereits Übergebene (bei Item-Aufträgen: das in hergestellte Items verbaute Material); ein komplett übergebener oder hergestellter Auftrag steht auf 100 %. |
| **Pfeil** | Die **ganze Zeile** öffnet den Auftrag, auch die aufgeklappte Materialliste. Beim Überfahren wird der Pfeil orange und die Auftragsnummer unterstrichen. Nur der Umschalter der Materialliste und die Prio-Pfeile sind eigene Knöpfe. |

Alte Aufträge werden nach Alter eingefärbt (gelb/rot ab bestimmten Altersschwellen).

Der Sammelfortschritt einer Materialzeile ist `angerechneter Lagerbestand / benötigte Menge` (auf 100 % begrenzt); angerechnet wird der dem Auftrag **zugeordnete** Lagerbestand des Materials, und zwar jeder Eintrag **nur einer** Qualitätsstufe — siehe [Wie Bestand angerechnet wird](#wie-bestand-angerechnet-wird). Bei Item-Aufträgen zählt zusätzlich das Material, das schon in **hergestellten** Items steckt (übergebene eingeschlossen): `(angerechneter Lagerbestand + verbautes Material) / benötigte Menge`. Ein komplett hergestellter Item-Auftrag steht damit auf 100 %.

### Filter

- **Meine · Ich bearbeite · Zu bearbeiten · Alle** (Auftragsumfang) — wählt, welche Aufträge die Liste zeigt; Standard ist „Alle". Die Wahl merkt sich der Browser.
  - **Meine** — die von der eigenen Einheit **gestellten** Aufträge.
  - **Ich bearbeite** — die Aufträge, bei denen du als Bearbeiter eingetragen bist (siehe [unten](#ich-bearbeite-und-bearbeiter-von-außerhalb-der-einheit)).
  - **Zu bearbeiten** — die Aufträge, bei denen eine deiner Einheiten **bearbeitende Einheit** oder **aktiv unterstützende Staffel** ist. Hast du im Einheiten-Umschalter eine Einheit gewählt, zählt nur sie. Aufträge, die der Bereich bearbeitet, stehen hier nur, wenn du direkt Mitglied des Bereichs bist. Hier steht nie mehr als unter „Alle".
  - **Alle** — alle Aufträge, die du sehen darfst.
- **Typ**, **Status** und **Staffel** liegen hinter dem Knopf **„Filter"**; die Zahl daran zeigt, wie viele gesetzt sind, aktive Filter stehen zusätzlich als Chips unter der Werkzeugleiste. Die Liste aktualisiert sich sofort.
- **Typ** — Material, Item oder aUEC.
- **Status** — Mehrfachauswahl (Offen / In Bearbeitung / Abgelehnt / Abgeschlossen / Storniert); Default Offen + In Bearbeitung. Der Filterzustand wird **lokal im Browser** (pro Browser) gespeichert und bleibt über Neuladen erhalten.
- **Staffel** — nur unter „Alle" und nur für Profit-Mitglieder: ein Auswahl-Dropdown, in dem du die anzuzeigenden Staffeln **ankreuzst** (alle aktiven Staffeln, standardmäßig sind **alle ausgewählt**). Angezeigt werden dann nur Aufträge, deren **bearbeitende oder auftraggebende** Einheit eine der angehakten Staffeln ist. Das ist ein reiner **Anzeige-Filter**. Der Filterzustand wird **lokal im Browser** (pro Browser) gespeichert und bleibt über Neuladen erhalten.

Die **Materialliste je Auftragszeile** ist **ein- und ausklappbar** (Umschalter je Zeile, **standardmäßig eingeklappt**); ob eine Zeile auf- oder zugeklappt ist, wird ebenfalls **lokal im Browser** (pro Browser) gemerkt und bleibt über Filterwechsel und Neuladen erhalten.

### Seiten-Navigation

Die Liste lädt **seitenweise** — nicht alle Aufträge auf einmal. Unter der Tabelle steht eine Seiten-Navigation samt Größenauswahl **50 / 100 / 200** (Default **100**). Die Seite ist bewusst groß gewählt, damit die Priorisierung der aktiven Warteschlange auf eine Seite passt. Die aktiven **Status**- und **Staffel**-Filter bleiben beim Blättern und beim Wechsel der Seitengröße erhalten.

### Drag-Reorder für Logistiker

Logistiker (und höher) können Zeilen neu sortieren — das schreibt die Priorität. Dafür hat jede Zeile in der Spalte **Prio** zwei Pfeil-Schaltflächen (**nach oben** / **nach unten**), die den Auftrag um einen Platz verschieben; mit der Tastatur geht es mit **Alt + Pfeil hoch/runter** auf der fokussierten Zeile. Der Fokus bleibt auf dem verschobenen Auftrag, und ein Screenreader sagt die neue Position an. Am Desktop kannst du Zeilen zusätzlich per Drag & Drop ziehen; am Handy und Tablet nimmst du die Pfeile. Sortieren zwei Logistiker gleichzeitig um, kommen sie sich dabei nicht ins Gehege.

## Auftrag anlegen

Anlegen dürfen Schreibberechtigte einer aktiven Einheit — der auftraggebenden oder der bearbeitenden Seite; reine Mitglieder legen keine Aufträge an. Die Seite **„Neuer Auftrag"** erreichst du über den Knopf **„Neuer Auftrag"** in der Auftragsliste oder über **„Neuen Auftrag anlegen"** im [Schnellzugriff](Schnellzugriff). Oben wählst du die **Auftragsart**.

**Gemeinsam:** bearbeitende Einheit (der Profit-Bereich oder eine seiner aktiven Staffeln bzw. SKs), Auftraggeber, **Handle** (ingame-Kontakt) und ein optionaler **Kommentar** (max. 1000 Zeichen).

- **Auftraggeber:** Der Auftraggeber kann eine Staffel, ein SK, ein **Bereich** oder die **Organisationsleitung (OL)** sein.
- **Material-Auftrag:** Materialzeilen mit Material, Menge und **Mindestqualität** — eine der [Qualitätsstufen](#qualitätsstufen), z. B. „Gut (650+)" oder „Keine", wenn keine bestimmte Qualität gefordert ist (Voreinstellung „Gut (650+)"). Dasselbe Material zweimal mit derselben Stufe wird beim Speichern zu einer Zeile zusammengefasst. Über **„Aus scmdb importieren"** im Kopf des Abschnitts Materialien lassen sich Materialien aus einem externen Export einlesen (öffnet ein Fenster). Eine weitere Zeile fügst du über den orange umrandeten Knopf **„Material hinzufügen"** unter der Liste hinzu oder, ohne bis ans Ende zu scrollen, über **„+ Material"** im Kopf des Abschnitts; der Cursor springt dann direkt in die neue Zeile. Jede Materialzeile hat rechts einen Papierkorb zum Entfernen; unten zeigt die Leiste laufend, was du gerade anlegst (z. B. „2 Materialien · 96 SCU · für ALPHA"), daneben **„Auftrag anlegen"**.
- **Item-Auftrag:** Item-Zeilen mit Item, **Bauplan** (wird je Item geladen), Anzahl und Qualität je abgeleitetem Material. Weitere Zeilen über **„Item hinzufügen"** unter der Liste oder **„+ Item"** im Kopf des Abschnitts; der Cursor springt in die neue Zeile. Die Item-Suche findet nach dem Namen; eine Schiffskomponente zeigt in der Liste zusätzlich Größe, Grad und Klasse, z. B. „FR-66 · S1 · A · Militär" — ebenso beim Bearbeiten eines Item-Auftrags und bei den vorgeschlagenen Unterbaugruppen. Das System leitet aus den Bauplänen die Materialien ab, aggregiert sie über den ganzen Auftrag — getrennt nach Qualitätsstufe und Mengentyp (SCU / Stück) — und zeigt sie in der Vorschau.
- **aUEC-Auftrag:** Abschnitt **„1 · Auftrag"** mit bearbeitender Einheit, Auftraggeber, Handle und
  **„Zielbetrag (aUEC)"**, Abschnitt **„2 · Kommentar"** (optional, mit Zähler „n / 1000"). Als
  bearbeitende Einheit ist der Profit-Bereich vorausgewählt, wenn er zur Auswahl steht; du kannst eine
  andere Profit-Einheit wählen. Die Leiste unten zeigt den Zielbetrag und den Auftraggeber.
  Geldhalter, Empfänger und Bankangaben brauchst du zum Anlegen nicht — sie folgen im Auftrag (siehe
  [aUEC-Aufträge](#auec-aufträge)).

> Bestand ab Qualität **650** erfüllt **„Gut (650+)"**; Bestand jeder Qualität erfüllt **„Keine"**.

**Ungespeicherte Eingaben wiederherstellen.** Was du in **„Neuer Auftrag"** eingibst, merkt sich das Basetool bis zum Speichern in diesem Browser-Tab — für jede Auftragsart getrennt. Lädt die Seite neu, etwa nach einem Update oder einer erneuten Anmeldung, wechselt sie in die Auftragsart deiner Eingaben und fragt oben im Formular **„In diesem Tab liegen ungespeicherte Eingaben zu diesem Formular."**: **„Wiederherstellen"** füllt alles wieder aus, Material- und Item-Zeilen eingeschlossen — bei Item-Zeilen auch Bauplan und Qualitäten, sobald sie nachgeladen sind; **„Verwerfen"** löscht die gemerkten Eingaben. Beim Bearbeiten eines Item-Auftrags gibt es das nicht. Mehr dazu unter [Ungespeicherte Eingaben wiederherstellen](Raffinerie#ungespeicherte-eingaben-wiederherstellen).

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

Die Detailseite hat oben einen **Seitenkopf**, darunter eine Übersichtskarte und **Kennzahlen**; die einzelnen Abschnitte liegen jeweils auf einem eigenen **Reiter**, und unter den Reitern folgt die Staffelunterstützung.

- **Seitenkopf** — **„← Aufträge"** führt zurück zur Liste. Daneben steht **„Auftrag #…"** mit der **Art** (Material / Item / aUEC) und dem **Status**; hat eine [verbundene Anwendung](Verbundene-Anwendungen) den Auftrag angelegt, folgt der Hinweis **„über \<Anwendung>"**, der sich nie ändert. Rechts die Aktionen **„Bearbeiten"** bzw. **„Items bearbeiten"** (siehe unten) und das **„…"-Menü** mit **„Verantwortung umschreiben"**, wenn du umschreiben darfst.
- **Übersichtskarte** — eine kompakte **Fakten-Leiste** mit Erstellt am, vergangenen Tagen, Priorität, **Auftraggeber**, **bearbeitender Einheit** (nur via Umschreiben änderbar) und Handle. Der Kommentar steht als abgesetzter Hinweis darunter. Wurde er zuletzt über eine verbundene Anwendung geschrieben, trägt er **„über \<Anwendung>"**, bis jemand den Kommentar im Basetool ändert. Kontakt und Kommentar sind Text des Mitglieds; Links darin sind nicht anklickbar.
- **Auftragsgeld** (nur aUEC-Auftrag) — statt der Kennzahlen der Geldbereich des Auftrags, siehe [aUEC-Aufträge](#auec-aufträge).
- **Kennzahlen** (Material- und Item-Auftrag) — vorneweg **„Geliefert / benötigt"** mit Fortschrittsbalken und „… % geliefert": bei Item-Aufträgen gelieferte gegen bestellte Stück, bei Material-Aufträgen die übergebene Menge, die auf die Materialzeilen angerechnet wurde, gegen die geforderte Menge (SCU und Stück jeweils in einer eigenen Zeile). Eine Überlieferung zählt hier nicht mit. Danach bei **Material-Aufträgen** **Materialien erfüllt** und **Offene Menge**, bei **Item-Aufträgen** **Offene Materialmenge**, dazu **Eingetragen (Claims)** und **Übergaben**.
- **Reiter** — bei **Material-Aufträgen**: *Bedarf · Übergaben · Bearbeiter · Verknüpft*; bei **Item-Aufträgen**: *Items · Materialien · Hersteller · Übergaben · Bearbeiter · Verknüpft*. Ein Reiter erscheint nur, wenn er etwas zeigt: *Materialien* fehlt, solange kein Materialbedarf abgeleitet ist, *Übergaben*, solange es keine gibt und du keine erfassen darfst, *Verknüpft*, solange nichts falsch zugeordnet ist. Der Reiter **Herstellung** zeigt, wer die Items craften kann (Blaupausen-Abdeckung); **gebucht** wird die Herstellung im Reiter **Items** (siehe unten). Der Reiter-Zähler zeigt die Zeilenzahl des Abschnitts. Der aktive Reiter steht in der Adresse und lässt sich mit den **Pfeiltasten** wechseln.
- **Staffelunterstützung** — eine eigene Box unter den Reitern mit dem einklappbaren Bereich (siehe [Staffelunterstützung](#staffelunterstützung)); bei aUEC-Aufträgen folgen darin die [Geldzusagen](#geldzusagen). Die Box erscheint nur, wenn sie etwas zeigt.

- **Status** — Schreibberechtigte der bearbeitenden Einheit setzen ihn über ein Auswahlfeld in der Übersichtskarte; dort stehen auch **„Auftrag abbrechen"** bzw. **„Auftrag wieder öffnen"** (siehe [Lifecycle](#lifecycle)).
- **Bedarf** (Material-Auftrag) — je Materialzeile die **geforderte** Menge, was davon schon **übergeben** wurde, was dem Auftrag **im Lager** zugeordnet ist und ob die Zeile **erfüllt** ist. Erfüllt ist sie, wenn der zugeordnete Bestand den noch offenen Rest deckt. Die geforderte Menge sinkt durch Übergaben nicht.
- **Bearbeiten** (bearbeitende Einheit) — bei Material-Aufträgen öffnet **„Bearbeiten"** ein Fenster (Auftraggeber, Handle, Kommentar, Materialzeilen). Bei **Item-Aufträgen** führt **„Items bearbeiten"** zum vorausgefüllten Anlegen-Formular; die Materialien werden aus den (ggf. geänderten) Bauplänen neu abgeleitet. Sobald eine Item-Übergabe protokolliert wurde, sind die Item-Zeilen für die bearbeitende Seite **eingefroren**.
  - **Bereits übergebene Mengen bleiben erhalten.** Im Bearbeiten-Fenster eines Material-Auftrags steht je Zeile die **geforderte Gesamtmenge**, nicht der Rest. Ist auf eine Zeile schon etwas übergeben, steht darunter „Bereits übergeben: …“, und für sie gilt: Die Menge lässt sich nicht unter die übergebene Menge senken, **Material** und **Mindestqualität** sind fest, und die Zeile lässt sich nicht **entfernen** (der Entfernen-Knopf entfällt). Brauchst du von so einem Material nichts mehr, setz die Menge auf die übergebene Menge. Für eine andere Qualitätsstufe legst du eine neue Zeile an.
  - **Bereits erfasste Herstellungen bleiben erhalten.** Eine bestehende Item-Zeile wird beim Speichern aktualisiert und nicht neu angelegt — die Spalte **Hergestellt** behält ihren Wert. Ist auf einer Zeile schon etwas hergestellt, gilt für sie: das **Item** lässt sich nicht mehr wechseln, die **Anzahl** nicht unter die bereits hergestellte Menge senken, und die Zeile lässt sich nicht mehr **entfernen** (der Entfernen-Knopf entfällt; stattdessen steht die hergestellte Menge unter der Zeile). Der **Bauplan** bleibt änderbar — genau darüber wird eine Zeile mit veraltetem Rezept repariert (siehe [Items](#items-nur-item-auftrag)).
  - **Nicht mehr im Spiel.** Ein Item oder Bauplan, der nicht mehr in den Spieldateien steht, lässt sich nicht speichern — weder neu noch auf einer bestehenden Zeile. Wähle vor dem Speichern einen anderen Bauplan; ist schon etwas hergestellt, lässt sich das Item nicht mehr wechseln, und der Auftrag bleibt dann so, wie er ist.
- **Auftraggeber-Bearbeitung** (Schreibberechtigte der auftraggebenden Einheit) — dieselben Knöpfe in eingeschränkter Form; siehe [Eigene Aufträge des Auftraggebers](#eigene-aufträge-des-auftraggebers).
### Items (nur Item-Auftrag)

Bei einem **Item-Auftrag** zeigt der Reiter **Items** die Tabelle mit den fertigen Items, der bestellten Anzahl sowie **Hergestellt** und **Geliefert** (jeweils mit **Fortschrittsbalken**) und **Ausstehend** (zählt mit jeder Item-Übergabe hoch). Für Logistiker+ enthält dieselbe Tabelle auch das Buchen der Herstellung (siehe [Herstellung erfassen](#herstellung-erfassen-nur-item-auftrag)): je Zeile ein **Pfeil**, der den **Bedarf je Stück** ausklappt, und als letzte Spalte die Aktion **„Herstellung erfassen"**.

- **Typ, Größe, Grad und Klasse** — Neben dem Namen zeigt eine Schiffskomponente dieselben Chips wie das Lager: ihren Typ, Größe und Grad sowie ihre Klasse, z. B. `FR-66 [SCHILD] [S1 · A] [MILITÄR]`. So siehst du sofort, welche Variante bestellt ist. Andere Items zeigen ihre Kategorie, z. B. „Handwaffe". Dieselben Chips stehen bei der Item-Übergabe, in deren Verlauf und in der Itemsammelübersicht.
- **Unterbaugruppen-Markierung** — Items, die nicht direkt bestellt wurden, sondern als Teil eines übergeordneten Items aus dessen Bauplan stammen (z. B. eine verbaute Komponente), tragen die Markierung **„Unterbaugruppe"** hinter dem Namen. So ist auf einen Blick erkennbar, was eigenständig bestellt und was als Zwischenstufe abgeleitet wurde.
- **Items ohne ableitbare Materialien** — Konnte für ein bestelltes Item aus seinem Bauplan **kein** Material abgeleitet werden (z. B. weil die Zutaten unbekannt sind oder selbst nur aus Items bestehen), erscheint über den Materiallisten ein **Warnhinweis** „Items ohne ableitbare Materialien" mit der Liste der betroffenen Items. Hinweis aus dem System: dann den Bauplan prüfen oder fehlende Zutaten manuell ergänzen — sonst taucht das Item in keiner Material- oder Sammelliste auf.
- **Markierung „Rezept veraltet"** — Der beim Anlegen gewählte Bauplan wird gegen das Item geprüft. Der Bauplan-Abgleich mit dem SC-Wiki kann später aber ändern, **welches Item ein Bauplan überhaupt herstellt**; die Auftragszeile bleibt dann an ihrem alten Bauplan hängen und zeigt die Materialien eines **fremden Rezepts** an. Solche Zeilen tragen hinter dem Item-Namen die Markierung **„Rezept veraltet"**. Der angezeigte **Bedarf je Stück** und die aggregierten Materialien dieser Zeile sind dann **nicht** verlässlich. Reparatur: den Auftrag einmal über **„Items bearbeiten"** öffnen und speichern — die Zeile wird dabei aus einem Bauplan neu abgeleitet, der das Item tatsächlich herstellt. Bereits erfasste Herstellungen bleiben dabei erhalten.

### Bearbeiter (mit Notiz)

Der Reiter **Bearbeiter** listet die Nutzer, die den Auftrag abarbeiten. Schreibberechtigte der bearbeitenden Einheit tragen Bearbeiter ein — sich selbst über **„Mich eintragen"** oder beliebige Nutzer — und entfernen sie. Jeder eingetragene Bearbeiter kann sich selbst wieder austragen.

Bei einem **aUEC-Auftrag** wirst du außerdem **automatisch** Bearbeiter, wenn du Geld beisteuerst:

- wenn du in einer Kartellbank-Einzahlung zum Auftrag als **Einzahler** genannt bist — erst dann, wenn die Bank die Einzahlung **bucht**; eine abgelehnte oder zurückgezogene Einzahlung trägt niemanden ein,
- wenn du für eine Einheit eine [Geldzusage](#geldzusagen) einträgst oder änderst.

Ein nur namentlich genannter Einzahler oder ein Geldhalter ohne Kartellbank wird nicht eingetragen. Wer schon Bearbeiter ist, bleibt es einfach. Über eine automatische Eintragung durch die Bank bekommst du eine [Benachrichtigung](#benachrichtigungen-zum-auftrag).

Zu jedem Bearbeiter-Eintrag gehört eine optionale **Notiz** (Freitext, max. **500 Zeichen**) — z. B. „mache ich am Wochenende" oder welchen Teil jemand übernimmt. Die Notiz ist für **alle sichtbar, die den Auftrag sehen**.

- Die **eigene** Notiz pflegt jeder eingetragene Bearbeiter selbst — auch ohne Schreibrechte.
- **Fremde** Bearbeiter-Einträge und Notizen ändern nur Schreibberechtigte der bearbeitenden Einheit.
- Ein leerer Text löscht die Notiz. Das Bearbeiten einer Notiz kollidiert nie mit einer Auftrags-Änderung (eigene Version) — eine veraltete Notiz-Änderung wird als Konflikt abgewiesen.

Der ganze Bearbeiter-Bereich aktualisiert sich beim Ein-/Austragen und Notiz-Ändern **ohne Seiten-Reload**.

### „Ich bearbeite" und Bearbeiter von außerhalb der Einheit

Über der Auftragsliste wählst du mit dem Umschalter **„Meine · Ich bearbeite · Zu bearbeiten · Alle"**, welche Aufträge du siehst. **„Ich bearbeite"** zeigt genau die Aufträge, bei denen du als Bearbeiter eingetragen bist (mit Fortschritt). Welche Auswahlpunkte du bekommst, hängt von deinen Rechten ab: Profit-Mitglieder haben alle vier. Wer nicht zu Profit gehört, bekommt „Meine" und „Alle" — mit den Aufträgen, die er sehen darf — und „Ich bearbeite", sobald er irgendwo Bearbeiter ist. Einen Auftrag, dem du als Bearbeiter zugewiesen bist, siehst du auch unter „Alle". Dieselbe Liste zeigt auch die Dashboard-Kachel [Ich bearbeite](Startseite-und-Dashboard).

Schreibberechtigte der bearbeitenden Einheit dürfen **jedes aktive Konto** als Bearbeiter eintragen, auch aus einer Einheit, die den Auftrag nicht bearbeitet. Die Auswahl nennt zuerst die Mitglieder der bearbeitenden Einheit, bei allen anderen steht ihre Einheit dabei.

Wer so als **externer Bearbeiter** eingetragen ist:

- sieht **diesen einen Auftrag vollständig** (Material, Fortschritt, Bearbeiter, Notizen) und findet ihn unter „Alle" und „Ich bearbeite",
- darf **seine eigene Notiz** pflegen und **sich selbst austragen** — sonst nichts; Status, Positionen, Eintragungen und Übergaben bleiben bei der bearbeitenden Einheit,
- behält den Zugriff, **solange der Eintrag besteht** — auch wenn der Auftrag abgeschlossen ist oder er die Einheit verlässt. Der Zugriff endet, wenn der Eintrag entfernt wird.

Kollegen derselben Einheit, die nicht eingetragen sind, sehen den Auftrag dadurch nicht. Das Eintragen und Entfernen externer Bearbeiter wird im Protokoll gesondert festgehalten.

### Reiter „Hersteller": Blaupausen-Abdeckung (nur Item-Auftrag)

Bei einem **Item-Auftrag** zeigt der Reiter **Hersteller** die **Blaupausen-Abdeckung**: welche Mitglieder der **bearbeitenden** Einheit die Baupläne der bestellten Items besitzen — und welchen konkreten Bauplan jeweils. Bearbeitet der Profit-Bereich den Auftrag, zählen die Mitglieder des Bereichs und aller seiner Staffeln und SKs.

- Die Ansicht ist **personenzentriert** (eine Zeile je besitzendem Mitglied mit den tatsächlich gehaltenen Bauplänen) und ergänzt eine **Pro-Item-Übersicht** (je bestelltem Item die Anzahl der Mitglieder mit passendem Bauplan; Items, die **niemand** besitzt, sind als Lücke markiert).
- Gezählt wird über die **Varianten-Familie**: Ein Basis-Item und seine kosmetischen Varianten zählen in **beide** Richtungen (z. B. `Fresnel Energy LMG` ↔ `Fresnel "Molten" Energy LMG`). **Magazine** zählen nie zur Waffe.
- Zusätzlich erscheinen Nutzer, die ihre Baupläne organisationsweit **freigegeben** haben, auch dann als Besitzer, wenn sie **nicht** Mitglied der bearbeitenden Einheit sind — mit einem dezenten „kein Einheits-Mitglied"-Hinweis.
- Besitzer werden nur über ihren **Anzeigenamen** genannt.
- Das Panel ist einklappbar (Überschrift = Umschalter, startet aufgeklappt).
- Über den Schalter **„Varianten mitzählen"** legen Bearbeiter (Logistiker+) fest, ob die Abdeckung kosmetische Varianten der bestellten Items mitzählt (Standard) oder **nur exakt die bestellte Variante** — hilfreich, wenn genau eine Variante gefordert ist und Mitglieder mit anderen Varianten die Zahl sonst verfälschen. Die Wahl wird **am Auftrag gespeichert**, gilt für **alle Betrachter** und das Panel aktualisiert sich ohne Neuladen. Nur Bearbeiter sehen den Schalter.

> **Sichtbarkeit der Abdeckung ist strenger als der Auftrag selbst.** Den Reiter sehen **nur Mitglieder der bearbeitenden Einheit** und die Leitung darüber. Andere Profit-Mitglieder, der Auftraggeber, unterstützende Staffeln und Bearbeiter bekommen ihn nicht angezeigt; eine Staffelunterstützung gibt keine Baupläne preis. Die organisationsweite Bauplan-Freigabe ändert nur, *wessen* Baupläne gezählt werden, nicht, *wer* die Ansicht öffnen darf.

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
- Der **aggregierte Materialbedarf** (Reiter *Materialien*) und die Kennzahl **„Offene Materialmenge"** zeigen nur noch den Bedarf für die **noch nicht hergestellten** Einheiten. Jede Herstellung verringert den aggregierten Bedarf anteilig — egal ob das Material ausgebucht oder als „Nicht ausbuchen" markiert wurde; eine vollständig hergestellte Position trägt 0 bei. Die Zielmenge der [Eintragungen](#material-eintragungen-material-claims) bleibt hingegen auf dem vollen Auftragsbedarf. Die [Auftragsliste](#liste) zeigt dagegen den vollen Bedarf und rechnet das verbaute Material in den Sammelfortschritt ein.

**Item-Bestand am Auftrag:** Unter der Items-Tabelle zeigt das Panel **„Item-Bestand"** den dem Auftrag zugeordneten Lagerbestand je bestelltem Item — mit Besitzer, Ort, zugeordneter Stückzahl sowie Bestellt/Hergestellt als Kontext. Je Eintrag lässt sich dort der **Geliefert**-Haken setzen (wie bei der Materialsammlung). Das Panel aktualisiert sich live: Herstellungs-Buchungen und Lager-Änderungen anderer Nutzer erscheinen ohne Neuladen.

> **Auslieferung setzt Herstellung voraus.** Ein Item kann höchstens so oft **übergeben** werden, wie es bereits **hergestellt** wurde. Die Item-Übergabe selbst verbraucht **kein** Material mehr — der Materialabzug passiert ausschließlich bei der Herstellung. Für Altbestand gilt bereits Ausgeliefertes automatisch als hergestellt.

### Material-Übergabe (mit PDF-Protokoll)

Logistiker+ dokumentieren die Übergabe an den Auftraggeber im Reiter **Übergaben** über **„Übergabe erfassen"**: Es öffnet sich der gleichnamige Dialog (Zeitpunkt, Übergebender, Empfänger, Staffel, übergebene Lagereinträge mit Menge), gespeichert wird mit **„Übergabe speichern"**. Bei Item-Aufträgen heißen Knopf und Dialog genauso.

Unter **„Übergebender (bearbeitende Einheit)"** wählst du, wer aus der bearbeitenden Einheit die Ware im Spiel übergeben hat. Zur Auswahl stehen die aktiven Mitglieder dieser Einheit; bist du selbst Mitglied, bist du schon eingetragen. Ohne Übergebenden lässt sich die Übergabe nicht speichern. Der Übergebende steht in der Spalte **„Übergebender"** der Übergabetabelle und im PDF-Übergabeprotokoll; bei älteren Übergaben steht dort „-".

Braucht der Auftrag ein Material in **mehreren** [Qualitätsstufen](#qualitätsstufen), wählst du je Position unter **„Anrechnen auf"**, für welche Stufe die übergebene Menge zählt. Angeboten werden nur Stufen, deren Mindestqualität der Eintrag erfüllt; vorausgewählt ist die Stufe, der der Eintrag gerade angerechnet wird. Willst du einen Eintrag auf zwei Stufen aufteilen, füge ihn ein zweites Mal hinzu und wähle dort die andere Stufe. Was eine Stufe nicht mehr braucht, wird auf die nächste passende Stufe angerechnet. Was keine passende Stufe mehr braucht, hält die Übergabe als **Überschuss** fest; er zählt für keine Zeile. Ein Eintrag unter jeder geforderten Mindestqualität lässt sich nicht übergeben. Die übrigen Zuordnungen eines Materials werden erst gelöst, wenn **alle** seine Stufen erfüllt sind. Mehrere Teil-Übergaben sind möglich; zu jeder gibt es ein **PDF-Übergabeprotokoll** zum Download (vor dem Speichern auch als Vorschau). Bei Item-Aufträgen werden Items stückweise übergeben (**Item-Übergabe**, höchstens die bereits **hergestellte** Menge), und der Auftrag schließt automatisch ab, sobald alle Items geliefert sind.

> **Item-Bestand bei der Lieferung.** Bei der Item-Übergabe bucht das Tool automatisch so viele Stück aus dem dem Auftrag zugeordneten [Item-Lagerbestand](Lager#materialien--items-zwei-ansichten) aus, wie geliefert wurden — höchstens den zugeordneten Bestand, älteste Einträge zuerst. Der bei der Herstellung eingelagerte und dem Auftrag zugeordnete Bestand verschwindet damit nach vollständiger Lieferung wieder aus dem Lager. Fehlt zugeordneter Bestand (etwa bei Positionen, die vor Einführung der Item-Bestandsführung hergestellt wurden), wird die Lieferung trotzdem gebucht — die Übergabe wird nie blockiert. Die Abbuchung ist im „Item-Bestand"-Panel des Auftrags und im Lager sofort (auch bei anderen Betrachtern) sichtbar.

**Halb ausgefüllte Übergabe wiederherstellen.** Was du im Dialog **„Übergabe erfassen"** einträgst, merkt sich das Basetool in diesem Browser-Tab, bis du speicherst — auch nach dem Schließen, bei Material- und bei Item-Aufträgen. Lädt die Seite neu, steht oben auf der Seite, dass zur Übergabe noch Eingaben vorliegen: **„Wiederherstellen“** öffnet den Dialog wieder und füllt ihn aus, bei Material-Aufträgen samt der Lagereinträge und Mengen, sobald der Bestand geladen ist. „Anrechnen auf“ und „Herkunft (Einsätze)“ schlägt der Dialog dabei neu vor; prüfe sie vor dem Speichern. **„Verwerfen“** löscht die Eingaben.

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
sind. Abgeschlossene, abgelehnte und stornierte Aufträge zählen nie mit. Material- und Item-Aufträge fließen ein:
Material-Aufträge über ihre Materialzeilen, Item-Aufträge über den aus den Bauplänen abgeleiteten
Materialbedarf.

Die Seite ist nach **bearbeitender Einheit** gegliedert — also nach dem Bereich, der Staffel bzw.
dem Spezialkommando, das den Auftrag abarbeitet und das Material folglich beschaffen muss. Innerhalb
einer Einheit steht eine Zeile je Material und Qualitätsstufe mit vier Werten:

| Spalte | Bedeutung |
|---|---|
| **Bedarf** | Was über alle Aufträge dieser Einheit zusammen noch gebraucht wird. Bereits übergebene bzw. hergestellte Anteile sind schon abgezogen. |
| **Bestand** | Wie viel zugeordneter Lagerbestand dieser Qualitätsstufe **angerechnet** wird (siehe [Wie Bestand angerechnet wird](#wie-bestand-angerechnet-wird)) — dieselbe Zahl wie im jeweiligen Auftrag. |
| **Eintragungen** | Wie viel unterstützende Staffeln **zugesagt** haben. |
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

Bei jedem **Material- und Item-Auftrag**, der offen oder in Bearbeitung ist, können [unterstützende Staffeln](#staffelunterstützung) Teilmengen zusagen — egal, welche Einheit ihn bearbeitet. Die Materialtabelle zeigt dafür zusätzliche Spalten:

- **Eingetragen** — welche Staffel welche Teilmenge zugesagt hat. Gibt es bei beiden Auftragsarten.
- **Offen** — benötigt minus Summe der Eintragungen. Gibt es **nur bei Material-Aufträgen**.

Im Reiter *Materialien* eines **Item-Auftrags** fehlt die Spalte „Offen" bewusst: Eintragungen zielen dort auf den **vollen** Auftragsbedarf, während „Gesamtmenge" daneben nur den Bedarf der **noch nicht hergestellten** Einheiten zeigt. Sobald etwas hergestellt war, stand in derselben Zeile also mehr „offen" als überhaupt „gebraucht" — kein Fehler in den Zahlen, sondern zwei verschiedene Bezugsgrößen nebeneinander. Wie viel du höchstens eintragen kannst, nennt weiterhin der Eintragen-Dialog.

So funktionieren Eintragungen:

- Pro Material-/Qualitäts-Eimer hat eine Staffel **genau eine** Eintragung (erneutes Eintragen aktualisiert sie). Zusagen kann sie höchstens den noch nicht gedeckten Bedarf abzüglich der Zusagen anderer Staffeln (schon im Browser geprüft).
- Die erste Eintragung meldet die Staffel automatisch als [Unterstützer](#staffelunterstützung) an.
- Eine Eintragung ist eine **Zusage**, kein Lagerbestand. Wählt jemand beim Zuordnen von Lagerbestand zum Auftrag im Feld **„Optionaler geleisteter Beitrag"** eine Staffel, wird der Bestand einmal auf deren Zusage angerechnet; die Eintragung zeigt dann den noch offenen Rest. Der Verlauf **„Materialbeiträge"** hält Zusagen, Beiträge und Berichtigungen von Menge, Staffel oder gemeldeter Qualität fest.
- Über **„Eintragen"** (je Materialzeile — bei Item-Aufträgen in der Spalte *Eingetragen*, bei Material-Aufträgen in der Spalte *Offen*) öffnet sich ein Fenster (Staffel + Menge); ein Stift-Symbol an einer bestehenden Eintragung öffnet sie zum **Bearbeiten** oder **Zurückziehen**.
- **Eintragen, ändern und zurückziehen** dürfen Schreibberechtigte einer passenden Staffel (nicht der bearbeitenden) für die eigene Staffel und Schreibberechtigte der bearbeitenden Einheit. Alle, die den Auftrag sehen, sehen die Eintragungen und ihren Verlauf.

## aUEC-Aufträge

Ein aUEC-Auftrag beschafft dem Auftraggeber einen **Zielbetrag** in aUEC. Er funktioniert vollständig **ohne Kartellbank**; jeder Geldvorgang kann aber auch über die [Kartellbank](Kartellbank#anträge-aus-auec-aufträgen) laufen.

### Auftragsgeld

Der Bereich **„Auftragsgeld"** zeigt **Ziel**, **Netto übergeben**, **Noch zu übergeben**, **Bereitgestellt** und **Auftragsbestand**; **Gebühren** und **Überzahlung** erscheinen, sobald sie nicht 0 sind. Die beiden Hauptaktionen **„aUEC bereitstellen"** und **„Geld bewegen"** stehen oben rechts im Kopf des Bereichs, auf dem Handy in voller Breite unter der Überschrift. Darunter folgen die Karten **Geldhalter**, **Auftragsmittel auf Kartellbank-Konten**, **Zahlungsempfänger**, **Kartellbank-Vorgänge** und **Verlauf**. In jeder Karte stehen Name oder Vorgang links, Betrag, Buttons und Zeit rechts in einer Flucht. Geldhalter und Empfänger ohne Basetool-Konto tragen den Hinweis **„Ohne Basetool-Konto"**; wer ein Basetool-Konto hat, steht ohne Zusatz da. Geldhalter mit 0 aUEC blendet die Karte aus, und sie stehen auch nicht als abgebender Geldhalter zur Wahl. Ein hinterlegtes Kartellbank-Konto steht unter seinem Kontonamen da, wenn du das Konto sehen darfst, sonst als **„Hinterlegtes Empfängerkonto 1"**, „… 2" und so weiter. Im Verlauf steht bei jeder Änderung des Zielbetrags, wer sie erfasst hat; kam sie über eine verbundene Anwendung, lautet der Eintrag **„Erfasst von: \<Name> über \<Anwendung>"**. Ohne Bank ist das Geld nur gemeldet: Das Basetool prüft weder den Spiel- noch den Bankkontostand. Ändert jemand den Auftrag, während du einen Gelddialog offen hast, aktualisiert sich die Anzeige; deine Eingaben bleiben. Betrifft die Änderung deinen Vorgang, weist der Dialog darauf hin, und vor dem Speichern prüfst du die neue Vorschau; sonst gilt die Vorschau weiter.

Neben allen, die den Auftrag [sehen dürfen](#wer-aufträge-sieht-und-bearbeitet), sieht ihn jede Person, die darin Geldhalter oder Zahlungsempfänger ist.

### Zahlungsempfänger

Unter **„Zahlungsempfänger"** → **„Empfänger benennen"** legen Schreibberechtigte beider Seiten fest, wohin das Geld geht: auf ein **Kartellbank-Konto** des Auftraggebers (seine Konten stehen oben in der Auswahl) oder an einen Spieler — einen vorhandenen Geldhalter oder einen **weiteren Spieler**, auch ohne Basetool-Konto.

### Geld bereitstellen

Über **„aUEC bereitstellen"** meldest du Geld für den Auftrag. Unter **„Zahlung erfassen"** ist **„Kartellbank nutzen"** vorausgewählt; **„Ohne Kartellbank erfassen"** wählst du bei jedem neuen Vorgang selbst. Mit der ersten Bereitstellung wechselt ein offener Auftrag auf **In Bearbeitung**.

- **Ohne Kartellbank:** Unter **„Geldhalter"** gibst du an, wer das Geld hält, dazu den **Betrag (aUEC)**. Mitglieder melden ihr eigenes Geld; Schreibberechtigte der bearbeitenden Einheit können auch einen vorhandenen Geldhalter oder einen **weiteren Spieler** eintragen, auch jemanden ohne Basetool-Konto.
- **Mit Kartellbank:** Zahle das Geld im Spiel an einen Bankhalter und wähle unter **„Bankvorgang"** **„Tatsächliche Einzahlung erfassen"**: **Bankkonto** (vorausgewählt ist das Konto der bearbeitenden Einheit), **Betrag (aUEC)** und **Einzahler**. Ein eigenes Häkchen für die geleistete Zahlung gibt es nicht: Mit dem Eintrag meldest du die Zahlung, und die Bestätigung durch das Bankpersonal sichert sie ab. Die Vorschau zeigt die Gebühr, die der Einzahler trägt. Unter **„Kartellbank-Vorgänge"** wartet der Vorgang auf die Bank; bestätigt das Bankpersonal, erfasst es dabei den Halter, der das Geld erhalten hat. Sobald die Bank entschieden hat, nennt der Vorgang, wer ihn gebucht, freigegeben, abgelehnt, storniert oder rückgebucht hat (etwa **„Gebucht von: \<Name>"**). Danach zeigt **„Auftragsmittel auf Kartellbank-Konten"** den Betrag als Sammelposition des Auftrags, unter dem Namen des Bankkontos, wenn du das Konto sehen darfst, sonst als **„Sammelposition \<Nummer> des Auftrags"**. Die Einzahlung einer anderen Person erfassen nur Schreibberechtigte der bearbeitenden Einheit.
- **Vorhandene Bankmittel verwenden:** Schreibberechtigte der bearbeitenden Einheit, die vom Konto abbuchen dürfen, lassen bereits gedeckte Bankmittel für den Auftrag autorisieren. Kontostand und Halterbestand bleiben gleich; die Vorschau zeigt, ob die Bank direkt ausführen kann oder bestätigen muss. Die Mittel bleiben als Sammelposition auf dem Bankkonto.
- **Auszahlung an einen Spieler erfassen:** Die Kartellbank zahlt Geld aus einem Bankkonto an einen Geldhalter aus; das zählt als neue Bereitstellung. Bankpersonal wählt dabei den zahlenden Bankhalter und bucht direkt. Alle anderen senden die Auszahlung ohne Bankhalter: Sie wartet, und das Bankpersonal wählt den Bankhalter beim Buchen. Die Gebühr trägt das auszahlende Bankkonto.

Ein persönlicher Geldhalter hält nur Geld außerhalb der Bank. Eine Einzahlung oder die Verwendung vorhandener Bankmittel landet deshalb immer auf der Sammelposition des Auftrags, nie bei einem Geldhalter.

Ist im Menü eine Org-Einheit gewählt, bietet der Auftrag zum Abbuchen nur Konten aus deren Bankreichweite an; Einzahlungskonten und das Kartellbank-Konto des Empfängers bleiben einheitsübergreifend wählbar. Mit **„Alle meine Org-Einheiten"** gilt deine volle Bankreichweite.

### Geldzusagen

Die Karte **„Geldzusagen"** unter der [Staffelunterstützung](#staffelunterstützung) zeigt, welche Einheit noch wie viel beitragen will. Über **„Geldzusage eintragen"** sagen Schreibberechtigte der bearbeitenden Einheit für die eigene Einheit oder eine passende Profit-Staffel zu, Schreibberechtigte einer Staffel für die eigene Staffel — solange der Auftrag offen oder in Bearbeitung ist. Je Einheit gibt es eine Zusage; **„Bearbeiten"** an der Zusage ändert sie, im selben Fenster beendet **„Zusage beenden"** sie.

Angerechnet wird eine Bereitstellung nur, wenn du sie ausdrücklich **„Auf Geldzusage anrechnen"** lässt; sie senkt die Zusage einmal, höchstens um den offenen Betrag. Eine Bereitstellung über die Kartellbank rechnet nur die bearbeitende Einheit an. Eine beendete Zusage zeigt **„Beendet"**, ihr **„Verlauf der Zusage"** bleibt sichtbar.

### Geld bewegen

**„Geld bewegen"** erfasst, was mit dem Geld passiert. Unter **„Zweck"** stehen nur die Zwecke, die gerade passen:

| Zweck | Wirkung |
|---|---|
| **An Auftraggeber übergeben** | Ein Geldhalter zahlt den Zahlungsempfänger; „Netto übergeben" steigt. Mit Kartellbank kommt das Geld unter **„Herkunft des Geldes"** → **„Bankkonto"** vom Auftragskonto: Umbuchung auf das hinterlegte Kartellbank-Konto des Auftraggebers, ohne Geldhalter, ohne Bankhalter, ohne Spielzahlung und ohne Gebühr. Wählst du dort einen Spieler als Empfänger, zahlt die Kartellbank ihn aus: Das Bankpersonal prüft die Auszahlung und wählt beim Buchen den Bankhalter, der im Spiel zahlt; die Gebühr trägt das Kartellkonto, das Auftragskonto gibt nur den Betrag ab. Im Verlauf steht die Auszahlung mit **„An: \<Name>"**. Von einem Geldhalter geht mit Kartellbank nur eine Übergabe an ein hinterlegtes Kartellbank-Konto: Der Geldhalter zahlt im Spiel auf dieses Konto ein, das Bankpersonal wählt beim Bestätigen den empfangenden Bankhalter, und die Spielgebühr zahlt der Einzahler selbst. Eine Übergabe von einem Geldhalter an einen Spieler erfasst du ohne Kartellbank; der Dialog sagt das. |
| **Auf demselben Konto übergeben** | Der Geldhalter ist selbst der Zahlungsempfänger: Übergabe ohne Spielzahlung und ohne Gebühr. Läuft nie über die Bank. |
| **Intern weitergeben** | Geld wandert zwischen Geldhaltern des Auftrags. Mit Kartellbank zahlt der Geldhalter das Geld im Spiel an einen Bankhalter ein: Es landet unter **„Auftragsmittel auf Kartellbank-Konten"** auf der Kontoposition des Auftrags, nicht bei einem anderen Geldhalter. Einen empfangenden Geldhalter wählst du dann nicht. |
| **Rückgabe vom Auftraggeber erfassen** | Der Empfänger gibt Geld zurück; „Netto übergeben" sinkt. Ein abgeschlossener Auftrag geht dadurch wieder in Bearbeitung. Mit Kartellbank zahlt der Empfänger persönlich erhaltenes Geld genauso auf die Kontoposition des Auftrags ein. Ist der Empfänger ein hinterlegtes Kartellbank-Konto, bucht die Bank persönlich übergebenes Geld von dort auf die Kontoposition um, die du wählst — ohne Bankhalter und ohne Gebühr. |
| **Auftragsgeld freigeben** | Restgeld verlässt den Auftrag, ohne Gebühr. |
| **Tatsächlichen Fehlbetrag erfassen** | Hält einen echten Verlust fest, ohne Gebühr. |
| **An Begünstigten auszahlen** | Zahlt einen Dritten; „Netto übergeben" bleibt, die Gebühr fällt an. Läuft nie über die Bank. |
| **Geld einem anderen Auftrag zuordnen** | Verschiebt das Geld desselben Halters in einen anderen Auftrag, ohne Gebühr; dafür brauchst du Rechte an beiden Aufträgen. |

Die Vorschau zeigt Gebühr, **Absenderbelastung** und den Halterbestand danach; reicht ein Bestand nicht, bietet sie **„Zusätzlich bereitstellen"** an. Damit legt der Abgebende den angezeigten Betrag zusätzlich aus eigenem Geld in den Auftrag, für den fehlenden Bestand oder die Gebühr; das zählt als neue Bereitstellung (das **„?"** daneben erklärt es auch im Dialog). Solange ein **„Fehlender Bestand"** offen ist, bleibt „Speichern" gesperrt, und ein Hinweis sagt warum. Bei einer Auszahlung vom Bankkonto nennt er die persönlichen Geldhalter des Auftrags: Deren Geld zahlt das Bankkonto nicht aus. Übergib es ohne Kartellbank direkt vom Geldhalter, oder bring es vorher mit **„Intern weitergeben"** über die Kartellbank auf das Konto. Einen Bankhalter wählst du bei „Geld bewegen" nie: Den empfangenden Bankhalter einer Einzahlung wählt das Bankpersonal beim Bestätigen, und die Spielgebühr zahlt der Einzahler selbst zusätzlich. Bis dahin bleibt der Betrag beim Geldhalter gebunden. Auch hier ist **„Kartellbank nutzen"** vorausgewählt, ohne Bank wählst du bei jedem Vorgang erneut **„Ohne Kartellbank erfassen"**. Freigeben, Fehlbetrag und Zuordnen laufen nie über die Bank.

Geld bewegen dürfen Schreibberechtigte beider Seiten sowie Geldhalter und Zahlungsempfänger für ihr eigenes Geld. Eine Rückgabe auf ein Kartellbank-Konto erfassen Schreibberechtigte des Auftraggebers; Freigabe und Fehlbetrag auf einer Bankposition nur die bearbeitende Einheit.

Erreicht „Netto übergeben" den Zielbetrag, wird der Auftrag **automatisch abgeschlossen**; die Vorschau kündigt das an („Mit dieser Übergabe wird der Auftrag abgeschlossen.").

### Zwei Abläufe

**Ohne Kartellbank** — Beispiel mit einem Ziel von 10 Mio. aUEC und einem Gebührensatz von 0 %:

1. Lege den aUEC-Auftrag an und benenne unter „Zahlungsempfänger" den Empfänger des Auftraggebers.
2. Zwei Spieler melden über „aUEC bereitstellen" → „Ohne Kartellbank erfassen" 4 Mio. und 6 Mio. aUEC.
3. Jeder zahlt seinen Betrag im Spiel an den Empfänger und erfasst das über „Geld bewegen" → „Ohne Kartellbank erfassen" → „An Auftraggeber übergeben". Nach der ersten Übergabe fehlen noch 6 Mio. aUEC; die zweite erreicht das Ziel und schließt den Auftrag ab.

Bei einem echten Gebührensatz muss jeder Bestand auch die Gebühr decken; sonst stockst du mit „Zusätzlich bereitstellen" auf.

**Mit Kartellbank:**

1. Benenne unter „Zahlungsempfänger" ein **Kartellbank-Konto** des Auftraggebers.
2. Zahle im Spiel an einen Bankhalter und erfasse die Einzahlung über „aUEC bereitstellen" (siehe oben). Nach der Bestätigung liegt das Geld als Sammelposition auf dem Bankkonto.
3. Über „Geld bewegen" → „An Auftraggeber übergeben" mit „Herkunft des Geldes: Bankkonto" überweist du von der Sammelposition auf das Empfängerkonto; das Basetool wählt beides vor, solange auf dem Auftragskonto Geld liegt. Sobald die Bank die Umbuchung ausgeführt hat, zählt sie als Übergabe — ohne Spielzahlung und ohne Gebühr.

### Korrekturen und Bankprobleme

- **„Korrigieren"** an einem Eintrag im Verlauf öffnet **„Geldvorgang korrigieren"** und berichtigt einen falschen Betrag oder eine falsche Zusageanrechnung, auch mehrere zusammenhängende Vorgänge auf einmal (**„Weiteren betroffenen Vorgang aufnehmen"**). Jeder Vorgang in der Auswahl nennt Zeit, Art und Geldhalter, damit du zwei gleich hohe Einzahlungen unterscheidest. Unter **„Grund der Korrektur"** schreibst du, warum du korrigierst (Pflichtfeld, höchstens 1000 Zeichen); der Verlauf zeigt den Grund bei der Korrektur, bei einer Umbuchung zwischen Aufträgen in beiden. In deinem **Datenexport** steht der Grund nur bei den Korrekturen, die du selbst eingetragen hast. Die ursprünglichen Einträge bleiben. Das darf die bearbeitende Einheit, ein Geldhalter für seine eigenen Vorgänge. Buchungen auf Kartellbank-Positionen lassen sich so nicht korrigieren.
- **„Bearbeiten"** am Geldhalter → **„Identität korrigieren"**: Schreibberechtigte der bearbeitenden Einheit korrigieren den Namen eines Geldhalters, verknüpfen ihn mit einem Basetool-Konto oder führen doppelte Geldhalter derselben Person zusammen.
- **Ergebnis unbekannt:** Kommt nach dem Absenden kein Ergebnis an, zeigt der Auftrag „Der Geldvorgang wurde gesendet. Das Ergebnis ist noch unbekannt." mit **„Ergebnis prüfen"** — und, falls nichts angekommen ist, **„Denselben Geldvorgang erneut senden"**. Du kannst die Seite neu laden und den Vorgang in derselben Anmeldung bis zu einer Stunde nach dem Absenden wieder aufnehmen. Betrag und Empfänger liegen dafür auf dem Server. Nach dem Abmelden oder nach Ablauf der Stunde prüfst du den Verlauf des Auftrags.
- **„Korrigieren"** steht unter **„Kartellbank-Vorgänge"** an einem abgelehnten oder stornierten Bankvorgang und öffnet **„Bankantrag korrigieren"**. Du korrigierst Betrag, Grund und bei Einzahlungen und Spielerzahlungen das Bankkonto (etwa ein falsches Einzahlungskonto) und reichst denselben Geldvorgang erneut ein. Der alte Versuch gilt dann als „Abgelöst"; eine gemeldete Spielzahlung bleibt im Auftrag sichtbar. Wo es passt, kannst du dabei auf „Ohne Kartellbank erfassen" wechseln. Korrigieren darf die bearbeitende Einheit und, wer den Vorgang eingereicht hat.
- Die **Notiz Bankmitarbeiter** bleibt im Bankbereich und erscheint nicht im Auftrag.

## aUEC-Aufträge nach einem Währungs-Wipe

Löscht ein Star-Citizen-Patch das Geld im Spiel, folgen auch die aUEC-Aufträge dem Spiel, sobald der [Patchwechsel](Patchwechsel) im Basetool erfasst ist — egal, in welchem Status ein Auftrag ist. Maßgeblich ist die Live-Zeit des Patches:

- **Gemeldete Bestände:** Was ein Geldhalter zur Live-Zeit für den Auftrag hielt und heute noch hält, wird als **Fehlbetrag** ausgebucht. In der Geldhistorie des Auftrags steht dafür ein eigener Eintrag „… aUEC als Fehlbetrag erfasst“ mit dem Hinweis „Patchwechsel 4.4“ (die Bezeichnung des Patches). Geld, das nach der Live-Zeit gemeldet wurde, bleibt.
- **Bereitstellung und Anrechnung von Zusagen bleiben bestehen:** Was bereitgestellt wurde, zählt weiter als bereitgestellt. Ziel, Übergabe an den Auftraggeber und Status des Auftrags ändern sich nicht. Bei einem abgeschlossenen oder stornierten Auftrag fällt damit das Restgeld von vor dem Patch weg.
- **Bankvorgänge:** Wartet ein Bankvorgang des Auftrags seit vor der Live-Zeit auf die Bank, wird er zusammen mit seinem Bankantrag storniert; unter den Bankvorgängen steht dann „Durch Patchwechsel 4.4 storniert“. Wurde dafür im Spiel schon gezahlt, bleibt das Geld wie nach jeder Stornierung gebunden, bis es korrigiert oder neu eingereicht ist. Eine wartende Auszahlung von der Kontoposition des Auftrags wird immer storniert, auch wenn sie erst nach der Live-Zeit eingereicht wurde; so führen Auftrag und Bank weiter denselben Betrag. Eine Einzahlung auf die Kontoposition nach der Live-Zeit bleibt dagegen offen.
- **Zusagen:** Offene Zusagen von Einheiten, die vor der Live-Zeit gegeben wurden, enden mit dem Vermerk „Zusage durch den Währungs-Wipe eines Patchwechsels beendet“. Bereits angerechnete Teile bleiben in der Historie. Wer weiter beitragen will, gibt eine neue Zusage.
- Eine Benachrichtigung gibt es dafür nicht; offene Seiten aktualisieren sich von selbst.

Was derselbe Wipe in der Bank auslöst, steht unter [Kartellbank](Kartellbank#nach-einem-währungs-wipe).

## Benachrichtigungen zum Auftrag

Das Tool meldet Auftragsänderungen gezielt den Beteiligten, nie der Person, die selbst gehandelt hat:

| Benachrichtigung | Wer sie bekommt |
|---|---|
| Neuer Auftrag für deine Einheit; Auftrag vom Auftraggeber bzw. von der zuständigen Einheit geändert | Schreibberechtigte beider Seiten |
| Auftragszuständigkeit übertragen | die auftraggebende, die bisherige und die neue bearbeitende Einheit |
| Auftrag abgeschlossen, abgelehnt, storniert oder gelöscht; Auftrag wieder geöffnet; Zuständigkeit eines Auftrags muss geklärt werden | Schreibberechtigte beider Seiten und die Bearbeiter |
| Einem Auftrag zugewiesen, auch automatisch nach einer gebuchten Kartellbank-Einzahlung | der neue Bearbeiter |
| Staffel-Unterstützung geändert; Materialzusagen und Beiträge geändert (eine Meldung je Änderung am Auftrag); Unterstützung oder Zusagen automatisch beendet | die Staffel und die Schreibberechtigten der bearbeitenden Einheit |
| Geldzusage geändert | die Einheit und die Schreibberechtigten der bearbeitenden Einheit |
| Gemeldete aUEC für deinen Auftragsbestand; eine aUEC-Bewegung betrifft dich | nur die betroffene Person |

Kommt ein neuer Auftrag, eine Änderung oder eine Stornierung über eine [verbundene Anwendung](Verbundene-Anwendungen), bekommen dieselben Personen dieselbe Benachrichtigung; sie nennt zusätzlich die Anwendung („… über \<Anwendung>"). Eine Stornierung über eine Anwendung trägt auf der Auftragsseite selbst keinen Hinweis.

Jede Art kannst du unter Profil → Benachrichtigungen abbestellen (siehe [Benachrichtigungen](Benachrichtigungen)).

## Live-Aktualisierung

Betrachten mehrere Nutzer dieselbe Auftrags-Fläche, erscheinen Änderungen **live, ohne die Seite neu zu laden**.

- **Warteschlange (Liste):** Legt jemand einen Auftrag an oder ändert die Priorität, ziehen alle anderen Betrachter der Warteschlange automatisch nach, **jeder in seiner eigenen Filter- und Seitenansicht**. Wer gerade selbst eine Zeile zieht, wird dabei nicht gestört.
- **Materialbedarf:** Legt jemand einen Auftrag an, schließt ihn ab oder ändert den einem Auftrag zugeordneten Lagerbestand, rechnet die Übersicht bei allen Betrachtern neu — ohne Neuladen und ohne die aufgeklappten Zeilen zu schließen.
- **Detailseite:** Ändert jemand Status, Bearbeiter, Materialien, **Herstellung**, Übergaben oder eine Eintragung eines Auftrags, aktualisiert sich die Ansicht bei anderen Betrachtern desselben Auftrags; Status-, Bearbeitungs- und Löschaktionen ziehen zusätzlich die Warteschlange aller Betrachter nach.

Bearbeitest du selbst gerade etwas (Dialog offen oder ungespeicherte Eingaben in einem Formular), wird die Aktualisierung über einen **„Aktualisierungen verfügbar"**-Hinweis aufgeschoben statt aufgedrängt. Ungespeicherte Eingaben überschreibt sie nie; speicherst du sie, holt der Bereich die Aktualisierung von selbst nach.

## Wer darf was?

„Schreibberechtigt" heißt: Logistiker oder Leitung der Einheit, auch über die Bereichs- oder Organisationsleitung (siehe [oben](#wer-aufträge-sieht-und-bearbeitet)).

| Aktion | Wer |
|---|---|
| Auftrag anlegen | Schreibberechtigte der auftraggebenden oder der bearbeitenden Seite |
| Liste, Detail und Materialbedarf ansehen | Profit-Mitglieder: alle Aufträge; andere: die Aufträge ihrer Einheiten, als Bearbeiter oder als Geldhalter bzw. Empfänger |
| Status, Priorität, Bearbeiten, Herstellung, Übergaben | Schreibberechtigte der bearbeitenden Einheit |
| Bearbeiter eintragen und entfernen, fremde Notizen ändern | Schreibberechtigte der bearbeitenden Einheit |
| Sich selbst austragen, eigene Bearbeiter-Notiz pflegen | jeder eingetragene Bearbeiter |
| Zeilen, Kommentar, aUEC-Ziel und Zahlungsempfänger als Auftraggeber ändern | Schreibberechtigte der auftraggebenden Einheit |
| Auftrag abbrechen und wieder öffnen | Schreibberechtigte beider Seiten |
| Verantwortung umschreiben | Schreibberechtigte der bearbeitenden Einheit |
| Staffel beteiligen, Material eintragen, Geld zusagen | Schreibberechtigte der Staffel (für sich) und der bearbeitenden Einheit |
| Blaupausen-Abdeckung eines Item-Auftrags ansehen | Mitglieder der bearbeitenden Einheit und die Leitung darüber |
| Eigenes Geld bereitstellen | alle, die den Auftrag sehen |
| Geld für andere erfassen, Geldhalter verknüpfen oder zusammenführen, Bankmittel verwenden | Schreibberechtigte der bearbeitenden Einheit |
| Geld bewegen | Schreibberechtigte beider Seiten; Geldhalter und Empfänger für ihr eigenes Geld |
| Geldvorgang korrigieren | Schreibberechtigte der bearbeitenden Einheit; Geldhalter für ihre eigenen Vorgänge |
| Bankanträge aus Aufträgen bestätigen | Bankpersonal (siehe [Kartellbank](Kartellbank#anträge-aus-auec-aufträgen)) |

Die maßgebliche, vollständige Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Optimistic Locking

Jede Auftrags-Änderung trägt eine Version. Bearbeitet jemand denselben Auftrag parallel, scheitert das Speichern mit dem Hinweis „Konflikt: Jemand war schneller" — dann über „Aktuelle Werte laden" den aktuellen Stand holen und erneut versuchen. Der Kommentar hat eine eigene Version neben den übrigen Angaben: Wer nur den Kommentar ändert, lässt die Version der übrigen Angaben wie Handle oder Zeilen unverändert, und eine Änderung, die den Kommentar nicht berührt, lässt die des Kommentars. Das Bearbeitungsfenster prüft beide, damit keine gleichzeitige Änderung unbemerkt überschrieben wird. Notiz-Änderungen am Bearbeiter haben ihre eigene Version und kollidieren nicht mit Auftrags-Änderungen.

## Verwandte Seiten

- [Organisation](Organisation) — Staffeln, Spezialkommandos und der Profit-Bereich.
- [Kartellbank](Kartellbank#anträge-aus-auec-aufträgen) — Bankanträge aus aUEC-Aufträgen.
- [Lager](Lager) — die Lagereinträge, die einem Auftrag zugeordnet und übergeben werden.
- [Handel](Materialien) — der Material-Katalog hinter den Auftragszeilen.
- [Persönliches Inventar](Persoenliches-Inventar) — Bauplan-Besitzstände hinter der Blaupausen-Abdeckung.
- [Patchwechsel](Patchwechsel) — was ein Star-Citizen-Patch im Basetool ändert.