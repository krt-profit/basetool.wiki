# Leitung: Führungsränge vergeben

Die Seite **Leitung** (Organisation → Leitung, `/organisation/leitung`) ist der zentrale Ort, an dem **Führungsränge vergeben** werden. Die Vergabe läuft entlang einer festen, nach unten delegierten Kette: Jede Leitungsebene darf genau die Stufe unter sich ernennen, und **niemand kann sich selbst befördern**.

Die Seite zeigt dir immer nur die **Einheiten und Ränge, die du selbst verwalten darfst**. Verwaltest du gerade keine Einheit, erscheint stattdessen der Hinweis „Sie verwalten derzeit keine Einheiten.“

**Wer hat Zugriff?** Die Leitung-Seite ist **Offizieren und Admins** vorbehalten. Alle Führungsränge — Organisationsleitung, Bereichsleitung, SK-Leiter, Staffelleiter samt Kommandorängen — tragen die Offizier-Rolle und kommen hinein; **reine Mitglieder sowie Logistiker/Einsatz-Manager ohne Führungsrang** sehen die Seite nicht (in der Seitenleiste taucht der Punkt „Leitung“ für sie gar nicht auf).

## Wer darf wen ernennen?

Die Delegationskette ist fest und wird serverseitig erzwungen — um einen Rang zu vergeben, musst du einen **strikt höheren** Rang halten:

- Die **Organisationsleitung (OL)** ernennt die **Bereichsleiter**.
- Ein **Bereichsleiter** ernennt die **Staffel-** und **SK-Leiter** sowie die **Bereichskoordinatoren** und **-operatoren** seines eigenen Bereichs.
- Ein **Staffelleiter** verwaltet die **Kommandoleiter**, **Stellvertreter** und **Ensigns** seiner Staffel und legt deren **Kommandogruppen** an (höchstens vier je Staffel).
- **Admins** dürfen alles vergeben.

Dadurch sieht ein Bereichsleiter nur die Staffeln und SKs seines Bereichs, ein Staffelleiter nur seine eigene Staffel, und ein Admin die gesamte Organisation.

## Aufbau der Seite

Die Seite ist nach **Ebenen** gegliedert. Sichtbar sind nur die Abschnitte, in denen du selbst etwas verwalten darfst:

- **Organisationsleitung** — die OL-Einheiten mit ihren OL-Mitgliedern und dem **Grand Admiral**.
- **Bereiche** — deine Bereiche mit Bereichsleitern, -koordinatoren und -operatoren.
- **Staffeln** — deine Staffeln mit Rang-Auswahl je Mitglied und der Kommandogruppen-Verwaltung.
- **Spezialkommandos** — deine SKs mit dem SK-Lead-Schalter je Mitglied.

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

## Kommandogruppen verwalten

Oberhalb der Mitgliederliste einer Staffel liegt die **Kommandogruppen-Verwaltung**. Jede Staffel kann **höchstens vier** Kommandogruppen haben:

- **Anlegen** — gib in das leere Feld einen Gruppennamen ein und klicke **„+ Gruppe“**. Das Feld zum Anlegen verschwindet, sobald vier Gruppen bestehen.
- **Umbenennen** — ändere den Namen direkt im Feld der Gruppe und klicke auf **Speichern**.
- **Löschen** — entfernt die Gruppe über das Papierkorb-Symbol.

Kommandoleiter und ihre Stellvertreter gehören jeweils zu einer Kommandogruppe; Ensigns können einer Gruppe zugeordnet werden oder allgemein der Staffelleitung unterstehen.

## SK-Lead-Schalter

Im Abschnitt **Spezialkommandos** trägt jede Mitgliederzeile eine Markierung (**SK-Leiter** oder **Mitglied**) und eine Schaltfläche, mit der du den **SK-Lead-Status** umschaltest — **„Zum SK-Leiter ernennen“** bzw. **„SK-Leiter entfernen“**.

Der SK-Lead macht den Nutzer innerhalb *dieses einen SK* automatisch zu Logistiker und Einsatz-Manager und erlaubt ihm, die Mitglieder seines SK zu verwalten. Mehr dazu unter [Organisation](Organisation). Den SK-Lead-Rang selbst vergibt die Bereichsleitung (oder ein Admin) hier auf der Leitung-Seite — ein Lead kann sich nicht selbst eskalieren.

## Was außerdem wichtig ist

- **Keine Selbstbeförderung.** Auf keiner Ebene kannst du dir den Rang geben, den du selbst hältst oder einen höheren — die Vergabe greift immer nur eine Stufe nach unten.
- **Alles wird protokolliert.** Jede Vergabe, Änderung oder Entfernung eines Rangs landet im Audit-Bereich **Rollen & Mitglieder** (siehe [Administration](Administration)).
- **Automatische Spiegelung ins Organigramm.** Kontogebundene Sitze, die hier vergeben werden, erscheinen automatisch im [Organigramm](Organigramm) — dort werden sie nur noch **lesend** gespiegelt; frei eingetragene Halter ohne Account bleiben im Organigramm weiterhin pflegbar.
- **Freitext-Einträge werden übernommen, nicht dupliziert.** Wird ein Posten hier mit einem Account besetzt und existiert dort bereits ein **gleichnamiger Freitext-Eintrag** (ein Platzhalter für dieselbe Person, bevor sie einen Account hatte), wird dieser automatisch in den kontogebundenen Sitz umgewandelt — es bleibt keine Dublette stehen, die man von Hand löschen müsste.

## Siehe auch

- [Organisation](Organisation) — Org-Einheiten, Leitungsebenen und Mitgliedschaftsregeln im Überblick
- [Organigramm](Organigramm) — die gespiegelte Darstellung der Sitze
- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — die vollständige Rechte-Matrix
- [Administration](Administration) — Org-Struktur, SK-Verwaltung und Audit-Bereiche
