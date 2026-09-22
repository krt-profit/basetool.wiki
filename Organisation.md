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

Du kannst in **mehreren** Org-Einheiten gleichzeitig sein. Welche Einheit gerade aktiv ist, steht im **Anwendungstitel** — als Zusatz im Markentext der Kopfzeile und im Browser-Tab (das Kürzel der aktiven Einheit, sonst „Profit Basetool“).

Hast du mehr als eine Mitgliedschaft, erscheint in der Sidebar das Auswahlfeld **„Aktive Org-Einheit“**:

- Wähle eine Org-Einheit, um nur deren Daten zu sehen.
- Mit **„Alle meine Org-Einheiten“** (Standard) siehst du die Daten aller eigenen Mitgliedschaften zusammen.
- **Admins** sehen stattdessen **„Alle Org-Einheiten“** (übergreifende Sicht) und können sich gezielt auf eine Staffel/ein SK „pinnen“. Ein gepinnter Admin sieht dann dieselbe restriktive Sicht wie ein Mitglied dieser Einheit.

Die Auswahl bleibt für deine Sitzung gespeichert und wird gegen deine echten Mitgliedschaften geprüft. Ein Nicht-Admin kann nur zwischen seinen eigenen Mitgliedschaften umschalten.

## Staffel vs. Spezialkommando

| Aspekt | Staffel | Spezialkommando (SK) |
|---|---|---|
| **Sichtbarkeit der Daten** | privat für die Staffel (+ Admins) | hängt vom Kontext ab — die SK-**Warenauftrags**-Warteschlange ist für alle profit-berechtigten Staffeln sichtbar |
| **Lead** | — | ein **SK-Lead** je SK ist dort automatisch Logistiker **und** Einsatz-Manager (flach + kontextuell) |
| **Mitglieder verwalten** | nur Admin | Admin und der SK-Lead des eigenen SK (Seite „Leitung“ → „Mitglieder verwalten“) |
| **Beförderungssystem** | unterstützt (pro Staffel ab-/zuschaltbar) | **nie** — SKs sind dauerhaft ausgeschlossen |
| **Profit-fähig** | per Admin-Schalter | per Admin-Schalter |

**Profit-Fähigkeit:** Nur als profit-berechtigt markierte Einheiten sind Teil des Auftrags-Workflows — nur ihre Mitglieder dürfen die Auftragswarteschlange **sehen**, Aufträge **bearbeiten** und **Material-Claims** setzen. Wer ausschließlich in nicht-profit-berechtigten Einheiten ist, kann Aufträge anlegen und die von der eigenen Einheit gestellten Aufträge eingeschränkt einsehen und bearbeiten (siehe [Warenaufträge](Warenauftraege#eigene-aufträge-des-auftraggebers)). Bereiche und die OL sind nie profit-fähig: Sie können Auftraggeber sein, aber niemals bearbeitende Einheit.

### Der SK-Lead

Der Rang **SK-Lead** (SK-Leiter, nur auf SK-Mitgliedschaften möglich) macht den Nutzer innerhalb *dieses einen SK* automatisch zu **Logistiker und Einsatz-Manager** — analog dazu, dass ein Officer beide Rollen seiner eigenen Staffel innehat. Zusätzlich **verwaltet ein Lead die Mitglieder seines SK** selbst: hinzufügen, entfernen und die Logistiker-/Einsatz-Manager-Rollen setzen. Das geht auf der Mitgliederseite des SK, die du über die Seite **[Leitung](Leitung)** → Abschnitt *Spezialkommandos* → **„Mitglieder verwalten“** erreichst. Den **SK-Lead-Rang selbst** vergibt die Bereichsleitung (oder ein Admin) auf der Seite **Leitung** — ein Lead kann sich nicht selbst eskalieren. Kein Carry-over auf andere SKs.

## Spezialkommandos & Warenaufträge

Der wichtigste sichtbare Effekt eines SK zeigt sich bei den [Warenaufträgen](Warenauftraege):

- Ist ein **SK** die **bearbeitende Einheit** eines Auftrags, ist der Auftrag für **alle profit-berechtigten Staffeln sichtbar** und bildet eine gemeinsame Warteschlange. Jede Staffel kann sich per **Material-Claim** für Teilmengen melden.
- Ist eine **Staffel** die bearbeitende Einheit, bleibt der Auftrag **privat** (nur diese Staffel + Admins).

## Bereichsleitung & Organisationsleitung

Über Staffeln und SKs stehen zwei Leitungsebenen, deren Zuständigkeit **nach unten kaskadiert** (analog zu Admin > Officer > Logistiker/Einsatz-Manager):

- Die **Bereichsleitung** (Ränge **Bereichsleiter** / **Bereichskoordinator** / **Bereichsoperator**) hat **offiziersgleiche** Zuständigkeit über **alle Staffeln und SKs ihres Bereichs** sowie über die eigenen Bereichsdaten.
- Die **Organisationsleitung (OL)** (Rang **OL-Mitglied**) hat dieselbe Zuständigkeit über **alles**.

Wichtige Eigenschaften:

- **Keine Adminrechte.** Die Reichweite ist eine konkrete Vereinigung von Einheiten, nie der „Alles“-Admin-Modus. Ein OL- oder Bereichsleitungs-Mitglied ist **niemals** Admin — alle reinen Admin-Funktionen (Admin-Bereich, SK-Lifecycle, System-Settings, Stammdaten, Bank-Admin/Audit) bleiben verschlossen.
- **Strikte Trennung.** Eine Bereichsleitung sieht und bearbeitet **nur** den eigenen Bereich. Nur die OL ist bereichsübergreifend — keine Peer-Bereichs-Sicht.
- **Eigene Daten + im Auftrag anlegen.** Bereich und OL besitzen eigene Aggregate (Lager, Einsätze, Operationen, Aufträge, Raffinerieaufträge) und können für untergeordnete Einheiten anlegen — z. B. einen Auftrag für eine Staffel ihres Bereichs. Maßgeblich ist das Bearbeitungsrecht an der Zieleinheit, nicht Adminrechte.
- **Auswahlfelder.** In Auswahlfeldern können Bereichsleitung/OL wie ein Admin eine Einheit wählen, aber nur **untergeordnete** Einheiten (Bereichsleitung: Staffeln/SKs ihres Bereichs; OL: alles).
- **Bank-Zugang.** Die **Ansicht** kaskadiert (eigenes Ebenen-Konto **und** untergeordnete Konten); Ein-/Auszahlungs**anträge** gehen aber **nur auf dem eigenen Ebenen-Konto** (Bereich → Bereichskonto, OL → KRT-/Kartell-Konto). Untergeordnete Konten sind nur einsehbar. Siehe [Kartellbank](Kartellbank).
- **SK-Lead bleibt SK-only.** Ein SK-Leiter sitzt zwar organisatorisch in der Bereichsleitung des Bereichs seines SK (Sitz im [Organigramm](Organigramm)), aber das **erweitert seine Rechte nicht** auf den Bereich — er bleibt auf sein SK beschränkt.

### Mitgliedschaftsregeln

- Ein Mitglied darf in **bis zu zwei Staffeln** sein (auch aus verschiedenen Bereichen) und in **beliebig vielen SKs**. Die Rollen **Logistiker** und **Einsatz-Manager** werden dabei **je Staffel** vergeben — ein Mitglied kann also in der einen Staffel Logistiker sein und in der anderen nicht.
- **SK-Leiter, Bereichsleitung und OL** gehören **keiner** Staffel an.
- Ein **SK-Leiter** sitzt **immer** in der Bereichsleitung des Bereichs, zu dem sein SK gehört (organisatorisch, ohne erweiterte Reichweite).
- **OL-Mitglieder** dürfen einem Bereich angehören.
- Ein Nutzer kann in **mehr als einem** Bereich Leitungsfunktion haben (die Reichweiten vereinigen sich).

### Wer ernennt die Leitung?

Führungsränge werden auf der Seite **[Leitung](Leitung)** (Organisation → Leitung) vergeben, entlang einer festen, nach unten delegierten Kette — niemand kann sich selbst befördern:

- Die **Organisationsleitung** ernennt die **Bereichsleiter**.
- Ein **Bereichsleiter** ernennt die **Staffel-** und **SK-Leiter** sowie die **Bereichskoordinatoren** und **-operatoren** seines Bereichs.
- Ein **Staffelleiter** ernennt die **Kommandoleiter**, **Stellvertreter** und **Ensigns** seiner Staffel und verwaltet deren **Kommandogruppen** (höchstens vier je Staffel).
- **Admins** dürfen alles vergeben.

Die Seite zeigt jeweils nur die Einheiten, die man selbst verwalten darf. Wie die Leitung-Seite im Detail aussieht und bedient wird, steht auf der eigenen Seite [Leitung](Leitung). Das [Organigramm](Organigramm) **spiegelt** diese kontogebundenen Sitze nur noch **lesend** — es vergibt keine Ränge mehr; frei eingetragene Halter ohne Account bleiben dort weiterhin pflegbar.

#### Was bedeuten die Staffel-Ränge?

Innerhalb einer Staffel haben die Ränge unterhalb des Staffelleiters folgende Bedeutung:

- **Kommandoleiter** — führt eine **Kommandogruppe** (je Staffel sind bis zu vier Kommandogruppen möglich).
- **Stellvertretender Kommandoleiter** — die Vertretung eines Kommandoleiters in seiner Kommandogruppe.
- **Ensign** — einfaches Kommando- bzw. Staffelmitglied unterhalb der Kommandoleitung; entweder einer Kommandogruppe zugeordnet oder allgemein der Staffelleitung.

## Wer darf was?

| Funktion | Member | SK-Lead | Bereichsleitung | OL | Officer | Admin |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Staffel-/aktive-OrgUnit-Liste lesen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| SK-Liste lesen (inaktive nur Admin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Aktive Org-Einheit umschalten | ✅¹ | ✅¹ | ✅¹ | ✅¹ | ✅¹ | ✅ |
| Eigene Bereichs-/OL-Daten + im Auftrag für untergeordnete Einheiten anlegen | ❌ | ❌ | ✅ (eigener Bereich) | ✅ (alles) | ❌ | ✅ |
| SK-Mitglieder verwalten (hinzufügen/entfernen/Flags) | ❌ | ✅² (eigenes SK) | ❌ | ❌ | ❌ | ✅ |
| SK-Leiter ernennen (Seite „Leitung“) | ❌ | ❌ | ✅ (eigener Bereich) | ❌ | ❌ | ✅ |
| Staffel-/SK-Lifecycle, Profit-Flag, Bereich/OL-Struktur | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

¹ Nur zwischen den eigenen Mitgliedschaften; Admins zusätzlich „Alle Org-Einheiten“ inkl. Pin.
² Auf der Mitgliederseite des SK, erreichbar über „Leitung“ → „Mitglieder verwalten“. Den SK-Leiter-Schalter zeigt sie dem SK-Lead nicht — den Lead-Rang setzen nur Bereichsleitung und Admin.

Die ausführliche, gegen den Code geprüfte Rechte-Matrix steht in [Rollen & Berechtigungen](Rollen-und-Berechtigungen) und in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). **Bei Abweichungen zählt immer der Code.**

## Daten ohne Org-Einheit

- Mitglieder **ganz ohne** Staffel/SK behalten rein **persönliche** Aggregate: ihr eigenes Schiff, Inventar oder ihr Raffinerieauftrag bleibt für sie selbst (und Admins) sichtbar und bearbeitbar — unabhängig vom Org-Stempel.
- Leitung **ohne** Org-Einheit kann Einsätze und Operationen **ohne verantwortliche Einheit** anlegen: ein nicht-interner Einsatz ist dann für jedes Mitglied sichtbar, ein interner nur für die eigene Einheit; eine solche Operation ist für alle Mitglieder sichtbar.

## Wo wird das verwaltet?

| Aufgabe | Ort | Wer |
|---|---|---|
| SK anlegen/umbenennen/(de)aktivieren, profit-fähig markieren | Administration → Spezialkommandos ([Administration](Administration)) | Admin |
| SK-Mitglieder verwalten (Mitgliederseite des SK) | Seite „Leitung“ → „Mitglieder verwalten“; für Admins auch Administration → Spezialkommandos → „Mitglieder verwalten“ | SK-Lead (eigenes SK) bzw. Admin |
| Bereiche/OL anlegen und Einheiten einordnen (Staffel/SK → Bereich, Bereich → OL) | Administration → Organisationsstruktur | Admin |
| Führungsränge vergeben (Bereichs-/Staffel-/SK-/Kommando-Leitung) | Seite „Leitung“ (Organisation → Leitung) | OL / Bereichsleiter / Staffelleiter (je Delegationsstufe) bzw. Admin |

Die Seite **Organisationsstruktur** lädt beim Anlegen eines Bereichs oder beim Umhängen einer Einheit **nicht die ganze Seite neu** — nur der betroffene Abschnitt wird neu gezeichnet. Arbeiten zwei Admins gleichzeitig, sehen beide die Änderung des anderen sofort; dasselbe erreicht auch jedes offene [Organigramm](Organigramm), weil beide Ansichten dieselbe Hierarchie zeigen. Eine halb ausgefüllte Anlegen-Maske wird dabei nicht überschrieben: Sie wird erst aktualisiert, wenn du auf den Hinweis **„Aktualisierungen verfügbar"** klickst.

Ein **Löschen** eines SK deaktiviert es nur: Es behält Mitgliedschaften und bereits zugeordnete Daten und ist über die Reaktivieren-Funktion umkehrbar. Inaktive SKs erscheinen nur mit „inaktive anzeigen“.

---

Verwandte Seiten: [Organigramm](Organigramm) · [Rollen & Berechtigungen](Rollen-und-Berechtigungen) · [Administration](Administration) · [Warenaufträge](Warenauftraege) · [Kartellbank](Kartellbank)
