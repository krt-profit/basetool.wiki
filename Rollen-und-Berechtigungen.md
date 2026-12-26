# Rollen & Berechtigungen

Das Basetool trennt Zugriffe sehr genau. Dieses Dokument erklärt das **Rollen- und Rechtekonzept** vollständig: die globalen Rollen, die kontextuellen Zusatz-Flags, die Bank-Rollen, die kaskadierende Bereichs-/Organisationsleitung und die Sonderfälle (SK-Lead, Discord-Wartezustand). Die in der Codebase verifizierte Vollmatrix mit allen Endpunkten liegt im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). **Bei Abweichungen zählt immer der Code.**

## Zwei Durchsetzungsebenen

Jeder Zugriff wird auf **zwei** unabhängigen Ebenen geprüft und ist nur erlaubt, wenn er **beide** passiert:

1. **Seiten-Ebene** — legt pro Seite fest, ob sie ohne Anmeldung, angemeldet oder nur mit einer Rolle erreichbar ist. Ohne Anmeldung erreichbar sind nur die Einstiegsseite, die Rechtsseiten und ein paar technische Adressen.
2. **Aktions-Ebene** — verfeinert pro Aktion, oft zusätzlich **bezogen auf deine Org-Einheit** (du darfst z. B. nur Daten *deiner* Staffel bearbeiten).

Die beiden Ebenen können sich nur **verschärfen, nie aufweichen**. Eine UI-Schaltfläche, die du nicht sehen darfst, ist nur die halbe Miete — das Backend erzwingt die Berechtigung in jedem Fall.

## Die Rollen

| Rolle (deutsch) | Technisch (Keycloak) | Wer | Typische Aufgaben |
|---|---|---|---|
| **Admin** | `ADMIN` | Administration | Ihre Funktionen sind nicht Teil dieses Wikis; bei Fragen wende dich an die Administration. |
| **Offizier** (Offiziersreichweite) | keine Keycloak-Rolle | Führungsebene einer Einheit | Verwaltung **in den Einheiten ihrer Reichweite**: Einsätze leiten, Operationen/Auszahlungen; Seite **Leitung**. Ergibt sich aus der Leitungsposition (siehe unten). Schließt Logistiker + Einsatz-Manager in dieser Reichweite ein. |
| **Logistiker** | `LOGISTICIAN` (Flag) | Logistik-Crew | Lager, Raffinerie, Warenaufträge. **Immer je Einheit** vergeben, nicht global. |
| **Einsatz-Manager** | `MISSION_MANAGER` (Flag) | Einsatz-Planung | Einsätze und Operationen verwalten, Auszahlungen freigeben. **Immer je Einheit** vergeben. |
| **KRT-Mitglied** | `KRT_MEMBER` | Aktives Mitglied | Einsätze anlegen/beitreten, Hangar pflegen, Lager ansehen, Warenaufträge erstellen. |
| **Bankmitarbeiter** | `BANK_EMPLOYEE` | Bank-Crew | Bankkonten mit Berechtigung sehen, ein-/auszahlen/überweisen je Konto-Flag. Siehe [Kartellbank](Kartellbank). |
| **Bankleitung** | `BANK_MANAGEMENT` | Bank-Führung | Alle Konten, Kontoverwaltung, Berechtigungen, Storno. |
| **Katalogpflege** | `CATALOGUE_CURATOR` | Katalog-Crew | Pflegt den Spielkatalog im Verwaltungsbereich, ohne Admin zu sein. Ihre Funktionen sind nicht Teil dieses Wikis; bei Fragen wende dich an die Administration. |

Dazu kommen **drei organisatorische Sonderfälle**, die keine eigene Keycloak-Rolle sind, sondern an Mitgliedschaften hängen: der **SK-Lead**, die **Bereichsleitung** und die **Organisationsleitung (OL)** — siehe unten.

> **Jedes Konto ist mindestens Mitglied.** Eine Gast-Rolle gibt es nicht (mehr, seit dem 06.09.2026). Ein angemeldeter Account, dem keine Rolle zugeordnet werden kann, wird abgewiesen und sieht einen eigenen Hinweis — „Keine Rolle vergeben" — bis die Administration eine Rolle vergibt.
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

Heißt: Die Bankleitung erfüllt jeden Bankmitarbeiter-Check; die Rolle musst du nicht doppelt zuweisen. Die Keycloak-Rolle `OFFICER` gibt es nicht mehr: Wer eine Leitungsposition hat, bringt die Rechte eines Logistikers und Einsatz-Managers **in den Einheiten seiner Reichweite** mit (siehe unten), ohne dass dafür eine Rolle zugewiesen wird.

## Logistiker & Einsatz-Manager: je Einheit

Logistiker und Einsatz-Manager sind **keine** Keycloak-Rollen, sondern **Flags pro Mitgliedschaft** (auf der Zeile, die dich mit einer Staffel oder einem SK verknüpft). Sie gelten **immer nur für die Einheit, in der du sie hast** — und zwar für Lesen, Listen und Aktionen gleichermaßen:

- Ein Flag in Einheit A gibt dir Rechte für A, **nie** für B, egal ob du A festgelegt hast oder nicht. Hast du Flags in A und C, gelten genau A und C: ohne festgelegte Einheit („Alle meine Einheiten") die Vereinigung von A und C, mit festgelegter Einheit nur die festgelegte, und auch nur, wenn sie eine von beiden ist.
- Das gilt gleich für Flags, die du selbst trägst, und für solche, die du über eine Leitungsposition mitbringst.
- **Kaskade:** Ein Recht, das du in einem **Bereich** hast, gilt für den Bereich und die Staffeln und Spezialkommandos darunter; ein Recht in der **Organisationsleitung** gilt für jede Einheit. Das gilt nicht nur beim Öffnen eines Eintrags, sondern auch in den **Listen** (Lager, Raffinerie, Einsätze, Operationen). Festgelegt: Die festgelegte Einheit muss in dieser Reichweite liegen.
- Das betrifft alle Flächen mit Logistiker- oder Einsatz-Manager-Rechten: Lager, Mindestbestände, Aufträge und Eintragungen, Raffinerie, Bedarf & Spenden, Ankauf, Materialbörse, Einsätze und Operationen.
- **Einsätze ohne eigene Einheit** (Leitungs-Einsätze) verwalten als Einsatz-Manager nur Inhaber eines Einsatz-Manager-Rechts oder einer Leitungsposition in einer Organisationsleitungs- oder Bereichseinheit; Staffel-Einsatz-Manager nicht.
- Ein Mitglied kann **bis zu zwei Staffeln** angehören (plus beliebig vielen SKs), und **jede** dieser Mitgliedschaften trägt ihre **eigenen** Logistiker-/Einsatz-Manager-Flags. Du kannst also in der einen Staffel Logistiker sein und in der anderen nicht — die Flags gelten je Staffel getrennt.
- Die Flags vergibt die Administration je Staffel; in einem SK setzt sie auch dessen Lead (siehe unten und [Organisation](Organisation)). Im Menü erscheinen die zugehörigen Einträge und Reiter nur in den Einheiten, in denen du das Recht hast ([Navigation](Navigation)).

## SK-Lead (Sonderfall)

Ein Mitglied mit **Lead**-Flag auf einem Spezialkommando ist in *diesem* SK automatisch **sowohl Logistiker als auch Einsatz-Manager** — analog dazu, dass eine Leitungsposition beide Rechte in der eigenen Staffel mitbringt. Der Lead hat außerdem das Recht, die **Mitglieder seines SK zu verwalten** (hinzufügen/entfernen, die Flags Logistiker/Einsatz-Manager setzen) — auf der Mitgliederseite seines SK, die er über [Leitung](Leitung) → „Mitglieder verwalten“ erreicht. Den **SK-Leiter-Rang selbst** vergibt die Bereichsleitung des zugehörigen Bereichs auf der Seite [Leitung](Leitung) — kein Selbst-Ernennen —, und er wirkt **nicht** auf andere SKs. Details: [Organisation](Organisation).

## Bereichsleitung & Organisationsleitung (kaskadierend)

Über Staffeln und SKs liegen zwei weitere Ebenen: der **Bereich** (z. B. Profit, Sub-Radar) und die **Organisationsleitung (OL)** ganz oben. Ihre Zuständigkeit **kaskadiert** wie `OFFICER > Logistiker/Einsatz-Manager`:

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

Bankmitarbeiter sind mindestens **KRT-Mitglied**, aber **nicht** automatisch Offizier — die Bank-Tore hängen ausschließlich an den Bank-Rollen, nie an „Offizier".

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

Am [Warenauftrags](Warenauftraege)-Workflow nimmt der **Profit-Bereich** teil: der Bereich selbst und seine aktiven Staffeln und SKs, über die tatsächliche Mitgliedschaft oder eine Leitungsposition darüber. **Profit-Mitglieder sehen alle Aufträge.** Ändern darf, wer in der bearbeitenden Einheit Logistiker ist oder eine Leitungsposition hat; Logistiker und Leitung der auftraggebenden Einheit ändern ihre eigenen Aufträge in Grenzen (siehe [Eigene Aufträge des Auftraggebers](Warenauftraege#eigene-aufträge-des-auftraggebers)). Wer nicht zu Profit gehört, sieht die Aufträge seiner Einheiten, die, bei denen er Bearbeiter ist, und aUEC-Aufträge, an denen er als Geldhalter oder Zahlungsempfänger beteiligt ist. Reine Mitglieder legen keine Aufträge an. Geldvorgänge über die Kartellbank brauchen zusätzlich die Kontorechte und Freigaben der Bank. Details: [Warenaufträge → Wer darf was?](Warenauftraege#wer-darf-was).

## Wartezustand für neue Accounts

Eine **brandneue** Discord-Anmeldung (und jeder andere neue Account) landet zunächst im **Wartezustand „Freigabe ausstehend"** — **ganz ohne** Rollen und ohne Org-Einheit. Wer auf die Freigabe wartet, sieht genau das und nicht „Keine Rolle vergeben". Erst die Freigabe durch die Administration macht den Account aktiv; danach werden Rollen/Einheiten **manuell** vergeben. Details: [Discord-Anmeldung](Discord-Anmeldung).

## Matrix: Wer sieht/macht was?

In der Matrix steht **„Leitung"** für eine Leitungsposition mit Reichweite in der betroffenen Einheit; Logistiker und Einsatz-Manager gelten je Einheit wie oben.

| Funktion | Mitglied | Logistiker | Einsatz-Mgr | Leitung |
|---|:-:|:-:|:-:|:-:|
| Organisationsweite (nicht-interne) Einsätze ansehen / beitreten | x | x | x | x |
| Finanz-Eintrag eines Einsatzes anlegen | x⁷ | x⁷ | x⁸ | x⁸ |
| Eigenen Einsatz anlegen & verwalten | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | | x | x |
| Operationen ansehen | x | x | x | x |
| Operation anlegen/bearbeiten, Auszahlung als „bezahlt" markieren | | | x | x |
| Auszahlung „bezahlt" wieder zurücknehmen | | | | x |
| Warenauftrag anlegen¹ | | x | | x |
| Aufträge ansehen (Liste, Detail, Materialbedarf)² | x | x | x | x |
| Eigene gestellte Aufträge ändern, abbrechen, wieder öffnen⁶ | | x | | x |
| Warenauftrag bearbeiten (Status, Material/Items, Übergabe)¹ | | x | | x |
| Staffel beteiligen, Material eintragen, Geld zusagen¹ | | x | | x |
| Verantwortung umschreiben¹ | | x | | x |
| Raffinerieauftrag ansehen | x | x | x | x |
| Eigene Raffinerieaufträge anlegen/abschließen (inkl. Screenshot-Import) | x | x | x | x |
| Raffinerieaufträge der Org-Einheit / für andere verwalten | | x | | x |
| Hangar / Lager ansehen | x | x | x | x |
| [Sternenkarte](Sternenkarte) öffnen und messen (Bestand nur, soweit du ihn auch auf seiner eigenen Seite siehst; Schiffe anderer nie) | x | x | x | x |
| Lager bearbeiten / ein- & ausbuchen | x³ | x | x³ | x |
| Besitzer im Hangar-Tab „Org-Einheit" aufklappen | | | | x |
| Persönl. Inventar & Baupläne (eigene) | x | x | x | x |
| Eigenen [Ruf](Mein-Ruf) erfassen und dem ganzen Kartell [freigeben](Mein-Ruf#ruf-freigeben) | x | x | x | x |
| Blueprint-Verfügbarkeit der Org-Einheit ansehen | | x⁴ | | x |
| SK-Mitglieder verwalten | | | | x⁵ |
| Aktive Org-Einheit umschalten (bei mehreren Mitgliedschaften) | x | x | x | x |
| Eigene [verbundene Anwendungen](Verbundene-Anwendungen) ansehen, trennen und ihre Änderungen zurücknehmen ⁹ | x | x | x | x |
| Große Änderung einer eigenen Anwendung bestätigen oder verwerfen (Seite „Große Änderung bestätigen") ⁹ | x | x | x | x |

¹ Logistiker oder Leitung **der betroffenen Einheit**: beim Anlegen der auftraggebenden oder der bearbeitenden, sonst der bearbeitenden Einheit; beim Beteiligen, Eintragen und Zusagen auch der unterstützenden Staffel für sich selbst. Details: [Warenaufträge → Wer darf was?](Warenauftraege#wer-darf-was).
² Mitglieder des **Profit-Bereichs** sehen alle Aufträge; andere nur die Aufträge ihrer Einheiten, als Bearbeiter oder als Geldhalter bzw. Zahlungsempfänger eines aUEC-Auftrags.
³ Nur die **eigenen** bzw. der eigenen Org-Einheit zugeordneten Einträge (Owner-Scope). Der **Eigentümer** eines persönlichen Eintrags (Lagereintrag/Schiff/Raffinerieauftrag) darf ihn **immer** sehen/bearbeiten, unabhängig vom Org-Stempel.
⁴ **SK-Leads** sehen die Übersicht für ihr SK (über das Lead-Flag, nicht über das reine Logistiker-Flag).
⁵ **SK-Mitgliederverwaltung** steht dem **Lead dieses SK** zu — *nicht* einer Leitungsposition in einer anderen Einheit. (Offiziere stehen hier nur stellvertretend für „Lead"; der Lead pflegt die Mitglieder auf [Leitung](Leitung) im Tab „Mitglieder“ seines SK.)

⁶ **Auftraggeber-Recht:** Logistiker und Leitung der **auftraggebenden** Einheit — auch außerhalb von Profit — ändern Zeilen, Mindestqualität, Kommentar sowie Zielbetrag und Zahlungsempfänger eines aUEC-Auftrags, auch nach einer Teillieferung (nie unter das schon Hergestellte oder Gelieferte), und brechen den Auftrag ab oder öffnen ihn wieder. Nicht Status, Priorität oder Verantwortung.

⁷ Nur ein Eintrag auf den **eigenen** Namen, und nur solange man am Einsatz angemeldet ist.

⁸ Für **jeden** Beteiligten, aber nur an Einsätzen der eigenen Org-Einheit (bzw. als Besitzer oder Co-Manager des Einsatzes). Einen fremden Einsatz nur *sehen* zu dürfen, genügt zum Buchen nicht — Buchen ist eine Verwaltungshandlung am Einsatz, kein Leserecht.

⁹ Nur im Browser mit deiner eigenen Anmeldung (**Persönlich → Verbundene Anwendungen**) — nicht über die verbundene Anwendung selbst.

> **Bereichsleitung/OL** sind in der Matrix nicht als eigene Spalten geführt: sie verhalten sich wie **Offiziere** ihrer untergeordneten Einheiten (Bereich bzw. alles). Beispiel: ein Bereichsleiter verwaltet die Einsätze/das Lager/die Aufträge aller Staffeln seines Bereichs.

### Bank-Berechtigungen (eigene Logik)

Die [Kartellbank](Kartellbank) hängt **nicht** an Org-Einheiten, sondern an den Bank-Rollen plus **Berechtigungs-Zeilen pro (Mitarbeiter, Konto)**:

| Funktion | Mitglied | Bankmitarbeiter | Bankleitung |
|---|:-:|:-:|:-:|
| Bankbereich + Konten **mit Berechtigung** sehen | | x | x |
| **Alle** Konten / Halter / Berechtigungen sehen | | | x |
| Einzahlen / Auszahlen / Überweisen | | x (je Konto-Flag) | x |
| Konten anlegen/schließen, Berechtigungen vergeben, Storno | | | x |

Ohne Bankrolle sieht jedes Mitglied über die **Bank meiner Einheit** (Menü → *Staffel* → *Meine Einheit* → Reiter *Bank*) die Konten, die es sehen darf, schreibgeschützt mit Kontostand und Buchungshistorie (ohne Halter-Spalte), und kann **Anträge** stellen.

**Einzahlungen für alle, Auszahlungen/Transfers sichtbasiert:** In der Bank meiner Einheit kann **jede angemeldete Person für jedes aktive Konto** eine **Einzahlung** beantragen — auch für nicht sichtbare Konten sowie für Sonder- und Kartellbankkonten, und ohne Genehmigungslimit. **Auszahlungen und Transfers** dagegen darf nur stellen, wer das (Quell-)Konto **sehen** darf; das erstreckt sich auf jedes Mitglied, dem ein Konto per Freigabe sichtbar gemacht wurde, und schließt Sonderkonten und das Kartellbank-Konto als **Quelle** aus. Jeder Antrag wird ohnehin erst durch einen **Bankmitarbeiter** gebucht. Die/der **Kontoverantwortliche** wird über Anträge auf dem eigenen Konto benachrichtigt — beim Anlegen wie bei der Entscheidung. Das **KRT-/Kartell-Konto** hat dabei eine Sonderregel: Auszahlungen/Transfers werden je nach Betrag freigegeben — bis zur ersten Schwelle durch einen **Bankmitarbeiter**, darüber durch die **Bankleitung**, über der zweiten Schwelle durch die **Organisationsleitung**; die Schwellen pflegt allein die Bankleitung. Bucht ein Bankmitarbeiter direkt über seiner Stufe, wird die Buchung automatisch als Freigabeantrag angelegt statt abgewiesen. Die **Organisationsleitung** ist als Kontoverantwortliche des KRT-Kontos von dieser Staffel **ausgenommen** und braucht für eigene Anträge keine Freigabe. Allgemein gilt: **wer für ein Konto verantwortlich ist** (Staffelleiter, SK-Leiter, Bereichsleiter, OL beim KRT-Konto), **unterliegt auf diesem Konto keinem Genehmigungslimit** — gebucht wird der Antrag aber weiterhin durch einen Bankmitarbeiter. Wer welches Konto sehen darf und wie die Freigaben funktionieren, steht in der [Kartellbank](Kartellbank).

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

Wer sich neu anmeldet, landet im Wartezustand (siehe oben). Ein Konto ohne passende Rolle wird abgewiesen („Keine Rolle vergeben"), bis dir die Administration eine Rolle vergibt. Sobald du Rolle und Org-Einheit hast, kannst du loslegen. Änderungen an Rollen und Einheiten greifen ohne Ab- und Anmelden — je nach Art innerhalb weniger Minuten, spätestens nach rund fünf. Das gilt in beide Richtungen: **entzogene** Rollen und Rechte verschwinden ebenso von selbst wieder aus der Oberfläche. Wer nicht warten möchte, meldet sich einmal ab und wieder an: eine frische Anmeldung liest die Rechte immer neu, die Änderung greift dann sofort.

## Ränge (Ranks)

Jedes Mitglied hat einen Rang von **1 bis 20**. Die Administration vergibt ihn frei – unabhängig davon, ob jemand eine Leitungsposition hat. Dieser **numerische Rang** ist eine reine Anzeige-Ordnung: er beeinflusst die Sortierung in Listen. Er ist **unabhängig** vom Führungsrang (Staffelleiter, Bereichsleiter, SK-Leiter …) — siehe oben „Zwei verschiedene Achsen: Führungsrang und numerischer Rang".

---

Verwandt: [Organisation](Organisation) · [Kartellbank](Kartellbank) · [Discord-Anmeldung](Discord-Anmeldung)
