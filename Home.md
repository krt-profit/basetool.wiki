# Profit Basetool — Handbuch

Willkommen im Handbuch für das **Profit Basetool**, die Staffel-Management-App des Profit-Bereichs von DAS KARTELL für *Star Citizen*. Diese Wiki-Seiten erklären, wie du die App als KRT-Mitglied, Logistiker, Einsatz-Manager, Offizier, Bankpersonal, Bereichs-/Organisationsleitung oder Admin benutzt.

---

## Schnelleinstieg nach Rolle

- **Du bist neu hier?** Lies zuerst [Erste Schritte](Erste-Schritte), [Rollen & Berechtigungen](Rollen-und-Berechtigungen) und [Organisation](Organisation). Wer sich mit Discord anmelden will: [Discord-Anmeldung](Discord-Anmeldung).
- **KRT-Mitglied** — täglicher Ablauf: [Einsätze](Einsätze) ansehen und beitreten, [Hangar](Hangar) pflegen, [Persönliches Inventar](Persoenliches-Inventar) und Baupläne führen, eigene [Bewertungen](Befoerderungssystem) prüfen, [Raffinerie](Raffinerie) und [Lager](Lager) nutzen. Du kannst in **bis zu zwei Staffeln** und beliebig vielen Spezialkommandos sein.
- **Einsatz-Manager** — [Einsätze](Einsätze) planen, durchführen und über [Operationen](Operationen) abrechnen (Finanzen & Auszahlungen).
- **Logistiker** — [Warenaufträge](Warenauftraege) (inkl. Item-Aufträge und Material-Eintragungen), [Raffinerie](Raffinerie), [Lager](Lager).
- **Offizier** — alles oben plus stafffelinterne Einsatz-Verwaltung und das [Beförderungssystem](Befoerderungssystem) der eigenen Staffel. Führungsränge der eigenen Staffel (Kommandoleiter/Stellvertreter/Ensigns, Kommandogruppen) ernennen Staffelleiter auf der Seite **Leitung** (Organisation → Leitung). Der Admin-Bereich (Stammdaten) ist Admins vorbehalten.
- **Bereichsleitung / Organisationsleitung** — offiziersgleiche Sicht auf alle untergeordneten Einheiten (Bereich bzw. alles), eigene Daten, Ebenen-Bankkonto. Sie vergeben die ihnen zustehenden Führungsränge ebenfalls auf der Seite **Leitung** (Organisation → Leitung). Siehe [Organisation](Organisation) und das [Organigramm](Organigramm).
- **Bankpersonal** — Konten, Buchungen und Anträge in der [Kartellbank](Kartellbank).
- **Admin** — voller Zugriff plus [Administration](Administration) (inkl. Organisationsstruktur, Discord-Freigaben, Bank-Administration) und Bereichs-Switcher (siehe [Erste Schritte](Erste-Schritte#bereich--aktiver-kontext)).

---

## Wichtige Konzepte (kurz)

| Begriff | Was es bedeutet |
|---|---|
| **Org-Einheit** | Daten gehören einer *Org-Einheit*: einer **Staffel** oder einem **Spezialkommando (SK)**. Über ihnen steht die Hierarchie **Organisationsleitung (OL) → Bereich → Staffeln/SKs**. Du siehst per Default die Daten deiner eigenen Org-Einheit(en). Der **aktive Bereich** steht im **App-Titel** (oben + Browser-Tab); bist du in mehreren Einheiten, schaltest du in der Sidebar über **„Aktiver Bereich"** um. Siehe [Organisation](Organisation). |
| **Rollenhierarchie** | `ADMIN > LOGISTICIAN`, `OFFICER > LOGISTICIAN`, `ADMIN > MISSION_MANAGER`, `OFFICER > MISSION_MANAGER`, `ADMIN > BANK_MANAGEMENT > BANK_EMPLOYEE` — höhere Rollen erben automatisch. Volle Matrix: [Rollen & Berechtigungen](Rollen-und-Berechtigungen). |
| **Kontextuelle Rechte** | Logistiker und Einsatz-Manager sind **Flags pro Mitgliedschaft**, nicht globale Rollen — sie gelten gescopt auf die Org-Einheit, in der das Flag gesetzt ist. Ein **SK-Lead** ist in seinem SK automatisch Logistiker *und* Einsatz-Manager. |
| **Leitungs-Kaskade** | **Bereichsleitung** hat offiziersgleiche Zuständigkeit über alle Einheiten **ihres Bereichs**, die **Organisationsleitung** über **alle** — ohne Admin-Rechte. Siehe [Organisation](Organisation). |
| **SSO via Keycloak** | Login läuft über Keycloak — kein lokales Passwort. Zusätzlich gibt es den [Discord-Login](Discord-Anmeldung). Eine abgelaufene Session erkennt die App und versucht einen stillen Re-Login. |
| **Alle Zeiten in UTC** | Server-seitig wird alles in UTC gespeichert. Im Browser wird auf deine Lokalzeit (`Europe/Berlin` im Default) umgerechnet. |
| **Optimistic Locking** | Änderungen tragen eine Versionsnummer. Wenn jemand anders parallel speichert, kriegst du einen Konflikt-Hinweis — siehe [FAQ](FAQ-und-Troubleshooting#warum-bekomme-ich-einen-409-konflikt-fehler). |

---

## Was die App kann (Überblick)

- **[Einsätze](Einsätze)** — Operationen planen, Teilnehmer verwalten (auch externe Personen ohne Konto, eingetragen von der Einsatzleitung), Schiffe/Crew/Frequenzen zuordnen, Finanzen erfassen.
- **[Operationen](Operationen)** — mehrere Einsätze zu einer Kampagne bündeln und zentral abrechnen: Profit-Verteilung, Auszahlungen, Überweisungsgebühr.
- **[Warenaufträge](Warenauftraege)** — Material- und Item-Beschaffung; Spezialkommando-Aufträge als gemeinsame Warteschlange, an der sich Staffeln per Eintragung beteiligen.
- **[Raffinerie](Raffinerie)** — Refining-Jobs planen, per Screenshot-Import vorausfüllen und das Ergebnis ins Lager buchen.
- **[Lager](Lager)** & **[Handel](Materialien)** — Bestände führen; Preis-Übersicht, Profitberechnung und Blueprint-Verfügbarkeit über UEX-Daten.
- **[Materialbörse](Materialboerse)** — org-weiter Marktplatz: Überschüsse aus dem Lager zum Tausch freigeben, Angebote anderer entdecken und Interesse anmelden. Standort bleibt privat, Interessenten-Namen sieht nur der Anbieter.
- **[Hangar](Hangar)** — eigene Flotte (serverseitig durchsuch- und seitenweise ladbar) + eine **Org-Einheitsübersicht** über alle sichtbaren Org-Einheiten; Import aus den gängigen Flotten-Exporten.
- **[Persönliches Inventar](Persoenliches-Inventar)** — private Items *und* freigeschaltete Crafting-Baupläne (mit Import).
- **[Beförderungssystem](Befoerderungssystem)** — Themenbereiche, Bewertungen und Rangvoraussetzungen (pro Staffel ab-/zuschaltbar).
- **[Kartellbank](Kartellbank)** — internes Bankwesen mit eigenem Bankpersonal: Konten für Staffeln, SKs, Bereiche, das Kartell und die Bank selbst (keine Konten für einzelne Spieler), Buchungen samt Halterverwahrung, Ein-/Auszahlungs- und Transfer-Anträge mit Freigabe-Limits sowie konfigurierbarer Kontosichtbarkeit.
- **[Organigramm](Organigramm)** — die echte Organisationsstruktur (OL → Bereiche → Staffeln/SKs) als interaktive Ansicht; kontogebundene Sitze spiegeln die auf der Seite **Leitung** vergebenen Führungsränge.
- **[Benachrichtigungen](Benachrichtigungen)** — die Glocke oben rechts und die Inbox unter `/notifications`.
- **Audit-Logs** — das gemeinsame Aktivitätsprotokoll (Administration → System & Daten) protokolliert lückenlos und unveränderbar **zehn** Bereiche: Bank, Lager, Aufträge, Raffinerie, Mein Inventar, Missionen, Operationen, Rollen & Mitglieder, Beförderung und Materialbörse. Nur für Admins, je Bereich mit Filter (Zeitraum/Akteur/Ereignistyp), PDF-/JSON-Export und Aufbewahrungs-Bereinigung. Siehe [Administration](Administration).
- **[Meine Daten & Datenschutz](Meine-Daten-und-Datenschutz)** — eine vollständige Kopie deiner Daten als PDF oder JSON herunterladen, die Löschung des Kontos beantragen und nachsehen, wie lange welche Daten gespeichert bleiben. Für Administratoren zusätzlich: die Löschanträge-Warteschlange und die Personensuche.
- **[Desktop-Extractor](Desktop-Extractor)** — Werkzeuge, die Daten (Raffinerie-Screenshots, Baupläne) ins Basetool einspeisen.
- **[Android-App](Android-App)** — das Basetool am Telefon und am Tablet: dieselben Daten mit denselben Rechten, für Mitglieder gedacht. Die Administration bleibt im Browser.

---

## Sprache wechseln

Unten in der Sidebar findest du den **DE/EN-Switcher**. Die App ist komplett zweisprachig (Deutsch ist Default). Die Auswahl wird per URL-Parameter `?lang=de` bzw. `?lang=en` umgeschaltet und im Cookie gemerkt.

---

## Hilfe & Mitarbeit

- **Bug oder Wunsch?** [Issues im GitHub-Repo](https://github.com/krt-profit/basetool/issues)
- **Sicherheitsmeldung?** Bitte vertraulich via [Private Vulnerability Reporting](https://github.com/krt-profit/basetool/security)

---

Navigation: links in der Sidebar.
