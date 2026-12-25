# Stichzauber

Stichansage-Kartenspiel für 3–6 Freunde, jeder am eigenen Handy.

## Online stellen (GitHub Pages)
1. Auf github.com: **+** → **New repository** → Name `stichzauber`, **Public** → **Create repository**.
2. Auf **uploading an existing file** tippen, `index.html` (und diese README) hochladen → **Commit changes**.
3. **Settings** → **Pages** → Source: **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**.
4. Nach ein paar Minuten läuft das Spiel unter `https://DEIN-NAME.github.io/stichzauber/`.

## Spielen
- Lobby erstellen, Themenwelt und Regel wählen, Code oder QR-Code teilen.
- Der Ersteller der Lobby ist der „Server“: Seite offen und Handy möglichst entsperrt lassen. Nach Neuladen geht es über **Mein Spiel fortsetzen** weiter.
- Verbindet es nicht, probiert alle dasselbe WLAN oder ein anderes Netz.

## Gut zu wissen
- Verbindungsaufbau läuft über den kostenlosen öffentlichen PeerJS-Dienst.
- Die Karten aller Spieler liegen technisch auf dem Gerät des Gastgebers (Freundschaftsrunde, kein Turnierschutz).
- Neue Themen: in `index.html` bei `THEMES` ergänzen.
