# Einsätze

Einsätze sind das Herz der App: gemeinsame Operationen planen, briefen, durchführen und abrechnen. Im UI heißt die Liste **Einsatzverwaltung** (`/missions`).

## Liste

`/missions` zeigt alle Einsätze, die du sehen darfst:

- **Eigene Org-Einheit** — alle Einsätze deiner Staffel / deines SK.
- **Öffentliche Einsätze** (`is_internal = false`) — staffelübergreifend sichtbar, auch von anderen Org-Einheiten.
- **Interne Einsätze** (`is_internal = true`) — nur für die eigene Org-Einheit.
- **Bereichsleitungs-Einsätze** — Einsätze ohne Org-Einheit (angelegt von Nutzern ohne Staffel/SK, z. B. der Bereichsleitung). Sie sind standardmäßig für alle sichtbar; als „intern" markiert sehen sie nur angemeldete Mitglieder.

Die Liste ist auch für **anonyme Besucher** offen (sie sehen nur geplante/aktive, nicht-interne Einsätze). Auch die **Detailansicht** eines nicht-internen Einsatzes ist öffentlich — allerdings **redigiert**: Organisation, Teilnehmerliste (nur öffentliches Callsign, keine E-Mail/Realnamen), Einheiten, Frequenzen und Auszahlungsart sind sichtbar, die Freitext-**Beschreibung bleibt verborgen**. Ein eingeloggter Nutzer mit der Rolle *Gast* (ohne weitere Rolle) wird wie ein anonymer Besucher behandelt.

### Filtern

- **Suche** — Freitext über den Einsatznamen.
- **Von / Bis** — Datumsbereich über den geplanten Start.
- **Vergangene anzeigen** (nur angemeldet) — per Default werden nur geplante/aktive Einsätze gelistet; Haken setzen für abgeschlossene/abgebrochene.

Die Liste aktualisiert sich beim Filtern per AJAX ohne vollen Reload. Im Admin-Modus „Alle Bereiche" gibt es zusätzlich die Spalte **Staffel** mit dem Kürzel der Owner-Org-Einheit.

Die Startseite zeigt unter **„Nächster Einsatz"** den nächsten geplanten oder aktiven Einsatz (abgeschlossene/abgebrochene tauchen dort nicht auf).

## Einsatz anlegen

Auf der Liste oben rechts → **Neuer Einsatz** (`/missions/new`, sichtbar für eingeloggte Nutzer).

Pflichtfeld ist der Name; dazu kommen geplanter Start/Ende, Treffpunkt-Zeit, Beschreibung, Kalender-Link, der **Intern**-Schalter und optional die Zuordnung zu einer [Operation](Operationen). Alle Zeiten werden in UTC gespeichert und in deiner Lokalzeit angezeigt.

Die **Beschreibung unterstützt Markdown** (fett, Listen, Links u. a.) und wird auf der Übersicht sowie im „Nächster Einsatz"-Banner formatiert dargestellt; eingebettetes HTML wird aus Sicherheitsgründen als Text angezeigt.

Auch **Nutzer ohne Org-Einheit** (Bereichsleitung) können Einsätze anlegen — solche Einsätze werden ohne Org-Einheit gespeichert (siehe oben).

## Einsatz-Status

`Geplant` → `Aktiv` → `Abgeschlossen` (oder `Abgebrochen`). Den Status setzt du in der Verwaltung. Sobald ein Einsatz **tatsächliche** Start-/Endzeiten hat, werden die Teilnahme-Anteile (für Auszahlungen) endgültig.

## Einsatz-Detail

Klick auf einen Einsatz → Detailansicht. Sie ist in **Tabs** gegliedert, mit klebrigem Kopf und einer **Fakten-Leiste** (Status, Zeiten, Teilnehmerzahl). Jeder Tab ist per `?tab=`-Parameter direkt verlinkbar:

### Übersicht
Name, formatierte Beschreibung (Markdown), Status, Treffpunkt/geplante & tatsächliche Zeiten, Kalender-Link, Intern-Flag, Operations-Verknüpfung.

### Teilnehmer & Einheiten
Mitglieder **und Gäste** melden sich hier an:

- **Gäste ohne Login** tragen einen freien Namen ein und wählen ihre Org-Einheit(en) — die Markierung ist reine Roster-Information und vergibt keine Rechte. Für angemeldete Nutzer werden die Org-Einheiten automatisch aus den Mitgliedschaften abgeleitet.
- Die **Anmeldung fragt direkt die Auszahlungsart** ab (`Auszahlen` oder `Spenden`); vorausgewählt ist deine [Profil-Voreinstellung](Erste-Schritte#dein-profil). Pro Einsatz bleibt sie jederzeit änderbar.
- Je Teilnehmer: **Aufgabenwunsch** und vom Manager **zugewiesener Job**, **zugeordnete Einheit** (Schiff), **Check-In/Check-Out**, errechneter **Teilnahme-Anteil (%)** und die Auszahlungsart. Die eigene Auszahlungsart kannst du auch in der Auszahlungs-Übersicht selbst umstellen.
- Versuchst du dich doppelt einzutragen, bekommst du eine klare Fehlermeldung.

**Einheiten** = Schiffe im Einsatz:

- Felder: optionaler **Anzeigename** (sonst aus Schiff/Schiffstyp abgeleitet), Schiffstyp und Hangar-Schiff (klar getrennt wählbar — „— keines · nur Typ verwenden —"), ein wählbarer **Verantwortlicher** (sonst automatisch der Schiffseigner), eine **Notiz**, der **High Value Unit**-Marker und die **Frequenz**.
- Das Schiff-Dropdown bietet nur Schiffe an, deren Besitzer als **Teilnehmer eingetragen** ist (auch Teilnehmer aus anderen Org-Einheiten). Ein bereits zugewiesenes Schiff bleibt erhalten, selbst wenn sein Besitzer den Einsatz verlässt.
- **Crew-Board** — Teilnehmer werden Einheiten direkt auf einem Board zugewiesen: per **Drag & Drop, Klick-Auswahl oder Tastatur**. Die Bordfunktion (Job-Typ) jeder Person ist über ein Chip-Dropdown schnell änderbar; Mehrfach-Zuweisungen laufen weiterhin über das Crew-Modal.

### Finanzen & Auszahlung
Einnahmen/Ausgaben je Nutzer mit Notiz, dazu eine **Summen-Leiste** (Gesamtsumme, Einnahmen, Ausgaben, je Anteil) — alles in ganzen aUEC. Verknüpfte [Raffinerieaufträge](Raffinerie) erscheinen automatisch als Ausgabe-Zeile mit Link zum Auftrag; auch die verknüpften Lagereinträge des Einsatzes sind hier zu sehen.

**Finanz-Einträge** sind Mitgliedern (und höher) vorbehalten — anonyme Besucher und rollenlose Gäste können das Finanz-Ledger weder lesen noch befüllen. Bearbeiten/Löschen: eigener Eintrag bzw. Offizier/Admin. Die Auszahlungsart je Teilnehmer bleibt dagegen öffentlich sichtbar.

### Verwaltung
Erscheint nur für Berechtigte (Owner, Co-Manager, Einsatz-Manager+):

- **Stammdaten & Status** ändern (mit „Jetzt"-Buttons für die Zeitfelder).
- **Co-Manager** — weitere Nutzer, die den Einsatz mitverwalten dürfen.
- **Besitzer** — Owner des Einsatzes (Standard: der Ersteller); übertragbar.
- **Partyleiter** — ein bestehender Nutzer **oder** ein freier (auch anonymer) Name. Eindeutige Eingaben werden auf das Mitglied aufgelöst, unbekannte bleiben Freitext.

> Alle Dialoge der Einsatzseite nutzen den einheitlichen KRT-Modal-Rahmen (Esc schließt, Fokus bleibt im Dialog); Lösch-Bestätigungen benennen die Konsequenz. Mehrere Einsätze klammert man über eine [Operation](Operationen) — dort läuft auch die gemeinsame **Auszahlung**.

## Wer darf was?

| Aktion | Anonym/Gast | Mitglied | Einsatz-Manager | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Öffentliche Einsätze ansehen (redigiert, ohne Beschreibung) | x | x | x | x | x |
| Als (Gast-)Teilnehmer beitreten / ein-/auschecken / Auszahlungsart wählen | x | x | x | x | x |
| Finanz-Einträge lesen & anlegen | | x | x | x | x |
| Eigenen Einsatz anlegen & verwalten | | x | x | x | x |
| Fremde Einsätze der eigenen Org-Einheit verwalten | | | x | x | x |
| Einsatz löschen | | | | | x |

Einsatz-Manager/Offiziere verwalten zusätzlich Einsätze **im eigenen Org-Einheit-Scope**; Owner/Co-Manager verwalten ihren eigenen Einsatz unabhängig davon.
