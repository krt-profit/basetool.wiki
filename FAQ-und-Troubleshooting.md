# FAQ & Troubleshooting

## Anmeldung & Zugang

### Wie melde ich mich mit Discord an — und warum brauche ich eine Freigabe?

In der Sidebar gibt es einen Discord-Login (auch direkt auf der Keycloak-Login-Seite als Social-Button). Anmelden kannst du dich nur, wenn du im **das-kartell**-Discord-Server bist **und** dort die Rolle **KRT-Mitglied** hast — sonst wird der Login abgewiesen. Eine **brandneue** Anmeldung landet zunächst im Status **PENDING**: du hast noch keinerlei Rechte und siehst eine „Freigabe ausstehend"-Seite, bis ein Admin dich freigibt. Erst danach werden Rollen und Org-Einheiten (manuell) vergeben. Details: [Discord-Anmeldung](Discord-Anmeldung).

### Ich warte seit Ewigkeiten auf meine Freigabe — was ist da los?

Prüfe zuerst, was die Seite tatsächlich sagt. Steht dort **„Registrierung abgelehnt"**, wartest du nicht mehr: Ein Admin hat deine Registrierung abgelehnt, und es erfolgt **keine automatische Freischaltung**. Wende dich in dem Fall an einen Administrator im DAS-KARTELL-Discord.

Steht dort weiterhin **„Freigabe ausstehend"**, ist noch keine Entscheidung gefallen — die Freigabe läuft von Hand und kann ein bis zwei Tage dauern. Du musst dafür nichts tun und dich auch nicht neu anmelden; die Seite lässt dich von selbst hinein, sobald die Freigabe erteilt ist.

> Bis August 2026 zeigte die Seite auch nach einer Ablehnung weiter die Wartemeldung — abgelehnte Registrierungen warteten deshalb auf eine Entscheidung, die längst gefallen war. Das ist behoben.

### Wie verbinde ich meinen bestehenden Account mit Discord?

Melde dich normal mit deinem bestehenden Account an, öffne **Profil → „Daten in Keycloak bearbeiten"** und verbinde Discord dort unter **Kontosicherheit → Verknüpfte Konten**. Dabei greift dieselbe Mitgliedschafts-Prüfung (das-kartell + KRT-Mitglied), deine Rechte ändern sich aber nicht. Klicke **nicht** einfach „Mit Discord anmelden", ohne vorher zu verknüpfen: Passt dein Discord-Benutzername, Server-Nickname oder deine E-Mail zu deinem vorhandenen Konto, wird die Discord-Erstanmeldung **abgewiesen** mit der Bitte, stattdessen zu verknüpfen — so entsteht kein doppeltes Konto. Schritt für Schritt: [Discord-Anmeldung](Discord-Anmeldung#bestehenden-account-nachträglich-mit-discord-verknüpfen).

### Meine Discord-Anmeldung wird abgewiesen — „Konto existiert bereits". Warum?

Du hast vermutlich schon ein Basetool-Konto (per Benutzername/Passwort), dessen Benutzername, Anzeigename oder E-Mail zu deinem Discord-Benutzernamen, deinem Server-Nickname oder deiner Discord-E-Mail passt. Damit kein zweites, doppeltes Konto entsteht, weist das Tool die **Discord-Erstanmeldung** in diesem Fall ab. Lösung: Melde dich mit deinem bestehenden Konto an und **verknüpfe** Discord über die Kontoverwaltung (siehe oben) — danach führt „Mit Discord anmelden" auf genau dieses Konto. Hast du gar kein Konto und der Name kollidiert nur zufällig, wende dich an einen Admin. Details: [Discord-Anmeldung](Discord-Anmeldung#schon-ein-konto-doppelte-registrierung-wird-abgewiesen).

### Warum bin ich plötzlich ausgeloggt?

Deine Browser-Session hat ein Timeout. Läuft sie ab, versucht die App einen stillen Re-Login via Keycloak (`prompt=none`). Klappt das nicht (z. B. weil dein Keycloak-Login wirklich abgelaufen ist), siehst du den Login-Screen — einfach erneut anmelden.

### „This session has been expired (concurrent logins)" — was heißt das?

Diese Meldung kommt nicht von einem Absturz, sondern von der Begrenzung gleichzeitiger Anmeldungen: pro Konto sind **bis zu 10** parallele Sitzungen erlaubt (verschiedene Browser/Geräte — mehrere Tabs im selben Browser zählen als **eine** Sitzung). Meldest du dich von einem weiteren Gerät an und überschreitest das Limit, wird die **älteste** Sitzung beendet und zeigt beim nächsten Aufruf diese Meldung. Du bist dabei **nicht** ausgesperrt — die neueste Anmeldung gilt, einfach neu einloggen. Das Limit lag früher bei 2 und wurde angehoben, weil es Nutzer mit mehreren Geräten unnötig oft traf.

## Allgemein

### Warum sehe ich Daten X nicht?

Du siehst per Default nur die Daten deiner eigenen Org-Einheit(en) — siehe [Bereich / aktiver Kontext](Erste-Schritte#bereich--aktiver-kontext). Welche Org-Einheit gerade aktiv ist, steht im **App-Titel** (Kopfzeile + Browser-Tab). Bist du in mehreren Org-Einheiten, schalte im Sidebar-Switcher **„Aktiver Bereich"** um. Admins können gezielt eine Org-Einheit pinnen.

Ausnahmen von der Org-Trennung:

- **Öffentliche Einsätze** (nicht-intern) sind staffelübergreifend sichtbar.
- **Warenaufträge eines Spezialkommandos** sind für alle Staffeln sichtbar (die gemeinsame Warteschlange). Aufträge einer *Staffel* bleiben privat.
- **Persönliches Inventar / Baupläne** sind nur für dich (und Admins) sichtbar.

### Ich gehöre (noch) keiner Staffel an — warum sehe ich fast nichts?

Ohne Org-Einheit-Mitgliedschaft kannst du **persönliche** Schiffe, Raffinerieaufträge und Lagereinträge anlegen, die nur du selbst siehst. Staffel-/SK-Daten siehst du erst, wenn dich ein Admin einer Org-Einheit zuordnet. Deine eigenen persönlichen Einträge bleiben dir immer sichtbar und bearbeitbar — auch nach einem Org-Einheit-Wechsel.

### Beim Anlegen erscheint „Bitte oben eine Organisationseinheit auswählen" — was soll ich tun?

Du gehörst mehr als einer Org-Einheit an (z. B. zwei Staffeln, oder Staffel plus Spezialkommando). Die App legt einen neuen Eintrag immer **einer** Einheit zu und kann in dem Fall nicht raten, welcher. Im Formular gibt es dafür oben das Feld **„Zuordnen zu"** — wähle dort die Einheit aus und speichere erneut. Es betrifft alle Stellen, an denen etwas neu entsteht: Lager-Einbuchung, Hangar, Einsatz, Operation und Raffinerieauftrag.

Du kannst dir die Rückfrage sparen, indem du oben in der Kopfzeile eine **aktive Staffel** auswählst. Ist eine gesetzt, wird sie automatisch verwendet und das Feld muss nicht mehr angefasst werden.

Wer nur einer Einheit angehört, sieht das Feld gar nicht erst — dort ist die Zuordnung eindeutig.

### Warum bekomme ich einen 409-Konflikt-Fehler?

Optimistic Locking: jemand hat dasselbe Objekt parallel geändert. Jeder Schreibvorgang trägt eine Version mit; war die Version im Backend schon neuer, zeigt die App einen Toast „Es gab einen Konflikt — bitte Seite neu laden". Lade neu und versuche es erneut. Dein eigener Stand ist nicht verloren.

### Wie wechsle ich die Sprache?

Sidebar → Flagge unten — DE oder EN. Die Auswahl überlebt die Session (Cookie).

## Einsätze, Operationen & Aufträge

### Was ist der Unterschied zwischen Material- und Item-Auftrag?

Ein **Material-Auftrag** bestellt konkrete Materialien mit Menge und Mindestqualität. Ein **Item-Auftrag** bestellt fertige Items (Waffen, Fahrzeug-Items, Rüstung …); das System leitet die benötigten Materialien automatisch aus den Bauplänen ab. Siehe [Warenaufträge](Warenauftraege).

### Was bedeutet die Mindestqualität (z. B. 650) bei einem Material-Auftrag?

Die Mindestqualität gibt an, mit welchem Reinheits-/Qualitätswert das bestellte Material mindestens geliefert werden soll. Sie ist Teil der Material-Position eines Auftrags. Mehr dazu unter [Warenaufträge](Warenauftraege).

### Was bedeuten die Spalten „Eingetragen" und „Offen" bei einem Auftrag?

Die erscheinen nur bei einem Auftrag, der von einem **Spezialkommando** bearbeitet wird: Staffeln tragen sich per **Material-Eintragung** für Teilmengen ein. „Eingetragen" = wer welche Teilmenge übernommen hat, „Offen" = benötigt minus Eintragungen. Details: [Warenaufträge → Material-Eintragungen](Warenauftraege#material-eintragungen-material-claims).

### Wer bekommt bei einer Operation wie viel ausgezahlt?

Die Auszahlung läuft auf [Operations](Operationen#auszahlung)-Ebene: Anteil aus der Teilnahmezeit, Auszahlungsart (Auszahlen/Spenden), abzüglich Überweisungsgebühr. Solange nicht alle Einsätze tatsächliche Zeiten haben, sind die Werte vorläufig. Ein „bezahlt" darf jeder Einsatz-Manager setzen, aber nur Offiziere/Admins wieder zurücknehmen.

## Daten / Anzeige

### Warum sind alle Zeiten in UTC?

Server-seitig speichert die App alles in UTC. Im Browser werden die Werte per JavaScript in deine Lokalzeit umgerechnet (Default `Europe/Berlin`, DST-korrekt). Wenn dir UTC-Werte angezeigt werden, ist die JS-Umrechnung fehlgeschlagen — Hard-Refresh (`Strg+Umschalt+R`) hilft meist.

### Warum ist mein Auftrag/Schiff/Item plötzlich rot oder gelb?

Auftrags-Alter-Markierung. Konfiguriert in den [Systemeinstellungen](Administration#systemeinstellungen) — gelb ab X Tagen, rot ab Y Tagen.

### Warum sehe ich „Alle Staffeln" / einen All-Modus?

Du bist Admin und ohne Pin im übergreifenden Modus — der App-Titel (Kopfzeile + Browser-Tab) zeigt dann den All-Modus statt einer einzelnen Org-Einheit. Willst du nur eine Org-Einheit sehen, wähle sie im Sidebar-Switcher **„Aktiver Bereich"**.

### Die Preis-Übersicht zeigt leicht veraltete Preise?

Die große Matrix wird im Browser ~10 Minuten gecacht und kann einem UEX-Sync um bis zu 10 Minuten nacheilen. Die [Material-Detailseite](Materialien#material-übersicht) ist tagesaktuell.

## Benachrichtigungen & Bank

### Was ist die Glocke oben rechts?

Das ist dein persönlicher Benachrichtigungs-Posteingang. Auf jeder angemeldeten Seite sitzt oben rechts eine **Glocke**; ungelesene Benachrichtigungen zeigen ein Abzeichen. Der Posteingang ist pro Nutzer isoliert (du siehst nur deine eigenen) und aktualisiert sich per Polling und Echtzeit-Push. Du kannst einzelne als gelesen markieren, alle lesen, löschen und gelesene aufräumen. Details: [Benachrichtigungen](Benachrichtigungen).

### Was ist die Kartellbank / Org-Einheits-Bank?

Die [Kartellbank](Kartellbank) ist ein eigenständiges Ledger für die Konten der Organisation (Staffeln, Spezialkommandos, Bereiche, Kartell). Bedient wird sie von eigenem Bankpersonal — Rolle **Bankmitarbeiter** (mit Konto-Grants) bzw. **Bankleitung** —, völlig unabhängig von Org-Einheit-Mitgliedschaften. Konten für einzelne Spieler gibt es nicht; jedes Konto wird stattdessen auf seine **Halter** (welcher Spieler welchen Teil physisch hält) aufgeteilt. Die Seite **Org-Einheits-Bank** steht jedem KRT-Mitglied offen: Das **KRT-/Kartell-Konto** ist immer für alle sichtbar, und für weitere Konten kann dich der jeweilige Kontoverantwortliche zusätzlich freischalten. Sichtbare Konten zeigst du schreibgeschützt mit Kontostand, Trend und Buchungshistorie an (die „Halter"-Spalte bleibt dabei ausgeblendet). Wer ein Konto sehen darf, darf darauf **Buchungsanträge** stellen (Ein-/Auszahlung sowie Transfer), die ein Bankmitarbeiter bestätigt.

## Hangar & Baupläne

### Welche Flotten-Exporte kann ich importieren?

CCU Game Fleetview, HangarXPLOR, Fleetyards und StarJump FleetViewer („Hangar Link"). Das Format wird automatisch erkannt — siehe [Hangar](Hangar#schiffs-import).

### Mein SCMDB-Bauplan-Import ordnet einen Namen nicht zu — was tun?

Die Import-Vorschau zeigt nicht zugeordnete Zeilen separat; ordne sie manuell zu. Die Zuordnung wird als Alias gelernt und beim nächsten Import automatisch getroffen. Siehe [Persönliches Inventar → Blueprints](Persoenliches-Inventar#blueprints).

## Beförderung

### Warum sehe ich das Menü „Beförderung" nicht?

Entweder ist das Beförderungssystem für deine Staffel deaktiviert (Admin-Einstellung), oder du bist in einem **Spezialkommando** unterwegs — SKs haben kein Beförderungssystem. Siehe [Beförderungssystem](Befoerderungssystem).

### Was bedeutet das orange „weak"-Badge auf meiner Bewertung?

Deine Stufe in dieser Kategorie liegt unter der Mindestanforderung deines aktuellen Rangs. Sieh dir das [Beförderungssystem](Befoerderungssystem) an und sprich mit deinem Offizier.

## Technisch

### Wo melde ich einen Bug?

[GitHub Issues](https://github.com/krt-profit/basetool/issues) im Hauptrepo. Bei Sicherheitsproblemen bitte über [Private Vulnerability Reporting](https://github.com/krt-profit/basetool/security).

### Wo finde ich aktuelle Änderungen?

[CHANGELOG.md](https://github.com/krt-profit/basetool/blob/main/CHANGELOG.md) im Hauptrepo. Jede user-sichtbare Änderung steht dort.

## Wer darf was?

Die ausführliche, verbindliche Rollen-/Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) und im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
