# Startseite & Dashboard

Die Startseite ist dein **Dashboard**: ein Brett aus **Kacheln** (Widgets), die du hinzufügst, entfernst, verschiebst und einstellst. Das Logo oben links, die Adresse `/` und **Alt + 0** führen jederzeit hierher. Wer nichts einstellt, sieht eine schlanke Standardansicht.

## Aufbau

- **Zwei Spalten** im Verhältnis 2 : 1, eine **breite** und eine **schmale**. Am Handy stehen sie untereinander, erst die breite, dann die schmale; die Reihenfolge ist auf jedem Gerät dieselbe.
- **Standard:** breit **„Nächste 7 Tage"** und **„Information"**, schmal **„Favoriten"** und **„Benachrichtigungen"**.
- Ein leeres Dashboard zeigt „Das Dashboard ist leer" mit dem Knopf **„Widget hinzufügen"**.
- Oben steht deine aktive Org-Einheit mit dem Datum und die Begrüßung.
- Beim ersten Besuch weist ein Hinweis auf **„Anpassen"** hin. Du kannst ihn schließen; er verschwindet auch, sobald du einen Favoriten setzt oder das Dashboard änderst.

## Das Dashboard anpassen

Im Seitenkopf schaltet **„Anpassen"** den Bearbeitungsmodus ein, **„Fertig"** beendet ihn. Im Bearbeitungsmodus hat jede Kachel Knöpfe:

- **Pfeile hoch/runter** — die Kachel in ihrer Spalte verschieben (auch mit **Alt + Pfeil**),
- **Spaltenwechsel** — in die breite oder in die schmale Spalte,
- **Optionen** — der Dialog „Widget-Optionen",
- **Entfernen**.

**„Widget hinzufügen"** öffnet den Katalog. Eine Kachel darfst du **mehrfach** hinzufügen, etwa „Nächste Tage" einmal für 7 Tage und einmal für eine andere Einheit; insgesamt sind **12 Kacheln** möglich. **„Standard wiederherstellen"** ersetzt alle Kacheln und ihre Optionen durch die Standardansicht (nach einer Rückfrage).

Jede Kachel erscheint nur, wenn du die Daten dahinter sehen darfst. Verlierst du das nötige Recht in allen deinen Einheiten, wird die Kachel beim nächsten Laden entfernt. Deine Anordnung gilt auf allen deinen Geräten und ist nur für dich.

## Die Kacheln

Die Optionen im Dialog sind je Kachel fest vorgegeben. **Zeilen** heißt, wie viele Einträge die Kachel zeigt: **3, 5 oder 10** (Standard 5, sofern nicht anders genannt). Die Option **Einheit** steht standardmäßig auf **„Folgt dem aktiven Kontext"**; du kannst sie auf eine Einheit festlegen. Folgt die Kachel dem Kontext und hast du keine Einheit gewählt („Alle meine Einheiten"), zeigt sie alle deine Einheiten zusammen, jede Zeile mit ihrer Einheit beschriftet. Ist eine Kachel auf eine Einheit festgelegt, die im aktiven Kontext nicht verfügbar ist, erscheint sie ausgegraut mit einem Hinweis.

| Kachel | Zeigt | Optionen |
|---|---|---|
| **Nächste Tage** | die [Einsätze](Einsätze) der kommenden Tage | Einheit; Zeitraum **3 / 7 / 14 Tage** (Standard 7); Zeilen |
| **Nächster Einsatz** | die nächsten Einsätze **deiner Einheiten** und die Einsätze, für die **du angemeldet** bist, zusammengeführt, ohne Doppelungen, der früheste zuerst | Zeilen **3 / 5 / 10** |
| **Hangar-Bereitschaft** | wie viele deiner Schiffe einsatzbereit sind („x von y Schiffen einsatzbereit"); deine [Loaner](Hangar#loaner) zählen mit, [Konzeptschiffe](Hangar#konzeptschiffe) und ausgeblendete Loaner nicht | — |
| **Ich bearbeite** | [Aufträge](Warenauftraege), bei denen **du als Bearbeiter** eingetragen bist, nach Priorität; „Alle anzeigen" öffnet den Aufträge-Abschnitt „Ich bearbeite" | Status **Offen + In Bearbeitung** (Standard) / Offen / In Bearbeitung; Zeilen |
| **Bestand niedrig** | die unterschrittenen [Mindestbestände](Lager#mindestbestände), der leerste zuerst; „Alle anzeigen" öffnet den Reiter „Mindestbestände" | Einheit; Zeilen |
| **Bank** | die Kontostände der Org-Einheits-Konten, die du ohnehin sehen darfst — erst das KRT-Konto, dann die Konten deines aktiven Kontexts, danach nach Kontonummer; „Alle anzeigen" öffnet die [Bank meiner Einheit](Kartellbank) | Zeilen (Standard **3**); **keine** Einheit-Option; nicht Teil der Standardansicht |
| **Aufträge zu bearbeiten** | [Aufträge](Warenauftraege), die eine deiner Einheiten bearbeitet; nur mit Zugriff auf den Bereich Aufträge; nicht Teil der Standardansicht | Einheit (folgt dem Kontext oder fest); Status **Offen + In Bearbeitung** / Offen / In Bearbeitung; Zeilen |
| **Materialbedarf** | die Materialien mit offenem Bedarf; nur mit Zugriff auf den Bereich Aufträge; nicht Teil der Standardansicht | Einheit; Zeilen |
| **Raffinerie: fertig** | die abholbereiten [Raffinerie](Raffinerie)-Aufträge, so wie sie auf der Raffinerie-Seite für dich sichtbar sind; aktualisiert sich von selbst, sobald ein Auftrag fertig wird; nicht Teil der Standardansicht | Zeilen |
| **Materialbörse** | die offenen Angebote und Gesuche der [Materialbörse](Materialboerse), die neuesten zuerst; nicht Teil der Standardansicht | **Angebote + Gesuche** / Angebote / Gesuche; Zeilen |
| **Bedarf & Spenden** | die offenen Bedarfe mit Deckungsbalken; nur sichtbar, solange die Funktion [Bedarf & Spenden](Bedarf-und-Spenden) aktiv ist; nicht Teil der Standardansicht | Einheit: eine gewählte Einheit, sonst deine angeheftete Einheit, sonst alle deine Einheiten (jede Zeile mit ihrer Einheit); Offen: **Alle offenen** / Ungedeckt / Teilweise gedeckt; Zeilen |
| **Meine Bankanträge** | nur deine **eigenen** [Bankanträge](Kartellbank#anträge-stellen); „Alle anzeigen“ öffnet die Bankseite der Einheit; nicht Teil der Standardansicht | **Offen** / Entschieden (inkl. zurückgezogene) / Alle; Zeilen (Standard **3**) |
| **Information** | die aktuelle Ankündigung der Administration | — |
| **Favoriten** | deine [Favoriten](Navigation#favoriten); ohne Favoriten steht dort, wie du einen setzt | — |
| **Benachrichtigungen** | deine [Benachrichtigungen](Benachrichtigungen) | Status **Ungelesen** (zeigt auch ältere ungelesene Benachrichtigungen) / Alle; Zeilen |

Hinweise zu einzelnen Kacheln:

- **Nächster Einsatz** zeigt Einsätze, die **intern** für eine Einheit sind, nur Mitgliedern dieser Einheit, der Leitung darüber und den Einsatz-Managern mit Reichweite dort. Das gilt auch für Einsätze, für die du angemeldet bist: Ein interner Einsatz einer anderen Einheit, den du nicht sehen darfst, erscheint nicht. Mitglieder ohne Einheit sehen nur organisationsweite (nicht interne) Einsätze. Siehe [Einsätze](Einsätze#sichtbarkeit-intern).
- **Ich bearbeite** gibt es auch für Personen, die in keiner Einheit mit Auftragsrechten sind: Es genügt, bei einem Auftrag als Bearbeiter eingetragen zu sein.
- **Bestand niedrig**, **Bank** und die anderen Katalog-Kacheln führen keine Aktionen aus; die Kachel zeigt, die Seite dahinter handelt.
- **Aufträge zu bearbeiten**, **Materialbedarf**, **Raffinerie: fertig**, **Materialbörse**, **Bedarf & Spenden** und **Meine Bankanträge** sind nicht in der Standardansicht; du fügst sie über **„Anpassen“** → **„Widget hinzufügen“** hinzu. Sie laufen live mit und fallen einzeln aus: Schlägt eine fehl, zeigt nur sie ihre eigene Fehlermeldung mit „Erneut versuchen“.
- Kacheln tragen **keine Aktionsknöpfe**: Ein Klick auf eine Zeile öffnet den Eintrag, **„Alle anzeigen →"** die Seite.

## Wie aktuell die Kacheln sind

Jede Kachel lädt für sich. Schlägt eine fehl, zeigt sie eine eigene Fehlermeldung mit „Erneut versuchen", ohne die Seite zu blockieren. Kacheln, deren Bereich live mitläuft, aktualisieren sich sofort. Die übrigen laden **alle 10 Minuten** neu, aber nur, solange der Tab sichtbar ist, und **sofort**, wenn du zum Tab zurückkehrst.

## Startseite nach der Anmeldung

Du kannst auch eine **andere Seite** als Startseite wählen, die nach der Anmeldung und beim Start der installierten App öffnet. Das Dashboard bleibt über das Logo und Alt + 0 immer erreichbar. Wie du sie festlegst und wieder auf den Standard zurücksetzt („Alles zurücksetzen…"), steht auf der Seite [Navigation](Navigation#startseite-festlegen).

## Siehe auch

- [Navigation](Navigation) — Menü, Favoriten, Tab-Leiste, Tastenkürzel
- [Schnellzugriff](Schnellzugriff)
- [Erste Schritte](Erste-Schritte#die-startseite-nach-dem-login)
