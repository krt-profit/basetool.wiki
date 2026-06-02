# Blueprint-Verfügbarkeit

`/blueprint-overview` — eine **Führungs-Übersicht**: welche Crafting-Baupläne sind innerhalb deiner Org-Einheit verfügbar, und **wer** hat sie? Gedacht für die Planung („Wer kann das bauen?"), nicht als persönliche Liste — die führst du unter [Persönliches Inventar → Blueprints](Persoenliches-Inventar#blueprints).

## Wer sieht die Seite?

Der Menüpunkt **Blueprint-Verfügbarkeit** (Sidebar) erscheint nur für:

- **Offiziere** — für ihre **Staffel**,
- **SK-Leads** — für ihre **SK** (bzw. alle SKs, die sie leiten),
- **Admins** — für **alle** Org-Einheiten bzw. die im [Bereichs-Switcher](Erste-Schritte#bereich--aktiver-kontext) angepinnte.

Einfache Mitglieder und reine Logistiker (ohne Lead- bzw. Offiziers-Rolle) sehen den Menüpunkt **nicht**. Die Sichtbarkeit folgt exakt der [Rollen-Matrix](Rollen-und-Berechtigungen#matrix-wer-siehtmacht-was).

## So liest du die Übersicht

- **Tabelle** — eine Zeile je Blueprint mit dem Produktnamen und der Spalte **Verfügbar bei** (bei wie vielen Mitgliedern deiner Org-Einheit der Bauplan vorhanden ist). Wie *oft* jemand ihn besitzt, ist bewusst nebensächlich — es geht um die reine Verfügbarkeit.
- **Suche** — das Feld über der Tabelle filtert die Blueprints sofort beim Tippen (rein clientseitig, kein Reload).
- **Details / Besitzer** — ein Klick auf **Details** klappt die Zeile auf und lädt die **Besitzer** nach: die Mitglieder deiner Org-Einheit, die diesen Bauplan haben. Angezeigt wird nur der **Anzeigename** — keine E-Mail, kein Account-Kürzel.

## Scope — was „deine Org-Einheit" heißt

- **Offizier** → nur die eigene Staffel.
- **SK-Lead** → nur die geleitete(n) SK — **nicht** automatisch die eigene Staffel (dafür bräuchtest du dort die Offiziers-Rolle).
- **Admin** → ohne Pin alle Org-Einheiten zusammen; mit gesetztem Pin nur die angepinnte (Staffel **oder** SK). Im „Alle"-Modus weist ein Hinweis über der Tabelle darauf hin, dass die Aggregation alle Org-Einheiten umfasst.

> Datenquelle ist die persönliche Blueprint-Liste jedes Mitglieds (siehe [Persönliches Inventar → Blueprints](Persoenliches-Inventar#blueprints)). Pflegt ein Mitglied seine freigeschalteten Baupläne nicht, taucht es hier auch nicht auf.
