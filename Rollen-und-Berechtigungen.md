# Rollen & Berechtigungen

Das Basetool kennt **sechs Rollen** plus zwei manuell vergebbare Flags.

## Die Rollen

| Rolle | Wer | Typische Aufgaben |
|---|---|---|
| **Admin** | Squadron-Lead, IT | Alles. Pflegt Stammdaten, Mitglieder, Systemeinstellungen. |
| **Officer** | Führungsebene | Staffel-interne Verwaltung: Missionen leiten, Hangar/Lager schreiben. **Kein** Zugriff mehr auf Stammdaten/Admin-Bereich seit Phase-4-Lockdown. |
| **Logistician** | Logistik-Crew | Lager, Raffinerie, Warenaufträge. Per Hierarchie automatisch für Admin/Officer. |
| **Mission Manager** | Mission-Plan-Crew | Globale Missionsverwaltung. Per Hierarchie automatisch für Admin/Officer. |
| **Squadron Member** | Aktives Staffelmitglied | Eigene Missionen anlegen, Hangar pflegen, Lager ansehen, Warenaufträge erstellen. |
| **Guest** | Default | Sehr wenige Lese-Endpunkte (z.B. öffentliche Missionen). |

## Rollenhierarchie

```
ADMIN > LOGISTICIAN
OFFICER > LOGISTICIAN
ADMIN > MISSION_MANAGER
OFFICER > MISSION_MANAGER
```

Heißt: Admins/Officer **erben** alle Logistician- und Mission-Manager-Rechte automatisch. Du musst diese Rollen nicht explizit zuweisen.

## Zwei zusätzliche Flags (`is_logistician`, `is_mission_manager`)

Admins können einem Member über die [Mitgliederverwaltung](Administration#mitgliederverwaltung) die Rolle Logistician oder Mission Manager auch **unabhängig** von Keycloak vergeben — das ist nützlich für Crew-Mitglieder, die keinen Keycloak-Rollensatz brauchen.

## Matrix: Wer sieht/macht was?

| Funktion | Guest | Member | Logistician | Officer | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Öffentliche Missionen ansehen | x | x | x | x | x |
| Mission anlegen (eigene) | | x | x | x | x |
| Alle Missionen verwalten | | | | x | x |
| Warenauftrag anlegen | x | x | x | x | x |
| Warenauftrag bearbeiten | | | x | x | x |
| Warenauftrag löschen | | | | | x |
| Raffinerieauftrag verwalten | | | x | x | x |
| Hangar lesen | | x | x | x | x |
| Hangar schreiben | | | | | x* |
| Lager ansehen | | x | x | x | x |
| Lager bearbeiten | | | x | x | x |
| Persönl. Inventar (eigenes) | | x | x | x | x |
| Mitglieder pflegen | | | | | x |
| Stammdaten (Materialien, Orte, UEX, Schiffe) | | | | | x |
| Promotion-System pflegen | | | | x** | x |
| Aktive Staffel umschalten | | | | | x |

\* Hangar-Schreiben ist seit dem Multi-Squadron-Umbau auf **Admin** verengt. Officer behalten nur die Aktion **„Alle Fitted-Status zurücksetzen"** (`resetAllFittedStatus`).

\** Officer können das Promotion-System ihrer eigenen Staffel pflegen (Themenbereiche / Bewertungen / Rangvoraussetzungen). System-weite Promotion-Settings (z.B. Feature pro Staffel an/aus) bleiben Admin.

## Default-Rolle

Wer sich neu via Keycloak anmeldet und noch keine Rolle hat, bekommt automatisch **Guest**. Ein Admin muss die richtige Rolle vergeben, damit du loslegen kannst.

## Ränge (Ranks)

Officer haben Ränge **1–12**, Squadron Member haben Ränge **13–20**. Der Rang ist eine Anzeige-Ordnung und beeinflusst die Sortierung in Listen.

---

Die ausführliche, in der Codebase verifizierte Matrix mit allen Endpunkten liegt im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-iri/basetool/blob/main/ROLES_AND_PERMISSIONS.md).
