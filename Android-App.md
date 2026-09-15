# Basetool-App für Android

Neben dem Browser gibt es das Basetool auch als **App für Android**. Sie zeigt dieselben Daten mit denselben Rechten — was du in der App siehst, siehst du auch im Browser, und umgekehrt. Sie ersetzt das Basetool nicht: die Verwaltung bleibt bewusst im Browser.

Die App ist ein eigenes Projekt: <https://github.com/krt-profit/basetool-android>

> **iPhone oder iPad?** Dafür gibt es diese App nicht — die Wege, über die Apple Apps verteilt,
> stehen einem Fan-Projekt nicht offen. Lege das Basetool stattdessen als App auf den
> Startbildschirm: [Web-App installieren](Web-App-installieren).

---

> **Wichtig, 13.09.2026: Update erforderlich.** Die Anmeldung des Basetools ist auf eine neue
> Adresse umgezogen (`profit-base.online/auth` statt eines eigenen Hostnamens). Eine ältere
> Installation der App zeigt noch auf die alte Adresse, die es nicht mehr gibt, und kann sich
> deshalb **gar nicht mehr anmelden**. Einen Übergangsweg gibt es bewusst nicht: installiere die
> neue Version und melde dich einmal neu an.

## Installieren

Die App gibt es **nicht im Play Store**. Sie wird über GitHub veröffentlicht, und der bequemste Weg ist **Obtainium** — eine kleine App, die Updates von GitHub holt, so wie ein Store es täte.

### Mit Obtainium (empfohlen)

1. Obtainium installieren: <https://github.com/ImranR98/Obtainium/releases> (die Datei `app-release.apk`).
2. In Obtainium **„App hinzufügen"** und diese Adresse eintragen:

   ```
   https://github.com/krt-profit/basetool-android
   ```

3. Installieren. Obtainium meldet sich künftig von selbst, wenn eine neue Version da ist.

### Ohne Obtainium

Auf <https://github.com/krt-profit/basetool-android/releases> die neueste `basetool-*.apk` herunterladen und öffnen. Android fragt einmal, ob es Apps aus dieser Quelle installieren darf. Updates musst du dann selbst holen.

### Was Android dich fragen wird

„Installation aus unbekannten Quellen" — das ist normal und heißt nur, dass die Datei nicht aus dem Play Store kommt. Ob sie wirklich von uns ist, kannst du prüfen; siehe **[Ist das die echte App?](#ist-das-die-echte-app)** weiter unten.

---

## Anmelden

Mit deinem gewohnten Basetool-Zugang über Keycloak — dieselbe Anmeldung wie im Browser, siehe [Erste Schritte](Erste-Schritte). Die App öffnet dafür kurz den Browser. Das ist Absicht: dein Passwort wird nie in der App eingegeben und die App bekommt es nie zu sehen.

Wenn dein Zugang noch nicht freigeschaltet ist, sagt die App das und prüft von selbst weiter. Die Nutzungsbedingungen bestätigst du beim ersten Mal direkt in der App.

Der [Discord-Login](Discord-Anmeldung) funktioniert auf demselben Weg.

---

## Was die App kann

**Ansehen**

- **Übersicht** — was in den nächsten sieben Tagen ansteht und was ungelesen ist
- [Einsätze](Einsätze) mit Detail, Teilnehmerliste und Finanzen
- [Operationen](Operationen) und dein Anteil daran
- [Warenaufträge](Warenauftraege) samt Materialbedarf
- [Lager](Lager) — Bestände bis auf die einzelne Buchung
- [Hangar](Hangar) — deine Schiffe und die Flotte der Staffel
- [Kartellbank](Kartellbank) — die Konten, die du sehen darfst, der Tab „Anträge", und für
  Bankmitarbeiter die Verwaltungsansicht
- [Persönliches Inventar](Persoenliches-Inventar) und deine Blueprints
- [Materialbörse](Materialboerse) — Angebote und Gesuche
- [Raffinerie](Raffinerie) — deine eigenen Orders
- [Benachrichtigungen](Benachrichtigungen)

**Ändern**

- an Einsätzen an- und abmelden, ein- und auschecken — und im Drei-Punkte-Menü deiner Zeile im
  Reiter „Teilnehmer" die Auszahlungsart und deine Wunschfunktion ändern, auch nach der
  Anmeldung
- Einsatz-Finanzen buchen
- Schiffe im Hangar anlegen, ändern, löschen
- ein-, aus- und umbuchen im Lager
- dich auf Aufträge setzen, Notizen schreiben, als Logistiker den Status ändern
- eigenes Inventar und eigene Blueprints pflegen
- Buchungen bei der Bank beantragen, den eigenen Antrag ändern oder zurückziehen — und, wenn du
  für ein Konto verantwortlich bist, fremde Anträge freigeben oder die Freigabe zurücknehmen
- Kontoeinstellungen, wenn du für ein Konto verantwortlich bist
- als Bankmitarbeiter direkt buchen — ein-, aus- und umbuchen ohne Antrag, im Tab „Konten" der Verwaltung
- auf der Materialbörse anbieten, suchen und „Ich kann liefern" melden
- Raffinerie-Erträge ins Lager buchen
- Benachrichtigungen als gelesen markieren und löschen

**Was die App nicht kann, und auch nicht können soll**

Die [Administration](Administration) bleibt im Browser — Rollen, Mitglieder, Kataloge, Einsatzplanung — ebenso das [Beförderungssystem](Befoerderungssystem). Aus der Bank bleiben zwei Dinge im Browser: der Admin-Bereich (Wipe-Zurücksetzung, Bank-Audit) und der KRT-Stufeneditor. Die Datei-Importe des [Desktop-Extractors](Desktop-Extractor) — Fleetview, Blueprints, Raffinerie-Screenshots — kommen später.

---

## Gut zu wissen

**Die App aktualisiert sich live.** Ändert jemand im Browser einen Auftrag oder das Lager, zieht die App den betroffenen Bereich nach — ohne dass du etwas tust. Umgekehrt genauso.

**Benachrichtigungen erreichen dich nur, solange die App läuft.** Es gibt bewusst keinen Push-Dienst: das würde bedeuten, deine Benachrichtigungen über Google laufen zu lassen. Auf dem Sperrbildschirm steht ohnehin nie mehr als „Neue Benachrichtigung".

**Ohne Netz** kannst du weiterlesen, was schon geladen war. Ändern geht nicht — die Knöpfe sind dann abgeschaltet, statt dass die App etwas sammelt und später mit veralteten Daten losschickt.

**Ist der Server ausgelastet**, versucht die App es selbst noch einmal und zeigt dir, in wie vielen Sekunden.

**App-Sperre.** In den Einstellungen kannst du die App hinter Fingerabdruck oder Gesichtsentsperrung legen. Dein Anmelde-Token liegt dann verschlüsselt und ist ohne Entsperrung nicht lesbar.

**Screenshots sind aus — du kannst sie freigeben.** Ab Werk verbietet die App Bildschirmfotos und Aufnahmen, überall und nicht nur auf einzelnen Seiten. Brauchst du ein Bild, etwa für eine Fehlermeldung, schaltest du in den Einstellungen unter „App" den Schalter **Screenshots erlauben** ein. Dann zeigt allerdings auch die App-Übersicht deines Handys deine Daten — schalte ihn danach wieder aus.

**Auf dem Tablet** liegen Liste und Detail nebeneinander, und wo der Browser eine Tabelle zeigt, zeigt die App auch eine.

---

## Ist das die echte App?

Weil es keinen Store gibt, der das für dich prüft, veröffentlichen wir bei jedem Release zwei Prüfsummen. Beide stehen in den Release-Notizen.

Den Fingerabdruck vergleichst du aber am besten **nicht** mit den Notizen desselben Releases — das beweist nur, dass ein Release zu sich selbst passt. Der unabhängige Vergleichswert steht in der [README des Projekts](https://github.com/krt-profit/basetool-android#readme); er wurde beim Erzeugen des Schlüssels festgehalten, bevor er irgendetwas signiert hat.

**Der wichtigere Wert ist der Fingerabdruck des Signaturzertifikats.** Der ändert sich **nie** ohne eine angekündigte Schlüsselumstellung. Steht in einem Release ein anderer, stammt die Datei nicht von uns — Android würde ein Update damit ohnehin verweigern.

Der zweite Wert ist die Prüfsumme der APK selbst; damit prüfst du, ob die heruntergeladene Datei unterwegs verändert wurde.

---

## Was die App über dich speichert

Auf dem Gerät bleibt nur, was die App zum Arbeiten braucht: dein Anmelde-Token (verschlüsselt) und die zuletzt geladenen Inhalte. Nichts davon wird in eine Cloud gesichert oder auf ein neues Handy übertragen.

Es gibt **keine Analyse, keine Werbung, kein Tracking** und keinen automatischen Absturzbericht. Ein Absturz wird auf dem Gerät notiert; ob du ihn schickst, entscheidest du.

Abmelden löscht alles Lokale. Die vollständige Datenschutzerklärung erreichst du in der App unter **Einstellungen → Datenschutz** und im Browser unter <https://profit-base.online/privacy>.

---

## Wenn etwas nicht geht

**„Freigabe ausstehend"** — dein Zugang ist noch nicht freigeschaltet. Die App prüft jede Minute selbst nach. Siehe [Erste Schritte](Erste-Schritte).

**„Update erforderlich"** — deine Version wird vom Server nicht mehr bedient. Über die Schaltfläche kommst du zur aktuellen.

**„Signal Lost"** — der Bereich ließ sich nicht laden. Meist ist das die Verbindung; bleibt es, sag Bescheid.

**Die Anmeldung landet im Browser statt in der App** — du siehst eine Seite „Diese Adresse gehört zur App" und die Anmeldung geht nicht weiter. Android hat dann vergessen, dass diese App die Adresse öffnen darf. Das passiert vor allem auf Geräten, die eine sehr frühe Version installiert hatten. So stellst du es wieder ein:

1. Einstellungen → Apps → Profit Basetool
2. „Standardmäßig öffnen"
3. „Unterstützte Links öffnen" aktivieren und den Haken bei `profit-base.online` setzen
4. Anmeldung in der App noch einmal starten

Es ist dabei nichts kaputtgegangen und dein Konto ist nicht betroffen — die Anmeldung wurde nur nicht zu Ende geführt.

**Die App startet nach einem Update nicht mehr** oder Android verweigert die Installation: dann wurde die neue Datei mit einem anderen Schlüssel signiert. Nicht deinstallieren, sondern fragen — Deinstallieren löscht deine App-Sperre und deine Anmeldung mit.

Weitere Stolpersteine: [FAQ & Troubleshooting](FAQ-und-Troubleshooting). Fehler und Wünsche gehören nach <https://github.com/krt-profit/basetool-android/issues> oder in den üblichen Discord-Kanal.
