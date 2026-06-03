# Beförderungssystem

`/promotion/overview` — das Bewertungs- und Beförderungssystem der **Staffel**. Es zeigt, welche Fähigkeiten/Bereiche („Themenbereiche") welche Stufen-Anforderungen pro Rang haben — und wie weit du selbst auf jeder Skala bist. **Jede Staffel hat ihr eigenes System — du siehst ausschließlich das deiner Staffel.**

> **Nur Staffeln:** Das Beförderungssystem gibt es ausschließlich für Staffeln. **Spezialkommandos sind dauerhaft ausgeschlossen.**

> **Pro Staffel getrennt:** Jede Staffel führt ihr eigenes Beförderungssystem; sämtliche Lese- und Bearbeitungsrechte sind auf die jeweilige Staffel begrenzt. Wer **keiner Staffel angehört und kein Admin ist**, hat kein eigenes Beförderungssystem — der Menüpunkt fehlt und ein direkter Seitenaufruf wird blockiert.

> **Pro Staffel ab-/zuschaltbar:** Ein Admin kann das Feature je Staffel deaktivieren ([Admin → Systemeinstellungen](Administration#systemeinstellungen)). Ist es für deine Staffel aus, fehlt der Menüpunkt **Beförderung** in der Sidebar. Ein Admin ohne aktiven Pin (Alle-Staffeln-Modus) sieht das Menü weiterhin, die Seiten zeigen dann aber einen **„Staffel wählen"-Hinweis** statt einer Vermischung aller Staffeln — erst nach Anpinnen einer Staffel erscheint deren System (so lässt sich auch eine gesperrte Staffel wieder freischalten). Ein Admin, der sich in eine deaktivierte Staffel pinnt, sieht dieselbe Sicht wie deren Mitglieder.

## Konzept

Das System hat drei Achsen:

1. **Themenbereiche** — fachliche Schwerpunkte (z. B. „Bergbau", „Combat", „Logistik").
2. **Kategorien** innerhalb eines Themenbereichs — Unterbereiche mit feinerer Granularität.
3. **Stufen / Levels** — pro Kategorie definierte Kompetenz-Stufen mit Beschreibung.

## Was du als Staffel-Mitglied siehst

- **Beförderungssystem** (`/promotion/overview`) — die offizielle Definition aller Themenbereiche/Kategorien/Levels. Aufklappbare Rang-Gruppen zeigen, welcher Rang welche Mindeststufe erwartet.
- **Meine Bewertungen** (`/promotion/my-evaluations`) — deine aktuelle Bewertung pro Kategorie, als Badge.
  - **Orange „weak"-Badge** = deine Stufe liegt unter der höchsten Anforderung deines Rangs. Das markiert eine Lücke, an der du arbeiten kannst.
  - **Graues „none"-Badge** = noch keine Bewertung gesetzt.

## Was Offiziere/Admin zusätzlich sehen (in der Sidebar)

- **Bewertungsverwaltung** (`/promotion/manage`) — Mitglieder bewerten / Stufen setzen.
- **Themenbereiche** (`/promotion/admin/topics`) — Themenbereiche/Kategorien/Levels pflegen.
- **Rangvoraussetzungen** (`/promotion/admin/rank-requirements`) — pro Rang die geforderte Mindeststufe je Kategorie definieren.

Offiziere pflegen die Einträge **ihrer eigenen Staffel** (squadron-scoped). Das Feature pro Staffel an-/abzuschalten bleibt Admin-only.

## Wer darf was?

| Aktion | Staffel-Mitglied | Offizier | Admin |
|---|:-:|:-:|:-:|
| Eigene Bewertungen sehen | x | x | x |
| Beförderungssystem ansehen | x | x | x |
| Mitglieder bewerten (eigene Staffel) | | x | x |
| Themenbereiche / Rangvoraussetzungen pflegen (eigene Staffel) | | x | x |
| Beförderungssystem pro Staffel an/aus | | | x |

Alle Lese-Aktionen sind **staffel-gescopt**: Mitglieder und Offiziere sehen nur die Daten ihrer eigenen Staffel, Admins die der aktiv angepinnten Staffel (ohne Pin: „Staffel wählen"-Hinweis). Wer keiner Staffel angehört und kein Admin ist, sieht gar kein Beförderungssystem.
