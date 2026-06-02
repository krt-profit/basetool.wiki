# Beförderungssystem

`/promotion/overview` — das Bewertungs- und Beförderungssystem der **Staffel**. Es zeigt, welche Fähigkeiten/Bereiche („Themenbereiche") welche Stufen-Anforderungen pro Rang haben — und wie weit du selbst auf jeder Skala bist.

> **Nur Staffeln:** Das Beförderungssystem gibt es ausschließlich für Staffeln. **Spezialkommandos sind dauerhaft ausgeschlossen.**

> **Pro Staffel ab-/zuschaltbar:** Ein Admin kann das Feature je Staffel deaktivieren ([Admin → Systemeinstellungen](Administration#systemeinstellungen)). Ist es für deine Staffel aus, fehlt der Menüpunkt **Beförderung** in der Sidebar. Ein Admin ohne aktiven Pin sieht das Menü weiterhin (um eine gesperrte Staffel wieder freizuschalten); ein Admin, der sich in eine deaktivierte Staffel pinnt, sieht dieselbe Sicht wie deren Mitglieder.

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
