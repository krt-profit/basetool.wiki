# FAQ & Troubleshooting

## Allgemein

### Warum sehe ich Daten X nicht?

Du siehst per Default nur Daten deiner eigenen Staffel — siehe [Staffel-Kontext](Erste-Schritte#staffel-kontext). Prüfe das Chip oben rechts: steht da das richtige Staffel-Kürzel? Admins können über den [Switcher](Administration#aktive-staffel-umschalten) gezielt umschalten.

Ausnahmen:

- **Öffentliche Einsätze** sind staffelübergreifend sichtbar.
- **Warenaufträge** sind per Design cross-staffel.
- **Persönliches Inventar** ist nur für dich (und Admins) sichtbar.

### Warum bin ich plötzlich ausgeloggt?

Spring Session hat für Browser-Sessions ein Timeout. Wenn deine Session abgelaufen ist, versucht die App einen stillen Re-Login via Keycloak (`prompt=none`). Klappt das nicht (z.B. weil dein Keycloak-Login wirklich abgelaufen ist), siehst du den Login-Screen — einfach erneut anmelden.

### Warum bekomme ich einen 409-Konflikt-Fehler?

Optimistic Locking: jemand anders hat das gleiche Objekt parallel geändert. Die App zeigt einen Toast „Es gab einen Konflikt — bitte Seite neu laden". Lade die Seite neu und versuche es erneut. Dein eigener Stand ist nicht verloren — nur die Version im Backend war neuer.

### Warum werde ich zum Neuladen aufgefordert?

Früher hat die App bei jedem DOM-Mismatch ein „Daten veraltet"-Modal geworfen. Seit dem Fix in PR #247 unterscheidet sie:

- echter Stale-Conflict → Reload-Modal
- bereits angemeldet / duplicate-signup → klare Fehlermeldung

Falls du das Modal **trotzdem** siehst, ist meistens eine andere Person im selben Datensatz parallel aktiv. Reload und retry.

### Wie wechsle ich die Sprache?

Sidebar → Flagge unten — DE oder EN. Die Auswahl überlebt die Session.

## Daten / Anzeige

### Warum sind alle Zeiten in UTC?

Server-seitig speichert die App alles in UTC. Im Browser werden die Werte per JavaScript in deine Lokalzeit umgerechnet (Default `Europe/Berlin`, DST-korrekt). Wenn dir UTC-Werte angezeigt werden, ist die JS-Umrechnung fehlgeschlagen — Hard-Refresh (`Ctrl+Shift+R`) hilft meist.

### Warum ist mein Auftrag/Schiff/Item plötzlich rot oder gelb?

Auftrags-Alter-Markierung. Konfiguriert in den [Systemeinstellungen](Administration#systemeinstellungen) — gelb ab X Tagen, rot ab Y Tagen.

### Warum sehe ich „ALL" im Staffel-Chip?

Du bist Admin und im Cross-Staffel-Modus. Wenn du nur eine Staffel sehen willst, wähle sie im Sidebar-Switcher.

## Beförderung

### Warum sehe ich das Menü „Beförderung" nicht?

Das Beförderungssystem ist pro Staffel ein/aus-schaltbar. Dein Admin hat es für deine Staffel deaktiviert. Frag bei Bedarf nach.

### Was bedeutet das orange „weak"-Badge auf meiner Bewertung?

Deine Stufe in dieser Kategorie liegt unter der Mindestanforderung deines aktuellen Rangs. Sieh dir das [Beförderungssystem](Befoerderungssystem) an, um zu sehen, welche Stufe gefordert ist, und sprich mit deinem Offizier.

## Technisch

### Warum lädt die Hangar/Inventory-Seite lange?

Beim ersten Zugriff werden ggf. UEX-Daten frisch geholt. Folge-Aufrufe nutzen den Backend-Cache.

### Wo melde ich einen Bug?

[GitHub Issues](https://github.com/krt-iri/basetool/issues) im Hauptrepo. Bei Sicherheitsproblemen bitte über [Private Vulnerability Reporting](https://github.com/krt-iri/basetool/security).

### Wo finde ich aktuelle Änderungen?

[CHANGELOG.md](https://github.com/krt-iri/basetool/blob/main/CHANGELOG.md) im Hauptrepo. Jede user-sichtbare Änderung steht dort.
