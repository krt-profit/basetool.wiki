# Organigramm

Das Organigramm unter `/org-chart` zeigt die echte Struktur unserer Organisation: oben die **Organisationsleitung (OL)**, darunter die **Bereiche** (jeweils in ihrer Bereichsfarbe) und in jedem Bereich seine **Staffeln und Spezialkommandos** mit ihren Funktionsrängen.

Das Organigramm ist rein **beschreibend**: Es hält fest, wer welchen Funktionsrang trägt — es vergibt **keine Rechte**. Berechtigungen kommen ausschließlich aus dem Rollenmodell und den Mitgliedschaften (siehe [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen)). Genau deshalb ist die Ansicht nicht an einen aktiven Bereich gebunden, sondern für jedes angemeldete Mitglied vollständig lesbar.

## Was du siehst

- **Organisationsleitung (OL)** als oberste Ebene. Ganz oben — direkt unter der OL-Kachel — steht der **Grand Admiral** (falls besetzt), darunter fächern die übrigen **OL-Mitglieder** nebeneinander auf.
- Darunter fächern die **Bereiche** nebeneinander auf, jeweils mit Verbindungslinien zur OL. Jeder Bereich hat seine eigene Bereichsleitung: ganz oben der **Bereichsleiter**, darunter die **Bereichskoordinatoren** nebeneinander in einer Reihe, darunter die **Bereichsoperatoren** — ebenfalls nebeneinander. Gleichrangige stehen also immer auf einer Höhe; eine Reihe ohne Besetzung wird gar nicht erst gezeichnet.
- Unter jedem Bereich hängen seine **Staffeln** und **Spezialkommandos**. Jede Staffel erscheint als eigene **Einheitsbox** (Kürzel + Name), darunter ihr **Staffelleiter**.
- Unter einem Staffelleiter können **Kommandogruppen** hängen — jede mit ihrem **Kommandoleiter**, darunter ggf. ein **Stellvertretender Kommandoleiter** und mehrere **Ensigns**. Eine Kommandogruppe trägt entweder einen eigenen Namen oder ist mit **„Ohne Namen"** gekennzeichnet. Ensigns können auch **direkt** an der Staffel hängen, also ohne Kommandogruppe.
- Ein **Spezialkommando (SK)** erscheint ebenfalls als Einheitsbox, darunter sein bzw. seine **SK-Leiter** (bis zu zwei nebeneinander).
- Jeder Bereich ist in seiner **Bereichsfarbe** akzentuiert (als Rahmen-/Markierungsfarbe; der Text bleibt gut lesbar).
- **Nicht zugeordnete Einheiten** (Staffeln/SKs, die noch keinem Bereich zugewiesen sind) erscheinen in einem eigenen Abschnitt unten. Sobald alles unter Bereichen hängt, verschwindet dieser Abschnitt.

### Sitzarten auf einen Blick

Pro Eintrag steht der **Funktionsrang** und der **Name** der Person — oder, wenn die Position offen ist, **„Nicht besetzt"**. Diese Sitzarten gibt es:

| Ebene | Sitzart(en) |
| --- | --- |
| Organisationsleitung | Grand Admiral (höchstens einer, ganz oben), OL-Mitglied |
| Bereich | Bereichsleiter, Bereichskoordinator, Bereichsoperator |
| Staffel | Staffelleiter; darunter Kommandogruppe(n) mit Kommandoleiter, Stellvertretender Kommandoleiter und Ensigns; zusätzlich direkte Ensigns an der Staffel |
| Spezialkommando | ein oder zwei SK-Leiter |

Ein per Freitext eingetragener Name ohne Account ist **im Bearbeiten-Modus** mit **„Kein Account"** markiert; in der normalen Ansicht bleibt dieser Hinweis ausgeblendet, damit die Ansicht ruhig bleibt. Kontogebundene Sitze (aus der Leitung) tragen **keinen eigenen Marker mehr** — dass sie hier schreibgeschützt sind, erkennt man im Bearbeiten-Modus daran, dass sie keine Bearbeiten-Schaltflächen haben.

> Sichtbarkeit im Organigramm hängt **nur** davon ab, dass eine Einheit aktiv ist — **nicht** davon, ob sie für Warenaufträge freigeschaltet ("profit-eligible") ist. Auch eine nicht-profit-fähige, aber aktive Staffel/SK taucht unter ihrem Bereich auf und kann dort Ränge tragen.

## Grand Admiral

Ganz oben in der Organisationsleitung — direkt unter der OL-Kachel und über den übrigen OL-Mitgliedern — steht der **Grand Admiral**. Es gibt immer **höchstens einen**.

- **Rechte:** Der Grand Admiral hat **exakt die Rechte eines OL-Mitglieds** — der Posten ist ein Titel, kein eigenes Rechtemodell.
- **Mit Account (über Leitung):** Auf der Seite [Leitung](Leitung) ernennt ein Admin ein OL-Mitglied zum Grand Admiral. Wer noch kein OL-Mitglied ist, wird dabei automatisch eines; beim Entfernen bleibt die Person ein normales OL-Mitglied.
- **Als Freitext-Name (im Organigramm):** Wie bei den anderen Posten lässt sich der Grand Admiral auch als **Freitext-Name** für ein Mitglied ohne Account eintragen — im Bearbeiten-Modus über **Grand Admiral hinzufügen** (und später ändern oder entfernen). Ein Freitext-Grand-Admiral vergibt, wie jeder Freitext-Eintrag, **keine Rechte**.
- **Entweder/oder:** Account und Freitext schließen sich aus. Wird ein Account-Grand-Admiral ernannt, verschwindet ein etwaiger Freitext-Eintrag automatisch.

## Bedienung

- **Aufklappen/Zuklappen:** Jeder Bereich lässt sich auf seinen Bereichsleiter einklappen und wieder ausklappen. Das kann jeder nutzen, nicht nur Admins.
- **Tastatur:** Das Organigramm ist vollständig per Tastatur bedienbar. Mit den Pfeiltasten bewegst du dich durch einen Zweig (↑/↓ zwischen gleichrangigen Einträgen, ←/→ zwischen Ebenen), mit Home/End an den Anfang bzw. das Ende.
- **Screenreader:** Jeder Zweig (OL, jeder Bereich, der Bereich für nicht zugeordnete Einheiten) ist als eigener barrierefreier Baum ausgezeichnet, mit Rang und Name pro Eintrag (oder "nicht besetzt").

## Kontogebundene Sitze kommen aus der Leitung

Kontogebundene Sitze — also Positionen, die mit einem echten Basetool-Account besetzt sind — werden **nicht mehr von Hand im Organigramm gesetzt**. Sie entstehen ausschließlich über die Seite [Leitung](Leitung) (Organisation → Leitung), wo Bereichsleiter, Staffelleiter, die Organisationsleitung und Admins ihre Führungsränge vergeben. Wird dort ein Bereichs-, Staffel-, Kommando- oder SK-Führungsrang vergeben, geändert oder entzogen, **spiegelt sich das in derselben Aktion automatisch ins Organigramm** — so kann es keine Abweichung zwischen Rang und Diagramm geben.

Im Organigramm erscheinen solche Sitze deshalb **nur lesend** (im Bearbeiten-Modus fehlen ihnen die Bearbeiten-Schaltflächen). Sie lassen sich hier nicht besetzen, umbenennen oder leeren — das geht alles über die Seite Leitung. Auch eine über die Seite Leitung angelegte **Kommandogruppe** ist im Organigramm komplett schreibgeschützt: kein Umbenennen, Entfernen, Leiter-Zuweisen oder Hinzufügen von Stellvertreter/Ensign; ihre Mitglieder werden ausschließlich dort verwaltet.

> **Ein besetzter Sitz vergibt keinerlei Rechte** — er ist eine rein organisatorische Angabe.

## Bearbeiten im Organigramm

Im Organigramm bleiben nur die **Freitext-Namen für Mitglieder ohne Account** pflegbar (siehe nächster Abschnitt) sowie frei — also ohne Leitungs-Kommandogruppe — angelegte Kommandos. Mit dem Schalter **Bearbeiten** (er sitzt jetzt rechts in der Titelbox und erscheint nur für Nutzer mit Bearbeitungsrecht, also Admins) blendest du die zugehörigen Bearbeiten-Affordanzen ein.

### Freitext-Namen je Sitzart hinzufügen

Ist eine Position noch offen, erscheint im Bearbeiten-Modus an der passenden Stelle ein **Hinzufügen-/Zuweisen-Button**, über den du einen Freitext-Namen (Mitglied ohne Account) eintragen kannst. Das geht für jede Sitzart:

- **Grand Admiral** und **OL-Mitglied** an der Organisationsleitung.
- **Bereichsleiter**, **Bereichskoordinator** und **Bereichsoperator** je Bereich.
- **Staffelleiter** an einer Staffel.
- **SK-Leiter** an einem Spezialkommando — solange die Obergrenze von zwei nicht erreicht ist.
- **Stellvertretender Kommandoleiter** und **Ensigns** innerhalb einer (frei angelegten) Kommandogruppe sowie **direkte Ensigns** an der Staffel.

Einen bereits eingetragenen Freitext-Namen kannst du über **Neu zuweisen** ändern oder über **Entfernen** löschen. Kontogebundene Sitze zeigen hier keine solchen Buttons — sie werden ausschließlich auf der Seite [Leitung](Leitung) gepflegt.

### Kommandogruppe anlegen und einen Kommandoleiter zuweisen

An einer Staffel kannst du im Bearbeiten-Modus über **Kommandogruppe hinzufügen** eine neue (freie) Kommandogruppe anlegen. Dabei vergibst du einen **Namen**; ein **Kommandoleiter ist optional** — du kannst die Gruppe also zunächst **ohne Leiter** anlegen. Eine leiterlose Kommandogruppe trägt dann den Posten **„Nicht besetzt"**, und über **Kommandoleiter zuweisen** setzt du später eine Person ein (per Freitext-Name).

- **Frei (ohne Leitungs-Kommandogruppe) angelegtes Kommando umbenennen / entfernen:** Ein solches Kommando kann umbenannt oder ganz entfernt werden. Beim Entfernen gehen auch der Stv. Kommandoleiter und die zugehörigen Ensigns mit (kaskadierend) — der Editor warnt vorher.
- **Kommandoleiter leeren ("vakant"):** Bei einem frei angelegten Kommando kann nur der Kommandoleiter-Posten geleert werden, ohne das Kommando selbst zu löschen. Name, Stv. und Ensigns bleiben erhalten; später kann ein neuer Kommandoleiter zugewiesen werden.

> **Entfernen vs. freistellen:** Der Bestätigungsdialog unterscheidet klar zwischen **„ganze Kommandogruppe entfernen"** (Gruppe samt Kommandoleiter, Stellvertreter und Ensigns) und **„nur den Kommandoleiter freistellen"** (die Kommandogruppe bleibt mit Name, Stv. und Ensigns bestehen).

> **Obergrenzen:** Wo ein Rang voll ist, fehlt der zugehörige **Hinzufügen-Button** schlicht — etwa bei einem Spezialkommando, das bereits **zwei SK-Leiter** hat. Kein Button an einer Stelle bedeutet also: Obergrenze erreicht.

### Wer darf was?

| Aktion | Wer |
| --- | --- |
| Organigramm ansehen | jedes angemeldete Mitglied |
| Bereich auf-/zuklappen | jedes angemeldete Mitglied |
| Kontogebundene Sitze vergeben | über die Seite Leitung (Bereichs-/Staffelleiter, OL, Admin) |
| Freitext-Namen ohne Account und frei angelegte Kommandos pflegen | nur Admin |

## Namen ohne Account ("Kein Account")

Ein Admin kann eine Position auch mit dem **Namen eines Kartell-Mitglieds besetzen, das noch keinen Basetool-Account hat**. Im Bearbeiten-Dialog trägt man dazu einfach einen Namen ein. Solche Freitext-Einträge sind im Organigramm als **"Kein Account"** markiert — sie sind kein leerer Platzhalter, vergeben aber ebenfalls keine Rechte. **Nur diese Namen ohne Account bleiben im Organigramm pflegbar**; kontogebundene Sitze kommen aus der Leitung (siehe oben).

Bekommt die Person später einen Account, vergibt man den entsprechenden Führungsrang auf der Seite Leitung — der kontogebundene Sitz erscheint dann automatisch im Organigramm (gespiegelt von der Seite Leitung). Trägt derselbe Posten bereits einen **gleichnamigen Freitext-Eintrag**, wird dieser dabei **automatisch übernommen** (aus dem Freitext-Namen wird der kontogebundene Sitz) — es entsteht keine Dublette, und niemand muss den alten Freitext-Eintrag von Hand löschen.

## Hinweise

- **Zeiten** werden intern in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
- **Paralleles Bearbeiten:** Speichert jemand anders die gleiche Position zwischendurch, erscheint ein Konflikt-Hinweis ("bitte neu laden") — der Dialog schließt sich und das Organigramm wird frisch geladen, damit du den nächsten Versuch gegen den aktuellen Stand machst.
- **Live-Aktualisierung:** Ändert jemand anderes eine Position — oder hängt ein Admin unter [Organisationsstruktur](Organisation) eine Einheit um —, aktualisiert sich dein offenes Organigramm **ohne Neuladen**. Das gilt für alle Betrachter, nicht nur für Admins. Hast du gerade den Bearbeiten-Dialog offen, wird die Aktualisierung aufgeschoben statt aufgedrängt: Der Baum wird dir nicht unter der Hand weggezogen, und dein nächstes Speichern läuft nicht in einen unnötigen Konflikt.

## Verwandte Seiten

- [Organisation](Organisation) — Staffeln, Spezialkommandos und die Bereichs-/OL-Hierarchie.
- [Leitung](Leitung) — wo kontogebundene Führungsränge (inkl. Kommandogruppen) vergeben werden, die ins Organigramm gespiegelt werden.
- [Administration](Administration) — wo Org-Struktur und Mitgliedschaften gepflegt werden.
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — welche Rolle was darf. Die maßgebliche Rollen-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
