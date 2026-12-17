# Panzerduell

Ein 2D-Panzerspiel für zwei Spieler im Browser. Die Spieler sind abwechselnd dran: erst fahren und zielen, dann schießen. Jeder Einschlag reißt einen Krater in die Erde. Schwebende Plattformen fahren über das Schlachtfeld und fangen Schüsse ab.

## Spielmodi

- **Lokal:** Zwei Spieler an einem Gerät (Tastatur, Maus oder Touch).
- **Online:** Einer klickt auf „Online-Spiel erstellen“ und schickt dem anderen den 5-stelligen Code oder den Einladungslink. Der andere gibt den Code ein (oder öffnet den Link) und das Spiel startet.

Der Online-Modus verbindet die beiden Browser direkt miteinander (WebRTC über [PeerJS](https://peerjs.com)). Dafür braucht es keinen eigenen Server, deshalb läuft das Spiel komplett auf GitHub Pages.

### Wenn online keine Verbindung zustande kommt

Ohne Hilfe klappt die Verbindung nur, wenn sich die beiden Geräte direkt erreichen. Das geht oft nicht: mit mobilen Daten, in Schul- und Firmen-WLANs und auch in manchen Heimnetzen, weil Browser die lokale Adresse eines Geräts aus Datenschutzgründen verstecken. Dann braucht es einen **TURN-Server**, der die Daten weiterleitet. Das Spiel schickt nur sehr wenig Daten, ein kostenloser Zugang reicht also locker.

1. Kostenloses Konto anlegen, z. B. bei [metered.ca](https://www.metered.ca/stun-turn).
2. Im Dashboard die TURN-Zugangsdaten anzeigen lassen (Server-Adressen, Benutzername, Passwort).
3. In `index.html` oben die Zeile `const TURN_SERVERS = [];` suchen und die Daten eintragen, z. B.:

```js
const TURN_SERVERS = [
  { urls: 'turn:global.relay.metered.ca:80',                username: 'DEIN_NAME', credential: 'DEIN_PASSWORT' },
  { urls: 'turn:global.relay.metered.ca:443?transport=tcp', username: 'DEIN_NAME', credential: 'DEIN_PASSWORT' },
];
```

4. Die geänderte `index.html` wieder auf GitHub hochladen.

Die Zugangsdaten sind danach im Quelltext der Seite sichtbar. Für ein Hobby-Spiel ist das üblich und unproblematisch. Bei Metered kannst du den Zugang zusätzlich auf deine GitHub-Pages-Adresse beschränken.

## Munition

| Munition | Anzahl | Wirkung |
|---|---|---|
| Standard | unbegrenzt | Normale Granate |
| Großbombe | 2 | Riesiger Krater, viel Schaden |
| Streubombe | 3 | Teilt sich am höchsten Punkt in 5 kleine Bomben |
| Springer | 3 | Prallt bis zu 3-mal vom Boden oder von Plattformen ab |
| Bohrer | 3 | Bohrt sich durch die Erde und explodiert dann |
| Erdwall | 2 | Baut einen Erdhügel als Deckung, macht keinen Schaden |

## Steuerung

**Tastatur & Maus**

| Taste | Aktion |
|---|---|
| ← → | fahren (Sprit begrenzt) |
| A D | Rohr drehen |
| W S | Schussstärke |
| Maus auf dem Spielfeld ziehen | Richtung und Stärke einstellen |
| Q E oder 1–6 | Munition wechseln |
| Leertaste | feuern |
| R | neues Spiel (online nach Spielende) |
| Esc | zurück ins Menü |

**Handy & Tablet**

- Mit dem Finger auf dem Spielfeld ziehen: Richtung und Stärke einstellen
- Links: fahren und Munition wechseln
- Rechts: Rohr drehen, Kraft ändern, **FEUER**
- Im Querformat wird das Spielfeld am größten.

## Auf GitHub Pages veröffentlichen

1. Neues öffentliches Repository anlegen und `index.html`, `README.md` und `.nojekyll` hochladen (den Inhalt des Ordners, nicht den Ordner selbst).
2. **Settings → Pages** → Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach ein bis zwei Minuten läuft das Spiel unter `https://DEINNAME.github.io/REPONAME/`.

Wenn das Spiel schon online ist: einfach die neue `index.html` im Repository hochladen und die alte damit ersetzen.
