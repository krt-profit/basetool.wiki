# Beförderungssystem

Sidebar-Gruppe **„Beförderung"** — das Bewertungs- und Beförderungssystem der **Staffel**. Es zeigt, welche fachlichen Schwerpunkte („Themenbereiche") welche Stufen-Anforderungen pro Rang haben — und wie weit du selbst auf jeder Skala bist.

> **Nur Staffeln:** Das Beförderungssystem gibt es ausschließlich für Staffeln. **Spezialkommandos sind dauerhaft ausgeschlossen.**

> **Pro Staffel ab-/zuschaltbar:** Ein Admin kann das Feature je Staffel deaktivieren ([Systemeinstellungen](Administration#systemeinstellungen), „Beförderungssystem pro Staffel"). Ist es für deine Staffel aus, fehlt die Gruppe **Beförderung** in der Sidebar.

## Streng staffel-bezogen

Das gesamte Beförderungssystem ist **durchgängig staffelbezogen**: jede Staffel führt ihr eigenes System (Themenbereiche, Kategorien, Level-Inhalte, Rangvoraussetzungen, Bewertungen) und sieht ausschließlich die eigenen Daten. Es gibt **keine** staffelübergreifende Vermischung.

- **Mitglied/Offizier** sehen nur das System ihrer **eigenen Staffel(n)**. Wer zwei Staffeln angehört, sieht beide; welche dabei als aktive Staffel gilt (für Anzeige und automatische Zuweisung), folgt der Auswahl „Aktive Org-Einheit" in der Sidebar, sonst der alphabetisch ersten Staffel.
- **Admins** sehen das System der in der Sidebar gewählten Staffel (siehe [Organisation](Organisation)). Ist „Alle Org-Einheiten" gewählt, zeigen die Seiten einen **„Staffel wählen"-Hinweis** statt einer Vermischung aller Staffeln.
- Ein **Nutzer ohne Staffelzugehörigkeit, der kein Admin ist**, hat **kein** eigenes Beförderungssystem: die Gruppe ist ausgeblendet, und ein direkter Seitenaufruf wird abgewiesen.

## Konzept

Das System hat drei Achsen:

1. **Themenbereiche** — fachliche Schwerpunkte (z. B. „Bergbau", „Combat", „Logistik").
2. **Kategorien** innerhalb eines Themenbereichs — Unterbereiche mit feinerer Granularität.
3. **Stufen / Levels** — pro Kategorie definierte Kompetenz-Stufen mit Beschreibung.

Über die **Rangvoraussetzungen** wird pro Rang festgelegt, welche Mindeststufe je Kategorie erwartet wird.

## Was du als Mitglied siehst

- **Beförderungssystem** — die offizielle Definition aller Themenbereiche/Kategorien/Levels deiner Staffel („Bewertungskategorien"). Aufklappbare Rang-Gruppen unter „Rangvoraussetzungen" zeigen, welcher Rang welche Mindeststufe erwartet.
  - Mit **„Alle ausklappen"** / **„Alle einklappen"** öffnest oder schließt du alle Rang-Gruppen auf einmal.
  - Steht dein Rang fest, ist die Gruppe deines **aktuellen Rangs** hervorgehoben und beim Laden bereits geöffnet.
  - Die Spalte **Anzahl** zeigt je Voraussetzung, wie viele passende Bewertungen für die jeweilige Stufe gefordert sind.
- **Meine Bewertungen** — deine aktuelle Bewertung pro Kategorie, als Badge.
  - **Orange eingefärbte Stufe** = deine Stufe liegt unter der höchsten Mindeststufe, die eine Rangvoraussetzung für diese Kategorie verlangt. Das markiert eine Lücke, an der du arbeiten kannst.
  - **„Keine Stufe"** (grau) = noch keine Bewertung gesetzt.

### Beförderbarkeit (auf „Meine Bewertungen")

Oben auf der Seite steht der Abschnitt **Beförderbarkeit**. Er zeigt pro Rangsprung (z. B. „Rang 20 → Rang 19"), ob du die hinterlegten Rangvoraussetzungen schon erfüllst — auf Basis deiner aktuellen Bewertungen.

- Pro Rangsprung gibt es eine eigene Karte mit einem Status:
  - **Beförderbar** (grün) — alle Voraussetzungen für diesen Sprung sind erfüllt.
  - **Voraussetzungen offen** (orange) — es fehlt noch mindestens eine Kategorie/Stufe.
  - **Keine Regeln definiert** (grau) — für diesen Sprung wurden (noch) keine Rangvoraussetzungen hinterlegt.
- Eine **Fortschrittsleiste** je Karte zeigt, wie viele der geforderten Bewertungen du insgesamt schon zusammen hast.
- Eine **Tabelle** schlüsselt die Voraussetzungen auf: Themenbereich, Kategorie, geforderte **Mindeststufe**, **deine Stufe**, die Spalte **Erfüllt** (deine erreichte Anzahl im Verhältnis zur geforderten, z. B. `1 / 3`) und die Beschreibung. So siehst du genau, welche Kategorien dir noch fehlen.
- Steht ein Rang als **dein Rang** fest, ist die Karte deines **nächsten Sprungs** markiert („Dein nächster Sprung"), damit du gleich das Relevante im Blick hast.
- Mit dem Schalter **Nur offene Voraussetzungen** blendest du erfüllte Voraussetzungen aus und siehst nur noch das, woran du arbeiten musst. Der Schalter wird **pro Browser gemerkt** und ist beim nächsten Besuch wieder so gesetzt.

Darunter folgt wie gehabt **Meine Stufen je Kategorie** mit deiner Stufe und der maximal benötigten Stufe je Kategorie.

## Was Offiziere/Admin zusätzlich sehen (in der Sidebar)

- **Bewertungsverwaltung** — Mitglieder bewerten / Stufen setzen. Die Bewertungsmatrix führt ausschließlich die **einfachen Mitglieder** einer Staffel: Offiziere und Admins werden ausgeblendet, weil sie die Bewertung durchführen und nicht selbst bewertet werden.
  - **Suche** — ein Suchfeld („Mitglieder nach Name filtern…") filtert die Liste nach Mitgliedsname.
  - **Filter** — die Schalter **Nur Beförderbare** und **Nur ohne Bewertung** grenzen die Liste auf die Mitglieder ein, die gerade interessant sind. Suche und Filter wirken zusammen. Filter, Sortierung und der Auf-/Zuklapp-Zustand werden **pro Browser gemerkt** und bleiben auch über das Schließen des Browsers hinaus erhalten (die Suche startet bewusst leer).
  - **Sortierung** — ein Klick auf die Spaltenüberschrift **Mitglied** schaltet die Reihenfolge durch: Original → Name A–Z → Name Z–A → Rang aufsteigend → Rang absteigend.
  - **„Alle ausklappen"** / **„Alle einklappen"** — klappt alle Mitglieds-Zeilen auf einmal auf oder zu.
  - **Bulk-Bearbeitung** — über die Auswahl-Kästchen markierst du mehrere Mitglieder, wählst im eingeblendeten Bereich eine **Kategorie** und eine **Stufe** und setzt sie mit **„Auf Auswahl anwenden"** in einem Schritt für alle ausgewählten Mitglieder. Vor dem Speichern erscheint eine Rückfrage; **„Auswahl aufheben"** verwirft die Markierung wieder.
  - **„CSV-Export"** — exportiert die aktuelle Mitgliederliste (Name, Rang, Beförderbarkeit, zuletzt bewertet) als CSV-Datei zum Weiterverarbeiten.
- **Themenbereiche** (Seite „Themenbereiche verwalten") — Themenbereiche/Kategorien/Levels pflegen.
  - **Reihenfolge ändern** — Themenbereiche und Kategorien lassen sich über Pfeil-Schaltflächen (hoch/runter) umsortieren; die Reihenfolge bestimmt, wie sie auf allen Seiten erscheinen.
  - **Stufeninhalte bearbeiten** — je Kategorie pflegst du direkt in Textfeldern die Beschreibung für Stufe A, B und C. Geänderte Felder werden als ungespeichert markiert und einzeln gespeichert.
  - **Alle aus-/einklappen** — klappt alle Themenbereich-Karten gemeinsam auf oder zu.
- **Rangvoraussetzungen** — pro Rang die geforderte Mindeststufe je Kategorie definieren.
  - **Anwendungsbereich** — beim Anlegen/Bearbeiten legst du fest, worauf die Regel zielt: **beide Felder leer** = globale Regel; **nur Themenbereich** = gilt für den ganzen Themenbereich; **Themenbereich + Kategorie** = gilt nur für diese eine Kategorie.
  - **Anzahl** — gibt an, wie viele Bewertungen, die die geforderte Mindeststufe erreichen, im gewählten Anwendungsbereich vorliegen müssen, damit die Voraussetzung erfüllt ist (z. B. „2" = zwei passende Bewertungen nötig). Diese Anzahl steht in der Übersichtstabelle in der Spalte **Anzahl** und taucht auf „Meine Bewertungen" als `erreicht / gefordert` in der Spalte **Erfüllt** wieder auf.
  - **Alle löschen** — entfernt mit einem Schritt sämtliche Voraussetzungen eines kompletten Rangsprungs (Gruppen-Löschung), nach Rückfrage.

Offiziere pflegen die Einträge und Bewertungen **ihrer eigenen Staffel(n)** (staffel-gescopt). Gehört ein Offizier zwei Staffeln an, muss er vor dem **Anlegen** eines Themenbereichs oder einer Rangvoraussetzung zuerst die Ziel-Staffel unter „Aktive Org-Einheit" wählen, damit der neue Eintrag der richtigen Staffel zugeordnet wird. Das Feature pro Staffel an-/abzuschalten bleibt Admin-only.

## Wer darf was?

| Aktion | Mitglied | Offizier | Admin |
|---|:-:|:-:|:-:|
| Eigene Bewertungen sehen (eigene Staffel) | x | x | x |
| Beförderungssystem ansehen (eigene Staffel) | x | x | x |
| Mitglieder bewerten (eigene Staffel) | | x | x |
| Bewertungen anderer ansehen, Mitglieder-Liste (eigene Staffel) | | x | x |
| Themenbereiche / Rangvoraussetzungen pflegen (eigene Staffel) | | x | x |
| Beförderungssystem pro Staffel an/aus | | | x |

Mitglied = KRT-Mitglied; Logistiker-/Einsatz-Manager-Flags geben hier **keine** Zusatzrechte. Offiziere wirken nur auf ihre eigene Staffel; Admins auf die gewählte Staffel (bei „Alle Org-Einheiten" erscheint der „Staffel wählen"-Hinweis).

Die maßgebliche Rechte-Matrix steht in [Rollen und Berechtigungen](Rollen-und-Berechtigungen) sowie in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.

## Hinweise

- **Alle Änderungen werden protokolliert.** Anlegen, Bearbeiten und Löschen von Themenbereichen, Kategorien, Stufen-Inhalten und Rangvoraussetzungen sowie das Setzen und Entfernen von Bewertungen erscheinen als eigener Reiter „Beförderung" im Aktivitätsprotokoll (Admin → Audit-Logs), inklusive Zeitraum-Export. Mehr dazu unter [Administration](Administration).
- Bei parallelen Änderungen kann ein Speichern mit dem Hinweis „Konflikt: Jemand war schneller" scheitern — lade über „Aktuelle Werte laden" den aktuellen Stand und übernimm deine Änderung erneut.
- Mehr zur aktiven Org-Einheit und zur Org-Struktur: [Organisation](Organisation) und [Administration](Administration).
