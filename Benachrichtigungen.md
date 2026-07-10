# Benachrichtigungen

Das Basetool hat einen eingebauten Benachrichtigungs-Posteingang. Wenn etwas passiert, das dich betrifft — ein neuer Auftrag in deiner Einheit, ein Bankantrag, Interesse an einem deiner Materialbörse-Angebote, eine neue Discord-Anmeldung — bekommst du eine In-App-Benachrichtigung. Der Benachrichtigungs-Posteingang spielt sich komplett **im Tool** ab — es gibt keine Discord- oder Browser-Push-Benachrichtigungen. Rund um die Kontofreigabe verschickt das Tool zusätzlich zwei gezielte **E-Mails**: an neue Nutzer, sobald ihre Registrierung freigegeben oder abgelehnt wird, und an alle Admins, sobald eine neue Registrierung auf Freigabe wartet (siehe [Discord-Anmeldungen (für Admins)](#discord-anmeldungen-für-admins)). Diese beiden E-Mails setzen einen serverseitig eingerichteten Mailserver voraus; ohne ihn entfallen sie lautlos, während die In-App-Benachrichtigungen unverändert kommen.

Jede Benachrichtigung gehört genau **dir**. Dein Posteingang ist privat — niemand sonst sieht deine Benachrichtigungen, und du siehst keine fremden. Wer eine Benachrichtigung erhält, entscheidet ein regelbasiertes System (siehe [Wann wirst du benachrichtigt?](#wann-wirst-du-benachrichtigt)).

## Die Glocke oben rechts

Auf **jeder** angemeldeten Seite sitzt oben rechts ein Glocken-Symbol. Solange du ungelesene Benachrichtigungen hast, zeigt die Glocke einen Zähler/eine Markierung.

- **Zähler bleibt aktuell:** Der ungelesene Zähler wird im Hintergrund regelmäßig nachgeladen (Polling) und nach jeder Aktion frisch vom Server geholt — er kann also nicht veralten. Zusätzlich gibt es eine Echtzeit-Push-Schicht (Server-Sent Events): Trifft eine neue Benachrichtigung ein, aktualisiert sich die Glocke sofort. Der Push ist „best effort"; das regelmäßige Nachladen ist der garantierte Rückfall, falls der Live-Stream einmal nicht durchkommt.
- **Adaptiver Takt:** Das Nachladen passt sich selbst an. Solange der Live-Stream steht, fragt die Glocke nur im langsamen Takt nach — der Push erledigt die Echtzeit-Anzeige. Bricht der Stream ab oder bleibt er unbemerkt stehen (verbunden, aber ohne Lebenszeichen), schaltet die Glocke von selbst wieder auf den schnellen Takt, bis die Verbindung wieder trägt. Du musst dafür nichts tun; neue Benachrichtigungen erscheinen in beiden Fällen weiterhin in Echtzeit.
- **Dropdown:** Ein Klick auf die Glocke öffnet ein Dropdown mit deinen jüngsten Benachrichtigungen. Die Liste wird erst beim Öffnen geladen.
- **Alle als gelesen markieren:** Im Dropdown kannst du alle ungelesenen Benachrichtigungen auf einen Schlag als gelesen markieren — der Zähler verschwindet.

## Die Übersichtsseite `/notifications`

Über die Glocke (bzw. direkt unter `/notifications`) erreichst du die vollständige Liste **deiner** Benachrichtigungen. Hier kannst du:

| Aktion | Wirkung |
|:--|:--|
| **Einzelne als gelesen markieren** | Setzt genau diese Benachrichtigung auf gelesen. |
| **Alle als gelesen markieren** | Markiert alle ungelesenen auf einmal. |
| **Einzelne löschen** | Entfernt eine Benachrichtigung sofort und dauerhaft — egal ob gelesen oder ungelesen. Ohne Rückfrage. |
| **Gelesene aufräumen** | Löscht alle bereits gelesenen Benachrichtigungen in einem Schritt (mit Sicherheitsabfrage). |

Löschen ist jederzeit möglich und unabhängig vom automatischen Aufräumen (siehe unten). Da der Posteingang an dein Konto gebunden ist, kannst du nur deine eigenen Benachrichtigungen lesen, markieren oder löschen. Das Löschen einer **einzelnen** Benachrichtigung erfolgt ohne Bestätigungsabfrage; nur das Sammel-Aufräumen der gelesenen Benachrichtigungen fragt vorher nach.

### Automatisches Aufräumen (~90 Tage)

Damit der Posteingang nicht zuläuft, löscht ein geplanter Hintergrundlauf **gelesene** Benachrichtigungen, die älter als der konfigurierte Höchstwert sind (Standard: **90 Tage**). **Ungelesene** Benachrichtigungen bleiben erhalten, egal wie alt. Dein manuelles Löschen ist davon getrennt — du kannst eigene Benachrichtigungen jederzeit selbst entfernen.

## Wann wirst du benachrichtigt?

Wer welche Benachrichtigung bekommt, legt ein **regelbasiertes System** fest, das Admins zur Laufzeit konfigurieren. Eine Aktion im Tool löst ein Ereignis aus; Regeln entscheiden, welche Nutzer es erreicht. So lässt sich ein neuer Auslöser ergänzen, ohne dass am Code geschraubt werden muss.

Empfänger werden über **Selektoren** bestimmt — z. B. „eine bestimmte Person", „alle mit einer bestimmten Rolle", „die Offiziere/Leads/Logistiker der zuständigen Einheit", „die für ein Bankkonto berechtigten Bankmitarbeiter" oder „der konkrete Adressat des Ereignisses". Die Person, die die Aktion **selbst auslöst**, wird üblicherweise ausgenommen — du benachrichtigst dich nicht selbst.

Diese Auslöser sind aktuell eingebaut (die Regeln dahinter sind admin-editierbar):

| Auslöser | Wer wird benachrichtigt? |
|:--|:--|
| **Neuer Warenauftrag** angelegt | Offiziere der zuständigen Staffel bzw. Leads des zuständigen Spezialkommandos, die Logistiker dieser Einheit **und** die Admins — ohne die Person, die den Auftrag erstellt hat. Siehe [Warenauftraege](Warenauftraege). |
| **Warenauftrag vom Auftraggeber geändert** | Die **Offiziere und Leads der bearbeitenden Einheit** — ohne die Person, die geändert hat. Ausgelöst, wenn ein Mitglied der auftraggebenden Einheit einen eigenen (noch nicht gelieferten) Auftrag bearbeitet. Siehe [Warenauftraege](Warenauftraege). |
| **Bank-Buchungsantrag** angelegt | Die Bankleitung, die für das betroffene Konto berechtigten Bankmitarbeiter (über den Konto-Bezug, nicht über eine Einheit) **und** die/der **Kontoverantwortliche** des Kontos. Siehe [Kartellbank](Kartellbank). |
| **Bankantrag bestätigt oder abgelehnt** | Der **Antragsteller** **und** die/der **Kontoverantwortliche** des Kontos. Bei einer Ablehnung wird der Grund in der Benachrichtigung angezeigt. Wer den Antrag selbst gestellt oder entschieden hat, wird nicht über die eigene Aktion benachrichtigt. |
| **Interesse an einem Materialbörse-Angebot** angemeldet | Der **Anbieter** des Angebots — sobald ein Mitglied Interesse an einem seiner Angebote anmeldet, samt Name des Interessenten und Material. Da sich niemand in ein eigenes Angebot eintragen kann, betrifft es nie das eigene. Ein erneutes Anmelden nach einem Zurückziehen löst eine frische Benachrichtigung aus; ein doppeltes Anmelden nicht. Siehe [Materialboerse](Materialboerse). |

Außerdem informiert das System über kontorelevante Vorgänge (z. B. Kontofreigaben), für die ebenfalls die Bank-Selektoren greifen. Welche Auslöser konkret aktiv sind, hängt von den geseedeten und admin-gepflegten Regeln ab — bei Abweichungen zählt immer der Code.

> **Hinweis für Offiziere:** Offiziersstatus stammt aus deiner Keycloak-Rolle und wird ins Tool gespiegelt. Wirst du frisch zum Offizier befördert, wirst du erst nach dem nächsten Rollen-Abgleich (bis zu 5 Minuten) zum Empfänger der entsprechenden Regeln.

## Discord-Anmeldungen (für Admins)

Reicht sich jemand neu über Discord — oder per Benutzername/Passwort — an und wartet auf Freigabe, werden **alle Admins** informiert, damit die Anmeldung nicht liegen bleibt: über eine **In-App-Benachrichtigung** und zusätzlich per **E-Mail** an jeden Admin mit hinterlegter Adresse. So bekommst du eine offene Freigabe auch mit, wenn du gerade nicht im Tool angemeldet bist. Der E-Mail-Versand ist „best effort" und setzt einen konfigurierten Mailserver voraus — steht keiner bereit, entfällt die Mail lautlos, die In-App-Benachrichtigung kommt trotzdem. Die Freigabe selbst läuft über den Admin-Bereich — siehe [Discord-Anmeldung](Discord-Anmeldung) und [Administration](Administration).

## Regeln verwalten (Admins)

Admins konfigurieren die Empfänger-Regeln zur Laufzeit unter **`/admin/notification-rules`** („Notification rules"). Dort lassen sich Regeln anlegen, bearbeiten, aktivieren/deaktivieren und löschen, jeweils mit einem Editor für die Selektoren (welche Personen/Rollen/Einheiten eine Regel adressiert). Die Regelverwaltung ist Admin-only. Mehr dazu unter [Administration](Administration).

### Die Regel-Liste

Oben auf der Seite siehst du zuerst eine Tabelle **„Vorhandene Regeln"** mit allen bereits angelegten Regeln. Pro Regel zeigt sie:

| Spalte | Inhalt |
|:--|:--|
| **Ereignis** | Der Auslöser, auf den die Regel reagiert. |
| **Benachrichtigungstyp** | Welche Art Benachrichtigung beim Auslösen erzeugt wird. |
| **Aktiv** | Häkchen, wenn die Regel aktiv ist, sonst ein Strich. |
| **Empfänger-Selektoren** | Wie viele Selektoren die Regel hat (reine Anzahl). |
| **Beschreibung** | Der frei vergebene Text zur Regel. |
| **Aktion** | Buttons zum Bearbeiten und Löschen. |

Ein Klick auf **Bearbeiten** füllt das Formular darunter mit allen Werten der Regel vor — Ereignis, Typ, Beschreibung, die Schalter und sämtliche Selektoren —, sodass du sie direkt anpassen kannst. **Löschen** entfernt die Regel nach einer Rückfrage. Ist noch keine Regel angelegt, steht stattdessen ein Hinweis in der Tabelle.

### Der Regel-Editor

Unter der Liste sitzt das Formular **„Regel anlegen"** (beim Bearbeiten vorbefüllt). Es hat diese Felder:

- **Ereignis** — Auswahlliste des Auslösers, auf den die Regel hört (z. B. neuer Warenauftrag oder ein Bank-Antrag).
- **Benachrichtigungstyp** — Auswahlliste, welche Benachrichtigung beim Auslösen erstellt wird.
- **Beschreibung** — kurzer Freitext, der die Regel in der Liste erklärt.
- **Aktiv** — Schalter, der die Regel scharfschaltet oder pausiert, ohne sie zu löschen.
- **Ersteller ausnehmen** — Schalter, der die auslösende Person aus den Empfängern herausnimmt (du benachrichtigst dich nicht selbst). Standardmäßig an.

Darunter pflegst du die **Empfänger-Selektoren**: Mit **„Selektor hinzufügen"** legst du eine neue Zeile an, **„Entfernen"** löscht eine. Alle Selektoren einer Regel werden zusammengeführt — wer von mindestens einem getroffen wird, erhält die Benachrichtigung (Doppelte werden entfernt). Pro Selektor wählst du zunächst eine **Art**; je nach Art erscheinen die passenden Folgefelder:

| Art des Selektors | Wen sie adressiert |
|:--|:--|
| **Org-relative Rolle** | Eine Rolle innerhalb der Einheit, die am Ereignis hängt: **Offizier**, **Lead**, **Logistiker** oder **Einsatz-Manager**. Zusätzlich wählst du die **Kontext-Einheit** — die *verantwortliche* oder die *anfragende* Einheit des Vorgangs. |
| **Feste Rolle** | Alle Träger einer globalen Rolle, unabhängig von der Einheit (z. B. Admin, Offizier, KRT-Mitglied, Bankmitarbeiter, Bankleitung, Gast). |
| **Bestimmter Nutzer** | Genau eine Person, angegeben über ihre Benutzer-ID. |
| **Kontoberechtigte** | Die für das betroffene Bankkonto berechtigten Bankmitarbeiter. Welches Konto gemeint ist, ergibt sich aus dem Ereignis — du musst hier nichts weiter angeben. |
| **Kontoverantwortliche** | Die/der Kontoverantwortliche des betroffenen Bankkontos (Staffelleiter, SK-Leiter, Bereichsleiter, OL-Mitglieder bzw. Profit-Bereichsleiter — je nach Kontoart). Auch das Konto kommt aus dem Ereignis. |
| **Ereignis-Adressat** | Die eine Person, an die sich das Ereignis konkret richtet (z. B. der antragstellende Offizier/Lead, dessen Bankantrag entschieden wurde, oder der Anbieter, an dessen Materialbörse-Angebot jemand Interesse angemeldet hat). Auch das kommt aus dem Ereignis selbst. |

Mit **Speichern** sicherst du die Regel, **Abbrechen** verwirft die Eingaben.

| Wer | Eigener Posteingang lesen/aufräumen | Benachrichtigungs-Regeln verwalten |
|:--|:-:|:-:|
| Jede angemeldete Person | ✅ | ❌ |
| Admin | ✅ | ✅ |

Die maßgebliche Rechte-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Gut zu wissen

- **Sprache:** Benachrichtigungen werden nicht in einer festen Sprache gespeichert, sondern erst beim Anzeigen in deine Sprache übersetzt.
- **Zeiten:** Zeitpunkte werden intern in UTC gespeichert und in lokaler Zeit (Europe/Berlin) angezeigt.
- **Quelle gelöscht?** Eine Benachrichtigung bleibt lesbar, auch wenn das ursprüngliche Objekt (z. B. der Auftrag) später entfernt wurde.

## Verwandte Seiten

- [Warenauftraege](Warenauftraege) — löst die Standard-Auftragsbenachrichtigung aus
- [Kartellbank](Kartellbank) — Antrags- und Kontobenachrichtigungen
- [Materialboerse](Materialboerse) — benachrichtigt den Anbieter bei neuem Interesse
- [Discord-Anmeldung](Discord-Anmeldung) — neue Anmeldungen zur Freigabe
- [Administration](Administration) — Regelverwaltung
- [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen) — wer welche Rolle hat
