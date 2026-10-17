# Basetool-App für Android

> **Die App wird eingestellt — 17.10.2026.** Es kommt keine neue Version mehr; 0.6.1 bleibt die
> letzte. Die Schnittstelle, über die die App mit dem Server spricht, wird abgeschaltet, und danach
> kann sich eine installierte App **nicht mehr verbinden**. Ein Datum dafür steht noch nicht fest —
> bis dahin läuft sie wie bisher.
>
> **Auf Handy und Tablet nimmst du ab jetzt die Web-App.** Einmal auf den Startbildschirm gelegt,
> hat das Basetool dort ein eigenes Symbol und ein eigenes Fenster — und es kann alles, was der
> Browser kann, also auch das, was die App nie konnte: Einsätze anlegen, das Beförderungssystem, die
> Leitung, dein Profil. So geht es: **[Web-App installieren](Web-App-installieren)**. Für iPhone und
> iPad war das ohnehin immer der Weg.
>
> **Verloren geht dabei nichts.** Deine Daten liegen auf dem Server, nicht auf dem Gerät. Du kannst
> die App deinstallieren, sobald die Web-App eingerichtet ist — sie nimmt nur ihre gespeicherte
> Anmeldung mit.

**Solange die App noch läuft,** braucht sie mindestens **0.6.1**; ältere Versionen zeigen „Update
erforderlich“ und kommen nicht mehr an den Server. Ihr Handbuch bleibt stehen:
<https://github.com/krt-profit/basetool-android/wiki> — Anmelden, Bedienung, Benachrichtigungen,
Einstellungen, Datenschutz und Fehlerbehebung.

Der Rest dieser Seite beschreibt, was die App kann; was ein Bereich fachlich bedeutet, steht hier im
Basetool-Handbuch und gilt für die App genauso.

---

## Auf einen Blick

- **Android 12 oder neuer**, Handy oder Tablet. Eine **Bildschirmsperre** (PIN, Muster, Passwort) muss eingerichtet sein, sonst kann die App deine Anmeldung nicht sicher speichern.
- **Nicht im Play Store** — installiert wird über GitHub, am bequemsten mit **Obtainium**, das dich auch über neue Versionen informiert. Schritt für Schritt: [Installation](https://github.com/krt-profit/basetool-android/wiki/Installation). Ob eine Datei wirklich von uns ist, prüfst du mit dem Fingerabdruck des Signaturzertifikats: [Ist das die echte App?](https://github.com/krt-profit/basetool-android/wiki/Echtheit-pruefen)
- **Anmeldung** mit deinem gewohnten Basetool-Zugang über den Browser — dieselbe Anmeldung wie in [Erste Schritte](Erste-Schritte), auch mit [Discord](Discord-Anmeldung). Dein Passwort wird nie in der App eingegeben. Freigabe und Nutzungsbedingungen laufen wie im Browser.
- **Kein Tracking, keine Werbung, kein Push-Dienst über Google.** Hinweise in der Statusleiste gibt es deshalb nur, solange die App **im Vordergrund** ist; alles Weitere findest du in der Glocke und im Posteingang ([Benachrichtigungen](https://github.com/krt-profit/basetool-android/wiki/Benachrichtigungen)).
- **Live-Aktualisierung** wie im Browser: Ändert jemand etwas, zieht die App den betroffenen Bereich nach.

## Was die App kann

Fast alles, was ein Mitglied im Alltag braucht: [Einsätze](Einsätze) (an- und abmelden, ein- und auschecken, Auszahlungsart und Wunschfunktion, Finanzen), [Operationen](Operationen), [Aufträge](Warenauftraege), [Lager](Lager), [Hangar](Hangar) samt Fleetview-Import, [Persönliches Inventar](Persoenliches-Inventar) samt Blueprint-Import, [Materialbörse](Materialboerse), [Raffinerie](Raffinerie) (die Aufträge deiner Einheit, eigene anlegen und einlagern), die [Kartellbank](Kartellbank) (als Mitglied und — mit Bankrolle — die Verwaltungssicht) und den [Handel](Materialien). Die vollständige Übersicht je Bereich: [Bereiche](https://github.com/krt-profit/basetool-android/wiki/Bereiche).

**Im Browser bleiben:** das Anlegen neuer Einsätze, das [Beförderungssystem](Befoerderungssystem), der KRT-Stufeneditor, der Raffinerie-Import aus dem [Desktop-Extractor](Desktop-Extractor), die [Verbundenen Anwendungen](Verbundene-Anwendungen) sowie Organigramm, Leitung und dein Profil.

## Wenn etwas nicht geht

**Die Anmeldung landet im Browser statt in der App** — du siehst eine Seite **„Diese Adresse gehört zur App"** und die Anmeldung geht nicht weiter. Android hat dann vergessen, dass diese App die Adresse öffnen darf. Die Seite selbst zeigt dir, wie du es wieder einschaltest:

1. Einstellungen → Apps → Profit Basetool
2. „Standardmäßig öffnen"
3. „Unterstützte Links öffnen" aktivieren und den Haken bei `profit-base.online` setzen
4. Anmeldung in der App noch einmal starten

Es ist dabei nichts kaputtgegangen und dein Konto ist nicht betroffen.

Alle weiteren Meldungen („Update erforderlich", „Signal Lost", „Freigabe ausstehend" …) und was dagegen hilft: [Fehlerbehebung](https://github.com/krt-profit/basetool-android/wiki/Fehlerbehebung). Fehler und Wünsche gehören nach <https://github.com/krt-profit/basetool-android/issues> oder in den üblichen Discord-Kanal.
