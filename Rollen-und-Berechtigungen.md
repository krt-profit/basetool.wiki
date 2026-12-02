# Rollen & Berechtigungen

Das Basetool trennt Zugriffe sehr genau. Dieses Dokument erklärt das **Rollen- und Rechtekonzept** vollständig: die globalen Rollen, die kontextuellen Zusatz-Flags, die Bank-Rollen, die kaskadierende Bereichs-/Organisationsleitung und die Sonderfälle (SK-Lead, Discord-Wartezustand). Die in der Codebase verifizierte Vollmatrix mit allen Endpunkten liegt im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). **Bei Abweichungen zählt immer der Code.**

## Zwei Durchsetzungsebenen

Jeder Zugriff wird auf **zwei** unabhängigen Ebenen geprüft und ist nur erlaubt, wenn er **beide** passiert:

1. **Seiten-Ebene** — legt pro Seite fest, ob sie ohne Anmeldung, angemeldet oder nur mit einer Rolle erreichbar ist. Ohne Anmeldung erreichbar sind nur die Einstiegsseite, die Rechtsseiten und ein paar technische Adressen.
2. **Aktions-Ebene** — verfeinert pro Aktion, oft zusätzlich **bezogen auf deine Org-Einheit** (du darfst z. B. nur Daten *deiner* Staffel bearbeiten).

Die beiden Ebenen können sich nur **verschärfen, nie aufweichen**. Eine UI-Schaltfläche, die du nicht sehen darfst, ist nur die halbe Miete — das Backend erzwingt die Berechtigung in jedem Fall.

## Die Rollen

| Rolle (deutsch) | Kennung im Basetool | Wer | Typische Aufgaben |
|---|---|---|---|
| **Offizier** (Offiziersreichweite) | keine Keycloak-Rolle | Führungsebene einer Einheit | Verwaltung **in den Einheiten ihrer Reichweite**: Einsätze leiten, Operationen/Auszahlungen; Seite **Leitung**. Ergibt sich aus der Leitungsposition (siehe unten). Schließt Logistiker + Einsatz-Manager in dieser Reichweite ein. |
| **Logistiker** | `LOGISTICIAN` (Flag) | Logistik-Crew | Lager, Raffinerie, Warenaufträge. **Immer je Einheit** vergeben, nicht global. |
| **Einsatz-Manager** | `MISSION_MANAGER` (Flag) | Einsatz-Planung | Einsätze und Operationen verwalten, Auszahlungen freigeben. **Immer je Einheit** vergeben. |
| **KRT-Mitglied** | `KRT_MEMBER` | Aktives Mitglied | Einsätze anlegen/beitreten, Hangar pflegen, Lager und freigegebene Warenaufträge ansehen. |
| **Bankmitarbeiter** | `BANK_EMPLOYEE` | Bank-Crew | Bankkonten mit Berechtigung sehen, ein-/auszahlen/überweisen je Konto-Flag. Siehe [Kartellbank](Kartellbank). |
| **Bankleitung** | `BANK_MANAGEMENT` | Bank-Führung | Alle Konten, Kontoverwaltung, Berechtigungen, Storno. |

Dazu kommen **drei organisatorische Sonderfälle**, die keine eigene Keycloak-Rolle sind, sondern an Mitgliedschaften hängen: der **SK-Lead**, die **Bereichsleitung** und die **Organisationsleitung (OL)** — siehe unten.

> Neue Konten erhalten mit der Freigabe die Rolle **KRT-Mitglied**. Zeigt ein aktives Konto „Keine Rolle vergeben“, wende dich an die Administration.
>
> Ohne Anmeldung erreichst du nur die Einstiegsseite und die Rechtsseiten (siehe [Erste Schritte](Erste-Schritte#ohne-anmeldung)).

### Eine Redaktionsstufe beim Einsatz-Detail

Von anderen Personen eines Einsatzes siehst du nur das, was jedes Mitglied von jedem sieht (siehe [Was andere Mitglieder von dir sehen](#was-andere-mitglieder-von-dir-sehen)) — das gilt für alle Mitglieder gleich, auch für Logistiker, Einsatz-Manager und Leitung. Der Besitzer und die Einsatz-Manager eines Einsatzes stehen mit Namen da, sobald du den Einsatz sehen darfst. Die Teilnehmerliste selbst, die Beschreibung, die Auszahlungsart und die Kommentare bleiben sichtbar — ein Mitglied ist Teil der Organisation. Details: [Einsätze](Einsätze#was-mitglieder-voneinander-sehen).

### Was andere Mitglieder von dir sehen

Andere Mitglieder sehen von dir **Anzeigename, Rang, Staffeln und deine Profilbeschreibung**. Deinen **Benutzernamen** sehen sie nur, wenn du keinen Anzeigenamen gesetzt hast (dann ist er der Name, den sie sehen). **Rollen, Berechtigungen, Logistiker-/Einsatz-Manager-Kennzeichen, Beitrittsdatum, ob dein Discord-Konto verknüpft ist, und deine zuletzt gelesene Ankündigung** bleiben der Administration vorbehalten — keine Leitungsposition und kein Logistiker-Recht ändert daran etwas, in keiner Einheit und an keiner Stelle der App. Deine E-Mail-Adresse siehst nur du selbst.

Der **Finanz-/Auszahlungsbereich** eines Einsatzes ist eine eigene Fläche und braucht zusätzlich das Recht, den Einsatz zu sehen. Namen, E-Mails und Zugangsdaten landen **nie** in einer redigierten Antwort.

## Rollenhierarchie

```
BANK_MANAGEMENT  > BANK_EMPLOYEE
```

Die Bankleitung hat auch die Rechte der Bankmitarbeiter. Eine Leitungsposition verleiht Logistiker- und Einsatz-Manager-Rechte **in den Einheiten ihrer Reichweite**.

## Logistiker & Einsatz-Manager: je Einheit

Diese Rechte kommen aus einem Kennzeichen an einer aktiven Mitgliedschaft oder aus einem Leitungsrang. Sie setzen die Rolle **KRT-Mitglied** voraus. Ihre Reichweite richtet sich nach der Einheit:

- **Staffel oder SK** – nur diese Einheit.
- **Bereich** – der Bereich und seine Staffeln und Spezialkommandos.
- **Organisationsleitung** – alle Einheiten.

Bei „Alle meine Einheiten“ gelten diese Rechte in der Summe ihrer Reichweiten. Wählst du eine einzelne Einheit, gelten die einheitsgebundenen Rechte dort, wenn sie in deiner Reichweite liegt.

- Das betrifft alle Flächen mit Logistiker- oder Einsatz-Manager-Rechten: Lager, Mindestbestände, Aufträge und Eintragungen, Raffinerie, Bedarf & Spenden, Ankauf, Materialbörse, Einsätze und Operationen.
- **Einsätze ohne eigene Einheit** (Leitungs-Einsätze) verwalten als Einsatz-Manager nur Inhaber eines Einsatz-Manager-Rechts oder einer Leitungsposition in einer Organisationsleitungs- oder Bereichseinheit; Staffel-Einsatz-Manager nicht.
- Ein Mitglied kann **bis zu zwei Staffeln** angehören (plus beliebig vielen SKs), und **jede** dieser Mitgliedschaften trägt ihre **eigenen** Logistiker-/Einsatz-Manager-Flags. Du kannst also in der einen Staffel Logistiker sein und in der anderen nicht — die Flags gelten je Staffel getrennt.
- Die Flags vergibt die Administration je Staffel; in einem SK setzt sie auch dessen Lead (siehe unten und [Organisation](Organisation)). Im Menü erscheinen die zugehörigen Einträge und Reiter nur in den Einheiten, in denen du das Recht hast ([Navigation](Navigation)).

## SK-Lead (Sonderfall)

Ein Mitglied mit dem **Rang SK-Leiter** in einem Spezialkommando ist in *diesem* SK automatisch **sowohl Logistiker als auch Einsatz-Manager** — analog dazu, dass eine Leitungsposition beide Rechte in der eigenen Staffel mitbringt. Der Lead hat außerdem das Recht, die **Mitglieder seines SK zu verwalten** (hinzufügen/entfernen, die Flags Logistiker/Einsatz-Manager setzen) — auf der Mitgliederseite seines SK, die er über [Leitung](Leitung) → „Mitglieder verwalten“ erreicht. Den **SK-Leiter-Rang selbst** vergibt die Bereichsleitung des zugehörigen Bereichs auf der Seite [Leitung](Leitung) — kein Selbst-Ernennen —, und er wirkt **nicht** auf andere SKs. Details: [Organisation](Organisation).

## Bereichsleitung & Organisationsleitung (kaskadierend)

Über Staffeln und SKs liegen zwei weitere Ebenen: der **Bereich** (z. B. Profit, Sub-Radar) und die **Organisationsleitung (OL)** ganz oben. Ihre Zuständigkeit erstreckt sich auf die untergeordneten Einheiten:

- **Bereichsleitung** (Bereichsleiter / -koordinator / -operator) hat **offiziersgleiche** Zuständigkeit über **alle Staffeln + SKs ihres Bereichs** und über die eigenen Bereichsdaten.
- **Organisationsleitung (OL)** hat dieselbe Zuständigkeit über **alles**.
- Der **Grand Admiral** ist ein OL-Mitglied mit einem **Titel** — er hat **exakt die Rechte eines OL-Mitglieds**, keine zusätzlichen (kein eigenes Rechtemodell). Es gibt höchstens einen; er ist auf der Seite [Leitung](Leitung) gekennzeichnet.
- **Strikte Trennung:** Eine Bereichsleitung sieht/bearbeitet **nur** den eigenen Bereich; **nur** die OL übergreift Bereiche.
- **Eigene Daten + im Auftrag anlegen:** Bereich/OL besitzen eigene Aggregate (Lager, Einsätze, Operationen, Aufträge, Raffinerieaufträge) und können stellvertretend für eine untergeordnete Einheit anlegen.
- Ein **SK-Leiter** sitzt zwar organisatorisch in der Bereichsleitung seines Bereichs, das erweitert seine Rechte aber **nicht** auf den Bereich (er bleibt SK-only).

Mitgliedschaftsregeln: bis zu **zwei** Staffeln + beliebig viele SKs; SK-Leiter, Bereichsleitung und OL gehören **keiner** Staffel an. Mehr: [Organisation](Organisation).

### Offiziersreichweite: wo eine Leitungsposition wirkt

„Offizier" ist keine Rolle mehr, die jemand zugewiesen bekommt, sondern ergibt sich **je Einheit aus einer Leitungsposition**:

- Eine **Staffel-Führungsposition** (Staffelleiter, Kommandoleiter, stellvertretende Kommandoleiter, Ensign) und ein **SK-Leiter** wirken in der **eigenen Einheit**.
- Die drei **Bereichs-Ränge** (Bereichsleiter, -koordinator, -operator) wirken im **Bereich und in seinen direkten Untereinheiten** (Staffeln und Spezialkommandos).
- Ein Mitglied der **Organisationsleitung** wirkt in **jeder** Einheit.
- Jede Leitungsposition setzt die Rolle **KRT-Mitglied** voraus. Eine Ernennung ohne sie wird abgelehnt; verliert der Inhaber sie später, bleibt der Posten bestehen, gibt aber keine Rechte mehr.
- Die **Bankleitung** hat keine Offiziersreichweite durch die Bankrolle; ihre Rechte sind rein die der Bank.
- Eine Reichweite gibt es nur, soweit sie reicht: Wer in Staffel A eine Leitungsposition hat und in Staffel B nur Mitglied ist, sieht und ändert auf Leitungs-Seiten (Leitung, Mitglieder-, Bank- und Auftragsverwaltung) nur Daten von A. Listen werden auf die Einheiten der Reichweite gefiltert, nicht nur Aktionen abgewiesen. Mit festgelegter Einheit zählt nur die festgelegte; sitzt du an einem Bereich oder in der Organisationsleitung, umfasst die Reichweite alle Staffeln und Spezialkommandos darunter.

Die Bankrolle verleiht Bankrechte. Eine Leitungsposition in einer Einheit hat ihre eigene Reichweite.

### Eigentümer-Ausnahme für persönliche Zeilen

Eine Sonderregel gilt für **persönliche Einträge**: Das eigene **Schiff**, der eigene **Lagereintrag** und der eigene **Raffinerieauftrag** sind für ihren **Eigentümer immer** sicht- und bearbeitbar — **unabhängig vom Org-Stempel** der Zeile, auch nach einem Wechsel der Org-Einheit oder ganz ohne aktive Mitgliedschaft. Für **Nicht-Eigentümer** greift dagegen weiterhin der strikte Owner-Scope (man sieht/bearbeitet nur, was der eigenen Org-Einheit zugeordnet ist).

### Zwei verschiedene Achsen: Führungsrang und numerischer Rang

Nicht verwechseln: Es gibt **zwei** voneinander unabhängige „Rang"-Achsen.

- Der **Führungsrang** (z. B. Staffelleiter, Kommandoleiter, Bereichsleiter, SK-Leiter) regelt **Zuständigkeit und Ernennungsrechte** — siehe unten „Führungsränge & delegierte Ernennung".
- Der **numerische Rang 1–20** ist reine **Anzeige-Ordnung** (Sortierung in Listen) — siehe unten „Ränge (Ranks)".

Die beiden hängen **nicht** voneinander ab: Ein hoher numerischer Rang macht niemanden zur Führungskraft, und ein Führungsrang verändert die numerische Rang-Nummer nicht.

### Führungsränge & delegierte Ernennung (Seite „Leitung")

Die Führung ist in **abgestufte Ränge** gegliedert, die **niemand sich selbst** verleihen kann — jeder Rang wird von einer **höheren** Ebene ernannt, entlang einer festen Leiter. Vergeben werden sie auf der Seite **[Leitung](Leitung)**, die jedem nur die Einheiten zeigt, die er selbst verwalten darf:

- Die **Organisationsleitung (OL)** ernennt die **Bereichsleiter**.
- **Bereichsleiter** ernennen die **Staffelleiter**, **SK-Leiter** sowie die **Bereichskoordinatoren** und **-operatoren** ihres eigenen Bereichs.
- **Staffelleiter** verwalten innerhalb ihrer Staffel die **Kommandoleiter**, deren **Stellvertreter** und die **Ensigns** sowie bis zu **vier Kommandogruppen** (anlegen, umbenennen, löschen).
Diese Führungsränge sind **keine** eigene Keycloak-Rolle: **Bereichsleitung** und **OL** haben **offiziersgleiche** Reichweite über ihre untergeordneten Einheiten (siehe oben). Jede Vergabe, Änderung und Entziehung steht im Audit-Log. Mehr: [Organisation](Organisation).

## Der Profit-Bereich steuert den Auftrags-Workflow

Zum Profit-Bereich gehören der Bereich selbst sowie seine aktiven Staffeln und SKs. Entscheidend ist deine tatsächliche Mitgliedschaft oder eine Leitungsposition darüber. Was du für einen [Warenauftrag](Warenauftraege) sehen und ändern darfst, steht in den [Auftragsrechten](#aufträge).

## Wartezustand für neue Accounts

Wie du beim ersten Zugang die Rolle KRT-Mitglied erhältst, steht unter [Erste Schritte zur Freigabe](Erste-Schritte#seite-freigabe-ausstehend).

## Matrix: Wer sieht/macht was?

In der Matrix steht **„Leitung"** für eine Leitungsposition mit Reichweite in der betroffenen Einheit; Logistiker und Einsatz-Manager gelten je Einheit wie oben.

| Funktion | Mitglied | Logistiker | Einsatz-Mgr | Leitung |
|---|:-:|:-:|:-:|:-:|
| Organisationsweite (nicht-interne) Einsätze ansehen / beitreten | x | x | x | x |
| Finanz-Eintrag eines Einsatzes anlegen | x³ | x³ | x⁴ | x⁴ |
| Eigenen Einsatz anlegen & verwalten | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | | x | x |
| Operationen ansehen | x | x | x | x |
| Operation anlegen/bearbeiten, Auszahlung als „bezahlt" markieren | | | x | x |
| Auszahlung „bezahlt" wieder zurücknehmen | | | | x |
| Raffinerieauftrag ansehen | x | x | x | x |
| Eigene Raffinerieaufträge anlegen/abschließen (inkl. Screenshot-Import) | x | x | x | x |
| Raffinerieaufträge der Org-Einheit / für andere verwalten | | x | | x |
| Hangar ansehen | x | x | x | x |
| Besitzer im Hangar-Tab „Org-Einheit" aufklappen | | | | x |
| Persönl. Inventar & Baupläne (eigene) | x | x | x | x |
| Blueprint-Verfügbarkeit der Org-Einheit ansehen | | | | x¹ |
| SK-Mitglieder verwalten | | | | x² |
| Aktive Org-Einheit umschalten (bei mehreren Mitgliedschaften) | x | x | x | x |
| Eigene [verbundene Anwendungen](Verbundene-Anwendungen) ansehen, trennen und ihre Änderungen zurücknehmen ⁵ | x | x | x | x |
| Große Änderung einer eigenen Anwendung bestätigen oder verwerfen (Seite „Große Änderung bestätigen") ⁵ | x | x | x | x |

¹ Die Übersicht umfasst die beaufsichtigten Einheiten. Ein SK-Leiter sieht sein SK. Die globale Freigabe eines Mitglieds macht seine Baupläne auch dort sichtbar. [Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit)
² **SK-Mitgliederverwaltung** steht dem **Lead dieses SK** zu — *nicht* einer Leitungsposition in einer anderen Einheit. (Offiziere stehen hier nur stellvertretend für „Lead"; der Lead pflegt die Mitglieder auf [Leitung](Leitung) im Tab „Mitglieder“ seines SK.)

³ Nur ein Eintrag auf den **eigenen** Namen, und nur solange man am Einsatz angemeldet ist.

⁴ Für **jeden** Beteiligten, aber nur an Einsätzen der eigenen Org-Einheit (bzw. als Besitzer oder Co-Manager des Einsatzes). Einen fremden Einsatz nur *sehen* zu dürfen, genügt zum Buchen nicht — Buchen ist eine Verwaltungshandlung am Einsatz, kein Leserecht.

⁵ Nur im Browser mit deiner eigenen Anmeldung (**Persönlich → Verbundene Anwendungen**) — nicht über die verbundene Anwendung selbst.

> **Bereichsleitung/OL** sind in der Matrix nicht als eigene Spalten geführt: sie verhalten sich wie **Offiziere** ihrer untergeordneten Einheiten (Bereich bzw. alles). Beispiel: ein Bereichsleiter verwaltet die Einsätze/das Lager/die Aufträge aller Staffeln seines Bereichs.

### Aufträge

Schreibberechtigt sind Logistiker oder Leitung der jeweiligen Einheit. Bereichs- und Organisationsleitung zählen in den Einheiten ihrer Reichweite. Bei der auftraggebenden Einheit gilt das auch außerhalb von Profit.

| Aktion | Wer |
|---|---|
| [Auftrag anlegen](Warenauftraege#auftrag-anlegen) | Schreibberechtigte der auftraggebenden oder der bearbeitenden Seite |
| [Liste, Detail und Materialbedarf ansehen](Warenauftraege#wer-aufträge-sieht-und-bearbeitet) | Profit-Mitglieder sehen alle Aufträge. Andere sehen Aufträge, an denen ihre Einheiten beteiligt sind oder waren, und solche, an denen sie als Bearbeiter, Geldhalter oder Zahlungsempfänger beteiligt sind. |
| [Status, Priorität, Bearbeiten, Herstellung, Übergaben](Warenauftraege#auftrag-bearbeiten--detail) | Schreibberechtigte der bearbeitenden Einheit |
| [Bearbeiter eintragen und entfernen, fremde Notizen ändern](Warenauftraege#bearbeiter-mit-notiz) | Schreibberechtigte der bearbeitenden Einheit |
| [Sich selbst austragen, eigene Bearbeiter-Notiz pflegen](Warenauftraege#ich-bearbeite-und-bearbeiter-von-außerhalb-der-einheit) | jeder eingetragene Bearbeiter |
| [Zeilen, Mindestqualität, Kommentar, aUEC-Ziel und Zahlungsempfänger als Auftraggeber ändern](Warenauftraege#eigene-aufträge-des-auftraggebers) | Schreibberechtigte der auftraggebenden Einheit |
| [Auftrag abbrechen und wieder öffnen](Warenauftraege#eigene-aufträge-des-auftraggebers) | Schreibberechtigte beider Seiten |
| [Verantwortung umschreiben](Warenauftraege#verantwortung-umschreiben) | Schreibberechtigte der bearbeitenden Einheit |
| [Staffel beteiligen, Material eintragen, Geld zusagen](Warenauftraege#staffelunterstützung) | Schreibberechtigte der Staffel (für sich) und der bearbeitenden Einheit |
| [Blaupausen-Abdeckung eines Item-Auftrags ansehen](Warenauftraege#reiter-hersteller-blaupausen-abdeckung-nur-item-auftrag) | Mitglieder der bearbeitenden Einheit und die Leitung darüber |
| [Eigenes Geld bereitstellen](Warenauftraege#geld-bereitstellen) | alle, die den Auftrag sehen |
| [Geld für andere erfassen, Geldhalter verknüpfen oder zusammenführen, Bankmittel verwenden](Warenauftraege#geld-bereitstellen) | Schreibberechtigte der bearbeitenden Einheit |
| [Geld bewegen](Warenauftraege#geld-bewegen) | Schreibberechtigte beider Seiten; Geldhalter und Empfänger für ihr eigenes Geld |
| [Geldvorgang korrigieren](Warenauftraege#korrekturen-und-bankprobleme) | Schreibberechtigte der bearbeitenden Einheit; Geldhalter für ihre eigenen Vorgänge |
| [Bankanträge aus Aufträgen bestätigen](Kartellbank#anträge-aus-auec-aufträgen) | Bankpersonal |

Nach einer Teillieferung kann die auftraggebende Einheit Mengen bis auf die bereits hergestellte oder gelieferte Menge senken. Für Geldvorgänge über die Kartellbank gelten zusätzlich deren Kontorechte und Freigaben. [Auftrag bearbeiten](Warenauftraege#eigene-aufträge-des-auftraggebers)

### Lager

| Aktion | Mitglied | Logistiker | Offizier |
|---|:-:|:-:|:-:|
| [Lager ansehen](Lager#zwei-reiter-und-eine-umschaltung) | x | x | x |
| [Eigene / persönliche Einträge ein-, aus- & umbuchen (inkl. Persönlich ↔ Lager)](Lager#einträge-anlegen--ein---ausbuchen) | x | x | x |
| [Einheit eigener persönlicher Einträge ändern](Lager#einheit-eines-persönlichen-eintrags-ändern) | x | x | x |
| [Geteilten Eintrag in das Lager einer anderen Einheit des Inhabers verschieben](Lager#eintrag-in-ein-anderes-lager-verschieben) | | in beiden Einheiten | mit Reichweite in beiden Einheiten |
| [Einträge als „gestohlen" markieren oder die Markierung aufheben](Lager#markierung-gestohlen) | eigene | x | x |
| [Bestände der Org-Einheit verwalten](Lager#bearbeiten-je-eintrag) | | x | x |

Logistikerrechte gelten je Einheit, Leitungsrechte in den beaufsichtigten Einheiten. Ein fester aktiver Kontext begrenzt die Arbeit auf diese Einheit. Unter „Alle meine Einheiten“ gelten deine Rechte in jeder betroffenen Einheit. Für einen eigenen persönlichen Eintrag gilt die [Eigentümer-Ausnahme](#eigentümer-ausnahme-für-persönliche-zeilen).

### Bank-Berechtigungen (eigene Logik)

Im Arbeitsbereich des Bankpersonals geben [Kontorechte](Kartellbank#grants-konto-rechte) Bankmitarbeitern je Konto Lesezugriff und die ausdrücklich erlaubten Buchungsarten. Die Bankleitung hat Zugriff auf alle Konten.

| Funktion | Mitglied ohne Bankrolle | Bankmitarbeiter | Bankleitung |
|----------|:------:|:---------------:|:-----------:|
| [Bankbereich + Dashboard betreten, Konten **mit Grant** sehen](Kartellbank#im-bankbereich-menü) | ❌ | ✅ | ✅ |
| [**Alle** Konten, Halter, Grants sehen](Kartellbank#im-bankbereich-menü) | ❌ | ❌ | ✅ |
| [Einzahlen / Auszahlen / Transfer](Kartellbank#buchungen-und-hauptbuch) | ❌ | ✅ je Flag | ✅ |
| [**Sonderkonto** anlegen (mit Vollzugriff darauf) + Haltermenü/Halter-Umbuchung nutzen](Kartellbank#kontoarten) | ❌ | ✅ | ✅ |
| [Weitere Kontotypen anlegen, Konten umbenennen, schließen oder wiedereröffnen, Halterverzeichnis und Kontorechte verwalten](Kartellbank#konto-lebenszyklus) | ❌ | ❌ | ✅ |
| [Storno einer Buchung](Kartellbank#buchungen-und-hauptbuch) | ❌ | ❌ | ✅ |
| [Kontoauszug-PDF (gesehene Konten)](Kartellbank#pdf-auswertungen) | ❌ | ✅ | ✅ |
| [3-Monats-Report über alle Konten](Kartellbank#pdf-auswertungen) | ❌ | ❌ | ✅ |

Auch Mitglieder ohne Bankrolle können über „Bank meiner Einheit“ [Konten mit Leserecht ansehen](Kartellbank#wer-welches-konto-sieht) und [Anträge stellen](Kartellbank#anträge-stellen). Die Kartellbank erklärt die [Genehmigungslimits](Kartellbank#genehmigungslimits-und-anträge-an-unsere-konten) und die [Freigabestufen für das KRT-Konto](Kartellbank#krt-konto-freigabe-in-drei-stufen).

### Datenschutz

| Funktion | Mitglied | Offizier | Bankleitung |
|:---------|:--------:|:--------:|:-----------:|
| **Eigene** Daten exportieren (PDF/JSON) | x | x | x |
| **Eigene** Löschung beantragen / zurückziehen | x | x | x |

Beide Zeilen sind bewusst für **jedes** Mitglied offen — es sind deine Rechte. Sicher ist
das, weil diese Funktionen **keine Mitglieds-ID annehmen**: sie arbeiten immer mit dem angemeldeten
Konto, also gibt es keinen Parameter, mit dem man an fremde Daten käme.
Mehr: [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz).

## Bedarf & Spenden und Ankauf

[Bedarf & Spenden](Bedarf-und-Spenden) und [Ankauf](Ankauf) folgen **keiner Keycloak-Rolle**, sondern der Einheit und der Bestellung: Leitung und Logistiker einer Einheit pflegen deren Bedarfe, nehmen Spenden und Lieferungen an. **Handelsbeauftragte** werden von der Bereichs- oder Organisationsleitung im Basetool bestellt — mit optionalem Enddatum und persönlichem Monatslimit — und verlieren die Fähigkeit mit dem Widerruf oder dem Ablauf sofort, ohne neue Anmeldung. Ein ehemaliger Handelsbeauftragter behält Lesezugriff auf seine laufenden Geschäfte und rechnet sie ab. Partner-Notizen sehen nur Handelsbeauftragte und die Leitung, nie die Bank oder die annehmende Einheit.

## Default-Rolle

Deine Anwendungsrollen gelten ab der nächsten Anfrage im Basetool. Die Weboberfläche aktualisiert sie beim nächsten Seitenaufruf oder einer Anfrage nach Ablauf des einminütigen Aktualisierungsintervalls. Das gilt auch beim Entzug einer Rolle. Für die Rolle bei der ersten Freigabe siehe [Erste Schritte zur Freigabe](Erste-Schritte#seite-freigabe-ausstehend).

## Ränge (Ranks)

Jedes Mitglied hat einen Rang von **1 bis 20**. Die Administration vergibt ihn frei – unabhängig davon, ob jemand eine Leitungsposition hat. Dieser **numerische Rang** ist eine reine Anzeige-Ordnung: er beeinflusst die Sortierung in Listen. Er ist **unabhängig** vom Führungsrang (Staffelleiter, Bereichsleiter, SK-Leiter …) — siehe oben „Zwei verschiedene Achsen: Führungsrang und numerischer Rang".

---

Verwandt: [Organisation](Organisation) · [Kartellbank](Kartellbank) · [Discord-Anmeldung](Discord-Anmeldung)
