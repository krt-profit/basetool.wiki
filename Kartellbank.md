# Kartellbank

Die Kartellbank ist das interne Bankwesen des Basetools: ein eigener Bereich, in dem ein dediziertes Bankpersonal die Konten der Organisation verwaltet — für Staffeln, Spezialkommandos, Bereiche, das Kartell als Ganzes und die Bank selbst. Sie ist ein eigenständiges Hauptbuch und bewusst **unabhängig** von Saisons, Preislinien und den Profit-Flüssen aus Einsätzen, Operationen und Aufträgen.

Es gibt **keine Konten für einzelne Spieler**. Weil aUEC in Star Citizen nur auf Spielerkonten existiert, führt die Bank zusätzlich eine **Halterverwahrung**: welcher Spieler wie viel Geld der Bank physisch hält. Der Bestand eines Halters ist eine **bankweite Gesamtgröße** und bewusst **von den einzelnen Konten entkoppelt** — das auf einem Konto verbuchte Geld und das, was ein Spieler physisch hält, werden parallel geführt und müssen pro Konto nicht übereinstimmen. Ein Halterbestand **darf ins Minus gehen**: ein Halter streckt notfalls eigenes Geld für eine Auszahlung vor und wird später per Umbuchung wieder ausgeglichen.

> Beträge sind ganze aUEC. Zeiten werden in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.

## Kontoarten

| Art | Eigentümer | Anzahl |
|-----|------------|--------|
| Org-Einheit (`ORG_UNIT`) | eine Staffel oder ein Spezialkommando | höchstens eins pro Org-Einheit |
| Bereich (`AREA`) | ein Bereich | eins pro Bereich |
| Kartell (`CARTEL`) | die Organisationsleitung / Organisation als Ganzes | genau eins |
| Kartellbank (`CARTEL_BANK`) | das Betriebskonto der Bank selbst | genau eins |
| Spezialkonto (`SPECIAL`) | frei benannt, dynamisch angelegt | beliebig viele |

Jedes Konto hat eine generierte, eindeutige Kontonummer im Format `KB-<Nummer>` (z. B. `KB-0042`), einen Anzeigenamen, eine Art und einen Status (`ACTIVE` / `CLOSED`). Alle Konten — auch die beiden Einzelstücke Kartell und Kartellbank — werden zur Laufzeit von der Bankleitung angelegt, nichts wird vorab eingerichtet.

## Konto-Lebenszyklus

- Ein Konto lässt sich **schließen**, wenn sein Kontostand **null** ist (den Rest vorher umbuchen) und **kein offener Antrag** auf ihm liegt. Ein geschlossenes Konto ist schreibgeschützt, bleibt aber mit voller Historie sichtbar.
- Geschlossene Konten können von der Bankleitung wieder **eröffnet** werden.
- Konten werden **nie hart gelöscht**. Korrekturen laufen über Stornos, nicht über Löschungen.

## Buchungen und Hauptbuch

Alle Wertbewegungen landen in einem **fortschreibenden Hauptbuch** — Zeilen werden nie geändert oder gelöscht. Buchungsarten:

- **Einzahlung** — benennt den Spieler (Halter), der das Geld physisch erhalten hat; optional zusätzlich die **Gegenpartei**, also den Einzahler.
- **Auszahlung** — benennt den Spieler (Halter), der es ausgezahlt hat; optional zusätzlich die **Gegenpartei**, also den Empfänger.
- **Konto-Transfer** — bewegt Geld zwischen **zwei Konten** (z. B. Staffel → SK); dabei ziehen sowohl der Kontostand als auch die Verwahrung mit (ein Quell- und ein Zielhalter, die derselbe Spieler sein können). Ein Selbst-Transfer (gleiches Quell- und Zielkonto) wird abgewiesen.
- **Halter-Umbuchung** — verschiebt **nur die Verwahrung** zwischen zwei Haltern, ohne ein Konto zu berühren. So gleichen Bankmitarbeiter im Haltermenü ihre Bestände untereinander aus und holen Halter mit Minusbestand wieder auf null. Quell- und Zielhalter müssen verschieden sein. Auf die Umbuchung fällt die **In-Game-Transfergebühr** an; sie wird vom **KRT-/Kartell-Konto** getragen (siehe unten „In-Game-Transfergebühr").
- **Storno** — korrigiert eine fehlerhafte Buchung als gespiegelte Gegenbuchung mit Verweis auf das Original. Ein Storno und ein Wipe-Reset sind selbst **nicht stornierbar**; zweimal stornieren wird abgewiesen.

**Jede Buchung benennt genau einen Halter.** Ein **Konto** darf nie unter null fallen: eine Auszahlung oder ein Transfer kann nur so viel bewegen, wie das Konto deckt; parallele Buchungen können ein Konto nicht gemeinsam überziehen (Prüfung innerhalb der Buchungstransaktion). Der **Halterbestand** dagegen darf ins Minus gehen — er wird nicht gedeckelt, sondern später per Umbuchung ausgeglichen.

> **Gegenpartei (von wem / an wen):** Bei einer **Einzahlung** lässt sich optional festhalten, **wer** das Geld eingezahlt hat (der Einzahler), bei einer **Auszahlung**, **an wen** es geht (der Empfänger) — jeweils aus den Tool-Nutzern ausgewählt. Gehört die Person einer Einheit an, kann zusätzlich **die Einheit** mitgewählt werden — egal welcher Art (Staffel, Spezialkommando, Bereich oder Organisationsleitung), gewählt aus den eigenen Mitgliedschaften der Person; bei genau einer Mitgliedschaft automatisch vorausgewählt, bei mehreren wählt man die passende. Ist die Person **kein Tool-Nutzer**, lässt sich per Schalter **„Kein Tool-Account"** stattdessen ihr **Name frei eintragen**; die Einheit wird dann aus **allen** aktiven Org-Einheiten gewählt (nicht nur aus Mitgliedschaften — es gibt ja keinen verknüpften Nutzer). Der bisherige Weg über einen Tool-Nutzer bleibt unverändert; beides zugleich geht nicht. Die Gegenpartei ist getrennt vom Halter — der Halter ist der Bank-Verwahrer, die Gegenpartei die externe Person — und erscheint in der Kontohistorie und im Kontoauszug in der Spalte **„Quell-/Zielkonto"**, die bei einem Konto-Transfer das Gegenkonto (mit Richtungspfeil) und bei einer Ein-/Auszahlung die Gegenpartei zeigt, sowie im Audit-Log. Sie ist auch auf den **Mitglieder-Ansichten sichtbar** — dort bleibt nur der Halter (die physische Verwahrung) ausgeblendet. Bei einem **Einzahlungs- oder Auszahlungsantrag** wird der Antragsteller als Gegenpartei vermerkt, samt seiner primären Einheit (bei mehreren Mitgliedschaften die vorrangige; bei keiner ohne Einheit). Konto-Transfers halten von/zu Konto und Halter ohnehin schon fest.

> **In-Game-Transfergebühr:** Wo die Bank für ein Mitglied Geld im Spiel versendet, fällt eine Star-Citizen-Transfergebühr an (standardmäßig 0,5 %, organisationsweit unter `/admin/settings` einstellbar). Sie wird bei **Auszahlungen**, **Konto-Transfers mit Halterwechsel** und **Halter-Umbuchungen** berücksichtigt. Standardmäßig ist der eingegebene Betrag der Betrag, der **beim Ziel ankommen** soll; die Gebühr kommt **obendrauf** und wird vom belasteten Quellkonto getragen, sodass beim Ziel der volle Betrag ankommt. Wer also 500.000 abbuchen oder transferieren will, dem werden bei 0,5 % **502.500 belastet**. Reicht der Kontostand nicht für Betrag plus Gebühr, wird die Buchung **abgelehnt** — ein Konto geht nie ins Minus.
>
> Optional lässt sich bei **Auszahlung** und **Transfer** der Schalter **„Gebühr im Betrag enthalten"** setzen (standardmäßig **aus**): Dann gilt der eingegebene Betrag als **abgebuchter** Betrag, und beim Empfänger kommt **Betrag minus Gebühr** an — 500.000 abgebucht → **497.500 kommen an**. Ein Betrag, der die Gebühr nicht übersteigt, wird abgelehnt. Die Live-Vorschau im Buchungsdialog zeigt Gebühr, **„wird abgebucht"** und **„kommt an"** für den gewählten Modus an.
>
> Bei der internen **Halter-Umbuchung** trägt die Gebühr das **KRT-/Kartell-Konto** (`CARTEL`): der Bestand des abgebuchten Halters verringert sich um Betrag plus Gebühr, der Zielhalter erhält den vollen Betrag, und die Gebühr wird direkt vom KRT-Konto abgebucht. Fehlt das KRT-Konto, ist es geschlossen oder reicht sein Guthaben nicht, wird die Umbuchung abgelehnt (das KRT-Konto geht nie ins Minus); sehr kleine Beträge, deren Gebühr auf 0 aUEC rundet, bleiben gebührenfrei. **Ganz gebührenfrei** sind eine **Einzahlung** und ein Transfer **ohne Halterwechsel**.

> **Begründung (bei Auszahlung und Transfer):** Eine **Auszahlung** oder ein **Konto-Transfer** kann eine **Begründung** (Freitext) tragen — sowohl beim direkten Buchen durch das Bankpersonal als auch im Antrag. Beim Abruf aus dem **KRT-/Kartell-Konto**, dem **Bank-Betriebskonto** oder einem **Sonderkonto** ist die Begründung **Pflicht**; bei **Staffel-, Spezialkommando- und Bereichskonten** ist sie — wie die Notiz — **optional**. Bei einer **Einzahlung** entfällt das Feld (es wird dort weder angezeigt noch erfasst). Die Begründung wird wie die Notiz in der Buchungshistorie und im Kontoauszug- sowie 3-Monats-Report-PDF angezeigt und vom Antrag bis zur Bestätigung übernommen. Sie ist nicht spieleridentifizierend und bleibt daher — anders als der Halter — auch in den eingeschränkten Mitglieder-Ansichten sichtbar. Fehlt sie, wo sie Pflicht ist, wird die Buchung mit einem Hinweis abgelehnt.

### Split-Einzahlung — Anteil auf alle Staffelkonten

Eine **Einzahlung** kann optional einen Teil des Betrags **gleichmäßig auf alle aktiven Staffelkonten verteilen**. Dazu im Einzahlungsdialog (Bankpersonal) bzw. im Einzahlungsantrag das Häkchen **„Anteil gleichmäßig auf alle Staffelkonten verteilen"** setzen und einen **Prozentsatz (1–100)** angeben:

- Dieser Prozentsatz des eingezahlten Betrags wird **gleichmäßig nach Anzahl** auf alle aktiven Staffelkonten aufgeteilt; das **in der Einzahlung angegebene Konto** erhält den **Rest** (100 − Prozentsatz).
- Ist das angegebene Konto selbst ein Staffelkonto, bleibt es bei der Verteilung **außen vor** — es bekommt nur den Rest.
- Alle Beträge bleiben **ganzzahlig**: lässt sich der Anteil nicht glatt aufteilen, werden die übrigen aUEC der Reihe nach je 1 vergeben, sodass die Summe **exakt** dem Einzahlungsbetrag entspricht. Eine Live-Vorschau zeigt vor dem Buchen den verteilten Anteil und den Restbetrag.
- Es bleibt **eine gebührenfreie Einzahlung** (eine Buchung); das Geld landet wie üblich einmalig bei dem benannten Halter, nur die Gutschrift verteilt sich auf mehrere Konten.
- Ziel sind **ausschließlich Staffelkonten** (Spezialkommando-, Bereichs-, Kartell-, Kartellbank- und Sonderkonten nicht). Gibt es kein aktives Staffelkonto, oder ergibt der Anteil weniger als 1 aUEC, wird die Buchung mit einem Hinweis abgelehnt.

Beim **Einzahlungsantrag** wird der Prozentsatz gespeichert; die konkrete Aufteilung berechnet das Bankpersonal **bei der Bestätigung** anhand der dann aktiven Staffelkonten — der Bestätigungsdialog zeigt den Split vorab an. Im Audit-Log erscheint eine Split-Einzahlung als eigener Eintrag **„Einzahlung (Split)"**.

Beispiel: 1.000.000 aUEC auf das Kartellkonto, 40 % Split, vier aktive Staffelkonten → je Staffelkonto 100.000 aUEC, das Kartellkonto behält 600.000 aUEC.

## Berechtigungen

Die Bank hängt an zwei eigenen Keycloak-Rollen plus feingranularen Grant-Zeilen — und ist **völlig unabhängig von der Org-Einheits-Mitgliedschaft** (REQ-BANK-008). Eine Staffel- oder SK-Mitgliedschaft qualifiziert oder disqualifiziert niemanden für die Bank; der aktive Bereich (Admin-Pin) und Org-Rollen haben **keinerlei** Einfluss auf Bank-Entscheidungen.

- **Bankmitarbeiter** (`BANK_EMPLOYEE`) — darf den Bankbereich betreten und Konten sehen, für die er eine Grant-Zeile besitzt.
- **Bankleitung** (`BANK_MANAGEMENT`) — sieht und verwaltet **alle** Konten, Halter und Grants.

Rollen-Hierarchie: `ADMIN > BANK_MANAGEMENT > BANK_EMPLOYEE`. Admins passieren jedes Bank-Gate, die Bankleitung jedes Mitarbeiter-Gate.

### Grants (Konto-Rechte)

Feinrechte sind **app-verwaltete Grant-Zeilen**, keine Keycloak-Rollen: eine Zeile pro (Mitarbeiter, Konto). Die **Existenz** der Zeile gibt **Lesezugriff** auf das Konto; drei unabhängige Flags steuern die Buchungsrechte: **einzahlen**, **auszahlen**, **transferieren** (eine Zeile ganz ohne Flags ist reine Lesesicht). Grants verwaltet die Bankleitung; sie können **nur** an Nutzer vergeben werden, die die Rolle `BANK_EMPLOYEE` halten. Jede Grant-Änderung wird auditiert.

### Wer darf was?

Spalten: **Member** = beliebige Org-Rolle ohne Bankrolle · **Bankmitarbeiter** = `BANK_EMPLOYEE` (mit Grants) · **Bankleitung** = `BANK_MANAGEMENT`.

| Funktion | Anonym | Member | Bankmitarbeiter | Bankleitung | Admin |
|----------|:------:|:------:|:---------------:|:-----------:|:-----:|
| Bankbereich + Dashboard betreten, Konten **mit Grant** sehen | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Alle** Konten, Halter, Grants sehen | ❌ | ❌ | ❌ | ✅ | ✅ |
| Einzahlen / Auszahlen / Transfer | ❌ | ❌ | ✅ je Flag | ✅ | ✅ |
| **Sonderkonto** anlegen (mit Vollzugriff darauf) + Haltermenü/Halter-Umbuchung nutzen | ❌ | ❌ | ✅ | ✅ | ✅ |
| Andere Kontotypen anlegen/umbenennen/schließen/wiedereröffnen, Halter-Registry, Grants verwalten | ❌ | ❌ | ❌ | ✅ | ✅ |
| Storno einer Buchung | ❌ | ❌ | ❌ | ✅ | ✅ |
| Kontoauszug-PDF (gesehene Konten) | ❌ | ❌ | ✅ | ✅ | ✅ |
| 3-Monats-Report über alle Konten | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Audit-Log** lesen | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Wipe-Reset** auslösen | ❌ | ❌ | ❌ | ❌ | ✅ |

Das **Audit-Log ist bewusst nur für Admins** sichtbar — die Bankleitung sieht es nicht. Jede Bankänderung (Buchungen, Stornos, Konto-Lebenszyklus, **Wechsel des/der Kontoverantwortlichen**, Halter- und Grant-Änderungen, PDF-Exporte, Wipe-Reset) schreibt genau eine unveränderliche Audit-Zeile.

Die maßgebliche Rechtematrix steht im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Im Bankbereich (Seitenleiste)

- **Bank-Dashboard** (`/bank`) — eine Karte pro sichtbarem Konto mit aktuellem Stand und Netto-Veränderung der letzten 30 Tage plus 30-Tage-Trend. Bankmitarbeiter sehen ihre Grant-Konten; die Bankleitung (und Admins) sehen alle Konten plus Summenleiste. Einzelne Buchungen liegen auf der Konto-Detailseite, nicht im Dashboard. Zwei **Ansichts-Checkboxen** oben lassen sich umstellen und werden **pro Nutzer gespeichert**: **„Tabellenansicht"** und **„Nach Bereich gruppieren"**. Beide leer (Standard) ergibt die **Kachelansicht** in alphabetischer Reihenfolge (A–Z); angehakt schaltet auf die Tabellen- bzw. die Bereichsansicht. In der Bereichsansicht werden dieselben Konten in **farblich markierte Gruppen** untereinander gegliedert — zuerst KRT und Kartellbank, dann je Bereich (mit Bereichs-, Staffel- und SK-Konten) in der jeweiligen Bereichsfarbe, am Ende die Sonderkonten, eine Gruppe „Ohne Bereich" und die geschlossenen Konten. Die Karten sind **alphabetisch nach Kontonamen** sortiert — wie die Konten überall sonst auch: in jeder Übersicht und in jedem Auswahlfeld (Bankverwaltung, Berechtigungen, das Zielkonto im Transfer- und Antragsdialog, die Kontenkarten der Org-Einheits-Bank). Die **Konto-Auswahlfelder** (Ziel- und Quellkonto im Buchungsfenster, das Konto im Berechtigungsdialog und der Kontofilter der Berechtigungen) laden ihre Vorschläge inzwischen **beim Tippen vom Server** nach, statt vorab eine feste Liste mitzuliefern: Man tippt einen Teil von **Kontonummer oder -name** und wählt aus den Treffern (aktive Konten). Dadurch bleibt jedes Konto auch bei sehr vielen Konten erreichbar — früher war die Liste bei 500 Konten still abgeschnitten. Neben den Ansichts-Checkboxen steht ein **Suchfeld**, das die Kontokacheln beim Tippen live nach Kontonamen filtert: nicht passende Kacheln werden sofort ausgeblendet (rein im Browser, ohne Neuladen), das Leeren des Felds zeigt wieder alle. Passt keine Kachel, erscheint ein kurzer Hinweis. Das Suchfeld steht jedem offen, der Kacheln sieht — auch Bankmitarbeitern, nicht nur der Bankleitung. In der Kopfzeile steht außerdem ein **„Kontobewegung"**-Button, mit dem das Bankpersonal direkt gegen ein gewähltes Konto bucht (Ein-/Auszahlung/Transfer — dasselbe Fenster wie in der Anträge-Übersicht; nach dem Buchen aktualisiert sich die Übersicht ohne Neuladen); der **3-Monats-Report** bleibt der Bankleitung vorbehalten. **Verwaltung** und **Berechtigungen** erreicht man über die Seitenleiste (siehe unten), nicht mehr über die Dashboard-Kopfzeile.
- **Bankverwaltung** (`/bank/manage`) — Konten anlegen und schließen sowie die Halter-Registry pflegen. Bankmitarbeiter erreichen die Seite ebenfalls, dürfen dort aber nur **Sonderkonten** anlegen (und erhalten darauf automatisch Vollzugriff) und das **Haltermenü** nutzen; Umbenennen, Schließen, Wiedereröffnen, andere Kontotypen, die manuelle Halter-Registry und die Berechtigungen bleiben der Bankleitung vorbehalten. Beim Aufruf öffnet sich direkt der Reiter **Halter** (links); der Reiter **Konten** folgt rechts. Der Reiter **Konten** ist **seitenweise paginiert** (Blätter-Steuerung und Seitengrößen-Wahl unter der Tabelle, wie in der Buchungshistorie); die Zahl am Reiter zeigt die **Gesamtzahl** aller Konten, nicht nur die aktuelle Seite. Im Reiter **Halter** stehen die bankweiten Halterbestände, die **Halter-Umbuchung** und der Klick auf einen Halter, der dessen Verwahrungs-Historie samt **Kontostand-Aufteilungsrechner** öffnet (siehe unten; Bankmitarbeiter sehen nur den eigenen Halter, die Bankleitung jeden). Nur der Bankleitung zeigt sich zusätzlich der Reiter **KRT-Freigaben**, in dem sie die zwei Freigabe-Schwellen des KRT-Kontos pflegt (siehe „KRT-Konto: Freigabe in drei Stufen").
- **Berechtigungen** (`/bank/grants`, Bankleitung) — Grants pro (Mitarbeiter, Konto) verwalten. Die gewählte Gruppierung („Nach Konto" / „Nach Mitarbeiter") und der Konto- bzw. Mitarbeiter-Filter werden **pro Nutzer gespeichert** und beim nächsten Öffnen wiederhergestellt.
- **Anträge** (`/bank/requests`) — Warteschlange der Buchungsanträge zum Bestätigen oder Ablehnen (siehe unten). Die Anträge stehen in **einer Tabelle mit parallelen Status-Filtern als Checkboxen** (Ausstehend / Bestätigt / Abgelehnt / Zurückgezogen), die sich unabhängig an- und abhaken lassen; standardmäßig ist nur **Ausstehend** angehakt, und die Auswahl wird **pro Nutzer gespeichert**. **Begründung und Notiz** eines Antrags lassen sich je Zeile **ausklappen** (Pfeil am Zeilenanfang). Die letzte Spalte heißt **„Entscheidung"**: Bei einem offenen Antrag stehen dort die Buttons **Bestätigen** und **Ablehnen**, bei einem bereits entschiedenen Antrag die Person, die ihn bestätigt oder abgelehnt hat. Ein Antrag über dem Genehmigungslimit trägt neben seinem Status den Marker **„Über Limit"** (gelb, solange er offen ist, danach grau) bzw. **„Freigegeben"**, sobald die/der Kontoverantwortliche im Tool freigegeben hat. Über der Tabelle steht zusätzlich ein **„Kontobewegung"**-Button, mit dem das Bankpersonal direkt gegen ein gewähltes Konto buchen kann (Ein-/Auszahlung/Transfer — nicht als Antrag).

Im Admin-Bereich liegen zusätzlich `/admin/bank` und das Audit-Log `/admin/bank-audit` (beide Admin-only). Mehr dazu unter [Administration](Administration).

### Konto-Detailseite (Bankpersonal)

Ein Klick auf eine Konto-Karte im Dashboard öffnet die **Konto-Detailseite** des Kontos. Sie zeigt den Kontokopf (Name, Kontoart, Status, Kontonummer), den aktuellen Kontostand, die 30-Tage-Veränderung und die Buchungszahl sowie die **paginierte Buchungshistorie** mit Datum, Buchungsart, Halter, der Spalte **„Quell-/Zielkonto"** (Gegenkonto eines Transfers bzw. Ein-/Auszahler) und vorzeichenfarbenem Betrag. **Begründung und Notiz** einer Buchung erscheinen erst beim Klick auf die Zeile in einer **ausklappbaren Unterzeile** — die Ausklappbarkeit ist an einem **Pfeil am Zeilenanfang** erkennbar, die Begründung steht darin zuerst. Die **Konto-Infos** (Kontonummer, Art, Org-Einheit, Status, Anlegedatum) liegen als **standardmäßig eingeklappte Kachel über** der Buchungshistorie; etwaige **Freigabe-Limits** stehen als **eigene, immer sichtbare Kachel darüber** und müssen nicht erst aufgeklappt werden. Von hier lässt sich auch der **Kontoauszug (PDF)** für einen frei wählbaren Zeitraum erzeugen.

Über der Buchungshistorie steht eine **Saldoverlauf-Grafik**: sie zeigt den Verlauf des Kontostands über einen **wählbaren Zeitraum** — als Vorgaben **30 Tage / 90 Tage / 1 Jahr / Gesamt**, standardmäßig 90 Tage — und, sofern ein **Kontostandsziel** gesetzt ist, dieses zusätzlich als gestrichelte Linie. Die Zeitraum-Wahl wird **pro Nutzer im Browser gemerkt** (eine gemeinsame Einstellung für die Bank- und die Org-Einheits-Detailansicht) und beim nächsten Öffnen eines Kontos wieder angewendet. **Grafik und Buchungshistorie lassen sich jeweils ein- und ausklappen** (standardmäßig beide ausgeklappt); der Ein-/Ausklapp-Zustand wird **pro Nutzer im Browser gespeichert** und bleibt so beim nächsten Öffnen erhalten. Auf **sehr breiten Bildschirmen** (z. B. Vollbild auf 4K) stehen Grafik und Historie **nebeneinander** (Grafik links, Historie rechts), sonst untereinander mit der Grafik oben. Die Buchungshistorie lässt sich über ein **Von/Bis-Feld nach Zeitraum filtern** (standardmäßig die letzten 90 Tage) und blättert mit den Standard-Steuerelementen und wahlweise **10, 50 oder 100 Einträgen pro Seite** (Standard 50).

Welche Aktionen verfügbar sind, hängt an den Grant-Flags: Ein einzelner Button **„Kontobewegung"** erscheint, sobald **mindestens eines** der Flags (einzahlen / auszahlen / transferieren) auf diesem aktiven Konto gesetzt ist. Die **Art der Buchung** (Einzahlung / Auszahlung / Transfer) wählt man **im Dialog**, wo nur die tatsächlich erlaubten Arten angeboten werden und sich die passenden Felder ein- und ausblenden. Die **Feld-Hinweise** im Buchungsdialog stehen nicht mehr klein unter den Feldern, sondern erscheinen als **„?"-Symbol** am Feld, das den Hinweis beim Überfahren (oder per Tastaturfokus) gut lesbar einblendet — auch Hinweise wie „die Gegenpartei ist optional". Eine Grant-Zeile **ganz ohne Flags** macht die Seite zur reinen Lesesicht — die Historie und der Kontoauszug bleiben sichtbar, aber es lässt sich nichts buchen. Bankmitarbeiter sehen die vollständige Ansicht inklusive **Halter-Spalte**; auf einem geschlossenen Konto entfallen alle Buchungsaktionen. Sind für das Konto **Freigabe-Limits** gesetzt, werden sie hier in einer eigenen Kachel über der Konto-Info nur **schreibgeschützt angezeigt** — für jede Bankrolle gleichermaßen, also auch für einen Bankmitarbeiter und ebenso für die Bankleitung und Admins; gesetzt und entfernt werden sie ausschließlich in der **Org-Einheits-Bank** (Reiter „Verantwortung & Sichtbarkeit", siehe „Genehmigungslimits und ‚Fremde Anträge'" weiter unten). (Die schreibgeschützte, Halter-redigierte Variante derselben Seite für KRT-Mitglieder ohne Bankrolle ist weiter unten unter „Read-only-Detailansicht" beschrieben.)

### Halter-Detailseite und Kontostand-Aufteilungsrechner

Im Reiter **Halter** der Bankverwaltung öffnet ein Klick auf einen Halter dessen **Verwahrungs-Historie** (`/bank/holders/{id}`) — eine schreibgeschützte Detailseite. Bankmitarbeiter erreichen nur ihren **eigenen** Halter, die Bankleitung (und Admins) jeden. Oben stehen der globale Gesamtbestand des Halters und die Buchungszahl; darunter listet die paginierte Historie jede Buchung, die seinen Bestand bewegt hat — neueste zuerst, mit Datum, Buchungsart, **Bezug**, Notiz und vorzeichenfarbenem Betrag (Plus = erhalten, Minus = ausgezahlt). Die **Bezug**-Spalte nennt bei Ein-/Auszahlung, Transfer und Storno das betroffene **Konto** und bei einer **Halter-Umbuchung** den **Gegenhalter** (mit Richtungspfeil); bei einem Wipe-Reset bleibt sie leer. Die Seite ändert nichts und schreibt keine Audit-Zeile.

Auf derselben Seite liegt der **Kontostand-Aufteilungsrechner** (Abschnitt „Kontostand-Aufteilung"). Der Halter trägt seinen **aktuellen In-Game-Kontostand** ein, und die Seite rechnet sofort aus, wie viel davon **bank-reserviert** ist (das entspricht seinem globalen Halterbestand) und wie viel **privat** ihm gehört (eingegebener Kontostand minus Halterbestand). Es ist ein **reiner Rechner** — alles passiert im Browser, **nichts wird gespeichert** und keine Buchung ausgelöst. So sieht ein Halter auf einen Blick, welcher Teil seines Spielguthabens der Bank gehört. Ist das Privat-Ergebnis negativ, hält er physisch weniger, als die Bank verbucht hat (eine Unterdeckung); ist sein Halterbestand selbst negativ, schuldet die Bank ihm Geld, und sein privates Guthaben liegt über dem eingegebenen Kontostand.

## PDF-Auswertungen

- **Kontoauszug** — für jedes sichtbare Konto, über einen frei wählbaren Zeitraum: Anfangsbestand, jede Buchung im Zeitraum mit laufendem Saldo, Endbestand. Jede Buchungszeile vermerkt ihren Halter und die Spalte **„Quell-/Zielkonto"** (Gegenkonto eines Transfers bzw. Ein-/Auszahler); **Begründung und Notiz** stehen in einer eingerückten **Unterzeile** direkt unter der Buchung (Begründung zuerst). Eine kontobezogene Halter*verteilung* gibt es seit der Entkopplung nicht mehr.
- **3-Monats-Report** (Bankleitung) — ein einziges PDF über **alle** Konten der letzten drei Monate mit Eröffnungs-/Schlussbestand, Ein-/Ausgängen, Netto-Veränderung und den einzelnen Buchungen je Konto. Den Abschluss bildet ein **bankweiter Halterbestand-Abschnitt** (die aktuelle Gesamtverwahrung je Halter), nicht mehr eine Verteilung pro Konto.

Beide PDFs folgen dem DAS-KARTELL-Design (Lato, KRT-Orange) und werden mit deutschen Beschriftungen erzeugt. Jeder Export wird auditiert.

## Wipe-Reset (Admin)

Ein Star-Citizen-Wipe löscht die In-Game-Währung. Der Admin-Bereich hat **einen Knopf**, der **beide** Dimensionen auf null zurücksetzt: jeden Kontostand **und** jeden bankweiten Halterbestand. Historie, Auszüge und Audit-Trail bleiben vollständig **erhalten** — nichts wird gelöscht. Die Aktion erfordert `ADMIN`, eine Gefahren-Bestätigung mit Eingabe-zum-Bestätigen, und ist idempotent (ein zweiter Klick auf eine bereits leere Bank ist ein No-op).

## Org-Einheits-Bank — Zugang für Mitglieder, Verantwortliche und Leitungen

Außerhalb des Bankbereichs gibt es — **ohne Bankrolle** — die Seitenleisten-Position **„Org-Einheits-Bank"** (`/org-unit-bank`). Sie steht inzwischen **jedem KRT-Mitglied** offen (das KRT-/Kartell-Konto ist für alle sichtbar, einzelne Konten können zusätzlich freigeschaltet sein) und ändert nichts an der OrgUnit-Blindheit der Bank: Hauptbuch und Bankrechte bleiben unberührt. Welche Konten man hier sieht, entscheidet sich pro Konto und Person.

Die Seite hat zwei Reiter: **Konten** (die für dich sichtbaren Konten) und **Meine Anträge** (deine eigenen Anträge mit Status). In **Meine Anträge** kannst du eine Zeile über den **Pfeil am Zeilenanfang aufklappen** und siehst dann Begründung, Notiz und Empfänger des Antrags — genauso wie in der Antragsliste der Bank und bei den fremden Anträgen. Die „Notiz Bankmitarbeiter" steht dort bewusst **nicht**: sie ist eine bankinterne Anmerkung.

### Wer welches Konto sieht

- **KRT-/Kartell-Konto:** für **alle** Mitglieder sichtbar.
- **Beaufsichtigte Konten (kaskadierend, vgl. [Organisation](Organisation)):** ein **Offizier** sieht das Konto seiner eigenen Staffel, ein **SK-Lead** das seines Spezialkommandos; eine **Bereichsleitung** zusätzlich kaskadierend die Konten der untergeordneten Staffeln/SKs; die **Organisationsleitung (OL)** das Kartell-Konto plus alle Bereichs- und Org-Einheits-Konten.
- **Sonderkonten:** automatisch für OL-Mitglieder und Bereichsleiter (rein lesend).
- **Freigeschaltete Konten:** der **Kontoverantwortliche** (siehe unten) kann ein Konto zusätzlich für weitere Personen sichtbar machen — etwa für bestimmte Unterränge, alle Mitglieder der Org-Einheit oder einzeln benannte Nutzer. Bei einem **Bereichskonto** gibt es dafür zusätzlich die Zielgruppe **„Mitglieder des Bereichs"**: das sind **alle Angehörigen des gesamten Bereichs** — die Bereichsleitung plus alle Mitglieder der zum Bereich gehörenden Staffeln und Spezialkommandos (bei Profit z. B. alle Angehörigen der Profit-SKs und -Staffeln und der Bereichsleitung). Das ist bewusst mehr als „Alle Mitglieder", was bei einem Bereichskonto nur die **Bereichsleitung** selbst meint (siehe unten).

Die Seite listet nur **aktive** Konten; geschlossene Konten erscheinen dort nicht. Pro Konto werden Kontostand, der **30-Tage-Trend** (vorzeichenfarbige Veränderung plus Sparkline, wie in der Bankübersicht) und — falls gesetzt — das **Kontostandsziel** mit Fortschritt angezeigt. Über der Kontenliste stehen ein **Suchfeld** und — wie im Bank-Dashboard — eine **Ansichts-Checkbox „Tabellenansicht"**. Das Suchfeld filtert die Konten beim Tippen live nach Kontonamen — nicht passende Konten werden ausgeblendet (rein im Browser, ohne Neuladen); passt kein Konto, erscheint ein kurzer Hinweis. Die Checkbox schaltet die Kontenliste zwischen der **Kachelansicht** (Standard — eine Karte pro Konto) und der **Tabellenansicht** (kompakte Liste) um; eine **Gruppierung wie im Dashboard gibt es hier bewusst nicht**. Beide Ansichten zeigen dieselben Angaben (Name, Kontonummer/Org-Einheit, 30-Tage-Trend, Kontostand, Kontostandsziel, „Details"). Die Wahl wird **pro Nutzer gespeichert** und ohne Neuladen angewendet.

### Kontoverantwortliche/r, Sichtbarkeit und Ziel

Jedes Org-Einheits-Konto hat eine/n **Kontoverantwortliche/n**, abgeleitet aus der Führung: das Staffelkonto der Staffelleiter, das SK-Konto der SK-Leiter, das Bereichskonto der Bereichsleiter, das Kartell-Konto die OL-Mitglieder gemeinsam. Der/die Verantwortliche kann das **Kontostandsziel** setzen und die **Sichtbarkeit** des Kontos konfigurieren. (Sonderkonten haben keine/n Verantwortliche/n; ihre Sichtbarkeit pflegen OL-Mitglieder oder die Bankleitung.) Das Kontostandsziel dürfen außerdem zugriffsberechtigte Bankmitarbeiter setzen.

Weil die/der Kontoverantwortliche aus der Führung **abgeleitet** wird, wechselt sie/er automatisch mit — etwa bei einem neuen Staffelleiter, einer neuen SK-Leitung, einem neuen Bereichsleiter oder einer Änderung der OL. Ein solcher **Wechsel wird im Bank-Audit-Log festgehalten**: mit altem und neuem Verantwortlichen und der Person, die die Führungsänderung veranlasst hat.

### Read-only-Detailansicht

Ein Klick auf ein sichtbares Konto öffnet eine **schreibgeschützte Detailansicht** wie für Bankmitarbeiter. Oben stehen — auf beiden Reitern sichtbar — die **Info-Kacheln** (Kontostand, Kontostandsziel mit Fortschritt, 30-Tage-Veränderung, Buchungszahl); darunter trennen **zwei Reiter** die Inhalte: **Buchungshistorie** und **Verantwortung & Sichtbarkeit**; der zuletzt geöffnete Reiter wird **pro Nutzer gemerkt**. Im Reiter **Buchungshistorie** steht — wie beim Bankpersonal — eine **Saldoverlauf-Grafik** über der Historie: sie zeigt **jedem Betrachter** des Kontos den Verlauf des Kontostands über einen wählbaren Zeitraum (30 Tage / 90 Tage / 1 Jahr / Gesamt, Standard 90 Tage) und, falls gesetzt, das **Kontostandsziel** als gestrichelte Linie (reine Saldo-Darstellung, keine Halter-Angaben). **Grafik und Historie lassen sich ein- und ausklappen** (standardmäßig ausgeklappt, Zustand pro Nutzer im Browser gespeichert) und stehen auf sehr breiten Bildschirmen nebeneinander; die Historie filtert nach **Zeitraum** (Standard: letzte 90 Tage), blättert mit **10/50/100 Einträgen pro Seite** (Standard 50) und erlaubt den Abruf eines **Kontoauszugs (PDF)**. Den Reiter **„Verantwortung & Sichtbarkeit" sieht nur die/der Kontoverantwortliche** (bzw. Bankleitung/Admin) — dort werden **Kontostandsziel**, **Sichtbarkeit** und **Genehmigungslimits** in je einer eigenen Kachel gepflegt; die drei Kacheln stehen je nach Bildschirmbreite nebeneinander oder brechen (bis zu einer Spalte auf dem Smartphone) untereinander um. Reine Betrachter sehen diesen Reiter nicht; ihre geltenden Genehmigungslimits werden ihnen aber weiterhin schreibgeschützt direkt unter den Kacheln angezeigt. Es lässt sich nichts ein-, aus- oder umbuchen. Wie beim Bankpersonal zeigt die Historie die Spalte **„Quell-/Zielkonto"** (Gegenkonto bzw. Ein-/Auszahler) und blendet **Begründung und Notiz** in einer ausklappbaren Unterzeile je Buchung ein. Ausgeblendet ist hier nur die **Halter-Spalte** (welcher Spieler das Geld physisch hält) — auch im Kontoauszug; Bankmitarbeiter behalten zusätzlich die Halter-Spalte.

### Anträge stellen

**Einzahlungen** kann **jede angemeldete Person für jedes aktive Konto** beantragen — auch für Konten, die man nicht sieht, sowie für Sonder- und Kartellbankkonten — und ein Einzahlungsantrag unterliegt **keinem Genehmigungslimit**. **Auszahlungen und Transfers** dagegen darf nur stellen, wer das (Quell-)Konto **sehen** darf; ihr Quellkonto kann kein Sonder- oder Bankbetriebskonto sein (ein Transfer geht vom sichtbaren Quellkonto auf ein beliebiges aktives Zielkonto). Beim Quellkonto **KRT-/Kartell-Konto** ist dabei eine **Begründung** Pflicht (siehe oben); das **Zielkonto** wird nur bei einem Transfer abgefragt. Ein Antrag bewegt zunächst **kein Geld** — er ist offen (`PENDING`) und außerhalb des Hauptbuchs. Erst wenn ein **Bankmitarbeiter** ihn **bestätigt**, wird real gebucht; dabei werden Halter und Transfergebühr erfasst und die Kontodeckung erneut geprüft. Bei einer Einzahlung gibt der Bankmitarbeiter den Antrag wie gewohnt frei, sobald das Geld ingame eingegangen ist. Lehnt das Bankpersonal ab, bewegt sich nichts. Bei einer **Auszahlung** gibst du zusätzlich an, **wer das Geld bekommt** („Empfänger") — das Feld ist mit **dir selbst vorbelegt**, du änderst es also nur, wenn die Auszahlung an jemand anderen geht. Optional wählst du dazu die Einheit dieser Person. Ein Antragsteller sieht nur **seine eigenen** Anträge und kann einen eigenen offenen Antrag **zurückziehen** oder über **„Bearbeiten"** korrigieren, solange er noch offen und **noch nicht freigegeben** ist. Änderbar sind Betrag, Begründung, Notiz, Empfänger und — bei einem Transfer — das Zielkonto. **Konto und Vorgangsart lassen sich nicht ändern**; dafür ziehst du den Antrag zurück und stellst ihn neu. Erhöhst du den Betrag über dein Genehmigungslimit, wird die Freigabepflicht **neu bewertet** — der Antrag braucht dann die Freigabe der/des Kontoverantwortlichen. Hat die/der Kontoverantwortliche den Antrag **bereits freigegeben**, ist er gesperrt: die Freigabe galt für den ursprünglichen Betrag und die ursprüngliche Begründung, deshalb gibt es dann nur noch Zurückziehen und neu stellen. Gegen ein geschlossenes Konto kann kein Antrag gestellt werden. Ein **Einzahlungsantrag** kann zusätzlich anteilig auf alle Staffelkonten verteilt werden — siehe [Split-Einzahlung](#split-einzahlung--anteil-auf-alle-staffelkonten).

Beim Anlegen eines Antrags werden die Bankleitung und die für das Konto berechtigten Bankmitarbeiter per [Benachrichtigung](Benachrichtigungen) informiert; über das Ergebnis (Bestätigung/Ablehnung) wird der Antragsteller benachrichtigt. **Zusätzlich wird die/der Kontoverantwortliche bei jedem Antrag auf dem von ihr/ihm verantworteten Konto benachrichtigt — sowohl beim Anlegen als auch bei der Bestätigung bzw. Ablehnung.** Wer den Antrag selbst gestellt oder bearbeitet hat, wird nicht über die eigene Aktion benachrichtigt.

### Genehmigungslimits und „Fremde Anträge"

Pro Konto und Personengruppe (Unterränge, „Alle Mitglieder der Org-Einheit", bei Bereichskonten zusätzlich „Mitglieder des Bereichs", einzelne Nutzer) kann ein **Genehmigungslimit** gelten — ein Betrag, bis zu dem **eine Auszahlung oder ein Transfer** ohne zusätzliche Freigabe beantragt werden darf. **Einzahlungen unterliegen grundsätzlich keinem Limit.** Limits **konfigurieren** die/der Kontoverantwortliche, die Bankleitung oder ein Admin — **ausschließlich in der Org-Einheits-Bank** (Reiter „Verantwortung & Sichtbarkeit"). Allen Sichtberechtigten werden sie im Kontodetail **nur angezeigt**; auch auf der Bank-Konto-Detailseite (`/bank/accounts/{id}`) sind sie für jede/n — vom Bankmitarbeiter bis zur Bankleitung und Admins — schreibgeschützt und stehen dort in einer eigenen, immer sichtbaren Kachel: Wer bucht, sieht die Grenzen, gegen die gebucht wird. **Jede Änderung an einem Limit wird im Audit-Log festgehalten** (gesetzt/entfernt).

> **„Alle Mitglieder der Org-Einheit" heißt seit Kurzem so — und meinte auch vorher schon genau das.** Das Limit gilt nur für **echte Mitglieder der jeweiligen Org-Einheit**: in einer Staffel alle Staffelmitglieder, in einem Spezialkommando alle SK-Mitglieder, bei einem **Bereichskonto** die **Bereichsleitung**, beim **KRT-/Kartell-Konto** die **Organisationsleitung**. Wer ein Konto nur über eine **Einzel-Freigabe** sieht, ohne Mitglied der Org-Einheit zu sein, fällt **nicht** darunter — für ihn braucht es ein **eigenes** Limit, sonst ist eine Freigabe nötig. Der frühere Name „Alle Mitglieder" ließ mehr vermuten, als das Limit je abdeckte; die gleichnamige Zielgruppe der **Sichtbarkeit** heißt bei Staffel-, SK- und Bereichskonten inzwischen ebenfalls „Alle Mitglieder der Org-Einheit" — nur bei einem **Sonderkonto** bleibt sie „Alle Mitglieder", weil sie dort tatsächlich alle KRT-Mitglieder meint. Die separate Zielgruppe **„Mitglieder des Bereichs"** (nur bei Bereichskonten) umfasst dagegen den ganzen Bereich inklusive der Staffel-/SK-Mitglieder.

Ist für eine Person — direkt oder über ihre Rolle (z. B. KL) bzw. über „Alle Mitglieder der Org-Einheit"/„Mitglieder des Bereichs" — **kein** Limit gesetzt, braucht ihr Auszahlungs- oder Transfer-Antrag **immer** die Freigabe der/des Kontoverantwortlichen. Ist ein Limit gesetzt, ist die Freigabe nur **oberhalb** des Limits nötig. Freigabe ist damit der sichere Standard: ohne Limit handelt niemand freigabefrei — **mit einer Ausnahme: die/der Kontoverantwortliche selbst**. (Früher galt „kein Limit" als unbegrenzt — also ohne Freigabe; das wurde umgestellt.)

> **Die/der Kontoverantwortliche unterliegt auf dem eigenen Konto keinem Limit.** Ein Genehmigungslimit ist ein Instrument der/des Kontoverantwortlichen gegenüber **anderen** — nicht gegen sie/ihn selbst. Wer für ein Konto verantwortlich ist (Staffelleiter beim Staffelkonto, SK-Leiter beim SK-Konto, Bereichsleiter beim Bereichskonto, OL-Mitglieder beim KRT-Konto), kann darüber **frei verfügen**: Auszahlungs- und Transfer-Anträge tragen kein „Über Limit" und brauchen keine zusätzliche Freigabe — unabhängig vom Betrag und davon, welche Limits auf dem Konto gesetzt sind. **Gebucht wird der Antrag trotzdem wie jeder andere durch einen Bankmitarbeiter**, damit die Ingame-Buchung parallel erfolgt; es entfällt ausschließlich die zusätzliche Freigabe.

Braucht ein Antrag eine Freigabe — weil er das Limit übersteigt **oder** weil für die Person gar kein Limit gilt (und sie nicht selbst kontoverantwortlich ist) —, läuft sie **zweistufig**: Zuerst gibt die/der **Kontoverantwortliche** den Antrag im Reiter **„Fremde Anträge"** (die Anträge auf den von ihr/ihm verantworteten Konten) frei; danach kann ein **Bankmitarbeiter** bestätigen, muss dabei aber das Pflichtfeld **„Freigabe durch Kontoverantwortlichen erfolgt"** ankreuzen. Ohne diese Freigabe lässt sich ein solcher Antrag nicht bestätigen. **Begründung und Notiz** eines Antrags lassen sich im Reiter „Fremde Anträge" — wie in der Anträge-Übersicht der Bank — je Zeile **ausklappen** (Pfeil am Zeilenanfang). Gerade bei KRT-Konto, Kartellbank und Sonderkonten, wo die Begründung Pflicht ist, sieht man so schon vor der Freigabe, wofür das Geld gedacht ist. Ist der Antrag bereits gebucht, steht dort zusätzlich die **Notiz Bankmitarbeiter** (siehe unten).

### Notiz Bankmitarbeiter

Zusätzlich zu **Notiz** und **Begründung**, die von der antragstellenden bzw. buchenden Person stammen, kann das **Bankpersonal** bei jeder Buchung eine eigene **Notiz Bankmitarbeiter** erfassen — beim Bestätigen eines Antrags ebenso wie bei einer direkten Einzahlung, Auszahlung oder einem Transfer. Sie ist immer freiwillig (auch bei Einzahlungen, wo es keine Begründung gibt) und dient internen Anmerkungen wie „in zwei Tranchen übergeben" oder „nach Rücksprache mit der SL".

Angezeigt wird sie überall dort, wo auch Notiz und Begründung stehen: in der Buchungshistorie des Kontos, in der Anträge-Übersicht, im Reiter „Fremde Anträge" sowie im Kontoauszug und im 3-Monats-Report.

**Wichtig:** Für **Mitglieder einer Org-Einheit** ist sie **nicht** sichtbar. In deren schreibgeschützter Kontoansicht und in deren Kontoauszug wird sie ausgeblendet — genauso wie die Halter-Spalte. Notiz und Begründung bleiben dort dagegen sichtbar. Die Notiz Bankmitarbeiter ist also eine bankinterne Anmerkung; Bankpersonal, Bankleitung, OL und Kontoverantwortliche lesen sie, gewöhnliche Mitglieder nicht.

### KRT-Konto: Freigabe in drei Stufen

Für das **KRT-/Kartell-Konto** (`CARTEL` — nicht das Kartellbank-Betriebskonto) gelten statt der personengruppen-basierten Limits **drei betragsabhängige Freigabe-Stufen** für Geld, das das Konto verlässt (Auszahlung oder Transfer). Die **Bankleitung** legt dazu im Reiter **„KRT-Freigaben"** der Bankverwaltung zwei Schwellen fest:

- **bis zur ersten Schwelle** gibt ein **Bankmitarbeiter** selbst frei (er bestätigt bzw. bucht direkt);
- **über der ersten bis zur zweiten Schwelle** muss die **Bankleitung** freigeben;
- **über der zweiten Schwelle** muss die **Organisationsleitung** freigeben.

Lässt die Bankleitung die erste Schwelle leer, kann ein Bankmitarbeiter nichts selbst freigeben; lässt sie die zweite leer, gibt es keine OL-Stufe (die Bankleitung gibt dann alles oberhalb der ersten Schwelle frei). Die Stufen werden jedem Betrachter im Kontodetail **schreibgeschützt angezeigt**, und **jede Änderung der Schwellen wird im Audit-Log festgehalten**.

Die Freigaben durch **Bankleitung** bzw. **Organisationsleitung** erfolgen im Reiter **„Fremde Anträge"** der Org-Einheits-Bank, jeweils **nur für ihre eigene Betragsstufe** (die Bankleitung sieht dort die Anträge der mittleren Stufe, die OL die der obersten; Admins sehen alles). Anschließend bestätigt ein **Bankmitarbeiter** mit dem Pflicht-Häkchen wie oben — die Bankleitung, die in der Rollen-Hierarchie ohnehin die Mitarbeiter-Rechte einschließt, kann den Antrag auch selbst in der Anträge-Warteschlange bestätigen und buchen. Beträge bis zur ersten Schwelle braucht der Bankmitarbeiter **nicht** extern freigeben zu lassen — er bestätigt direkt.

**Über der ersten Schwelle wird eine Direktbuchung automatisch zum Antrag:** eine **direkte** Auszahlung oder ein direkter Transfer eines **Bankmitarbeiters** vom KRT-Konto **über der ersten Schwelle** wird **nicht gebucht**, sondern automatisch als Freigabeantrag angelegt (band-geroutet an Bankleitung bzw. Organisationsleitung). Der Bankmitarbeiter erhält den Hinweis, dass der Antrag erst genehmigt werden muss und er der Bankleitung Bescheid geben soll; Halter und ggf. Empfänger trägt der bestätigende Bankmitarbeiter beim Buchen erneut ein. Die Bankleitung und Admins buchen unbeschränkt direkt.

> **Die Organisationsleitung unterliegt der Betragsstaffel nicht.** Die OL-Mitglieder sind gemeinsam die Kontoverantwortlichen des KRT-Kontos, und wer für ein Konto verantwortlich ist, verfügt darüber frei (siehe oben). Ein Auszahlungs- oder Transfer-Antrag eines **OL-Mitglieds** auf das KRT-Konto braucht daher **keine Freigabe** — unabhängig vom Betrag und ohne die drei Stufen zu durchlaufen. Für **alle anderen Antragsteller** gilt die Staffel unverändert. Gebucht wird auch ein OL-Antrag wie jeder andere durch einen Bankmitarbeiter. Die automatische Umwandlung einer **Direktbuchung** über der ersten Schwelle (siehe unten) bleibt davon unberührt — sie ist eine Ledger-Schutzregel für Bankpersonal, keine Frage der Kontoverantwortung; der daraus entstehende Antrag braucht dann aber keine Freigabe mehr, wenn der buchende Bankmitarbeiter selbst OL-Mitglied ist.

## Live-Aktualisierung

Betrachten mehrere Nutzer dieselbe Bank-Fläche, erscheinen Änderungen **live, ohne die Seite neu zu laden**. Bucht, bestätigt oder storniert jemand eine Kontobewegung, bearbeitet eine Freigabe, einen Antrag, ein Konto oder die Kontoeinstellungen, ziehen die anderen Betrachter derselben Ansicht — Konto-Detail, Dashboard, Antrags-Warteschlange, Verwaltung, KRT-Freigaben und Org-Einheits-Bank — automatisch nach, **jeder in seiner eigenen Filter- und Seitenansicht**. Weil jede Ansicht dabei den frischen Stand samt aktueller Version nachlädt, läuft ein zweiter Bearbeiter seltener in den unten beschriebenen 409-Konflikt. Bearbeitest du selbst gerade etwas (Dialog offen), wird die Aktualisierung über einen **„Aktualisierungen verfügbar"**-Hinweis aufgeschoben statt aufgedrängt.

## Optimistic Locking

Schreibvorgänge tragen eine Version. Bearbeitet jemand parallel denselben Datensatz, erscheint ein 409-Konflikt-Hinweis („bitte neu laden"). Lade die Seite dann neu und wiederhole die Aktion.

## In der Android-App

Die [App](Android-App) hat die Org-Einheits-Bank: die Konten, die du sehen darfst, und einen Tab
**Anträge**. Dort stellst du eine Ein-, Aus- oder Umbuchung, änderst oder ziehst deinen eigenen
Antrag zurück und gibst — auf Konten, für die du verantwortlich bist — fremde Anträge frei oder
nimmst die Freigabe wieder zurück. Unter dem Betrag steht das für dich geltende Freigabe-Limit;
liegst du darüber, sagt die App das, bevor du einreichst. Bei einer Einzahlung steht dort nichts,
denn Einzahlungen brauchen nie eine Freigabe.

Bist du **Bankmitarbeiter oder Bankleitung**, hat die App oben zusätzlich einen Umschalter
**Mitglied | Verwaltung**. Unter „Verwaltung" siehst du alle Konten der Einheit — auch solche, für
die du keine eigene Sichtfreigabe hast, und auch geschlossene. Konten, die du nur wegen deiner
Rolle siehst, sind entsprechend gekennzeichnet.

Wer keine Rolle in der Bank hat, sieht den Umschalter trotzdem, mit einem Schloss. Das ist Absicht:
wer gerade zum Bankmitarbeiter ernannt wurde, soll die Ansicht finden können.

**Direkt buchen kannst du auch in der App.** Im Tab **Konten** liegt unten „Direktbuchung": ein
Blatt mit drei Modi — Einzahlung, Auszahlung, Umbuchung — für eine Buchung, zu der es keinen
Antrag gibt. Ein Halter ist in allen drei Modi Pflicht, „Stand nach Buchung" rechnet mit, und das
Blatt sagt dir vorher, dass es hier **keine zweite Freigabe** gibt: korrigiert wird nur über eine
Storno-Gegenbuchung. Welche Konten du so bebuchen darfst, entscheidet deine Freigabe je Konto —
liegt sie nicht vor, sagt die App das nach dem Tippen.

Liegt der Betrag über deinem Direktbuchungs-Limit, wird **nichts gebucht**: die Buchung geht als
Antrag in die Freigabe, und die App sagt es dir. Der Kontostand ändert sich dann erst nach der
Freigabe.

Das Blatt fragt dasselbe wie das Webtool: **Begründung** (bei KRT-Konto, Bank-Konto und
Sonderkonten Pflicht — ohne sie nimmt der Server die Buchung nicht an), eine interne **Notiz
Bankmitarbeiter**, wer eingezahlt bzw. das Geld bekommen hat samt Einheit, und bei einer Einzahlung
die **Aufteilung auf die Staffelkonten** mit Vorschau.

Auch die **Freigabe-Limits** eines Kontos lassen sich in der App setzen und entfernen — für alle
Mitglieder, den Bereich, eine Rolle oder eine einzelne Person.

**Zwei Dinge bleiben im Browser:** der Admin-Bereich der Bank und der KRT-Stufeneditor.

## Siehe auch

- [Organisation](Organisation) — Staffeln, Spezialkommandos und die Hierarchie Bereich/OL
- [Android-App](Android-App) — was die App von der Bank kann
- [Benachrichtigungen](Benachrichtigungen) — In-App-Hinweise zum Antrags-Lebenszyklus
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — alle Rollen im Überblick
- [Administration](Administration) — Audit-Log und Wipe-Reset
