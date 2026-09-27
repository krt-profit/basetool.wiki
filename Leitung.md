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

Die Seite ist nach **Ebenen** gegliedert. Sichtbar sind nur die Abschnitte mit Einheiten, die du leitest oder die unter deiner Leitung liegen:

- **Organisationsleitung** — die OL-Einheiten mit ihren OL-Mitgliedern und dem **Grand Admiral**.
- **Bereiche** — deine Bereiche mit Bereichsleitern, -koordinatoren und -operatoren.
- **Staffeln** — deine Staffeln mit Rang-Auswahl je Mitglied und der Kommandogruppen-Verwaltung.
- **Spezialkommandos** — die SKs, deren SK-Leiter du ernennst (mit dem SK-Lead-Schalter je Mitglied), und die SKs, die du selbst leitest (mit dem Knopf **„Mitglieder verwalten“**).

Jede Einheit ist eine eigene Box mit ihrem Namen, einer Mitgliederliste und — je nach Ebene — den passenden Aktionen.

## Mitglied mit Rang hinzufügen

In der Organisationsleitung und in den Bereichen fügst du ein Mitglied über die Schaltfläche **„Mitglied hinzufügen“** (in der OL: „OL-Mitglied hinzufügen“) oben in der jeweiligen Einheit hinzu. Es öffnet sich ein Dialog mit zwei Auswahlfeldern:

- **Nutzer** — wähle die Person aus der Liste.
- **Rang** — wähle den zu vergebenden Rang. Angeboten werden nur die Ränge, die du auf dieser Ebene vergeben darfst.

Mit **Zuweisen** wird der Rang gesetzt; **Abbrechen** schließt den Dialog ohne Änderung. Zum Entfernen eines vergebenen Rangs nutzt du in der Mitgliederliste die Aktion **Entfernen**.

## Grand Admiral ernennen

In der Organisationsleitung trägt jede OL-Mitglied-Zeile die Aktion **„Zum Grand Admiral ernennen“**. Ein Klick macht dieses Mitglied zum **Grand Admiral** — dem einzelnen Posten, der im [Organigramm](Organigramm) ganz oben über den übrigen OL-Mitgliedern steht. Der aktuelle Grand Admiral ist mit dem Abzeichen **„Grand Admiral“** gekennzeichnet und trägt die Aktion **„Grand Admiral entfernen“** (danach ist er wieder ein normales OL-Mitglied).

Es gibt immer **höchstens einen** Grand Admiral; ernennst du ein anderes Mitglied, wechselt der Posten. Zusätzliche Rechte bekommt er dadurch nicht — es sind exakt die eines OL-Mitglieds. Ein **Freitext-Grand-Admiral** für ein Mitglied ohne Account wird stattdessen direkt im [Organigramm](Organigramm) gepflegt.

## Rang-Auswahl in der Staffel

In einer Staffel hat jede Zeile der Mitgliederliste eine direkte **Rang-Auswahl**:

- **Rang** — ein Klappmenü mit den Stufen, die du vergeben darfst (Mitglied, Staffelleiter, Kommandoleiter, Stv. Kommandoleiter, Ensign).
- **Kommandogruppe** — ein zweites Klappmenü, in dem du das Mitglied einer Kommandogruppe zuordnest. „— allgemein —“ bedeutet keine feste Gruppe (Zuordnung direkt zur Staffelleitung).
- **Speichern** — übernimmt die gewählte Kombination aus Rang und Gruppe für dieses Mitglied.

So kannst du je Mitglied den Rang setzen oder zurück auf „Mitglied“ entfernen und zugleich die Gruppenzuordnung pflegen.

Zeilen, deren Rang du nicht ändern darfst, zeigen statt der Klappmenüs nur den **aktuellen Rang** und die Kommandogruppe: deine eigene Zeile, alle Zeilen einer Staffel, die du nur siehst (etwa als OL-Mitglied), und als Bereichsleiter die Kommandoleiter, Stellvertreter und Ensigns (die verwaltet der Staffelleiter).

## Kommandogruppen verwalten

Oberhalb der Mitgliederliste einer Staffel liegt die **Kommandogruppen-Verwaltung**. Jede Staffel kann **höchstens vier** Kommandogruppen haben:

- **Anlegen** — gib in das leere Feld einen Gruppennamen ein und klicke **„+ Gruppe“**. Das Feld zum Anlegen verschwindet, sobald vier Gruppen bestehen.
- **Umbenennen** — ändere den Namen direkt im Feld der Gruppe und klicke auf **Speichern**.
- **Löschen** — entfernt die Gruppe über das Papierkorb-Symbol.

Kommandoleiter und ihre Stellvertreter gehören jeweils zu einer Kommandogruppe; Ensigns können einer Gruppe zugeordnet werden oder allgemein der Staffelleitung unterstehen.

## Spezialkommandos: SK-Lead-Schalter und Mitglieder verwalten

Im Abschnitt **Spezialkommandos** trägt jede Mitgliederzeile eine Markierung (**SK-Leiter** oder **Mitglied**). Was du dort tun kannst, hängt davon ab, welche Rolle du für das SK hast:

- **Als Bereichsleiter** (oder Admin) hat jede Zeile eine Schaltfläche, mit der du den **SK-Lead-Status** umschaltest — **„Zum SK-Leiter ernennen“** bzw. **„SK-Leiter entfernen“**. Den SK-Lead-Rang vergibt die Bereichsleitung des Bereichs, zu dem das SK gehört.
- **Als SK-Leiter** siehst du dein eigenes SK mit dem Knopf **„Mitglieder verwalten“** im Kopf der Box. Er öffnet die Mitgliederseite deines SK: Dort fügst du Mitglieder hinzu, entfernst sie und setzt ihre Rollen Logistiker und Einsatz-Manager. Jede Änderung erscheint sofort, ohne dass die Seite neu lädt. Den SK-Lead-Schalter hast du für dein eigenes SK nicht — ein Lead kann sich nicht selbst ernennen oder absetzen.

Der SK-Lead macht den Nutzer innerhalb *dieses einen SK* automatisch zu Logistiker und Einsatz-Manager. Mehr dazu unter [Organisation](Organisation).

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
