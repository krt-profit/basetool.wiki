# Leitung: Führungsränge vergeben

Die Seite **Leitung** (Sidebar → *Organisation* → **Leitung**) ist der zentrale Ort, an dem **Führungsränge vergeben** werden. Die Vergabe läuft entlang einer festen, nach unten delegierten Kette: Jede Leitungsebene darf genau die Stufe unter sich ernennen, und **niemand kann sich selbst befördern**.

Die Seite zeigt dir **die Einheiten, die du selbst leitest, und alles, was darunter liegt**:

- Als **Staffelleiter** (oder Kommandoleiter, Stellvertreter, Ensign) siehst du **nur deine eigene Staffel**.
- Als **SK-Leiter** siehst du **nur dein eigenes SK**.
- Als **Bereichsleiter**, **-koordinator** oder **-operator** siehst du **deinen Bereich** mit allen seinen **Staffeln und SKs**.
- Als **OL-Mitglied** siehst du **alles** — die Organisationsleitung, alle Bereiche, Staffeln und SKs.
- **Admins** sehen ebenfalls alles.

Sehen heißt nicht ändern: Was du bearbeiten darfst, richtet sich weiter nach der Delegationskette unten. Ränge, die du nicht vergeben darfst, werden nur als Markierung angezeigt (z. B. „Staffelleiter“), ohne Auswahlfeld. Leitest du gerade keine Einheit, erscheint stattdessen der Hinweis „Du verwaltest derzeit keine Einheiten.“

**Wer hat Zugriff?** Die Leitung-Seite ist **Offizieren und Admins** vorbehalten. Alle Führungsränge — Organisationsleitung, Bereichsleitung, SK-Leiter, Staffelleiter samt Kommandorängen — tragen die Offizier-Rolle und kommen hinein; **reine Mitglieder sowie Logistiker/Einsatz-Manager ohne Führungsrang** sehen die Seite nicht (in der Seitenleiste taucht der Punkt „Leitung“ für sie gar nicht auf).

## Wer darf wen ernennen?

Die Delegationskette ist fest und wird serverseitig erzwungen — um einen Rang zu vergeben, musst du einen **strikt höheren** Rang halten:

- Die **Organisationsleitung (OL)** ernennt die **Bereichsleiter**.
- Ein **Bereichsleiter** ernennt die **Staffel-** und **SK-Leiter** sowie die **Bereichskoordinatoren** und **-operatoren** seines eigenen Bereichs.
- Ein **Staffelleiter** verwaltet die **Kommandoleiter**, **Stellvertreter** und **Ensigns** seiner Staffel und legt deren **Kommandogruppen** an (höchstens vier je Staffel).
- **Admins** dürfen alles vergeben.

**Den eigenen Rang ändern darf nur ein Admin.** Niemand sonst kann sich selbst zum Staffelleiter (oder zu irgendeinem anderen Rang) machen, sich selbst herabstufen oder sich aus einer Leitung entfernen — auch nicht, wenn er den Rang für andere vergeben dürfte. Deine eigene Zeile erscheint deshalb immer nur mit ihrer Rang-Markierung, ohne Auswahl und ohne Entfernen-Knopf.

## Aufbau der Seite

Die Seite ist zweigeteilt:

- **Links die Einheiten** — gruppiert nach **Organisationsleitung**, **Bereiche**, **Staffeln** und **Spezialkommandos**, jede Einheit mit dem Farbquadrat ihres Bereichs und der Zahl ihrer Mitglieder. Darüber ein Suchfeld **„Einheit oder Person …"**: Es findet Einheiten nach Name oder Kürzel und auch nach den Namen ihrer Mitglieder. Mit den Pfeiltasten wechselst du durch die Liste.
- **Rechts die gewählte Einheit** — oben Art und Bereich (z. B. „Staffel · …"), der Name und, wo du Mitglieder hinzufügen darfst, der Knopf **„Mitglied hinzufügen"**. Darunter die Tabs **„Mitglieder"** und — nur bei einer Staffel — **„Kommandogruppen"**, jeweils mit ihrer Anzahl.

Die gewählte Einheit steht in der Adresse (`?unit=…`, beim Tab Kommandogruppen zusätzlich `&tab=groups`) — ein Link führt also direkt zu ihr.

Seltene und folgenreiche Aktionen stehen im Menü **„⋯"** am Ende der jeweiligen Zeile und fragen vorher nach.

## Mitglied mit Rang hinzufügen

In der Organisationsleitung, in den Bereichen und in den Spezialkommandos fügst du ein Mitglied über **„Mitglied hinzufügen"** oben in der gewählten Einheit hinzu. Es öffnet sich ein Dialog mit zwei Auswahlfeldern:

- **Nutzer** — wähle die Person aus der Liste.
- **Rang** — wähle den zu vergebenden Rang. Angeboten werden nur die Ränge, die du auf dieser Ebene vergeben darfst.

Mit **Zuweisen** wird der Rang gesetzt; **Abbrechen** schließt den Dialog ohne Änderung. Zum Entfernen nutzt du in der Mitgliederliste im Menü **„⋯"** die Aktion **Entfernen**.

Eine Staffel hat diesen Knopf nicht: Wer zu einer Staffel gehört, ergibt sich aus den Mitgliedschaften (die pflegt ein Admin in der Mitgliederverwaltung). In der Staffel vergibst du nur die Ränge.

## Grand Admiral ernennen

In der Organisationsleitung trägt jede OL-Mitglied-Zeile im Menü **„⋯"** die Aktion **„Zum Grand Admiral ernennen"**. Sie macht dieses Mitglied zum **Grand Admiral** — dem einzelnen Posten, der im [Organigramm](Organigramm) ganz oben über den übrigen OL-Mitgliedern steht. Der aktuelle Grand Admiral ist mit dem Abzeichen **„Grand Admiral"** gekennzeichnet; sein Menü trägt **„Grand Admiral entfernen"** (danach ist er wieder ein normales OL-Mitglied).

Es gibt immer **höchstens einen** Grand Admiral; ernennst du ein anderes Mitglied, wechselt der Posten. Zusätzliche Rechte bekommt er dadurch nicht — es sind exakt die eines OL-Mitglieds. Ein **Freitext-Grand-Admiral** für ein Mitglied ohne Account wird stattdessen direkt im [Organigramm](Organigramm) gepflegt.

## Rang-Auswahl in der Staffel

Im Tab **„Mitglieder"** einer Staffel hat jede Zeile, die du ändern darfst, zwei Auswahlfelder:

- **Rang** — die Stufen, die du vergeben darfst (Mitglied, Staffelleiter, Kommandoleiter, Stv. Kommandoleiter, Ensign).
- **Kommandogruppe** — die Gruppe des Mitglieds; „— allgemein —" bedeutet keine feste Gruppe (Zuordnung direkt zur Staffelleitung). Sie lässt sich nur bei Kommandoleitern, Stellvertretern und Ensigns wählen.

**Jede Änderung wird sofort gespeichert** und mit einer Meldung bestätigt — einen Speichern-Knopf je Zeile gibt es nicht mehr. Hat jemand anderes die Zeile inzwischen geändert, erscheint der Hinweis „Konflikt: Jemand war schneller", und du kannst den aktuellen Stand laden. Einen vergebenen Rang nimmst du über das Menü **„⋯"** → **„Rang entziehen"** zurück; die Person bleibt Mitglied der Staffel.

Zeilen, deren Rang du nicht ändern darfst, zeigen statt der Auswahlfelder nur den **aktuellen Rang** und die Kommandogruppe: deine eigene Zeile, alle Zeilen einer Staffel, die du nur siehst (etwa als OL-Mitglied), und als Bereichsleiter die Kommandoleiter, Stellvertreter und Ensigns (die verwaltet der Staffelleiter).

## Kommandogruppen verwalten

Im Tab **„Kommandogruppen"** einer Staffel pflegst du ihre Gruppen. Jede Staffel kann **höchstens vier** Kommandogruppen haben:

- **Anlegen** — gib unten einen Gruppennamen ein und klicke **„+ Gruppe"**. Das Feld verschwindet, sobald vier Gruppen bestehen.
- **Umbenennen** — ändere den Namen direkt im Feld der Gruppe; gespeichert wird, sobald du das Feld verlässt.
- **Löschen** — über das Papierkorb-Symbol, nach Rückfrage.

Kommandoleiter und ihre Stellvertreter gehören jeweils zu einer Kommandogruppe; Ensigns können einer Gruppe zugeordnet werden oder allgemein der Staffelleitung unterstehen.

## Spezialkommandos: Mitglieder und SK-Leiter

Wählst du links ein Spezialkommando, zeigt der Tab **„Mitglieder"** seine Mitgliederliste mit **Name**, den **Rollen** Logistiker und Einsatzleiter und der Spalte **Leiter**. Was du dort tun kannst, hängt davon ab, welche Rolle du für das SK hast:

- **Als SK-Leiter** (oder Admin) pflegst du die Mitglieder direkt hier: **„Mitglied hinzufügen"** oben, die Rollen **Logistiker** und **Einsatzleiter** per Klick an- und ausschalten und im Menü **„⋯"** **Entfernen**. Jede Änderung erscheint sofort, ohne dass die Seite neu lädt. Eine eigene Mitgliederseite musst du dafür nicht mehr öffnen.
- **Als Bereichsleiter** (oder Admin) trägt das Menü **„⋯"** jeder Zeile **„Zum SK-Leiter ernennen"** bzw. **„SK-Leiter entfernen"**. Den SK-Lead-Rang vergibt die Bereichsleitung des Bereichs, zu dem das SK gehört. Als SK-Leiter hast du diese Aktion für dein eigenes SK nicht — ein Lead kann sich nicht selbst ernennen oder absetzen.

Der SK-Lead macht den Nutzer innerhalb *dieses einen SK* automatisch zu Logistiker und Einsatz-Manager. Mehr dazu unter [Organisation](Organisation).

## Benachrichtigungen

Wenn du jemanden in die Leitung berufst oder absetzt und seine OFFICER-Rolle (die im Identitätsdienst von Hand vergeben wird) dazu nicht passt, erfahren die Admins davon. Scheidet ein Mitglied aus, erfährt es die Leitung seiner Einheiten. Beide Arten kannst du unter Profil → Benachrichtigungen abbestellen (siehe [Benachrichtigungen](Benachrichtigungen)).

## Was außerdem wichtig ist

- **Keine Selbstbeförderung.** Auf keiner Ebene kannst du deinen eigenen Rang setzen, ändern oder entfernen — die Vergabe greift immer nur eine Stufe nach unten und immer nur für andere. Den eigenen Rang ändert ausschließlich ein Admin.
- **Alles wird protokolliert.** Jede Vergabe, Änderung oder Entfernung eines Rangs landet im Audit-Bereich **Rollen & Mitglieder** (siehe [Administration](Administration)).
- **Automatische Spiegelung ins Organigramm.** Kontogebundene Sitze, die hier vergeben werden, erscheinen automatisch im [Organigramm](Organigramm) — dort werden sie nur noch **lesend** gespiegelt; frei eingetragene Halter ohne Account bleiben im Organigramm weiterhin pflegbar.
- **Freitext-Einträge werden übernommen, nicht dupliziert.** Wird ein Posten hier mit einem Account besetzt und existiert dort bereits ein **gleichnamiger Freitext-Eintrag** (ein Platzhalter für dieselbe Person, bevor sie einen Account hatte), wird dieser automatisch in den kontogebundenen Sitz umgewandelt — es bleibt keine Dublette stehen, die man von Hand löschen müsste.

## Siehe auch

- [Organisation](Organisation) — Org-Einheiten, Leitungsebenen und Mitgliedschaftsregeln im Überblick
- [Organigramm](Organigramm) — die gespiegelte Darstellung der Sitze
- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — die vollständige Rechte-Matrix
- [Administration](Administration) — Org-Struktur, SK-Verwaltung und Audit-Bereiche
