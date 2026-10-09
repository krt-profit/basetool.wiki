# Benachrichtigungen

Das Basetool hat einen eingebauten Benachrichtigungs-Posteingang. Wenn etwas passiert, das dich betrifft — ein neuer Auftrag in deiner Einheit, ein Bankantrag, Interesse an einem deiner Materialbörse-Angebote, eine neue Anmeldung zur Freigabe — bekommst du eine In-App-Benachrichtigung. Der Benachrichtigungs-Posteingang spielt sich komplett **im Tool** ab: Es gibt **keine** Discord- und **keine** Browser-/Push-Benachrichtigungen, und zu Aufträgen, Einsätzen, Bank oder Materialbörse verschickt das Tool auch keine E-Mails. Zwei kontobezogene E-Mails sind technisch eingebaut — die Freigabe bzw. Ablehnung deiner Registrierung und ein Hinweis an die Admins bei einer neuen Registrierung —, sie sind derzeit aber **abgeschaltet**. Davon unabhängig kann dir die Anmeldung selbst (Keycloak) weiterhin E-Mails zur **E-Mail-Bestätigung** oder zum **Passwort-Zurücksetzen** schicken.

Jede Benachrichtigung gehört genau **dir**. Dein Posteingang ist privat — niemand sonst sieht deine Benachrichtigungen, und du siehst keine fremden. Wer eine Benachrichtigung erhält, entscheidet ein regelbasiertes System (siehe [Wann wirst du benachrichtigt?](#wann-wirst-du-benachrichtigt)).

## Die Glocke oben rechts

Auf **jeder** Seite sitzt oben rechts ein Glocken-Symbol. Solange du ungelesene Benachrichtigungen hast, zeigt die Glocke einen Zähler (ab 100 als „99+").

- **Zähler bleibt aktuell:** Trifft eine neue Benachrichtigung ein, aktualisiert sich die Glocke sofort, ohne dass du die Seite neu lädst. Bricht die Live-Verbindung einmal ab, holt die Glocke den Stand regelmäßig selbst nach (spätestens nach einer Minute) — der Zähler kann also nicht dauerhaft veralten. Du musst dafür nichts tun.
- **Abgelaufene Anmeldung:** Ist deine Anmeldung abgelaufen, versucht ein offener Tab nicht mehr fortlaufend, die Live-Verbindung neu aufzubauen. Er prüft einmal, ob du noch angemeldet bist, und führt dich dann zur Anmeldung.
- **Aufklappliste:** Ein Klick auf die Glocke öffnet eine Liste mit deinen jüngsten Benachrichtigungen; einzelne kannst du dort als gelesen markieren oder löschen.
- **Alle als gelesen markieren:** Im Kopf der Liste markierst du alle ungelesenen Benachrichtigungen auf einen Schlag als gelesen — der Zähler verschwindet.
- **Alle anzeigen:** führt zur Übersichtsseite.

## Die Übersichtsseite „Benachrichtigungen"

Über **„Alle anzeigen"** in der Glocke oder den Sidebar-Eintrag **„Benachrichtigungen"** erreichst du die vollständige Liste **deiner** Benachrichtigungen.

- **Ungelesen · Alle** — der Schalter über der Liste. Standard ist **„Ungelesen"**: gelesene Benachrichtigungen sind ausgeblendet. Deine Wahl merkt sich der Browser. Sind alle bisher geladenen gelesen, steht das dort — mit „Weitere laden" kannst du ältere nachholen.
- **Direkt zur Sache:** Benachrichtigungen zu einem Auftrag, zur Materialbörse, zu verbundenen Anwendungen, zu Lager-Umbuchungen („Mein Lager"), zu deinem Löschantrag sowie (für Admins) zu Löschanträgen und Discord-Anmeldungen sind ein **Link** auf die passende Seite. Bank-Benachrichtigungen haben keinen Link. Das Öffnen markiert die Benachrichtigung nicht als gelesen.

Außerdem kannst du:

| Aktion | Wirkung |
|:--|:--|
| **Als gelesen markieren** | Setzt genau diese Benachrichtigung auf gelesen. |
| **Alle als gelesen markieren** | Markiert alle ungelesenen auf einmal. |
| **Löschen** | Entfernt eine Benachrichtigung sofort und dauerhaft — egal ob gelesen oder ungelesen. Ohne Rückfrage. |
| **Gelesene löschen** | Löscht alle bereits gelesenen Benachrichtigungen in einem Schritt (mit Sicherheitsabfrage). Steht im Menü **„⋯"** oben rechts. |

Löschen ist jederzeit möglich und unabhängig vom automatischen Aufräumen (siehe unten). Da der Posteingang an dein Konto gebunden ist, kannst du nur deine eigenen Benachrichtigungen lesen, markieren oder löschen. Das Löschen einer **einzelnen** Benachrichtigung erfolgt ohne Bestätigungsabfrage; nur das Sammel-Aufräumen der gelesenen Benachrichtigungen fragt vorher nach.

### Automatisches Aufräumen

Damit der Posteingang nicht zuläuft, löscht das Tool regelmäßig alte Benachrichtigungen: **gelesene** 90 Tage nach dem Lesen, **ungelesene** 180 Tage nach dem Eingang (jeweils Standardwerte). Dein manuelles Löschen ist davon getrennt — du kannst eigene Benachrichtigungen jederzeit selbst entfernen.

## Wann wirst du benachrichtigt?

Wer welche Benachrichtigung bekommt, legt ein **regelbasiertes System** fest, das Admins im laufenden Betrieb konfigurieren. Eine Aktion im Tool löst ein Ereignis aus; Regeln entscheiden, welche Nutzer es erreicht.

Empfänger werden über **Selektoren** bestimmt — z. B. „eine bestimmte Person", „alle mit einer bestimmten Rolle", „die Offiziere/Leads/Logistiker der zuständigen Einheit", „die für ein Bankkonto berechtigten Bankmitarbeiter" oder „der konkrete Adressat des Ereignisses". Die Person, die die Aktion **selbst auslöst**, wird üblicherweise ausgenommen — du benachrichtigst dich nicht selbst.

Diese Auslöser sind aktuell eingebaut (die Regeln dahinter sind admin-editierbar):

| Auslöser | Wer wird benachrichtigt? |
|:--|:--|
| **Neuer Warenauftrag** angelegt | Offiziere der zuständigen Staffel bzw. Leads des zuständigen Spezialkommandos, die Logistiker dieser Einheit **und** die Admins — ohne die Person, die den Auftrag erstellt hat. Siehe [Warenauftraege](Warenauftraege). |
| **Warenauftrag vom Auftraggeber geändert** | Die **Offiziere und Leads der bearbeitenden Einheit** — ohne die Person, die geändert hat. Ausgelöst, wenn ein Mitglied der auftraggebenden Einheit einen eigenen (noch nicht gelieferten) Auftrag bearbeitet. Siehe [Warenauftraege](Warenauftraege). |
| **Bank-Buchungsantrag** angelegt | Die Bankleitung, die für das betroffene Konto berechtigten Bankmitarbeiter (über den Konto-Bezug, nicht über eine Einheit) **und** die/der **Kontoverantwortliche** des Kontos. Siehe [Kartellbank](Kartellbank). |
| **Bankantrag bestätigt oder abgelehnt** | Der **Antragsteller** **und** die/der **Kontoverantwortliche** des Kontos. Bei einer Ablehnung wird der Grund in der Benachrichtigung angezeigt. Wer den Antrag selbst gestellt oder entschieden hat, wird nicht über die eigene Aktion benachrichtigt. |
| **Interesse an einem Materialbörse-Angebot** angemeldet | Der **Anbieter** des Angebots — sobald ein Mitglied Interesse an einem seiner Angebote anmeldet, samt Name des Interessenten und Material. Da sich niemand in ein eigenes Angebot eintragen kann, betrifft es nie das eigene. Ein erneutes Anmelden nach einem Zurückziehen löst eine frische Benachrichtigung aus; ein doppeltes Anmelden nicht. Siehe [Materialbörse](Materialboerse). |
| **„Ich kann liefern"** bei einem Materialbörse-Gesuch | Der **Suchende** — samt Name des Lieferanten und gesuchtem Material bzw. Item. Siehe [Materialbörse](Materialboerse). |
| **Neue Anmeldung wartet auf Freigabe** | Alle **Admins** (siehe unten). |
| **Löschantrag** gestellt | Alle **Admins** — mit dem Namen des Mitglieds, damit sie den Antrag bearbeiten können. Siehe [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz). |
| **Löschantrag abgelehnt** | Das **Mitglied**, das ihn gestellt hat — mit dem Hinweis, wo es die Begründung findet. |
| **Neue Anwendung verbunden** | Das **Mitglied**, mit dessen Konto sich eine neue Installation einer Anwendung (z. B. VerseKit) verbunden hat — mit dem Namen der Anwendung, damit dir eine Verbindung auffällt, die du nicht selbst hergestellt hast. Unter [Verbundene Anwendungen](Verbundene-Anwendungen) ist die neue Installation mit „Neu" markiert, bis du dort auf „Gesehen" klickst oder diese Benachrichtigung liest – das Öffnen der Seite allein reicht nicht. |
| **Änderungen einer Anwendung zurückgenommen** | Jedes **Mitglied**, bei dem die Administration die Änderungen einer Anwendung zurückgenommen hat — einmal je Lauf, mit dem Namen der Anwendung und der Zahl der zurückgesetzten Einträge. Siehe [Verbundene Anwendungen](Verbundene-Anwendungen#änderungen-zurücknehmen). |
| **Lager-Umbuchung auf dich** | Das **Mitglied**, auf das jemand anderes Bestand umgebucht hat — mit dem Namen der umbuchenden Person und je Posten Menge, Material, Qualität und Ziel-Ort (z. B. „12 SCU Quantanium (Q800) in Area18"). Eine Sammel-Umbuchung ergibt **eine** Benachrichtigung mit allen Posten. Siehe [Lager](Lager#benachrichtigung-bei-umbuchungen). |
| **Lager-Umbuchung aus deinem Lager** | Das **Mitglied**, dessen Bestand **jemand anderes** (z. B. ein Logistiker) auf ein anderes Mitglied umgebucht hat — mit dem Namen der umbuchenden Person, dem neuen Besitzer und je Posten Menge, Material, Qualität und dem Ort, von dem umgebucht wurde. Buchst du selbst um, bekommst du keine Benachrichtigung. |

| **Bank-Buchungsantrag vom Antragsteller geändert** | Dieselben Empfänger wie beim Anlegen — Bankleitung, berechtigte Bankmitarbeiter und Kontoverantwortliche — ohne den Antragsteller. Die alte Benachrichtigung zu diesem Antrag wird dabei durch die neue mit dem geänderten Betrag ersetzt. Siehe [Kartellbank](Kartellbank). |
| **Neu für ein Bankkonto verantwortlich** | Die Person, die neu **Kontoverantwortliche/r** geworden ist (z. B. durch eine neue Staffelleitung) — mit der Kontonummer und der Zahl der Anträge, die auf ihre Freigabe warten. Die Hinweise zu offenen Anträgen des Kontos wandern dabei zu ihr. Siehe [Kartellbank](Kartellbank). |

Welche Auslöser konkret aktiv sind, hängt von den vorkonfigurierten und von Admins gepflegten Regeln ab.

### Erledigte Hinweise verschwinden von selbst

Manche Benachrichtigungen fordern zum Handeln auf. Ist die Sache erledigt, entfernt das Tool sie aus **allen** Posteingängen, in denen sie noch liegen:

- **Neue Anmeldung wartet auf Freigabe** — sobald ein Admin die Anmeldung freigibt oder ablehnt oder sie gelöscht wird (auch wenn sie mit einem bestehenden Konto verknüpft wird). Die anderen Admins müssen also nicht mehr nachsehen, ob sie schon erledigt ist.
- **Neuer Warenauftrag** und **Warenauftrag vom Auftraggeber geändert** — sobald der Auftrag abgeschlossen, abgelehnt oder gelöscht ist.
- **Bank-Buchungsantrag angelegt/geändert** — sobald der Antrag bestätigt, abgelehnt oder zurückgezogen ist.
- **Löschantrag gestellt** — sobald der Antrag abgelehnt, zurückgezogen oder ausgeführt ist.

> **Hinweis für Offiziere:** Offiziersstatus stammt aus deiner Keycloak-Rolle und wird ins Tool gespiegelt. Wirst du frisch zum Offizier befördert, wirst du erst nach dem nächsten Rollen-Abgleich (bis zu 5 Minuten) zum Empfänger der entsprechenden Regeln.

## Discord-Anmeldungen (für Admins)

Reicht sich jemand neu über Discord — oder per Benutzername/Passwort — an und wartet auf Freigabe, werden **alle Admins** über eine **In-App-Benachrichtigung** informiert, damit die Anmeldung nicht liegen bleibt. Eine zusätzliche Hinweis-E-Mail an jeden Admin mit hinterlegter Adresse ist eingebaut, derzeit aber abgeschaltet (siehe oben). Die Freigabe selbst läuft über den Admin-Bereich — siehe [Discord-Anmeldung](Discord-Anmeldung) und [Administration](Administration).

## Regeln verwalten (Admins)

Admins konfigurieren die Empfänger-Regeln unter Administration → *System & Daten* → **„Benachrichtigungsregeln"**. Dort lassen sich Regeln anlegen, bearbeiten, aktivieren/deaktivieren und löschen, jeweils mit einem Editor für die Selektoren (welche Personen/Rollen/Einheiten eine Regel adressiert). Die Regelverwaltung ist Admin-only. Mehr dazu unter [Administration](Administration).

### Die Regel-Liste

Oben auf der Seite siehst du zuerst eine Tabelle **„Vorhandene Regeln"** mit allen bereits angelegten Regeln. Pro Regel zeigt sie:

| Spalte | Inhalt |
|:--|:--|
| **Ereignis** | Der Auslöser, auf den die Regel reagiert, im Klartext (z. B. „Buchungsantrag gestellt"). |
| **Benachrichtigungstyp** | Welche Art Benachrichtigung beim Auslösen erzeugt wird, ebenfalls im Klartext. |
| **Aktiv** | Häkchen, wenn die Regel aktiv ist, sonst ein Strich. |
| **Empfänger-Selektoren** | Wie viele Selektoren die Regel hat (reine Anzahl). |
| **Beschreibung** | Der frei vergebene Text zur Regel. |
| **Aktion** | Buttons zum Bearbeiten und Löschen. |

Ein Klick auf **Bearbeiten** füllt das Formular darunter mit allen Werten der Regel vor — Ereignis, Typ, Beschreibung, die Schalter und sämtliche Selektoren —, sodass du sie direkt anpassen kannst. Das gilt für **jede** Regel, auch für die vorkonfigurierten (Bank, Materialbörse, Kontolöschung): Du kannst sie ändern oder einfach nur deaktivieren. **Löschen** entfernt die Regel nach einer Rückfrage. Nach dem Speichern oder Löschen aktualisiert sich die Tabelle sofort, ohne dass die Seite neu lädt. Nach dem Speichern steht das Formular wieder auf „Regel anlegen"; löschst du eine andere Regel als die, die du gerade bearbeitest, bleiben deine Eingaben stehen. Ist noch keine Regel angelegt, steht stattdessen ein Hinweis in der Tabelle.

### Der Regel-Editor

Unter der Liste sitzt das Formular **„Regel anlegen"** (beim Bearbeiten vorbefüllt). Es hat diese Felder:

- **Ereignis** — Auswahlliste des Auslösers, auf den die Regel hört. Sie enthält alle vierzehn Ereignisse des Tools: Aufträge, Buchungsanträge der Bank, Discord-Registrierung, Materialbörse, Kontolöschung, neue verbundene Anwendungen und von der Administration zurückgenommene Änderungen einer Anwendung.
- **Benachrichtigungstyp** — Auswahlliste, welche Benachrichtigung beim Auslösen erstellt wird. Bei den Buchungsanträgen gibt es je eine Fassung für die antragstellende Person und eine für die Kontoverantwortlichen.
- **Beschreibung** — kurzer Freitext, der die Regel in der Liste erklärt.
- **Aktiv** — Schalter, der die Regel scharfschaltet oder pausiert, ohne sie zu löschen.
- **Ersteller ausnehmen** — Schalter, der die auslösende Person aus den Empfängern herausnimmt (du benachrichtigst dich nicht selbst). Standardmäßig an.

Darunter pflegst du die **Empfänger-Selektoren**: Mit **„Selektor hinzufügen"** legst du eine neue Zeile an, **„Entfernen"** löscht eine. Alle Selektoren einer Regel werden zusammengeführt — wer von mindestens einem getroffen wird, erhält die Benachrichtigung (Doppelte werden entfernt). Pro Selektor wählst du zunächst eine **Art**; je nach Art erscheinen die passenden Folgefelder. Alle Auswahllisten zeigen Klartext, keine technischen Namen:

| Art des Selektors | Wen sie adressiert |
|:--|:--|
| **Org-relative Rolle** | Eine Rolle innerhalb der Einheit, die am Ereignis hängt: Offizier, Lead (SK-Leiter), Logistiker oder Einsatz-Manager. Zusätzlich wählst du die **Kontext-Einheit** — die verantwortliche oder die anfragende Einheit des Vorgangs. |
| **Feste Rolle** | Alle Träger einer globalen Rolle, unabhängig von der Einheit (Admin, Offizier, KRT-Mitglied, Bankmitarbeiter, Bankleitung). Die Auswahl kennt nur Rollen, die es wirklich gibt — eine Regel auf eine gelöschte Rolle erreicht für immer niemanden und sagt es nicht. |
| **Bestimmter Nutzer** | Genau eine Person, ausgewählt über die Nutzersuche im Feld „Benutzer". |
| **Kontoberechtigte** | Die für das betroffene Bankkonto berechtigten Bankmitarbeiter. |
| **Kontoverantwortliche** | Die/der Kontoverantwortliche des betroffenen Bankkontos (Staffelleiter, SK-Leiter, Bereichsleiter bzw. OL-Mitglieder — je nach Kontoart). |
| **Ereignis-Adressat** | Die eine Person, an die sich das Ereignis konkret richtet (z. B. der antragstellende Offizier/Lead, dessen Bankantrag entschieden wurde, oder der Anbieter, an dessen Materialbörse-Angebot jemand Interesse angemeldet hat). |

Die letzten drei Arten brauchen keine weiteren Angaben — wer gemeint ist, ergibt sich aus dem Ereignis, und die Zeile sagt das auch. Sie wirken deshalb nur bei Ereignissen, die ein Bankkonto bzw. eine angesprochene Person mitbringen (Buchungsanträge, Materialbörse, Kontolöschung, verbundene Anwendungen); an einer Auftrags-Regel treffen sie niemanden.

Mit **Speichern** sicherst du die Regel, **Abbrechen** verwirft die Eingaben.

| Wer | Eigener Posteingang lesen/aufräumen | Benachrichtigungs-Regeln verwalten |
|:--|:-:|:-:|
| Jedes Mitglied | ✅ | ❌ |
| Admin | ✅ | ✅ |

Die maßgebliche Rechte-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Gut zu wissen

- **Sprache:** Benachrichtigungen werden nicht in einer festen Sprache gespeichert, sondern erst beim Anzeigen in deine Sprache übersetzt.
- **Zeiten:** Zeitpunkte werden intern in UTC gespeichert und in deiner lokalen Zeit angezeigt.
- **Quelle gelöscht?** Eine Benachrichtigung bleibt lesbar, auch wenn das ursprüngliche Objekt (z. B. der Auftrag) später entfernt wurde.

## Verwandte Seiten

- [Warenauftraege](Warenauftraege) — löst die Standard-Auftragsbenachrichtigung aus
- [Kartellbank](Kartellbank) — Antrags- und Kontobenachrichtigungen
- [Materialboerse](Materialboerse) — benachrichtigt den Anbieter bei neuem Interesse
- [Discord-Anmeldung](Discord-Anmeldung) — neue Anmeldungen zur Freigabe
- [Administration](Administration) — Regelverwaltung
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — wer welche Rolle hat
