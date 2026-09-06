# Einsätze

Einsätze sind das Herz der App: gemeinsame Operationen planen, briefen, durchführen und abrechnen. Im UI heißt die Liste **Einsatzverwaltung** (`/missions`). Jeder Einsatz gehört zu einer **Org-Einheit** — einer Staffel (SQUADRON) oder einem Spezialkommando/SK (SPECIAL_COMMAND). Alle Zeiten werden in UTC gespeichert und in deiner Lokalzeit (Europe/Berlin) angezeigt.

## Liste

`/missions` zeigt alle Einsätze, die du sehen darfst:

- **Eigene Org-Einheit** — alle Einsätze deiner Staffel / deines SK.
- **Organisationsweite Einsätze** (nicht intern) — staffelübergreifend für **jedes Mitglied** sichtbar, auch aus anderen Org-Einheiten.
- **Interne Einsätze** — nur für die eigene Org-Einheit.

**Ohne Anmeldung ist die Liste nicht erreichbar** (seit 06.09.2026). Sie war es bis dahin: anonyme Besucher und angemeldete Konten ganz ohne Rolle sahen die geplanten und aktiven, nicht-internen Einsätze. Beides gibt es nicht mehr — jedes Konto ist mindestens Mitglied, und wer nicht angemeldet ist, sieht die Startseite. Was für Mitglieder untereinander weiterhin ausgeblendet wird, steht unter [Was Mitglieder voneinander sehen](#was-mitglieder-voneinander-sehen).

### Filtern

- **Suche** — Freitext über den Einsatznamen.
- **Von / Bis** — Datumsbereich über den geplanten Start.
- **Vergangene anzeigen** (nur angemeldet) — per Default werden nur geplante/aktive Einsätze gelistet; Haken setzen für abgeschlossene/abgebrochene. Der Haken wird **pro Browser gemerkt**; Suche und Datumsbereich starten bewusst frisch.

Die Liste aktualisiert sich beim Filtern per AJAX ohne vollen Reload — und seit Neuestem auch **live bei Änderungen anderer**: legt jemand einen Einsatz an, ändert Name, Status oder geplanten Start oder löscht einen Einsatz, aktualisiert sich deine offene Liste von selbst, mit deinem eigenen Filter und deiner eigenen Seite. Im Admin-Modus „Alle Bereiche" gibt es zusätzlich die Spalte **Staffel** mit dem Kürzel der Owner-Org-Einheit. Den aktiven Bereich/Kontext schaltest du über den Sidebar-Switcher **„Aktiver Bereich"** um; er steht im Anwendungstitel (Kopfzeile + Browser-Tab).

## Einsatz anlegen

Auf der Liste oben rechts → **Neuer Einsatz** (`/missions/new`, sichtbar für eingeloggte Nutzer). Pflichtfeld ist der Name; dazu kommen geplanter Start/Ende, Treffpunkt-Zeit, **Treffpunkt** (Ort), Beschreibung (Markdown, bis zu 20.000 Zeichen), Kalender-Link, der **Intern**-Schalter und optional die Zuordnung zu einer [Operation](Operationen). **Direkt über dem Beschreibungsfeld** kannst du optional schon beim Anlegen **Ziele** (mit Klassifizierung Haupt-/Neben-/Nicht-Ziel) und **Ablauf-Schritte** (mit optionaler Zeit/Ort-Angabe) erfassen — beides ist freiwillig und lässt sich auch später im Verwaltungs-Tab pflegen. Das Anlege-Formular wird ohne Tabs gerendert; **nach dem Speichern landest du direkt im Verwaltungs-Tab** des neuen Einsatzes, um ihn weiter einzurichten.

### Einsatz ohne Org-Einheit (Bereichsleitung/OL)

Ein angemeldeter Nutzer **ohne** Staffel-/SK-Mitgliedschaft (z. B. die Bereichsleitung oder Organisationsleitung) kann trotzdem einen Einsatz anlegen. Statt einer Ablehnung entsteht ein **ownerless** Einsatz, der weiterhin über den Ersteller zurechenbar bleibt:

- **nicht intern → für jedes Mitglied der Organisation sichtbar**,
- **intern → nur für die eigene Einheit**.

Das Bearbeiten folgt dem üblichen Management-Gate (Owner, Co-Manager, Einsatz-Manager/Offizier, Admin) — ohne Staffel-Scope-Einengung.

## Einsatz-Status

`Geplant` → `Aktiv` → `Abgeschlossen` (oder `Abgebrochen`). Den Status setzt du in der Verwaltung. Sobald ein Einsatz **tatsächliche** Start-/Endzeiten hat, werden die Teilnahme-Anteile (für Auszahlungen) endgültig.

## Einsatz-Detail

Klick auf einen Einsatz → Detailansicht (`/missions/{id}`). Sie ist als **Mehrspalten-HUD** mit **Tabs** aufgebaut. Der aktive Tab steht in der URL (`?tab=ueb|crew|fin|verw`) — Deeplinks und der Browser-Zurück-Button funktionieren also direkt. Oben sitzt eine Kopfzeile (Titel, Org-Einheit-Badge, Status, „Anmelden") und eine Faktenleiste mit fünf Icon-Angaben (TS-Treffen, Server-Join, Ende, Einsatzleiter und Teilnehmer mit eingeklapptem „eingecheckt"-Zähler); die Zeiten erscheinen dort nur als Uhrzeit, das volle Datum steht in der Übersicht. Die Finanz-Gesamtsumme steht im Finanzen-Tab, nicht in der Faktenleiste.

### Übersicht (`?tab=ueb`)
Read-only-Landing-Tab, in kompakte Karten aufgeteilt: links **Ziele**, **Ablauf**, **Teilnehmer-Fortschritt** und **Kalender**, rechts **Mission auf einen Blick**, **Weitere Leads** und **Funk** — dazu die Briefing/Beschreibung (Markdown, nur Mitglieder) und dein persönlicher Teilnahme-Status. Die **Detaillierte Beschreibung** ist **standardmäßig aufgeklappt**, sodass das Briefing ohne Klick sichtbar ist.

- **Ziele:** Die Ziele eines Einsatzes werden im Verwaltungs-Tab als einzelne Punkte gepflegt und als **Hauptziel**, **Nebenziel** oder **Nicht-Ziel** klassifiziert; in der Übersicht erscheinen sie gruppiert in der **Ziele**-Karte. Sind keine Ziele hinterlegt, wird die Karte **ganz ausgeblendet** — sie taucht wieder auf, sobald das erste Ziel angelegt ist.
- **Ablauf-Checkliste:** Der Einsatz hat einen sortierbaren Ablauf aus Schritten (Titel und optional Zeit/Ort), den Bearbeiter im Verwaltungs-Tab pflegen. In der Übersicht erscheint er als Checkliste; die **aktuelle Phase** ist der erste noch offene Schritt. Bearbeiter setzen die Häkchen **live für alle** — der Fortschritt aktualisiert sich auf allen geöffneten Einsatz-Seiten ohne Neuladen. Sind keine Schritte hinterlegt, wird die **Ablauf-Karte ausgeblendet**; sie erscheint wieder, sobald der erste Schritt angelegt ist.
- **Funk-Karte:** Neben den zentralen, einheitslosen Frequenzen listet die Karte zusätzlich die **Frequenz jeder Einheit**, die eine hat (mit „Einheit"-Hinweis). Leere Einträge werden ausgeblendet — zentrale Frequenztypen ohne hinterlegten Wert und Einheiten ohne Frequenz erscheinen nicht; ist gar nichts eingetragen, verschwindet die Karte. Sie aktualisiert sich beim Setzen einer Frequenz oder beim Bearbeiten einer Einheit ohne Neuladen.
- **Mission auf einen Blick:** zeigt jetzt auch den **Einsatzleiter** — direkt **über dem Partyleiter** und nach derselben Logik wie das „Leiter"-Feld in der Faktenleiste (der Teilnehmer mit der zugewiesenen Einsatzleiter-Aufgabe, ersatzweise der Besitzer).

### Teilnehmer & Einheiten (`?tab=crew`)
Das **Crew-Board**: Mitglieder **und Gäste** melden sich hier an und werden Einheiten zugeordnet.

- **Anmeldung:** Für Mitglieder werden die Org-Einheiten automatisch aus den Mitgliedschaften abgeleitet — die Auswahl entfällt. Trägt die Einsatzleitung einen **externen Teilnehmer** ein (freier Name, kein Konto), wählt sie dessen Org-Einheit(en) selbst. Im Bearbeiten-Dialog erscheint die Org-Einheiten-**Auswahl deshalb nur bei externen Zeilen**; bei Mitgliedern werden **alle** ihre Einheiten aus dem Account **schreibgeschützt angezeigt**.
- Je Teilnehmer: **Aufgabenwunsch** und vom Manager **zugewiesener Job**, **zugeordnete Einheit** (Schiff), **Check-In/Check-Out** (nur während der Einsatz läuft), errechneter **Teilnahme-Anteil (%)** und die **Auszahlungsart** (`Auszahlen` oder `Spenden`).
- **Bemerkung (Kommentar):** Beim Anmelden und im Bearbeiten-Dialog lässt sich je Teilnehmer eine freie Bemerkung eintragen. Sie erscheint an der Crew-Zeile als kleine **Notiz-Markierung (Stift-Symbol)**; der Text steht im Tooltip, wenn du darauf zeigst. Sie ist für jedes Mitglied sichtbar, das den Einsatz sehen darf — bis zum 06.09.2026 war sie vor „Outsidern" verborgen, und die gibt es nicht mehr.
- **Funktion an Bord:** Drei Felder sind hier streng getrennt: der **Aufgabenwunsch** (was sich die Person wünscht), der vom Manager **zugewiesene Job** und die **Funktion an Bord**. Letztere setzt du als Bearbeiter direkt auf dem Crew-Board über einen **Schnellauswahl-Chip** an der Einheiten-Zeile — eine Funktion ist mit einem Klick gewählt. Über den Eintrag **„Funktionen bearbeiten…"** öffnet sich ein **Dialog mit Mehrfachauswahl**, falls eine Person an Bord mehrere Funktionen übernimmt (z. B. Pilot und Gunner); sind mehrere gesetzt, zeigt der Chip sie als zusammengefasste Liste.
- **Auszahlungsart-Vorbelegung:** Beim Anmelden ist die Auszahlungsart aus deiner Profil-Einstellung **„Standard-Auszahlungsart"** (auf [Erste-Schritte](Erste-Schritte) bzw. im Profil gesetzt) vorbelegt — pro Einsatz aber weiter frei änderbar. Wer nie etwas einstellt, wird wie bisher als `Auszahlen` angemeldet; eine spätere Änderung der Profil-Vorgabe wirkt nur **vorwärts** und ändert bestehende Teilnahmen nicht. Externe Teilnehmer haben kein Profil und werden immer als `Auszahlen` eingetragen.
- **Zuordnung** zu einer Einheit läuft per Drag & Drop, per Klick (Person wählen → Ziel klicken) oder per Tastatur; Ablegen im Pool „Ohne Einheit" hebt die Zuordnung auf. Zieht man einen Teilnehmer aus einer Einheit und lässt ihn **im leeren Bereich** (über keiner anderen Einheit) los, wird er ebenfalls aus der Einheit entfernt und wieder unter „Ohne Einheit" geführt — man muss bei langen Listen nicht bis zum Pool scrollen. Während des Ziehens **scrollt die Seite automatisch**, sobald man den oberen oder unteren Fensterrand erreicht, sodass auch gerade nicht sichtbare Einheiten als Ziel erreichbar sind.
- **Gelöschte Konten:** Wird ein Mitglied [endgültig gelöscht](Administration#mitglied-endgültig-löschen), bleibt seine Teilnehmerzeile im Einsatz bestehen und wird als **„Gelöschter Nutzer“** ausgewiesen — die Historie des Einsatzes bleibt damit vollständig. Solche Zeilen sind **nicht extern**: sie tragen kein „Extern"-Kennzeichen und lassen sich nur noch von Einsatzberechtigten bearbeiten.
- Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung.
- **Einheiten** = Schiffe im Einsatz: **Anzeigename** (Pflichtfeld, mit `*` markiert — das einzige Pflichtfeld der Einheit), Schiffstyp/Schiff (optional), Verantwortlicher, **High Value Unit**-Marker, **Frequenz** und Notiz. Das Schiff-Dropdown bietet nur Schiffe an, deren Besitzer als **Teilnehmer eingetragen** ist (auch aus anderen Org-Einheiten); ein zugewiesenes Schiff bleibt erhalten, selbst wenn sein Besitzer den Einsatz verlässt.

### Finanzen & Auszahlung (`?tab=fin`)
Einnahmen/Ausgaben je Nutzer mit Notiz und Gesamtsumme (in aUEC), die Auszahlungstabelle und die Wirtschafts-Abschnitte. Das **Finanz-Ledger ist Mitglieder-only**. **Anlegen** darf die Einsatzleitung (Owner, Co-Manager, Einsatzmanager und Offiziere der besitzenden Org-Einheit, Admins) für jeden Beteiligten — jedes andere Mitglied nur einen Eintrag auf den **eigenen** Namen und nur, solange es am Einsatz angemeldet ist. Einen Einsatz nur *sehen* zu dürfen genügt also nicht mehr zum Buchen. Bearbeiten/löschen darf nur der eigene Eintrag bzw. Offizier/Admin. Verknüpfte [Raffinerieaufträge](Raffinerie) erscheinen automatisch als Ausgabe.

### Verwaltung (`?tab=verw`)
Nur sichtbar, wenn du den Einsatz verwalten darfst. Enthält das Stammdaten-Formular (inkl. **Ziel** und **Treffpunkt**), den **Ablauf**, die **Organisation** (Partyleiter, Frequenzen), **Owner & Co-Manager**, die **Verantwortliche Einheit** und die Löschaktion (nur Admin).

- **Ablauf** — die sortierbare Schrittliste (Titel und optional Zeit/Ort). Hier legst du Schritte an, sortierst sie um und entfernst sie; in der Übersicht erscheinen sie als Checkliste, deren Häkchen du live für alle setzt.
- **Co-Manager** — weitere Nutzer, die den Einsatz mitverwalten dürfen.
- **Besitzer** — Owner des Einsatzes (Standard: der Ersteller); übertragbar.
- **Verantwortliche Einheit** — die Org-Einheit (Staffel/SK/Bereich/OL), der der Einsatz zugeordnet ist, lässt sich hier **nachträglich ändern** oder auf **Keine** (herrenloser Leitungs-Einsatz) setzen — früher war sie nach dem Anlegen fest. Die Auswahl bietet die dir zuweisbaren Einheiten; die **Sichtbarkeit** des Einsatzes richtet sich danach neu aus (siehe „Wer darf was?"), und die Änderung wird im [Aktivitätsprotokoll](Administration) erfasst. Wer den **Besitzer** wechseln darf, darf auch die Einheit ändern (Admin, zuständiger Offizier oder der Einsatz-Besitzer); Nicht-Admins können nur auf Einheiten zuweisen, denen sie angehören oder die sie verwalten. Co-Manager können sie **nicht** ändern.
- **Partyleiter** — ein bestehendes Mitglied **oder** ein freier Name (eine Person ohne Konto). Eindeutige Eingaben werden auf das Mitglied aufgelöst, unbekannte bleiben Freitext.
- **Tatsächlicher Start / tatsächliches Ende** — neben den geplanten Zeiten trägst du im Stammdaten-Formular die **tatsächlichen** Start- und Endzeiten ein. Je Feld gibt es einen **„Jetzt"-Knopf**, der die aktuelle Uhrzeit übernimmt (er wird sofort gespeichert). Sobald ein **tatsächlicher Start** gesetzt ist, schaltet sich auf dem Crew-Board das **Ein-/Auschecken** frei; mit gesetztem **tatsächlichem Ende** werden die **Teilnahme-Anteile** für die Auszahlung endgültig.

> Mehrere Einsätze klammert man über eine [Operation](Operationen) — dort läuft auch die gemeinsame **Auszahlung**.

### Live-Aktualisierung
Änderungen anderer Nutzer an einem Einsatz erscheinen **live, ohne die Seite neu zu laden**. Tritt jemand bei, wird die Crew umgestellt, ein Finanzeintrag erfasst oder eine Kern-/Termin-/Status-/Einsatzleiter-/Funk-/Ablauf-Änderung gemacht, aktualisiert sich die Ansicht auf allen anderen geöffneten Einsatz-Seiten automatisch. Bearbeitest du selbst gerade etwas (Dialog offen), wird die Aktualisierung über einen **„Aktualisierungen verfügbar"**-Hinweis aufgeschoben statt aufgedrängt.

## Was Mitglieder voneinander sehen

Bis zum 06.09.2026 gab es hier **zwei** Stufen: eine für Mitglieder untereinander und eine strengere für „Outsider" — anonyme Besucher und angemeldete Konten ohne Rolle. Beide Gruppen gibt es nicht mehr, und mit ihnen ist die strengere Stufe entfallen. Geblieben ist die eine:

**Ein Mitglied unterhalb der Rolle „Logistiker"** sieht den Einsatz mit bereinigten Personendaten:

- **Entfernt:** die **E-Mail und der Realname** der Teilnehmer; sichtbar bleibt das Callsign. Ebenfalls entfernt: Besitzer und Co-Manager.
- **Sichtbar bleiben:** Organisation, Teilnehmerliste (ohne die genannten Personendaten), Einheiten und Schiff-Zuweisung, Funkfrequenzen, Ablauf, Ziele, Treffpunkt, dazu Name, Beschreibung, Zeitplan, Status, Kalenderlink, Teilnehmerzähler, Partyleiter — und die Auszahlungsart und Bemerkung der Teilnehmer. Beschreibung, Auszahlungsart und Bemerkung waren nur vor „Outsidern" verborgen; unter Mitgliedern sind sie genau das, wofür die Anmeldeliste da ist.
- **Nur für Mitglieder-oder-höher:** das Finanz-Ledger, auf eigenen Endpunkten.
- **Welche Einsätze du überhaupt siehst,** entscheidet die Einheit: die eigene komplett, fremde nur mit ihren organisationsweiten Einsätzen.

## Einsätze der nächsten 7 Tage (Startseite)

Auf der [Startseite](Home) erscheinen alle Einsätze mit geplantem Start in den **nächsten 7 Tagen** als Kacheln — der **nächstgelegene Start zuerst**, danach aufsteigend. (Früher zeigte die Startseite nur die eine Kachel „Nächster Einsatz".)

- **Was angezeigt wird:** Einsätze deiner **eigenen Org-Einheit(en)** — intern **und** organisationsweit — **sowie alle organisationsweiten Einsätze** anderer Einheiten. Anders als die frühere Einzel-Kachel ist die 7-Tage-Übersicht damit bewusst **organisationsweit** (fremde Einheiten nur mit ihren nicht-internen Einsätzen).
- Ohne Anmeldung ist die Übersicht gar nicht erreichbar (seit 06.09.2026). Für Mitglieder gilt: interne Einsätze fremder Einheiten bleiben verborgen.
- **Eigene Einheit hervorgehoben:** Gehört die verantwortliche Einheit eines Einsatzes zu einer Einheit, der du **direkt zugeordnet** bist — Staffel, Spezialkommando, Bereich oder Organisationsleitung —, trägt die Kachel die Markierung **„Meine Einheit"**. Die Kaskade der Führungsebenen zählt hier nicht: untergeordnete Einheiten einer Bereichs- oder OL-Leitung werden nicht automatisch markiert.

Jede Kachel zeigt dieselben Angaben wie früher die Einzel-Kachel: Name, **Verantwortliche Einheit** (bzw. **Keine**, wenn herrenlos), Status, Treffen im Teamspeak, Serverjoin, optionaler Kalenderlink und den Knopf **„Einsatz öffnen"**. Die **Beschreibung wird nach drei Zeilen abgeschnitten** — den vollständigen Text findest du auf der Einsatz-Detailseite.

Abgeschlossene/abgebrochene Einsätze tauchen nie auf, auch nicht mit Zukunfts-Startzeit. Steht in den nächsten 7 Tagen nichts an, zeigt der Bereich einen entsprechenden Hinweis.

## Wer darf was?

| Aktion | Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|
| Einsätze in Reichweite ansehen (Personendaten bereinigt) | x | x | x | x |
| Selbst beitreten / ein-/auschecken | x | x | x | x |
| Eigene Auszahlungsart wählen | x | x | x | x |
| Externen Teilnehmer eintragen | x | x | x | x |
| Fremde Teilnehmerzeile ändern oder entfernen | | x | x | x |
| Finanz-Ledger sehen | x | x | x | x |
| Finanz-Eintrag anlegen | x² | x³ | x³ | x |
| Eigenen Einsatz anlegen & verwalten | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | x | x | x |
| Besitzer oder **Verantwortliche Einheit** ändern | x¹ | x¹ | x | x |
| Einsatz löschen | | | | x |

> **Die Spalte „Outsider" ist entfallen, nicht leer.** Ohne Anmeldung erreichst du keinen Einsatz mehr, und ein Konto ohne Rolle gibt es nicht: es wird abgewiesen, bis ein Admin eine Rolle vergibt.

¹ Nur am **eigenen** Einsatz (als Besitzer). Offizier/Admin dürfen es auch ohne Besitz, im eigenen Org-Einheit-Scope; Nicht-Admins können nur auf Einheiten zuweisen, denen sie angehören oder die sie verwalten. Co-Manager können den Besitzer/die Einheit **nicht** ändern.

² Nur auf den **eigenen** Namen und nur, solange man am Einsatz angemeldet ist.

³ Für jeden Beteiligten, aber nur an Einsätzen der **eigenen** Org-Einheit (bzw. als Besitzer oder Co-Manager des Einsatzes). Einen fremden Einsatz nur sehen zu dürfen, genügt zum Buchen nicht.

Einsatz-Manager/Offiziere verwalten Einsätze **im eigenen Org-Einheit-Scope**; Owner/Co-Manager verwalten ihren eigenen Einsatz unabhängig davon. Die vollständige, autoritative Rechte-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

Mehr zu Rollen und Berechtigungen: [Rollen-und-Berechtigungen](Rollen-und-Berechtigungen).
