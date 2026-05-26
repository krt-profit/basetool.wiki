# Rollen & Berechtigungen

Das Basetool kennt **sechs Rollen** plus zwei manuell vergebbare Flags.

## Die Rollen

| Rolle (deutsch) | Technisch (Keycloak) | Wer | Typische Aufgaben |
|---|---|---|---|
| **Admin** | `ADMIN` | Staffel-Lead, IT | Alles. Pflegt Stammdaten, Mitglieder, Systemeinstellungen. |
| **Offizier** | `OFFICER` | Führungsebene | Staffel-interne Verwaltung: Einsätze leiten, Hangar/Lager schreiben. **Kein** Zugriff mehr auf Stammdaten/Admin-Bereich seit Phase-4-Lockdown. |
| **Logistiker** | `LOGISTICIAN` | Logistik-Crew | Lager, Raffinerie, Warenaufträge. Per Hierarchie automatisch für Admin/Offizier. |
| **Einsatz-Manager** | `MISSION_MANAGER` | Einsatz-Planung | Globale Einsatz-Verwaltung. Per Hierarchie automatisch für Admin/Offizier. |
| **Staffel-Mitglied** | `SQUADRON_MEMBER` | Aktives Staffelmitglied | Eigene Einsätze anlegen, Hangar pflegen, Lager ansehen, Warenaufträge erstellen. |
| **Gast** | `GUEST` | Default | Sehr wenige Lese-Endpunkte (z.B. öffentliche Einsätze). |

## Rollenhierarchie

```
ADMIN > LOGISTICIAN
OFFICER > LOGISTICIAN
ADMIN > MISSION_MANAGER
OFFICER > MISSION_MANAGER
```

Heißt: Admins/Offiziere **erben** alle Logistiker- und Einsatz-Manager-Rechte automatisch. Du musst diese Rollen nicht explizit zuweisen.

## Zwei zusätzliche Flags (`is_logistician`, `is_mission_manager`)

Admins können einem Mitglied über die [Mitgliederverwaltung](Administration#mitgliederverwaltung) die Rolle Logistiker oder Einsatz-Manager auch **unabhängig** von Keycloak vergeben — das ist nützlich für Crew-Mitglieder, die keinen Keycloak-Rollensatz brauchen.

## Matrix: Wer sieht/macht was?

| Funktion | Gast | Staffel-Mitglied | Logistiker | Offizier | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Öffentliche Einsätze ansehen | x | x | x | x | x |
| Einsatz anlegen (eigener) | | x | x | x | x |
| Alle Einsätze verwalten | | | | x | x |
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
| Beförderungssystem pflegen | | | | x** | x |
| Aktive Staffel umschalten | | | | | x |

\* Hangar-Schreiben ist seit dem Multi-Squadron-Umbau auf **Admin** verengt. Offiziere behalten nur die Aktion **„Alle Fitted-Status zurücksetzen"** (`resetAllFittedStatus`).

\** Offiziere können das Beförderungssystem ihrer eigenen Staffel pflegen (Themenbereiche / Bewertungen / Rangvoraussetzungen). System-weite Beförderungssystem-Settings (z.B. Feature pro Staffel an/aus) bleiben Admin.

## Default-Rolle

Wer sich neu via Keycloak anmeldet und noch keine Rolle hat, bekommt automatisch **Gast**. Ein Admin muss die richtige Rolle vergeben, damit du loslegen kannst.

## Ränge (Ranks)

Offiziere haben Ränge **1–12**, Staffel-Mitglieder haben Ränge **13–20**. Der Rang ist eine Anzeige-Ordnung und beeinflusst die Sortierung in Listen.

---

Die ausführliche, in der Codebase verifizierte Matrix mit allen Endpunkten liegt im Repo unter [ROLES_AND_PERMISSIONS.md](https://github.com/krt-iri/basetool/blob/main/ROLES_AND_PERMISSIONS.md).
