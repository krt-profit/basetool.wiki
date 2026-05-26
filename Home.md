# Profit Basetool — Handbuch

Willkommen im Handbuch für das **Profit Basetool**, die Staffel-Management-App des Profit Bereichs von DAS KARTELL für *Star Citizen*. Diese Wiki-Seiten erklären, wie du die App als Staffel-Mitglied, Logistiker, Einsatz-Manager, Offizier oder Admin benutzt.

---

## Schnelleinstieg nach Rolle

- **Du bist neu hier?** Lies zuerst [Erste Schritte](Erste-Schritte) und [Rollen & Berechtigungen](Rollen-und-Berechtigungen).
- **Staffel-Mitglied** — täglicher Ablauf: [Einsätze](Einsaetze) ansehen, [Hangar](Hangar) pflegen, [Persönliches Inventar](Persoenliches-Inventar), eigene [Bewertungen](Befoerderungssystem) prüfen.
- **Einsatz-Manager** — [Einsätze](Einsaetze) planen, durchführen, abrechnen.
- **Logistiker** — [Warenaufträge](Warenauftraege), [Raffinerie](Raffinerie), [Lager](Lager).
- **Offizier** — alles oben plus Missions-Verwaltung, Hangar-Schreibrechte. Admin-Stammdaten sind seit dem Phase-4-Lockdown nur für Admins zugänglich.
- **Admin** — voller Zugriff plus [Administration](Administration), Staffel-Kontext-Switcher (siehe [Erste Schritte](Erste-Schritte#staffel-kontext)).

---

## Wichtige Konzepte (kurz)

| Begriff | Was es bedeutet |
|---|---|
| **Staffel-Kontext** | Du siehst per Default nur Daten deiner eigenen Staffel. Admins können umschalten oder „Alle Staffeln" wählen — siehe das Chip oben rechts und den Switcher in der Sidebar. Öffentliche Missionen sind staffelübergreifend sichtbar. |
| **Rollenhierarchie** | `ADMIN > LOGISTICIAN`, `OFFICER > LOGISTICIAN`, `ADMIN > MISSION_MANAGER`, `OFFICER > MISSION_MANAGER` — Admins/Officer erben automatisch die Rechte. Volle Matrix: [Rollen & Berechtigungen](Rollen-und-Berechtigungen). |
| **SSO via Keycloak** | Login läuft über Keycloak — kein lokales Passwort. Eine abgelaufene Session erkennt die App und versucht einen stillen Re-Login. |
| **Alle Zeiten in UTC** | Server-seitig wird alles in UTC gespeichert. Im Browser wird auf deine Lokalzeit (Europe/Berlin im Default) umgerechnet. |
| **Optimistic Locking** | Änderungen tragen eine Versionsnummer. Wenn jemand anders parallel speichert, kriegst du einen Konflikt-Hinweis — siehe [FAQ](FAQ-und-Troubleshooting#warum-bekomme-ich-einen-409-konflikt-fehler). |

---

## Sprache wechseln

Unten in der Sidebar findest du den **DE/EN-Switcher**. Die App ist komplett zweisprachig (Deutsch ist Default). Die Auswahl wird per URL-Parameter `?lang=de` bzw. `?lang=en` gemerkt.

---

## Hilfe & Mitarbeit

- **Bug oder Wunsch?** [Issues im GitHub-Repo](https://github.com/krt-iri/basetool/issues)
- **Letzte Änderungen** — siehe [CHANGELOG](https://github.com/krt-iri/basetool/blob/main/CHANGELOG.md)
- **Sicherheitsmeldung?** Bitte vertraulich via [Private Vulnerability Reporting](https://github.com/krt-iri/basetool/security)

---

Navigation: links in der Sidebar.
