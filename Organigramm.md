# Organigramm

Das Organigramm (Menü → *Staffel* → **Organisation** → Reiter **Organigramm**) zeigt die echte Struktur unserer Organisation: oben die **Organisationsleitung (OL)**, darunter die **Bereiche** (jeweils in ihrer Bereichsfarbe) und in jedem Bereich seine **Staffeln und Spezialkommandos** mit ihren Funktionsrängen.

Das Organigramm ist rein **beschreibend**: Es hält fest, wer welchen Funktionsrang trägt — es vergibt **keine Rechte**. Berechtigungen kommen ausschließlich aus dem Rollenmodell und den Mitgliedschaften (siehe [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen)). Genau deshalb ist die Ansicht nicht an die aktive Org-Einheit gebunden, sondern für jedes Mitglied vollständig lesbar.

Der [Schnellzugriff](Schnellzugriff) führt dich direkt hierher: Ein Treffer für eine **Org-Einheit** oder ein **Mitglied** öffnet das Organigramm und hebt die Einheit bzw. die Person hervor und scrollt dorthin. Gefunden werden nur Personen, die das Organigramm dir auch zeigt.

## Was du siehst

- **Organisationsleitung (OL)** als oberste Ebene. Ganz oben — direkt unter der OL-Kachel — steht der **Grand Admiral** (falls besetzt), darunter fächern die übrigen **OL-Mitglieder** nebeneinander auf.
- Darunter fächern die **Bereiche** nebeneinander auf, jeweils mit Verbindungslinien zur OL. Jeder Bereich hat seine eigene Bereichsleitung: ganz oben der **Bereichsleiter**, darunter die **Bereichskoordinatoren** nebeneinander in einer Reihe, darunter die **Bereichsoperatoren** — ebenfalls nebeneinander. Gleichrangige stehen also immer auf einer Höhe; eine Reihe ohne Besetzung wird gar nicht erst gezeichnet.
- Unter jedem Bereich hängen seine **Staffeln** und **Spezialkommandos**. Jede Staffel erscheint als eigene **Einheitsbox** (Kürzel + Name), darunter ihr **Staffelleiter**.
- Unter einem Staffelleiter können **Kommandogruppen** hängen — jede mit ihrem **Kommandoleiter**, darunter ggf. ein **Stellvertretender Kommandoleiter** und mehrere **Ensigns**. Eine Kommandogruppe trägt entweder einen eigenen Namen oder ist mit **„Ohne Namen"** gekennzeichnet. Ensigns und Stellvertretende Kommandoleiter können auch **direkt** an der Staffel hängen, also ohne Kommandogruppe. Ein Kommandoleiter ohne Kommandogruppe erscheint mit einem eigenen Kommando „Ohne Namen".
- Ein **Spezialkommando (SK)** erscheint ebenfalls als Einheitsbox, darunter sein bzw. seine **SK-Leiter** (bis zu zwei nebeneinander).
- Jeder Bereich ist in seiner **Bereichsfarbe** akzentuiert (als Rahmen-/Markierungsfarbe; der Text bleibt gut lesbar).
- **Nicht zugeordnete Einheiten** (Staffeln/SKs, die noch keinem Bereich zugewiesen sind) erscheinen in einem eigenen Abschnitt unten. Sobald alles unter Bereichen hängt, verschwindet dieser Abschnitt.

### Sitzarten auf einen Blick

Pro Eintrag steht der **Funktionsrang** und der **Name** der Person — oder, wenn die Position offen ist, **„Nicht besetzt"**. Diese Sitzarten gibt es:

| Ebene | Sitzart(en) |
| --- | --- |
| Organisationsleitung | Grand Admiral (höchstens einer, ganz oben), OL-Mitglied |
| Bereich | Bereichsleiter, Bereichskoordinator, Bereichsoperator |
| Staffel | Staffelleiter; darunter Kommandogruppe(n) mit Kommandoleiter, Stellvertretender Kommandoleiter und Ensigns; zusätzlich direkte Stellvertreter und Ensigns an der Staffel |
| Spezialkommando | ein oder zwei SK-Leiter |

Ob ein Name zu einem Account gehört oder als Freitext ohne Account eingetragen ist, zeigt die Ansicht nicht an, damit sie ruhig bleibt.

> Sichtbarkeit im Organigramm hängt **nur** davon ab, dass eine Einheit aktiv ist — **nicht** davon, ob sie für Warenaufträge freigeschaltet ("profit-eligible") ist. Auch eine nicht-profit-fähige, aber aktive Staffel/SK taucht unter ihrem Bereich auf und kann dort Ränge tragen.

## Grand Admiral

Ganz oben in der Organisationsleitung — direkt unter der OL-Kachel und über den übrigen OL-Mitgliedern — steht der **Grand Admiral**. Es gibt immer **höchstens einen**.

- **Rechte:** Der Grand Admiral hat **exakt die Rechte eines OL-Mitglieds** — der Posten ist ein Titel, kein eigenes Rechtemodell.
- **Mit Account (über Leitung):** Der Grand Admiral wird auf der Seite [Leitung](Leitung) aus den OL-Mitgliedern ernannt. Wer noch kein OL-Mitglied ist, wird dabei automatisch eines; beim Entfernen bleibt die Person ein normales OL-Mitglied.
- **Als Freitext-Name (im Organigramm):** Wie bei den anderen Posten kann der Grand Admiral auch als **Freitext-Name** für ein Mitglied ohne Account eingetragen sein. Ein Freitext-Grand-Admiral vergibt, wie jeder Freitext-Eintrag, **keine Rechte**.
- **Entweder/oder:** Account und Freitext schließen sich aus. Wird ein Account-Grand-Admiral ernannt, verschwindet ein etwaiger Freitext-Eintrag automatisch.

## Bedienung

- **Aufklappen/Zuklappen:** Jeder Bereich lässt sich auf seinen Bereichsleiter einklappen und wieder ausklappen. Das kann jeder nutzen.
- **Tastatur:** Das Organigramm ist vollständig per Tastatur bedienbar. Mit den Pfeiltasten bewegst du dich durch einen Zweig (↑/↓ zwischen gleichrangigen Einträgen, ←/→ zwischen Ebenen), mit Home/End an den Anfang bzw. das Ende.
- **Screenreader:** Jeder Zweig (OL, jeder Bereich, der Bereich für nicht zugeordnete Einheiten) ist als eigener barrierefreier Baum ausgezeichnet, mit Rang und Name pro Eintrag (oder "nicht besetzt").

## Kontogebundene Sitze kommen aus der Leitung

Kontogebundene Sitze — also Positionen, die mit einem echten Basetool-Account besetzt sind — werden **nicht mehr von Hand im Organigramm gesetzt**. Sie entstehen ausschließlich über die Seite [Leitung](Leitung) (Menü → *Staffel* → *Organisation* → Reiter *Leitung*), wo Bereichsleiter, Staffelleiter und die Organisationsleitung ihre Führungsränge vergeben. Wird dort ein Bereichs-, Staffel-, Kommando- oder SK-Führungsrang vergeben, geändert oder entzogen, **spiegelt sich das in derselben Aktion automatisch ins Organigramm** — so kann es keine Abweichung zwischen Rang und Diagramm geben.

Im Organigramm erscheinen solche Sitze deshalb **nur lesend**. Sie lassen sich hier nicht besetzen, umbenennen oder leeren — das geht alles über die Seite Leitung. Auch eine über die Seite Leitung angelegte **Kommandogruppe** ist im Organigramm komplett schreibgeschützt: kein Umbenennen, Entfernen, Leiter-Zuweisen oder Hinzufügen von Stellvertreter/Ensign; ihre Mitglieder werden ausschließlich dort verwaltet.

> **Ein besetzter Sitz vergibt keinerlei Rechte** — er ist eine rein organisatorische Angabe.

## Wer darf was?

| Aktion | Wer |
| --- | --- |
| Organigramm ansehen | jedes Mitglied |
| Bereich auf-/zuklappen | jedes Mitglied |
| Kontogebundene Sitze vergeben | über die Seite Leitung (Bereichs-/Staffelleiter, OL) |

## Namen ohne Account

Eine Position kann auch mit dem **Namen eines Kartell-Mitglieds besetzt sein, das noch keinen Basetool-Account hat**. Solche Freitext-Einträge sind kein leerer Platzhalter, vergeben aber ebenfalls keine Rechte; kontogebundene Sitze kommen aus der Leitung (siehe oben).

Bekommt die Person später einen Account, vergibt man den entsprechenden Führungsrang auf der Seite Leitung — der kontogebundene Sitz erscheint dann automatisch im Organigramm (gespiegelt von der Seite Leitung). Trägt derselbe Posten bereits einen **gleichnamigen Freitext-Eintrag**, wird dieser dabei **automatisch übernommen** (aus dem Freitext-Namen wird der kontogebundene Sitz) — es entsteht keine Dublette, und niemand muss den alten Freitext-Eintrag von Hand löschen.

## Hinweise

- **Live-Aktualisierung:** Ändert jemand eine Position oder wird eine Einheit umgehängt, aktualisiert sich dein offenes Organigramm **ohne Neuladen**. Das gilt für alle Betrachter.

## Verwandte Seiten

- [Organisation](Organisation) — Staffeln, Spezialkommandos und die Bereichs-/OL-Hierarchie.
- [Leitung](Leitung) — wo kontogebundene Führungsränge (inkl. Kommandogruppen) vergeben werden, die ins Organigramm gespiegelt werden.
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — welche Rolle was darf. Die maßgebliche Rollen-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
