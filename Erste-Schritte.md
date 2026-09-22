# Erste Schritte

## Anmeldung (SSO via Keycloak)

Die App hat kein eigenes Passwort-Login. Klick in der Sidebar auf **Login** — du landest auf der Keycloak-Anmeldeseite im KRT-Look und meldest dich dort mit deinem persönlichen Account an. Danach wirst du zurück auf die App geleitet.

- **Erste Anmeldung?** Falls dein Account noch nicht in Keycloak liegt, wende dich an einen Admin.
- **Freigabe nötig:** Neu angelegte Accounts ohne Admin-Rechte durchlaufen eine einmalige **Admin-Freigabe** und sehen bis dahin die Seite „Freigabe ausstehend". Das betrifft auch [Discord-Anmeldungen](Discord-Anmeldung); bestehende Accounts bleiben aktiv.
- **Session abgelaufen?** Die App versucht einen stillen Re-Login (`prompt=none`). Wenn das fehlschlägt, siehst du wieder den Login-Screen — einfach erneut anmelden.
- **Höchstens zwei Sitzungen gleichzeitig:** Pro Account darfst du an zwei Geräten parallel angemeldet sein (z. B. Desktop und Handy). Meldest du dich an einem dritten Gerät an, wird deine **älteste** Sitzung verdrängt — die neue Anmeldung wird also nie abgewiesen, sondern verdrängt einfach die am längsten zurückliegende.
- **Verdächtige URLs (z. B. `/wp-admin/`)** beantwortet die App direkt mit 404 — das ist Bot-Schutz und kein Defekt.

### Anmeldung mit Discord

Zusätzlich zum Passwort-Login kannst du dich **mit Discord** anmelden — aber nur, wer im **das-kartell**-Discord ist und dort die Rolle **„KRT-Mitglied"** trägt. In der Sidebar findest du dafür **„Mit Discord anmelden"** (auch auf der Keycloak-Anmeldeseite selbst gibt es einen Discord-Button). Hast du bereits einen Account und möchtest Discord nachträglich damit verbinden, läuft das über die Kontoverwaltung — alle Details stehen auf [Discord-Anmeldung](Discord-Anmeldung).

## Seite „Freigabe ausstehend"

Wurde dein Account neu angelegt und ist noch nicht von einem Admin freigeschaltet, landest du nach dem Anmelden auf der Seite **„Freigabe ausstehend"**. Sie erklärt, dass dein Account erstellt wurde und auf die Freigabe durch einen Administrator wartet. Die **einzige Aktion** dort ist **„Abmelden"**. Bis zur Freigabe hast du keinerlei Rechte und siehst nichts anderes. **Ab- und wieder anmelden musst du dich nicht**: Sobald ein Admin dich freigeschaltet hat, leitet die Seite von selbst ins Tool weiter — spätestens ein paar Sekunden später. Auch wenn du die Seite zwischenzeitlich geschlossen hast, kommst du beim nächsten Aufruf direkt hinein.

Wurde deine Registrierung dagegen **abgelehnt**, zeigt dieselbe Seite das jetzt auch so an: **„Registrierung abgelehnt"**, mit dem Hinweis, dass keine automatische Freischaltung erfolgt. Sie wartet also nicht länger auf eine Entscheidung, die bereits gefallen ist. Eine Ablehnung wird nicht von selbst rückgängig — hältst du sie für einen Irrtum, wende dich an einen Administrator im DAS-KARTELL-Discord.

## Nutzungsbedingungen bestätigen

Beim ersten Öffnen des Basetool wirst du gebeten, die [Nutzungsbedingungen](https://profit-base.online/terms) zu bestätigen. Ohne Zustimmung ist keine Nutzung möglich — das gilt auch für die Übertragung aus dem [Desktop-Extractor](Desktop-Extractor).

Auf der Seite steht der vollständige Text in einem scrollbaren Feld, darunter zwei Knöpfe:

- **„Ich stimme zu"** — du landest direkt auf der Startseite und wirst nicht wieder gefragt.
- **„Ablehnen und abmelden"** — du wirst abgemeldet. Es passiert sonst nichts: du kannst dich jederzeit erneut anmelden und dann zustimmen.

Erreichbar bleiben in jedem Fall die Nutzungsbedingungen selbst, die Datenschutzerklärung, das Impressum und die Open-Source-Lizenzen. Niemand soll etwas bestätigen müssen, das er nicht vorher lesen kann.

**Ändern sich die Nutzungsbedingungen, erscheint die Seite erneut**, sobald du das Basetool das nächste Mal öffnest. Das Tool erkennt eine Änderung selbst am Text; es muss also niemand daran denken, das zu melden. Meldet der Extractor „Die Nutzungsbedingungen müssen bestätigt werden", ist genau das der Grund — einmal im Browser anmelden, zustimmen, danach sendet er wieder. Hattest du das Basetool zu diesem Zeitpunkt bereits offen, wechselt der Tab von selbst auf die Zustimmungsseite — du musst ihn nicht neu laden.

## Die Startseite nach dem Login

Bist du angemeldet, landest du auf der **Startseite** (`/`). Sie begrüßt dich oben namentlich mit deinem Anzeigenamen. Darunter findest du:

- **„Information"** — eine Ankündigungskarte über die volle Breite, sobald die Organisationsleitung eine Mitteilung hinterlegt hat. Eine ungelesene Ankündigung ist aufgeklappt und trägt den Knopf **„Als gelesen markieren"**; danach klappt sie zu und die Karte zeigt fortan nur noch den Titel, den du bei Bedarf wieder aufklappst. Eingeklappt nimmt sie nur minimal Platz ein.
- **„Einsätze der nächsten 7 Tage"** — alle anstehenden [Einsätze](Einsätze) der kommenden Woche als Kacheln, der nächstgelegene Start zuerst. Jede Kachel zeigt Name, verantwortliche Einheit, Status, Treffen im Teamspeak und Serverjoin-Zeit; die Beschreibung wird nach drei Zeilen abgeschnitten (vollständig auf der Einsatz-Detailseite). Über **„Einsatz öffnen"** springst du direkt in die Details. Einsätze deiner eigenen Einheit sind mit **„Meine Einheit"** markiert. Steht in den nächsten 7 Tagen nichts an, erscheint ein Hinweis.

## Ohne Anmeldung

Ohne Anmeldung siehst du nur die **Startseite** und die **Rechtsseiten** ([Impressum](https://profit-base.online/impressum), Datenschutz, Nutzungsbedingungen, [Open-Source-Lizenzen](https://profit-base.online/licenses)). Jeder Link in eine Ansicht führt zur Anmeldung und danach zurück auf die Seite, die du aufrufen wolltest.

Das Basetool ist ab dem 06.09.2026 ein reines Mitglieder-Werkzeug. Vorher waren Einsätze, Operationen, die Auftragswarteschlange und die Spieldaten-Kataloge ohne Login lesbar, und man konnte sich als Gast selbst zu einem Einsatz anmelden. Beides gibt es nicht mehr.

**Wer keinen Account hat, kann trotzdem mitfliegen:** Die Einsatzleitung trägt die Person als **externen Teilnehmer** ein und pflegt ihre Zeile. Was entfällt, ist die Selbstanmeldung ohne Konto — nicht die Teilnahme.

## Sprache wechseln

Unten in der Sidebar siehst du einen **DE/EN-Umschalter**. Klicke die gewünschte Flagge — die aktuelle Seite lädt mit dem neuen `?lang=` neu. Die Auswahl bleibt über ein Cookie bestehen.

## Orientierung im Fenster

- **Benachrichtigungs-Glocke** — oben rechts im Header (auf jeder Seite, sobald du angemeldet bist) sitzt ein **Glocken-Symbol**. Ein kleines Zähl-Abzeichen zeigt deine ungelesenen Benachrichtigungen an; ein Klick öffnet eine Liste mit „Alle als gelesen markieren" und einem Link zur vollständigen Übersicht. Mehr dazu: [Benachrichtigungen](Benachrichtigungen).
- **Abmelden** — ganz unten in der Sidebar findest du den **„Abmelden"**-Knopf, der deine Sitzung beendet.
- **Rechtsseiten** — der untere Bereich der Sidebar und die Fußleiste verlinken **Impressum**, **Datenschutz**, **Nutzungsbedingungen** und **Open-Source-Lizenzen**. Sie enthalten die rechtlichen Pflichtangaben (Anbieterkennzeichnung, Datenschutzerklärung mit Cookie-Hinweisen sowie die Nutzungsbedingungen) und sind **auch ohne Anmeldung** lesbar.
- **Open-Source-Lizenzen** — das Basetool steht selbst unter der GNU GPL v3.0 und enthält Bausteine anderer Open-Source-Projekte. Die Seite [Open-Source-Lizenzen](https://profit-base.online/licenses) nennt jeden davon mit Version und Lizenz, nach Lizenz gruppiert — ein Klick auf eine Lizenz klappt ihre Liste auf, „Lizenztext“ öffnet den vollständigen Text. Die Liste entsteht bei jeder neuen Version automatisch und passt deshalb immer genau zur laufenden Version. Bietet ein Baustein mehrere Lizenzen zur Wahl an, steht er unter jeder davon.

## Bereich / aktiver Kontext

Daten im Basetool gehören jeweils einer **Org-Einheit** — das ist entweder eine **Staffel** oder ein **Spezialkommando (SK)**. Über ihnen steht die Hierarchie **Organisationsleitung → Bereich → Staffeln/SKs**. Mehr dazu: [Organisation](Organisation).

Welcher Bereich gerade **aktiv** ist, zeigt dir der **App-Titel** (die Marke oben im Header sowie der Browser-Tab) — er trägt das Kürzel deiner aktiven Org-Einheit. Einen separaten Chip oben rechts gibt es nicht mehr.

| Wer | Was kann man umschalten? |
|---|---|
| **KRT-Mitglieder / Offiziere / Logistiker** | Du siehst die Daten deiner eigenen Org-Einheit(en). Bist du Mitglied in mehreren (Staffel + Spezialkommandos), erscheint in der Sidebar der **Switcher „Aktiver Bereich"**, mit dem du zwischen ihnen wechselst. Lässt du ihn auf der leeren Option, gilt die **Vereinigung** aller eigenen Mitgliedschaften. Die Auswahl wird gegen deine echten Mitgliedschaften geprüft — ein manipulierter Wechsel kann deine Sicht nicht erweitern. |
| **Admin** | Du siehst standardmäßig **alle Org-Einheiten** und kannst per Switcher gezielt eine Staffel/ein SK „pinnen" oder „Alle Bereiche" wählen. Mit Pin siehst du dieselbe (eingeschränkte) Sicht wie ein Mitglied dieses Bereichs. |

**Über die eigene Org-Einheit hinaus sichtbar** sind außerdem:

- **öffentliche [Einsätze](Einsätze)** (`is_internal = false`) — staffelübergreifend einsehbar,
- **[Warenaufträge](Warenauftraege) eines Spezialkommandos** — die zentrale SK-Warteschlange ist ein gemeinsamer Arbeitsraum aller Profit-Staffeln (Aufträge einer *Staffel* bleiben dagegen privat).

Der Switcher-Stand wird in deiner Session (Redis) gespeichert und überlebt Reloads/Neustarts.

## Dein Profil

Sidebar → *Persönlich* → **Profil** (`/profile`). Oben stehen deine schreibgeschützten Identitätsdaten als Faktenraster — Anzeigename, Rang, aktive Staffel sowie E-Mail, Beitrittsdatum und wie lange du in der Staffel bist (aus Keycloak). Darunter findest du die Einstellungen, je eine eigene Karte mit genau einer Aktion:

- **Eigene Daten** — **Anzeigename** und **Beschreibung** bearbeiten,
- **Standard-Auszahlung** — deine **Standard-Auszahlungsart** wählen (`Auszahlen` oder `Spenden`); sie ist bei jeder [Einsatz](Einsätze)-Anmeldung vorausgewählt, pro Einsatz aber änderbar,
- **Blaupausen-Freigabe** — den Schalter **„Meine Blueprints für alle freigeben"** setzen; dann zählst du in der [Blueprint-Verfügbarkeit](Materialien) für jede Org-Einheit mit (Default aus),
- **Zugang & Sicherheit** — Name/E-Mail änderst du über die Schaltfläche **„Daten in Keycloak bearbeiten"** (öffnet die Keycloak-Kontoverwaltung). Dort verbindest du auch nachträglich einen [Discord-Account](Discord-Anmeldung#bestehenden-account-nachträglich-mit-discord-verknüpfen) mit deinem Account.
- **Meine Daten exportieren** — eine vollständige Kopie aller Daten, die das Tool zu dir gespeichert hat, als **PDF** (lesbare Zusammenfassung) oder **JSON** (Vollauskunft),
- **Konto löschen** — die Löschung deines Kontos beantragen. Mit dem Absenden wird nichts gelöscht: ein Administrator entscheidet den Antrag, und du kannst ihn bis dahin zurückziehen.

Was der Export enthält, was bei einer Löschung genau passiert und wie lange welche Daten gespeichert bleiben: [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz).

## Was du als Nächstes lesen solltest

- [Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz) — Auskunft, Löschantrag und Speicherfristen.
- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — wer darf was?
- [Organisation](Organisation) — wie Sichtbarkeit, Bereiche und Mitgliedschaften funktionieren.
- [Einsätze](Einsätze) — der häufigste Einstieg für KRT-Mitglieder.
- [Warenaufträge](Warenauftraege) — die Auftragswarteschlange der Organisation.
- [Web-App installieren](Web-App-installieren) — das Basetool als App auf dem Startbildschirm,
  insbesondere auf iPhone und iPad.
