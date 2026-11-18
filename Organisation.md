# Organisation: Leitung, Bereiche, Staffeln & Spezialkommandos

Daten im Basetool gehören immer einer **Org-Einheit**. Über den Org-Einheiten liegt zusätzlich eine feste dreistufige Hierarchie. Diese Seite erklärt beides: die zwei Arten von Org-Einheiten und die Leitungsebenen darüber.

## Das Modell auf einen Blick

```
Organisationsleitung (OL)
  └── Bereich (z. B. Profit, Sub-Radar, Raumüberlegenheit)
        ├── Staffel
        └── Spezialkommando (SK)
```

- **Staffel** — die klassische Einheit, der die meisten Mitglieder angehören (z. B. IRIDIUM).
- **Spezialkommando (SK)** — eine staffelübergreifende Arbeitsgruppe, die Aufgaben bündelt, an denen mehrere Staffeln mitarbeiten.
- **Bereich** — fasst mehrere Staffeln und SKs zusammen (z. B. Profit). Hat eine eigene **Bereichsleitung**.
- **Organisationsleitung (OL)** — die oberste Ebene über allen Bereichen.

Die Hierarchie ist genau drei Stufen tief: OL → Bereich → (Staffel | SK). Solange noch keine Bereiche/OL gepflegt sind, verhält sich das System wie eine flache Welt aus Staffeln und SKs.

## Aktive Org-Einheit & Mitgliedschaften

Du kannst in **mehreren** Org-Einheiten gleichzeitig sein. Was gerade gilt, steht im **Anwendungstitel** — als Zusatz im Markentext der Kopfzeile und im Browser-Tab: das Kürzel der gewählten Einheit, **„Alle meine Org-Einheiten“**, wenn du die Daten all deiner Einheiten siehst, sonst nur „Profit Basetool“.

Hast du mehr als eine Mitgliedschaft (oder als Bereichsleitung bzw. Organisationsleitung Einheiten unter dir), erscheint im Menü das Auswahlfeld **„Aktive Org-Einheit“**:

- Wähle eine Org-Einheit, um nur deren Daten zu sehen.
- Mit **„Alle meine Org-Einheiten“** (Standard) siehst du die Daten aller deiner Einheiten zusammen. Lager und Hangar zeigen dann einen Hinweis, dass sie die Daten all deiner Einheiten enthalten, die [Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit) einen Hinweis, dass sie die Blueprints der Mitglieder aller Einheiten zeigt, die du beaufsichtigst; in den Listen der Einsätze und Operationen steht an jeder Zeile die zuständige Einheit.

Deine Auswahl wird gespeichert: Nach der nächsten Anmeldung startest du wieder in der zuletzt gewählten Einheit. Sie gilt für alle Tabs deines Browsers — andere offene Tabs laden nach einem Wechsel neu; hast du dort gerade ungespeicherte Eingaben, wirst du vorher gefragt.

Die Auswahl wird gegen deine echten Mitgliedschaften geprüft: Du kannst nur die Einheiten wählen, die dir das Auswahlfeld anbietet. Endet eine Mitgliedschaft, siehst du wieder die Daten all deiner übrigen Einheiten.

**Was die Auswahl umfasst:**

- **Daten und Rechte folgen der Auswahl.** Mit einer gewählten Einheit siehst du nur deren Daten, und auch deine Rollen – Logistiker, Einsatzleiter, Staffel-, SK- oder Bereichsleitung, Kontoverantwortung in der Bank meiner Einheit – wirken nur dort. Legst du einen Einsatz oder eine Operation an, ohne selbst eine Einheit zu wählen, gehört sie der gewählten Einheit; ist keine gewählt, deiner einzigen Einheit — gehörst du mehreren an, wählst du sie selbst.
- **Bereich oder Organisationsleitung gewählt:** Du siehst und bearbeitest genau diese Einheit, nicht die Einheiten darunter. Für eine Staffel oder ein SK darunter wählst du diese selbst oder „Alle meine Org-Einheiten“.
- **Persönliche Einträge** – ein neues Schiff, ein Lagereintrag, ein Raffinerieauftrag – landen ohne eigene Auswahl nur dann in der gewählten Einheit, wenn du dort direkt Mitglied bist, sonst in deiner einzigen Einheit; gehörst du mehreren an, wählst du sie selbst. Eine deaktivierte Einheit zählt dabei nicht.
- **Unabhängig von der Auswahl** bleiben deine persönlichen Seiten (Mein Lager, Meine Schiffe, deine eigenen Raffinerieaufträge), deine Benachrichtigungen, die Mitgliedersuche (sie findet immer alle Mitglieder der Organisation), das KRT-Konto, die Sonderkonten, die Kartellbank und verbundene Anwendungen. Auch die Reiter „Eingehende Spenden“ und „Statistik“ in [Bedarf & Spenden](Bedarf-und-Spenden) sowie „Bericht“ im [Ankauf](Ankauf) bleiben dir erhalten; was sie dir als Leiter oder Logistiker zeigen, folgt aber der Auswahl.

Ohne die Rolle „KRT Member“ geben deine Mitgliedschaften keine Rechte – auch keine Logistiker- oder Einsatzleiter-Häkchen –, und die Einheitenauswahl bleibt leer.

Wird eine Einheit deaktiviert, ruht deine Mitgliedschaft dort: Du siehst ihre Daten nicht mehr, deine Rollen und Häkchen in ihr wirken nicht, und du bekommst keine Benachrichtigungen mehr als ihr Mitglied. Deine eigenen Einträge siehst du weiter. Wird die Einheit wieder aktiviert, gilt alles wie vorher.

## Staffel vs. Spezialkommando

| Aspekt | Staffel | Spezialkommando (SK) |
|---|---|---|
| **Sichtbarkeit der Daten** | privat für die Staffel — außer [Warenaufträgen](Warenauftraege), die alle Profit-Mitglieder sehen | hängt vom Kontext ab — [Warenaufträge](Warenauftraege) sehen alle Profit-Mitglieder |
| **Lead** | — | ein **SK-Lead** je SK ist dort automatisch Logistiker **und** Einsatz-Manager (flach + kontextuell) |
| **Mitglieder verwalten** | — | der SK-Lead des eigenen SK (Seite „Leitung“, Tab „Mitglieder“ des SK) |
| **Aufträge bearbeiten** | als Staffel des Profit-Bereichs | als SK des Profit-Bereichs |
| **Aufträge anderer unterstützen** | als aktive Staffel des Profit-Bereichs | nein |

**Profit-Bereich:** Am Auftrags-Workflow nimmt der **Profit-Bereich** teil — der Bereich selbst und seine aktiven Staffeln und SKs. Maßgeblich ist die tatsächliche Mitgliedschaft: Profit-Mitglieder sehen alle Aufträge; ändern darf, wer in der bearbeitenden Einheit Logistiker ist oder eine Leitungsposition hat. Jede aktive Org-Einheit kann Auftraggeber sein; deren Logistiker und Leitung legen Aufträge an und ändern ihre eigenen (siehe [Warenaufträge](Warenauftraege#wer-aufträge-sieht-und-bearbeitet)).

### Der SK-Lead

Der Rang **SK-Lead** (SK-Leiter, nur auf SK-Mitgliedschaften möglich) macht den Nutzer innerhalb *dieses einen SK* automatisch zu **Logistiker und Einsatz-Manager** — analog dazu, dass ein Officer beide Rollen seiner eigenen Staffel innehat. Zusätzlich **verwaltet ein Lead die Mitglieder seines SK** selbst: hinzufügen, entfernen und die Logistiker-/Einsatz-Manager-Rollen setzen. Das geht auf der Mitgliederseite des SK, die du über die Seite **[Leitung](Leitung)** → Abschnitt *Spezialkommandos* → **„Mitglieder verwalten“** erreichst. Den **SK-Lead-Rang selbst** vergibt die Bereichsleitung auf der Seite **Leitung** — ein Lead kann sich nicht selbst eskalieren. Kein Carry-over auf andere SKs.

## Spezialkommandos & Warenaufträge

Bei den [Warenaufträgen](Warenauftraege) zählt der **Profit-Bereich**:

- **Bearbeitende Einheit** eines Auftrags kann der Profit-Bereich selbst oder eine seiner aktiven Staffeln bzw. SKs sein. **Alle Profit-Mitglieder sehen alle Aufträge**, egal, wer sie bearbeitet.
- Jede aktive Staffel des Bereichs kann einen Auftrag einer anderen Einheit **unterstützen** — über „Staffel hinzufügen", eine Material-Eintragung oder eine Geldzusage ([Staffelunterstützung](Warenauftraege#staffelunterstützung)). SKs und der Bereich bearbeiten Aufträge, unterstützen aber keine.

## Bereichsleitung & Organisationsleitung

Über Staffeln und SKs stehen zwei Leitungsebenen, deren Zuständigkeit **nach unten kaskadiert** (analog zu Officer > Logistiker/Einsatz-Manager):

- Die **Bereichsleitung** (Ränge **Bereichsleiter** / **Bereichskoordinator** / **Bereichsoperator**) hat **offiziersgleiche** Zuständigkeit über **alle Staffeln und SKs ihres Bereichs** sowie über die eigenen Bereichsdaten.
- Die **Organisationsleitung (OL)** (Rang **OL-Mitglied**) hat dieselbe Zuständigkeit über **alles**.

Wichtige Eigenschaften:

- **Strikte Trennung.** Eine Bereichsleitung sieht und bearbeitet **nur** den eigenen Bereich. Nur die OL ist bereichsübergreifend — keine Peer-Bereichs-Sicht.
- **Eigene Daten + im Auftrag anlegen.** Bereich und OL besitzen eigene Aggregate (Lager, Einsätze, Operationen, Aufträge, Raffinerieaufträge) und können für untergeordnete Einheiten anlegen — z. B. einen Auftrag für eine Staffel ihres Bereichs. Maßgeblich ist das Bearbeitungsrecht an der Zieleinheit.
- **Auswahlfelder.** In Auswahlfeldern können Bereichsleitung/OL eine Einheit wählen, aber nur **untergeordnete** Einheiten (Bereichsleitung: Staffeln/SKs ihres Bereichs; OL: alles).
- **Bank-Zugang.** Die **Ansicht** kaskadiert (eigenes Ebenen-Konto **und** untergeordnete Konten); Ein-/Auszahlungs**anträge** gehen aber **nur auf dem eigenen Ebenen-Konto** (Bereich → Bereichskonto, OL → KRT-/Kartell-Konto). Untergeordnete Konten sind nur einsehbar. Siehe [Kartellbank](Kartellbank).
- **SK-Lead bleibt SK-only.** Ein SK-Leiter sitzt zwar organisatorisch in der Bereichsleitung des Bereichs seines SK, aber das **erweitert seine Rechte nicht** auf den Bereich — er bleibt auf sein SK beschränkt.

### Mitgliedschaftsregeln

- Ein Mitglied darf in **bis zu zwei Staffeln** sein (auch aus verschiedenen Bereichen) und in **beliebig vielen SKs**. Die Rollen **Logistiker** und **Einsatz-Manager** werden dabei **je Staffel** vergeben — ein Mitglied kann also in der einen Staffel Logistiker sein und in der anderen nicht.
- **SK-Leiter, Bereichsleitung und OL** gehören **keiner** Staffel an.
- Ein **SK-Leiter** sitzt **immer** in der Bereichsleitung des Bereichs, zu dem sein SK gehört (organisatorisch, ohne erweiterte Reichweite).
- **OL-Mitglieder** dürfen einem Bereich angehören.
- Ein Nutzer kann in **mehr als einem** Bereich Leitungsfunktion haben (die Reichweiten vereinigen sich).

Wenn du als `KRT Member` deine erste aktive Mitgliedschaft erhältst, übernimmt diese Einheit
deine gemeinsamen Lagereinträge ohne Einheit. Mitgliedschaften in deaktivierten Einheiten
verhindern die Übernahme nicht.

### Wer ernennt die Leitung?

Führungsränge werden auf der Seite **[Leitung](Leitung)** (Menü *Staffel* → *Meine Einheit* → Reiter *Leitung*) vergeben, entlang einer festen, nach unten delegierten Kette — niemand kann sich selbst befördern:

- Die **Organisationsleitung** ernennt die **Bereichsleiter**.
- Ein **Bereichsleiter** ernennt die **Staffel-** und **SK-Leiter** sowie die **Bereichskoordinatoren** und **-operatoren** seines Bereichs.
- Ein **Staffelleiter** ernennt die **Kommandoleiter**, **Stellvertreter** und **Ensigns** seiner Staffel und verwaltet deren **Kommandogruppen** (höchstens vier je Staffel).

Die Seite zeigt jeweils nur die Einheiten, die man selbst verwalten darf. Wie die Leitung-Seite im Detail aussieht und bedient wird, steht auf der eigenen Seite [Leitung](Leitung).

#### Was bedeuten die Staffel-Ränge?

Innerhalb einer Staffel haben die Ränge unterhalb des Staffelleiters folgende Bedeutung:

- **Kommandoleiter** — führt eine **Kommandogruppe** oder untersteht ohne Gruppe allgemein der Staffelleitung (je Staffel bis zu vier Kommandoleiter und vier Kommandogruppen).
- **Stellvertretender Kommandoleiter** — die Vertretung eines Kommandoleiters in seiner Kommandogruppe, oder ohne Gruppe allgemein der Staffelleitung zugeordnet (bis zu vier je Staffel).
- **Ensign** — einfaches Kommando- bzw. Staffelmitglied unterhalb der Kommandoleitung; entweder einer Kommandogruppe zugeordnet oder allgemein der Staffelleitung.

## Wer darf was?

| Funktion | Member | SK-Lead | Bereichsleitung | OL | Officer |
|---|:---:|:---:|:---:|:---:|:---:|
| Staffel-/aktive-OrgUnit-Liste lesen | ✅ | ✅ | ✅ | ✅ | ✅ |
| SK-Liste lesen | ✅ | ✅ | ✅ | ✅ | ✅ |
| Aktive Org-Einheit umschalten | ✅¹ | ✅¹ | ✅¹ | ✅¹ | ✅¹ |
| Eigene Bereichs-/OL-Daten + im Auftrag für untergeordnete Einheiten anlegen | ❌ | ❌ | ✅ (eigener Bereich) | ✅ (alles) | ❌ |
| SK-Mitglieder verwalten (hinzufügen/entfernen/Flags) | ❌ | ✅² (eigenes SK) | ❌ | ❌ | ❌ |
| SK-Leiter ernennen (Seite „Leitung“) | ❌ | ❌ | ✅ (eigener Bereich) | ❌ | ❌ |

¹ Zwischen den eigenen Einheiten und, als Bereichs- oder Organisationsleitung, den Einheiten darunter.
² Direkt auf der Seite „Leitung“ im Tab „Mitglieder“ des SK. Den SK-Leiter-Schalter zeigt sie dem SK-Lead nicht — den Lead-Rang setzt die Bereichsleitung. Seine eigene Zeile und die anderer SK-Leiter kann der SK-Lead weder ändern noch entfernen.

Die ausführliche, gegen den Code geprüfte Rechte-Matrix steht in [Rollen & Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). **Bei Abweichungen zählt immer der Code.**

## Daten ohne Org-Einheit

- Mitglieder **ganz ohne** Staffel/SK behalten rein **persönliche** Aggregate: ihr eigenes Schiff, Inventar oder ihr Raffinerieauftrag bleibt für sie selbst sichtbar und bearbeitbar — unabhängig vom Org-Stempel.
- Wer **keiner** Org-Einheit angehört, legt Einsätze **ohne verantwortliche Einheit** an; ein solcher Einsatz ist immer organisationsweit, also für jedes Mitglied sichtbar. Wer nur einem Bereich oder der Organisationsleitung angehört, legt sie für diese Einheit an. Eine Operation ohne Org-Einheit ist für alle Mitglieder sichtbar.

## Wo wird das verwaltet?

| Aufgabe | Ort | Wer |
|---|---|---|
| SK-Mitglieder verwalten | Seite „Leitung“, Tab „Mitglieder“ des SK | SK-Lead (eigenes SK) |
| Führungsränge vergeben (Bereichs-/Staffel-/SK-/Kommando-Leitung) | Seite „Leitung“ (Reiter neben der Bank meiner Einheit) | OL / Bereichsleiter / Staffelleiter (je Delegationsstufe) |

---

Verwandte Seiten: [Leitung](Leitung) · [Rollen & Berechtigungen](Rollen-und-Berechtigungen) · [Warenaufträge](Warenauftraege) · [Kartellbank](Kartellbank)
