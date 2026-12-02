# Winkel Games

Elf Browsergames mit Übersichtsseite. Läuft mit Docker auf dem Mac (Mac-Winkel), erreichbar unter https://games.spielmann.it.

## Aufbau

| Teil | Aufgabe |
| --- | --- |
| `index.html` | Übersichtsseite mit allen Spielen |
| `<Spiel>/` | Je ein Ordner pro Spiel (HTML Datei und Icon) |
| `nginx.conf` | Liefert die Seiten aus und leitet `/api/<spiel>` an die Bestenlisten weiter |
| `api/` | Kleiner Dienst (json-server) für die Bestenlisten |
| `docker-compose.yml` | Startet beide Container und hängt den Webserver ans Netzwerk `proxy` (Caddy) |

## Einrichtung auf Mac-Winkel (einmalig)

1. **DNS bei Metanet:** Für `games.spielmann.it` einen A Record auf die WAN IP des Routers anlegen (gleich wie bei `grafana` und `freundebuch`). Das zuerst machen, sonst scheitert Caddy bei der Zertifikatsausstellung.
2. **Stack starten:**

        cd ~/docker
        git clone https://github.com/JanickSpielmann/html-games.git
        cd html-games
        docker compose up -d --build

3. **Caddy:** In `~/docker/caddy/Caddyfile` diesen Block ergänzen und Caddy neu laden:

        games.spielmann.it {
            reverse_proxy winkel-games:80
        }

4. `https://games.spielmann.it` im Browser öffnen.

Zum Testen auf dem Mac selbst gibt es `http://localhost:8088`. Anderer Port: `GAMES_PORT=9090 docker compose up -d`.

## Aktualisieren

    git pull
    docker compose up -d --build

Änderungen an Spielen und der Übersichtsseite sind nach dem `git pull` sofort sichtbar. Der Befehl `docker compose up -d --build` ist nur nötig, wenn sich `api/` oder `docker-compose.yml` geändert haben.

Hat sich `nginx.conf` geändert, den Container neu erstellen:

    docker compose up -d --build --force-recreate

Grund: `nginx.conf` ist als einzelne Datei eingebunden. Nach `git pull` ist das eine neue Datei, der laufende Container sieht aber weiter die alte. Ein `nginx -s reload` oder ein normales `docker compose up` genügt deshalb nicht.

## Version

Die Version steht unten rechts auf der Übersichtsseite und ist ein Link zum Änderungsprotokoll (auch über `#aenderungen` erreichbar). Beides kommt aus der Liste `CHANGELOG` in `index.html` oben im Skript. Bei jeder Änderung oben einen Eintrag mit Nummer, Datum und kurzem Text ergänzen, der oberste Eintrag ist die aktuelle Version.

Die Nummer folgt dem Schema `x.y.z`:

| Stelle | Wann erhöhen | Beispiel |
| --- | --- | --- |
| `x` (Major) | Grundlegender Umbau der Seite, `y` und `z` werden 0 | `2.0.0` |
| `y` (Minor) | Neue Funktion oder neues Spiel, `z` wird 0 | `1.3.0` |
| `z` (Patch) | Kleine Änderung wie Text, Icon, Layout oder Fehlerbehebung | `1.2.4` |

Beim Öffnen des Änderungsprotokolls holt die Seite `index.html` neu vom Server und vergleicht die oberste Nummer mit der geladenen. Ist online eine neuere Version, färbt sich der Neu laden Knopf rot. Der Knopf leert den Cache und lädt die Seite neu. Das funktioniert nur, solange `const CHANGELOG = [ { number: "…"` in `index.html` so beginnt, weil die Nummer per Muster aus dem Text gelesen wird.

## Neues Spiel hinzufügen

1. Ordner mit der HTML Datei und dem Icon anlegen.
2. In `index.html` oben in der Liste `games` einen Eintrag ergänzen.
3. Hat das Spiel eine Bestenliste, den Namen in `api/db.seed.json` eintragen und die API mit `/api/<name>` ansprechen. Beim nächsten Start legt der Dienst die Liste selbst an, bestehende Bestenlisten bleiben erhalten.

## Bestenlisten

Die Bestenlisten liegen im Docker Volume `games-data` und nicht im Repo. Sicherung:

    docker run --rm -v winkel-games_games-data:/data -v "$PWD":/backup alpine cp /data/db.json /backup/bestenlisten-backup.json

Die API ist bewusst einfach gehalten: Wer die Seite erreicht, kann Einträge schreiben und überschreiben. Für den Prototyp im Heimnetz ist das gewollt.
