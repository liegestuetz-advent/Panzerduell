# Panzerduell

Ein 2D-Panzerspiel für zwei Spieler im Browser. Die Spieler sind abwechselnd dran: erst fahren und zielen, dann schießen. Jeder Einschlag reißt einen Krater in die Erde.

## Spielmodi

- **Lokal:** Zwei Spieler an einer Tastatur.
- **Online:** Einer klickt auf „Online-Spiel erstellen“ und schickt dem anderen den 5-stelligen Code oder den Einladungslink. Der andere gibt den Code ein (oder öffnet den Link) und das Spiel startet.

Der Online-Modus verbindet die beiden Browser direkt miteinander (WebRTC über [PeerJS](https://peerjs.com)). Dafür braucht es keinen eigenen Server, deshalb läuft das Spiel komplett auf GitHub Pages.

## Steuerung

| Taste | Aktion |
|---|---|
| ← → | fahren (Sprit begrenzt) |
| A D | Rohr drehen |
| W S | Schussstärke |
| Leertaste | feuern |
| R | neues Spiel (online nach Spielende) |
| Esc | zurück ins Menü |

## Auf GitHub Pages veröffentlichen

1. Neues öffentliches Repository anlegen und `index.html`, `README.md` und `.nojekyll` hochladen.
2. **Settings → Pages** → Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach ein bis zwei Minuten läuft das Spiel unter `https://DEINNAME.github.io/REPONAME/`.
