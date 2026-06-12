# Profit Basetool — Handbuch

Willkommen im Handbuch für das **Profit Basetool**, die Staffel-Management-App des Profit-Bereichs von DAS KARTELL für *Star Citizen*. Diese Wiki-Seiten erklären, wie du die App als Staffel-Mitglied, Logistiker, Einsatz-Manager, Offizier oder Admin benutzt.

---

## Schnelleinstieg nach Rolle

- **Du bist neu hier?** Lies zuerst [Erste Schritte](Erste-Schritte), [Rollen & Berechtigungen](Rollen-und-Berechtigungen) und [Spezialkommandos & Bereiche](Spezialkommandos).
- **Staffel-Mitglied** — täglicher Ablauf: [Einsätze](Einsätze) ansehen und beitreten, [Hangar](Hangar) pflegen, [Persönliches Inventar](Persoenliches-Inventar) und Baupläne führen, eigene [Bewertungen](Befoerderungssystem) prüfen.
- **Einsatz-Manager** — [Einsätze](Einsätze) planen, durchführen und über [Operationen](Operationen) abrechnen (Finanzen & Auszahlungen).
- **Logistiker** — [Warenaufträge](Warenauftraege) (inkl. Item-Aufträge und Material-Eintragungen), [Raffinerie](Raffinerie), [Lager](Lager).
- **Offizier** — alles oben plus stafffelinterne Einsatz-Verwaltung. Der Admin-Bereich (Stammdaten) ist seit dem Phase-4-Lockdown Admins vorbehalten; Offiziere behalten das [Beförderungssystem](Befoerderungssystem) der eigenen Staffel.
- **Admin** — voller Zugriff plus [Administration](Administration) und Bereichs-Switcher (siehe [Erste Schritte](Erste-Schritte#bereich--aktiver-kontext)).

---

## Wichtige Konzepte (kurz)

| Begriff | Was es bedeutet |
|---|---|
| **Org-Einheit / Bereich** | Daten gehören einer *Org-Einheit*: einer **Staffel** oder einem **Spezialkommando (SK)**. Du siehst per Default die Daten deiner eigenen Org-Einheit(en). Das Chip oben rechts (`Bereichskontext`) zeigt deinen aktiven Bereich mit `Staffel`- oder `SK`-Markierung; bist du in mehreren, kannst du in der Sidebar umschalten. Siehe [Spezialkommandos & Bereiche](Spezialkommandos). |
| **Rollenhierarchie** | `ADMIN > LOGISTICIAN`, `OFFICER > LOGISTICIAN`, `ADMIN > MISSION_MANAGER`, `OFFICER > MISSION_MANAGER` — Admins/Offiziere erben automatisch die Rechte. Volle Matrix: [Rollen & Berechtigungen](Rollen-und-Berechtigungen). |
| **Kontextuelle Rechte** | Logistiker und Einsatz-Manager sind **Flags pro Mitgliedschaft**, nicht globale Rollen — sie gelten gescopt auf die Org-Einheit, in der das Flag gesetzt ist. Ein **SK-Lead** ist in seinem SK automatisch Logistiker *und* Einsatz-Manager. |
| **SSO via Keycloak** | Login läuft über Keycloak — kein lokales Passwort. Eine abgelaufene Session erkennt die App und versucht einen stillen Re-Login. |
| **Alle Zeiten in UTC** | Server-seitig wird alles in UTC gespeichert. Im Browser wird auf deine Lokalzeit (`Europe/Berlin` im Default) umgerechnet. |
| **Optimistic Locking** | Änderungen tragen eine Versionsnummer. Wenn jemand anders parallel speichert, kriegst du einen Konflikt-Hinweis — siehe [FAQ](FAQ-und-Troubleshooting#warum-bekomme-ich-einen-409-konflikt-fehler). |

---

## Was die App kann (Überblick)

- **[Einsätze](Einsätze)** — Operationen planen, Teilnehmer (auch Gäste ohne Login) verwalten, Schiffe/Crew/Frequenzen zuordnen, Finanzen erfassen.
- **[Operationen](Operationen)** — mehrere Einsätze zu einer Kampagne bündeln und zentral abrechnen: Profit-Verteilung, Auszahlungen, Überweisungsgebühr.
- **[Warenaufträge](Warenauftraege)** — Material- und Item-Beschaffung; Spezialkommando-Aufträge als gemeinsame Warteschlange, an der sich Staffeln per Eintragung beteiligen.
- **[Raffinerie](Raffinerie)** — Refining-Jobs planen, per [Screenshot-Import](Raffinerie#screenshot-import) vorbefüllen und das Ergebnis ins Lager buchen.
- **[Lager](Lager)** & **[Handel](Materialien)** — Bestände führen; Preis-Übersicht und Profitberechnung über UEX-Daten.
- **[Hangar](Hangar)** — eigene Flotte + Staffelübersicht; Import aus CCU Game Fleetview, HangarXPLOR, StarJump FleetViewer und Fleetyards.
- **[Persönliches Inventar](Persoenliches-Inventar)** — private Items *und* freigeschaltete Crafting-Baupläne (mit SCMDB-Import).
- **[Blueprint-Verfügbarkeit](Blueprint-Verfuegbarkeit)** — Führungs-Übersicht, welche Baupläne in der eigenen Org-Einheit verfügbar sind (Offiziere/Admins/SK-Leads).
- **[Beförderungssystem](Befoerderungssystem)** — Themenbereiche, Bewertungen und Rangvoraussetzungen (pro Staffel ab-/zuschaltbar).
- **[Organigramm](Organigramm)** — die Funktionsränge des Profit-Bereichs als Diagramm (rein informativ).

---

## Sprache wechseln

Unten in der Sidebar findest du den **DE/EN-Switcher**. Die App ist komplett zweisprachig (Deutsch ist Default). Die Auswahl wird per URL-Parameter `?lang=de` bzw. `?lang=en` umgeschaltet und im Cookie gemerkt.

---

## Hilfe & Mitarbeit

- **Bug oder Wunsch?** [Issues im GitHub-Repo](https://github.com/krt-iri/basetool/issues)
- **Sicherheitsmeldung?** Bitte vertraulich via [Private Vulnerability Reporting](https://github.com/krt-iri/basetool/security)

---

Navigation: links in der Sidebar.
