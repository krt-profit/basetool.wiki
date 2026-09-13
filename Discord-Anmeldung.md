# Discord-Anmeldung & Account-Verknüpfung

Seit Version 0.7.0 kannst du dich **zusätzlich mit Discord** am Basetool anmelden. Die klassische Anmeldung per Benutzername/Passwort (über [Keycloak](Erste-Schritte#anmeldung-sso-via-keycloak)) bleibt davon unberührt — der Discord-Login ist eine **zusätzliche** Option, kein Ersatz.

> Der Discord-Login wird erst wirksam, nachdem ein Admin die Discord-App und Keycloak serverseitig eingerichtet hat. Solange das nicht eingerichtet ist, gibt es nur die normale Anmeldung.

## Wer darf sich mit Discord anmelden? (Mitgliedschafts-Prüfung)

Der Discord-Login ist **kein offener Login**: er funktioniert nur für verifizierte Kartell-Mitglieder. Du musst

- im **das-kartell**-Discord-Server sein **und**
- dort die Rolle **„KRT-Mitglied"** tragen.

Beides wird **direkt bei der Anmeldung** geprüft, und zwar **fail-closed**: Lässt sich die Mitgliedschaft nicht zweifelsfrei bestätigen (Server-Fehler, Zeitüberschreitung, Rate-Limit), wird die Anmeldung abgelehnt — genauso wie eine saubere „du bist nicht im Server"-Antwort. Im Zweifel: **kein Zugang**.

> **Geprüft wird einmalig — beim erstmaligen Verknüpfen.** Die Prüfung läuft im Moment, in dem deine Discord-Identität das erste Mal mit Keycloak verbunden wird, **nicht** bei jeder Anmeldung. Wer später aus dem Server fliegt oder die Rolle „KRT-Mitglied" verliert, behält den Zugang, bis ein Admin ihn in Keycloak entzieht. Eine automatische, laufende Rollen-Synchronisation kommt erst mit einer späteren Ausbaustufe.

Discord-IDs, Tokens und Profildaten landen dabei **nie** im Log.

## So meldest du dich mit Discord an

- **Seitenleiste (nicht angemeldet):** der Eintrag **„Mit Discord anmelden"** (mit Discord-Logo), direkt neben dem normalen **Login**.
- **Keycloak-Anmeldeseite:** dort gibt es zusätzlich eine **„Discord"**-Schaltfläche. So ist der Discord-Login auch dort erreichbar, wo die normale Anmeldemaske erscheint — etwa beim Anmelden im [Desktop-Extractor](Desktop-Extractor) (Device-Grant).

Beim **ersten Mal** zeigt Discord einen Zustimmungs-Bildschirm; danach wird er übersprungen.

## Neu über Discord = Freigabe nötig (Wartezustand)

Eine **brandneue** Discord-Anmeldung (also ein Account, den es im Basetool noch nicht gibt) landet zunächst in einem **Wartezustand ganz ohne Rechte** — keine Rolle und auch nicht das Kennzeichen für „angemeldet, aber ohne Rolle". Du siehst eine Seite **„Freigabe ausstehend"** („Dein Account wurde erstellt und wartet auf die Freigabe durch einen Administrator.").

- **Admins werden benachrichtigt** — per In-App-Benachrichtigung — und geben dich unter **[Administration](Administration) → Discord-Registrierungen** frei (**Freigeben**) oder lehnen dich ab (**Ablehnen**, optional mit Begründung). In dieser Warteschlange steht neben deinem Namen auch dein **Discord-Server-Nickname** (der „Nick" im Kartell-Server), damit ein Admin eine neue Anmeldung leichter der richtigen Person zuordnen kann. Die Angabe dient ausschließlich der Anzeige für Admins und spielt für den Zugang keine Rolle.
- Nach der **Freigabe** ist dein Account aktiv, und die Warteseite bringt dich von selbst hinein — ein erneutes Ab- und Anmelden ist dafür **nicht** nötig. **Rollen und Org-Einheiten vergibt danach ein Admin von Hand** — die Freigabe selbst schaltet noch keine Rolle frei (siehe [Rollen & Berechtigungen](Rollen-und-Berechtigungen)); bis das geschehen ist, siehst du im Tool noch fast nichts. Auch diese Rollen greifen ohne dein Zutun — je nach Art innerhalb weniger Minuten, spätestens nach rund fünf, nachdem der Admin sie vergeben hat. Ab- und wieder anmelden geht schneller, ist aber nicht nötig.
- Wirst du **abgelehnt**, sagt dir dieselbe Seite das jetzt auch: Statt der Wartemeldung zeigt sie, dass deine Registrierung abgelehnt wurde und **keine automatische Freischaltung** mehr erfolgt. Eine Ablehnung hebt sich nicht von selbst auf — hältst du sie für einen Irrtum, wende dich an einen Administrator im DAS-KARTELL-Discord: Er kann deine Registrierung **wiederöffnen**, danach landet sie erneut in der Warteschlange und kann regulär freigegeben werden. Dein Account und deine Daten bleiben dabei erhalten. Läuft die Ablehnung ein, während die Seite offen ist, wechselt der Text dort von selbst.

> **Auch normale Neu-Accounts durchlaufen die Freigabe.** Als Absicherung gegen eine Fehlkonfiguration durchläuft seit v0.7.0 **jeder** neu angelegte Account ohne Admin-Rechte diese Freigabe — egal ob er über Discord oder über Benutzername/Passwort entstanden ist. **Bestehende** Accounts bleiben unverändert aktiv.

## Schon ein Konto? Doppelte Registrierung wird abgewiesen

Damit Bestandsmitglieder beim ersten Discord-Login nicht **versehentlich ein zweites Konto** anlegen, prüft das Basetool eine **brandneue** Discord-Anmeldung gegen die vorhandenen Konten: Passt dein **Discord-Benutzername**, dein **Server-Nickname** (der „Nick" im Kartell-Server) oder deine **E-Mail** bereits zu einem bestehenden Account, wird die Discord-**Erstanmeldung abgewiesen**. Du bekommst dann den Hinweis, dein **bestehendes Konto** stattdessen mit Discord zu **verknüpfen** (siehe **„Bestehenden Account nachträglich mit Discord verknüpfen"** weiter unten) — statt dich neu zu registrieren.

- Es entsteht dabei **kein** neues Konto und **kein** Wartezustand — die Anmeldung wird schlicht nicht durchgeführt.
- Das nachträgliche **Verknüpfen** über die Kontoverwaltung wird davon **nie** blockiert (dort bist du ja bereits an deinem Account angemeldet).
- Findet sich **keine** Übereinstimmung, läuft alles wie gewohnt: die Anmeldung landet im normalen Wartezustand „Freigabe ausstehend".

> Diese Doppel-Konto-Prüfung ist eine **serverseitig eingerichtete** Absicherung und greift „fail-open": Lässt sie sich im Moment nicht zweifelsfrei durchführen, wird die Anmeldung **nicht** blockiert, sondern läuft normal in den Wartezustand — ein Admin erkennt eine doppelte Anmeldung dann weiterhin in der Freigabe-Warteschlange. Geprüfte Namen, E-Mail und Discord-Kennung landen dabei **nie** im Log.

## Bestehenden Account nachträglich mit Discord verknüpfen

Hast du **bereits** einen Basetool-Account (per Benutzername/Passwort) und möchtest dich künftig auch mit Discord anmelden, **verknüpfst** du Discord mit deinem bestehenden Account. Das läuft über die **Keycloak-Kontoverwaltung**:

1. Melde dich **ganz normal** mit deinem bestehenden Account an (Benutzername/Passwort).
2. Öffne dein **[Profil](Erste-Schritte#dein-profil)** (Seitenleiste → *Persönlich* → *Profil*) und klicke unten auf **„Daten in Keycloak bearbeiten"**. Das öffnet die **Keycloak-Kontoverwaltung** in einem neuen Tab.
3. Dort zu **„Kontosicherheit" → „Verknüpfte Konten"** (engl. *Account security → Linked accounts*) gehen und bei **Discord** auf **„Verknüpfen"** (*Link account*) klicken.
4. Du wirst zu Discord geleitet und autorisierst die Anwendung. Dabei greift **dieselbe Mitgliedschafts-Prüfung** wie oben (das-kartell + „KRT-Mitglied") — auch beim Verknüpfen musst du sie bestehen.
5. Nach Erfolg ist deine Discord-Identität mit deinem **bestehenden** Account verbunden. Ab jetzt führt **„Mit Discord anmelden"** auf genau diesen Account.

**Wichtig zu wissen:**

- **Deine Rechte ändern sich nicht.** Das Verknüpfen fügt deinem bereits aktiven Account nur eine weitere Anmeldemethode hinzu — es setzt **keine** Freigabe in Gang und ändert weder Rollen noch Daten. Der Wartezustand „Freigabe ausstehend" betrifft ausschließlich **brandneue** Selbst-Registrierungen, nicht das nachträgliche Verknüpfen.
- **Ein Discord-Account pro Basetool-Account.** Jede Discord-Identität kann nur mit **einem** Basetool-Account verbunden sein. Ein Discord-Account, der bereits woanders verknüpft ist, lässt sich kein zweites Mal verknüpfen.
- **Der Verknüpfungs-Status wird zuverlässig erkannt — egal wie und wann du verknüpft hast.** In der Mitgliederverwaltung erscheint bei verknüpften Konten ein Discord-Symbol. Dieser Hinweis stimmt unabhängig davon, ob der Account direkt über Discord entstanden ist oder ein bestehendes Passwort-Konto erst später mit Discord verknüpft wurde — und unabhängig vom Anmeldeweg (auch nach einem normalen Passwort-Login). Angezeigt wird stets nur, **ob** eine Verknüpfung besteht, nie die Discord-Kennung.
- **Erst verknüpfen, dann mit Discord anmelden.** Verknüpfe am besten **zuerst** über die Kontoverwaltung. Meldest du dich als Bestandsnutzer einfach über „Mit Discord anmelden" an, **ohne** vorher zu verknüpfen, erkennt das Tool deine Discord-Identität nur über die Discord-Kennung (**nie** über deinen Benutzernamen). Stimmt dein Discord-Benutzername, dein Server-Nickname oder deine E-Mail mit einem vorhandenen Konto überein, wird diese Erstanmeldung **abgewiesen** — mit der Bitte, stattdessen zu verknüpfen (siehe **„Schon ein Konto? Doppelte Registrierung wird abgewiesen"** oben); es entsteht also **kein** doppeltes Konto. Der zuverlässige Weg bleibt: zuerst verknüpfen.

## Verwandte Seiten

- [Erste Schritte](Erste-Schritte) — Anmeldung, Profil, aktiver Bereich.
- [Rollen & Berechtigungen](Rollen-und-Berechtigungen) — was nach der Freigabe vergeben wird.
- [Administration](Administration#discord-registrierungen) — die Freigabe-Warteschlange für Admins.
- [Benachrichtigungen](Benachrichtigungen) — wie Admins über neue Registrierungen informiert werden.
