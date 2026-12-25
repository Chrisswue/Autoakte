# AutoAkte einrichten

## 1. App ins Netz stellen (GitHub Pages, kostenlos)
1. Auf github.com anmelden und ein neues öffentliches Repository `autoakte` anlegen.
2. ZIP entpacken und alle Dateien hochladen (Add file > Upload files > Commit).
3. Settings > Pages: Branch `main`, Ordner `/ (root)`, Save.
4. Nach kurzer Zeit läuft die App unter `https://DEINNAME.github.io/autoakte/`.

Öffentlich ist nur das leere Programm. Fahrzeugdaten und Rechnungen liegen ausschließlich in der Dropbox und auf den verbundenen Handys.

## 2. Dropbox vorbereiten
1. https://www.dropbox.com/developers/apps öffnen, Create app.
2. Scoped access, dann **App folder** (nicht Full Dropbox). Der Name muss bei Dropbox einmalig sein, z. B. `AutoAkte-DeinName`. So heißt dann auch der Ordner unter Apps.
3. Tab Permissions: `files.metadata.read`, `files.metadata.write`, `files.content.read`, `files.content.write` anhaken, Submit. Das muss vor dem ersten Verbinden passieren.
4. Tab Settings: unter Redirect URIs die Adresse aus Schritt 1 eintragen, exakt gleich und mit `/` am Ende.
5. Den App key kopieren. Das App secret wird nicht gebraucht und bleibt geheim.

Optional: App key in `index.html` bei `const APP_KEY=''` eintragen. Dann muss ihn niemand auf dem Handy eintippen.

## 3. Handys verbinden
1. Adresse öffnen und zum Home-Bildschirm hinzufügen (iPhone: Safari > Teilen, Android: Chrome-Menü). Danach immer über das Icon starten.
2. Eigenes Handy: "Mit Dropbox verbinden".
3. Die beiden anderen: "Anfrage senden". Du öffnest den Link bei dir, lässt den Zugriff zu und schickst den angezeigten Code zurück. Der Code läuft schnell ab. Dein Passwort brauchen sie nicht.

## Gut zu wissen
- Ohne Netz werden Einträge auf dem Handy gemerkt und beim nächsten Öffnen mit Netz übertragen.
- Alle drei dürfen alles sehen, ändern und löschen.
- Trennst du die App in den Dropbox-Einstellungen, verlieren alle Handys den Zugang. Die übrigen verbindest du dann neu.
- Bereits auf ein Handy geladene Daten bleiben dort, bis die App dort getrennt oder gelöscht wird.
