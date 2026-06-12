# Spezialkommandos & Bereiche

Daten im Basetool gehören immer einer **Org-Einheit**. Davon gibt es zwei Arten:

- **Staffel** (`SQUADRON`) — die klassische Einheit, der die meisten Mitglieder angehören (z. B. IRIDIUM).
- **Spezialkommando (SK)** (`SPECIAL_COMMAND`) — eine staffelübergreifende Arbeitsgruppe. SKs bündeln Aufgaben, an denen mehrere Staffeln mitarbeiten.

Im UI heißt die aktuell aktive Org-Einheit dein **Bereich**. Das Chip oben rechts (*Bereichskontext*) zeigt sie an und markiert mit `Staffel` oder `SK`, um welche Art es sich handelt.

## Mitgliedschaften & Switcher

Du kannst in **mehreren** Org-Einheiten gleichzeitig sein — z. B. in deiner Staffel und in einem oder mehreren SKs. Hast du mehr als eine Mitgliedschaft, erscheint in der Sidebar der Switcher **„Aktiver Bereich"**:

- Wähle eine Org-Einheit, um nur deren Daten zu sehen.
- Lässt du den Switcher auf der leeren Option, gilt für Mitglieder die **Vereinigung** aller eigenen Mitgliedschaften.
- **Admins** sehen zusätzlich „Alle Bereiche" (übergreifende Sicht) und können sich gezielt auf eine Staffel/ein SK „pinnen".

Die Auswahl wird in deiner Session gespeichert und gegen deine echten Mitgliedschaften geprüft.

## Was ein SK von einer Staffel unterscheidet

| Aspekt | Staffel | Spezialkommando |
|---|---|---|
| **Sichtbarkeit der Daten** | privat für die Staffel (+ Admins) | abhängig vom Kontext — die SK-**Warenauftrags**-Warteschlange ist für alle Profit-Staffeln sichtbar |
| **Mitgliedschaft** | i. d. R. eine Haupt-Staffel | beliebig viele zusätzliche SK-Mitgliedschaften |
| **Lead** | — | ein **Lead** je SK ist dort automatisch Logistiker + Einsatz-Manager |
| **Beförderungssystem** | unterstützt | **nie** — SKs sind vom Beförderungssystem dauerhaft ausgeschlossen |
| **Profit-fähig** | per Admin-Schalter | per Admin-Schalter (nur profit-fähige Einheiten dürfen Aufträge *bearbeiten*) |

## Spezialkommandos & Warenaufträge

Der wichtigste sichtbare Effekt von SKs zeigt sich bei den [Warenaufträgen](Warenauftraege):

- Ist ein **SK** die **bearbeitende Einheit** eines Auftrags, ist der Auftrag für **alle Staffeln sichtbar** und bildet eine gemeinsame Warteschlange. Jede Profit-Staffel kann sich per **Eintragung (Material-Claim)** für Teilmengen melden.
- Ist eine **Staffel** die bearbeitende Einheit, bleibt der Auftrag **privat** (nur diese Staffel + Admins).
- **Anonym (ohne Login) erstellte Aufträge** landen standardmäßig beim konfigurierten **Eingangs-Spezialkommando** — es ist im öffentlichen Formular vorbelegt, der Gast kann aber eine andere profit-fähige Einheit wählen.
- Für **Material-Eintragungen** kommen nur **profit-fähige Staffeln** infrage.

## Verwaltung (Admin & SK-Lead)

Die SK-Verwaltung liegt im [Admin-Bereich](Administration#spezialkommandos) unter **`/admin/special-commands`**.

### Lebenszyklus (nur Admin)

Anlegen, umbenennen, deaktivieren/reaktivieren und als **profit-fähig** markieren — alles Admin-only. Ein deaktiviertes SK wird nur mit „inaktive anzeigen" gelistet.

### Mitglieder verwalten

Auf der SK-Detailseite (`/admin/special-commands/{id}`) verwaltet ein **Admin** *oder* der **Lead dieses SK** die Mitglieder:

- Mitglieder **hinzufügen / entfernen**,
- die Flags **Logistiker** und **Einsatz-Manager** je Mitglied setzen.

Das **Lead-Flag** selbst kann nur ein **Admin** setzen — so kann sich ein Lead nicht selbst oder weitere Leads ernennen.

---

Wie sich Rollen und Flags auf konkrete Aktionen auswirken, steht in [Rollen & Berechtigungen](Rollen-und-Berechtigungen).
