# Organigramm

Das Organigramm unter `/org-chart` zeigt die echte Struktur unserer Organisation: oben die **Organisationsleitung (OL)**, darunter die **Bereiche** (jeweils in ihrer Bereichsfarbe) und in jedem Bereich seine **Staffeln und Spezialkommandos** mit ihren Funktionsrängen.

Das Organigramm ist rein **beschreibend**: Es hält fest, wer welchen Funktionsrang trägt — es vergibt **keine Rechte**. Berechtigungen kommen ausschließlich aus dem Rollenmodell und den Mitgliedschaften (siehe [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen)). Genau deshalb ist die Ansicht nicht an einen aktiven Bereich gebunden, sondern für jedes angemeldete Mitglied vollständig lesbar.

## Was du siehst

- **Organisationsleitung (OL)** als oberste Ebene mit ihren OL-Mitgliedern.
- Darunter fächern die **Bereiche** nebeneinander auf, jeweils mit Verbindungslinien zur OL. Jeder Bereich hat seine eigene Bereichsleitung: **Bereichsleiter**, **Bereichskoordinatoren** und **Bereichsoperatoren**.
- Unter jedem Bereich hängen seine **Staffeln** und **Spezialkommandos**. Bei einem Spezialkommando ist der **SK-Leiter (Kommandoleiter)** eingesetzt, dazu ggf. Stv. Kommandoleiter und Ensigns.
- Jeder Bereich ist in seiner **Bereichsfarbe** akzentuiert (als Rahmen-/Markierungsfarbe; der Text bleibt gut lesbar).
- **Nicht zugeordnete Einheiten** (Staffeln/SKs, die noch keinem Bereich zugewiesen sind) erscheinen in einem eigenen Abschnitt unten. Sobald alles unter Bereichen hängt, verschwindet dieser Abschnitt.

> Sichtbarkeit im Organigramm hängt **nur** davon ab, dass eine Einheit aktiv ist — **nicht** davon, ob sie für Warenaufträge freigeschaltet ("profit-eligible") ist. Auch eine nicht-profit-fähige, aber aktive Staffel/SK taucht unter ihrem Bereich auf und kann dort Ränge tragen.

## Bedienung

- **Aufklappen/Zuklappen:** Jeder Bereich lässt sich auf seinen Bereichsleiter einklappen und wieder ausklappen. Das kann jeder nutzen, nicht nur Admins.
- **Tastatur:** Das Organigramm ist vollständig per Tastatur bedienbar. Mit den Pfeiltasten bewegst du dich durch einen Zweig (↑/↓ zwischen gleichrangigen Einträgen, ←/→ zwischen Ebenen), mit Home/End an den Anfang bzw. das Ende.
- **Screenreader:** Jeder Zweig (OL, jeder Bereich, der Bereich für nicht zugeordnete Einheiten) ist als eigener barrierefreier Baum ausgezeichnet, mit Rang und Name pro Eintrag (oder "nicht besetzt").

## Bearbeiten — nur Admins

Das Organigramm wird direkt in der Ansicht gepflegt. Mit dem Schalter **Bearbeiten** (nur für Admins sichtbar) blendest du die Bearbeiten-Affordanzen ein und kannst Positionen besetzen, umbenennen, leeren oder entfernen.

- **Position besetzen / zuweisen:** Ein Admin setzt eine Person auf einen Rang.
- **Kommandogruppe umbenennen / entfernen:** Ein Spezialkommando kann umbenannt oder ganz entfernt werden. Beim Entfernen einer Kommandogruppe gehen auch der Stv. Kommandoleiter und die zugehörigen Ensigns mit (kaskadierend) — der Editor warnt vorher.
- **Kommandoleiter leeren ("vakant"):** Beim Spezialkommando kann nur der Kommandoleiter-Posten geleert werden, ohne die Kommandogruppe selbst zu löschen. Name, Stv. und Ensigns bleiben erhalten; später kann ein neuer Kommandoleiter zugewiesen werden.

> **Eine besetzte Position vergibt keinerlei Rechte** — sie ist eine rein organisatorische Angabe.

### Wer darf was?

| Aktion | Wer |
| --- | --- |
| Organigramm ansehen | jedes angemeldete Mitglied |
| Bereich auf-/zuklappen | jedes angemeldete Mitglied |
| Positionen besetzen, umbenennen, leeren, entfernen | nur Admin |

## Namen ohne Account ("Kein Account")

Ein Admin kann eine Position auch mit dem **Namen eines Kartell-Mitglieds besetzen, das noch keinen Basetool-Account hat**. Im Bearbeiten-Dialog wählt man dazu statt "Account wählen" die Option, einen Namen einzutragen. Solche Einträge sind im Organigramm als **"Kein Account"** markiert — sie sind kein leerer Platzhalter, vergeben aber ebenfalls keine Rechte.

Bekommt die Person später einen Account, weist ein Admin die Position einfach auf diesen Account um: Der freie Name wird im selben Vorgang ersetzt, die Position behält ihren Platz im Baum — **ohne Datenverlust**. Der umgekehrte Weg (Account → freier Name) funktioniert genauso.

## Hinweise

- **Zeiten** werden intern in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
- **Paralleles Bearbeiten:** Speichert jemand anders die gleiche Position zwischendurch, erscheint ein Konflikt-Hinweis ("bitte neu laden") — der Dialog schließt sich und das Organigramm wird frisch geladen, damit du den nächsten Versuch gegen den aktuellen Stand machst.

## Verwandte Seiten

- [Organisation](Organisation) — Staffeln, Spezialkommandos und die Bereichs-/OL-Hierarchie.
- [Administration](Administration) — wo Org-Struktur und Mitgliedschaften gepflegt werden.
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — welche Rolle was darf. Die maßgebliche Rollen-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
