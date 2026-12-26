# Sternenkarte

Menü → *Einsatz & Flotte* → **Sternenkarte**: alle Systeme, Planeten, Monde und Orte des Spiels auf einer Karte, mit dem, was das Basetool über jeden Ort weiß. Du siehst Ausrüstung, Preise, Läden und deinen eigenen Bestand sowie den deiner Einheit. Jedes angemeldete Mitglied kann die Karte öffnen.

## Durch die Karte gehen

Die Karte hat vier Ebenen: die **Übersicht** aller Systeme mit ihren Sprungverbindungen, ein **System**, einen **Planeten** und einen **Mond**.

- **Hinein:** Tippe auf ein System, einen Planeten oder einen Mond, oder zoome in ihn hinein.
- **Hinaus:** über den Pfad oben, den Knopf **„Eine Ebene höher"** oder durch Herauszoomen.
- **Tastatur:** Klicke auf die Karte oder springe mit der Tabulatortaste hin. Die Pfeiltasten gehen zum nächsten Objekt, `Eingabe` wählt es oder geht hinein, `Esc` hebt die Auswahl auf und geht danach eine Ebene höher, `+` und `-` zoomen.

Neben der Karte steht die **Ortsliste**, nach Himmelskörpern geordnet. Alles, was die Karte kann, geht auch über die Liste. Auf dem Smartphone liegt sie als Blatt am unteren Rand; am Griff änderst du ihre Höhe.

### Darstellung

Das Menü oben auf der Karte schaltet die Darstellung um:

- **Aufsicht:** das System von oben, die Richtungen stimmen, große Entfernungen sind gestaucht.
- **Schema:** ein Baum ohne Entfernungen; auch volle Planeten bleiben lesbar.
- **3D:** Planeten und Monde lassen sich mit der Maus oder dem Finger drehen. Orte auf der Rückseite nennt die Liste. 3D erscheint nur, wenn dein Browser WebGL 2 kann.

Im selben Menü schaltest du die Ebenen und das **Sternenfeld** im Hintergrund ein und aus. Dein Browser merkt sich die Wahl.

### Namen und Gruppen

- Orte, die zu dicht liegen, stehen als **ein Zeichen mit einer Zahl** auf der Karte. Ein Tipp darauf vergrößert den Ausschnitt oder zeigt die Orte in der Liste.
- Kein Name verdeckt einen anderen. Ist neben einem Planeten, einem Mond oder dem Stern kein Platz, steht sein Name etwas entfernt, und eine **dünne Linie** führt hin. Findet ein Name gar keinen Platz, fehlt er auf der Karte; in der Liste steht der Ort trotzdem.
- **Solange du die Karte bewegst**, dürfen die Namen der Himmelskörper kurz über Symbolen liegen. Die Namen der übrigen Orte verschwinden, wenn etwas im Weg ist, und kommen zurück, sobald die Karte stillsteht. Der gewählte Ort behält seinen Namen.

## Einen Ort finden

**Suche:** Das Feld über der Liste sucht in allen Systemen, nach deutschem und englischem Namen, nach UEX-Name und -Code und nach Terminals und Läden. Auch der [Schnellzugriff](Schnellzugriff) findet Orte; mit `ort:` sucht er nur sie.

**Filter:** Unter **Filter** wählst du Arten (Landezonen, Stationen, Außenposten …) und Ausrüstung (Klinik, Tanken, Frachtaufzug, Hangar L …). Ein Ort muss **alles** Gewählte haben. Himmelskörper bleiben zur Orientierung stehen, solange etwas auf ihnen liegt. Asteroidenbasen, Anlagen und besondere Orte sind anfangs ausgeschaltet, solange sie weder mit UEX verknüpft noch ein Lagerort sind. Aktive Filter stehen als Chips auf der Karte.

**Ware oder Gegenstand:** Wähle im Filter eine Ware oder einen Gegenstand, bei Waren dazu **Kaufen** oder **Verkaufen**. Die Liste zeigt dann alle passenden Orte aller Systeme, den besten Preis zuerst und mit seinem Alter. Abgelaufene Preise stehen gedämpft am Ende.

**Nur Orte mit Bestand:** Schalte zuerst **„Mein Bestand"** oder **„Bestand der Einheit"** ein, dann lässt dieser Schalter nur die Orte stehen, an denen etwas liegt.

**Über einen Planeten oder ein System:** Die Zeile **„Über …"** in der Liste zählt, was dort liegt: Orte je Art, Ausrüstung und Bestand. Ein Tipp auf eine Zahl filtert die Karte. Darunter findest du die besten Preise einer Ware in diesem Gebiet.

## Einen Ort ansehen

Ein Tipp auf einen Ort öffnet seine Details mit bis zu vier Reitern:

- **Überblick:** Lage, Waffenruhe, Überwachung, Rechtsprechung, Fraktion, Ausrüstung, Raffinerieausbeute und die Beschreibung des Spiels. Woher eine Angabe zur Ausrüstung kommt, aus dem Spielarchiv oder von UEX, steht unter **„Herkunft der Angaben"**.
- **Handel:** die Warenterminals mit Verladung, größter Kiste und ihren Preisen. Eine Ware führt zu ihrer Seite unter [Handel](Materialien).
- **Läden:** die Läden nach Namen geordnet und ihre Artikel mit Preis und Alter. Du kannst in jedem Laden suchen. Gleichnamige Läden ohne Artikel stehen in einer Zeile mit ihrer Anzahl, zum Beispiel „7×".
- **Bestand:** was dort liegt, siehe unten.

Preise tragen ihr Alter. Ein **veralteter** Preis kann noch stimmen, ein **abgelaufener** zählt nie als bester Preis.

## Entfernung und Flugzeit messen

**„Messen"** auf der Karte beginnt eine Messung, **„Von hier messen"** in den Details eines Ortes beginnt sie dort.

1. **Punkte wählen:** Tippe auf Orte auf der Karte, in der Liste oder in den Treffern der Suche. Jeder kommt als nächster Punkt dazu, bis zu **zehn**. Ein Tipp auf einen Planeten oder Mond geht in ihn hinein; ihn selbst nimmst du mit **„… selbst messen"** auf. **„Letzten Punkt entfernen"** nimmt einen Punkt zurück.
2. **Schiff wählen:** Unter **„Schiff"** nimmst du eins aus deinem Hangar oder einen beliebigen Schiffstyp mit Quantenantrieb. Erst dann gibt es Flugzeiten. Bei einem Schiff aus deinem Hangar zählt sein eigener Antrieb. Unter **„Quantenantrieb"** rechnest du mit einem anderen.
3. **Ablesen:** Zwischen je zwei Punkten stehen Entfernung und Flugzeit, darunter die Summe. Der Weg steht als gestrichelte Linie auf der Karte.

**„Beenden"** oder `Esc` schließt die Messung. Sie gehört zu diesem Browser-Tab: Ein Neuladen übersteht sie, mit dem Tab ist sie weg. Wer deinen Link öffnet, sieht sie nicht.

Gut zu wissen:

- **Gemessen wird der Flugweg**, um Himmelskörper herum und durch die Sprungtunnel. Ist er länger als der gerade Weg, steht die **„Luftlinie …"** dabei.
- **Alle Entfernungen sind ungefähr**, darum das „≈". Im Spiel drehen sich die Himmelskörper, die Karte rechnet mit festen Positionen.
- **„Flugzeit ohne Start und Landung"** heißt: Es zählen die Quantensprünge und die Sprungtunnel, nicht das Abheben, Anfliegen und Laden.
- **Von einer Station zu dem Planeten, um den sie kreist**, gibt es statt einer Flugzeit die Höhe. Zu einem **Stern** gibt es nur die Entfernung. Fehlt einer Strecke die Zeit, fehlt sie auch in der Summe.
- **„Gemiedenes beachten"** führt um die Sprungverbindungen und Systeme herum, die du im Routenplaner meidest, und nennt den Umweg. Der Schalter ist anfangs aus; dein Browser merkt ihn sich wie dein Schiff.
- **„geschätzt …"** nennt, was die Karte nicht genau weiß. **„unbekannt"** heißt, dass die Lage eines Punktes oder ein Weg dorthin fehlt, **„nicht erreichbar"**, dass der Weg versperrt ist: Das Schiff ist zu groß für den Sprungtunnel, oder du meidest ihn.
- **„nicht mehr auf der Karte"** steht an einem Punkt, den die Karte inzwischen nicht mehr zeigt. Die übrigen Strecken behalten ihre Werte; mit **„Punkt entfernen"** misst du ohne ihn weiter.

## Bestand auf der Karte

Der Reiter **Bestand** hat zwei Blöcke:

- **Meins:** dein [Lager](Lager), dein [Persönliches Inventar](Persoenliches-Inventar), deine Schiffe aus dem [Hangar](Hangar) und deine laufenden [Raffinerieaufträge](Raffinerie).
- **Einheit:** Lager und Raffinerieaufträge deiner aktiven Org-Einheit, ohne aktive Org-Einheit die aller deiner Einheiten. Ohne Einheit fehlt dieser Block.

Du siehst hier nur, was dir auch die jeweilige Seite zeigt. **Schiffe anderer Mitglieder zeigt die Karte nie**, auch nicht als Zeichen oder Zahl. Die Überschrift jedes Abschnitts öffnet die Seite dazu, schon auf den Ort gefiltert.

Mit den Ebenen **„Mein Bestand"** und **„Bestand der Einheit"** bekommen Orte, Monde, Planeten und Systeme mit Bestand ein Zeichen.

## Von anderen Seiten zur Karte

Hinter Ortsnamen steht an vielen Stellen ein kleines **Kartensymbol**: in Lager, Hangar, Inventar, Raffinerie, Warenaufträgen, Einsätzen, Ankauf, auf dem Dashboard und bei den Terminals einer Ware. Es öffnet den Ort auf der Karte, aus einem Lager gleich beim Bestand und von einem Terminal gleich beim Handel. Fehlt das Symbol, kennt die Karte den Ort nicht.

Auf der Seite einer Ware zeigen **„Verkaufsorte auf der Karte"** und **„Kauforte auf der Karte"** alle Orte, an denen du sie loswirst oder bekommst.

## Einen Ort teilen

Die Adresse im Browser nennt den gewählten Ort, den Reiter und die Filter. Kopiere sie, und ein anderes Mitglied sieht dasselbe. Deinen Bestand teilst du damit nicht: Jeder sieht nur seinen eigenen. **Zurück** im Browser führt zum vorigen Ort.

## Wenn sich etwas ändert

Preise und Bestand ändern sich auf der offenen Karte von selbst. Kommen neue Kartendaten, etwa nach einem Patch, erscheint der Knopf **„Neue Kartendaten zeigen"**; erst mit ihm tauscht die Karte ihre Objekte aus.

**„Zu viele Anfragen"** heißt, dass du die Bestands- und Warenfilter sehr oft hintereinander benutzt hast. Du siehst so lange den letzten Stand, und die Karte fragt gleich selbst noch einmal.

**„Nicht aktualisiert. Du siehst den letzten Stand."** steht über den Details, wenn sie sich gerade nicht neu laden ließen. **„Erneut versuchen"** lädt sie noch einmal.

## Siehe auch

- [Lager](Lager) · [Hangar](Hangar) · [Persönliches Inventar](Persoenliches-Inventar) · [Raffinerie](Raffinerie)
- [Handel](Materialien) — Preise einer Ware an allen Terminals
- [Schnellzugriff](Schnellzugriff) — Orte mit `ort:` finden
