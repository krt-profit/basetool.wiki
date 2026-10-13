# Basetool-App für Android

Neben dem Browser gibt es das Basetool auch als **App für Android**. Sie zeigt dieselben Daten mit denselben Rechten — was du in der App siehst, siehst du auch im Browser, und umgekehrt. Sie ersetzt das Basetool nicht: die Administration bleibt bewusst im Browser.

**Die App hat ein eigenes Handbuch:** <https://github.com/krt-profit/basetool-android/wiki> — Installation, Echtheit prüfen, Anmelden, Updates, Bedienung, was die App in jedem Bereich kann, Benachrichtigungen, Einstellungen, Datenschutz und Fehlerbehebung. Diese Seite fasst nur das Wichtigste zusammen; was ein Bereich fachlich bedeutet, steht hier im Basetool-Handbuch und gilt für die App genauso.

> **iPhone oder iPad?** Dafür gibt es diese App nicht — die Wege, über die Apple Apps verteilt,
> stehen einem Fan-Projekt nicht offen. Lege das Basetool stattdessen als App auf den
> Startbildschirm: [Web-App installieren](Web-App-installieren).

---

> **Wichtig, 13.10.2026: Update auf 0.6.1 erforderlich.** Ältere Versionen zeigen jetzt „Update
> erforderlich“. Der Server führt Auszahlungspräferenz und Blueprint-Freigabe seit diesem Tag
> getrennt; die ältere App würde beim Speichern dieser Einstellungen einen Konflikt melden. Mit 0.6.1
> speichern Auszahlungspräferenz, Blueprint-Freigabe und RSI-Handle wieder jeweils für sich.
> Obtainium bietet das Update von selbst an; sonst die APK von der Release-Seite installieren.

> **Wichtig, 25.09.2026: Update auf 0.3.1 erforderlich.** Ältere Versionen zeigen jetzt „Update
> erforderlich“. Mit 0.3.1 können Einsatzleitungen wieder Mitglieder zu einem Einsatz hinzufügen,
> und ein Speichern wird bei einem Verbindungsabbruch nicht mehr heimlich doppelt gesendet.
> Obtainium bietet das Update von selbst an; sonst die APK von der Release-Seite installieren.

> **13.09.2026: Update erforderlich.** Die Anmeldung des Basetools ist auf eine neue
> Adresse umgezogen (`profit-base.online/auth` statt eines eigenen Hostnamens). Eine ältere
> Installation der App zeigt noch auf die alte Adresse, die es nicht mehr gibt, und kann sich
> deshalb **gar nicht mehr anmelden**. Einen Übergangsweg gibt es bewusst nicht: installiere die
> neue Version (ab **0.3.0**) und melde dich einmal neu an.

## Auf einen Blick

- **Android 12 oder neuer**, Handy oder Tablet. Eine **Bildschirmsperre** (PIN, Muster, Passwort) muss eingerichtet sein, sonst kann die App deine Anmeldung nicht sicher speichern.
- **Nicht im Play Store** — installiert wird über GitHub, am bequemsten mit **Obtainium**, das dich auch über neue Versionen informiert. Schritt für Schritt: [Installation](https://github.com/krt-profit/basetool-android/wiki/Installation). Ob eine Datei wirklich von uns ist, prüfst du mit dem Fingerabdruck des Signaturzertifikats: [Ist das die echte App?](https://github.com/krt-profit/basetool-android/wiki/Echtheit-pruefen)
- **Anmeldung** mit deinem gewohnten Basetool-Zugang über den Browser — dieselbe Anmeldung wie in [Erste Schritte](Erste-Schritte), auch mit [Discord](Discord-Anmeldung). Dein Passwort wird nie in der App eingegeben. Freigabe und Nutzungsbedingungen laufen wie im Browser.
- **Kein Tracking, keine Werbung, kein Push-Dienst über Google.** Hinweise in der Statusleiste gibt es deshalb nur, solange die App **im Vordergrund** ist; alles Weitere findest du in der Glocke und im Posteingang ([Benachrichtigungen](https://github.com/krt-profit/basetool-android/wiki/Benachrichtigungen)).
- **Live-Aktualisierung** wie im Browser: Ändert jemand etwas, zieht die App den betroffenen Bereich nach.

## Was die App kann

Fast alles, was ein Mitglied im Alltag braucht: [Einsätze](Einsätze) (an- und abmelden, ein- und auschecken, Auszahlungsart und Wunschfunktion, Finanzen), [Operationen](Operationen), [Aufträge](Warenauftraege), [Lager](Lager), [Hangar](Hangar) samt Fleetview-Import, [Persönliches Inventar](Persoenliches-Inventar) samt Blueprint-Import, [Materialbörse](Materialboerse), [Raffinerie](Raffinerie) (die Aufträge deiner Einheit, eigene anlegen und einlagern), die [Kartellbank](Kartellbank) (als Mitglied und — mit Bankrolle — die Verwaltungssicht) und den [Handel](Materialien). Die vollständige Übersicht je Bereich: [Bereiche](https://github.com/krt-profit/basetool-android/wiki/Bereiche).

**Im Browser bleiben:** die [Administration](Administration), das Anlegen neuer Einsätze, das [Beförderungssystem](Befoerderungssystem), der Admin-Bereich der Bank und der KRT-Stufeneditor, der Raffinerie-Import aus dem [Desktop-Extractor](Desktop-Extractor), die [Verbundenen Anwendungen](Verbundene-Anwendungen) sowie Organigramm, Leitung und dein Profil.

## Wenn etwas nicht geht

**Die Anmeldung landet im Browser statt in der App** — du siehst eine Seite **„Diese Adresse gehört zur App"** und die Anmeldung geht nicht weiter. Android hat dann vergessen, dass diese App die Adresse öffnen darf. Die Seite selbst zeigt dir, wie du es wieder einschaltest:

1. Einstellungen → Apps → Profit Basetool
2. „Standardmäßig öffnen"
3. „Unterstützte Links öffnen" aktivieren und den Haken bei `profit-base.online` setzen
4. Anmeldung in der App noch einmal starten

Es ist dabei nichts kaputtgegangen und dein Konto ist nicht betroffen.

Alle weiteren Meldungen („Update erforderlich", „Signal Lost", „Freigabe ausstehend" …) und was dagegen hilft: [Fehlerbehebung](https://github.com/krt-profit/basetool-android/wiki/Fehlerbehebung). Fehler und Wünsche gehören nach <https://github.com/krt-profit/basetool-android/issues> oder in den üblichen Discord-Kanal.
