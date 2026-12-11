# Jansen Cup

Rundenbasierte Reaktions- und Aufmerksamkeitsspiele für Familie und Freunde. Eine einzelne HTML-Datei, gehostet über GitHub Pages, gemeinsamer Spielstand über Firebase Firestore. Kein Login nötig: Jeder wählt beim Öffnen seinen Namen.

## Einrichtung (einmalig, ca. 15 Minuten)

### 1. Firebase-Projekt anlegen

1. https://console.firebase.google.com öffnen, **Projekt hinzufügen**, Namen vergeben (z. B. `jansen-cup`). Google Analytics kannst du ausschalten.
2. Im Projekt links **Build → Firestore Database → Datenbank erstellen**. Standort z. B. `europe-west3` (Frankfurt). Im **Produktionsmodus** starten (die Regeln setzen wir gleich selbst).
3. Reiter **Regeln** öffnen, den Inhalt von `firestore.rules` aus diesem Ordner hineinkopieren und **Veröffentlichen**.
4. Zurück zur Projektübersicht, auf das **Web-Symbol `</>`** klicken, App-Namen vergeben (Hosting nicht aktivieren), **App registrieren**. Es erscheint ein Block `const firebaseConfig = { apiKey: "...", ... }`.
5. Diese Werte in `index.html` ganz oben in `window.FIREBASE_CONFIG` eintragen (die Platzhalter `DEIN_...` ersetzen).

Der `apiKey` ist kein Geheimnis; er identifiziert nur dein Projekt. Was erlaubt ist, bestimmen die Firestore-Regeln.

### 2. Auf GitHub veröffentlichen

1. Auf https://github.com ein neues Repository anlegen, z. B. `jansen-cup`, **Public** (GitHub Pages ist bei privaten Repos nur mit Bezahlplan möglich).
2. Die drei Dateien aus diesem Ordner hochladen (`index.html`, `firestore.rules`, `README.md`). Entweder über **Add file → Upload files** direkt im Browser oder per Git:

   ```bash
   cd jansen-cup
   git init
   git add .
   git commit -m "Jansen Cup"
   git branch -M main
   git remote add origin https://github.com/DEIN-NAME/jansen-cup.git
   git push -u origin main
   ```

3. Im Repository **Settings → Pages**, unter *Build and deployment* die Quelle **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, **Save**.
4. Nach ein bis zwei Minuten ist die Seite unter `https://DEIN-NAME.github.io/jansen-cup/` erreichbar. Diesen Link an alle Mitspieler schicken.

### 3. Firebase die Adresse erlauben

Firestore funktioniert von jeder Adresse aus. Falls du den API-Schlüssel später in der Google-Cloud-Konsole einschränken willst (optional), trage `https://DEIN-NAME.github.io/*` als erlaubten HTTP-Referrer ein.

## Aufs Tablet legen

In Safari (iPad) oder Chrome (Android) die Seite öffnen, **Teilen → Zum Home-Bildschirm**. Dann startet sie wie eine App im Vollbild.

## Spieler und Daten

- Der Spielername ist die Identität. „Ich bin Sebastian" auf dem Tablet und auf dem Handy führt zum selben Spieler.
- Ergebnisse können nicht nachträglich geändert oder gelöscht werden (siehe Regeln). Willst du den Spielstand zurücksetzen, lösche die Sammlung `results` in der Firebase-Konsole.
- Jeder, der den Link kennt, kann mitspielen und Ergebnisse eintragen. Für einen Familien- und Freundeskreis ist das in Ordnung; den Link also nicht öffentlich posten.
- Das kostenlose Firebase-Kontingent (50.000 Lesevorgänge pro Tag) reicht für diesen Zweck um ein Vielfaches.

## Änderungen

`index.html` ist die komplette App (HTML, CSS, JavaScript). Nach einer Änderung einfach die Datei im Repository ersetzen; GitHub Pages veröffentlicht automatisch neu.
