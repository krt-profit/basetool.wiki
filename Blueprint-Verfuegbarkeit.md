# Blueprint-Verfügbarkeit

`/blueprint-overview` — eine **Führungs-Übersicht**: welche Crafting-Baupläne sind innerhalb deiner beaufsichtigten Org-Einheiten verfügbar, und **wer** hat sie? Gedacht für die Planung („Wer kann das bauen?"), nicht als persönliche Liste — die führst du unter [Persönliches Inventar → Blueprints](Persoenliches-Inventar#blueprints). In der Sidebar liegt der Eintrag **„Blueprint Availability"** unter [Handel](Materialien).

## So liest du die Übersicht

- **Tabelle** — eine Zeile je Produkt mit dem Namen und der Spalte **Verfügbar bei** (bei wie vielen Mitgliedern deiner Org-Einheit(en) der Bauplan vorhanden ist). Wie *oft* jemand ihn besitzt, ist bewusst nebensächlich — es geht um die reine Verfügbarkeit. Varianten einer Familie (Basis-Item plus kosmetische Varianten) stehen auf **einer** Zeile; der Zähler gilt für die ganze Familie.
- **Suche** — das Feld über der Tabelle filtert die Blueprints sofort beim Tippen (clientseitig, kein Reload). Die Liste ist serverseitig seitenweise mit wählbarer Seitengröße (10 / 50 / 100).
- **Details / Besitzer** — ein Klick auf **Details** klappt die Zeile auf und lädt die **Besitzer** nach: die Mitglieder, die diesen Bauplan haben. Angezeigt wird **nur der Anzeigename** — niemals E-Mail oder Account-Kürzel.

## Wer sieht die Seite?

Der Menüpunkt erscheint nur für Leitungsrollen; einfache Mitglieder, reine Logistiker und Einsatz-Manager sehen ihn **nicht**.

| Rolle | Sichtbarkeit |
|:------|:-------------|
| **Offizier** (OFFICER) | nur die **eigene Staffel** |
| **SK-Lead** | die eigene(n) **SK** (über das `is_lead`-Flag, **nicht** über das reine Logistiker-Flag) — nicht automatisch die eigene Staffel |
| **Bereichsleitung / OL** | offiziersgleich über alle Staffeln/SKs ihres Bereichs bzw. (OL) über alles |
| **Admin** | ohne Pin **alle** Org-Einheiten, mit gepinntem [aktiven Bereich](Erste-Schritte#bereich--aktiver-kontext) nur die angepinnte |
| Logistiker, Einsatz-Manager, Staffel-Mitglied, Gast | **kein** Zugriff — die Seite ist ausgeblendet, ein Direktaufruf wird blockiert |

Die Übersicht aggregiert **enger** als die normalen Listen: maßgeblich sind die Einheiten, die der Aufrufer **beaufsichtigt**, nicht seine gesamte Mitgliedschaft. Der Zugriff lässt sich clientseitig nicht ausweiten. Die Sichtbarkeit folgt exakt der [Rollen-Matrix](Rollen-und-Berechtigungen#matrix-wer-siehtmacht-was).

## Blueprints für alle freigeben

Standardmäßig zählen die Blueprints einer Person nur in den Org-Einheiten, deren Mitglied sie ist. Über den Schalter **„Meine Blueprints für alle freigeben"** im eigenen [Profil](Erste-Schritte#dein-profil) kann sich ein Mitglied org-einheitsübergreifend einbeziehen lassen: Es taucht dann in dieser Übersicht (und in der [Blaupausen-Abdeckung von Item-Aufträgen](Warenauftraege)) auch bei Einheiten auf, denen es **nicht** angehört. Ein so eingeblendeter Besitzer wird mit dem dezenten Hinweis **„kein Einheitsmitglied"** markiert (in der Admin-Sicht „alle Org-Einheiten" entfällt die Markierung). Der Schalter ändert nur, **wessen** Blueprints gezählt werden — nie, **wer** die Übersicht öffnen darf. Default: aus.

> Datenquelle ist die persönliche Blueprint-Liste jedes Mitglieds (siehe [Persönliches Inventar → Blueprints](Persoenliches-Inventar#blueprints)). Pflegt ein Mitglied seine freigeschalteten Baupläne nicht, taucht es hier auch nicht auf.

---

Verwandte Seiten: [Handel](Materialien) · [Persönliches Inventar](Persoenliches-Inventar) · [Warenaufträge](Warenauftraege) · [Rollen & Berechtigungen](Rollen-und-Berechtigungen). Die vollständige, gegen den Code geprüfte Rechte-Matrix steht in [ROLES_AND_PERMISSIONS.md](https://github.com/krt-profit/basetool/blob/main/ROLES_AND_PERMISSIONS.md). Bei Abweichungen zählt immer der Code.
