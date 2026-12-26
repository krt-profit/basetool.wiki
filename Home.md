# Profit Basetool — Handbuch

Willkommen im Handbuch für das **Profit Basetool**, die Staffel-Management-App des Profit-Bereichs von DAS KARTELL für *Star Citizen*. Diese Wiki-Seiten erklären, wie du die App als KRT-Mitglied, Logistiker, Einsatz-Manager, Offizier, Bankpersonal oder Bereichs-/Organisationsleitung benutzt.

---

## Schnelleinstieg nach Rolle

- **Du bist neu hier?** Lies zuerst [Erste Schritte](Erste-Schritte), [Rollen & Berechtigungen](Rollen-und-Berechtigungen) und [Organisation](Organisation). Wer sich mit Discord anmelden will: [Discord-Anmeldung](Discord-Anmeldung).
- **KRT-Mitglied** — täglicher Ablauf: [Einsätze](Einsätze) ansehen und beitreten, [Hangar](Hangar) pflegen, [Persönliches Inventar](Persoenliches-Inventar) und Baupläne führen, [Raffinerie](Raffinerie) und [Lager](Lager) nutzen. Du kannst in **bis zu zwei Staffeln** und beliebig vielen Spezialkommandos sein.
- **Einsatz-Manager** — [Einsätze](Einsätze) planen, durchführen und über [Operationen](Operationen) abrechnen (Finanzen & Auszahlungen).
- **Logistiker** — [Warenaufträge](Warenauftraege) (inkl. Item-Aufträge und Material-Eintragungen), [Raffinerie](Raffinerie), [Lager](Lager).
- **Offizier** — alles oben plus staffelinterne Einsatz-Verwaltung. Führungsränge der eigenen Staffel (Kommandoleiter/Stellvertreter/Ensigns, Kommandogruppen) ernennen Staffelleiter auf der Seite [Leitung](Leitung) (Menü *Staffel* → *Meine Einheit* → Reiter *Leitung*).
- **Bereichsleitung / Organisationsleitung** — offiziersgleiche Sicht auf alle untergeordneten Einheiten (Bereich bzw. alles), eigene Daten, Ebenen-Bankkonto. Sie vergeben die ihnen zustehenden Führungsränge ebenfalls auf der Seite [Leitung](Leitung). Siehe [Organisation](Organisation).
- **Bankpersonal** — Konten, Buchungen und Anträge in der [Kartellbank](Kartellbank).

---

## Wichtige Konzepte (kurz)

| Begriff | Was es bedeutet |
|---|---|
| **Org-Einheit** | Daten gehören einer *Org-Einheit*: einer **Staffel** oder einem **Spezialkommando (SK)**. Über ihnen steht die Hierarchie **Organisationsleitung (OL) → Bereich → Staffeln/SKs**. Du siehst per Default die Daten deiner eigenen Org-Einheit(en). Die **aktive Org-Einheit** steht im **App-Titel** (oben + Browser-Tab); bist du in mehreren Einheiten, schaltest du in der Sidebar über **„Aktive Org-Einheit"** um. Siehe [Organisation](Organisation). |
| **Rollenhierarchie** | `OFFICER > LOGISTICIAN`, `OFFICER > MISSION_MANAGER`, `BANK_MANAGEMENT > BANK_EMPLOYEE` — höhere Rollen erben automatisch. Volle Matrix: [Rollen & Berechtigungen](Rollen-und-Berechtigungen). |
| **Kontextuelle Rechte** | Logistiker und Einsatz-Manager sind **Flags pro Mitgliedschaft**, nicht globale Rollen — sie gelten gescopt auf die Org-Einheit, in der das Flag gesetzt ist. Ein **SK-Lead** ist in seinem SK automatisch Logistiker *und* Einsatz-Manager. |
| **Leitungs-Kaskade** | **Bereichsleitung** hat offiziersgleiche Zuständigkeit über alle Einheiten **ihres Bereichs**, die **Organisationsleitung** über **alle**. Siehe [Organisation](Organisation). |
| **Nur für Mitglieder** | Ohne Anmeldung gibt es nur die Einstiegsseite und die Rechtsseiten. Jedes Konto ist mindestens Mitglied; neue Konten brauchen eine Freigabe. Siehe [Erste Schritte](Erste-Schritte). |
| **SSO via Keycloak** | Login läuft über Keycloak — kein lokales Passwort. Zusätzlich gibt es den [Discord-Login](Discord-Anmeldung). Eine abgelaufene Sitzung erkennt die App und versucht einen stillen Re-Login. |
| **Alle Zeiten in UTC** | Gespeichert wird alles in UTC; angezeigt wird in deiner Lokalzeit. |
| **Gleichzeitiges Bearbeiten** | Änderungen tragen eine Versionsnummer. Wenn jemand anders parallel speichert, bekommst du den Hinweis „Konflikt: Jemand war schneller" — siehe [FAQ](FAQ-und-Troubleshooting#warum-bekomme-ich-einen-409-konflikt-fehler). |

---

## Was die App kann (Überblick)

- **[Startseite & Dashboard](Startseite-und-Dashboard)** — nach dem Login ein Brett aus Kacheln, die du selbst zusammenstellst: nächste Einsätze, Hangar-Bereitschaft, Aufträge, die du bearbeitest, niedrige Bestände, Materialbedarf, abholbereite Raffinerie-Aufträge, Materialbörse, Bedarf & Spenden, Kontostände, deine Bankanträge, Ankündigung, Favoriten und Benachrichtigungen.
- **[Navigation](Navigation)** und **[Schnellzugriff](Schnellzugriff)** — das schlanke Menü mit Favoriten, Ausblenden und eigener Reihenfolge, drei Ansichten am Desktop, die Tab-Leiste am Handy, die Tastenkürzel Alt + 1 … 9 und die Suche mit Strg + K.
- **[Einsätze](Einsätze)** — Einsätze planen, Teilnehmer verwalten (auch externe Personen ohne Konto, von Mitgliedern eingetragen), Schiffe/Crew/Frequenzen zuordnen, Finanzen erfassen.
- **[Operationen](Operationen)** — mehrere Einsätze zu einer Kampagne bündeln und zentral abrechnen: Profit-Verteilung, Auszahlungen, Überweisungsgebühr.
- **[Warenaufträge](Warenauftraege)** — Material-, Item- und aUEC-Beschaffung durch den Profit-Bereich, an der sich Staffeln per Unterstützung, Eintragung und Geldzusage beteiligen; dazu der auftragsübergreifende **Materialbedarf**.
- **[Raffinerie](Raffinerie)** — Refining-Jobs planen, per Screenshot-Import vorausfüllen und das Ergebnis ins Lager buchen.
- **[Lager](Lager)** — Bestände der Org-Einheit und eigene Bestände führen, ein-, aus- und umbuchen.
- **[Handel](Materialien)** — Material-Übersicht, Preis-Übersicht und Profitberechnung über UEX-Daten.
- **[Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit)** — für Leitungsrollen: wer in den eigenen Einheiten welchen Bauplan besitzt.
- **[Materialbörse](Materialboerse)** — org-weiter Marktplatz: Überschüsse aus dem Lager zum Tausch freigeben, Angebote anderer entdecken und Interesse anmelden. Standort bleibt privat, Interessenten-Namen sieht nur der Anbieter.
- **[Bedarf & Spenden](Bedarf-und-Spenden)** — Einheiten melden, was ihnen fehlt; Mitglieder sagen Materialspenden zu (auch direkt aus dem eigenen Lager), die Einheit bestätigt sie ins Lager. Monatsstatistik, standardmäßig ausgeschaltet.
- **[Ankauf](Ankauf)** — Handelsbeauftragte kaufen für freigegebene Bedarfe bei externen Partnern ein: Geschäft mit Risikoklasse, Mittel als Bankanträge im Vier-Augen-Prinzip, Lieferung und Annahme durch die Einheit, Abrechnung mit Rückfluss, Monatsbericht. Standardmäßig ausgeschaltet.
- **[Hangar](Hangar)** — eine Seite mit den Tabs **„Meine Schiffe"** (eigene Flotte, serverseitig durchsuch- und seitenweise ladbar, Filter nach Einsatzbereitschaft) und **„Org-Einheit"** (die Flotte aller sichtbaren Org-Einheiten); Import aus den gängigen Flotten-Exporten, Konzeptschiffe und die Loaner, die das Basetool dir nach der Loaner-Matrix von RSI gibt.
- **[Sternenkarte](Sternenkarte)** — alle Systeme, Planeten, Monde und Orte auf einer Karte: Ausrüstung, Preise, Läden und Bestand je Ort, in der Aufsicht, als Schema oder in 3D, dazu Entfernung und Flugzeit messen.
- **[Patchwechsel](Patchwechsel)** — wie das Basetool einem Star-Citizen-Patch folgt: Wipe von Lager und ingame gekauften Schiffen, abgebrochene Raffinerieaufträge, Währungs-Wipe in Bank und aUEC-Aufträgen, zurückgesetzter Ruf und die Wahl deiner neuen Home Location.
- **[Persönliches Inventar](Persoenliches-Inventar)** — private Items *und* freigeschaltete Crafting-Baupläne (mit Import).
- **[Mein Ruf](Mein-Ruf)** — deine Rufstufe je Fraktion und Bereich aus dem Spiel.
- **[Verbundene Anwendungen](Verbundene-Anwendungen)** — Anwendungen wie VerseKit oder der SC Extractor, die du mit deinem Konto verbunden hast: was sie dürfen, ihre Installationen, und jederzeit trennen.
- **[Kartellbank](Kartellbank)** — internes Bankwesen mit eigenem Bankpersonal: Konten für Staffeln, SKs, Bereiche, das Kartell und die Bank selbst (keine Konten für einzelne Spieler), Buchungen samt Halterverwahrung, Ein-/Auszahlungs- und Transfer-Anträge mit Freigabe-Limits sowie konfigurierbarer Kontosichtbarkeit. Über die **Bank meiner Einheit** sieht jedes Mitglied die für es freigegebenen Konten und stellt Anträge.
- **[Star-Citizen-Links](Star-Citizen-Links)** — hilfreiche Websites rund um Star Citizen (UEX, Erkul, SCMDB, FleetYards, KRT OpSec und mehr) mit Logo und kurzer Beschreibung, als Link in der Fußleiste.
- **[Benachrichtigungen](Benachrichtigungen)** — die Glocke oben rechts und die Übersichtsseite „Benachrichtigungen".
- **Protokollierung** — Änderungen in Bank, Lager, Aufträgen, Raffinerie, Mein Inventar, Missionen, Operationen, Rollen & Mitgliedern, Materialbörse, Hangar, Blueprints, Verbundenen Anwendungen, Bedarf & Spenden, Ankauf und Ruf werden lückenlos und unveränderbar protokolliert.
- **[Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz)** — eine vollständige Kopie deiner Daten als PDF oder JSON herunterladen, die Löschung des Kontos beantragen und nachsehen, wie lange welche Daten gespeichert bleiben.
- **[Desktop-Extractor](Desktop-Extractor)** — Werkzeuge, die Daten (Raffinerie-Screenshots, Baupläne) ins Basetool einspeisen.
- **[Web-App installieren](Web-App-installieren)** — das Basetool als App auf dem Startbildschirm, auf jedem Gerät: eigenes Symbol, eigenes Fenster, voller Funktionsumfang.
- **[Basetool als App installieren (PWA)](Android-App)** — die frühere Android-App ist eingestellt und kann sich nicht mehr anmelden; auf dem Handy nimmst du die Web-App.

---

## Sprache wechseln

Unten im Menü, in deiner Nutzerzeile, findest du den **DE/EN-Switcher**. Die App ist komplett zweisprachig (Deutsch ist Default). Die Auswahl wird in einem Cookie gemerkt.

---

## Hilfe & Mitarbeit

- **Bug oder Wunsch?** [Issues im GitHub-Repo](https://github.com/krt-profit/basetool/issues)
- **Sicherheitsmeldung?** Bitte vertraulich via [Private Vulnerability Reporting](https://github.com/krt-profit/basetool/security)

---

Navigation: links in der Seitenleiste des Wikis.
